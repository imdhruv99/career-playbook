# Production-Grade Projects Generation Prompt
> Attach this file + `00_Candidate_Context.md` when asking for project generation.

---

## My Goal

I want to build **5–10 production-grade projects** that simultaneously:

1. **Demonstrate 6–7 years of engineering depth** to a Senior ML Engineer / MLOps / AI Infrastructure hiring manager
2. **Teach me mastery** of the tools while building — not just toy usage, but the kind of depth I'd need in a production environment
3. **Tell a coherent story** when viewed together on my GitHub profile — they should feel like the portfolio of someone who bridges data engineering, ML systems, and platform engineering
4. **Be completable incrementally** — each project is scoped to be meaningful but not indefinitely large

I am not a beginner. I have 6.5+ years of production engineering experience including Kafka at 1M msg/sec, ML models in production, self-hosted LLM infra, and end-to-end platform builds. The projects should reflect that maturity — not "hello world" ML, but systems-thinking + ML integration.

---

## Technical Stack Requirements

Every project must use a relevant subset of:

| Category | Tools |
|---|---|
| Data Processing | Apache Spark (PySpark), Apache Flink |
| Orchestration | Apache Airflow or Dagster |
| Streaming | Apache Kafka |
| ML/DL | PyTorch, scikit-learn, XGBoost, HuggingFace |
| MLOps | MLFlow (experiment tracking + model registry), DVC (optional) |
| Backend | Python, FastAPI or Flask |
| Frontend | React (with a data viz library — Recharts, D3.js, or Plotly) |
| Databases | PostgreSQL, Redis |
| Object Storage | MinIO (local) or S3 (cloud) |
| Cloud | AWS or GCP or Azure (at least one cloud service per project) |
| Containers | Docker, Docker Compose (local), Kubernetes (for production-ready projects) |
| Monitoring | Prometheus + Grafana, or OpenTelemetry |
| SQL | dbt (for transformation layer) |

Not every project uses every tool. Choose tools based on what is architecturally appropriate. The goal is that across all projects, the full stack is covered.

---

## Project Structure Requirements

### For Each Project, Provide:

#### 1. Project Overview
- **Project Name** (memorable, production-style name)
- **Tagline** (one sentence — what problem it solves and for whom)
- **Seniority Signal** (which specific aspects demonstrate 6–7 years of experience)
- **Architecture Diagram** (ASCII or Mermaid) — show data flow from ingestion to serving
- **Tech Stack** (exact tools and versions where relevant)
- **Folder Structure** (full directory tree with descriptions for each folder/file)
- **Why This Project Matters** (real-world analogy — where would you see this at a company like Uber, Netflix, LinkedIn, or Stripe?)

#### 2. Learning Roadmap (Mastery-Focused)
- Break the project into **4–5 phases** with clear learning objectives per phase
- For each phase: what concept is being learned, what production pattern is being applied, what pitfall to be aware of
- Include **"Go Deeper" references** — specific documentation sections, papers, or talks for each major concept

#### 3. 15 Jira-Style Tickets
Each ticket must include:
- **Ticket ID** (e.g., `PROJ-001`)
- **Title** (concise action statement)
- **Type** (Story / Task / Spike / Bug)
- **Epic** (which feature area it belongs to)
- **Priority** (Critical / High / Medium / Low)
- **Story Points** (estimate 1–13, Fibonacci scale)
- **Description** (3–5 sentences on what and why)
- **Acceptance Criteria** (bullet list — specific, testable conditions for "done")
- **Technical Steps** (ordered list of implementation steps — detailed enough to start coding)
- **Dependencies** (which other tickets must be completed first)
- **Configuration Details** (environment variables, config files, infra specs needed)
- **Definition of Done** (specific artifacts, test coverage, documentation)

Tickets should cover the full lifecycle:
- Infrastructure setup and configuration
- Data pipeline / ingestion layer
- Core ML model training and evaluation
- MLOps pipeline (tracking, versioning, promotion)
- Backend API layer
- Frontend dashboard
- Monitoring and observability
- Testing (unit, integration, end-to-end)
- Documentation and README

---

## Projects I Want (Themes — Refine and Finalize)

Generate projects that cover these domains. Use your judgment to design the most impactful version of each:

### Project 1 — Real-Time Anomaly Detection Platform
- Stream sensor/event data via Kafka
- Detect anomalies using Isolation Forest, LSTM Autoencoder
- Serve alerts via FastAPI
- Dashboard in React
- MLFlow for model management
- Dagster or Airflow for retraining pipeline

### Project 2 — ML Feature Store + Training Platform
- Build a lightweight feature store backed by Redis (online) + PostgreSQL (offline)
- PySpark for feature engineering at scale
- MLFlow for experiment tracking
- REST API to serve features to models at inference time
- This is a platform-within-a-platform — think Feast or Tecton, but simplified

### Project 3 — LLM-Powered Document Q&A + RAG Pipeline
- Ingest documents into MinIO
- Kafka → Flink → chunk and embed → ChromaDB or Weaviate
- LLM backend: Ollama (local) or OpenAI-compatible API
- LangChain / LangGraph for chain orchestration
- React frontend with streaming responses (SSE or WebSockets)
- Show metadata filtering, hybrid search, reranking

### Project 4 — End-to-End ML Data Pipeline with dbt + Airflow + Spark
- Simulate raw event data ingestion (clickstream, IoT, or financial transactions)
- Airflow DAGs orchestrate: ingest → Spark transformation → dbt models → feature table → model training
- Include data quality checks (Great Expectations or custom)
- Final model: churn prediction, fraud detection, or demand forecasting
- Full backend API + simple React dashboard

### Project 5 — Distributed Log Analytics + Root Cause Analysis Engine
- Parse semi-structured logs (simulate router/network device logs)
- Kafka ingestion → Spark Structured Streaming → PostgreSQL
- Root cause clustering using HDBSCAN / Sentence Transformers
- Health scoring API (FastAPI)
- Grafana dashboard for live log anomalies

### Project 6 — ML Model Monitoring & Drift Detection System
- Deploy a production ML model behind FastAPI
- Collect prediction logs and feature distributions continuously
- Detect data drift and concept drift (use Evidently AI or custom)
- Trigger automated retraining via Airflow when drift threshold breached
- Prometheus + Grafana for monitoring
- MLFlow for model version management

### Project 7 — Streaming Recommendation Engine
- Kafka event stream: user interactions (clicks, views, purchases)
- Flink for real-time session aggregation
- Collaborative filtering or two-tower model (PyTorch)
- Redis for low-latency recommendation serving
- FastAPI recommendation endpoint
- React UI showing personalized recommendations in real time

---

## Output Format

For each project, produce output in this order:

```
# [Project Name]

## Overview
...

## Architecture
(Mermaid diagram)

## Tech Stack
...

## Folder Structure
(Full tree)

## Learning Roadmap
Phase 1: ...
Phase 2: ...
...

## Tickets
### PROJ-001: ...
...
### PROJ-015: ...
```

---

## Constraints

- Projects must be **buildable locally** using Docker Compose — production-equivalent architecture, local execution
- Include a `docker-compose.yml` sketch in the folder structure for each project
- Do NOT generate shallow toy examples — every design decision should have a rationale
- If a project would normally require a paid cloud service, provide a self-hosted alternative using Docker
- Frontend should be functional and informative — not just a placeholder
- Each project should be independently deployable (not dependent on completing another project first)
- README structure for each project should follow: Problem → Architecture → Setup → Usage → Design Decisions → Future Work

---

## What Success Looks Like

When a Senior Staff Engineer or ML Platform Lead at a company like Stripe, Cloudflare, Databricks, or Hugging Face reviews my GitHub, they should think:
> "This person has actually built production data and ML systems. They understand data flow, model lifecycle management, observability, and how to put ML into a running platform — not just Jupyter notebooks."
