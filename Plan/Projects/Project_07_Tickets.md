# Project 07 — Tickets: Streaming Recommendation Engine

> 15 tickets · Build order 6 (Phase 3, stretch). Tech: Kafka, Flink (session aggregation), PyTorch (two-tower), Redis, FastAPI, React, Docker Compose.
> Epics: A Infra · B Stream · C Modeling · D Serving · E Frontend · F Quality.

| ID | Title | Type | Epic | Pri | Pts | Description / Acceptance / Key steps | Deps |
|---|---|---|---|---|---|---|---|
| REC-001 | Compose stack (Kafka, Flink, Redis) | Task | A | Critical | 5 | Runnable base; Kafka, Flink JM+TM, Redis green; Makefile + `.env.example`. | — |
| REC-002 | Interaction event schema + simulator | Story | B | High | 3 | Emit clicks/views/purchases for users×items; configurable rate + seed; labeled signals. | REC-001 |
| REC-003 | Flink session aggregation | Story | B | Critical | 8 | Session-window features per user (recent items, counts, dwell); write to Redis. AC: features update in real time. | REC-002 |
| REC-004 | Offline training data assembly | Story | C | High | 5 | Build user–item interaction dataset with negatives; PIT-safe. | REC-002 |
| REC-005 | Two-tower model (PyTorch) | Story | C | Critical | 8 | User + item towers; in-batch negatives; export item embeddings. AC: recall@k beats popularity baseline. | REC-004 |
| REC-006 | Item embedding index (ANN) | Story | C | High | 5 | Build ANN index (FAISS/Redis) over item embeddings for fast retrieval. | REC-005 |
| REC-007 | Online user embedding from session | Story | D | High | 5 | Compute live user vector from Redis session features at request time. | REC-003, REC-005 |
| REC-008 | Recommendation API (FastAPI) | Story | D | Critical | 5 | `/recommend/{user}` returns top-N via ANN; <50ms p95; API-key auth; OpenAPI. | REC-006, REC-007 |
| REC-009 | Ranking re-scorer | Story | C | Medium | 3 | Re-rank ANN candidates with business rules (freshness, dedupe, diversity). | REC-008 |
| REC-010 | React real-time UI | Story | E | High | 5 | Show live recommendations updating as the user interacts; SSE/poll refresh. | REC-008 |
| REC-011 | Offline eval harness | Story | F | Medium | 5 | recall@k, NDCG, coverage vs baselines; reproducible report. | REC-005 |
| REC-012 | Online metrics (Prometheus + Grafana) | Task | F | Medium | 3 | Latency, CTR proxy, candidate counts; dashboard committed. | REC-008 |
| REC-013 | Tests (unit + integration + e2e) | Task | F | High | 5 | Cover session windowing, model forward, ANN retrieval; e2e interact→recommend; CI green. | REC-008 |
| REC-014 | Model refresh pipeline | Task | C | Medium | 3 | Scheduled retrain + index rebuild + hot-swap without downtime. | REC-005, REC-006 |
| REC-015 | Documentation + architecture README | Task | F | High | 2 | Six-section README; Mermaid; explain two-tower + session-feature design; demo gif. | all |

**Critical path:** 001→002→003→004→005→006→007→008→010. **Headline signal:** real-time session features feeding two-tower retrieval at low latency.
