# Lab 03: Infrastructure as Code with CloudFormation, SAM, and CDK

## Domain

Configuration Management and IaC

## Objective

Design reusable infrastructure as code components for AWS environments.

## Scenario

Your organization wants standardized network, compute, serverless, and monitoring resources. Teams should deploy these resources from version-controlled templates.

## Tasks

### Task 1: Compare IaC Options

| Tool | Best Fit |
| --- | --- |
| CloudFormation | Native AWS infrastructure templates |
| SAM | Serverless applications and Lambda APIs |
| CDK | Infrastructure expressed in programming languages |
| StackSets | Multi-account and multi-Region stack deployment |
| Service Catalog | Approved self-service products |

### Task 2: Define Reusable Components

Create a component list:

```text
VPC baseline
IAM role baseline
Lambda application module
CloudWatch alarm module
S3 logging bucket module
```

### Task 3: Plan Template Governance

1. Store templates in source control.
2. Run validation in CI.
3. Review changes through pull requests.
4. Add naming and tagging standards.
5. Detect drift after deployment.

### Task 4: Draft a Change Process

1. Developer proposes IaC change.
2. Pipeline validates syntax and policy.
3. Reviewer approves change.
4. Stack deploys to test.
5. Tests validate the environment.
6. Stack deploys to production with approval.

### Task 5: Identify Drift

Explain:

- What drift means.
- Why console changes can cause drift.
- How drift detection helps operations.
- When drift should be remediated immediately.

## Validation

You have completed this lab when:

- You can compare CloudFormation, SAM, CDK, StackSets, and Service Catalog.
- You can design reusable IaC components.
- You can explain change management and drift detection.

## Review Questions

1. When should StackSets be used?
2. Why should IaC templates be version-controlled?
3. What is configuration drift?
4. How does Service Catalog support governance?

## Cleanup

Delete any test stacks, generated templates, and deployment artifacts created for this lab.
