# Resume Rewrite Prompt
> Attach this file + `00_Candidate_Context.md` when asking for resume help.

---

## What I Need

I need **two separate, professionally written, ATS-optimized resumes** in **LaTeX format**:

1. **Resume A — Senior Platform / DevOps Engineer** (for Track B applications)
2. **Resume B — Senior ML / MLOps / AI Infrastructure Engineer** (for Track A applications — primary target)

Both resumes are for the **same person** (see `00_Candidate_Context.md` for full background), but each is positioned and keyworded for its target role family. I will apply with both simultaneously, with Resume B being the priority.

---

## Anti-AI Detection Requirements (Critical)

The final LaTeX resume **must not trigger AI-content detectors**. Implement the following human-writing patterns throughout:

- Use **em dashes** (`---`) and **en dashes** (`--`) naturally, not bullet-only lists
- Use varied sentence starters — avoid repetitive "Developed...", "Built...", "Implemented..." openers
- Mix **action verb tenses** occasionally (present and past), as a human writer would
- Include **specific numbers, time ranges, and context** that feel lived-in, not templated
- Use **non-symmetric phrasing** — avoid perfectly parallel constructions in every bullet
- Occasionally use **abbreviated technical terms** the way practitioners actually write them (e.g., "K8s", "ML pipeline", "on-call rotation")
- Avoid overly polished corporate filler phrases like "demonstrated expertise in", "spearheaded transformation", "leveraged synergies"
- **No arrows (→) as decorative separators** in bullet text — use them only where they are semantically meaningful (A → B flow)
- **No excessive long hyphen decorators** at the start of every sub-point

---

## Achievement Writing Formula (XYZ)

Every significant bullet in the Experience section must follow:

> **Action verb + What + Measurable Result + Scale/Context**

**Weak example:**
Worked on Kafka cluster upgrades.

**Strong example:**
Orchestrated rolling upgrades for Kafka clusters across 14 environments—covering 3 to 135 nodes per cluster—maintaining zero message loss at peak throughputs of 1M events/second.

Use this formula for every quantifiable impact. Pull metrics from the candidate context:
- $40,000/month savings per environment
- 56 Storm clusters (4 × 14 environments)
- 50–70 PagerDuty alert reduction
- 80+ microservices, blue-green deployments
- 100+ engineers impacted
- 60 TSEs using TSI Analyzer
- 6+ knowledge sessions, 100+ attendees
- 2.5 years as sole architect and developer
- 4 cloud bringups
- 6.5 years total experience

---

## Resume A — Senior Platform / DevOps Engineer

### Positioning Statement (Summary)
Frame as: Distributed systems and platform engineering specialist with ML augmentation skills. Deep experience in large-scale cluster operations, Kubernetes, multi-cloud infrastructure, and integrating ML systems into production platforms.

### Key Sections & Emphasis

**Summary (3–4 lines):**
- Platform / distributed systems focus
- Mention: Kafka, Storm, Kubernetes, multi-cloud, large-scale infra
- Briefly hint at ML integration work to signal versatility
- Tone: Systems-thinking, reliability-obsessed, scale-aware

**Skills Section:**
Prioritize in this order:
1. Orchestration & Streaming: Kafka, Storm, Flink, Airflow
2. Container & Cloud: Kubernetes, AWS/GCP/Azure, CI/CD, blue-green
3. Languages: Python, Bash, SQL
4. ML (secondary): XGBoost, scikit-learn, Dagster, MLFlow
5. Databases & Storage: PostgreSQL, Redis, MinIO

**Experience Bullets for HPE/Juniper:**
- Lead with infrastructure scale (56 clusters, 14 environments, 1M msg/sec)
- Include the $40K/month cost reduction
- Include the blue-green K8s deployment ownership
- Include cloud bringups (4 clouds from scratch)
- Mention XGBoost lag prediction briefly as "ML-augmented observability"
- Include knowledge sessions impact (100+ engineers, 6 sessions)

**Projects:**
- TSI Analyzer: Frame as "distributed diagnostics platform" — backend-heavy, production ML pipelines, MLOps, sole architect
- Network Chaos Engine: Telemetry ingestion pipeline

---

## Resume B — Senior ML / MLOps / AI Infrastructure Engineer

### Positioning Statement (Summary)
Frame as: ML Systems Engineer with production experience deploying anomaly detection, LLM infrastructure, and real-time prediction systems on large-scale distributed data platforms. Background in platform engineering provides deep infra intuition for building reliable ML pipelines at scale.

### Key Sections & Emphasis

**Summary (3–4 lines):**
- ML/MLOps/AI infra focus
- Mention: production ML, MLOps pipelines, LLM infrastructure, real-time prediction, Dagster, MLFlow
- Signal platform depth as a differentiator (not every ML engineer has operated Kafka at 1M msg/sec)
- Tone: Research-to-production bridge, systems-depth, reliability-aware ML engineer

**Skills Section:**
Prioritize in this order:
1. ML/DL: PyTorch, scikit-learn, XGBoost, Isolation Forest, HDBSCAN, AutoEncoder, LSTM Autoencoder
2. LLM/AI: LangChain, LangGraph, RAG, Ollama, Sentence Transformers, BERT, Llama 3, Gemma 4
3. MLOps: Dagster, MLFlow, Champion-Challenger evaluation, model registry
4. Data/Streaming: Kafka, Flink, Airflow, Apache Storm
5. Infrastructure: Kubernetes, ChromaDB, MinIO, GPU servers (Nvidia L40)
6. Backend: Python, Flask, PostgreSQL, Redis
7. Cloud: AWS, GCP, Azure

**Experience Bullets for HPE/Juniper:**
- Lead with ML production impact: XGBoost lag prediction → 50–70 PagerDuty alert reduction across 14 environments
- Describe LLM infrastructure in detail (self-hosted, GPU setup, ChromaDB, RAG)
- Describe all TSI Analyzer ML sub-systems: anomaly detection, root cause analysis, health forecasting
- Mention Flink + Kafka + MinIO → ChromaDB ingestion pipeline for LLM context
- Briefly acknowledge infra scale as foundational to ML work (operates the data pipelines himself)
- Include cost reduction metric ($40K/month) — shows business awareness

**Projects:**
- TSI Analyzer: Lead with ML systems: anomaly detection (4 ML sub-projects), LLM infra, Champion-Challenger MLOps, Dagster + MLFlow
- Network Chaos Engine: Telemetry pipeline for data infrastructure

---

## LaTeX Format Requirements

- Clean, professional, single-column or two-column layout (your choice, optimized for readability)
- ATS-safe: no tables for core content, no images, no headers in table cells
- Use standard LaTeX packages: `geometry`, `hyperref`, `enumitem`, `fontenc`, `inputenc`, `titlesec`
- Font: Garamond or similar serif for headings, clean sans-serif for body — or a well-known resume template like `moderncv` or `altacv` (use your judgment for which passes ATS better)
- Section order:
  1. Header (Name, Contact, GitHub, LinkedIn)
  2. Professional Summary
  3. Skills
  4. Experience (reverse chronological)
  5. Projects
  6. Education
  7. Certifications (if any)
- Keep to **1–2 pages max** — prefer 1 page if experience can be conveyed tightly

---

## Output Deliverables

1. `resume_platform_devops.tex` — Full LaTeX source for Resume A
2. `resume_ml_mlops.tex` — Full LaTeX source for Resume B
3. A brief **ATS keyword analysis** for each resume — list the top 15 keywords embedded and why they were chosen

---

## Additional Instructions

- Do NOT hallucinate metrics or experiences not found in `00_Candidate_Context.md`
- If something is ambiguous, err on the conservative side and ask
- Use the candidate's real GitHub links: https://github.com/imdhruv99
- LinkedIn URL placeholder: `linkedin.com/in/dhruv-prajapati` (candidate should verify and update)
- Current company: HPE (formerly Juniper Networks — acknowledge acquisition context in dates if needed)
