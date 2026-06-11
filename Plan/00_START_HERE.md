# START HERE — Your Launch Pad

> You said you want to *just start*. This is where you click first. Don't read the whole repo. Read this page, do the Day-1 list, then open today's task.

---

## The 30-Second Map of This Repo

| If you want to... | Open this |
|---|---|
| Know the overall plan | [Plan/00_Master_Plan.md](00_Master_Plan.md) |
| Beat procrastination / daily habits | [Plan/00_Operating_System_Anti_Procrastination.md](00_Operating_System_Anti_Procrastination.md) |
| Build a project (start with 01 or 03) | [Plan/Projects/Project_01_Realtime_Anomaly_Detection.md](Projects/Project_01_Realtime_Anomaly_Detection.md) |
| Get datasets + free LLMs + free hosting | [Plan/Projects/Resources_Free_LLMs_Deployment_Datasets.md](Projects/Resources_Free_LLMs_Deployment_Datasets.md) |
| Apply to companies | [Plan/Companies/Companies_Overview.md](Companies/Companies_Overview.md) + [Plan/Applications/Application_Calendar.md](Applications/Application_Calendar.md) |
| Fix LinkedIn / GitHub profile | [Plan/Preparations/LinkedIn_GitHub_Profile.md](Preparations/LinkedIn_GitHub_Profile.md) |
| Reach out to recruiters | [Plan/Applications/Outreach_Templates.md](Applications/Outreach_Templates.md) |
| Negotiate the offer | [Plan/Preparations/Salary_Negotiation_Guide.md](Preparations/Salary_Negotiation_Guide.md) |
| Navigate interviews end-to-end (intro → rounds → HR) | [Plan/Interviews/00_Interview_Playbook_Overview.md](Interviews/00_Interview_Playbook_Overview.md) |
| Document/deploy a project | [Plan/Projects/PROJECT_README_TEMPLATE.md](Projects/PROJECT_README_TEMPLATE.md) |
| Prep interviews | [Plan/Preparations/Prep_Plan.md](Preparations/Prep_Plan.md) + `Questions/*.json` |

---

## Day 1 Checklist (do this today, ~2 hours, no perfectionism)

- [ ] **Set up the laptop dev environment** (see below). One-time, ~45 min.
- [ ] **Create `imdhruv99/realtime-anomaly-detection` repo** on GitHub (private to start is fine).
- [ ] **Open [Project 01](Projects/Project_01_Realtime_Anomaly_Detection.md)** and read the Tech Stack + Scope sections only.
- [ ] **Clone the NAB dataset** (`git clone https://github.com/numenta/NAB`) into a gitignored `data/` folder.
- [ ] **Do the 5-minute rule:** create the repo's first file (`README.md` from the template) and make your first commit. That's a win — log it.
- [ ] **Start the streak** in [the habit tracker](00_Operating_System_Anti_Procrastination.md).

> If you only do ONE thing today: clone the repo, copy the README template, commit. Momentum > perfection.

---

## Week 1 Checklist (Phase 0 foundation)

- [ ] Finalize both resumes (PDFs already exist in `Resumes/`).
- [ ] Rewrite LinkedIn headline + About + GitHub profile README → [guide](Preparations/LinkedIn_GitHub_Profile.md).
- [ ] Build Project 01 through Epic C (first model training + MLflow).
- [ ] Save 10 target companies from List 1 into the [Application Tracker](Applications/Application_Calendar.md).
- [ ] Send 3 recruiter/referral messages → [templates](Applications/Outreach_Templates.md).
- [ ] Answer 5 questions from `Questions/MLOps_Questions.json` out loud.

---

## Laptop Dev Environment (one-time setup)

> Personal macOS laptop. Everything below is free.

```bash
# 1. Package manager + core tools (skip any you already have)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install git python@3.12 pipx
brew install --cask docker            # Docker Desktop (Compose included)
brew install ollama                   # local free LLMs (Projects 03, 05)

# 2. Python project hygiene (per project, not global)
python3 -m venv .venv && source .venv/bin/activate
pip install --upgrade pip

# 3. Kaggle CLI for datasets (token from kaggle.com -> Account -> Create New Token)
pip install kaggle
mkdir -p ~/.kaggle && chmod 600 ~/.kaggle/kaggle.json   # after you place the token

# 4. Pull a local LLM once (used by RAG / log-summary projects)
ollama pull llama3.2:3b
```

**Golden rules for every repo:**
- Add a `.gitignore` with `data/`, `.venv/`, `.env`, `*.pkl`, `__pycache__/` — **never commit datasets or secrets.**
- Put API keys in a `.env` file (gitignored) and load via env vars. **Never hardcode keys.**
- One virtualenv per project; pin deps in `requirements.txt` or `pyproject.toml`.

---

## Build Order (don't overthink sequencing)

1. **Project 01** — Real-Time Anomaly Detection (highest ML-pivot signal)
2. **Project 03** — LLM RAG Q&A (hot LLM-infra signal)
3. **Project 05** — Log RCA (mirrors your real TSI Analyzer work — most authentic)
4. **Project 06** — Drift Monitoring (completes the MLOps story)
5. Projects 02, 04, 07 — only if bandwidth allows.

> 3–4 deeply-built, deployed, documented projects beat 7 half-finished ones. Quality and a live link win.

---

## Definition of "Ready to Apply"

You can start applying (don't wait for all projects) once you have:
- [ ] Both resume PDFs finalized.
- [ ] LinkedIn + GitHub profile updated.
- [ ] **At least 2 projects deployed with live links** on your portfolio (dhruv-prajapati.vercel.app).
- [ ] 5 STAR stories rehearsed from the [Behavioral Story Bank](Preparations/Behavioral_Story_Bank.md).

Then follow the [Application Calendar](Applications/Application_Calendar.md).

---

> The plan is done. The companies are listed. The questions are written. The only variable left is **you starting today.** Open Project 01. Now.
