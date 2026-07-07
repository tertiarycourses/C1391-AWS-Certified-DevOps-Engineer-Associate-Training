# Lab 09: DevSecOps Security, Compliance, and Audit Automation

## Domain

Security and Compliance

## Objective

Design security and compliance automation for AWS DevOps environments.

## Scenario

The organization needs to enforce least privilege, protect data, monitor threats, and produce audit evidence across multiple AWS accounts.

## Tasks

### Task 1: Design Identity at Scale

1. Use IAM Identity Center or federation for human access.
2. Use IAM roles for machine access.
3. Use permission boundaries where delegation is needed.
4. Use SCPs for organization-level guardrails.
5. Avoid long-lived access keys.

### Task 2: Protect Data

| Requirement | AWS Service or Control |
| --- | --- |
| Encrypt data at rest | KMS |
| Manage certificates | ACM |
| Store secrets | Secrets Manager |
| Detect sensitive data | Macie |
| Protect web applications | WAF and Shield |

### Task 3: Configure Security Monitoring

Map each need to a service.

| Need | AWS Service |
| --- | --- |
| API activity audit | CloudTrail |
| Resource compliance | AWS Config |
| Threat detection | GuardDuty |
| Vulnerability findings | Inspector |
| Central findings | Security Hub |
| Access analysis | IAM Access Analyzer |
| Network evidence | VPC Flow Logs |

### Task 4: Automate Compliance Evidence

1. Define required controls.
2. Create Config rules for important controls.
3. Send findings to Security Hub.
4. Route high-severity findings through EventBridge.
5. Store evidence in a central logging account.

### Task 5: Respond to a Security Finding

Example: public S3 bucket detected.

1. Confirm finding source.
2. Check CloudTrail for recent changes.
3. Block public access.
4. Verify encryption and bucket policy.
5. Notify owner.
6. Record evidence and preventive action.

## Validation

You have completed this lab when:

- You can explain identity governance at scale.
- You can map security requirements to AWS security services.
- You can design audit evidence and finding response workflows.

## Review Questions

1. What is the difference between IAM policy and SCP?
2. Which service records API activity?
3. Which service aggregates security findings?
4. How can security findings trigger remediation?

## Cleanup

Delete any test findings, Config rules, EventBridge rules, SNS topics, test roles, secrets, and KMS aliases created for this lab.
