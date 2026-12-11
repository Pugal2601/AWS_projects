# AWS Centralized Logging System

An end-to-end, event-driven observability and log archival pipeline built on AWS. This system collects, monitors, queries, and archives logs from multiple Amazon EC2 instances (Nginx web servers and Python Flask application servers) into a single centralized platform without requiring operators to manually SSH into individual servers.

---

## 📋 Table of Contents
- [Overview & Scope](#overview--scope)
- [Architecture](#architecture)
- [AWS Services & Tech Stack](#aws-services--tech-stack)
- [Prerequisites](#prerequisites)
- [Implementation Guide](#implementation-guide)
  - [Phase 1: Infrastructure & Server Setup](#phase-1-infrastructure--server-setup)
  - [Phase 2: IAM & CloudWatch Agent Configuration](#phase-2-iam--cloudwatch-agent-configuration)
  - [Phase 3: Monitoring & Visualization](#phase-3-monitoring--visualization)
  - [Phase 4: Serverless Log Processing & S3 Archival](#phase-4-serverless-log-processing--s3-archival)
- [Verification & Testing](#verification--testing)
- [Alternative Methodologies](#alternative-methodologies)
- [Future Enhancements](#future-enhancements)

---

## 🎯 Overview & Scope

Managing logs across distributed servers becomes complex as infrastructure scales. This project solves that challenge by implementing a centralized logging pipeline that:
1. **Collects** access, error, and custom application logs from multiple EC2 instances using the **Amazon CloudWatch Agent**.
2. **Centralizes & Queries** log streams in **CloudWatch Logs** and **CloudWatch Logs Insights** with configured 7-day retention policies.
3. **Visualizes** real-time operational health via **CloudWatch Dashboards**.
4. **Automates Archival** using **CloudWatch Subscription Filters** and **AWS Lambda** to decode, structure, and partition logs as JSON objects in **Amazon S3** for long-term storage and downstream SQL querying (e.g., Amazon Athena).

---

## 🏗️ Architecture

<img width="1358" height="909" alt="Centralized logging system" src="https://github.com/user-attachments/assets/87bc8f96-d03b-4acb-8caf-50059589ca37" />


```
+-------------------+      +-------------------+
|   Web Server      |      |   App Server      |
|  (EC2 - Nginx)    |      |  (EC2 - Flask)    |
+---------+---------+      +---------+---------+
          |                          |
          |  Amazon CloudWatch Agent |
          +------------+-------------+
                       |
                       v
          +-------------------------+
          |     CloudWatch Logs     |
          |  - .../nginx            |
          |  - .../application      |
          +-----+-------------+-----+
                |             |
  Subscription  |             |  Logs Insights
    Filters     |             |     Queries
                v             v
     +--------------+     +-----------------------+
     |  AWS Lambda  |     | CloudWatch Dashboard  |
     | (Log Parser) |     | (Real-Time Metrics)   |
     +------+-------+     +-----------------------+
            |
            |  Date-Partitioned JSON
            v
     +--------------+     +-----------------------+
     |  Amazon S3   |---->|    Amazon Athena      |
     | (Log Archive)|     | (Optional SQL Query)  |
     +--------------+     +-----------------------+
```

### Data Flow
1. **Ingestion:** The CloudWatch Agent runs on both EC2 instances, tailing local log files and shipping them to dedicated CloudWatch Log Groups.
2. **Real-Time Analysis:** Operators query logs across instances simultaneously using CloudWatch Logs Insights and monitor live widgets on a unified CloudWatch Dashboard.
3. **Event-Driven Archival:** Subscription filters stream incoming log batches to an AWS Lambda function (`centralized-log-processor`), which decompresses the gzipped base64 payload and writes structured JSON files into date-partitioned S3 folders (`year=YYYY/month=MM/day=DD/`).

---

## 🛠️ AWS Services & Tech Stack

* **Compute:** Amazon EC2 (`t3.micro`, Ubuntu)
* **Networking:** Amazon VPC (Default VPC in `ap-south-1` to eliminate NAT Gateway costs)
* **Security:** AWS IAM (EC2 Instance Profiles via IMDSv2 & Least-Privilege Lambda Execution Roles)
* **Monitoring & Logging:** Amazon CloudWatch Agent, CloudWatch Logs, CloudWatch Logs Insights, CloudWatch Dashboards
* **Serverless & Storage:** AWS Lambda (Python), Amazon S3
* **Application Stack:** Nginx Web Server, Python 3, Flask

---

## ✅ Prerequisites

* An active AWS Account (deployed in `ap-south-1` / Mumbai region).
* Basic familiarity with Linux CLI, SSH, Nginx, and Python.
* Security Groups configured on EC2 instances to allow SSH (`Port 22`) and HTTP/Application traffic (`Port 80` / `Port 5000`).

---

## 🚀 Implementation Guide

### Phase 1: Infrastructure & Server Setup

1. **VPC Preparation:**
   * Utilize the default VPC in `ap-south-1` to minimize resource overhead and avoid NAT Gateway charges.
2. **Web Server Setup (`centralized-web-server`):**
   * Launch an Ubuntu `t3.micro` EC2 instance with an `8 GiB gp3` root volume.
   * Install and start **Nginx**.
   * Target log files: `/var/log/nginx/access.log` and `/var/log/nginx/error.log`.
3. **Application Server Setup (`centralized-app-server`):**
   * Launch a second Ubuntu `t3.micro` EC2 instance.
   * Set up a Python virtual environment at `/opt/centralized-app/venv` and deploy a Flask application at `/opt/centralized-app/app.py`.
   * Configure logging to write to `/var/log/centralized-app/app.log`.
   * **Simulated Endpoints:**
     | Endpoint | Log Level | Description |
     | :--- | :--- | :--- |
     | `/` | `INFO` | Home endpoint access |
     | `/success` | `INFO` | Successful application request |
     | `/warning` | `WARNING` | Simulated high resource utilization warning |
     | `/error` | `ERROR` | Simulated database connection failure (HTTP 500) |
     | `/health` | `INFO` | Health-check endpoint |

---

### Phase 2: IAM & CloudWatch Agent Configuration

1. **Create EC2 IAM Role:**
   * Create an IAM role named `EC2-CentralizedLogging-Role` with EC2 as the trusted entity.
   * Attach the AWS-managed policy `CloudWatchAgentServerPolicy`.
   * Attach this role to both EC2 instances and verify credentials using IMDSv2.
2. **Install & Configure CloudWatch Agent:**
   * Download and install the CloudWatch Agent `.deb` package on both Ubuntu instances.
   * Create the configuration file at `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json`:
     * **Web Server:** Routes `/var/log/nginx/access.log` (timestamp: `%d/%b/%Y %H:%M:%S %z`) and `/var/log/nginx/error.log` (timestamp: `%Y/%m/%d %H:%M:%S`) to log group `/centralized-logging/nginx` using streams tagged with `{instance_id}`.
     * **App Server:** Routes `/var/log/centralized-app/app.log` (timestamp: `%Y-%m-%d %H:%M:%S,%f`) to log group `/centralized-logging/application` using streams tagged with `{instance_id}`.
3. **Start the Agent:**
   ```bash
   sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
     -a fetch-config -m ec2 \
     -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json -s
   ```
4. **Configure Log Retention:**
   * Set the retention period for both `/centralized-logging/nginx` and `/centralized-logging/application` to **7 days** to optimize CloudWatch storage costs (archived S3 logs remain unaffected).

---

### Phase 3: Monitoring & Visualization

1. **Query with CloudWatch Logs Insights:**
   * Run cross-log-group queries to inspect recent traffic and filter anomalies:
     ```sql
     fields @timestamp, @message
     | sort @timestamp desc
     | limit 20
     ```
2. **Build CloudWatch Dashboard:**
   * Create a dashboard named `centralized-logging-dashboard`.
   * Add Logs Insights table widgets displaying live streams from both `/centralized-logging/application` and `/centralized-logging/nginx`.

---

### Phase 4: Serverless Log Processing & S3 Archival

1. **Create S3 Archive Bucket:**
   * Create an S3 bucket (e.g., `centralized-logging-archive-<account-id>`).
2. **Create Lambda Function (`centralized-log-processor`):**
   * Runtime: **Python 3.x**
   * Environment Variable: `S3_BUCKET` set to your archive bucket name.
   * **IAM Permissions:** Attach `AWSLambdaBasicExecutionRole` and an inline policy granting `s3:PutObject` on the archive bucket.
   * **Logic:** Decodes base64 event data, decompresses gzip payloads, formats log events into structured JSON, and uploads them to date-partitioned S3 prefixes (`<log-group>/year=YYYY/month=MM/day=DD/<uuid>.json`).
3. **Configure Subscription Filters:**
   * On `/centralized-logging/application`, create a subscription filter named `application-to-lambda` pointing to `centralized-log-processor` (empty filter pattern to capture all events).
   * On `/centralized-logging/nginx`, create a second subscription filter named `nginx-to-lambda` pointing to the same Lambda function.

---

## 🧪 Verification & Testing

* **Traffic Generation:** Send `curl` and browser requests to valid routes (`/`, `/success`, `/health`), warning/error routes (`/warning`, `/error`), and non-existent routes (`/about`, `/test`) to generate HTTP `200`, `404`, and `500` records.
* **CloudWatch Validation:** Confirm log streams appear under `/centralized-logging/nginx` and `/centralized-logging/application` and populate on `centralized-logging-dashboard`.
* **S3 Archival Validation:** Trigger live requests and verify that `.json` objects appear in your S3 bucket under the corresponding `year=YYYY/month=MM/day=DD/` directory.

---

## 🔄 Alternative Methodologies

Depending on infrastructure scale and customization requirements, alternative approaches include:

1. **Fluent Bit / Fluentd:**
   * *Best suited for:* Lightweight log collection, containerized environments, Kubernetes, and multi-destination routing (CloudWatch, S3, OpenSearch).
2. **ELK Stack (Elasticsearch, Logstash, Kibana):**
   * *Best suited for:* Organizations requiring deeply customizable log parsing, complex full-text indexing, and self-managed analytics dashboards on EC2/EBS.

---

## 🔮 Future Enhancements

* **SQL Analytics:** Integrate **AWS Glue Data Catalog** and **Amazon Athena** on top of the date-partitioned S3 bucket to run ad-hoc SQL queries over historical logs.
* **Real-Time Alerting:** Add CloudWatch Metric Filters and **Amazon SNS** notifications to trigger PagerDuty/Slack/Email alerts on spikes in HTTP `500` or `ERROR` logs.
* **High-Throughput Streaming:** Introduce **Amazon Kinesis Data Firehose** between CloudWatch Logs and S3 if log ingestion volume scales to high-throughput enterprise levels.
