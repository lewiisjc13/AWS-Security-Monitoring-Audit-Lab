# Detection: Security Group Rule Change

## Objective

Detect changes to EC2 security group ingress or egress rules using AWS CloudTrail events routed through Amazon EventBridge and delivered through Amazon SNS email notifications.

This detection was created to provide visibility when network access rules are modified in the AWS account.

---

## Detection Summary

Security groups control inbound and outbound traffic to AWS resources. Unauthorized or accidental security group changes can expose workloads to unnecessary risk.

This detection monitors for API calls related to security group rule changes.

Monitored API events:

```text
AuthorizeSecurityGroupIngress
RevokeSecurityGroupIngress
AuthorizeSecurityGroupEgress
RevokeSecurityGroupEgress
```

---

## AWS Services Used

| Service | Purpose |
|---|---|
| AWS CloudTrail | Records AWS API activity |
| Amazon EventBridge | Matches specific CloudTrail events |
| Amazon SNS | Sends email notifications when matched events occur |
| Amazon EC2 Security Groups | Resource being monitored |

---

## Detection Logic

The EventBridge rule matches CloudTrail events where the source is EC2 and the event name indicates that a security group ingress or egress rule was added or removed.

Event pattern:

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["ec2.amazonaws.com"],
    "eventName": [
      "AuthorizeSecurityGroupIngress",
      "RevokeSecurityGroupIngress",
      "AuthorizeSecurityGroupEgress",
      "RevokeSecurityGroupEgress"
    ]
  }
}
```

---

## Test Performed

A lab security group was modified to add a temporary inbound SSH rule. This generated a CloudTrail event for:

```text
AuthorizeSecurityGroupIngress
```

The EventBridge rule matched the event and sent an alert through the SNS topic.

The rule was later removed, generating:

```text
RevokeSecurityGroupIngress
```

---

## Expected Result

When a security group rule is added, removed, or modified, the workflow should operate as follows:

```text
Security group rule changed
    ↓
CloudTrail records API event
    ↓
EventBridge rule matches event
    ↓
SNS sends email notification
    ↓
Operator reviews event in CloudTrail
```

---

## Evidence

| Evidence | Screenshot / File |
|---|---|
| SNS topic confirmed | [View screenshot](../screenshots/sns-topic-confirmed.png) |
| SNS alert email | [View screenshot](../screenshots/sns-alert-email.png) |
| CloudTrail AuthorizeSecurityGroupIngress event | [View screenshot](../screenshots/AuthorizeSecurityGroupIngress.png) |
| CloudTrail RevokeSecurityGroupIngress event | [View screenshot](../screenshots/RevokeSecurityGroupIngress.png) |
| EventBridge event pattern | [View event pattern](../scripts/event-pattern.json) |

---

## Security Value

This detection provides near real-time visibility into changes that affect network exposure. It does not determine whether the final security group state is compliant, but it alerts that a change occurred and should be reviewed.

This is useful for detecting:

- Accidental public exposure
- Unauthorized rule changes
- Unexpected administrative activity
- Changes to inbound or outbound access paths

---

## Limitations

This detection alerts on the activity of changing a security group rule. It does not by itself determine whether the resulting rule is risky or compliant.

AWS Config was used separately to evaluate whether the resulting security group state violated the `restricted-ssh` compliance rule.

---

## Response Guidance

When this detection triggers:

1. Review the SNS alert.
2. Search CloudTrail for the matching event.
3. Identify the user or role that made the change.
4. Review the affected security group and rule.
5. Confirm whether the change was authorized.
6. Remediate if the rule introduces unnecessary exposure.
7. Document findings and screenshots.
