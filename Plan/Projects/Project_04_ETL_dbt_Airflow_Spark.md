# Project 04 — End-to-End ML Data Pipeline (dbt + Airflow + Spark)

> Build order: **7** (Phase 3, optional) · Data-eng breadth signal · Source theme: Prompt 02 / Project 4

## Tagline
Orchestrate ingest → Spark transform → dbt models → feature table → model training, with data-quality gates.

## Seniority Signal
Layered transformation (raw→staging→marts), data contracts/quality checks, orchestrated ML training DAG.

## Tech Stack
Airflow · PySpark · dbt · PostgreSQL · Great Expectations (or custom checks) · scikit-learn/XGBoost · FastAPI · React · Docker Compose.

## Architecture (sketch)
```mermaid
flowchart LR
  Gen[Event Simulator] --> Raw[(Raw)]
  Airflow --> Spark[Spark Transform] --> dbt[dbt Models] --> Feat[Feature Table]
  Feat --> Train[Model Train] --> API[FastAPI] --> UI[React Dashboard]
  DQ[Data Quality Checks] -.gate.-> dbt
```

## Scope Skeleton
- Epic A: Airflow + Spark + dbt + Postgres Compose
- Epic B: Event simulator (clickstream/fraud/demand)
- Epic C: Spark transforms + dbt model layers
- Epic D: Data-quality checks as DAG gates
- Epic E: Model training task (churn/fraud/forecast)
- Epic F: API + dashboard + README

## Open-Source Datasets (raw, messy data is ideal here)

| Dataset | What it is / size | License | Use it for | How to get |
|---|---|---|---|---|
| **NYC TLC Trip Records** | Monthly taxi trips, 100s of MB Parquet | NYC Open Data (public) | Primary: large raw → staging → marts medallion + demand model | `wget https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet` |
| **Online Retail II** | 1M+ UK e-commerce transactions | CC BY 4.0 (UCI) | Cleaning, dedup, customer marts, churn/RFM | UCI: `https://archive.ics.uci.edu/dataset/502/online+retail+ii` |
| **Olist E-commerce** | 100K multi-table orders | CC BY-NC | Joins across staging models, delivery prediction | Kaggle: `kaggle datasets download olistbr/brazilian-ecommerce` |
| **IEEE-CIS Fraud** | Labeled fraud transactions | Competition rules | Fraud-classifier training task | Kaggle: `kaggle competitions download -c ieee-fraud-detection` |

> **Recommended:** NYC TLC (great for Spark scale + a demand-forecast model) or Online Retail II (great for dbt cleaning layers + churn). Both let you show data-quality gates catching real messiness.

## How to Pursue Them (workflow)
1. **Land raw** files into `data/raw/` (or a local MinIO/Postgres `raw` schema) — leave them untouched.
2. **Spark transform** raw → **staging** (types, dedup, null handling); write back to Postgres.
3. **dbt models** build the **marts** layer (dimensions/facts + a feature table) on top of staging, with `tests:` (not_null, unique, accepted_values, relationships).
4. **Data-quality gate:** Great Expectations (or dbt tests) runs as an Airflow task that **fails the DAG** if checks break — bad data never reaches training.
5. **Train** a model from the feature table (churn / fraud / demand), log to MLflow.
6. **Serve** predictions via FastAPI + a dashboard; one Airflow DAG run does land → transform → test → train → register.

## Full Tool Stack (all free / local)
- **Orchestration:** Apache Airflow. **Transform:** PySpark. **Modeling layer:** dbt-core (dbt-postgres).
- **Warehouse:** PostgreSQL (raw / staging / marts schemas). **DQ:** Great Expectations or dbt tests.
- **ML:** scikit-learn / XGBoost. **Tracking:** MLflow. **API:** FastAPI. **Frontend:** React / Streamlit.
- **Infra:** Docker Compose.

## Free Deployment Map
| Component | Free host | Notes |
|---|---|---|
| Prediction API (FastAPI) | HF Spaces / Cloud Run | Serves the trained model |
| Dashboard | Streamlit Community Cloud / Vercel | Marts + predictions view |
| Warehouse | Neon Postgres (free) | Host the marts + feature table |
| Airflow + Spark + dbt | **Run locally** (heavy) | Record a DAG run; commit dbt docs + lineage graph |
| Training compute | Kaggle / Colab | Register artifact in-repo |

> **Deploy strategy:** publish the prediction API + dashboard reading from Neon; run the Airflow/Spark/dbt pipeline locally and showcase the medallion lineage + dbt docs in the README.

## Definition of Done
One-click DAG run produces trained model + served predictions; DQ gate blocks bad data; **demo dashboard deployed + linked.**
