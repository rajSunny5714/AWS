# Amazon CloudWatch

![AWS](https://img.shields.io/badge/AWS-CloudWatch-orange?logo=amazon-aws&logoColor=white)
![Monitoring](https://img.shields.io/badge/Category-Monitoring-blue)
![Level](https://img.shields.io/badge/Level-Beginner-success)

## What is Amazon CloudWatch?

Amazon CloudWatch is a monitoring and observability service that helps you monitor AWS resources, applications, and infrastructure.

In simple words:

> CloudWatch helps you understand what is happening inside your cloud environment.

It collects metrics, logs, and events so you can monitor performance and identify operational problems.

## Why do we need CloudWatch?

CloudWatch helps you:

- Monitor EC2 CPU utilization.
- Collect application and system logs.
- Create alarms when metrics cross thresholds.
- Visualize resource performance using dashboards.
- Detect operational issues and troubleshoot failures.
- Automate actions based on monitoring data.

## How CloudWatch works

```text
AWS Resources / Applications
             |
             v
        CloudWatch
             |
    +--------+--------+
    |        |        |
    v        v        v
 Metrics    Logs    Events
    |        |        |
    v        v        v
 Alarms   Insights   Rules
    |
    v
Notifications / Actions
```

## Core components

### 1. CloudWatch Metrics

Metrics are numerical measurements collected over time.

Examples:

- EC2 CPU utilization
- Network traffic
- Lambda invocation count
- RDS database connections
- Custom application metrics

Example:

```text
EC2 Instance
     |
     v
CPU Utilization
     |
     v
CloudWatch Metric
     |
     v
Monitoring Dashboard
```

**Important:** EC2 memory usage and disk space usage are not collected by default. You can use the CloudWatch Agent to publish these metrics.

### 2. CloudWatch Logs

CloudWatch Logs stores and monitors log data from applications and supported AWS services.

Important terms:

- Log Group — a collection of log streams.
- Log Stream — a sequence of log events from a particular source.
- Log Event — an individual log record.
- Logs Insights — a query capability for analyzing log data.

Example:

```text
Spring Boot Application
          |
          v
     Application Logs
          |
          v
    CloudWatch Logs
          |
          v
    Logs Insights
```

### 3. CloudWatch Alarms

An alarm monitors a metric or supported query against a configured condition.

Example:

```text
EC2 CPU Utilization
          |
          v
     CloudWatch
          |
          v
CPU > 80% for 5 minutes
          |
          v
      Alarm State
          |
          v
     SNS Notification
```

Alarm states:

| State | Meaning |
|---|---|
| OK | Monitored condition is healthy |
| ALARM | Alarm condition is met |
| INSUFFICIENT_DATA | Not enough data to determine the state |

CloudWatch alarms can trigger configured actions, including SNS notifications and supported Auto Scaling actions.

### 4. CloudWatch Dashboards

Dashboards display monitoring information in a customizable visual interface.

Example:

```text
CloudWatch Dashboard
          |
   +------+------+ 
   |      |      |
   v      v      v
 CPU    Logs   Alarms
```

You can use dashboards to monitor multiple resources from one place.

### 5. CloudWatch Logs Insights

Logs Insights lets you query and analyze logs stored in CloudWatch Logs.

Example query:

```sql
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20
```

This query retrieves up to 20 recent log events containing `ERROR`.

## Spring Boot example

Suppose you deploy a Spring Boot application on EC2.

```text
Users
  |
  v
Application Load Balancer
  |
  v
EC2 + Spring Boot
  |
  +----> CloudWatch Metrics
  |
  +----> CloudWatch Logs
              |
              v
         Logs Insights
```

You can monitor:

- EC2 CPU utilization
- Application error logs
- API latency using custom metrics
- HTTP error counts
- Application memory usage through the CloudWatch Agent or custom metrics

For example, if CPU utilization remains above a configured threshold, an alarm can notify the operations team through Amazon SNS.

## CloudWatch vs CloudTrail

| Feature | CloudWatch | CloudTrail |
|---|---|---|
| Main purpose | Monitoring and observability | AWS account activity auditing |
| Data | Metrics, logs, alarms | API and account activity events |
| Example | EC2 CPU utilization | Who terminated an EC2 instance? |
| Use case | Performance troubleshooting | Security and compliance investigation |

Remember:

> CloudWatch monitors how resources and applications are performing. CloudTrail helps you investigate what actions were performed in AWS.

## Best practices

1. Create alarms for important operational metrics.
2. Configure appropriate log retention periods.
3. Use the CloudWatch Agent for additional system metrics.
4. Avoid logging passwords, access tokens, or sensitive personal data.
5. Use IAM roles to grant applications permission to publish monitoring data.
6. Monitor CloudWatch usage and costs.

## Interview questions

**1. What is Amazon CloudWatch?**

Amazon CloudWatch is an observability service used to monitor AWS resources and applications through metrics, logs, alarms, and dashboards.

**2. What is the difference between metrics and logs?**

Metrics are numerical measurements over time, while logs contain detailed event records.

**3. What is a CloudWatch alarm?**

A CloudWatch alarm evaluates a metric or supported query against a configured condition and can trigger actions.

**4. What is CloudWatch Logs Insights?**

It is a query capability for searching and analyzing log data stored in CloudWatch Logs.

**5. Does EC2 send memory metrics to CloudWatch by default?**

No. You need the CloudWatch Agent or another custom metric publishing mechanism.

**6. What is the difference between CloudWatch and CloudTrail?**

CloudWatch focuses on monitoring and observability, while CloudTrail records AWS account activity and API events.

## Quick revision

```text
Amazon CloudWatch
       |
       +-- Metrics
       +-- Logs
       +-- Alarms
       +-- Dashboards
       +-- Logs Insights
```

One-line interview answer:

Amazon CloudWatch is an AWS monitoring and observability service that collects metrics and logs, visualizes resource performance, and triggers alarms for operational issues.