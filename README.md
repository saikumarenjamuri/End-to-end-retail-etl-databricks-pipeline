# End-to-end-retail-etl-databricks-pipeline
# End-to-End Azure Retail Data Engineering Pipeline

An industry-ready, end-to-end Azure Data Engineering project implementing the **Medallion Architecture** (Bronze, Silver, Gold) using **Azure SQL Database**, **Azure Data Factory (ADF)**, **Azure Data Lake Storage Gen2 (ADLS Gen2)**, **Azure Databricks**, and **Power BI**.

---

## Project Overview

This pipeline automates the full lifecycle of retail data from transactional storage to business intelligence dashboards:

1. **Source Database (Azure SQL Database):** Stores raw retail transactional data in relational tables.
2. **Ingestion (Azure Data Factory):** An ADF pipeline extracts data from Azure SQL Database and loads it into the **Bronze** container in **Azure Data Lake Storage Gen2 (ADLS Gen2)**.
3. **Storage & Mounting (ADLS Gen2 → Databricks):** ADLS Gen2 containers are mounted to **Azure Databricks** so notebooks can securely read and write data across layers.(Note: Mounting is not supported in free edition so uploaded the files manually in data catalog)
4. **Data Cleaning & Transformation (Silver Layer):** Databricks reads the raw data from the Bronze layer, performs data cleaning, deduplication, and schema standardization using PySpark, and writes the refined data to the **Silver** layer in **Delta format**.
5. **Business Modeling (Gold Layer):** Business-specific use cases and aggregations are applied on top of the Silver Delta tables to create analytics-ready **Gold** Delta tables.
6. **Visualization (Power BI):** The Gold Delta tables are connected directly to **Power BI Desktop** to build interactive retail dashboards.

---

## Tech Stack

- **Source System:** Azure SQL Database
- **Orchestration & Ingestion:** Azure Data Factory (ADF)
- **Data Lake Storage:** Azure Data Lake Storage Gen2 (ADLS Gen2)
- **Data Processing:** Azure Databricks (Apache Spark / PySpark)
- **Table Format:** Delta Lake
- **Data Visualization:** Power BI Desktop
- **Version Control:** GitHub

---

## Architecture

```text
Azure SQL Database (Source Data)
        │
        ▼
Azure Data Factory (ADF Pipeline)
        │  Ingest raw data
        ▼
ADLS Gen2 — Bronze Layer (Raw Data)
        │  Mounted to Databricks
        ▼
Azure Databricks (PySpark)
  ├── Silver Layer (Cleaned & standardized Delta tables)
  └── Gold Layer   (Business use-case aggregations in Delta format)
        │  Direct connection
        ▼
Power BI Desktop (Interactive Retail Dashboards)
