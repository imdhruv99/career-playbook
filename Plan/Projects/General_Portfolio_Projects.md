# General Portfolio Projects (Deployable + Free)

> Complement to the 7 production-style projects. These are **broader, more relatable, and easy to deploy for free** — each gets a live demo link for your portfolio.
> The earlier 7 prove depth; these prove *breadth + shipping*. A hiring manager sees both: "builds real systems" **and** "ships polished demos."
> Every project here: free LLM/dataset, free deploy, README with live link. See `Resources_Free_LLMs_Deployment_Datasets.md` for the toolbox.

---

## Selection Principle
General ≠ shallow. Each is a recognizable product type (chatbot, recommender, classifier dashboard) but built with **production patterns** (eval, monitoring, CI/CD, clean API) so it reads as senior work, not a tutorial clone.

---

## GP-1 — "AskMyDocs" RAG Chatbot (flagship demo)
- **What:** Upload PDFs/notes, ask questions, get cited answers with streaming.
- **Why general:** Everyone understands "chat with your documents"; instantly demo-able.
- **Stack:** FastAPI + LangGraph + Sentence Transformers + pgvector (Neon) + Groq/Gemini LLM + React.
- **Dataset:** User uploads + a seed corpus (arXiv abstracts or Wikipedia subset from HF `datasets`).
- **Free deploy:** UI on Vercel, API on HF Spaces (Docker), vectors on Neon pgvector, LLM via Groq.
- **Seniority signals:** hybrid search + reranking, faithfulness eval, prompt-injection guard, token/cost metrics.
- **Live-demo ready:** Yes (no GPU needed).

## GP-2 — Movie/Product Recommender with Live UI
- **What:** Personalized recommendations from a click/rating stream; "because you watched X".
- **Stack:** FastAPI + implicit/two-tower (PyTorch) + Redis (Upstash) + React.
- **Dataset:** MovieLens 25M (grouplens.org) or RetailRocket (Kaggle).
- **Free deploy:** Train on Kaggle GPU → export embeddings → serve from Cloud Run/HF Spaces; UI on Vercel.
- **Seniority signals:** offline eval (recall@k, NDCG), cold-start handling, ANN retrieval, A/B-ready ranking.
- **Live-demo ready:** Yes.

## GP-3 — Sentiment / Toxicity / Topic Classifier API + Dashboard
- **What:** Paste text → real-time classification with confidence + explanation (SHAP/attention).
- **Stack:** FastAPI + HuggingFace transformer (DistilBERT) + React + Prometheus metrics.
- **Dataset:** IMDB, Tweet Sentiment, Jigsaw Toxicity, AG News (all on HF/Kaggle).
- **Free deploy:** HF Spaces (model + API), Streamlit Cloud for the dashboard.
- **Seniority signals:** model card, latency budget, batch + single inference, monitoring, explainability.
- **Live-demo ready:** Yes.

## GP-4 — Image Classifier / Search ("find similar images")
- **What:** Upload an image → label + visually similar results.
- **Stack:** FastAPI + CLIP/ResNet embeddings + pgvector/Qdrant + React.
- **Dataset:** CIFAR-10, Fashion-MNIST, or Unsplash Lite.
- **Free deploy:** Embeddings precomputed on Kaggle; serve on HF Spaces; UI on Vercel.
- **Seniority signals:** embedding index, ANN search, precompute pipeline, eval (precision@k).
- **Live-demo ready:** Yes.

## GP-5 — Time-Series Forecasting Dashboard
- **What:** Pick a series (sales, energy, crypto) → forecast with confidence bands + backtest.
- **Stack:** FastAPI + Prophet/XGBoost/LSTM + React (charts) + MLflow.
- **Dataset:** Rossmann sales, Electricity (Elec2), M5 Forecasting, energy demand (Kaggle).
- **Free deploy:** Cloud Run/HF Spaces + Vercel.
- **Seniority signals:** backtesting, walk-forward validation, multiple models compared, drift note.
- **Live-demo ready:** Yes.

## GP-6 — "PromptOps" — LLM Eval & Prompt A/B Playground
- **What:** Test prompts across models/providers; compare answers, latency, cost; score with an LLM judge.
- **Stack:** FastAPI + multi-provider LLM client (Groq/Gemini/Ollama) + React + SQLite/Postgres.
- **Dataset:** Curated prompt sets + HELM/EleutherAI eval task samples.
- **Free deploy:** HF Spaces + Vercel.
- **Seniority signals:** provider abstraction, eval harness, cost/latency tracking, reproducible runs — **screams MLOps**.
- **Live-demo ready:** Yes.

## GP-7 — Churn / Fraud Prediction with Full MLOps Loop
- **What:** Tabular classifier behind an API + a monitoring dashboard showing drift and auto-retrain.
- **Stack:** FastAPI + XGBoost + Evidently + MLflow + (Airflow local) + React.
- **Dataset:** Telco Churn, IEEE-CIS Fraud, Bank Marketing (Kaggle/UCI).
- **Free deploy:** Serve model on HF Spaces; monitoring dashboard on Streamlit; retrain shown locally.
- **Seniority signals:** drift detection, retrain trigger, model registry, rollback — your strongest narrative, generalized.
- **Live-demo ready:** Yes (deploy serving + monitoring slice).

## GP-8 — Multi-Agent Research Assistant (LangGraph)
- **What:** Ask a question → agents plan, search, summarize, cite.
- **Stack:** LangGraph + Groq/Gemini + a free web-search tool (Tavily free tier / DuckDuckGo) + React.
- **Dataset:** Live web + Wikipedia; no training needed.
- **Free deploy:** HF Spaces + Vercel.
- **Seniority signals:** agent orchestration, tool use, guardrails, tracing — current and impressive.
- **Live-demo ready:** Yes.

---

## Suggested Portfolio Mix (don't build all)
Pick **3 general + 3 production** for a balanced GitHub:

| Slot | Pick | Reason |
|---|---|---|
| Flagship LLM | GP-1 AskMyDocs | Most clickable demo; LLM/RAG depth |
| MLOps showcase | GP-7 Churn+MLOps **or** Project 6 | Full lifecycle |
| Breadth/fun | GP-2 Recommender **or** GP-5 Forecasting | Relatable, visual |
| Depth (from the 7) | Project 5 Log RCA | Mirrors real work |
| Depth (from the 7) | Project 1 Anomaly | Streaming + ML |
| Current/AI | GP-6 PromptOps **or** GP-8 Agents | Signals you're current on LLMs |

---

## Universal Deployment Checklist (per project)
- [ ] Live demo link works (add to portfolio + README top)
- [ ] LLM behind env-switchable client (Ollama local ↔ Groq/Gemini deployed)
- [ ] Dataset + license noted in README
- [ ] Architecture diagram (Mermaid) in README
- [ ] "Run locally with `docker compose up`" steps
- [ ] Basic CI (GitHub Actions: lint + tests)
- [ ] Demo gif/screenshots
- [ ] No secrets in repo (env vars only) — use host's secret manager
