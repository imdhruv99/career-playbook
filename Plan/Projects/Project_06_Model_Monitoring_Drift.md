# Project 06 — ML Model Monitoring & Drift Detection System

> Build order: **4** (Phase 2) · Completes MLOps lifecycle story · Source theme: Prompt 02 / Project 6

## Tagline
Serve a model behind FastAPI, continuously monitor feature/prediction distributions, detect drift, and auto-trigger retraining.

## Seniority Signal
Production monitoring discipline, data + concept drift detection, automated retraining trigger, model version management.

## Tech Stack
FastAPI · Evidently AI (or custom drift) · Airflow (retrain trigger) · Prometheus + Grafana · MLFlow · PostgreSQL/Redis · Docker Compose.

## Architecture (sketch)
```mermaid
flowchart LR
  Client --> API[FastAPI Model Server]
  API --> Log[(Prediction + Feature Logs)]
  Log --> Drift[Drift Detector - Evidently]
  Drift -->|threshold breach| Airflow[Retrain DAG]
  Airflow --> MLF[(MLFlow Registry)] --> API
  API --> Prom[Prometheus] --> Graf[Grafana]
```

## Scope Skeleton
- Epic A: Model server + logging + Compose
- Epic B: Feature/prediction capture store
- Epic C: Data drift + concept drift detection
- Epic D: Airflow auto-retrain on threshold
- Epic E: Prometheus + Grafana dashboards
- Epic F: MLFlow versioning + README

## Open-Source Datasets (need a base model + a way to induce drift)

| Dataset | What it is / size | License | Use it for | How to get |
|---|---|---|---|---|
| **Telco Customer Churn** | 7K customers, churn label | Open (IBM sample) | Base churn model to monitor | Kaggle: `kaggle datasets download blastchar/telco-customer-churn` |
| **Bank Marketing** | 45K marketing contacts, subscribe label | CC BY 4.0 (UCI) | Base classifier; segment-shift drift | UCI: `https://archive.ics.uci.edu/dataset/222/bank+marketing` |
| **Electricity (Elec2)** | 45K records, classic concept-drift benchmark | Open (OpenML) | Built-in real concept drift over time | `from sklearn.datasets import fetch_openml; fetch_openml("electricity")` |
| **Covertype** | 581K rows, 7 forest classes | Open (UCI/OpenML) | Large multiclass; covariate drift demo | `fetch_openml("covertype")` |
| **IEEE-CIS Fraud** | Time-ordered labeled fraud | Competition rules | Time-split → natural distribution shift | Kaggle: `kaggle competitions download -c ieee-fraud-detection` |

> **Recommended:** **Elec2** (drift is already present — honest demo) or Telco Churn + a scripted perturbation (shift feature means / swap label relationship) to *induce* drift on demand for the live demo.

## How to Pursue Them (workflow)
1. **Split by time** (or split into reference vs production windows). Train the baseline model on the early window, register it in MLflow.
2. **Serve** the model behind FastAPI; log every request's **features + prediction** (and later, label) to Postgres.
3. **Reference window** = training distribution; **current window** = recent requests.
4. **Detect drift:** Evidently (or custom PSI/KS) compares current vs reference for input drift + prediction drift; performance decay computed once labels arrive.
5. **Induce drift** for the demo: feed the perturbed/late window so PSI crosses the threshold.
6. **Auto-retrain:** threshold breach triggers an Airflow DAG that retrains, runs Champion-Challenger, and promotes only if better. Dashboards show drift metrics + the retrain event.

## Full Tool Stack (all free / local)
- **Model server:** FastAPI. **Drift:** Evidently AI (or custom PSI/KS).
- **Retrain orchestration:** Airflow. **Registry/tracking:** MLflow.
- **Metrics:** Prometheus + Grafana. **Stores:** PostgreSQL (logs) + Redis (latest model state).
- **ML:** scikit-learn / XGBoost. **Infra:** Docker Compose.

## Free Deployment Map
| Component | Free host | Notes |
|---|---|---|
| Model server (FastAPI) | HF Spaces / Cloud Run | Logs features + predictions |
| Monitoring dashboard | Streamlit Community Cloud / Grafana Cloud | Drift + performance views |
| Database | Neon Postgres (free) | Prediction + feature logs |
| MLflow | Render free service / in-repo artifacts | Baseline + challengers |
| Airflow retrain | **Run locally** | Record the auto-retrain trigger |
| Training compute | Kaggle / Colab | Register models |

> **Deploy strategy:** host the model server + drift dashboard publicly (Neon-backed); demonstrate the Airflow auto-retrain loop locally with a recorded run.

## Definition of Done
Injected drift triggers automated retrain + model promotion; dashboards show drift metrics; **monitoring dashboard deployed + linked.**
