# Lab 04: Multi-Account Automation and Systems Manager Operations

## Domain

Configuration Management and IaC

## Objective

Plan multi-account automation, account baselines, configuration management, and operational tasks with AWS Systems Manager and AWS Config.

## Scenario

The organization operates multiple AWS accounts for development, testing, security, and production. Each account needs baseline guardrails, patching, inventory, and compliance checks.

## Tasks

### Task 1: Design an Account Structure

Create a simple AWS Organizations design.

```text
Root
  Security OU
  Shared Services OU
  Workloads OU
    Dev
    Test
    Prod
```

### Task 2: Apply Guardrails

1. Define one SCP that prevents disabling CloudTrail.
2. Define one SCP that restricts Regions.
3. Explain how SCPs differ from IAM permissions.
4. Explain why SCPs do not grant permissions by themselves.

### Task 3: Plan Account Provisioning

1. Identify baseline resources for every new account.
2. Include logging, Config, IAM roles, and network baselines.
3. Choose Control Tower, Organizations automation, or StackSets.
4. Define evidence that account onboarding succeeded.

### Task 4: Plan Systems Manager Operations

Map tasks to Systems Manager capabilities.

| Task | Systems Manager Capability |
| --- | --- |
| Collect instance inventory | Inventory |
| Patch operating systems | Patch Manager |
| Run commands across instances | Run Command |
| Execute remediation workflow | Automation |
| Store configuration values | Parameter Store |
| Track operational issues | OpsCenter |

### Task 5: Add AWS Config Rules

1. Define a rule for encrypted S3 buckets.
2. Define a rule for required tags.
3. Define a remediation action.
4. Explain when remediation should require approval.

## Validation

You have completed this lab when:

- You can describe a multi-account structure.
- You can explain SCPs, account baselines, and StackSets.
- You can map Systems Manager capabilities to operational tasks.
- You can design Config rules and remediation.

## Review Questions

1. What does an SCP control?
2. Which service supports automated account landing zones?
3. How does Systems Manager help with fleet operations?
4. When should automated remediation be avoided?

## Cleanup

Delete any temporary Config rules, Automation documents, parameters, and test roles created for this lab.
