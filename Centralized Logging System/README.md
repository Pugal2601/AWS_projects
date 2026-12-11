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
