# Blue/Green Deployment Strategy


---


| Author | Created on | Version | Last updated by | Last edited on | Pre Reviewer | L0 Reviewer | L1 Reviewer | L2 Reviewer |
|--------|------------|---------|-----------------|----------------|--------------|-------------|-------------|-------------|
| Mukesh Sharma | 25-05-2026 | v1.0 | Mukesh Sharma | 25-05-2026 |  | aniruddh sir | faisal sir | ashwani sir |


---

## Table of Contents

1. [Introduction](#1-introduction)
2. [What is Blue/Green Deployment?](#2-what-is-bluegreen-deployment)
3. [Detailed Workflow](#3-detailed-workflow)
4. [Advantages](#4-advantages)
5. [Challenges](#5-challenges)
6. [Practical Implementation Example](#6-practical-implementation-example)
7. [Conclusion](#7-conclusion)
8. [FAQ](#8-faq)
9. [Contact Information](#9-contact-information)
10. [References](#10-references)

---

## 1. Introduction

This document explains the **Blue/Green deployment strategy** — a release pattern that eliminates downtime and provides instant rollback by maintaining two identical production environments and switching traffic between them using an **Application Load Balancer (ALB)**.

---

## 2. What is Blue/Green Deployment?

Two identical environments — **Blue** (live) and **Green** (idle) — sit behind an ALB. New code is deployed to Green, tested, then the ALB shifts all traffic from Blue to Green. If issues arise, traffic is switched back to Blue in seconds.

| Term | Meaning |
|------|---------|
| **Blue** | Environment currently serving live traffic. |
| **Green** | Idle environment where the new version is deployed and validated. |

---

## 3. Detailed Workflow

| Step | Action | Traffic State |
|------|--------|---------------|
| 1 | Blue serves production (v1.0). Green is idle. | ALB → 100% Blue |
| 2 | Deploy v2.0 to Green ASG (update launch template, scale up). | ALB → 100% Blue |
| 3 | Run health checks and smoke tests against Green. | ALB → 100% Blue |
| 4 | Update ALB listener weights — Green 100%, Blue 0%. | ALB → 100% Green |
| 5 | Monitor Green (CloudWatch metrics, logs) for 15–30 min bake period. | ALB → 100% Green |
| 6a | **Issues found** → swap ALB weights back to Blue (instant rollback). | ALB → 100% Blue |
| 6b | **All healthy** → scale down / terminate Blue ASG. | ALB → 100% Green |

---

## 4. Advantages

| Advantage | Description |
|-----------|-------------|
| **Zero downtime** | ALB switches traffic instantly; users see no interruption. |
| **Instant rollback** | Swap ALB weights back to Blue in seconds — no redeployment. |
| **Safe testing** | Green is validated on real infrastructure before receiving live traffic. |
| **Reduced risk** | Blue stays untouched; a known-good environment is always available. |

---

## 5. Challenges

| Challenge | Mitigation |
|-----------|------------|
| **Double infrastructure cost** during deploy window | Scale idle environment to zero when not deploying; terminate after bake period. |
| **Database schema changes** must be backward-compatible | Use expand-and-contract migrations — never drop/rename columns in the same release. |
| **Stateful workloads** lose local state on switch | Externalize state to ElastiCache, RDS, or S3. |
| **In-flight requests** may be interrupted | Enable ALB connection draining (deregistration delay ~300s). |

---

## 6. Practical Implementation Example

**Setup:** One ALB, two target groups (`app-blue-tg`, `app-green-tg`), two ASGs with separate launch templates.

**Deploy and switch traffic:**

```bash
# Update Green launch template with new AMI
aws ec2 create-launch-template-version \
  --launch-template-id lt-0abcd1234green \
  --source-version 1 \
  --launch-template-data '{"ImageId":"ami-NEW_VERSION"}'

# Scale up Green ASG
aws autoscaling set-desired-capacity \
  --auto-scaling-group-name app-green-asg \
  --desired-capacity 2

# Wait for Green targets to be healthy
aws elbv2 wait target-in-service \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/app-green-tg/abcdef

# Switch ALB traffic to Green
aws elbv2 modify-listener \
  --listener-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:listener/app/my-alb/abc/def \
  --default-actions '[{
    "Type": "forward",
    "ForwardConfig": {
      "TargetGroups": [
        {"TargetGroupArn": "arn:aws:...app-blue-tg/...", "Weight": 0},
        {"TargetGroupArn": "arn:aws:...app-green-tg/...", "Weight": 100}
      ]
    }
  }]'
```

**Rollback:** Run the same `modify-listener` command with Blue weight set to 100 and Green to 0.

---

## 7. Conclusion

Blue/Green deployment provides **zero-downtime releases with instant rollback** by maintaining two environments behind an ALB. Deploy to idle, validate, switch. The main trade-off is temporary double infrastructure cost, mitigated by scaling idle environments to zero. Database schema changes must remain backward-compatible to preserve rollback capability.

---

## 8. FAQ

- **How is Blue/Green different from Canary?**
  Blue/Green switches **all traffic at once**. Canary routes a **small percentage** first and increases gradually. Blue/Green is simpler; Canary has a smaller blast radius.

- **What about the database during a switch?**
  Both environments share the **same database** (e.g. RDS). Schema changes must be backward-compatible so both versions can coexist.

- **How long to keep Blue after switching?**
  Keep Blue alive for a **30–60 minute bake period** for monitoring and quick rollback, then terminate.

---

## 9. Contact Information

| Name | Email Address |
|------|----------------|
| Mukesh kumar Sharma | msmukeshkumarsharma95@gmail.com |

---

## 10. References

| Link | Description |
|------|-------------|
| [AWS Blue/Green Deployments](https://docs.aws.amazon.com/whitepapers/latest/blue-green-deployments/welcome.html) | AWS whitepaper on Blue/Green patterns. |
| [ALB Weighted Target Groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html) | ALB listener rules and weighted forwarding. |

---
