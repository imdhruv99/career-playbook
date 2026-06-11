# Resume Workstream Plan

> Source: `Prompts/01_Resume_Rewrite_Prompt.md` + `Prompts/00_Candidate_Context.md`
> Existing drafts: `Resumes/ML_Resume.tex`, `Resumes/DevOps_Resume.tex`

---

## Deliverables

| File | Track | Priority | Maps to existing draft |
|---|---|---|---|
| `resume_ml_mlops.tex` | B — Senior ML / MLOps / AI Infra | **Primary** | `Resumes/ML_Resume.tex` |
| `resume_platform_devops.tex` | A — Senior Platform / DevOps | Fallback | `Resumes/DevOps_Resume.tex` |
| ATS keyword analysis (per resume) | both | — | new |

---

## Build Steps

1. **Audit existing drafts** — both `.tex` files already exist; diff them against the candidate context to find gaps and outdated DevOps-first framing.
2. **Resume B (ML) — primary rewrite**
   - Summary: ML systems engineer; production anomaly detection, LLM infra, real-time prediction; platform depth as differentiator.
   - Skills order: ML/DL → LLM/AI → MLOps → Data/Streaming → Infra → Backend → Cloud.
   - Experience: lead with XGBoost lag prediction (50–70 PagerDuty alert reduction across 14 envs), LLM infra (2× L40, ChromaDB, RAG), TSI Analyzer ML sub-systems, Flink→Kafka→MinIO→ChromaDB pipeline, $40K/mo savings.
3. **Resume A (Platform) — rewrite**
   - Summary: distributed systems + platform specialist with ML augmentation.
   - Skills order: Orchestration/Streaming → Container/Cloud → Languages → ML(secondary) → DB/Storage.
   - Experience: lead with infra scale (56 clusters, 14 envs, 1M msg/sec), blue-green K8s (80+ services), 4 cloud bringups, ML as "ML-augmented observability".
4. **Apply XYZ formula** to every Experience bullet: Action + What + Measurable Result + Scale.
5. **Anti-AI-detection pass** — em/en dashes, varied sentence starters, mixed tenses, practitioner abbreviations (K8s, ML pipeline), no decorative arrows, non-symmetric phrasing.
6. **ATS pass** — no tables for core content, no images, standard packages, 1–2 pages.
7. **Keyword analysis** — list top 15 keywords per resume with rationale.

---

## Metrics Whitelist (do NOT invent beyond these)

- $40,000/month savings per environment
- 56 Storm clusters (4 × 14 environments); 5–150+ VMs/cluster
- Kafka: 14 envs, 3–135 nodes, 1M msg/sec, 256GB RAM nodes
- 50–70 PagerDuty alert reduction; 100+ engineers impacted
- 80+ microservices, blue-green deployments; 4 cloud bringups
- TSI Analyzer: 60 TSEs, ~2.5 yrs sole architect
- 6+ knowledge sessions, 100+ attendees each
- 6.5 years total experience

---

## Definition of Done
- [ ] Both `.tex` files compile to clean 1–2 page PDFs
- [ ] No fabricated metrics; all numbers trace to candidate context
- [ ] Anti-AI-detection checklist satisfied
- [ ] LinkedIn placeholder verified/updated: `linkedin.com/in/dhruv-prajapati`
- [ ] GitHub link correct: https://github.com/imdhruv99
- [ ] Keyword analysis written for both
