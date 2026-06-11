# ATS Keyword Analysis

> Companion to `resume_ml_mlops.tex` (Resume B) and `resume_platform_devops.tex` (Resume A).
> Use this to tune each resume against a specific job description before applying.

---

## Resume B — Senior ML / MLOps / AI Infrastructure (PRIMARY)

### Top 15 Embedded Keywords + Rationale

| # | Keyword | Why it's there |
|---|---|---|
| 1 | MLOps | Core role title family; appears in summary, experience, skills |
| 2 | Model registry / Champion–Challenger | Signals production model lifecycle ownership, not notebooks |
| 3 | Dagster | Pipeline-as-code orchestration; differentiates from Airflow-only candidates |
| 4 | MLflow | Most-searched MLOps tracking tool in JDs |
| 5 | LLM inference / serving | Hottest 2025–26 hiring keyword; backed by real GPU work |
| 6 | RAG | Retrieval-augmented generation; near-mandatory for AI infra roles |
| 7 | LangChain / LangGraph | Agentic orchestration; common JD requirement |
| 8 | Vector database / ChromaDB | Pairs with RAG; ATS often screens for it |
| 9 | PyTorch | Primary DL framework keyword |
| 10 | XGBoost | Production ML credibility (lag prediction) |
| 11 | Anomaly detection (Isolation Forest, LSTM Autoencoder, HDBSCAN) | Demonstrates breadth of ML methods |
| 12 | Apache Kafka / Flink | Streaming ML data plane; rare combined with ML depth |
| 13 | Kubernetes | Model-serving infra keyword; backed by CKA/CKS |
| 14 | Feature engineering / pipelines | Data-to-model lifecycle keyword |
| 15 | GPU (NVIDIA L40) | Signals real hardware/infra experience, not just API calls |

### Tuning Notes
- For "ML Platform" JDs → push feature store, model registry, serving language higher.
- For "Applied Scientist" JDs → de-emphasize; this resume is engineering-leaning.
- Mirror the JD's exact tool spellings (e.g., "scikit-learn" vs "sklearn").

---

## Resume A — Senior Platform / DevOps Engineer (FALLBACK)

### Top 15 Embedded Keywords + Rationale

| # | Keyword | Why it's there |
|---|---|---|
| 1 | Kubernetes | Core platform keyword; backed by CKA/CKS |
| 2 | Blue-green deployment | Release-strategy keyword; concrete 80+ services |
| 3 | Apache Kafka | Distributed streaming at 1M msg/sec — standout metric |
| 4 | Apache Storm | Large-fleet ops (56 clusters); rare differentiator |
| 5 | Apache Flink | Stream processing breadth |
| 6 | Terraform / IaC | Infrastructure-as-code; near-universal JD requirement |
| 7 | CI/CD (Jenkins, ArgoCD) | Delivery pipeline keyword |
| 8 | Multi-cloud (AWS/Azure/GCP) | Cloud breadth; 4 cloud bringups |
| 9 | Prometheus / Grafana | Observability stack keyword |
| 10 | SLI / SLO | SRE-adjacent reliability keyword |
| 11 | Python / Bash | Automation languages |
| 12 | Docker / Helm | Container packaging keywords |
| 13 | Cost optimization ($40K/mo) | Business-impact signal |
| 14 | DevSecOps / Trivy / CKS | Security-in-pipeline keyword |
| 15 | Distributed systems | Senior/staff-level framing keyword |

### Tuning Notes
- For "SRE" JDs → lead with SLI/SLO, on-call, incident metrics.
- For "Cloud/Infra" JDs → push Terraform, multi-cloud, cost optimization higher.
- Keep ML as a single "ML-augmented observability" line — supporting, not leading.

---

## Anti-AI-Detection Checklist (applied to both)
- [x] Em dashes (---) and en dashes (--) used naturally
- [x] Varied sentence starters; not every bullet begins with a verb
- [x] Mixed present/past tense as a human writer would
- [x] Practitioner abbreviations (K8s, on-call, IaC)
- [x] Non-symmetric phrasing; no perfectly parallel bullets
- [x] No decorative arrows; arrows only for real A→B flow
- [x] Specific, lived-in numbers and context
