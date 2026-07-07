# Lab 10: Capstone: AWS DevOps Engineer Readiness

## Domain

Capstone

## Objective

Create an end-to-end AWS DevOps design that combines SDLC automation, IaC, resilience, monitoring, incident response, security, and compliance.

## Scenario

A company is modernizing its application delivery platform. The platform must support multi-account environments, CI/CD, infrastructure as code, secure artifacts, automated operations, resilient workloads, centralized monitoring, incident response, and audit evidence.

## Tasks

### Task 1: Capture Requirements

The platform must:

1. Support development, test, staging, and production environments.
2. Deploy infrastructure from version-controlled templates.
3. Build and test application code automatically.
4. Store artifacts securely.
5. Support blue-green or canary deployments.
6. Scale under variable traffic.
7. Recover from failures within agreed RTO and RPO.
8. Collect logs, metrics, traces, and events centrally.
9. Trigger notification and remediation workflows.
10. Enforce security and compliance guardrails.

### Task 2: Select Services

| Requirement | Service Choice |
| --- | --- |
| Source and pipeline | CodePipeline, CodeBuild, Git provider |
| Artifacts | S3, CodeArtifact, ECR |
| IaC | CloudFormation, SAM, CDK, StackSets |
| Account governance | Organizations, Control Tower, SCPs |
| Operations | Systems Manager, Config |
| Compute | EC2, ECS, EKS, Lambda, Fargate |
| Resilience | Auto Scaling, ELB, Route 53, AWS Backup |
| Observability | CloudWatch, X-Ray, CloudTrail |
| Events and remediation | EventBridge, SNS, SQS, Lambda, Step Functions |
| Security | IAM, KMS, GuardDuty, Inspector, Security Hub |

### Task 3: Draw the Operating Model

Create a diagram or written flow that shows:

```text
Developer commit
Pipeline build and tests
Artifact created
IaC deploys infrastructure
Application deploys with safe strategy
Health checks and alarms validate release
Events trigger incident response
Security findings flow to central monitoring
```

### Task 4: Add Control Points

1. Pull request review.
2. Automated tests.
3. Security scan.
4. Manual production approval.
5. Rollback alarm.
6. Drift detection.
7. Compliance finding alert.
8. Post-incident review.

### Task 5: Complete Readiness Checklist

Mark each topic as ready, needs review, or needs practice.

| Topic | Status |
| --- | --- |
| CI/CD pipeline design |  |
| Automated testing |  |
| Artifact repositories |  |
| Deployment strategies |  |
| CloudFormation, SAM, CDK, StackSets |  |
| Organizations, Control Tower, SCPs |  |
| Systems Manager and Config |  |
| High availability and scaling |  |
| Backup, RTO, and RPO |  |
| CloudWatch, X-Ray, CloudTrail |  |
| EventBridge incident response |  |
| IAM, KMS, GuardDuty, Inspector, Security Hub |  |

### Task 6: Present the Design

Prepare a five-minute explanation covering:

1. Delivery pipeline.
2. Infrastructure automation.
3. Operations automation.
4. Resilience and recovery.
5. Monitoring and incident response.
6. Security and compliance.

## Validation

You have completed this lab when:

- You can connect every design decision to one of the exam domains.
- You can explain failure handling and rollback.
- You can identify monitoring and audit evidence.
- You have a personal revision list.

## Review Questions

1. Which services support CI/CD automation?
2. Which services support centralized governance?
3. Which controls prevent unsafe deployments?
4. Which services provide evidence during incidents?

## Cleanup

Delete all capstone resources created in the AWS account, including stacks, pipelines, build projects, artifact repositories, functions, queues, topics, event rules, dashboards, alarms, secrets, and test roles.
