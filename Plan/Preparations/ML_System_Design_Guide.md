# ML / MLOps System Design Guide (In-Depth)

> Primary interview track. Anchor every answer in real experience: Mist AI (Kafka/Storm/XGBoost lag prediction), TSI Analyzer (anomaly detection, LLM/RAG, Champion–Challenger).

---

## A Reusable Answer Framework (use for any ML design prompt)

1. **Clarify** — scope, scale, latency, batch vs real-time, online vs offline, freshness, consistency, budget.
2. **Define success metrics** — model metric (AUC/precision/recall) *and* product/SLO metric (alerts reduced, p95 latency, cost).
3. **Data plane** — sources, ingestion (Kafka/Flink/Spark), storage (offline Postgres/lake, online Redis), schemas, PIT correctness.
4. **Feature plane** — engineering, online/offline parity, feature store, leakage prevention.
5. **Model plane** — training, eval, Champion–Challenger, registry, versioning.
6. **Serving plane** — batch vs online, latency budget, hot-reload, autoscaling, GPU vs CPU.
7. **Observability** — drift (PSI/KS), performance decay, infra metrics, alerting.
8. **Lifecycle** — retraining triggers, rollback, CI/CD for models, governance.
9. **Trade-offs + failure modes** — what breaks, how you degrade gracefully.

Spend ~20% on clarify+metrics; interviewers reward this.

---

## 10 Practice Prompts (with your edge)

| # | Prompt | Your real anchor |
|---|---|---|
| 1 | Design a real-time anomaly detection system for streaming metrics | XGBoost lag prediction across 14 envs; 50–70 PD alert reduction |
| 2 | Design an ML feature store (online + offline) | Dagster feature pipelines over 80+ SSR commands |
| 3 | Design a RAG system for enterprise docs | TSI LLM infra: Flink→Kafka→MinIO→ChromaDB, Ollama, LangGraph |
| 4 | Design a model monitoring + drift + auto-retrain platform | Champion–Challenger promotion; production model ownership |
| 5 | Design a log analytics + root cause engine | TSI system-wide RCA: HDBSCAN, Sentence Transformers, BERT |
| 6 | Design a streaming recommendation system | Kafka/Flink scale experience |
| 7 | Design an LLM inference platform on limited GPUs | 2× L40, GGUF quantization, batching, ChromaDB |
| 8 | Design a multi-model serving layer with A/B + canary | Blue-green for 80+ K8s services |
| 9 | Design a data quality + lineage layer for ML | Cost cleanup ($40K/mo), metrics pipeline ownership |
| 10 | Design a cost-aware ML platform (GPU + storage budgets) | $40K/mo savings; metrics ingestion engineering |

For each: write a 1-page solution using the framework, then a Mermaid diagram. Rotate one per week (Wed block).

---

## Deep-Dive Topics to Rehearse

### Streaming & Data
- Kafka: partitions, consumer groups, exactly-once vs at-least-once, rebalancing, lag.
- Flink/Spark Structured Streaming: watermarks, windowing, checkpointing, backpressure.
- Online/offline store parity; point-in-time correctness (leakage).

### Model Lifecycle
- Champion–Challenger vs shadow vs A/B vs canary; promotion gates.
- Model registry stages; rollback; reproducibility (seed, data version, env).
- Retraining triggers: scheduled vs drift-based vs performance-based.

### Drift & Monitoring
- Covariate drift (PSI, KS), concept drift (label-based perf decay), prediction drift.
- Delayed labels; ground-truth join; alert fatigue (you lived this — PagerDuty).

### LLM / RAG
- Chunking strategies, overlap, hybrid search (BM25 + vector + RRF), reranking.
- Quantization (GGUF), batching, KV-cache, context window budgeting.
- Hallucination guardrails; grounding + citations; eval (faithfulness, recall@k).

### Reliability
- SLIs/SLOs for ML services; graceful degradation (fallback to last-good model/heuristic).
- Blue-green / canary for model rollout; GPU autoscaling; multi-cloud.

---

## Common Follow-ups (prepare crisp answers)
- "How do you prevent training/serving skew?" → shared feature definitions, parity tests (Project 2).
- "How do you detect a silently failing model?" → drift + perf decay + business KPI monitors; no-label fallback.
- "How do you roll back a bad model?" → registry stage flip + serving hot-reload; audit log.
- "How do you serve LLMs cheaply?" → quantization, batching, caching, right-sizing, self-host vs API.
- "How do you handle alert fatigue?" → exactly your XGBoost lag-prediction story (lead with it).
