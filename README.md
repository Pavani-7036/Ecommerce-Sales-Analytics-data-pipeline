# Ecommerce-Sales-Analytics-data-pipeline
Building an End-to-End Data Engineering Pipeline Using Databricks, PySpark &amp; Lakeflow SDP

## Project Overview

This project focuses on building an E-Commerce Sales Data Engineering Pipeline using **Databricks Free Edition, Apache Spark (PySpark), and Lakeflow Spark Declarative Pipelines (SDP)**.

The objective is to ingest raw e-commerce order data, perform data cleansing and transformation, apply data quality rules, and prepare business-ready datasets for analytical reporting.

The project follows the **Medallion Architecture (Bronze → Silver → Gold)** to organize data processing into structured layers.

## Architecture

The pipeline follows this data flow:

```text
       E-Commerce CSV Files
                |
                v
        Landing Zone
                |
                v
       BRONZE LAYER
       Auto Loader
       Raw Data Ingestion
       Ingestion Metadata
                |
                v
       SILVER LAYER
       Data Cleaning
       Standardization
       NULL Handling
       Data Type Conversion
       Business Validation
                |
          +-----+-----+
          |           |
          v           v
     Valid Records  Rejected Records
     silver_orders  silver_orders_rejected
          |
          v
        GOLD LAYER
    Business Aggregations
          |
    +-----+------+-------+
    |     |      |       |
   City Category Product Payment
   Sales Sales   Sales   Analysis
          |
          v
    Business Insights
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Databricks Free Edition | Development and execution platform |
| Apache Spark | Distributed data processing |
| PySpark | Data transformation and aggregation |
| Lakeflow SDP | Declarative pipeline development |
| Auto Loader | Incremental CSV ingestion |
| Delta Tables | Structured data storage |
| Unity Catalog Volumes | Source file management |
| Python | Pipeline implementation |

## Medallion Architecture Implementation

### 1. Bronze Layer – Raw Data Ingestion

The Bronze layer ingests raw e-commerce order data from CSV files using **Databricks Auto Loader (cloudFiles)**.

Key implementations:
- Incremental file ingestion using Auto Loader.
- CSV header processing.
- Retention of original source columns.
- Source values initially stored as strings.
- Addition of ingestion metadata.

Metadata columns:
- `ingestion_timestamp`
- `source_file_name`

**Target table:**
`bronze_orders_sdp`

### 2. Silver Layer – Data Cleaning & Transformation

The Silver layer prepares raw records for analytical processing.

Key transformations:

- Trimming leading and trailing spaces.
- Normalizing repeated whitespace.
- Standardizing customer names, cities, product names and categories.
- Standardizing payment modes and order statuses.
- Converting blank strings into NULL values.
- Handling data type conversions.
- Deriving order amount.

**Data type conversions:**

| Column | Target Data Type |
|---|---|
| order_date | DATE |
| quantity | INT |
| unit_price | DECIMAL(12,2) |
| order_amount | DECIMAL(18,2) |

**Derived business column:**

`order_amount = quantity × unit_price`

**Business validation rules:**

| Rule | Validation |
|---|---|
| R1 | Order ID must not be NULL or empty |
| R2 | Order date must be valid |
| R3 | Quantity must be greater than zero |
| R4 | Unit price must be greater than zero |
| R5 | Required customer, product, category, city and payment fields must be populated |
| R6 | Order status must be Delivered, Shipped, Pending, Cancelled or Returned |

Invalid records are directed to a separate rejection table with rejection reasons.

**Silver output tables:**
- `silver_orders`
- `silver_orders_rejected`

### 3. Gold Layer – Business Analytics

The Gold layer prepares business-oriented datasets using PySpark aggregations and Lakeflow SDP.

Revenue-based analysis is designed to consider **Delivered orders only**, preventing cancelled, returned, pending and shipped orders from inflating delivered sales.

**Gold datasets:**

| Table | Business Purpose |
|---|---|
| `gold_delivered_orders` | Reusable dataset containing delivered orders |
| `gold_city_sales` | City-wise sales performance |
| `gold_category_sales` | Category-wise sales analysis |
| `gold_product_sales` | Product-wise sales performance |
| `gold_payment_analysis` | Payment-mode-wise sales analysis |
| `gold_order_summary` | Order lifecycle and status distribution |
| `gold_sales_summary` | Overall delivered sales KPIs |

Planned analytical metrics include:
- Total delivered order records.
- Total revenue.
- Total units sold.
- Average order value.
- Average selling price.
- Average transaction value.
- Revenue-based ranking.

## Project Implementation Status

| Component | Current Status |
|---|---|
| Bronze Auto Loader implementation | Code prepared |
| Bronze ingestion metadata | Code prepared |
| Silver cleaning and standardization | Implemented |
| Silver NULL handling and type conversion | Code prepared |
| Silver valid and rejected tables | Created |
| Silver business validation | Rules defined; validation work pending |
| Duplicate handling | Pending |
| Gold delivered orders | Code prepared |
| Gold city sales | Code prepared |
| Gold category sales | Code prepared |
| Gold product sales | Code prepared |
| Gold payment analysis | Code prepared |
| Gold order summary | Pending |
| Gold sales summary | Pending |

## Key Data Engineering Concepts Demonstrated

- Medallion Architecture.
- Incremental data ingestion.
- Streaming data processing.
- Declarative pipeline development.
- Data cleansing and standardization.
- Schema and data type management.
- Data quality and validation rules.
- Valid and rejected record separation.
- Business-oriented aggregations.
- Window functions and dense ranking.
- Delta Lake table management.

## Future Enhancements

- Complete Silver business validation and rejection-reason generation.
- Implement safe duplicate handling based on the actual business grain.
- Complete Gold order summary and overall sales summary.
- Execute and validate the complete pipeline.
- Perform row-count and revenue reconciliation.
- Integrate a visualization tool such as Power BI for business reporting.

## Learning Outcomes

Through this project, I am developing practical experience in designing data pipelines, working with distributed data processing, implementing structured transformations, and converting raw transactional data into analytical datasets.

The project also provides hands-on exposure to modern Databricks data engineering capabilities and the Medallion Architecture.

**Project Domain:** Data Engineering | E-Commerce Analytics

**Platform:** Databricks Free Edition

**Primary Language:** Python (PySpark)

**Pipeline Framework:** Lakeflow Spark Declarative Pipelines

