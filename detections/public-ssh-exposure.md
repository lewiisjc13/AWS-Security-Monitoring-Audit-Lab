# Detection: Public SSH Exposure

## Objective

Detect when an EC2 security group allows public SSH access from `0.0.0.0/0`.

This detection validates whether AWS Config can identify noncompliant security group configurations using the managed rule `restricted-ssh`.

---

## Detection Summary

Public SSH exposure increases the attack surface of cloud resources. Even when authentication is required, exposing TCP port 22 to the internet allows external systems to attempt administrative access.

Risky condition:

```text
Type: SSH
Protocol: TCP
Port: 22
Source: 0.0.0.0/0
```

Expected secure state:

```text
SSH should not be open to the public internet.
```

---

## AWS Services Used

| Service | Purpose |
|---|---|
| AWS Config | Evaluates resource compliance |
| AWS Config Managed Rule `restricted-ssh` | Detects unrestricted SSH access |
| Amazon EC2 Security Groups | Resource evaluated by Config |
| AWS CloudTrail | Records security group changes |
| Amazon EventBridge | Detects security group change events |
| Amazon SNS | Sends security group change alerts |

---

## Detection Logic

AWS Config uses the managed rule:

```text
restricted-ssh
```

This rule evaluates security groups and marks a resource as noncompliant if it allows unrestricted inbound SSH traffic.

The detection identifies security groups where TCP port 22 is open to:

```text
0.0.0.0/0
```

---

## Test Performed

A lab ec2 security group was temporarily configured with an inbound SSH rule allowing access from `0.0.0.0/0`.

AWS Config evaluated the security group and changed the compliance state from:

```text
COMPLIANT
```

to:

```text
NON_COMPLIANT
```

After validation, the lab security group was remediated by removing the risky configuration. AWS Config then returned the rule to a compliant state.

---

## Expected Result

```text
Public SSH rule added
    ↓
AWS Config evaluates security group
    ↓
restricted-ssh rule marks resource NON_COMPLIANT
    ↓
Risk is remediated
    ↓
AWS Config returns to COMPLIANT
```

---

## Evidence

| Evidence | Screenshot |
|---|---|
| AWS Config restricted SSH rule | [View screenshot](../screenshots/restricted-ssh-rule.png) |
| Security group with public SSH rule | [View screenshot](../screenshots/SecurityGroup-with-ssh.png) |
| Noncompliant SSH resource | [View screenshot](../screenshots/Noncompliant-ssh-resource.png) |
| Remediation / compliance restored | [View screenshot](../screenshots/Remediation-for-compliance.png) |
| CloudTrail AuthorizeSecurityGroupIngress event | [View screenshot](../screenshots/AuthorizeSecurityGroupIngress.png) |
| CloudTrail RevokeSecurityGroupIngress event | [View screenshot](../screenshots/RevokeSecurityGroupIngress.png) |

---

## Security Value

This detection identifies one of the most common cloud misconfigurations: administrative access exposed to the public internet.

It complements the EventBridge security group rule change detection by evaluating the resulting resource state.

```text
EventBridge = something changed
AWS Config = current state is compliant or noncompliant
```

---

## Remediation Guidance

Preferred remediation:

- Remove SSH access from `0.0.0.0/0`
- Restrict SSH to a trusted IP or VPN CIDR if SSH is required
- Use AWS Systems Manager Session Manager instead of SSH where possible
- Use a bastion host only when required and tightly controlled

Lab remediation:

```text
The inbound ssh rule  was deleted after validation.
```


---

## Related Runbook

[Public SSH Exposure Response Runbook](../runbooks/public-ssh-exposure-response.md)
