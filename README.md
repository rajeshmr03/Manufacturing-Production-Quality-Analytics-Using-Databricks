# Manufacturing Production & Quality Analytics

An end-to-end data engineering project built on Databricks to automate the ingestion, cleansing, validation, and analytics of manufacturing operations (machines, production activities, quality inspections, and machine downtime).

## Architecture & Tech Stack
- **Platform:** Databricks
- **Processing:** PySpark
- **Storage:** Delta Lake
- **Architecture:** Medallion (Bronze, Silver, Gold)
- **Pipeline:** Lakeflow Spark Declarative Pipelines (SDP)
- **Orchestration:** Databricks Workflows
- **Reporting:** Databricks AI/BI Dashboard

## Project Structure
- **Bronze Layer:** Raw Auto Loader ingestion from landing CSV volumes (`machines.csv`, `production.csv`, `quality_inspections.csv`, `machine_downtime.csv`).
- **Silver Layer:** Standardized text, data type casting, business key duplicate detection, validation rules, and valid/rejected record splitting.
- **Gold Layer:** Aggregated analytics tables (`gold_daily_production`, `gold_machine_performance`, `gold_quality_analysis`, `gold_downtime_analysis`).
