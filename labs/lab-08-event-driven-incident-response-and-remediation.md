# Lab 08: Event-Driven Incident Response and Remediation

## Domain

Incident and Event Response

## Objective

Build an event-driven incident response and remediation design using AWS events, notifications, and automation services.

## Scenario

The operations team wants automatic notification and controlled remediation when critical events occur, such as failed deployments, public S3 buckets, unhealthy instances, or service health events.

## Tasks

### Task 1: Identify Event Sources

| Event Source | Example Event |
| --- | --- |
| CloudTrail | IAM policy changed |
| AWS Health | Service event in Region |
| AWS Config | Resource noncompliant |
| CodePipeline | Deployment failed |
| CloudWatch Alarm | Error threshold breached |
| EventBridge | Event routing and matching |

### Task 2: Design Event Routing

1. Create an EventBridge rule pattern in plain language.
2. Define targets such as SNS, Lambda, SQS, Step Functions, or Systems Manager Automation.
3. Decide which events require human approval.
4. Decide which events can trigger automatic remediation.

### Task 3: Build a Remediation Workflow

Example workflow:

```text
Config detects public S3 bucket
EventBridge matches noncompliant resource event
SNS notifies operations team
Lambda or Systems Manager remediation blocks public access
CloudWatch logs remediation result
Ticket or incident record is updated
```

### Task 4: Add Safety Controls

1. Add allow lists for resources that should not be modified automatically.
2. Add dry-run mode for remediation.
3. Add approval for high-risk changes.
4. Log every remediation action.
5. Alert when remediation fails.

### Task 5: Troubleshoot an Incident

Use this incident flow:

1. Confirm the event source.
2. Collect logs and metrics.
3. Identify recent changes.
4. Review deployment history.
5. Run root cause analysis.
6. Document corrective and preventive actions.

## Validation

You have completed this lab when:

- You can map AWS events to response actions.
- You can design safe automated remediation.
- You can explain incident investigation and root cause analysis steps.

## Review Questions

1. Why is EventBridge useful for incident response?
2. Which events should notify humans before action?
3. What makes remediation automation risky?
4. What evidence is needed for root cause analysis?

## Cleanup

Delete any test EventBridge rules, SNS topics, SQS queues, Lambda functions, and Systems Manager automation documents created for this lab.
