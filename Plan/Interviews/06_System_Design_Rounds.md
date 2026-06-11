# System Design Rounds — How to Pass

> This is your strongest round — most candidates can only theorize about scale; you've *run* Kafka at ~1M msg/sec, Spark/Storm fleets, and a log-analytics engine end-to-end. The skill being tested is **structured reasoning about trade-offs**, not memorizing one "right" architecture. Companion: [ML_System_Design_Guide.md](../Preparations/ML_System_Design_Guide.md) + `Questions/ML_System_Design_Questions.json`.

---

## Two Flavors — Know Which You're In
| Type | Asks like | Lean on |
|---|---|---|
| **Classic distributed system** | "Design a rate limiter / news feed / chat / metrics pipeline" | Your real Kafka/Spark/K8s scale |
| **ML system design** | "Design real-time anomaly detection / a recommender / a RAG system / model monitoring" | Your MLOps projects + the JSON bank |

For ML roles, expect ML design. Both use the same backbone below.

---

## The Universal Framework (drive the whiteboard with this)
```mermaid
flowchart LR
  A[1. Clarify & Scope] --> B[2. Requirements: functional + non-functional]
  B --> C[3. Estimate scale]
  C --> D[4. High-level design]
  D --> E[5. Deep-dive components]
  E --> F[6. Trade-offs & bottlenecks]
  F --> G[7. Wrap: monitoring, failure, evolution]
```

### 1. Clarify & Scope (never skip — 3–5 min)
Ask before you draw. Seniors scope; juniors jump to solutions.
- "Who/what are the users and the data sources?"
- "What's the scale — QPS, data volume, latency budget?"
- "Real-time or batch? Freshness requirement?"
- "What's in scope vs out of scope for this discussion?"

### 2. Requirements
- **Functional:** what it must do.
- **Non-functional:** latency, throughput, availability, consistency, cost.
- Restate them so you and the interviewer agree on the target.

### 3. Estimate Scale (back-of-envelope)
QPS, storage/day, bandwidth, memory. Rough is fine — show you reason about magnitude. (You do this for real; it's natural for you.)

### 4. High-Level Design
Draw the boxes: ingestion → processing → storage → serving → client. Get the happy path end-to-end *before* deep-diving any box.

### 5. Deep-Dive (where you shine)
Pick the 1–2 components the interviewer cares about and go deep: data model, partitioning, the streaming layer, the model serving path. Bring real specifics (Kafka partitioning, consumer groups, exactly-once vs at-least-once + idempotent writes).

### 6. Trade-offs & Bottlenecks
Explicitly name them: consistency vs availability, latency vs cost, batch vs streaming, accuracy vs latency. **Naming trade-offs is the #1 senior signal.**

### 7. Wrap
Monitoring/SLIs, failure modes + graceful degradation, and how the system evolves (scale 10x, add a feature). Shows production maturity.

---

## ML-Specific Layers (add these for ML design)
Beyond the data system, cover the **ML lifecycle** — this is what separates ML design from generic design:
- **Data & features:** sources, feature pipeline, training/serving parity, point-in-time correctness, feature store.
- **Model:** candidate approaches, baseline first, why this model, offline metrics.
- **Training:** pipeline, retraining triggers (scheduled + drift + performance), champion-challenger promotion.
- **Serving:** batch vs online, latency budget, model registry, hot-reload, rollback.
- **Monitoring:** input drift (PSI/KS), prediction drift, performance decay with delayed labels, alerting.
- **Feedback loop:** how labels arrive, how the system improves over time.
- **Cost & scale:** GPU/CPU, quantization for LLMs, batching, caching, scale-to-zero.

> All ten practice prompts (anomaly detection, feature store, RAG, drift monitoring, log RCA, recommender, LLM-on-limited-GPU, multi-model serving, data quality, cost-aware platform) are worked out in `Questions/ML_System_Design_Questions.json`. Drill those.

---

## Bringing Your Real Experience (your unfair advantage)
Weave in genuine production detail — it instantly elevates you above textbook answers:
- "I'd use Kafka here; in production I've run it at ~1M msg/sec across 14 environments, and the partitioning/consumer-group model matters because..."
- "For zero data loss during upgrades, I'd use at-least-once with idempotent writes — I did exactly this on a live Kafka fleet."
- "For anomaly detection I'd start with statistical baselines + Isolation Forest, then an LSTM-autoencoder — which mirrors a system I built."

Don't force it, but when it's relevant, **say the real numbers.** Few candidates can.

---

## Communication Rules
- **Think out loud constantly** — the whiteboard is a conversation, not a final exam.
- **Drive, but stay collaborative** — check in: "Does this direction match what you want to explore?"
- **Manage time** — don't spend 20 min on scoping; aim ~5 scope, ~10 high-level, ~15 deep-dive, ~5 wrap.
- **It's a discussion, not a monologue** — interviewers nudge you toward what they want to test; follow the hints.
- **There's no single right answer** — they're testing how you reason and trade off.

---

## Common Mistakes to Avoid
- Jumping to a solution without clarifying scope.
- Designing for infinite scale when they asked for a simple version (over-engineering).
- Ignoring non-functional requirements (latency, cost, availability).
- Going silent while thinking — narrate.
- For ML design: forgetting the lifecycle (monitoring, retraining, drift) and only designing the data plumbing.
- Not naming a single trade-off.

---

## Practice Protocol
- [ ] Work all 10 prompts in `Questions/ML_System_Design_Questions.json` out loud, on a whiteboard/paper.
- [ ] Do 1 mock per week (the [Prep Plan](../Preparations/Prep_Plan.md) Wed block).
- [ ] Time yourself to ~45 min end-to-end.
- [ ] Practice 2–3 classic distributed-systems designs too (rate limiter, feed, metrics pipeline).
- [ ] Build a reusable "wrap" checklist (monitoring, failure, scale-out) you append to every design.

> My take: walk into this round expecting to *win* it. Lead with the framework so you never freeze, scope before solving, name trade-offs out loud, and drop in your real production scale where it fits. The combination of a clean framework and genuine large-scale experience is exactly what earns a "strong hire" on the design loop — and the design round often carries the most weight for senior offers.
