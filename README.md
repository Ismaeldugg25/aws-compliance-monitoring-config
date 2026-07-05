
<img width="1280" height="720" alt="maxresdefault" src="https://github.com/user-attachments/assets/61c889cc-ab7b-4d0a-b7b9-ad1652cfd291" />

# Compliance Monitoring with AWS Config
## Project Overview

This project implements a continuous compliance monitoring system using AWS Config to track resource configurations, evaluate them against predefined rules, and automatically remediate violations in real time.

> **Why this matters in the real world:** Every company dealing with SOC2, HIPAA, or PCI compliance needs a way to prove their AWS environment stays within policy. Not just at audit time, but continuously. This system replaces expensive periodic manual reviews with automated, event-driven enforcement that catches violations within minutes and fixes them automatically.
> 

## Problem

Organizations struggle to maintain compliance across growing AWS environments. Manual compliance checks are time-consuming, error-prone, and don't scale. Without continuous monitoring, non-compliant resources can go undetected for weeks. Creating security vulnerabilities, failed audits, and regulatory violations.

## Solution

A comprehensive compliance monitoring system using AWS Config to continuously record resource configurations, evaluate compliance against both AWS-managed and custom Lambda-based rules, automatically remediate violations via EventBridge and Lambda, and surface compliance status through a CloudWatch dashboard and alarms. All infrastructure is deployed and managed with Terraform.

## Architecture Diagram

<img width="955" height="732" alt="image" src="https://github.com/user-attachments/assets/1c0e6a27-bb41-468f-a1d3-44cb864ad222" />


**Breakdown of what is happening:**

1. The AWS Config Configuration Recorder continuously monitors all supported resources in the account
2. Resource configurations are stored in an S3 bucket and change notifications are sent via SNS
3. Four AWS-managed rules and one custom Lambda rule evaluate resources against compliance criteria
4. When a resource is flagged NON_COMPLIANT, Config emits a compliance change event to EventBridge
5. EventBridge matches the event pattern and triggers the Remediation Lambda
6. The Remediation Lambda auto-fixes common violations (missing tags, public S3 access)
7. CloudWatch alarms notify the SNS topic when non-compliant resources are detected or when remediation errors occur
8. A CloudWatch dashboard provides a centralised view of compliance status across all rules

## Prerequisites

- AWS account with appropriate permissions for Config, Lambda, SNS, S3, IAM, EventBridge, and CloudWatch
- AWS CLI v2 installed and configured
- Terraform >= 1.0 installed

## Tools & Services Used

- **AWS Config** — core service; records resource configurations and evaluates compliance rules
- **AWS Lambda** — runs the custom security group compliance check and the auto-remediation logic
- **Amazon EventBridge** — event bus that routes NON_COMPLIANT events to the remediation Lambda
- **Amazon SNS** — sends compliance notifications and alarm alerts
- **Amazon S3** — stores Config configuration history and snapshots
- **Amazon CloudWatch** — hosts the compliance dashboard and metric alarms
- **AWS IAM** — three separate roles: Config service role, Lambda execution role, remediation Lambda role
- **Terraform** — provisions and manages all infrastructure
- **Python 3.9** — runtime for both Lambda functions

## Preparation

All infrastructure is deployed with Terraform. The project uses four files:

- `versions.tf` — Terraform version constraints and AWS, random, and archive provider declarations
- `variables.tf` — all configurable parameters including delivery frequency, required tags, remediation toggle, and alarm evaluation periods
- `main.tf` — all resources: S3 bucket, SNS topic, IAM roles, Config recorder and delivery channel, managed rules, custom Lambda rule, remediation Lambda, EventBridge rule, CloudWatch dashboard and alarms
- `outputs.tf` — resource names, ARNs, dashboard URL, and pre-built CLI commands for validation

## Steps

### 1. Set up AWS Config Delivery Channel

The delivery channel is the foundation of AWS Config's data management system, establishing where configuration snapshots and history files are stored and how notifications are sent when changes occur. This component enables continuous monitoring by creating a persistent record of all resource configurations in your AWS account, which forms the baseline for compliance evaluation.

AWS Config delivery channels support multiple destinations including S3 buckets for long-term storage and SNS topics for real-time notifications. The delivery frequency determines how often Config creates configuration snapshots. Setting it to 24 hours balances storage costs with compliance monitoring needs for most organizations. This configuration enables both historical analysis and immediate alerting when compliance violations occur.

<img width="600" height="293" alt="image-2" src="https://github.com/user-attachments/assets/49a90597-3113-4041-bfae-13014c2bdbde" />


### 2. Configure AWS Config Recorder

The Configuration Recorder watches every supported resource in your account and captures its configuration state continuously. Without the recorder running, Config rules have nothing to evaluate.

By enabling `allSupported=true` and `includeGlobalResourceTypes=true`, we ensure comprehensive coverage of all AWS resources in your account, including global services like IAM that span multiple regions. This broad monitoring approach is crucial for maintaining complete visibility into your security posture and compliance state. The recorder captures not just what resources exist, but also their configuration details, relationships, and metadata that compliance rules evaluate.

<img width="723" height="422" alt="image-3" src="https://github.com/user-attachments/assets/47dbf577-b1c9-431d-871d-23c05115768e" />


### 3. Create AWS Managed Config Rules

AWS Config Rules provide the evaluation logic that determines whether your resources comply with organizational policies and security best practices. **AWS managed rules are pre-built,** tested compliance checks that cover common security and governance requirements, eliminating the need to develop custom evaluation logic for standard compliance scenarios.

AWS Config Rules are designed to be declarative. You specify what compliance state you want, and the service continuously evaluates resources against these requirements. This approach enables proactive compliance monitoring rather than reactive auditing, helping organizations maintain their security posture continuously rather than discovering violations during periodic reviews.

Four managed rules are deployed in `main.tf`, each targeting a specific security control:

<img width="890" height="640" alt="image-4" src="https://github.com/user-attachments/assets/b1f50c57-69a2-48c4-becc-34b5ddca3aaa" />


<img width="789" height="669" alt="image-17" src="https://github.com/user-attachments/assets/145f7111-00f3-48bf-8dbf-9e432250c3b8" />


### 4. Create Custom Lambda Function for Config Rules

While AWS managed rules cover common compliance scenarios, organizations often need custom evaluation logic for **specific business requirements**, internal policies, or specialized security controls. Custom Lambda-based Config rules provide the flexibility to implement organization-specific compliance checks that go beyond standard AWS managed rules.

The security group rule we're creating demonstrates a common pattern: evaluating network access controls based on organizational policy. This rule identifies security groups that allow unrestricted inbound access (0.0.0.0/0) except for standard web traffic ports (80, 443), helping enforce network security best practices while accommodating legitimate web application requirements.

<img width="715" height="623" alt="image-18" src="https://github.com/user-attachments/assets/5134ece8-3750-4616-a383-304f56b80655" />


### 5. Create Custom Config Rule with Lambda

Integrating the custom Lambda function with AWS Config requires establishing the proper permissions and event triggers that enable Config to invoke the Lambda function when security group configurations change. This integration creates a real-time compliance monitoring system that immediately evaluates resources when they're created or modified.

Custom Config rules with Lambda functions provide the most flexible compliance monitoring option, allowing organizations to implement complex evaluation logic that considers multiple resource attributes, external data sources, or sophisticated business rules. This capability is essential for organizations with unique compliance requirements that go beyond standard AWS managed rules.

<img width="800" height="546" alt="image-19" src="https://github.com/user-attachments/assets/8b85a9f6-583c-45b0-9f98-0627bddef110" />


### 6. Create Remediation Lambda Function

Automated remediation transforms compliance monitoring from a passive reporting tool into an active security enforcement system. This Lambda function demonstrates how organizations can automatically correct common compliance violations without manual intervention, reducing the window of exposure and operational overhead associated with compliance management.

The remediation approach follows security best practices by implementing least-privilege permissions that allow the function to perform only the specific actions required for compliance correction. This principle ensures that remediation actions are both effective and secure, preventing over-privileged automation that could introduce additional security risks.

The remediation logic we're implementing handles common violations like missing tags and public S3 access, which are typically safe to remediate automatically and represent the majority of compliance violations in most organizations.

<img width="611" height="459" alt="image-20" src="https://github.com/user-attachments/assets/400edfff-0854-4c0a-b2f0-7d15580c489f" />

<img width="947" height="709" alt="image-21" src="https://github.com/user-attachments/assets/29e2aa44-155b-4a48-8613-621f66cea21a" />


### 7. Set Up EventBridge Rule for Automatic Remediation

EventBridge is the glue between Config (detects violations) and the remediation Lambda (fixes them). Amazon EventBridge provides the event-driven architecture that enables real-time response to compliance violations. By creating rules that match specific event patterns, we can trigger automated remediation actions immediately when Config detects non-compliant resources, creating a closed-loop compliance system that maintains security posture without manual intervention.

<img width="682" height="565" alt="image-22" src="https://github.com/user-attachments/assets/86566592-f661-49ab-abe0-86f7666da767" />


This creates a fully closed loop: resource created → Config detects it → rule evaluates it → EventBridge routes the NON_COMPLIANT event → Lambda remediates it, all without manual intervention.

### 8. Create CloudWatch Dashboard for Compliance Monitoring

CloudWatch dashboards provide essential visibility into your compliance posture, enabling stakeholders to monitor compliance trends, track remediation effectiveness, and identify areas requiring attention. This centralized monitoring approach transforms raw compliance data into actionable insights that support both operational decision-making and executive reporting.

<img width="767" height="816" alt="image-23" src="https://github.com/user-attachments/assets/5d5b5996-da09-456c-bcaa-0fd1ec86871e" />


### 9. Create CloudWatch Alarms for Compliance Issues

CloudWatch alarms provide proactive alerting that ensures compliance issues and system failures are addressed promptly. These alarms create escalation paths for violations that cannot be automatically remediated and alert operations teams to system issues that could impact compliance monitoring effectiveness.

The alarm configuration balances sensitivity with practicality, using thresholds and evaluation periods that minimize false positives while ensuring genuine issues are escalated quickly. This approach is crucial for maintaining team confidence in the alerting system and ensuring appropriate response to critical compliance violations.

<img width="750" height="760" alt="image-24" src="https://github.com/user-attachments/assets/7ee853b8-c2dd-43d7-be83-9352e16a2e3f" />


## Validation & Testing

#### 1. Confirm all five Config rules are active

```bash
aws configservice describe-config-rules --region us-east-1 \
    --query 'ConfigRules[*].{Name:ConfigRuleName,State:ConfigRuleState}' \
    --output table
```

Expected: all five rules in `ACTIVE` state.

<img width="842" height="200" alt="image-25" src="https://github.com/user-attachments/assets/ba796156-954e-48c2-9b76-a30b866d3e61" />


#### 2. Force immediate rule evaluation and check compliance summary

```bash
aws configservice start-config-rules-evaluation --region us-east-1 \
    --config-rule-names s3-bucket-public-access-prohibited encrypted-volumes \
    root-access-key-check required-tags-ec2

aws configservice get-compliance-summary-by-config-rule --region us-east-1
```

<img width="871" height="244" alt="image-26" src="https://github.com/user-attachments/assets/9ba00043-3371-4ed5-b8e1-8f61e74ea496" />


#### 3. Create a real compliance violation. EC2 instance with no required tags

```bash
aws configservice get-compliance-details-by-resource --region us-east-1 \
    --resource-type AWS::EC2::Instance \
    --resource-id $INSTANCE_ID \
    --compliance-types NON_COMPLIANT
```

<img width="850" height="315" alt="image-27" src="https://github.com/user-attachments/assets/4fc381c3-5018-4bc7-aed2-1aae83bd028e" />


#### 4. Verify auto-remediation tagged the instance

```bash
aws logs tail /aws/lambda/$(terraform output -raw remediation_lambda_function_name) \
    --region us-east-1 --since 10m

aws ec2 describe-tags --region us-east-1 \
    --filters "Name=resource-id,Values=$INSTANCE_ID"
```

Expected: Lambda logs show `Added missing tags to EC2 instance`, and the instance has `Environment=Unknown` and `Owner=Unknown` tags applied automatically.

<img width="968" height="246" alt="image-28" src="https://github.com/user-attachments/assets/acf10908-036e-47b5-9257-b22f45ba9b3e" />
