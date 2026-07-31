# Modern Data Platform & Architecture

This repository tracks my hands-on execution of the **30-Day Elite Data Platform Engineer & Architect Mastery** program.

---

##  Day 1: 7-Layer Modern Data Platform Stack

![7-Layer Modern Data Platform Stack](architecture/7_layer_modern_data_platform.png)

### Core Stack Summary
* **Layer 1 (Sources):** Salesforce API, Transactional DBs, IoT Logs
* **Layer 2 (Ingestion):** Apache Kafka, CDC (Debezium), Batch Ingestion
* **Layer 3 (Storage):** Snowflake / BigQuery, Delta Lake / Lakehouse Formats
* **Layer 4 (Transformation):** PySpark, dbt Core (SQL)
* **Layer 5 (Orchestration):** Apache Airflow (DAGs)
* **Layer 6 (Serving):** FastAPI Endpoints, Looker / Tableau
* **Layer 7 (Governance):** Collibra, GCP Dataplex, Great Expectations

---

##  Repository Structure
* `architecture/` — System design blueprints and Excalidraw diagrams
* `dbt_project/` — Data transformation models and SQL logic
* `terraform/` — Infrastructure as Code (IaC) configuration scripts
* `notes/` — Architecture reading notes and case study breakdowns
