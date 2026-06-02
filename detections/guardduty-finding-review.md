# Detection: GuardDuty Finding Review

## Objective

Enable Amazon GuardDuty and review generated findings to understand AWS managed threat detection and  triage workflow.

This detection write-up documents how GuardDuty findings were reviewed from the perspective of a security operator.

---

## Detection Summary

Amazon GuardDuty provides managed threat detection by analyzing AWS telemetry sources and generating findings for suspicious activity.

For this lab, GuardDuty was enabled and sample findings were generated and reviewed. The goal was not to simulate real malicious activity, but to understand how GuardDuty findings are structured and how an operator should review them.

---

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon GuardDuty | Managed threat detection |
| AWS CloudTrail | One of the telemetry sources used by GuardDuty |


---

## Review Focus

For each finding, the following fields were reviewed:

- Finding type
- Severity
- AWS account
- Region
- Affected resource
- Description
- First seen / last seen timestamps
- Supporting details
- Recommended remediation guidance

---

## Test Performed

GuardDuty was enabled in the AWS account and sample findings were generated from the GuardDuty console.

A specific sample finding was opened and reviewed to understand:

```text
What triggered the finding?
Which account was affected?
What severity was assigned?
What resource was involved?
What remediation guidance was provided?
```

---

## Expected Result

```text
GuardDuty enabled
    ↓
Sample findings generated
    ↓
Findings appear in GuardDuty console
    ↓
Analyst reviews severity, account, resource, and description
```

---

## Evidence

| Evidence | Screenshot |
|---|---|
| GuardDuty enabled | [View screenshot](../screenshots/GuardDuty-enabled.png) |
| GuardDuty sample findings list | [View screenshot](../screenshots/GuardDuty-sample-findings.png) |
| GuardDuty sample finding details | [View screenshot](../screenshots/GuardDuty-sample-finding-details.png) |

---

## Security Value

GuardDuty adds a managed threat detection layer beyond basic logging and compliance checks.

It can help detect activity such as:

- Reconnaissance
- Suspicious API activity
- Credential misuse indicators
- Unusual access patterns
- Potential compromise indicators

GuardDuty findings should be treated as investigation signals, not automatic proof of compromise.

---

## Some Notes

A GuardDuty finding should be reviewed in context.

Questions to ask:

1. Is the affected resource expected to behave this way?
2. Is the activity associated with an approved user, role, or workload?
3. Is the severity low, medium, or high?
4. Is there related CloudTrail activity?
5. Does the finding require escalation or remediation?

---

## Limitations

In this lab, sample findings were generated for learning purposes. No real malicious activity was performed.

For a production environment, GuardDuty should be monitored continuously and integrated with a central alerting, ticketing, or SIEM workflow.

---

## Cleanup

GuardDuty was disabled after validation to avoid ongoing charges after the lab was completed.
