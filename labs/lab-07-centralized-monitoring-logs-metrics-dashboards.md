# Lab 07: Centralized Monitoring, Logs, Metrics, and Dashboards

## Domain

Monitoring and Logging

## Objective

Design centralized observability using logs, metrics, alarms, dashboards, and traces.

## Scenario

Operations teams need a single view of application and infrastructure health. The system must collect logs and metrics, detect abnormal behavior, and retain evidence for troubleshooting.

## Tasks

### Task 1: Define Observability Signals

| Signal | AWS Service | Example |
| --- | --- | --- |
| Metrics | CloudWatch Metrics | CPU, latency, 5xx errors |
| Logs | CloudWatch Logs | Application and system logs |
| Traces | AWS X-Ray | Request path across services |
| Events | EventBridge | State changes and operational events |
| Dashboards | CloudWatch Dashboards | Service health summary |

### Task 2: Plan Log Collection

1. Identify application logs.
2. Identify infrastructure logs.
3. Include CloudTrail logs.
4. Include VPC Flow Logs when needed.
5. Define retention and encryption requirements.

### Task 3: Create Metric Filters

Create plain-language filters:

```text
Count ERROR messages in application logs.
Count deployment failures.
Count unauthorized API calls.
Count queue backlog threshold breaches.
```

### Task 4: Design Alarms

| Alarm | Metric | Action |
| --- | --- | --- |
| High error rate | 5xx count | Notify SNS topic |
| Lambda throttling | Throttles | Notify and investigate concurrency |
| Queue backlog | ApproximateNumberOfMessagesVisible | Scale consumers or investigate failures |
| Deployment failed | Pipeline or deploy failure | Stop promotion and notify team |

### Task 5: Analyze Logs

Write sample questions for CloudWatch Logs Insights:

```text
Which requests failed in the last hour?
Which function has the highest error count?
Which deployment generated the first failure?
Which source IP caused repeated denied calls?
```

## Validation

You have completed this lab when:

- You can design centralized log and metric collection.
- You can define metric filters, alarms, and dashboards.
- You can explain when to use X-Ray and Logs Insights.

## Review Questions

1. What is the purpose of a metric filter?
2. Why should logs be encrypted and retained centrally?
3. How does X-Ray help with distributed systems?
4. Which alarms should stop a deployment?

## Cleanup

Delete any test dashboards, alarms, metric filters, log groups, and X-Ray test resources created for this lab.
