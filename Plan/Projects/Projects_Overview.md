# Projects Workstream Plan — Portfolio Strategy

> Source: `Prompts/02_Projects_Generation_Prompt.md` + `Prompts/00_Candidate_Context.md`
> Goal: 5–10 production-grade GitHub projects that prove ML-systems depth to a Senior Staff / ML Platform Lead.

---

## Portfolio Narrative

Viewed together, the repos must say: *"This engineer bridges data engineering, ML systems, and platform engineering — production data flow, model lifecycle, observability, and ML inside a running platform."*

Each project: buildable locally via Docker Compose, production-equivalent architecture, functional React frontend, README order = Problem → Architecture → Setup → Usage → Design Decisions → Future Work.

---

## Build Sequencing (by hiring signal vs. effort)

| Order | Project | Why first | Phase |
|---|---|---|---|
| 1 | P1 Real-Time Anomaly Detection | Mirrors production XGBoost/anomaly work; highest ML-pivot signal | Phase 1 |
| 2 | P3 LLM RAG Q&A | Showcases LLM infra (Ollama, ChromaDB, LangGraph) — hot skill | Phase 1 |
| 3 | P5 Log Analytics + RCA | Directly mirrors real TSI Analyzer; authentic depth | Phase 2 |
| 4 | P6 Model Monitoring & Drift | Completes MLOps lifecycle story | Phase 2 |
| 5 | P2 Feature Store | Platform-within-platform; staff-level signal | Phase 3 |
| 6 | P7 Streaming Recommender | Flink + two-tower; stretch | Phase 3 |
| 7 | P4 ETL dbt+Airflow+Spark | Data-eng breadth; optional | Phase 3 |

> Build at least 3–4 (orders 1–4) before heavy applications. Others are stretch.

---

## Stack Coverage Matrix (target: full stack across portfolio)

| Tool | P1 | P2 | P3 | P4 | P5 | P6 | P7 |
|---|---|---|---|---|---|---|---|
| Kafka | ✅ | | ✅ | | ✅ | | ✅ |
| Flink | | | ✅ | | | | ✅ |
| Spark (PySpark) | | ✅ | | ✅ | ✅ | | |
| Airflow/Dagster | ✅ | | | ✅ | | ✅ | |
| MLFlow | ✅ | ✅ | | ✅ | | ✅ | |
| PyTorch/sklearn/XGBoost | ✅ | ✅ | | ✅ | ✅ | ✅ | ✅ |
| LangChain/LangGraph/RAG | | | ✅ | | | | |
| ChromaDB/Vector DB | | | ✅ | | ✅ | | |
| FastAPI/Flask | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| React + viz | ✅ | | ✅ | ✅ | | ✅ | ✅ |
| PostgreSQL/Redis | ✅ | ✅ | | ✅ | ✅ | ✅ | ✅ |
| MinIO/S3 | | | ✅ | ✅ | ✅ | | |
| dbt | | | | ✅ | | | |
| Prometheus/Grafana | | | | | ✅ | ✅ | |
| Docker Compose | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## Per-Project Generation Contract (from prompt)

When generating each project's full spec, produce in order:
1. Overview (name, tagline, seniority signal, Mermaid architecture, tech stack, folder tree, "why it matters" analogy)
2. Learning Roadmap — 4–5 phases with concept / production pattern / pitfall / "go deeper" refs
3. 15 Jira-style tickets (ID, title, type, epic, priority, story points, description, acceptance criteria, technical steps, dependencies, config details, definition of done)

Each per-project file in this folder holds the **scope skeleton**; expand to the full contract above when you start that project.

---

## Definition of Done (portfolio level)
- [ ] ≥4 projects complete with full READMEs
- [ ] Each runs end-to-end via `docker compose up`
- [ ] GitHub profile README ties the portfolio into one narrative
- [ ] No toy examples; every design decision documented
