# Lab 02: Automated Testing, Artifacts, and Deployment Strategies

## Domain

SDLC Automation

## Objective

Plan automated testing, artifact management, and deployment strategies for instance, container, and serverless workloads.

## Scenario

The team needs to improve deployment quality. Releases should include automated tests, secure artifacts, and a deployment strategy that supports rollback.

## Tasks

### Task 1: Select Test Types

Complete the test matrix.

| Test Type | Pipeline Stage | Purpose |
| --- | --- | --- |
| Unit test | Build | Validate functions and classes |
| Integration test | Test | Validate service interactions |
| Security scan | Build or test | Detect vulnerable dependencies |
| Load test | Pre-production | Measure performance under load |
| Smoke test | Post-deploy | Confirm basic production health |

### Task 2: Choose Artifact Repositories

| Artifact | AWS Repository Option |
| --- | --- |
| Build zip file | S3 |
| Application package | CodeArtifact |
| Container image | ECR |
| AMI | EC2 Image Builder and AMI catalog |

### Task 3: Compare Deployment Strategies

| Strategy | Best Fit | Rollback Consideration |
| --- | --- | --- |
| In-place | Simple EC2 update | May affect existing hosts |
| Rolling | Fleet update | Partial capacity during update |
| Blue-green | Separate environments | Requires traffic shift |
| Canary | Small traffic sample | Requires monitoring alarms |
| All-at-once | Low-risk workloads | Highest blast radius |

### Task 4: Add Deployment Health Checks

1. Define application health checks.
2. Define infrastructure health checks.
3. Define CloudWatch alarms for rollback.
4. Decide which metric should block production release.

### Task 5: Troubleshoot Failed Deployment

Given a failed deployment:

1. Check build logs.
2. Check artifact version.
3. Check deployment role permissions.
4. Check CodeDeploy or service events.
5. Check application logs.
6. Decide whether to roll back or fix forward.

## Validation

You have completed this lab when:

- You can place tests at the correct pipeline stage.
- You can choose a repository for each artifact type.
- You can compare deployment strategies and rollback triggers.

## Review Questions

1. Why are smoke tests useful after deployment?
2. What is the difference between CodeArtifact and ECR?
3. When should canary deployment be selected?
4. What evidence should you inspect when a deployment fails?

## Cleanup

Delete any temporary artifact repositories, build projects, and deployment applications created for this lab.
