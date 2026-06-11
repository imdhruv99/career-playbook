# Project 04 — Tickets: End-to-End ML Data Pipeline (dbt + Airflow + Spark)

> 15 tickets · Build order 7 (Phase 3, optional). Tech: Airflow, PySpark, dbt, Postgres, Great Expectations, sklearn/XGBoost, FastAPI, React, Docker Compose.
> Epics: A Infra · B Ingestion · C Transform · D Quality · E ML · F Serving/Quality.

| ID | Title | Type | Epic | Pri | Pts | Description / Acceptance / Key steps | Deps |
|---|---|---|---|---|---|---|---|
| ETL-001 | Compose stack (Airflow, Spark, dbt, Postgres) | Task | A | Critical | 5 | Runnable base; Airflow webserver/scheduler, Spark, Postgres; `docker compose up` green. | — |
| ETL-002 | Event data simulator | Story | B | High | 3 | Generate clickstream/fraud/demand events to raw landing; configurable rate + seed; labeled target. | ETL-001 |
| ETL-003 | Raw ingestion DAG | Story | B | High | 3 | Airflow DAG lands raw events to Postgres `raw` schema; idempotent; partitioned by date. | ETL-002 |
| ETL-004 | Spark transformation jobs | Story | C | Critical | 8 | Clean/normalize/aggregate raw→staging; reusable transforms; submitted via Airflow. | ETL-003 |
| ETL-005 | dbt staging + marts models | Story | C | Critical | 8 | Layered models (staging→intermediate→marts); tests + docs; feature mart output. | ETL-004 |
| ETL-006 | Data-quality gates (Great Expectations) | Story | D | High | 5 | Expectation suites on staging + marts; DAG fails on breach; HTML data docs published. | ETL-004, ETL-005 |
| ETL-007 | Feature table assembly | Story | C | High | 3 | Assemble model-ready feature table from marts; PIT-safe join; documented columns. | ETL-005 |
| ETL-008 | Model training task (churn/fraud/forecast) | Story | E | High | 5 | Train XGBoost/sklearn from feature table; log to MLflow; register best. | ETL-007 |
| ETL-009 | Orchestrated end-to-end DAG | Story | A | Critical | 5 | Single DAG: ingest→spark→dbt→DQ→features→train→register; retries + alerting. | ETL-003..008 |
| ETL-010 | Prediction/serving API (FastAPI) | Story | F | High | 3 | `/predict` loads registered model; batch + single; OpenAPI; API-key auth. | ETL-008 |
| ETL-011 | React dashboard | Story | F | Medium | 5 | Show pipeline run status, DQ results, model metrics, sample predictions. | ETL-010 |
| ETL-012 | Lineage + run metadata | Task | A | Medium | 3 | Capture dbt lineage + Airflow run metadata; expose a lineage view. | ETL-005, ETL-009 |
| ETL-013 | Observability (Prometheus + Grafana) | Task | F | Medium | 3 | DAG durations, task failures, DQ pass rate, model metrics over time. | ETL-009 |
| ETL-014 | Tests (unit + integration + e2e) | Task | F | High | 5 | dbt tests, transform unit tests, e2e DAG run on sample; CI green. | ETL-009, ETL-010 |
| ETL-015 | Documentation + architecture README | Task | F | High | 2 | Six-section README; Mermaid; explain medallion layering + DQ gating decisions. | all |

**Critical path:** 001→002→003→004→005→006→007→008→009. **Headline signal:** DQ-gated medallion architecture with orchestrated training.
