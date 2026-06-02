# AWS Security Monitoring & Audit Lab

## Executive Summary

This project implements a cloud security monitoring and audit lab in AWS using native security, logging, compliance, and alerting services. The purpose of the lab was to build and validate a security operations workflow that detects risky activity, evaluates compliance state, reviews threat findings, identifies external access exposure, and documents remediation steps.

This lab builds on earlier AWS infrastructure projects by shifting the focus from application availability to **security visibility, auditability, compliance monitoring, and incident response readiness**.


---

## Project Objective

The goal of this project was to answer the following security questions:

- Can AWS API activity be captured for audit and investigation?
- Can risky security group changes trigger near real-time notifications?
- Can AWS detect when a resource becomes noncompliant?
- Can managed threat detection findings be reviewed and interpreted?
- Can cross-account access be detected through resource-based policies?
- Can the detection, investigation, remediation, and validation process be documented in a repeatable runbook?

The project focused on building a practical security workflow rather than only enabling individual services.

---

## AWS Account Structure

This lab used a multi-account AWS environment created with AWS Organizations.

| Account / Scope | Purpose |
|---|---|
| Management Account | AWS Organizations management account used to manage the organization structure and member accounts |
| Dev Account | Member account used to validate controlled cross-account access testing |
| Prod Account | Member account used to host a controlled S3 bucket access test and validate IAM Access Analyzer findings |

---

## Phase 1 - CloudTrail Audit Foundation

### Objective

Create an audit foundation by recording AWS API activity and delivering CloudTrail logs to an S3 bucket.

### Implementation

A CloudTrail trail was created and configured to deliver logs to a dedicated S3 bucket. The trail was used to capture management events such as security group changes, S3 policy updates, and other AWS control-plane activity.

### Security Value

CloudTrail provides the audit history needed to answer:

```text
Who performed the action?
What action was performed?
When did it happen?
From where was the request made?
Which resource was affected?
```

### Evidence

- [CloudTrail trail settings](screenshots/cloudtrail-trail-settings.png)
- [S3 log bucket](screenshots/s3-log-bucket.png)

---

## Phase 2 - EventBridge and SNS Security Alerting

### Objective

Create near real-time alerting for security group rule changes.

### Implementation

An EventBridge rule was created to match CloudTrail events for security group ingress and egress changes.

Monitored API events:

```text
AuthorizeSecurityGroupIngress
RevokeSecurityGroupIngress
AuthorizeSecurityGroupEgress
RevokeSecurityGroupEgress
```

When a matching event occurred, EventBridge routed the event to an SNS topic, which sent an email notification.

### Security Value

This provided visibility into security group rule changes that could expose infrastructure to unauthorized access.

### Evidence

- [SNS topic confirmed](screenshots/sns-topic-confirmed.png)
- [SNS alert email](screenshots/sns-alert-email.png)
- [CloudTrail security group ingress event](screenshots/AuthorizeSecurityGroupIngress.png)
- [EventBridge event pattern](scripts/event-pattern.json)

---

## Phase 3 - AWS Config Compliance Monitoring

### Objective

Detect when a security group becomes noncompliant by allowing public SSH access.

### Implementation

AWS Config was enabled with the managed rule:

```text
restricted-ssh
```

A lab security group was temporarily configured to allow inbound SSH access from:

```text
0.0.0.0/0
```

AWS Config evaluated the security group and marked it as noncompliant. The configuration was then remediated, and AWS Config returned the rule to a compliant state.

### Security Value

AWS Config validates the current state of AWS resources. This complements CloudTrail and EventBridge because it does not only detect that a change occurred — it evaluates whether the resulting configuration violates a security baseline.

### Evidence

- [Restricted SSH rule](screenshots/restricted-ssh-rule.png)
- [Security group with SSH exposure](screenshots/SecurityGroup-with-ssh.png)
- [Noncompliant SSH resource](screenshots/Noncompliant-ssh-resource.png)
- [Remediation for compliance](screenshots/Remediation-for-compliance.png)

---

## Phase 4 - GuardDuty Managed Threat Detection

### Objective

Enable and review Amazon GuardDuty findings to understand managed AWS threat detection.

### Implementation

GuardDuty was enabled and sample findings were generated. A specific finding was reviewed to understand the affected account, severity, description, and supporting details.

### Analyst Review Focus

For each finding, the following fields were reviewed:

- Finding type
- Severity
- AWS account
- Region
- Affected resource
- Description
- Recommended remediation guidance

### Security Value

GuardDuty provides managed threat detection based on AWS telemetry. It helps identify suspicious behavior, potential credential misuse, reconnaissance, and other threat indicators.

### Evidence

- [GuardDuty enabled](screenshots/GuardDuty-enabled.png)
- [GuardDuty sample findings](screenshots/GuardDuty-sample-findings.png)
- [GuardDuty sample finding details](screenshots/GuardDuty-sample-finding-details.png)

---

## Phase 5 - IAM Access Analyzer Cross-Account Access Review

### Objective

Validate that IAM Access Analyzer can detect external access created through resource-based policies.

### Implementation

A test S3 bucket was created in the Prod account. The bucket remained private and S3 Block Public Access was enabled. A bucket policy was then added to allow the Dev account to list and read objects from the bucket.

IAM Access Analyzer detected this as an external access finding because the analyzer was scoped to the current account as the zone of trust.

### Controlled Test Design

This test did **not** make the bucket public. Access was granted only to a specific AWS account principal in the Dev account.

### Security Value

IAM Access Analyzer helps identify resource-based policies that allow access from outside the intended trust boundary. This is useful for reviewing S3 bucket policies, KMS key policies, IAM role trust policies, Lambda permissions, and other resource-based access controls.

### Evidence

- [IAM Access Analyzer created](screenshots/access-analyzer-created.png)
- [Prod S3 bucket policy granting Dev read access](screenshots/prod-s3-bucket-policy-dev-read-access.png)
- [Dev account successful Prod bucket read](screenshots/dev-account-successful-prod-bucket-read.png)
- [IAM Access Analyzer active finding](screenshots/iam-analyzer-active-finding.png)
- [IAM Access Analyzer finding resolved](screenshots/iam-access-analyzer-finding-resolved.png)

---

## Primary Detection Scenario - Public SSH Exposure

The main detection scenario focused on public SSH exposure.


## Detections

The [detections](detections/) folder contains individual write-ups for each security detection or monitoring control implemented during the lab. Each file documents the detection objective, AWS services used, trigger logic, test performed, evidence captured, and security value.

Implemented detections include:

- Security group rule change detection using CloudTrail, EventBridge, and SNS
- Public SSH exposure detection using AWS Config `restricted-ssh`
- GuardDuty managed threat finding review
- Cross-account S3 access detection using IAM Access Analyzer

---

### Runbook

A response runbook was created to document detection, investigation, remediation, validation, and evidence requirements.

- [Public SSH Exposure Response Runbook](runbooks/public-ssh-exposure-response.md)

---

## Key Takeaways

### CloudTrail vs CloudWatch vs EventBridge

```text
CloudTrail = audit record of AWS API activity
CloudWatch = metrics, logs, alarms, dashboards, and operational visibility
EventBridge = event routing and detection trigger layer
SNS = notification delivery
```

### Event Detection vs Compliance Monitoring

```text
EventBridge detected that a security group rule changed.
AWS Config confirmed whether the resulting security group state was compliant.
```

---

## Project Summary

Built an AWS security monitoring and audit lab using CloudTrail, EventBridge, SNS, AWS Config, GuardDuty, IAM Access Analyzer, S3, and AWS Organizations. Validated public SSH exposure detection, compliance-state monitoring, managed threat finding review, and cross-account S3 access detection. Documented the detection and remediation workflow in an incident response-style runbook and completed cost-control cleanup after validation.
