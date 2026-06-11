# Preparations Workstream Plan

> Derived from candidate constraints + existing `Questions/` bank.
> Goal: a repeatable interview-prep loop biased toward system design + ML depth (candidate prefers low-DSA companies but must still cover medium-hard for stretch list).

---

## Question Bank Map (existing assets in `Questions/`)

| File | Use for |
|---|---|
| `Questions/DSA.json` | DSA drills (Thu block) |
| `Questions/Core_CS_Questions.json` | OS / networks / DB fundamentals |
| `Questions/SQL_Questions.json` | SQL rounds (data/ML roles) |
| `Questions/Aptitude_Questions.json` | Screening / aptitude rounds |
| `Questions/Interview_Questions.json` | Behavioral + role-specific |
| `Questions/Projects.json` | Project deep-dive talking points |
| `Questions/Notes.json` | Quick-revision notes |

---

## Prep Tracks

### Track 1 — System Design + ML System Design (PRIMARY)
- Cadence: 1 study session + 1 mock per week (Wed block).
- Topics: streaming pipelines (Kafka/Flink), feature stores, model serving, drift/monitoring, RAG/LLM serving, multi-cloud infra.
- Anchor every answer in real experience (Mist AI, TSI Analyzer) — strongest differentiator.

### Track 2 — DSA (SECONDARY, scaled by target list)
- Cadence: 3–4 problems/week (Thu block), from `Questions/DSA.json`.
- Coverage: arrays, strings, hashing, two-pointers, sliding window, trees, graphs, heaps, DP basics.
- Ramp to medium-hard only for List 2 stretch companies (months 3–6).

### Track 3 — Behavioral + Story Bank
- Build STAR stories from candidate context:
  - $40K/mo cost reduction (business impact)
  - XGBoost lag prediction (ML-in-production ownership)
  - TSI Analyzer sole architect 2.5 yrs (end-to-end ownership)
  - 56-cluster upgrades (scale + reliability under risk)
  - 6+ knowledge sessions (leadership / enablement)
- Source prompts: `Questions/Interview_Questions.json`.

### Track 4 — Fundamentals Refresh
- Core CS + SQL from respective JSON banks, lighter weekly touch.

---

## Weekly Cadence (mirrors Master Plan)

| Block | Track |
|---|---|
| Wed eve | System/ML design study + 1 mock |
| Thu eve | DSA (3–4 problems) |
| Fri eve | Behavioral story polish (rotating) |
| Weekend | Project deep-dive prep + fundamentals refresh |

---

## In-Depth Companion Files (this folder)
- `ML_System_Design_Guide.md` — framework + 10 practice prompts + deep-dive topics (Track 1)
- `DSA_Study_Plan.md` — 8-week pattern rotation mapped to `Questions/DSA.json` (Track 2)
- `Behavioral_Story_Bank.md` — 10 STAR stories from real experience (Track 3)
- `ML_MLOps_Interview_QA.md` — technical Q&A with model answers (all tracks)

## Milestones
- [ ] 5 ML-system-design templates rehearsed (streaming, feature store, serving, monitoring, RAG)
- [ ] 8–10 STAR stories written and rehearsed
- [ ] DSA: comfortable with easy/medium across core patterns
- [ ] Project deep-dive Q&A ready for each completed portfolio project
- [ ] SQL + Core CS quick-revision passes complete
