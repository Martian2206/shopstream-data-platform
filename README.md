# ShopStream — E-Commerce Data Platform

A production-style data engineering platform built on **Databricks**, **PySpark**, **Delta Lake**, and **SQL**.

## Architecture

- **Medallion Architecture**: Bronze → Silver → Gold
- **Ingestion Patterns**: Streaming, Batch, CDC
- **Storage**: Delta Lake (ACID transactions, time travel, schema enforcement)
- **Compute**: Databricks (Community Edition for learning)

## Data Domains

| Domain | Source Pattern | Frequency |
|--------|--------------|-----------|
| Orders | Streaming | Real-time |
| Customers | CDC | Near real-time |
| Products | Batch | Daily/Weekly |
| Clickstream | Streaming | Real-time |

## Project Structure

```
DBX_Project/
├── src/                    # Pipeline source code
│   ├── data_generation/    # Synthetic data generators
│   ├── bronze/             # Raw ingestion pipelines
│   ├── silver/             # Cleaning & enrichment
│   ├── gold/               # Business aggregations
│   ├── governance/         # Access control & lineage
│   └── utils/              # Shared utilities
├── config/                 # Environment-specific configs
│   ├── dev/
│   ├── staging/
│   └── prod/
├── tests/                  # Unit & integration tests
├── notebooks/              # Exploratory notebooks
├── deployment/             # DABs & CI/CD configs
│   └── dabs/
└── docs/                   # Architecture & design docs
```

## Getting Started

1. Set up [Databricks Community Edition](https://community.cloud.databricks.com)
2. Create cluster `shopstream-dev` with latest LTS runtime
3. Clone this repo locally and follow the phase guides in `docs/`

## Tech Stack

- Databricks Community Edition (Free)
- PySpark / Spark SQL
- Delta Lake
- Python (Faker for data generation)
- Git / GitHub
