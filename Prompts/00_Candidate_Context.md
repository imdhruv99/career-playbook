# Dhruv Prajapati — Master Candidate Context

> Attach this file to EVERY conversation. This is the single source of truth about the candidate.

---

## Identity & Snapshot

| Field            | Value                                             |
| ---------------- | ------------------------------------------------- |
| Name             | Dhruv Prajapati                                   |
| Total Experience | ~6.5+ Years                                       |
| Current Company  | HPE (post-Juniper Networks acquisition)           |
| Current Title    | Senior Platform Engineer / Senior DevOps Engineer |
| Effective CTC    | ~₹XX–XX LPA                                       |
| Target CTC       | ₹80L – ₹1Cr+                                      |
| Target Timeline  | 6–9 Months                                        |
| GitHub           | https://github.com/imdhruv99                      |

---

## Career Pivot Goal

**From:** Senior DevOps / Platform Engineer
**To:** Senior ML Engineer / Senior MLOps Engineer / Senior AI Infrastructure Engineer

The last **3 years of real production work** has been heavily in **Machine Learning, Big Data, and AI Infrastructure**, but the resume and public positioning still reflect a DevOps engineer. The pivot is already happening — it needs to be reflected properly.

Two parallel tracks:

- **Track A (Primary):** Senior ML Engineer / Senior MLOps Engineer / Senior AI Infrastructure Engineer
- **Track B (Fallback/Parallel):** Senior Platform Engineer / Senior Software Engineer / Distributed Systems Engineer

---

## Core Competency Map

### Infrastructure & Platform (Deep)

- Kubernetes (multi-cloud, 80+ microservices, blue-green deployments)
- Apache Storm (cluster upgrades across 56 clusters, 14 environments, 5–150+ VMs per cluster)
- Apache Kafka (cluster upgrades, 14 environments, up to 1M messages/sec, 256GB RAM nodes, 3–135 VMs per cluster)
- Apache Airflow (cluster bringup, management)
- Apache Flink (pipelines, data ingestion)
- Cloud Infrastructure (multi-cloud bringup: Kafka, Airflow, Storm, K8s services, DNS configuration)
- CI/CD, Blue-Green Deployment Strategy

### ML / AI / Data (Production Experience)

- XGBoost (production lag prediction for Storm, Kafka, Flink — live system, reduces 50–70 PagerDuty alerts across 14 environments)
- Anomaly Detection: Isolation Forest, HDBSCAN, DBSCAN, AutoEncoder, LSTM Autoencoder
- NLP: Sentence Transformers, BERT
- LLM Infrastructure: Llama 3, Gemma 4 on in-house GPU servers
- GPU Server: 2x Nvidia L40 (45GB VRAM each), 512GB RAM, 2TB Storage
- Vector Database: ChromaDB (self-hosted)
- MLOps: MLFlow, Dagster (pipeline-as-code), Champion-Challenger evaluation, ensemble model selection
- RAG pipelines, LangChain, LangGraph
- Data pipelines: Flink → Kafka → MinIO → ChromaDB

### Backend & Application

- Python (primary), Flask
- PostgreSQL, Redis
- React, D3.js (frontend)
- Server-Sent Events
- REST APIs, system design

### Observability & Cost

- Reduced unused metrics ingestion: **$40,000 savings per environment per month**

---

## Production Projects (Detailed)

### Project 1 — Mist AI Platform (HPE / Juniper)

_Self-driving, AI-native network management platform_

**Dhruv's Contributions:**

1. **Apache Storm Cluster Upgrades**
   - Scope: 4 Storm clusters × 14 environments = 56 clusters
   - VM range per cluster: 5 to 150+ VMs
   - Included: AMI image upgrades, Python codebase migration, topology upgrades

2. **Apache Kafka Cluster Upgrades**
   - Scope: 14 environments, 3–135 VMs per cluster
   - Highest throughput clusters: 1 million messages/second
   - VM specs: 256GB RAM nodes

3. **Cost Reduction — Metrics Ingestion**
   - Removed unused metrics ingestion pipelines
   - Savings: **$40,000 per environment per month**

4. **Kubernetes Deployment Ownership**
   - Managed deployment cycle across multiple clouds
   - 80+ Kubernetes microservices upgraded using blue-green deployment strategy

5. **ML-Based Lag Prediction (Production ML System)**
   - Implemented XGBoost models to predict lag in Storm topologies, Kafka topics, and Flink views
   - Provides early warnings to on-call engineers before lags escalate
   - **Live in production**, actively reducing 50–70 PagerDuty alerts across 14 environments
   - Direct impact: Reduced on-call burden for 100+ engineers

6. **Cloud Bringups (x4)**
   - Bootstrapped Kafka, Airflow, Storm clusters, Kubernetes services from scratch
   - Configured DNS, validated end-to-end connectivity

7. **Knowledge Enablement**
   - Groomed team members and TSEs on Mist product codebase, infra, automation, and platform internals
   - Delivered 6+ sessions with 100+ attendees per session
   - Topics: platform fundamentals, infra flows, automation codebase

---

### Project 2 — TSI Analyzer (Sole Architect + Developer)

_Enterprise backend-heavy diagnostics platform for Juniper 128T / SSR Routers_
_Impact: 60+ Technical Support Engineers actively use this platform_

**Role:** End-to-end — Architecture (HLD & LLD), Infrastructure, Development, MLOps, ongoing ownership
**Duration:** ~2.5 years, solo builder

#### Core Platform

- Parses diagnostics/support files generated from Juniper 128T / SSR Routers
- Backend: Python, Flask
- Frontend: React, D3.js
- Database: PostgreSQL, Redis
- Infrastructure: MinIO, Server-Sent Events

#### Sub-Project A — Network Interface Anomaly Detection

- Isolation Forest + ensemble of algorithms
- Champion-Challenger evaluation framework
- Best model auto-selected for production
- Pipeline: Dagster (pipeline-as-code) + MLFlow (model registry & tracking)

#### Sub-Project B — Device Interface Anomaly Detection

- Same pipeline architecture as above
- Independent model training and evaluation per device interface type

#### Sub-Project C — System-Wide Anomaly Detection, Root Cause Analysis & Health Forecasting

- Input: 80+ SSR router diagnostic commands
- Algorithms: HDBSCAN, DBSCAN, Isolation Forest, AutoEncoder, LSTM Autoencoder, Sentence Transformers, BERT
- Pipeline: Dagster + MLFlow
- Goal: System-wide health scoring, root cause identification, failure forecasting

#### Sub-Project D — LLM & AI Infrastructure

- Self-hosted open-source LLMs: Llama 3, Gemma 4
- Hardware: 2× Nvidia L40 (45GB VRAM each), 512GB RAM, 2TB storage
- Vector DB: ChromaDB (self-hosted)
- Flink pipelines: Ingest logs from Kafka into ChromaDB (logs originate from MinIO)
- Stack: Ollama, LangChain, LangGraph, RAG

---

### Project 3 — GitHub Projects (Public)

#### Network Chaos Engine

- **URL:** https://github.com/imdhruv99/Network-Chaos-Engine
- High-performance Network Telemetry Generator and Ingestion Pipeline

#### Apache Airflow Practicals

- **URL:** https://github.com/imdhruv99/Apache-Airflow-Practical
- Practical Airflow DAG patterns and orchestration examples

---

## Full Skills Inventory

| Category         | Skills                                                         |
| ---------------- | -------------------------------------------------------------- |
| Languages        | Python, SQL, Bash                                              |
| ML/DL Frameworks | PyTorch, Scikit-Learn, XGBoost                                 |
| MLOps            | MLFlow, Dagster, Champion-Challenger, Model Registry           |
| LLM/AI           | LangChain, LangGraph, RAG, Ollama, Sentence Transformers, BERT |
| Vector DB        | ChromaDB                                                       |
| Streaming        | Apache Kafka, Apache Flink, Apache Storm                       |
| Orchestration    | Apache Airflow, Dagster                                        |
| Backend          | Flask, Redis, PostgreSQL, REST APIs                            |
| Frontend         | React, D3.js                                                   |
| Object Storage   | MinIO                                                          |
| Containers       | Kubernetes, Docker                                             |
| Cloud            | AWS, Azure, GCP (multi-cloud exposure)                         |
| Infra            | AMI, DNS, Blue-Green Deployment, CI/CD                         |
| Observability    | PagerDuty, Metrics pipelines, cost engineering                 |

---

## Target Roles (Priority Order)

1. Senior ML Engineer
2. Senior MLOps Engineer
3. Senior AI Infrastructure Engineer
4. Senior Platform Engineer
5. Senior Software Engineer (Backend-Heavy)
6. Distributed Systems Engineer

---

## Compensation Pathways

| Role                       | Expected Range |
| -------------------------- | -------------- |
| Senior Platform Engineer   | ₹65L – ₹90L    |
| Senior MLOps Engineer      | ₹70L – ₹1Cr+   |
| AI Infrastructure Engineer | ₹80L – ₹1.2Cr+ |

---

## Important Constraints & Preferences

- **DSA Preference:** Targeting companies that are NOT heavily DSA-focused (system design + ML depth preferred)
- **Work Mode:** Remote-first preferred; open to hybrid
- **Geography:** India-based; open to remote roles at overseas companies and visa-sponsorship roles
- **Avoid:** Pure frontend, pure QA, junior-level anything
