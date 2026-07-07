# Lab 05: Highly Available and Scalable Workloads

## Domain

Resilient Cloud Solutions

## Objective

Design highly available and scalable workloads that meet business requirements.

## Scenario

A production application needs to serve users during AZ failures, traffic spikes, and partial service degradation. The architecture must avoid single points of failure.

## Tasks

### Task 1: Identify Single Points of Failure

Review the workload and list risks:

```text
Single EC2 instance
Single database instance
One NAT gateway
No load balancer health checks
Manual scaling
No cached static assets
```

### Task 2: Add High Availability

Map each risk to an improvement.

| Risk | Improvement |
| --- | --- |
| Single EC2 instance | Auto Scaling group across multiple AZs |
| Single database | Multi-AZ RDS or Aurora |
| One AZ dependency | Multi-AZ subnets |
| Manual routing | Load balancer health checks |
| Regional outage risk | Multi-Region design where required |

### Task 3: Plan Scaling

1. Select metrics for scaling.
2. Choose target tracking, step scaling, or scheduled scaling.
3. Include load balancer and container scaling options.
4. Explain how queues can absorb traffic spikes.

### Task 4: Compare Compute Patterns

| Pattern | Example Service | Scaling Consideration |
| --- | --- | --- |
| Instances | EC2 Auto Scaling | Capacity and launch templates |
| Containers | ECS or EKS | Service desired count and cluster capacity |
| Serverless | Lambda and API Gateway | Concurrency and downstream limits |
| Fargate | ECS on Fargate | Task count and service scaling |

### Task 5: Add Global Delivery

1. Use CloudFront for static or cached content.
2. Use Route 53 for DNS health checks and routing policies.
3. Consider cross-Region data replication where required.
4. Document cost and complexity tradeoffs.

## Validation

You have completed this lab when:

- You can identify single points of failure.
- You can propose Multi-AZ and multi-Region improvements.
- You can select appropriate scaling metrics and services.

## Review Questions

1. What is the difference between high availability and scalability?
2. Which services can run across multiple AZs?
3. Why should scaling be tied to meaningful metrics?
4. When does multi-Region architecture become necessary?

## Cleanup

Delete any test Auto Scaling groups, load balancers, target groups, ECS services, and Route 53 test records created for this lab.
