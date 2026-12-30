# End-to-End Retail Lakehouse Pipeline (Azure & Databricks)

An end-to-end data engineering project that ingests retail CRM and ERP data from an on-premises **SQL Server** database into **Azure Data Lake Storage Gen2 (ADLS Gen2)**, processes it through a **Medallion Architecture** in **Azure Databricks**, and serves analytics-ready data to **Power BI**.

## Architecture
`SQL Server (On-Prem)` → `Azure Data Factory (SHIR)` → `ADLS Gen2 (Bronze Parquet)` → `Azure Databricks (Silver/Gold Delta Lake)` → `Power BI`

*(Upload your architecture diagram to `docs/architecture.png` and uncomment the line below)*
<!-- ![Architecture Diagram](docs/architecture.png) -->

## Tech Stack
* **Ingestion & Orchestration:** Azure Data Factory (ADF), Self-hosted Integration Runtime (SHIR)
* **Storage:** Azure Data Lake Storage Gen2 (ADLS Gen2) — Parquet & Delta Lake
* **Processing:** Azure Databricks, PySpark, Spark SQL
* **Source Database:** Microsoft SQL Server
* **BI & Visualisation:** Power BI

## Source Tables Ingested (Bronze Layer)
* `crm_cust_info`
* `crm_prd_info`
* `crm_sales_details`
* `erp_cust_az12`
* `erp_loc_a101`
* `erp_px_cat_g1v2`

## Key Features Implemented
* **Hybrid Connectivity:** Secure on-premises-to-cloud ingestion using Self-hosted Integration Runtime (SHIR).
* **Dynamic & Reusable ADF Pipelines:** Parameterised datasets using `ForEach`, `Copy Data`, and dynamic expressions (`@item()`).
* **Incremental Loading:** Watermark-based incremental loads to ingest only new and updated records.
* **Medallion Architecture (Databricks):**
  * **Bronze:** Raw Parquet files ingested directly from SQL Server.
  * **Silver:** Data cleansing, deduplication, null handling, and schema enforcement written to Delta tables using `MERGE` (upsert).
  * **Gold:** Star Schema fact and dimension tables (`dim_customers`, `dim_products`, `fact_sales`) built for reporting.
* **Reporting:** Gold Delta tables connected to Power BI for interactive sales and customer dashboards.

## How to Run / Setup
1. Set up a local SQL Server instance and load the CRM/ERP datasets.
2. Configure the Self-hosted Integration Runtime (SHIR) in Azure Data Factory.
3. Import the linked services, datasets, and pipeline JSONs from `/adf`.
4. Run the Databricks notebooks in `/databricks` in sequence (`01_bronze_to_silver` → `02_silver_to_gold`).
5. Connect Power BI to the Gold layer Delta tables.
