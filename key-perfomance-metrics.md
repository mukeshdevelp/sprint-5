# Key Performance Metrics and Requirements for Application Monitoring


---


| Author | Created on | Version | Last updated by | Last edited on | Pre Reviewer | L0 Reviewer | L1 Reviewer | L2 Reviewer |
|--------|------------|---------|-----------------|----------------|--------------|-------------|-------------|-------------|
| Mukesh Sharma | 25-05-2026 | v1.0 | Mukesh Sharma | 25-05-2026 |  | aniruddh sir | faisal sir | ashwani sir |


---

## Table of Contents

1. [Introduction](#1-introduction)
2. [What is Application Monitoring?](#2-what-is-application-monitoring)
3. [Key Performance Metrics](#3-key-performance-metrics)
4. [Metric Definitions, Thresholds, and Alerts](#4-metric-definitions-thresholds-and-alerts)
5. [Monitoring Requirements](#5-monitoring-requirements)
6. [Conclusion](#6-conclusion)
7. [FAQ](#7-faq)
8. [Contact Information](#8-contact-information)
9. [References](#9-references)

---

## 1. Introduction

This document identifies the **critical application performance metrics** required to monitor the health, availability, and performance of the OTMS application stack running on AWS. It defines each metric, sets recommended thresholds, and outlines the monitoring requirements to ensure issues are detected and resolved before they affect end users.

---

## 2. What is Application Monitoring?

Application monitoring is the continuous collection and analysis of metrics, logs, and traces from application components to detect performance degradation, errors, and outages. Effective monitoring answers three questions:

| Question | What It Tracks |
|----------|----------------|
| **Is the app available?** | Uptime, health check pass rate, HTTP success rate. |
| **Is the app performing well?** | Response latency, throughput, queue depth. |
| **Is the app healthy internally?** | CPU, memory, disk, error rates, JVM/runtime metrics. |

---

## 3. Key Performance Metrics

Metrics are grouped into four categories.

### 3.1 Availability Metrics

| Metric | Definition |
|--------|------------|
| **Uptime / Availability %** | Percentage of time the application responds successfully to health checks. |
| **Health Check Pass Rate** | Ratio of successful ALB health checks to total checks per target. |
| **HTTP 5xx Rate** | Number of server-side errors (500–599) per minute returned by the application. |

### 3.2 Latency Metrics

| Metric | Definition |
|--------|------------|
| **Response Time (p50)** | Median response time — 50% of requests are faster than this. |
| **Response Time (p95)** | 95th percentile — only 5% of requests are slower than this. |
| **Response Time (p99)** | 99th percentile — captures tail latency experienced by the slowest 1% of requests. |

### 3.3 Throughput and Saturation Metrics

| Metric | Definition |
|--------|------------|
| **Requests Per Second (RPS)** | Total number of HTTP requests handled per second. |
| **CPU Utilization** | Percentage of allocated CPU consumed by the application instance. |
| **Memory Utilization** | Percentage of allocated RAM consumed by the application instance. |
| **Disk I/O Utilization** | Percentage of disk read/write capacity in use (relevant for database hosts). |
| **Active Connection Count** | Number of concurrent connections to the ALB or application port. |

### 3.4 Error Metrics

| Metric | Definition |
|--------|------------|
| **Error Rate (%)** | Percentage of total requests resulting in 4xx or 5xx responses. |
| **Application Exception Count** | Number of unhandled exceptions or stack traces logged per minute. |
| **Unhealthy Host Count** | Number of targets in an ALB target group failing health checks. |

---

## 4. Metric Definitions, Thresholds, and Alerts

| Metric | Healthy | Warning Threshold | Critical Threshold | Alert Action |
|--------|---------|--------------------|--------------------|--------------|
| **Availability %** | ≥ 99.9% | < 99.9% | < 99.5% | Page on-call engineer. |
| **Health Check Pass Rate** | 100% | < 100% for 2 min | Any target unhealthy > 5 min | Auto-replace instance (ASG). |
| **HTTP 5xx Rate** | < 1/min | > 5/min for 3 min | > 20/min for 1 min | Trigger rollback evaluation. |
| **Response Time (p50)** | < 200 ms | > 300 ms | > 500 ms | Investigate slow queries/services. |
| **Response Time (p95)** | < 500 ms | > 800 ms | > 1500 ms | Scale out or optimize code. |
| **Response Time (p99)** | < 1 s | > 2 s | > 5 s | Review tail latency causes. |
| **CPU Utilization** | < 60% | > 70% for 5 min | > 85% for 3 min | ASG scale-out policy triggers. |
| **Memory Utilization** | < 70% | > 80% for 5 min | > 90% for 3 min | Investigate memory leaks. |
| **Disk I/O Utilization** | < 60% | > 75% for 5 min | > 90% for 3 min | Upgrade volume type/size. |
| **Error Rate (%)** | < 1% | > 2% for 3 min | > 5% for 1 min | Page on-call; evaluate rollback. |
| **Unhealthy Host Count** | 0 | ≥ 1 for 2 min | ≥ 2 for 2 min | ASG replaces; alert on-call. |
| **Active Connections** | < 80% of max | > 80% of max | > 95% of max | Scale out or increase limits. |

---

## 5. Monitoring Requirements

### 5.1 Data Collection

| Requirement | Details |
|-------------|---------|
| **Infrastructure metrics** | Collected via CloudWatch (EC2, ALB, ASG built-in metrics). No agent needed for CPU, network, disk at instance level. |
| **Application-level metrics** | Collected via CloudWatch Agent or Prometheus exporters on each instance (memory, custom app metrics, JVM stats). |
| **Logs** | Application logs shipped to CloudWatch Logs (or an ELK/OpenSearch stack). Structured JSON logging preferred. |
| **Collection interval** | Metrics at **60-second** granularity minimum; **10-second** for latency-sensitive services. |

### 5.2 Alerting

| Requirement | Details |
|-------------|---------|
| **Alert channels** | CloudWatch Alarms → SNS → Slack/email/PagerDuty. |
| **Severity levels** | **Warning** (investigate within 30 min) and **Critical** (respond within 5 min). |
| **Auto-remediation** | ASG health-check-based replacement for unhealthy instances. Scale-out policies triggered by CPU/memory alarms. |
| **Alert suppression** | Use composite alarms or evaluation periods to avoid flapping (e.g. 3 consecutive breaches before firing). |

### 5.3 Dashboards

| Requirement | Details |
|-------------|---------|
| **Overview dashboard** | Single pane showing availability %, p95 latency, error rate, and RPS for all services. |
| **Per-service dashboard** | Detailed view per microservice — CPU, memory, latency percentiles, 5xx count, connection count. |
| **Infrastructure dashboard** | ASG instance count, ALB healthy/unhealthy hosts, target group response times. |
| **Tool** | CloudWatch Dashboards (native) or Grafana connected to CloudWatch/Prometheus as data source. |

### 5.4 Retention

| Data Type | Retention |
|-----------|-----------|
| High-resolution metrics (10 s) | 3 hours |
| Standard metrics (60 s) | 15 days |
| Aggregated metrics (5 min) | 63 days |
| Logs | 30–90 days (configurable per log group) |

---

## 6. Conclusion

Monitoring the OTMS application requires tracking **availability** (uptime, health checks, 5xx rate), **latency** (p50/p95/p99), **throughput and saturation** (RPS, CPU, memory, disk), and **errors** (error rate, exceptions, unhealthy hosts). Each metric has defined **healthy, warning, and critical thresholds** that trigger alerts via CloudWatch Alarms and SNS. Infrastructure metrics come from CloudWatch natively; application-level metrics require the CloudWatch Agent or Prometheus. Dashboards provide real-time visibility, and auto-remediation (ASG replacement, scale-out policies) handles common failure scenarios without manual intervention.

---

## 7. FAQ

- **Why monitor p95 and p99 instead of just average latency?**
  Averages hide outliers. A p95 of 800 ms means 5% of users wait longer — that could be thousands of requests. Percentiles reveal the experience of the slowest users, which averages mask.

- **What is the difference between CloudWatch Agent and built-in EC2 metrics?**
  Built-in metrics cover CPU, network, and disk I/O at the hypervisor level. The CloudWatch Agent runs inside the instance and collects **memory utilization**, **disk space**, and **custom application metrics** that the hypervisor cannot see.

- **How do I monitor application-specific metrics (e.g. queue depth, cache hit ratio)?**
  Instrument the application to emit custom CloudWatch metrics using the AWS SDK (`PutMetricData`) or expose a Prometheus `/metrics` endpoint and scrape it with a Prometheus server or the CloudWatch Agent's Prometheus plugin.

---

## 8. Contact Information

| Name | Email Address |
|------|----------------|
| Mukesh kumar Sharma | msmukeshkumarsharma95@gmail.com |

---

## 9. References

| Link | Description |
|------|-------------|
| [Amazon CloudWatch Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html) | CloudWatch metrics collection and usage. |
| [CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html) | Installing and configuring the CloudWatch Agent. |
| [ALB Access Logs and Monitoring](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-monitoring.html) | ALB metrics, access logs, and request tracing. |
| [Google SRE — Monitoring](https://sre.google/sre-book/monitoring-distributed-systems/) | Industry reference on the four golden signals. |

---
