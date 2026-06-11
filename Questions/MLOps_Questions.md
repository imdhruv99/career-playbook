# MLOps Questions

## What is MLOps and how does it differ from DevOps?

**Answer**: MLOps is the set of practices for reliably building, deploying, and maintaining machine learning systems in production. It extends DevOps with concerns unique to ML: data and model versioning, experiment tracking, model registries, training/serving skew, drift monitoring, and automated retraining. DevOps versions code; MLOps versions code plus data plus models, and treats the model as a living artifact that degrades over time even when the code does not.

**Category**: Fundamentals

**Difficulty**: easy

**Section**: MLOps

**Type**: theory

---

## Explain the Champion-Challenger pattern for model promotion.

**Answer**: A shared evaluation harness scores the current production model (champion) and one or more candidates (challengers) on the same held-out, labeled dataset using the same metrics. A challenger is promoted to production only if it beats the champion by a configured margin. The decision is logged for audit and serving hot-reloads the new model without a restart. It removes subjective preference from model selection by making the eval harness the referee.

**Category**: Model Lifecycle

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## What is training/serving skew and how do you prevent it?

**Answer**: Training/serving skew occurs when features computed during training differ from those computed at inference, causing the model to behave worse in production than in offline evaluation. Prevent it by sharing one feature definition between training and serving (a feature store), running parity tests that compare served features against recomputed offline features, and using point-in-time-correct joins to avoid label leakage. Alert when parity drifts beyond a threshold.

**Category**: Feature Engineering

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## What is point-in-time correctness and why does it matter?

**Answer**: Point-in-time correctness means that when building a training row for an event at time T, you only use feature values that were known at or before T. Violating it leaks future information into training, inflating offline metrics and causing the model to fail in production. It is enforced with as-of joins between the entity event timeline and the feature history, never joining the latest feature value to a historical label.

**Category**: Feature Engineering

**Difficulty**: hard

**Section**: MLOps

**Type**: theory

---

## How do you decide when to retrain a model?

**Answer**: Use three layered triggers. Scheduled retraining provides a baseline cadence. Drift-based retraining fires when input feature distributions shift (PSI/KS thresholds) - an early signal. Performance-based retraining fires when rolling accuracy or AUC decays against a baseline once delayed labels arrive - the confirmation. Gate every retrain output through Champion-Challenger so a noisy trigger cannot ship a worse model.

**Category**: Model Lifecycle

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## What is data drift versus concept drift?

**Answer**: Data (covariate) drift is a change in the distribution of input features while the relationship between inputs and target stays the same; detected with PSI, KS tests, or distance metrics on feature distributions. Concept drift is a change in the relationship between inputs and target, so the same inputs now map to different outputs; detected through degradation in model performance once ground-truth labels are available. Data drift is an early warning; concept drift is confirmed by performance decay.

**Category**: Monitoring

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## How do you monitor an ML model in production?

**Answer**: Track three layers: infrastructure metrics (latency, throughput, error rate, resource use), data/model-health metrics (feature drift, prediction distribution drift, null rates, freshness of the served model), and business/outcome metrics (the KPI the model influences). Add model-health SLIs so a 'healthy infra, sick model' situation still pages. Tools like Evidently, Prometheus, and Grafana cover this; alert on drift and on performance decay once labels arrive.

**Category**: Monitoring

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## What is a model registry and what does it track?

**Answer**: A model registry is a versioned store of trained models and their metadata: parameters, metrics, training data version, code/commit, signature (input/output schema), and lifecycle stage (Staging, Production, Archived). It enables reproducibility, controlled promotion, and one-command rollback by flipping a stage back to a previous version. MLflow Model Registry is a common implementation.

**Category**: Tooling

**Difficulty**: easy

**Section**: MLOps

**Type**: theory

---

## How do you roll back a bad model in production?

**Answer**: Flip the registry stage back to the last-good version and let serving hot-reload it - no redeploy needed. Because every promotion writes an audit record, rollback is a single, fast action. Keep a heuristic or last-good fallback for the rare case where no model is healthy, so the service degrades gracefully rather than failing.

**Category**: Model Lifecycle

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## Compare batch inference and online (real-time) inference.

**Answer**: Batch inference precomputes predictions on a schedule and stores them for lookup; it is simple, cheap, and good when freshness of minutes-to-hours is acceptable (e.g., daily churn scores). Online inference computes predictions on request with a tight latency budget; it is required when inputs are only known at request time (e.g., fraud at checkout, recommendations from a live session). Choose by freshness requirement, cost, and whether features exist before the request.

**Category**: Serving

**Difficulty**: easy

**Section**: MLOps

**Type**: theory

---

## What is shadow deployment and how does it differ from canary and A/B testing?

**Answer**: Shadow deployment sends real traffic to a new model in parallel without using its responses, so you compare predictions safely with zero user impact. Canary routes a small percentage of live traffic to the new model and ramps up if healthy. A/B testing splits traffic to measure the causal effect on a business metric with statistical significance. Shadow validates correctness, canary validates operational safety, A/B validates business value.

**Category**: Serving

**Difficulty**: hard

**Section**: MLOps

**Type**: theory

---

## How do you version datasets and ensure reproducibility?

**Answer**: Pin a dataset version (DVC, lakeFS, or an immutable snapshot/partition), record the random seed, code commit, environment (locked dependencies/container), and hyperparameters alongside the run in an experiment tracker. Reproducibility means re-running with the same data version, seed, and environment yields the same model. Log all of this to MLflow so any registered model can be traced to exactly how it was produced.

**Category**: Reproducibility

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## What goes into a CI/CD pipeline for machine learning?

**Answer**: Beyond standard code CI (lint, unit tests), ML CI/CD adds data validation (schema and distribution checks), model training and evaluation, comparison against the current production model, and promotion gating. CD deploys the serving artifact and can trigger automated retraining. Tests include feature-logic unit tests, training-pipeline integration tests, and an end-to-end check that a known input yields an expected prediction.

**Category**: Automation

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## How do you handle class imbalance in a production classifier?

**Answer**: Choose metrics robust to imbalance (PR-AUC, recall at a fixed precision) rather than accuracy. Techniques include class weighting, resampling (SMOTE or undersampling) applied only to the training fold, threshold calibration on a validation set to hit the desired operating point, and for rare-event detection, unsupervised or semi-supervised methods. Validate the chosen threshold with Champion-Challenger so the operating point is data-driven.

**Category**: Modeling

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## What is a feature store and when do you need one?

**Answer**: A feature store is a system that computes, stores, and serves features consistently for training (offline store) and inference (online store). It provides reuse across teams, online/offline parity, point-in-time-correct training datasets, and low-latency serving. You need one when multiple models or teams share features, when online and offline computation must match exactly, or when feature freshness and reuse become operational bottlenecks. Feast and Tecton are examples.

**Category**: Feature Engineering

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## How do you serve large language models cost-effectively on limited hardware?

**Answer**: Quantize weights (e.g., GGUF 4-bit) to fit VRAM, batch requests to raise throughput, exploit the KV-cache for multi-turn efficiency, and budget the context window aggressively. Right-size the model to the task - a smaller, well-grounded model with strong retrieval often beats a large model with weak context. Self-hosting via Ollama or vLLM keeps sensitive data in-house and avoids per-token API cost.

**Category**: LLMOps

**Difficulty**: hard

**Section**: MLOps

**Type**: theory

---

## How do you evaluate a RAG system?

**Answer**: Evaluate retrieval and generation separately, then end to end. Retrieval: recall@k, MRR, and context precision against a labeled query-document set. Generation: faithfulness (is the answer grounded in retrieved context, often judged by an LLM), answer relevance, and citation correctness. Improve the weakest link - usually retrieval (chunking, hybrid search, reranking) rather than the generator. Track latency, tokens, and cost as operational metrics.

**Category**: LLMOps

**Difficulty**: hard

**Section**: MLOps

**Type**: theory

---

## What strategies reduce hallucination in LLM applications?

**Answer**: Ground the model strictly in retrieved context (RAG), require citations, and add a no-context guardrail that refuses or asks for clarification when nothing relevant is retrieved. Lower temperature for factual tasks, constrain output with schemas, and post-validate claims against sources. Most hallucination in RAG traces back to poor retrieval, so improving chunking, hybrid search, and reranking usually helps more than changing the generator.

**Category**: LLMOps

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## How do you orchestrate ML pipelines and why use a DAG-based orchestrator?

**Answer**: Tools like Airflow, Dagster, or Flyte model pipelines as directed acyclic graphs of tasks/assets with explicit dependencies, scheduling, retries, and observability. A DAG makes data and model lineage explicit, allows partial reruns of failed steps, supports backfills, and separates orchestration from compute. Dagster's asset-based model is well-suited to data and ML because it tracks the produced artifacts, not just task execution.

**Category**: Orchestration

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## What are SLIs and SLOs for an ML service?

**Answer**: SLIs (Service Level Indicators) are measured signals like availability, p95 inference latency, and served-model freshness; for ML, add model-health SLIs such as drift score and rolling accuracy. SLOs are target thresholds on those SLIs with an error budget that governs release risk. Alert on error-budget burn rate. The ML-specific addition is that model-quality degradation must page even when infrastructure looks healthy.

**Category**: Reliability

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## How do you detect a silently failing model?

**Answer**: A model can fail silently when infra is healthy but predictions degrade. Detect it with layered monitors: input drift (feature distributions), prediction drift (output distribution), and performance decay once delayed labels arrive. Add proxy signals when labels are slow (e.g., downstream business KPI, user override rate). Combine with a no-label fallback and alerting so degradation pages before it causes damage.

**Category**: Monitoring

**Difficulty**: hard

**Section**: MLOps

**Type**: theory

---

## What is PSI and how is it used for drift detection?

**Answer**: Population Stability Index (PSI) quantifies how much a variable's distribution has shifted between a baseline (training) and current (production) window by binning values and summing (current% - baseline%) * ln(current%/baseline%) across bins. Rule of thumb: PSI < 0.1 stable, 0.1-0.25 moderate shift, > 0.25 significant drift warranting investigation or retraining. It is simple, interpretable per feature, and cheap to compute on streaming windows.

**Category**: Monitoring

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## How do you choose between exactly-once and at-least-once processing for an ML data pipeline?

**Answer**: Decide by the sink's idempotency and the cost of duplicates. For metrics, logs, or features where duplicates are cheap to dedupe via keyed/idempotent upserts, at-least-once is simpler and faster. For correctness-critical paths (financial features, billing), use exactly-once with transactional producers and read-committed consumers. The practical default for ML feature pipelines is at-least-once plus idempotent writes, prioritizing zero data loss and monitored lag.

**Category**: Data Engineering

**Difficulty**: hard

**Section**: MLOps

**Type**: theory

---

## How do you manage secrets and security in an ML deployment?

**Answer**: Never hardcode credentials or API keys; inject them via environment variables or a secret manager (and the host's secret store in cloud). Use least-privilege access to data and model stores, scan container images for CVEs (e.g., Trivy), validate and sanitize all inputs at system boundaries, and guard LLM apps against prompt injection by delimiting and constraining retrieved content. Keep PII out of logs and model training data unless explicitly permitted.

**Category**: Security

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

## Walk through deploying a model from notebook to production.

**Answer**: Move the training code out of the notebook into a versioned, testable pipeline. Validate input data, train, and log the run (params, metrics, data version) to an experiment tracker. Evaluate against the current production model and, if better, register and promote it. Package the serving artifact (container) with a defined input/output schema, deploy behind an API with health checks and autoscaling, and wire monitoring for latency, drift, and performance. Finally, automate retraining and keep a one-command rollback path.

**Category**: Model Lifecycle

**Difficulty**: medium

**Section**: MLOps

**Type**: theory

---

