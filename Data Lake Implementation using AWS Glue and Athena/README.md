# Project 4: Data Lake Implementation Using AWS Glue and Athena

## Project Overview

Designed and implemented a serverless data lake on Amazon S3 to store
and analyze retail sales data. AWS Glue automatically discovers the
structure of the raw CSV data and creates metadata in the AWS Glue Data
Catalog, while Amazon Athena enables users to run SQL queries directly
against the data stored in S3.

This architecture allows business analysts to explore sales information
without loading raw files into a traditional database or managing
dedicated query infrastructure. It provides a scalable and
cost-conscious approach to analytics, with Athena pricing based on the
amount of data scanned by queries.

## Real-World Scenario

Consider a retail organization that receives daily sales records from
multiple stores in CSV or JSON format. Business analysts need to analyze
product sales, quantities, and revenue to identify top-performing
product categories.

Instead of loading large volumes of raw files into a traditional
relational database, the files are retained in Amazon S3. AWS Glue
discovers the schema and organizes the metadata, and Athena queries the
data directly from S3 using standard SQL.

## Project Objectives and Scope

-   Build a centralized data lake using Amazon S3.
-   Store raw retail sales data in CSV format.
-   Automatically discover data structure, column names, and data types
    using an AWS Glue Crawler.
-   Organize discovered metadata in the AWS Glue Data Catalog.
-   Query S3 data directly using Amazon Athena and standard SQL.
-   Store Athena query results in a separate S3 bucket.
-   Apply least-privilege IAM permissions to allow Glue to access the
    required S3 data.
-   Demonstrate sales analysis through SQL aggregation, including
    revenue by product category.

## AWS Services Used and Responsibilities

  -----------------------------------------------------------------------
  AWS service                         Responsibility in this project
  ----------------------------------- -----------------------------------
  **Amazon S3**                       Acts as the data lake storage
                                      layer. Stores the raw sales CSV
                                      files and provides a separate
                                      bucket for Athena query results.

  **AWS Glue Crawler**                Scans the raw data in S3,
                                      identifies its structure, infers
                                      column names and data types, and
                                      discovers table metadata.

  **AWS Glue Data Catalog**           Maintains centralized metadata
                                      about the S3 dataset so analytics
                                      services can understand and query
                                      the data.

  **AWS Glue Database**               Provides a logical container named
                                      `sales_db` for the cataloged sales
                                      table metadata.

  **Amazon Athena**                   Provides serverless SQL querying
                                      over the data stored in S3, without
                                      requiring a database server or data
                                      loading process.

  **AWS IAM**                         Controls service access. The Glue
                                      crawler uses an IAM role with the
                                      required Glue permissions and read
                                      access to the raw S3 data.
  -----------------------------------------------------------------------

## Architecture

``` text
                 Raw Retail Sales Data
                    (CSV / JSON files)
                            |
                            v
                  +-------------------+
                  |    Amazon S3      |
                  |  Raw Data Bucket  |
                  | sales_data/       |
                  +-------------------+
                            |
                     Scans source data
                            |
                            v
                  +-------------------+
                  |   AWS Glue        |
                  |     Crawler       |
                  +-------------------+
                            |
                    Discovers schema
                    and data types
                            |
                            v
                  +-------------------+
                  | AWS Glue Data     |
                  | Catalog           |
                  | Database: sales_db|
                  | Table metadata    |
                  +-------------------+
                            |
                            | Catalog metadata
                            v
 Users / Analysts --> +-------------------+
                      |   Amazon Athena   |
                      |    SQL Queries    |
                      +-------------------+
                            |
                  Reads data directly
                       from S3
                            |
                            v
                  +-------------------+
                  |    Amazon S3      |
                  | Query Results     |
                  | Output Bucket     |
                  +-------------------+

       AWS IAM role controls Glue access to source data
```

The architecture shown in the project document (page 1) also depicts the
S3 source and reporting buckets, Glue Crawler, Glue Data Catalog,
Athena, and users. The raw data is cataloged by Glue, queried through
Athena, and query output is stored in the dedicated S3 results bucket.

## Data Lake Components

### Amazon S3 Storage

The project uses separate buckets for source data and query output:

  -----------------------------------------------------------------------
  Bucket / location                   Purpose
  ----------------------------------- -----------------------------------
  `sales-raw-data-lake-2026`          Stores the raw sales dataset under
                                      the `sales_data/` prefix, including
                                      the sample `sales.csv` file.

  `my-athena-query-results-pugal`     Stores Amazon Athena query results.
  -----------------------------------------------------------------------

### AWS Glue Data Catalog

The Glue database is named `sales_db`. The crawler creates the table
metadata for the source dataset, documented as
`sales_raw_data_lake_2026`.

The crawler identifies fields such as `order_id`, `customer_id`,
`product`, `category`, `quantity`, and `unit_price`, along with their
data types.

### Amazon Athena Analytics

Athena uses the `AWSDataCatalog` data source and the `sales_db` database
to query the cataloged S3 data.

Example analytical query from the project:

``` sql
SELECT
    category,
    SUM(quantity * unit_price) AS total_revenue
FROM "sales_db"."sales_raw_data_lake_2026"
GROUP BY category
ORDER BY total_revenue DESC;
```

This query calculates total revenue for each product category and sorts
the categories from highest to lowest revenue.

## Data Catalog and Query Configuration

-   **Glue database:** `sales_db`
-   **Cataloged table:** `sales_raw_data_lake_2026`
-   **Athena data source:** `AWSDataCatalog`
-   **Athena query results location:**
    `s3://my-athena-query-results-pugal/`
-   **Glue IAM role:** `AWSGlueSalesDataLakeRole`
-   **Custom S3 read policy:** `SalesDataLakeS3ReadPolicy`

The Glue role is configured with the AWS managed `AWSGlueServiceRole`
policy and a custom policy granting read access to the specific raw data
bucket.

## Data Handling Consideration

The source CSV file includes a header row. The project required the Glue
Data Catalog table's SerDe property `skip.header.line.count = 1` so
Athena would not interpret the CSV header as a data record.

## Key Architecture Benefits

-   **Serverless analytics:** Athena queries data without provisioning
    or maintaining database servers.
-   **Centralized data storage:** Amazon S3 provides a durable, scalable
    storage layer for raw datasets.
-   **Automated schema discovery:** Glue Crawler discovers data
    structure and creates catalog metadata.
-   **Separation of storage and compute:** Data remains in S3 while
    Athena provides query processing.
-   **Cost-conscious analysis:** Athena charges based on the amount of
    data scanned by queries.
-   **Access control:** IAM permissions restrict Glue's access to the
    required source data.
-   **Flexible analytics:** SQL queries can aggregate and analyze sales
    data without first loading it into a traditional database.

## Skills Demonstrated

-   AWS data lake architecture
-   Amazon S3 object storage
-   AWS Glue Crawlers and Data Catalog
-   Metadata and schema discovery
-   Amazon Athena and SQL analytics
-   IAM roles and least-privilege access
-   CSV data analysis
-   Serverless data analytics
-   Cost-efficient cloud data architecture

## Project Outcome

Implemented a serverless data lake that stores retail sales data in
Amazon S3, catalogs its structure through AWS Glue, and makes it
available for SQL analysis through Amazon Athena. The project
demonstrates how raw datasets can be retained in object storage and
queried directly, enabling useful business analysis such as revenue
aggregation by product category without maintaining a traditional
database server.

------------------------------------------------------------------------

**Note:** This README describes the architecture and configuration
documented in the project material. Add repository-specific source files
or supporting assets only if they are part of the published project.
