# Observability-as-a-Service — Capstone Project
**Centralized Monitoring, Logging, and Automated Response for a Multi-Tier Application**
 


---

## Project Overview

This capstone implements a production-style observability layer for a three-tier AWS application serving Kenyan customers. The system collects and centralizes logs and metrics across the web tier (EC2 + Apache), application tier (ECS Fargate), and data tier (RDS MySQL), triggers automated responses to operational events, and provides a unified CloudWatch Dashboard for operations and auditors.

---

## Architecture Summary

```
Web Tier (EC2 + Apache)
        │ CloudWatch Agent
        ▼
Application Tier (ECS Fargate)
        │ awslogs driver
        ▼
  CloudWatch Logs ──► Kinesis Firehose ──► S3 (long-term archive)
        │
        ▼
  CloudWatch Alarms
        │
        ▼
  EventBridge Rule
        │
        ▼
  Lambda (remediation) ──► ECS restart / SNS email alert
```

---

## Screenshot Evidence

### Step 1 — IAM & EC2 Setup

#### SS-01 — EC2 Instance with IAM Role Attached
> **Location:** EC2 → Instances → capstone-web-tier → Security tab  
> **Proves:** Instance launched with CloudWatchAgentEC2Profile attached from the start

![SS-01 EC2 IAM Role](./screenshots/SS-01_EC2_Instance_IAMRole_Attached.png)

---

### Step 2 — CloudWatch Agent & Custom Metrics

#### SS-02 — Custom EC2 Metrics in CloudWatch
> **Location:** CloudWatch → Metrics → All metrics → CapstoneApp/EC2  
> **Proves:** CloudWatch Agent is running and shipping cpu_usage, mem_used_percent, and disk used_percent

![SS-02 Custom EC2 Metrics](./screenshots/SS-02_CW_Custom_EC2_Metrics.png)

---

### Step 3 — Centralized Log Groups

#### SS-03 — All Log Groups Across All Tiers
> **Location:** CloudWatch → Logs → Log groups (filtered by /webserver and /ecs)  
> **Proves:** /webserver/access, /webserver/errors, and /ecs/capstone-app log groups exist

![SS-03 Log Groups](./screenshots/SS-03_CW_LogGroups_All_Tiers.png)

---

### Step 4 — ECS Fargate Log Configuration

#### SS-04 — ECS Task Definition with Log Config
> **Location:** ECS → Clusters → capstone-cluster → Tasks → running task → Containers section  
> **Proves:** Fargate task uses awslogs driver pointing to /ecs/capstone-app log group

![SS-04 ECS Task Log Config](./screenshots/SS-04_ECS_TaskDef_LogConfig.png)

---

### Step 6 — Kinesis Firehose Delivery Stream

#### SS-06 — Kinesis Firehose Stream Active
> **Location:** Kinesis → Data Firehose → capstone-log-stream  
> **Proves:** Delivery stream is ACTIVE, destination is S3 bucket capstone-logs-803871049728, compression GZIP

![SS-07 Kinesis Firehose Stream](./screenshots/SS-07_Kinesis_Firehose_Stream.png)

---

### Step 7 — Logs Insights Saved Query

#### SS-07 — Saved Error Spike Detection Query
> **Location:** CloudWatch → Logs → Logs Insights → Saved queries  
> **Proves:** Query named "Error spike detection" is saved and reusable

![SS-09 Logs Insights Saved Query](./screenshots/SS-09_LogsInsights_Saved_Query.png)

**Query used:**
```
fields @timestamp, @message
| filter @message like /error/
| stats count(*) as ErrorCount by bin(5m)
| sort ErrorCount desc
```

---

### Step 8 — ECS CPU Alarm

#### SS-11 — ECS-CPU-High Alarm
> **Location:** CloudWatch → Alarms → ECS-CPU-High  
> **Proves:** Alarm configured on CPUUtilization > 80% for ECS cluster capstone-cluster

![SS-11 ECS CPU Alarm](./screenshots/SS-11_Alarm_ECS_CPU.png)

---

### Step 9 — ALB / ECS Memory Alarm

#### SS-12 — ECS-Memory-High Alarm
> **Location:** CloudWatch → Alarms → ECS-Memory-High  
> **Proves:** Alarm configured on MemoryUtilization > 80% for ECS cluster

![SS-12 ECS Memory Alarm](./screenshots/SS-12_Alarm_ALB_5xx.png)

---

### Step 13 — Error Count Alarm

#### SS-13 — App-ErrorCount-High Alarm
> **Location:** CloudWatch → Alarms → App-ErrorCount-High  
> **Proves:** Alarm configured on custom ErrorCount metric > 10 in 5 minutes

![SS-13 Error Count Alarm](./screenshots/SS-13_Alarm_ErrorCount.png)

---

### Step 14 — EventBridge Rule

#### SS-14 — EventBridge Alarm Rule
> **Location:** EventBridge → Rules → capstone-alarm-rule  
> **Proves:** Rule is Enabled, event pattern matches CloudWatch Alarm State Change for all 3 alarms

![SS-14 EventBridge Rule](./screenshots/SS-14_EventBridge_Rule.png)

---

### Step 15 — Lambda Remediation Function

#### SS-15 — Lambda Function Deployed
> **Location:** Lambda → Functions → capstone-remediation  
> **Proves:** Function deployed on Python 3.12, Active state, with ECS restart and SNS notify logic

![SS-15 Lambda Remediation Function](./screenshots/SS-15_Lambda_Remediation_Function.png)

---

### Step 16 — SNS Topic and Subscription

#### SS-16 — SNS Topic with Confirmed Subscription
> **Location:** SNS → Topics → capstone-alerts → Subscriptions tab  
> **Proves:** Email subscription is confirmed and ready to receive alarm notifications

![SS-16 SNS Topic Subscription](./screenshots/SS-16_SNS_Topic_Subscription.png)

---

### Step 17 — CloudWatch Dashboard (Normal State)

#### SS-17 — Observability Dashboard
> **Location:** CloudWatch → Dashboards → capstone-observability-dashboard  
> **Proves:** Dashboard built with ECS CPU/Memory, Web Tier CPU, Application Error Count, and Alarm Overview widgets

![SS-17 CloudWatch Dashboard Normal](./screenshots/SS-17_CW_Dashboard_Normal.png)

---

### Step 18 — Mock Failure Test: Alarms in ALARM State

#### SS-18 — Alarms Triggered During Mock Test
> **Location:** CloudWatch → Alarms → All alarms  
> **Proves:** ECS-CPU-High and App-ErrorCount-High both show IN ALARM state (triggered at 09:34:38 and 09:34:40 UTC)

![SS-18 Alarm ALARM State](./screenshots/SS-18_Alarm_ALARM_State.png)

---

### Step 19 — Lambda Execution Log

#### SS-19 — Lambda Ran Successfully During Test
> **Location:** Lambda → capstone-remediation → Monitor → CloudWatch logs → latest log stream  
> **Proves:** Lambda executed, SNS notification published, ECS restart triggered

![SS-19 Lambda Execution Log](./screenshots/SS-19_Lambda_Execution_Log.png)

---

### Step 20 — Dashboard During Incident Window

#### SS-20 — Dashboard Showing Incident
> **Location:** CloudWatch → Dashboards → capstone-observability-dashboard  
> **Proves:** Dashboard clearly shows the incident window with alarm widgets in ALARM state

![SS-20 Dashboard Incident Window](./screenshots/SS-20_CW_Dashboard_Incident_Window.png)

---


