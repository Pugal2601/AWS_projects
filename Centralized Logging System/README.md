# AWS Centralized Logging System

An event-driven, cloud-native observability and log archival platform built on AWS. This system aggregates operational logs from distributed compute instances into a unified telemetry pipeline—enabling real-time querying, live dashboarding, and automated serverless archival without manual server access.

## 📋 Table of Contents

* [Project Overview & Business Value](#project-overview--business-value)
* [How It Works (End-to-End Workflow)](#how-it-works-end-to-end-workflow)
* [System Architecture](#system-architecture)
* [Methodologies & Architectural Decisions (The "Why")](#methodologies--architectural-decisions-the-why)
* [AWS Services & Tech Stack](#aws-services--tech-stack)
* [Log Data Schema & Partitioning Strategy](#log-data-schema--partitioning-strategy)
* [Alternative Methodologies](#alternative-methodologies)
* [Future Enhancements](#future-enhancements)

---

## 🎯 Project Overview & Business Value

In distributed cloud environments, SSH-ing into individual servers to inspect log files is slow, insecure, and unscalable—especially when instances are ephemeral or auto-scaled. 

This project solves that operational bottleneck by decoupling **log generation** from **log storage and analysis**. It provides DevOps and SRE teams with:
* **Single-Pane-of-Glass Observability:** Unified querying across web servers (Nginx) and application servers (Python/Flask).
* **Cost-Optimized Retention:** Short-term hot storage for rapid troubleshooting paired with low-cost, long-term cold archival.
* **Zero-Touch Automation:** Event-driven serverless pipelines that parse, structure, and partition logs automatically upon ingestion.

---

## ⚙️ How It Works (End-to-End Workflow)

The system operates across four continuous, automated stages:

1. **Log Collection & Shipping (Edge Layer):**
   * Lightweight agents running natively on EC2 instances tail local OS, web server (`access.log`, `error.log`), and application (`app.log`) files.
   * Logs are parsed using custom timestamp formats and pushed securely over HTTPS to AWS using IAM instance roles (IMDSv2)—eliminating hardcoded credentials.
2. **Centralized Ingestion & Hot Storage (Aggregation Layer):**
   * Incoming streams are organized into dedicated **CloudWatch Log Groups** (`/centralized-logging/nginx` and `/centralized-logging/application`), isolated by instance ID.
   * A **7-day retention policy** keeps hot storage lean and cost-effective for immediate operational debugging.
3. **Real-Time Querying & Visualization (Observability Layer):**
   * Operators run cross-server queries using **CloudWatch Logs Insights** to filter HTTP status codes (`200`, `404`, `500`) and application severity levels (`INFO`, `WARNING`, `ERROR`).
   * Live query widgets populate a unified **CloudWatch Dashboard** for continuous health monitoring.
4. **Event-Driven Transformation & Archival (Cold Storage Layer):**
   * **CloudWatch Subscription Filters** intercept log batches in real time and trigger an **AWS Lambda** processor.
   * The Lambda function decodes the base64 payload, decompresses the gzipped stream, transforms raw entries into structured JSON, and writes them to **Amazon S3** using Hive-style date partitioning (`year=YYYY/month=MM/day=DD/`).

---

## 🏗️ System Architecture

```
<img width="1358" height="909" alt="Centralized logging system" src="https://github.com/user-attachments/assets/1b60f63e-9366-417c-b4e3-1f8ea2093c71" />

```
```
+-------------------+      +-------------------+
|   Web Server      |      |   App Server      |
|  (EC2 - Nginx)    |      |  (EC2 - Flask)    |
+---------+---------+      +---------+---------+
          |                          |
          |  Amazon CloudWatch Agent |
          |  (IMDSv2 Authenticated)  |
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
     | (ETL Parser) |     | (Real-Time Telemetry) |
     +------+-------+     +-----------------------+
            |
            |  Hive-Partitioned JSON
            v
     +--------------+     +-----------------------+
     |  Amazon S3   |---->|    Amazon Athena      |
     | (Cold Archive)|     | (Downstream SQL)      |
     +--------------+     +-----------------------+
```

---

## 🧠 Methodologies & Architectural Decisions (The "Why")

Every component in this pipeline was selected to balance **operational simplicity, security, and cost efficiency**:

| Decision Area | Chosen Approach | Why It Was Chosen |
| :--- | :--- | :--- |
| **Log Collector** | **Amazon CloudWatch Agent** | Native AWS integration, low memory footprint, and direct authentication via EC2 IAM roles without needing third-party brokers or credentials. |
| **Log Processing** | **Event-Driven AWS Lambda** | Serverless, pay-per-invocation model. Scales automatically with log volume and eliminates the cost and maintenance of idle ETL servers. |
| **Storage Tiering** | **CloudWatch (7 Days) + S3 (Long-Term)** | CloudWatch is ideal for fast, real-time indexing but expensive for long-term storage. Offloading structured JSON to S3 reduces storage costs significantly while preserving audit compliance. |
| **Data Partitioning** | **Date-Based S3 Prefixes (`year=/month=/day=`)** | Organizes archived objects chronologically, allowing downstream query engines (like Amazon Athena) to scan only relevant partitions—drastically reducing query latency and cost. |
| **Network Topology** | **Default VPC (`ap-south-1`)** | Avoids unnecessary NAT Gateway hourly and data-processing charges for outbound AWS API calls while maintaining clean subnet routing. |
| **Security Posture** | **Least-Privilege IAM & IMDSv2** | Enforces token-based instance metadata access on EC2 and restricts Lambda permissions strictly to `s3:PutObject` on the target archive bucket. |

---

## 🛠️ AWS Services & Tech Stack

* **Compute & Runtime:** Amazon EC2 (`t3.micro`, Ubuntu Linux), Nginx, Python 3, Flask
* **Telemetry & Monitoring:** Amazon CloudWatch Agent, CloudWatch Logs, CloudWatch Logs Insights, CloudWatch Dashboards
* **Serverless & Automation:** AWS Lambda (Python `base64`, `gzip`, `json`, `boto3`), CloudWatch Subscription Filters
* **Storage & Analytics Ready:** Amazon S3, Amazon Athena (Architectural integration)
* **Security & Networking:** AWS IAM (Instance Profiles, Inline Least-Privilege Policies), Amazon VPC

---

## 📂 Log Data Schema & Partitioning Strategy

To ensure archived logs are immediately consumable by analytics tools and compliance audits, the Lambda processor normalizes incoming log batches into structured JSON objects stored under a deterministic S3 hierarchy:

```text
s3://centralized-logging-archive-<account-id>/
├── centralized-logging_application/
│   └── year=2026/
│       └── month=11/
│           └── day=02/
│               └── 1ce0e8e7-0b13-4214-ac26-e9be7873921d.json
└── centralized-logging_nginx/
    └── year=2026/
        └── month=11/
            └── day=02/
                └── <batch-uuid>.json
```

**Key Benefits of This Structure:**
* **Collision-Free Writes:** UUID-based filenames prevent overwrite race conditions during concurrent Lambda invocations.
* **Athena/Glue Compatibility:** Hive-style partitioning (`key=value`) enables automatic partition projection in AWS Glue and Amazon Athena.

---

## 🔄 Alternative Methodologies

While the native **CloudWatch + Lambda + S3** pipeline is optimal for AWS-centric workloads, alternative architectures exist depending on scale, multi-cloud needs, and customization requirements:

### 1. Fluent Bit / Fluentd (Lightweight Multi-Destination Routing)
* **How It Works:** Open-source log forwarders deployed as daemons or sidecars that collect, filter, and route logs directly to multiple destinations (CloudWatch, S3, OpenSearch, Kafka) without intermediate Lambda functions.
* **When to Choose It:** Best suited for **containerized workloads (ECS, EKS/Kubernetes)**, high-throughput environments, or multi-cloud architectures requiring vendor-neutral log routing.

### 2. ELK / OpenSearch Stack (Self-Managed Deep Analytics)
* **How It Works:** Uses Beats/Logstash for ingestion, Elasticsearch/Amazon OpenSearch for full-text indexing, and Kibana/OpenSearch Dashboards for complex visualizations.
* **When to Choose It:** Best suited for organizations requiring **advanced full-text search, complex log enrichment pipelines, and custom visualization plugins**, and that have dedicated teams to manage cluster scaling and index lifecycle policies.

---

## 🔮 Future Enhancements

This architecture serves as a foundational blueprint that can be extended for production enterprise workloads:

1. **Interactive SQL Analytics with AWS Glue & Amazon Athena:**
   * Attach an AWS Glue Crawler to the S3 archive bucket to infer JSON schemas and enable serverless SQL queries over years of historical logs via Amazon Athena.
2. **Proactive Alerting & Incident Response:**
   * Configure CloudWatch Metric Filters paired with **Amazon SNS** to trigger automated Slack, PagerDuty, or email alerts whenever `ERROR` or HTTP `5xx` rates breach defined thresholds.
3. **High-Throughput Streaming with Amazon Kinesis Data Firehose:**
   * Replace direct Lambda subscription triggers with **Amazon Kinesis Data Firehose** for ultra-high-volume environments, enabling automatic batch buffering, Parquet/ORC columnar conversion, and built-in error retry handling.
4. **Infrastructure as Code (IaC) & CI/CD:**
   * Codify the entire stack (IAM roles, Log Groups, Subscription Filters, Lambda functions, and S3 lifecycle rules) using **Terraform** or **AWS CloudFormation** for repeatable multi-environment deployments.
5. **Automated S3 Lifecycle Tiering:**
   * Implement S3 Lifecycle policies to automatically transition archived logs from **S3 Standard** to **S3 Glacier Instant Retrieval** after 30 days and expire objects after 365 days to further reduce storage costs.
