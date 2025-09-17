# Healthcare Orders Data Pipeline (Databricks Medallion Architecture)

## Pipeline Steps

1. **Bronze Layer (Raw Data Ingestion)**  
   Loads raw `healthcare_orders.csv` into a Bronze Delta table (`healthcare_orders`). Contains unprocessed, raw transactional data.

2. **Silver Layer (Data Cleaning & Enrichment)**  
   Cleans data by standardizing `order_date` format and computing `total_value` (`quantity * price`). Saves as `silver_healthcare_orders` for analytics use.

3. **Gold Layer (Aggregation & Reporting)**  
   Aggregates total revenue by `service_category` into `gold_healthcare_service_sales`.  
   Aggregates daily revenue trends by `order_date` into `gold_healthcare_daily_sales`.  
   These tables enable business reporting and insights.

## Dashboard Visualizations

- **Revenue by Service Category (Bar Chart)**  
  Shows total revenue per service category to identify highest performing healthcare services.

- **Daily Revenue Trend (Line Chart)**  
  Displays daily revenue over time, highlighting seasonal and operational patterns.

## How to Run and Refresh Pipeline

- Run notebook cells sequentially to refresh Bronze → Silver → Gold tables.  
- Update dashboard visualizations automatically refresh with latest data.  
- For automation, schedule the notebook as a Databricks Job with daily/weekly frequency.  
- Configure email alerts in Job settings for pipeline success and failure notifications.

## Repository Contents

- Databricks notebooks implementing ingest, clean, aggregate, and dashboard steps.  
- This README.md file explaining pipeline architecture and usage.  
- Optional screenshots of dashboards and query results (if available).

---

*This project demonstrates the use of Databricks Medallion architecture for healthcare transactional data to create clean, aggregated datasets and meaningful dashboards for business decision-making.*
