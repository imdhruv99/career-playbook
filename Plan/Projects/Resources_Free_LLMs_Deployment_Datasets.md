# Free Resources Guide — LLMs, Deployment, Datasets, Vector DBs

> For building + deploying the portfolio projects on a personal laptop at **zero cost**, then linking deployed demos on your portfolio.
> Strategy: develop locally with Docker, swap any paid API for a free tier or self-hosted alternative, deploy the demo-able slice to a free host.

---

## 1. Free LLM Access (for RAG / LLM projects)

### Tier 1 — Local, unlimited, private (best for development)
| Tool | What you get | Notes |
|---|---|---|
| **Ollama** | Llama 3.1/3.2, Gemma 2/3, Qwen 2.5, Mistral, Phi-3 — fully local | You already use this at work. Zero cost, no rate limits, runs on CPU (slow) or GPU. Use small models (3B–8B, quantized GGUF) on a laptop. |
| **llama.cpp / LM Studio** | Same models, GUI | Good for quick local testing |
| **GPT4All** | Local models, simple | Lightweight option |

> **Laptop reality:** 7–8B quantized models (Q4) run on 16GB RAM CPU but are slow. Prefer **3B–4B** models (Llama 3.2 3B, Gemma 2 2B, Phi-3 mini) for snappy local dev. For deployed demos, use a hosted free API (below) so the host doesn't need a GPU.

### Tier 2 — Free hosted API (best for deployed demos)
| Provider | Free allowance | Models | Sign-up |
|---|---|---|---|
| **Groq** | Generous free tier, very fast | Llama 3.x, Gemma 2, Mixtral | console.groq.com — get API key |
| **Google AI Studio (Gemini)** | Free tier (Gemini 1.5/2.0 Flash) | Gemini Flash, Pro (limited) | aistudio.google.com — free API key |
| **OpenRouter** | Several `:free` models | Various OSS models tagged `:free` | openrouter.ai |
| **Cerebras** | Free tier, very fast inference | Llama models | cloud.cerebras.ai |
| **Mistral La Plateforme** | Free experimentation tier | Mistral small/open models | console.mistral.ai |
| **Cohere** | Trial API key | Command R | dashboard.cohere.com |
| **Hugging Face Inference** | Free serverless (rate-limited) | Many OSS models | huggingface.co/settings/tokens |
| **Together AI** | $1 free credit + some free models | Llama, Qwen, etc. | api.together.ai |

> **Recommended combo:** **Groq** (speed + generous free tier) as the primary deployed-demo backend, **Google Gemini Flash** as fallback, **Ollama** for local dev. Abstract your LLM client behind one interface so you can switch providers with an env var (`LLM_PROVIDER=groq|gemini|ollama`).

### Free embeddings (for RAG)
| Option | Notes |
|---|---|
| **Sentence Transformers** (`all-MiniLM-L6-v2`, `bge-small-en`) local | Free, fast, runs on CPU — use this. You already know the stack. |
| **Google `text-embedding-004`** | Free tier via AI Studio |
| **Jina / Nomic embeddings** | Free API tiers |

---

## 2. Free Vector Databases

| Option | Free offering | Best for |
|---|---|---|
| **ChromaDB (self-hosted)** | Unlimited, local/Docker | Dev + small deployed demos (you already use it) |
| **Qdrant Cloud** | 1GB free cluster forever | Deployed RAG demos |
| **Pinecone** | Free starter index | Managed demos |
| **Weaviate Cloud Sandbox** | Free 14-day sandbox / small free | Trials |
| **pgvector (on Neon/Supabase)** | Free Postgres + vector extension | When you already use Postgres — one fewer service |

> **Recommended:** **pgvector on Neon free tier** for deployed demos (one DB does relational + vectors), **Chroma local** for dev.

---

## 3. Free Deployment Platforms

### Frontend (React/Vite)
| Platform | Free tier | Notes |
|---|---|---|
| **Vercel** | Generous hobby tier | Best for React; auto-deploy from GitHub |
| **Netlify** | Free tier | Great alternative |
| **GitHub Pages** | Free static hosting | Simple static SPAs |
| **Cloudflare Pages** | Free, unlimited bandwidth | Fast global CDN |

### Backend / APIs (FastAPI/Flask)
| Platform | Free tier | Caveats |
|---|---|---|
| **Hugging Face Spaces** | Free CPU Space (Docker/Gradio/Streamlit) | **Best for ML demos** — supports Docker, persistent, no sleep on basic CPU. Ideal for RAG + model demos. |
| **Render** | Free web service | Sleeps after 15 min idle (cold start) |
| **Railway** | Free trial credits | Limited monthly; good for short-lived demos |
| **Fly.io** | Free allowance | Small VMs, global |
| **Koyeb** | Free tier | One small service free |
| **Streamlit Community Cloud** | Free | Fastest path to a deployed ML dashboard from a GitHub repo |
| **Google Cloud Run** | Free monthly requests | Scales to zero; pay only beyond free quota |
| **Oracle Cloud Always Free** | 2 AMD VMs + 4 ARM cores + 24GB RAM ARM | **Most generous always-free** — run Docker Compose stacks here like a tiny server |

### Databases (managed, free)
| Service | Free tier |
|---|---|
| **Neon** | Serverless Postgres, free tier + pgvector |
| **Supabase** | Postgres + auth + storage, free tier |
| **Upstash** | Serverless Redis + Kafka, free tier |
| **MongoDB Atlas** | 512MB free cluster |
| **Aiven** | Free Postgres/Redis (small) |

### Background jobs / streaming (the hard part on free tiers)
- Kafka/Flink/Spark **do not** run on most free PaaS. For deployed demos, **simulate the streaming locally** and deploy only the **serving slice** (API + UI + model + DB). Document the full architecture in the README, but deploy a lightweight inference demo.
- **Upstash Kafka** (free tier) can stand in for a managed Kafka in a deployed demo.

> **Recommended deployment recipe per project:**
> - **UI** → Vercel/Cloudflare Pages
> - **API + model** → Hugging Face Spaces (Docker) or Cloud Run
> - **DB + vectors** → Neon (Postgres + pgvector)
> - **Redis** → Upstash
> - **LLM** → Groq/Gemini API
> - **Heavy streaming (Kafka/Flink/Spark)** → run locally for the GitHub repo; deploy only the inference/demo path.

---

## 4. Free Compute for Training

| Option | Free GPU | Notes |
|---|---|---|
| **Google Colab (free)** | T4 GPU (time-limited) | Train models, export weights, commit to repo |
| **Kaggle Notebooks** | ~30 GPU hrs/week (T4/P100) | **Best free GPU**; also hosts datasets |
| **Hugging Face Spaces (ZeroGPU)** | Free GPU for demos (queued) | For GPU-needing inference demos |
| **Lightning AI Studios** | Free monthly credits | Full dev environment |
| **Oracle Cloud Always Free** | ARM CPU (no GPU) | Long-running CPU services |

> **Pattern:** Train on **Kaggle/Colab** (free GPU) → export the model → load it in your local/deployed service. Don't try to train on the deploy host.

---

## 5. Datasets per Project (open-source, no cost)

| Project | Recommended datasets | Where / how to get |
|---|---|---|
| **P1 Real-Time Anomaly Detection** | NAB (Numenta Anomaly Benchmark), NYC Taxi, Server Machine Dataset (SMD), KDD Cup 99 / NSL-KDD, SWaT (request) | NAB on GitHub (numenta/NAB); SMD on GitHub (OmniAnomaly); NSL-KDD on Kaggle. Or generate synthetic (your simulator). |
| **P2 Feature Store** | Criteo display ads, Instacart Market Basket, MovieLens 25M | Criteo on Kaggle/AWS open data; Instacart on Kaggle; MovieLens at grouplens.org |
| **P3 LLM RAG Q&A** | Your own PDFs, Wikipedia dump, arXiv papers, SQuAD, MS MARCO, HotpotQA | HF Datasets (`squad`, `ms_marco`, `hotpot_qa`); arXiv via Kaggle; Wikipedia via HF `wikipedia` |
| **P4 ETL + dbt + Spark** | NYC TLC trips, Online Retail II, IEEE-CIS Fraud, Olist e-commerce | NYC TLC open data; UCI Online Retail; IEEE-CIS + Olist on Kaggle |
| **P5 Log Analytics + RCA** | Loghub (HDFS, BGL, Spirit, Thunderbird, OpenStack logs), Loghub-2k | LogPAI/loghub on GitHub — purpose-built for log anomaly + RCA, closest to your TSI work |
| **P6 Model Monitoring + Drift** | Any P4 dataset split by time to induce drift; Electricity (Elec2); Covertype | Elec2 + Covertype on OpenML/Kaggle; reuse P4 with temporal shift |
| **P7 Streaming Recommender** | MovieLens 25M, RetailRocket events, Yoochoose/RecSys clicks, Amazon Reviews | MovieLens at grouplens.org; RetailRocket + Yoochoose on Kaggle; Amazon Reviews (UCSD) |

### How to pursue datasets (workflow)
1. **Hugging Face Datasets** — `pip install datasets`, then `load_dataset("squad")`. Cleanest for NLP/RAG.
2. **Kaggle API** — `pip install kaggle`, drop `kaggle.json` token, `kaggle datasets download -d <slug>`. Best for tabular/ML.
3. **UCI ML Repo / OpenML** — `pip install openml`; classic benchmark datasets.
4. **Direct GitHub** — Loghub, NAB, SMD are git repos; clone them.
5. **Government/Open data** — NYC TLC, data.gov — direct CSV/Parquet downloads.

> **License hygiene:** check each dataset's license before publishing a demo. Most above are research/open (CC, MIT, ODbL). Note the license + attribution in each project README (matches your instruction to review libraries/data for license).

---

## 6. Putting It Together — Free Stack Blueprint

```mermaid
flowchart LR
  subgraph Local Dev (your laptop)
    DC[Docker Compose: Kafka/Flink/Spark/Chroma/Postgres]
    OL[Ollama local LLM]
  end
  subgraph Free Cloud (deployed demo)
    UI[Vercel / Cloudflare Pages]
    API[HF Spaces / Cloud Run - FastAPI + model]
    DB[(Neon Postgres + pgvector)]
    R[(Upstash Redis)]
    LLM[Groq / Gemini API]
  end
  Train[Kaggle/Colab free GPU] -->|export weights| API
  UI --> API --> DB
  API --> R
  API --> LLM
```

**Golden rules**
- One LLM abstraction, switchable by env var (Ollama local ↔ Groq/Gemini deployed).
- Deploy the **demo slice**, keep heavy streaming in the repo + README diagram.
- Train free on Kaggle/Colab; serve the exported model.
- Every README: live demo link, architecture diagram, dataset + license, "run locally" steps.
