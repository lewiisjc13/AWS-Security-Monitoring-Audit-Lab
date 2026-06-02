# Detection: Cross-Account S3 Access

## Objective

Validate that IAM Access Analyzer can detect external access created through an S3 bucket resource policy.

This detection demonstrates how a resource can be private from the public internet but still accessible from another AWS account through a bucket policy.

---

## Detection Summary

A test S3 bucket was created in the Prod account. A bucket policy was added to allow the Dev account to list and read objects from the bucket.

IAM Access Analyzer generated an external access finding because the analyzer was scoped to the Prod account as the zone of trust, and the Dev account was outside that specific account boundary.

---

## AWS Account Context

| Account | Purpose |
|---|---|
| Management Account | AWS Organizations management account |
| Dev Account | Consumer account used to validate cross-account read access |
| Prod Account | Producer account hosting the test S3 bucket |

Both Dev and Prod accounts were part of the same AWS Organization. However, the IAM Access Analyzer used for this test was scoped to the PROD account, so access from Dev to Prod was treated as external to the Prod account.

---

## AWS Services Used

| Service | Purpose |
|---|---|
| IAM Access Analyzer | Detected external access through resource-based policy |
| Amazon S3 | Hosted the test bucket and bucket policy |
| AWS Organizations | Provided multi-account structure |
| IAM | Controlled identity and resource permissions |

---

## Test Scenario

A test bucket was created in the Prod account.

The bucket remained private and S3 Block Public Access stayed enabled.

A bucket policy was added to allow the Dev account read/list access:

```text
s3:ListBucket
s3:GetObject
```

The access was granted to a specific AWS account principal, not to the public internet.

The policy allowed the Dev account principal to read from the Prod bucket.


---

## Expected Result

```text
Prod S3 bucket policy grants Dev read/list access
    ↓
IAM Access Analyzer evaluates the resource-based policy
    ↓
External access finding is generated
    ↓
Finding is reviewed
    ↓
Bucket policy is removed
    ↓
Finding is resolved
```

---

## Evidence

| Evidence | Screenshot |
|---|---|
| IAM Access Analyzer created | [View screenshot](../screenshots/access-analyzer-created.png) |
| Prod S3 bucket policy granting Dev read access | [View screenshot](../screenshots/prod-s3-bucket-policy-dev-read-access.png) |
| Dev account successful Prod bucket read | [View screenshot](../screenshots/dev-account-successful-prod-bucket-read.png) |
| IAM Access Analyzer active finding | [View screenshot](../screenshots/iam-analyzer-active-finding.png) |
| IAM Access Analyzer finding resolved | [View screenshot](../screenshots/iam-access-analyzer-finding-resolved.png) |

---

## Security Value

This detection validates that IAM Access Analyzer can identify external access created through resource-based policies.

This is important because resources may be exposed through policies even when they are not publicly accessible.

Examples of resource-based policies that should be reviewed:

- S3 bucket policies
- KMS key policies
- IAM role trust policies
- Lambda resource policies
- SQS queue policies
- Secrets Manager resource policies

---

## Remediation

The test bucket policy granting Dev access was removed after validation.

The IAM Access Analyzer finding was then resolved.

---

## Production Settings

In production, a cross-account access finding should be reviewed to determine whether the access is:

- Expected
- Approved
- Least privilege
- Limited to the correct principal
- Documented
- Monitored

Cross-account access is not always bad, but it should always be intentional and reviewed.

---

## Cleanup

After testing:

- The bucket policy granting Dev access was removed
- The IAM Access Analyzer finding was resolved
- Temporary IAM permissions were reviewed and cleaned up
- The test bucket was deleted since no longer needed
