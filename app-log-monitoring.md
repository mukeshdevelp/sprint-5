# Alerting Rules for Application Logs Monitoring


---


| Author | Created on | Version | Last updated by | Last edited on | Pre Reviewer | L0 Reviewer | L1 Reviewer | L2 Reviewer |
|--------|------------|---------|-----------------|----------------|--------------|-------------|-------------|-------------|
| Mukesh Sharma | 25-05-2026 | v1.0 | Mukesh Sharma | 25-05-2026 |  | aniruddh sir | faisal sir | ashwani sir |


---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Log-Based Alerting Overview](#2-log-based-alerting-overview)
3. [Severity Levels](#3-severity-levels)
4. [Alert Rules](#4-alert-rules)
5. [Notification Channels](#5-notification-channels)
6. [Escalation Process](#6-escalation-process)
7. [Conclusion](#7-conclusion)
8. [FAQ](#8-faq)
9. [Contact Information](#9-contact-information)
10. [References](#10-references)

---

## 1. Introduction

This document defines the **alerting rules** for monitoring application logs in the OTMS stack running on AWS. It specifies what log patterns trigger alerts, how severity levels are classified, which notification channels are used, and the escalation process when alerts are not acknowledged within expected timeframes.

---

## 2. Log-Based Alerting Overview

Application logs are shipped from EC2 instances to **CloudWatch Logs**. **Metric filters** scan incoming log lines for specific patterns (e.g. `ERROR`, `OOMKilled`, `Connection refused`) and emit custom CloudWatch metrics. **CloudWatch Alarms** evaluate those metrics against thresholds and send notifications via **SNS**.

```
App Instance                CloudWatch Logs           CloudWatch Alarms         Notification
───────────                ────────────────          ─────────────────         ────────────
stdout/stderr  ──agent──►  Log Group        ──metric filter──►  Alarm   ──SNS──►  Slack / Email
                           /otms/dev/app                        (threshold)       PagerDuty
```

---

## 3. Severity Levels

| Severity | Definition | Response Time | Example |
|----------|-----------|---------------|---------|
| **P1 — Critical** | Application is down or data loss is occurring. Immediate action required. | ≤ 5 minutes | `FATAL` errors, OOM kills, all health checks failing. |
| **P2 — High** | Major feature is broken or error rate is spiking. Users are impacted. | ≤ 15 minutes | Repeated `ERROR` logs (> 20/min), database connection failures. |
| **P3 — Medium** | Degraded performance or non-critical errors. Limited user impact. | ≤ 1 hour | Elevated `WARN` logs, slow query warnings, retry storms. |
| **P4 — Low** | Informational anomaly. No immediate user impact. | Next business day | Deprecation warnings, non-critical dependency timeouts. |

---

## 4. Alert Rules

Each rule defines a **log pattern**, the **metric filter** that detects it, and the **alarm threshold** that triggers a notification.

### 4.1 Critical (P1) Alerts

| Rule | Log Pattern | Metric Filter | Alarm Threshold |
|------|------------|---------------|-----------------|
| Application crash | `FATAL` or `panic` or `Shutting down` | Count of FATAL lines | ≥ 1 in 1 minute |
| Out of memory | `OOMKilled` or `java.lang.OutOfMemoryError` | Count of OOM lines | ≥ 1 in 1 minute |
| All health checks failing | `Health check failed` across all targets | Unhealthy host count = total hosts | Sustained for 2 minutes |

### 4.2 High (P2) Alerts

| Rule | Log Pattern | Metric Filter | Alarm Threshold |
|------|------------|---------------|-----------------|
| Error spike | `level=ERROR` or `"severity":"ERROR"` | Count of ERROR lines per minute | > 20/min for 3 consecutive minutes |
| Database connection failure | `Connection refused` or `ECONNREFUSED` to DB host | Count of DB connection errors | > 5 in 2 minutes |
| Unhandled exception | `Exception` + stack trace pattern | Count of exception lines | > 10/min for 3 minutes |

### 4.3 Medium (P3) Alerts

| Rule | Log Pattern | Metric Filter | Alarm Threshold |
|------|------------|---------------|-----------------|
| Warning spike | `level=WARN` or `"severity":"WARN"` | Count of WARN lines per minute | > 50/min for 5 minutes |
| Slow queries | `slow query` or `duration > 2000ms` | Count of slow query lines | > 10/min for 5 minutes |
| Retry storms | `retry attempt` or `retrying` | Count of retry lines | > 30/min for 5 minutes |

### 4.4 Low (P4) Alerts

| Rule | Log Pattern | Metric Filter | Alarm Threshold |
|------|------------|---------------|-----------------|
| Deprecation warning | `deprecated` or `will be removed` | Count of deprecation lines | > 50 in 1 hour |
| Non-critical timeout | `timeout` to non-critical service | Count of timeout lines | > 20 in 1 hour |

---

## 5. Notification Channels

| Severity | Primary Channel | Secondary Channel | SNS Topic |
|----------|----------------|-------------------|-----------|
| **P1 — Critical** | PagerDuty (phone call + push) | Slack `#otms-critical` | `otms-alerts-critical` |
| **P2 — High** | Slack `#otms-alerts` | Email to on-call DL | `otms-alerts-high` |
| **P3 — Medium** | Slack `#otms-alerts` | — | `otms-alerts-medium` |
| **P4 — Low** | Email digest (daily) | — | `otms-alerts-low` |

All SNS topics are configured as CloudWatch Alarm actions. PagerDuty integrates via an SNS → PagerDuty Events API subscription.

---

## 6. Escalation Process

If an alert is not acknowledged within the defined response time, it escalates to the next level.

| Time Since Alert | Action | Who |
|------------------|--------|-----|
| **0 min** | Alert fires → notification to primary channel. | On-call engineer |
| **Response time exceeded** (e.g. 5 min for P1) | Auto-escalate → notify secondary channel + team lead. | Team lead |
| **2× response time** (e.g. 10 min for P1) | Escalate to engineering manager + incident bridge opened. | Engineering manager |
| **3× response time** (e.g. 15 min for P1) | Escalate to VP/Director of engineering. | Senior leadership |

### Escalation flow

```
Alert fires
    │
    ▼
On-call engineer notified (Slack / PagerDuty)
    │
    ├── Acknowledged within SLA ──► Investigate & resolve
    │
    └── NOT acknowledged
            │
            ▼
        Team lead notified
            │
            ├── Acknowledged ──► Investigate & resolve
            │
            └── NOT acknowledged
                    │
                    ▼
                Engineering manager notified
                Incident bridge opened
```

---

## 7. Conclusion

Application log monitoring for the OTMS stack relies on **CloudWatch Logs metric filters** to detect error patterns and **CloudWatch Alarms** to trigger notifications. Alerts are classified into four severity levels (P1–P4), each with defined response times, notification channels, and escalation paths. P1/P2 alerts target PagerDuty and Slack for immediate response; P3/P4 alerts use Slack and email digests. If an alert is not acknowledged within its SLA, it automatically escalates through team lead, engineering manager, and senior leadership.

---

## 8. FAQ

- **How do I create a metric filter for a new log pattern?**
  Define a filter pattern on the CloudWatch Log Group (e.g. `{ $.level = "ERROR" }` for JSON logs or a text pattern like `[ERROR]`), assign it a metric name and namespace, then create a CloudWatch Alarm on that metric.

- **What if an alert is a false positive?**
  Acknowledge the alert, document it, and adjust the threshold or filter pattern to reduce noise. If a pattern fires frequently without real impact, consider downgrading its severity or adding a longer evaluation period.

- **How are logs shipped from instances to CloudWatch?**
  The **CloudWatch Agent** is installed on each EC2 instance via the launch template user data or Ansible. It reads application log files and streams them to the configured CloudWatch Log Group.

---

## 9. Contact Information

| Name | Email Address |
|------|----------------|
| Mukesh kumar Sharma | msmukeshkumarsharma95@gmail.com |

---

## 10. References

| Link | Description |
|------|-------------|
| [CloudWatch Logs Metric Filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html) | Creating metric filters on log groups. |
| [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) | Setting up alarms and SNS notifications. |
| [PagerDuty + CloudWatch Integration](https://support.pagerduty.com/docs/aws-cloudwatch-integration-guide) | Connecting CloudWatch alarms to PagerDuty. |

---
