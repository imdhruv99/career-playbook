# Project 02 — Tickets: ML Feature Store + Training Platform

> 15 tickets · Build order 5 (Phase 3). Tech: PySpark, Redis (online), Postgres (offline), MLflow, FastAPI, Docker Compose.
> Epics: A Infra · B Offline · C Online · D Serving · E Training · F Quality.

| ID | Title | Type | Epic | Pri | Pts | Description / Acceptance / Key steps | Deps |
|---|---|---|---|---|---|---|---|
| FS-001 | Compose stack (Spark, Redis, Postgres, MLflow) | Task | A | Critical | 3 | Runnable base; `docker compose up` green healthchecks; Makefile + `.env.example`. | — |
| FS-002 | Feature registry schema | Story | A | High | 3 | Define feature/entity/feature-view metadata tables; versioning + TTL fields; migration scripts. | FS-001 |
| FS-003 | PySpark feature pipeline framework | Story | B | Critical | 8 | Declarative feature jobs (source→transform→materialize); reusable transforms; unit-testable. AC: a job computes features into offline store. | FS-002 |
| FS-004 | Offline store (Postgres) materialization | Story | B | High | 5 | Write point-in-time correct features; partition by entity+event_time; idempotent upserts. | FS-003 |
| FS-005 | Online store (Redis) sync | Story | C | Critical | 5 | Push latest feature values to Redis with TTL; consistent keys; backfill from offline. AC: online value matches latest offline. | FS-004 |
| FS-006 | Point-in-time correct training dataset builder | Story | B | Critical | 8 | As-of join entity events with feature history to prevent leakage. AC: no future feature leaks into training rows. | FS-004 |
| FS-007 | Feature serving API (online lookups) | Story | D | High | 5 | `/features` batch lookup by entity+feature list; <10ms p95 from Redis; API-key auth; OpenAPI. | FS-005 |
| FS-008 | Feature versioning + lineage | Story | A | High | 3 | Track feature definition versions + producing job; expose lineage endpoint. | FS-002, FS-003 |
| FS-009 | Example model training w/ MLflow | Story | E | Medium | 5 | Train a model from the PIT dataset; log to MLflow; register; uses serving features at inference. | FS-006 |
| FS-010 | Online/offline parity validation | Story | F | Critical | 5 | Compare served vs recomputed features; report mismatches; alert on drift between stores. | FS-005, FS-007 |
| FS-011 | Feature freshness + TTL monitoring | Task | F | Medium | 3 | Track staleness per feature; expose metrics; alert when freshness SLA breached. | FS-005 |
| FS-012 | Backfill + recompute tooling | Task | B | Medium | 3 | Recompute a feature view over a historical range; idempotent; progress logged. | FS-004 |
| FS-013 | Observability (Prometheus + Grafana) | Task | F | Medium | 3 | Lookup latency, hit rate, materialization durations; dashboard committed. | FS-007 |
| FS-014 | Tests (unit + integration + e2e) | Task | F | High | 5 | Cover PIT correctness, parity, serving latency; Testcontainers; CI green ≥80% core. | FS-007, FS-010 |
| FS-015 | Documentation + architecture README | Task | F | High | 2 | Problem→Architecture→Setup→Usage→Design Decisions→Future Work; Mermaid; parity + PIT design explained. | all |

**Critical path:** 001→002→003→004→(005,006)→007→010. **Headline risk:** point-in-time correctness (FS-006) and store parity (FS-010) — these are the staff-level signals.
