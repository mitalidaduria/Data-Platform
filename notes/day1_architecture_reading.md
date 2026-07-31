# Day 1 Architecture Case Study: Uber's Real-Time Data Platform

**Source:** Uber Engineering Blog

### 1. Problem Statement
Uber needed to process and analyze event data from millions of concurrent driver and rider apps in sub-second real-time to power dynamic pricing, fraud detection, and trip tracking.

### 2. Tools & Architecture Selected
* **Ingestion:** Apache Kafka for high-throughput event streaming.
* **Processing:** Apache Flink for real-time stateful stream processing.
* **Serving/Storage:** Apache Pinot for fast, low-latency analytical queries on real-time data.

### 3. Trade-offs & Lessons Learned
* **Cost vs. Latency:** Maintaining a persistent, high-memory Apache Pinot cluster introduces higher infrastructure overhead and operational complexity. However, this trade-off was necessary and accepted to achieve the sub-100ms query performance required for mission-critical live analytics.
