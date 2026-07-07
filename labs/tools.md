# Lab Tools and Setup

## Required Tools

- AWS account or instructor-provided sandbox
- AWS CLI v2
- Git
- AWS SAM CLI
- Docker Desktop or compatible container runtime
- Python 3.11 or Node.js 20 LTS
- Visual Studio Code or equivalent editor

## AWS CLI Setup

Configure a named profile.

```bash
aws configure --profile c1391
```

Validate identity.

```bash
aws sts get-caller-identity --profile c1391
```

Set default lab variables.

```bash
export AWS_PROFILE=c1391
export AWS_REGION=ap-southeast-1
```

For Windows PowerShell:

```powershell
$env:AWS_PROFILE = "c1391"
$env:AWS_REGION = "ap-southeast-1"
```

## Suggested Naming Standard

```text
c1391-<learner-prefix>-<service>-<purpose>
```

Examples:

```text
c1391-learner01-codebuild-app
c1391-learner01-cfn-baseline
c1391-learner01-cw-errors
```

## Cost Control

1. Use only the assigned Region.
2. Delete lab stacks and test resources after each session.
3. Avoid creating large compute, NAT gateway, or high-throughput resources unless the instructor confirms.
4. Use design walkthroughs for multi-account or multi-Region services if sandbox permissions are limited.
5. Review CloudFormation stacks before leaving the lab.

## Common Validation Commands

```bash
aws sts get-caller-identity
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE
aws cloudwatch describe-alarms
aws logs describe-log-groups
```

## Cleanup Commands

Delete a CloudFormation stack:

```bash
aws cloudformation delete-stack --stack-name <stack-name>
```

List S3 buckets:

```bash
aws s3 ls
```

List Lambda functions:

```bash
aws lambda list-functions --query "Functions[].FunctionName"
```

## Notes for Learners Without Live AWS Access

If live AWS access is unavailable:

1. Complete the design tables.
2. Draft the AWS CLI commands you would run.
3. Explain expected outputs.
4. Complete the validation and review questions.
5. Record exam decision points.
