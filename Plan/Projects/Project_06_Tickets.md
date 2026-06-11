# Project 06 — Tickets: ML Model Monitoring & Drift Detection System

> 15 tickets · Build order 4 (Phase 2). Tech: FastAPI, Evidently AI, Airflow, Prometheus + Grafana, MLflow, Postgres/Redis, Docker Compose.
> Epics: A Infra · B Serving · C Capture · D Drift · E Retrain · F Quality.

| ID | Title | Type | Epic | Pri | Pts | Description / Acceptance / Key steps | Deps |
|---|---|---|---|---|---|---|---|
| MON-001 | Compose stack (FastAPI, Airflow, Prometheus, Grafana, MLflow) | Task | A | Critical | 5 | Runnable base; all services green; Makefile + `.env.example`. | — |
| MON-002 | Baseline model train + register | Story | B | High | 3 | Train a reference model; log training feature distributions to MLflow as baseline. | MON-001 |
| MON-003 | Model serving API | Story | B | Critical | 5 | `/predict` loads Production model; latency budget; API-key auth; OpenAPI. | MON-002 |
| MON-004 | Prediction + feature logging | Story | C | Critical | 5 | Capture every request's features + prediction + (later) ground truth to Postgres; async, non-blocking. | MON-003 |
| MON-005 | Ground-truth join pipeline | Story | C | High | 3 | Join delayed labels to predictions for performance + concept-drift metrics. | MON-004 |
| MON-006 | Data drift detection (Evidently) | Story | D | Critical | 5 | Compare live feature distributions vs baseline; PSI/KS; per-feature drift report. AC: injected shift is detected. | MON-004 |
| MON-007 | Concept drift + performance decay | Story | D | High | 5 | Track rolling accuracy/AUC vs baseline using joined labels; flag decay. | MON-005 |
| MON-008 | Drift thresholds + alerting | Story | D | High | 3 | Configurable thresholds; alert on breach with the offending features; cooldown. | MON-006, MON-007 |
| MON-009 | Airflow auto-retrain DAG | Story | E | Critical | 5 | On drift breach, trigger retrain→evaluate→register; gate promotion on improvement. AC: breach launches a retrain run. | MON-006, MON-008 |
| MON-010 | Champion–Challenger promotion | Story | E | High | 3 | Compare retrained challenger vs Production champion; promote only if better; audit log. | MON-009 |
| MON-011 | Prometheus metrics + Grafana drift dashboard | Story | F | High | 5 | Expose prediction rate, latency, drift scores, accuracy; committed dashboard JSON. | MON-006, MON-007 |
| MON-012 | Drift injection harness (demo) | Task | F | Medium | 3 | Tooling to inject covariate/label shift for reproducible demos. | MON-004 |
| MON-013 | Tests (unit + integration + e2e) | Task | F | High | 5 | Cover logging, drift math, retrain trigger; e2e inject→detect→retrain; CI green. | MON-009 |
| MON-014 | Model version management + rollback | Task | E | Medium | 3 | One-command rollback to a prior Production model; serving hot-reload. | MON-003, MON-010 |
| MON-015 | Documentation + architecture README | Task | F | High | 2 | Six-section README; Mermaid; explain drift metrics + retrain gating decisions; demo gif. | all |

**Critical path:** 001→002→003→004→006→008→009→010→011. **Headline signal:** closed-loop detect→retrain→promote with rollback.
