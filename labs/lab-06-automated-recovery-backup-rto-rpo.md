# Lab 06: Automated Recovery, Backup, RTO, and RPO

## Domain

Resilient Cloud Solutions

## Objective

Design automated recovery and backup strategies that meet RTO and RPO requirements.

## Scenario

The business requires recovery plans for application failure, data corruption, and Regional disruption. You must select recovery patterns and automate validation.

## Tasks

### Task 1: Define RTO and RPO

Complete the definitions.

| Term | Meaning | Example |
| --- | --- | --- |
| RTO | Maximum acceptable recovery time | Service restored within 1 hour |
| RPO | Maximum acceptable data loss | No more than 15 minutes of data loss |

### Task 2: Compare DR Strategies

| Strategy | Cost | Recovery Speed |
| --- | --- | --- |
| Backup and restore | Low | Slow |
| Pilot light | Low to medium | Medium |
| Warm standby | Medium | Faster |
| Multi-site active-active | High | Fastest |

### Task 3: Design Backup Coverage

1. Identify data stores.
2. Define backup frequency.
3. Define retention.
4. Define cross-Region copy requirements.
5. Choose AWS Backup where appropriate.

### Task 4: Automate Recovery Steps

Create a recovery runbook:

```text
Detect failure
Notify response team
Promote standby or restore backup
Update DNS or routing
Validate application health
Record recovery time and data point
```

### Task 5: Test Failover

1. Define a non-production failover test.
2. Identify health checks.
3. Measure actual recovery time.
4. Compare actual values with RTO and RPO.
5. Record lessons learned.

## Validation

You have completed this lab when:

- You can explain RTO and RPO.
- You can select a DR strategy from business requirements.
- You can design backup, restore, failover, and validation steps.

## Review Questions

1. Which DR strategy is usually cheapest?
2. Why must backups be tested?
3. How does Route 53 support failover?
4. What is the difference between backup retention and recovery point?

## Cleanup

Delete any test backup plans, recovery points, replicated buckets, and failover test records created for this lab.
