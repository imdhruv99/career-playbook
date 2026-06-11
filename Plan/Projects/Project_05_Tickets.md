# Project 05 — Tickets: Distributed Log Analytics + Root Cause Analysis Engine

> 15 Jira-style tickets · Build order 3 (Phase 2). Mirrors real TSI Analyzer work — most authentic depth.
> Tech: Kafka→Spark Structured Streaming, Postgres, HDBSCAN + Sentence Transformers, FastAPI, Grafana, Docker Compose.
> Epics: A Infra · B Ingestion · C RCA/ML · D Serving · E Dashboards · F Quality.

---

### LRCA-001 — Compose stack: Kafka + Spark + Postgres + Grafana
- **Type:** Task · **Epic:** A · **Priority:** Critical · **Points:** 5
- **Description:** Bring up the streaming + storage + viz stack as a runnable base.
- **Acceptance Criteria:** `docker compose up` starts Kafka, Spark (master+worker), Postgres, Grafana; healthchecks green.
- **Technical Steps:** 1) Compose services + volumes. 2) Spark submit harness. 3) Grafana provisioning. 4) Makefile + `.env.example`.
- **Dependencies:** none
- **Config:** `KAFKA_BOOTSTRAP`, `SPARK_MASTER`, `POSTGRES_*`.
- **DoD:** Stack boots clean; README setup written.

### LRCA-002 — Log schema + realistic log simulator
- **Type:** Story · **Epic:** B · **Priority:** High · **Points:** 5
- **Description:** Produce realistic semi-structured router/network-style logs (severity, component, code, message) with injectable fault scenarios.
- **Acceptance Criteria:** Configurable rate + fault injection (link flap, CPU spike, route churn); produces to `logs.raw`; labeled fault windows for eval.
- **Technical Steps:** 1) Template-based log generator. 2) Fault scenario toggles. 3) Kafka producer. 4) Side topic with ground-truth labels.
- **Dependencies:** LRCA-001
- **Config:** `LOG_RATE`, `FAULT_SCENARIOS`, `SEED`.
- **DoD:** Sustains ≥10k logs/sec; faults labeled for evaluation.

### LRCA-003 — Spark Structured Streaming parse + persist
- **Type:** Story · **Epic:** B · **Priority:** Critical · **Points:** 8
- **Description:** Parse semi-structured logs into a typed schema, enrich, and write to Postgres with watermarking and exactly-once sink semantics.
- **Acceptance Criteria:** Grok/regex parse; windowed aggregates (counts by severity/component); checkpointed; idempotent upserts.
- **Technical Steps:** 1) Kafka source + schema. 2) Parsing + enrichment. 3) Windowed aggregation. 4) Postgres foreachBatch upsert + checkpoint.
- **Dependencies:** LRCA-002
- **Config:** `WATERMARK`, `WINDOW`, `CHECKPOINT_DIR`.
- **DoD:** Parsed logs + aggregates queryable; restart resumes from checkpoint.

### LRCA-004 — Log embedding pipeline (Sentence Transformers)
- **Type:** Story · **Epic:** C · **Priority:** High · **Points:** 5
- **Description:** Embed log messages/templates into vectors for semantic clustering, with template extraction to reduce cardinality.
- **Acceptance Criteria:** Drain-style template mining; embeddings stored; consistent model version; batched for throughput.
- **Technical Steps:** 1) Log template miner (Drain). 2) Sentence Transformers embed. 3) Persist vectors + template id. 4) Batch + cache.
- **Dependencies:** LRCA-003
- **Config:** `EMBED_MODEL`, `TEMPLATE_SIM`.
- **DoD:** Templates + embeddings available for clustering.

### LRCA-005 — HDBSCAN root-cause clustering
- **Type:** Story · **Epic:** C · **Priority:** Critical · **Points:** 8
- **Description:** Cluster embedded log events with HDBSCAN over time windows to surface candidate root-cause groups and outliers.
- **Acceptance Criteria:** Clusters per window; noise/outlier label; cluster summaries (top templates, components, time span); stable across runs.
- **Technical Steps:** 1) Window assembly. 2) HDBSCAN params + min cluster size. 3) Cluster summarization. 4) Persist cluster→events mapping.
- **Dependencies:** LRCA-004
- **Config:** `MIN_CLUSTER_SIZE`, `WINDOW_S`.
- **DoD:** Injected fault forms an identifiable cluster with sensible summary.

### LRCA-006 — Root-cause ranking + correlation
- **Type:** Story · **Epic:** C · **Priority:** High · **Points:** 5
- **Description:** Rank clusters by severity, novelty, and temporal correlation with health degradation to propose the most likely root cause.
- **Acceptance Criteria:** Ranking score combines severity/volume/novelty/lead-time; top-N causes returned with evidence chunks.
- **Technical Steps:** 1) Feature extraction per cluster. 2) Scoring function. 3) Correlate with health metric timeline. 4) Evidence assembly.
- **Dependencies:** LRCA-005
- **Config:** `RANK_WEIGHTS`.
- **DoD:** Top cause for an injected fault matches ground truth.

### LRCA-007 — Health scoring model + API (FastAPI)
- **Type:** Story · **Epic:** D · **Priority:** High · **Points:** 5
- **Description:** Compute a rolling system-health score from log signals + cluster activity and expose it via API.
- **Acceptance Criteria:** `/health/{component}`, `/rootcause/current`, `/clusters` endpoints; score in [0,1]; OpenAPI; API-key auth.
- **Technical Steps:** 1) Health score function. 2) FastAPI endpoints. 3) Postgres queries. 4) Auth.
- **Dependencies:** LRCA-006
- **Config:** `API_KEY`, `HEALTH_WINDOW`.
- **DoD:** Health drops during injected fault, recovers after.

### LRCA-008 — Alerting on health degradation
- **Type:** Story · **Epic:** D · **Priority:** Medium · **Points:** 3
- **Description:** Emit alerts when health crosses thresholds, attaching the ranked root cause.
- **Acceptance Criteria:** Threshold + cooldown; alert payload includes top cause + evidence; emitted to topic + stored.
- **Technical Steps:** 1) Threshold rule. 2) Attach root cause. 3) Cooldown/dedupe. 4) Persist.
- **Dependencies:** LRCA-006, LRCA-007
- **Config:** `HEALTH_ALERT_THRESHOLD`, `COOLDOWN_S`.
- **DoD:** Fault triggers a single actionable alert with cause attached.

### LRCA-009 — Grafana live dashboards
- **Type:** Story · **Epic:** E · **Priority:** High · **Points:** 5
- **Description:** Dashboards for log volume by severity/component, live clusters, health timeline, and active root causes.
- **Acceptance Criteria:** Postgres datasource; panels for volume, health, clusters; provisioned JSON committed.
- **Technical Steps:** 1) Datasource provisioning. 2) Build panels. 3) Export dashboard JSON. 4) Annotations for alerts.
- **Dependencies:** LRCA-003, LRCA-007
- **Config:** `GRAFANA_*`.
- **DoD:** Dashboard shows fault onset, cluster, and health dip in real time.

### LRCA-010 — Backfill + replay tooling
- **Type:** Task · **Epic:** B · **Priority:** Medium · **Points:** 3
- **Description:** Replay historical logs through the pipeline for testing and demoing reproducible scenarios.
- **Acceptance Criteria:** Deterministic replay from a recorded file; speed control; idempotent re-ingest.
- **Technical Steps:** 1) Record/replay format. 2) Replay producer. 3) Idempotency keys.
- **Dependencies:** LRCA-002, LRCA-003
- **Config:** `REPLAY_SPEED`.
- **DoD:** A saved scenario reproduces the same clusters/health curve.

### LRCA-011 — RCA evaluation harness
- **Type:** Story · **Epic:** F · **Priority:** Medium · **Points:** 5
- **Description:** Measure root-cause accuracy and clustering quality against labeled fault windows.
- **Acceptance Criteria:** Reports top-1/top-3 root-cause accuracy, cluster purity, detection lead-time.
- **Technical Steps:** 1) Align clusters to labels. 2) Compute metrics. 3) Report generation.
- **Dependencies:** LRCA-006
- **Config:** `EVAL_LABELS_PATH`.
- **DoD:** One command yields a comparable RCA accuracy report.

### LRCA-012 — Observability of the pipeline itself
- **Type:** Task · **Epic:** F · **Priority:** Medium · **Points:** 3
- **Description:** Track Spark batch durations, Kafka lag, clustering time, and API latency.
- **Acceptance Criteria:** Metrics exposed; Grafana ops panel; consumer lag visible.
- **Technical Steps:** 1) Spark metrics sink. 2) Prometheus scrape. 3) Ops dashboard.
- **Dependencies:** LRCA-003, LRCA-007
- **Config:** `PROM_PORT`.
- **DoD:** Ops dashboard surfaces lag + batch latency.

### LRCA-013 — Tests (unit + integration + e2e)
- **Type:** Task · **Epic:** F · **Priority:** High · **Points:** 5
- **Description:** Cover parsing, template mining, clustering determinism, ranking, and a full inject→cluster→health e2e.
- **Acceptance Criteria:** ≥80% core coverage; e2e asserts fault → identified cause; CI green.
- **Technical Steps:** 1) Unit tests. 2) Testcontainers Kafka/Postgres. 3) e2e with replay. 4) CI.
- **Dependencies:** LRCA-007, LRCA-010
- **Config:** `CI=true`.
- **DoD:** CI badge green; coverage published.

### LRCA-014 — Performance + scale tuning
- **Type:** Spike · **Epic:** F · **Priority:** Medium · **Points:** 3
- **Description:** Profile and tune throughput (partitions, batch interval, embedding batch) to a documented target.
- **Acceptance Criteria:** Documented sustained logs/sec; tuned configs committed; before/after numbers.
- **Technical Steps:** 1) Load test. 2) Tune partitions/batch. 3) Document results.
- **Dependencies:** LRCA-003, LRCA-005
- **Config:** `NUM_PARTITIONS`, `BATCH_INTERVAL`.
- **DoD:** Hits and documents a throughput target.

### LRCA-015 — Documentation + architecture README
- **Type:** Task · **Epic:** F · **Priority:** High · **Points:** 2
- **Description:** Portfolio README: Problem → Architecture → Setup → Usage → Design Decisions → Future Work; emphasize the TSI Analyzer parallel.
- **Acceptance Criteria:** Six sections; Mermaid; design trade-offs (template mining, HDBSCAN params, ranking) explained; demo gif.
- **Technical Steps:** 1) README. 2) Diagram + screenshots. 3) Demo gif.
- **Dependencies:** all
- **Config:** n/a
- **DoD:** Reviewer can run + understand in < 15 min.

---
**Critical path:** 001→002→003→004→005→006→007→009.
**Story-point total ≈ 75** (a meaningful but bounded build).
