# Modern Data Platform & Architecture

[![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)]()
[![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white)]()
[![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)]()
[![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)]()
[![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)]()

An enterprise-grade, end-to-end data platform build tracking hands-on execution across cloud infrastructure, analytical data modeling, automated orchestration, and data governance.

## System Architecture

[7-Layer Modern Data Platform Stack](architecture/7_layer_modern_data_platform.png)

## 7-Layer Technical Breakdown

| *Layer* | *Functional Scope* | *Enterprise Tooling* |
| ----- | ----- | ----- |
| *Layer 1: Sources* | Operational DBs, Third-party APIs, Streaming Logs | PostgreSQL, Salesforce API, IoT Payloads |
| *Layer 2: Ingestion* | Batch, Streaming, & Change Data Capture (CDC) | Apache Kafka, Debezium, Airbyte |
| *Layer 3: Storage* | Cloud Lakehouse & Analytical Data Warehouse | **AWS S3, Amazon Athena, Databricks Delta** |
| *Layer 4: Transformation* | Data Modeling, Business Logic, & Testing | dbt Core, PySpark, SQL |
| *Layer 5: Orchestration* | DAG Scheduling, Dependency Management, & Monitoring | Apache Airflow, Docker |
| *Layer 6: Serving* | BI Dashboards, Reverse ETL, & REST APIs | **Amazon QuickSight**, FastAPI |
| *Layer 7: Governance* | Cataloging, Lineage, Data Quality, & Access Control | **AWS Lake Formation**, Great Expectations |

## Repository Blueprint

```text
Data-Platform/
├── architecture/             # Architectural blueprints, Excalidraw diagrams, & system specs
│   └── 7_layer_modern_data_platform.png
├── dbt_project/              # dbt transformations, SQL models, tests, & semantic layer
├── terraform/                # Infrastructure as Code (IaC) provisioning AWS resources
├── notes/                    # Architecture deep dives, case studies, & trade-off analyses
│   └── day1_architecture_reading.md
├── .gitignore                # Environment exclusions & credential security
└── README.md                 # Project documentation & execution blueprint
