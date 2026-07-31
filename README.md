#  Modern Data Platform & Architecture

[![GCP](https://img.shields.io/badge/GCP-Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/)
[![BigQuery](https://img.shields.io/badge/BigQuery-Data%20Warehouse-669DF6?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/bigquery)
[![dbt](https://img.shields.io/badge/dbt-Core%20v1.x-FF694B?style=for-the-badge&logo=dbt&logoColor=white)](https://www.getdbt.com/)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

An enterprise-grade, end-to-end data platform build tracking hands-on execution across cloud infrastructure, analytical data modeling, automated orchestration, and data governance.

---

##  System Architecture

![7-Layer Modern Data Platform Stack](architecture/7_layer_modern_data_platform.png)

### 7-Layer Technical Breakdown

| Layer | Functional Scope | Enterprise Tooling |
| :--- | :--- | :--- |
| **Layer 1: Sources** | Operational DBs, Third-party APIs, Streaming Logs | PostgreSQL, Salesforce API, IoT Payloads |
| **Layer 2: Ingestion** | Batch, Streaming, & Change Data Capture (CDC) | Apache Kafka, Debezium, Airbyte |
| **Layer 3: Storage** | Cloud Lakehouse & Analytical Data Warehouse | Google Cloud Storage, BigQuery |
| **Layer 4: Transformation**| Data Modeling, Business Logic, & Testing | dbt Core, PySpark, SQL |
| **Layer 5: Orchestration** | DAG Scheduling, Dependency Management, & Monitoring | Apache Airflow, Docker |
| **Layer 6: Serving** | BI Dashboards, Reverse ETL, & REST APIs | Looker, FastAPI |
| **Layer 7: Governance** | Cataloging, Lineage, Data Quality, & Access Control | GCP Dataplex, Great Expectations |

---

##  Repository Blueprint

```text
Data-Platform/
├── architecture/             # Architectural blueprints, Excalidraw diagrams, & system specs
│   └── 7_layer_modern_data_platform.png
├── dbt_project/              # dbt transformations, SQL models, tests, & semantic layer
├── terraform/                # Infrastructure as Code (IaC) provisioning GCP resources
├── notes/                    # Architecture deep dives, case studies, & trade-off analyses
│   └── day1_architecture_reading.md
├── .gitignore                # Environment exclusions & credential security
└── README.md                 # Project documentation & execution blueprint
