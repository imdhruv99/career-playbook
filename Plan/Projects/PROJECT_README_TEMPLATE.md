# Project README + Deployment Standard

> Copy `README.md` below into every project repo and fill it in. A recruiter spends ~30 seconds on a repo — this template makes those seconds count: what it does, a screenshot, the architecture, the live link, and how to run it. Consistency across all 7 repos signals engineering maturity.

---

## README.md Template (copy into each project repo)

```markdown
# {Project Name}

> {One-line tagline — what it does and why it matters, in plain language.}

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)]({live-url})
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

🟢 **Live demo:** {live-url}  ·  🎥 **Walkthrough:** {video/gif link}  ·  🌐 **Portfolio:** https://dhruv-prajapati.vercel.app

---

## What It Does
{2–3 sentences. The problem, your approach, the outcome. Name the real-world scenario it mirrors.}

## Screenshot / Demo
![demo]({path-to-screenshot-or-gif})

## Architecture
![architecture](docs/architecture.png)
<!-- Reuse the Mermaid diagram from the project plan; export to PNG for the README. -->

**Flow:** {data source} → {ingestion} → {processing/model} → {serving} → {UI}.

## Tech Stack
**Streaming/Data:** {Kafka, Spark/Flink, ...}
**ML:** {PyTorch, scikit-learn, model names}
**MLOps:** {MLflow, Airflow/Dagster, registry}
**Serving:** {FastAPI} · **Frontend:** {React/Streamlit} · **Infra:** Docker Compose

## Key Features
- {Feature 1 — the impressive one, e.g., "Automated champion-challenger retraining"}
- {Feature 2}
- {Feature 3}

## Results / Metrics
| Metric | Value |
|---|---|
| {e.g., Precision @ tuned threshold} | {value} |
| {e.g., p95 inference latency} | {value} |
| {e.g., Retrieval recall@5} | {value} |
<!-- Real numbers from your eval. This is what separates a toy from an engineered system. -->

## Dataset
- **Source:** {dataset name + link} ({license})
- Download: `{command}` into `data/` (gitignored — not committed).

## Run Locally
```bash
git clone https://github.com/imdhruv99/{repo}.git && cd {repo}
cp .env.example .env          # fill in any keys
docker compose up -d          # starts the full stack
# open http://localhost:{port}
```

## Project Structure
```
{repo}/
├── docker-compose.yml
├── services/        # api, consumer, trainer, ...
├── ml/              # training, models, eval
├── frontend/        # react / streamlit
├── docs/            # architecture.png, screenshots
└── README.md
```

## What I Learned / Engineering Decisions
{2–4 bullets on real trade-offs you made — this is what senior interviewers probe.
e.g., "Chose at-least-once + idempotent writes over exactly-once because the sink dedupes cheaply."}

## License
MIT — see [LICENSE](LICENSE).
```

---

## Deployment Doc (per project — keep in `docs/DEPLOYMENT.md`)

Document exactly what's deployed vs local, so the live link is honest:

```markdown
# Deployment

## What's deployed (public)
- {API} → {Hugging Face Spaces / Cloud Run} → {url}
- {Frontend} → Vercel → {url}
- {DB} → Neon Postgres / Upstash Redis

## What runs locally (documented, not hosted)
- {Kafka / Spark / Flink pipeline} — heavy/streaming; shown via the walkthrough video + architecture diagram.

## Why
The streaming infrastructure isn't free to host 24/7, so the public demo exposes the
inference slice while the full pipeline is reproducible locally via `docker compose up`.

## Redeploy steps
{exact commands / dashboard steps}
```

> This honesty is a *plus* — it shows you understand cost/architecture trade-offs, which is exactly the MLOps judgment interviewers want.

---

## Pre-Publish Checklist (before making a repo public + linking it)
- [ ] README filled in (no `{placeholders}` left).
- [ ] Architecture PNG in `docs/` and shown in README.
- [ ] Screenshot or GIF of the working app.
- [ ] At least one real **metric** in the Results table.
- [ ] Live demo link works (test in an incognito window).
- [ ] `.gitignore` excludes `data/`, `.env`, `.venv/`, model binaries.
- [ ] **No secrets, keys, or `.env` committed** (scan history before going public).
- [ ] LICENSE file present (MIT is fine).
- [ ] Descriptive commit history (not all "update").
- [ ] Repo topics/tags added (mlops, kafka, llm, ...).
- [ ] Repo **pinned** on your GitHub profile.
- [ ] Project added to portfolio (dhruv-prajapati.vercel.app) with the live link.

---

## Portfolio Update (after each project ships)
For each project on your portfolio, show: **title · 1-line tagline · architecture thumbnail · "Live Demo" + "Code" buttons · the headline metric.** Order them by impact (01, 03, 05 first). A live link next to each project is the single biggest credibility multiplier in your job search.
