# Project 05 — Distributed Log Analytics + Root Cause Analysis Engine

> Build order: **3** (Phase 2) · Mirrors real TSI Analyzer — most authentic depth · Source theme: Prompt 02 / Project 5

## Tagline
Parse semi-structured device/router logs, cluster for root cause, and score system health in real time.

## Seniority Signal
Structured streaming at scale, unsupervised RCA clustering, embeddings on logs, health-scoring API — directly maps to production work.

## Tech Stack
Kafka → Spark Structured Streaming · PostgreSQL · HDBSCAN + Sentence Transformers · FastAPI · Grafana · Docker Compose.

## Architecture (sketch)
```mermaid
flowchart LR
  Logs[Log Simulator] --> K[(Kafka)]
  K --> SS[Spark Structured Streaming]
  SS --> PG[(Postgres)]
  PG --> RCA[HDBSCAN + SentenceTransformers]
  RCA --> H[Health Scoring API - FastAPI]
  PG --> Graf[Grafana Live Anomalies]
```

## Scope Skeleton
- Epic A: Kafka + Spark + Postgres + Grafana Compose
- Epic B: Realistic log simulator (router/network style)
- Epic C: Structured streaming parse + persist
- Epic D: Embedding + HDBSCAN RCA clustering
- Epic E: Health scoring API
- Epic F: Grafana dashboards + README

## Open-Source Datasets (real production logs)

| Dataset | What it is / size | License | Use it for | How to get |
|---|---|---|---|---|
| **Loghub** (LogPAI) | Largest collection of system logs: HDFS, BGL, Thunderbird, OpenStack, Spark, Linux, etc. | Open (research) | Primary: realistic log parsing + RCA clustering, closest to your TSI work | `git clone https://github.com/logpai/loghub` |
| **Loghub-2k** | 2,000-line samples of each above | Open (research) | Fast local iteration on parsing/templating | Inside the loghub repo (`*_2k.log`) |
| **HDFS_v1 (labeled)** | HDFS blocks labeled normal/anomalous | Open (research) | Supervised eval of anomaly detection | Loghub `HDFS/` + `anomaly_label.csv` |
| **BGL / Thunderbird** | Supercomputer logs with alert labels | Open (research) | Time-based anomaly + RCA at scale | Loghub `BGL/`, `Thunderbird/` |
| **Your own simulator** | Router/network-style logs you generate | Yours | Authentic mirror of TSI Analyzer; reproducible demo | Code in Epic B |

> **Recommended:** Loghub **BGL** or **HDFS** (labeled, well-studied) + your router-style simulator so the demo mirrors your real production RCA work.

## How to Pursue Them (workflow)
1. **Clone Loghub**; start with the `*_2k` samples to build the parser fast, then scale to the full log.
2. **Template the logs** (Drain algorithm) to convert free-text lines into structured templates + parameters — this is the core of log analytics.
3. **Replay as a stream:** producer reads log lines and publishes to Kafka with timestamps.
4. **Spark Structured Streaming** parses + persists structured events to Postgres.
5. **Embed** templates (Sentence Transformers) and **cluster** anomalous events with HDBSCAN; correlate by time window/service to surface candidate root causes.
6. **Health score** = anomaly density × severity per service; expose via API and visualize live in Grafana. Evaluate against HDFS/BGL labels.

## Full Tool Stack (all free / local)
- **Ingestion:** Kafka. **Stream processing:** Spark Structured Streaming.
- **Parsing:** Drain3 (log templating). **Embeddings:** Sentence Transformers (CPU). **Clustering:** HDBSCAN.
- **Store:** PostgreSQL. **API:** FastAPI (health scoring). **Dashboards:** Grafana.
- **Optional LLM summary:** Ollama local / Groq free tier to write an on-call-friendly explanation of the top cluster.
- **Infra:** Docker Compose.

## Free Deployment Map
| Component | Free host | Notes |
|---|---|---|
| Health-scoring API (FastAPI) | HF Spaces / Cloud Run | Serves cluster + health output |
| Dashboard | Grafana Cloud (free) / Streamlit | Live anomalies + health |
| Database | Neon Postgres (free) | Structured events + scores |
| Kafka + Spark streaming | **Run locally** | Heavy; record demo + document arch |
| Embeddings + HDBSCAN | CPU (in API container or Kaggle for scale) | No GPU required |
| LLM summary (optional) | Groq / Gemini free tier | Don't hardcode keys |

> **Deploy strategy:** host the health-scoring API + a Streamlit/Grafana dashboard reading from Neon; run the Kafka→Spark pipeline locally and present the RCA clustering results + diagram in the README.

## Definition of Done
Live logs → clustered root causes → health score; Grafana shows anomalies in real time; **demo slice deployed + linked.**
