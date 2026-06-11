# Project 07 — Streaming Recommendation Engine

> Build order: **6** (Phase 3, stretch) · Real-time ML serving signal · Source theme: Prompt 02 / Project 7

## Tagline
Real-time personalized recommendations from a user-interaction stream using session aggregation and a two-tower model.

## Seniority Signal
Real-time session features (Flink), two-tower retrieval (PyTorch), low-latency serving (Redis), online personalization.

## Tech Stack
Kafka · Flink (session aggregation) · PyTorch (two-tower / collaborative filtering) · Redis · FastAPI · React · Docker Compose.

## Architecture (sketch)
```mermaid
flowchart LR
  Ev[Interaction Stream] --> K[(Kafka)]
  K --> F[Flink Session Aggregation]
  F --> Redis[(Redis Feature/Index)]
  Model[Two-Tower PyTorch] --> Redis
  Redis --> API[Recommend API - FastAPI] --> UI[React Real-Time UI]
```

## Scope Skeleton
- Epic A: Kafka + Flink + Redis Compose
- Epic B: Interaction event stream simulator
- Epic C: Flink session aggregation features
- Epic D: Two-tower model train + embedding index
- Epic E: Low-latency recommend API
- Epic F: React real-time UI + README

## Open-Source Datasets (user–item interaction events with timestamps)

| Dataset | What it is / size | License | Use it for | How to get |
|---|---|---|---|---|
| **MovieLens 25M** | 25M timestamped ratings, user/movie IDs | GroupLens (research) | Primary: two-tower training + session replay | `wget https://files.grouplens.org/datasets/movielens/ml-25m.zip` |
| **RetailRocket** | 2.7M e-commerce events (view/addtocart/transaction) | CC BY-NC-SA | Realistic session/clickstream recommendations | Kaggle: `kaggle datasets download retailrocket/ecommerce-dataset` |
| **YooChoose / RecSys 2015** | 33M click sessions + buys | Open (research) | Session-based recommendation (closest to streaming) | Kaggle / RecSys challenge mirror |
| **Amazon Reviews 2023** | Reviews + metadata per category (UCSD) | Open (research) | Cold-start + content features (two-tower item tower) | `https://amazon-reviews-2023.github.io/` |

> **Recommended:** MovieLens 25M for a clean two-tower demo, or RetailRocket/YooChoose if you want a true **session-based streaming** story (events arrive, recs update live).

## How to Pursue Them (workflow)
1. **Download**; sort events by timestamp per user to reconstruct realistic sessions.
2. **Replay as a stream:** producer emits interaction events to Kafka in timestamp order.
3. **Flink** aggregates rolling **session features** (recent items, categories, dwell) into Redis keyed by user.
4. **Train two-tower** (user tower + item tower) offline in PyTorch; export item embeddings + build an ANN index (FAISS/HNSW) for candidate generation.
5. **Serve:** recommend API reads the user's live session features, queries the ANN index for candidates, applies a light ranker, returns top-N under a low-latency budget; fall back to popularity for cold start.
6. **Evaluate** offline (recall@k, NDCG) and show live updates in the UI as new events stream in.

## Full Tool Stack (all free / local)
- **Ingestion:** Kafka. **Session features:** Apache Flink.
- **Model:** PyTorch two-tower / collaborative filtering. **ANN index:** FAISS or HNSWlib.
- **Online store:** Redis (session features + embeddings/index). **API:** FastAPI. **Frontend:** React (real-time).
- **Infra:** Docker Compose.

## Free Deployment Map
| Component | Free host | Notes |
|---|---|---|
| Recommend API (FastAPI) | Cloud Run / HF Spaces | Precomputed embeddings + ANN index loaded in |
| Frontend (React) | Vercel | Real-time recommendation UI |
| Online store | Upstash Redis (free) | Session features + cached recs |
| Kafka + Flink | **Run locally** | Heavy; document streaming arch + demo video |
| Model training | Kaggle / Colab free GPU | Export embeddings + ANN index, serve them |

> **Deploy strategy:** host the recommend API + React UI with the item embeddings/ANN index baked in (served from Upstash); run Kafka→Flink session aggregation locally and showcase it via README + recorded demo.

## Definition of Done
Live interactions update recommendations in real time; serving meets latency target; **live demo link added to portfolio.**
