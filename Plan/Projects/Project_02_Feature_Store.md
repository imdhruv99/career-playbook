# Project 02 — ML Feature Store + Training Platform

> Build order: **5** (Phase 3) · Staff-level platform signal · Source theme: Prompt 02 / Project 2

## Tagline
A lightweight feature store (Redis online + PostgreSQL offline) with PySpark feature engineering and a feature-serving API — a simplified Feast/Tecton.

## Seniority Signal
Online/offline parity, point-in-time correctness, feature versioning, low-latency serving.

## Tech Stack
PySpark · Redis (online) · PostgreSQL (offline) · MLFlow · FastAPI · Docker Compose.

## Architecture (sketch)
```mermaid
flowchart LR
  Raw[(Raw Data)] --> S[PySpark Feature Jobs]
  S --> Off[(Postgres Offline Store)]
  S --> On[(Redis Online Store)]
  Off --> Train[Training] --> MLF[(MLFlow)]
  On --> Serve[Feature API - FastAPI] --> Model[Inference]
```

## Scope Skeleton
- Epic A: Storage layout (online/offline) + Compose
- Epic B: PySpark feature pipelines + registry metadata
- Epic C: Point-in-time correct training dataset builder
- Epic D: Feature-serving API (online lookups)
- Epic E: MLFlow integration + example model
- Epic F: Tests (parity checks) + README

## Open-Source Datasets (entity + event data with timestamps)

> A feature store needs **entities + time-stamped events** so you can prove point-in-time correctness. Pick one with clear user/item IDs and event timestamps.

| Dataset | What it is / size | License | Use it for | How to get |
|---|---|---|---|---|
| **Instacart Market Basket** | 3M grocery orders, user/product IDs, order times | Open (Instacart) | Primary: user & product features, point-in-time joins | Kaggle: `kaggle competitions download -c instacart-market-basket-analysis` |
| **MovieLens 25M** | 25M ratings with timestamps, user/movie IDs | GroupLens (research) | Clean entity/event features, easy to reason about | `wget https://files.grouplens.org/datasets/movielens/ml-25m.zip` |
| **Olist E-commerce** | 100K Brazilian orders, customers, products, timestamps | CC BY-NC | Rich multi-table features (customer, seller, order) | Kaggle: `kaggle datasets download olistbr/brazilian-ecommerce` |
| **Criteo Display Ads** | 45M ad clicks (sampled subset usable), labeled | Criteo research | Large-scale tabular feature serving demo | Kaggle / AWS Open Data |

> **Recommended:** Instacart or MovieLens 25M — both have natural entities (user, item) and event timestamps, perfect for online/offline parity + as-of joins.

## How to Pursue Them (workflow)
1. **Download** into `data/` (gitignored). Identify your **entity keys** (e.g., `user_id`, `product_id`) and the **event timestamp** column.
2. **Define features** (e.g., user 7-day order count, product reorder rate, avg basket size) as PySpark transformations writing to both stores.
3. **Offline store (Postgres):** keep full feature history with `event_timestamp` so training can do **as-of joins** (point-in-time correct).
4. **Online store (Redis):** keep only the *latest* feature value per entity key for low-latency serving.
5. **Build training set:** join labels to features using `event_timestamp <= label_time` — this is the headline correctness proof.
6. **Parity test:** for sample entities, assert the online value equals the recomputed offline value at the same timestamp.

## Full Tool Stack (all free / local)
- **Feature compute:** PySpark (local Spark in Docker).
- **Offline store:** PostgreSQL (feature history). **Online store:** Redis.
- **Registry/metadata:** a Postgres table or YAML feature definitions (lightweight Feast-style).
- **Tracking:** MLflow. **API:** FastAPI (online feature lookups).
- **Infra:** Docker Compose. **Example model:** scikit-learn/XGBoost trained from the offline store.

## Free Deployment Map
| Component | Free host | Notes |
|---|---|---|
| Feature-serving API (FastAPI) | HF Spaces (Docker) / Cloud Run | Online lookups |
| Offline store | Neon Postgres (free) | Feature history |
| Online store | Upstash Redis (free) | Latest-value serving |
| PySpark feature jobs | **Run locally** | Heavy; show output tables + README |
| MLflow artifacts | In-repo or Render free service | Example model registry |
| Training compute | Kaggle / Colab | Export example model |

> **Deploy strategy:** publicly host the feature-serving API + a small demo UI hitting Upstash/Neon; run Spark feature jobs locally and commit the produced feature tables as evidence.

## Definition of Done
Online/offline parity validated; feature versioning works; serving API < target latency; **live demo link added to portfolio.**
