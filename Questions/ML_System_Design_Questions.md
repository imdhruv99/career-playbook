# ML System Design Questions

## Design a real-time anomaly detection system for streaming infrastructure metrics.

**Answer**: Clarify scope: metric volume, latency budget (seconds), label availability (mostly unlabeled), and false-positive tolerance. Ingest metrics through Kafka; process windowed aggregates in Flink or Spark Structured Streaming. Detection layers: fast statistical baselines (rolling z-score, EWMA) for cheap coverage, plus an unsupervised model (Isolation Forest or an LSTM Autoencoder) for multivariate patterns. Score events, suppress alert storms with deduplication and grouping, and push to an alerting sink. Store features and scores for offline retraining. Trade-offs: lower threshold raises recall but causes alert fatigue, so tune toward precision and group related anomalies. Monitor drift in the metric distributions and retrain on a schedule plus drift trigger.

**Category**: Streaming ML

**Difficulty**: hard

**Section**: ML System Design

**Type**: system-design

---

## Design a feature store for an organization with multiple ML teams.

**Answer**: Requirements: feature reuse, online/offline parity, point-in-time-correct training data, and low-latency serving. Architecture: a transformation layer (batch and streaming) writes to an offline store (warehouse/object store like Parquet on MinIO/S3) for training and an online store (Redis) for serving. A registry holds feature definitions, owners, and versions. Training datasets are built with as-of joins to guarantee point-in-time correctness. Serving reads precomputed features by entity key under a few-millisecond budget. Add parity tests comparing online vs recomputed offline values, freshness SLAs, and lineage. Trade-offs: streaming features add freshness at the cost of operational complexity; start batch-first and add streaming where freshness pays off.

**Category**: Infrastructure

**Difficulty**: hard

**Section**: ML System Design

**Type**: system-design

---

## Design a Retrieval-Augmented Generation (RAG) system for enterprise document Q&A.

**Answer**: Pipeline: ingest documents, chunk with overlap respecting structure, embed with a sentence-transformer, and index in a vector DB (pgvector or ChromaDB) alongside metadata for filtering. At query time, embed the question, run hybrid search (dense + BM25), rerank the top candidates, assemble a token-budgeted context, and prompt an LLM to answer with citations. Add a guardrail that refuses when retrieval returns nothing relevant. Evaluate retrieval (recall@k, MRR) and generation (faithfulness, citation correctness) separately. Trade-offs: bigger context improves recall but raises cost and latency and can dilute focus; invest in retrieval quality (chunking, hybrid, rerank) before scaling the generator. Secure against prompt injection by delimiting retrieved content.

**Category**: LLM Systems

**Difficulty**: hard

**Section**: ML System Design

**Type**: system-design

---

## Design a model monitoring and drift detection platform.

**Answer**: Capture inputs, predictions, and (delayed) ground-truth labels for every request. Compute three monitor layers: input drift (PSI/KS per feature), prediction drift (output distribution), and performance decay (rolling accuracy/AUC once labels arrive). Store metrics in a time-series store and visualize in Grafana; alert on thresholds and on burn-rate. Wire drift and performance triggers to an automated retraining pipeline that gates new models through Champion-Challenger before promotion. Handle delayed labels with proxy signals (override rate, business KPI). Trade-offs: sensitive thresholds catch issues early but cause noisy retrains, so confirm data drift with performance decay before promoting changes.

**Category**: Monitoring

**Difficulty**: hard

**Section**: ML System Design

**Type**: system-design

---

## Design a log root-cause analysis (RCA) engine for a large microservices platform.

**Answer**: Ingest logs through Kafka, parse and template messages (Drain) to convert free text into structured templates, and embed templates for semantic grouping. Cluster related anomalous events (HDBSCAN) across services and correlate by trace/time window to surface candidate root causes rather than raw lines. Compute a service health score from anomaly density and severity, and visualize in Grafana. Optionally summarize the top cluster with an LLM for an on-call-friendly explanation. Trade-offs: aggressive clustering hides detail while loose clustering floods the operator; tune for actionable groups. Monitor template drift as new log formats appear and retrain the templater/embeddings periodically.

**Category**: Streaming ML

**Difficulty**: hard

**Section**: ML System Design

**Type**: system-design

---

## Design a real-time streaming recommender system.

**Answer**: Requirements: update recommendations from live session activity within a tight latency budget. Capture interaction events via Kafka; maintain session features in an online store (Redis). Use a two-stage design: candidate generation (approximate nearest neighbors over item embeddings, plus popularity/recency) followed by a lightweight ranker (gradient-boosted or shallow neural model) scoring candidates with session and item features. Serve under a low-millisecond budget, with fallback to popularity for cold start. Log impressions and outcomes for offline training and online evaluation via A/B test. Trade-offs: richer ranking improves quality but costs latency; cap candidate set size and precompute item embeddings offline. Monitor for feedback loops and popularity bias.

**Category**: Recommendation

**Difficulty**: hard

**Section**: ML System Design

**Type**: system-design

---

## Design an LLM inference service on limited GPU resources.

**Answer**: Goal: maximize throughput and control cost within fixed VRAM. Use a quantized model (4-bit GGUF or AWQ/GPTQ) sized to the task, a serving runtime with continuous batching and KV-cache reuse (vLLM or Ollama), and a request queue with admission control to bound latency. Add a small router that sends simple queries to a smaller model and only escalates hard ones. Cache frequent prompts/responses and set strict context budgets. Trade-offs: quantization trades a little quality for big memory/throughput gains; batching raises throughput but adds tail latency, so cap batch wait time. Monitor tokens/sec, queue depth, and GPU memory headroom.

**Category**: LLM Systems

**Difficulty**: hard

**Section**: ML System Design

**Type**: system-design

---

## Design a multi-model serving platform on Kubernetes.

**Answer**: Package each model as a container with a defined input/output schema, served behind an inference server (KServe, Seldon, or FastAPI). Use Kubernetes for autoscaling (HPA on latency/QPS, scale-to-zero for rare models), rolling/canary deploys, and resource isolation via requests/limits and GPU scheduling. A model registry drives which version each deployment pulls, enabling promotion and one-command rollback. Add a gateway for routing, auth, and rate limiting, plus shared monitoring for latency, errors, and drift. Trade-offs: per-model pods isolate but waste resources, while multi-model servers pack efficiently at the cost of noisy-neighbor risk; mix based on traffic. Secure with least-privilege RBAC and image scanning (CKA/CKS practices).

**Category**: Infrastructure

**Difficulty**: hard

**Section**: ML System Design

**Type**: system-design

---

## Design a data quality and lineage system for ML pipelines.

**Answer**: Validate data at ingestion and at every pipeline boundary: schema checks, null/range/uniqueness constraints, and distribution checks (Great Expectations or custom rules). Fail closed - a data-quality gate blocks bad data from reaching training or serving and raises an alert. Capture lineage by tracking each dataset/asset version and the transformations that produced it (Dagster assets or OpenLineage), so any model traces back to exact inputs. Store quality metrics over time to detect slow degradation. Trade-offs: strict gates improve trust but can halt pipelines on benign anomalies, so distinguish hard failures from warnings and route warnings to review rather than blocking.

**Category**: Data Engineering

**Difficulty**: medium

**Section**: ML System Design

**Type**: system-design

---

## Design a cost-aware ML platform that balances performance and spend.

**Answer**: Make cost a first-class signal alongside latency and quality. Tactics: right-size models (smaller model + strong retrieval often wins), batch and cache inference, use spot/preemptible compute for training with checkpointing, scale-to-zero for idle services, and tiered serving (cheap model first, escalate only when needed). Attribute cost per model/endpoint with tagging and dashboards, and set budgets with alerts. For LLMs, track cost per token and route by query difficulty. Trade-offs: aggressive cost cuts (heavy quantization, smaller models) can hurt quality, so enforce a minimum quality SLO and optimize cost only within that floor. Review spend against business value regularly.

**Category**: Infrastructure

**Difficulty**: hard

**Section**: ML System Design

**Type**: system-design

---

