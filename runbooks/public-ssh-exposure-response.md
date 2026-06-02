# Public SSH Exposure Response Runbook

## Purpose

This runbook documents the response process for detecting and remediating public SSH exposure in an AWS environment. The scenario focuses on an EC2 security group that allows inbound SSH access on TCP port 22 from `0.0.0.0/0`.

This runbook was created as part of an AWS security monitoring and audit lab to demonstrate event detection, configuration compliance monitoring, investigation, remediation, and validation.

---

## Risk Summary

Public SSH exposure allows administrative access attempts from the internet. Even if authentication is still required, exposing SSH to `0.0.0.0/0` increases the risk of brute-force attempts, credential attacks, unauthorized access attempts, and unnecessary attack surface.

Expected secure state:

```text
SSH access should not be open to 0.0.0.0/0.
```

Preferred access patterns:

```text
AWS Systems Manager Session Manager
VPN-restricted access
Bastion host with tightly restricted source IPs
Temporary SSH access from a trusted IP only
```

---

## Detection Sources

This lab used multiple AWS services to detect and investigate the issue.

| Service             | Purpose                                                               |
| ------------------- | --------------------------------------------------------------------- |
| AWS CloudTrail      | Records API activity such as security group rule changes              |
| Amazon EventBridge  | Matches specific CloudTrail events and routes them to targets         |
| Amazon SNS          | Sends email notifications when a security event occurs                |
| AWS Config          | Evaluates resource compliance using the `restricted-ssh` managed rule |
| Amazon GuardDuty    | Provides managed threat detection and finding review                  |
| IAM Access Analyzer | Reviews external access created through resource-based policies       |

---

## Alert / Detection Trigger

The initial event detection was based on EC2 security group rule changes.

Relevant CloudTrail event names:

```text
AuthorizeSecurityGroupIngress
RevokeSecurityGroupIngress
AuthorizeSecurityGroupEgress
RevokeSecurityGroupEgress
```

The EventBridge rule monitored CloudTrail events for these EC2 API calls and sent notifications through Amazon SNS.

AWS Config was used to validate whether the resulting security group configuration was compliant or noncompliant.

Relevant AWS Config rule:

```text
restricted-ssh
```

---

## Severity

Recommended severity: **Medium to High**

Severity depends on context:

| Condition                                                          | Severity            |
| ------------------------------------------------------------------ | ------------------- |
| SSH open to `0.0.0.0/0` on unused lab resource                     | Medium              |
| SSH open to `0.0.0.0/0` on production EC2 instance                 | High                |
| SSH open to internet with weak authentication or known exposed key | Critical            |
| SSH open temporarily from a trusted IP with approval               | Low / Informational |

---

## Investigation Steps

### 1. Confirm the Alert

Review the SNS email notification or EventBridge matched event.

Confirm the event name:

```text
AuthorizeSecurityGroupIngress
```

Identify:

```text
Event time
AWS account
Region
Security group ID
User or role that made the change
Source IP address
Rule added
```

---

### 2. Review CloudTrail Event History

Navigate to:

```text
CloudTrail → Event history
```

Search for:

```text
AuthorizeSecurityGroupIngress
```

Review the event details:

```text
Event name
Username / role
Event time
Source IP address
Request parameters
Security group ID
User agent
AWS region
```

Purpose:

```text
Determine who made the change, when it occurred, and what rule was added.
```

---

### 3. Review the Security Group

Navigate to:

```text
EC2 → Security Groups → Affected Security Group
```

Check inbound rules for:

```text
Type: SSH
Protocol: TCP
Port: 22
Source: 0.0.0.0/0
```

Confirm whether the rule is attached to active resources.

Check:

```text
Associated EC2 instances
Network interfaces
Application role
Environment tag
Owner tag
```

---

### 4. Check AWS Config Compliance

Navigate to:

```text
AWS Config → Rules → restricted-ssh
```

Review whether the affected security group is marked:

```text
NON_COMPLIANT
```

Purpose:

```text
Confirm that the current resource state violates the expected security baseline.
```

---

### 5. Determine Whether the Change Was Authorized

Validate whether the security group change was expected.

Check:

```text
Change request or ticket
Maintenance window
Lab activity
Known administrator action
Recent deployment activity
```

If the change was not authorized, escalate according to the incident response process.

---

## Remediation Steps

### Preferred Remediation

Remove the public SSH rule:

```text
SSH TCP 22 from 0.0.0.0/0
```

Replace with one of the following approved access methods:

```text
AWS Systems Manager Session Manager
SSH from a trusted corporate VPN CIDR
SSH from a temporary trusted administrator IP
Bastion host with restricted inbound access
```

### Lab Remediation Performed

For this lab, the test security group was unused and the inbound rule was deleted after detection was validated.

Production note:

```text
In production, deleting a security group may disrupt active workloads. The preferred remediation is to remove or restrict the risky inbound rule unless the security group is confirmed unused.
```

---

## Validation Steps

After remediation, validate the following:

### 1. Security Group Rule Removed

Confirm the security group no longer allows:

```text
TCP 22 from 0.0.0.0/0
```

### 2. AWS Config Returns to Compliant

Confirm the `restricted-ssh` rule returns to:

```text
COMPLIANT
```

### 3. CloudTrail Records Remediation

Search CloudTrail for:

```text
RevokeSecurityGroupIngress
```

### 4. Confirm No Remaining Public SSH Exposure

Review other security groups in the account for public SSH exposure.

---

## Evidence to Capture

## Evidence Screenshots

| Evidence | Screenshot |
|---|---|
| Security group with public SSH rule | [View screenshot](../screenshots/SecurityGroup-with-ssh.png) |
| SNS alert email notification | [View screenshot](../screenshots/sns-alert-email.png) |
| CloudTrail security group ingress event | [View screenshot](../screenshots/AuthorizeSecurityGroupIngress.png) |
| AWS Config noncompliant resource | [View screenshot](../screenshots/Noncompliant-ssh-resource.png) |
| Remediation / compliance restored | [View screenshot](../screenshots/Remediation-for-compliance.png) |
```

supporting screenshots:

```text

| EventBridge security group rule event pattern | [View event pattern](../scripts/event-pattern.json) |
| SNS topic confirmed for email alerts | [View screenshot](../screenshots/sns-topic-confirmed.png)
| GuardDuty sample findings list | [View screenshot](../screenshots/GuardDuty-sample-findings.png) |
| GuardDuty sample finding details | [View screenshot](../screenshots/GuardDuty-sample-finding-details.png) |
| IAM Access Analyzer active finding | [View screenshot](../screenshots/iam-analyzer-active-finding.png) |

```

---

## Lessons Learned

This scenario demonstrated the value of combining multiple AWS security services:

```text
CloudTrail provided the audit record.
EventBridge detected the security-relevant API event.
SNS sent a notification.
AWS Config validated the noncompliant resource state.
CloudTrail confirmed remediation activity.
```

Key takeaway:

```text
Event detection and compliance monitoring solve different problems. EventBridge showed that a change occurred, while AWS Config confirmed whether the resulting configuration violated the security baseline.
```

---

## Future Improvements

Possible future enhancements:

```text
Send alerts to a ticketing system or SIEM
Use AWS Systems Manager Session Manager instead of SSH
Create automated remediation with AWS Config remediation actions or Lambda
Add Security Hub to centralize findings
Create organization-level monitoring across Dev and Prod accounts
Use CloudFormation or Terraform to deploy detections consistently
Send CloudTrail logs to a centralized log archive account
```

---

## Status

Lab status: **Completed**

Outcome:

```text
Public SSH exposure was successfully detected, investigated, remediated, and validated using AWS-native security services.
```
