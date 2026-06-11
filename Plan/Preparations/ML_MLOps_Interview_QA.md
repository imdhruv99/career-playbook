# ML / MLOps / Platform Interview Q&A Bank (Model Answers)

> Curated technical questions with answers grounded in Dhruv's real stack. Complements the generic `Questions/*.json` bank.
> Practice out loud; tighten each to 60–120 seconds. Categories: MLOps · ML Modeling · LLM/RAG · Streaming · Kubernetes/Platform · SQL/Data.

---

## MLOps & Model Lifecycle

**Q: Walk me through your Champion–Challenger setup.**
A: A shared evaluation harness scores the current production "champion" and one or more "challengers" on a held-out, labeled set using the same metrics (precision/recall/F1/PR-AUC). Promotion is gated: a challenger only goes to the `Production` stage in the registry if it beats the champion by a configured margin. The decision is logged for audit, and serving hot-reloads the new model without a restart. This removes opinion from model selection — the eval harness is the referee.

**Q: When do you retrain — schedule, drift, or performance?**
A: All three, layered. Scheduled retrain as a baseline; drift-triggered (PSI/KS on feature distributions) for covariate shift; performance-triggered (rolling AUC/accuracy vs baseline) once delayed labels arrive. Drift is an early signal; performance decay is the confirmation. I gate the retrain output through Champion–Challenger so a noisy trigger can't ship a worse model.

**Q: How do you prevent training/serving skew?**
A: Share feature definitions between offline training and online serving (one source of truth), and run parity tests that compare served features against recomputed offline features. Point-in-time-correct joins prevent label leakage. If parity drifts beyond a threshold, alert before it reaches the model.

**Q: How do you roll back a bad model in production?**
A: Registry stage flip back to the last-good version plus serving hot-reload — no redeploy. Every promotion writes an audit record, so rollback is one command. I also keep a heuristic/last-good fallback for the case where no model is healthy.

---

## ML Modeling

**Q: Why Isolation Forest *and* an LSTM Autoencoder for anomaly detection?**
A: They catch different things. Isolation Forest is fast and great at point/global outliers in tabular feature space; the LSTM-AE models temporal structure and flags sequences whose reconstruction error spikes. Running both (with Champion–Challenger or an ensemble) gives coverage across point, contextual, and collective anomalies.

**Q: How did XGBoost help reduce on-call alerts?**
A: I framed lag as a prediction problem — features from Storm/Kafka/Flink telemetry predicting imminent lag. The model warns before lag escalates, so on-call acts early instead of reacting to a storm of pages. The key wasn't model complexity; it was threshold tuning to avoid alert fatigue. Net: 50–70 fewer PagerDuty pages across 14 environments.

**Q: How do you handle class imbalance in anomaly detection?**
A: Anomalies are rare by definition, so I lean on unsupervised/semi-supervised methods (Isolation Forest, AE reconstruction error) and evaluate with PR-AUC and recall at a fixed precision rather than accuracy. Where labels exist, I calibrate thresholds on a validation quantile and use Champion–Challenger to pick the operating point.

---

## LLM / RAG

**Q: Describe your RAG pipeline end to end.**
A: Documents/logs land in MinIO; a Flink job consumes ingestion events, extracts and chunks text (with overlap), embeds via Sentence Transformers, and upserts vectors+metadata into ChromaDB. At query time, hybrid retrieval (keyword + vector with RRF) pulls candidates, a cross-encoder reranks, and a LangGraph flow injects the top context into a grounded prompt served by Ollama (Llama 3/Gemma), streaming the answer with citations. A guardrail refuses or asks to clarify when no relevant context is found.

**Q: How do you serve LLMs on only two GPUs?**
A: Quantize (GGUF) to fit VRAM, batch requests, exploit KV-cache, and budget the context window. Right-size the model to the task — a smaller grounded model with good retrieval beats a giant model with weak context. Self-hosting also keeps sensitive data in-house.

**Q: How do you reduce hallucination?**
A: Ground strictly in retrieved context, require citations, and add a no-context guardrail. Evaluate faithfulness (LLM-as-judge) plus retrieval recall@k, and improve the weakest link — usually retrieval (chunking, hybrid search, reranking) rather than the generator.

---

## Streaming & Data

**Q: Exactly-once vs at-least-once in Kafka — how do you choose?**
A: Depends on the sink's idempotency and cost tolerance. For metrics/logs where duplicates are cheap to dedupe downstream, at-least-once with idempotent upserts (keyed writes) is simpler and faster. For financial-grade correctness, exactly-once with transactional producers + read-committed consumers. In my upgrades I prioritized zero message loss with compatible producers/consumers and monitored lag throughout.

**Q: How do windowing and watermarks work in your streaming jobs?**
A: Watermarks track event-time progress so late data is handled deterministically; tumbling/sliding windows aggregate features per entity. Checkpointing makes restarts resume cleanly. This is exactly the pattern behind the feature-windowing consumer in the anomaly platform and the Spark Structured Streaming parse in the log-RCA engine.

**Q: How did you achieve zero message loss during the Kafka upgrade?**
A: Backward-compatible producers/consumers across the version jump, staged rolling upgrades per environment, schema stability for downstream ML streams, and continuous lag monitoring so I could pause if anything diverged. Compatibility plus observability is what made 1M msg/sec safe.

---

## Kubernetes / Platform

**Q: Explain your blue-green deployment for 80+ microservices.**
A: Stand up the new ("green") version alongside the live ("blue") one, route a slice of traffic, validate health/SLOs, then cut over fully and retire blue. If anything regresses, flip back instantly. Across multiple clouds, this kept releases boring and reversible.

**Q: CKA/CKS — how does security show up in your platform work?**
A: Image scanning (Trivy) to clear critical CVEs, least-privilege RBAC, network policies, secrets via env/secret stores (never hardcoded), and Security-as-Code in CI/CD. CKS formalized practices I was already applying to production clusters.

**Q: How do you define SLIs/SLOs for an ML service?**
A: SLIs like availability, p95 inference latency, and freshness of the served model; SLOs as targets with error budgets; alerts on burn rate. For ML specifically I add model-health SLIs (drift score, rolling accuracy) so a "healthy infra, sick model" situation still pages.

---

## SQL / Data (quick hits)
- **Window functions:** ranking, running totals, lag/lead for time-series features — rehearse `ROW_NUMBER`, `LAG`, `SUM() OVER`.
- **Joins + PIT:** as-of joins to avoid leakage in training data.
- **Indexes/isolation:** know when an index helps vs hurts writes; ACID isolation levels and their anomalies.

---

## How to Use
- Pick 5 questions/session; answer out loud; record once a week and critique.
- Before each interview, map the company's stack to the matching category here.
- Pair with `ML_System_Design_Guide.md` (design rounds) and `Behavioral_Story_Bank.md` (behavioral rounds).
