# Lab 01: CI/CD Pipeline Foundations

## Domain

SDLC Automation

## Objective

Design a CI/CD pipeline that moves application code from source control to a validated deployment.

## Scenario

A team wants to release a small web application on AWS. The team needs repeatable build, test, deployment, and validation stages.

## Tasks

### Task 1: Map the SDLC

1. List the SDLC stages used by the team.
2. Identify which stages should be automated.
3. Identify which stages require human approval.

Example:

```text
Plan -> Code -> Build -> Test -> Package -> Deploy -> Validate -> Operate
```

### Task 2: Design Pipeline Stages

Complete the table.

| Stage | AWS Service Option | Output |
| --- | --- | --- |
| Source | CodeCommit or external Git provider | Commit or pull request |
| Build | CodeBuild | Build output and logs |
| Test | CodeBuild | Test results |
| Artifact | S3, CodeArtifact, or ECR | Versioned artifact |
| Deploy | CodeDeploy, CloudFormation, SAM, ECS, or Lambda | Running workload |
| Validate | CloudWatch and synthetic tests | Health evidence |

### Task 3: Add Environment Strategy

1. Define development, test, staging, and production environments.
2. Decide whether each environment uses a separate account.
3. Define how promotion occurs from one environment to the next.
4. Decide where manual approval is required.

### Task 4: Secure Pipeline Secrets

1. Identify credentials or tokens required by the pipeline.
2. Choose Secrets Manager or Systems Manager Parameter Store.
3. Explain why secrets should not be stored in source code.
4. Define which IAM role can read each secret.

### Task 5: Define Validation Evidence

List evidence required before production release:

- Build succeeded.
- Unit tests passed.
- Security scan completed.
- Deployment completed.
- Health check passed.
- Rollback plan exists.

## Validation

You have completed this lab when:

- You can describe each CI/CD stage and its output.
- You can explain how artifacts move through a pipeline.
- You can identify where approvals and secrets belong.

## Review Questions

1. Why should deployment artifacts be versioned?
2. What is the difference between build and deploy stages?
3. When should a manual approval step be used?
4. Why are separate accounts useful for production isolation?

## Cleanup

No AWS resources are required for this design lab.
