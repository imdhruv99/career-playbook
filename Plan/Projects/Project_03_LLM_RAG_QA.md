# Project 03 — LLM-Powered Document Q&A + RAG Pipeline

> Build order: **2** (Phase 1) · Hot LLM-infra signal · Source theme: Prompt 02 / Project 3

## Tagline
Ingest documents, embed via a streaming pipeline into a vector DB, and answer questions with a local LLM + RAG and streaming responses.

## Seniority Signal
Streaming embed pipeline, metadata filtering, hybrid search + reranking, self-hosted LLM serving, SSE/WebSocket streaming.

## Tech Stack
MinIO · Kafka → Flink (chunk + embed) · ChromaDB/Weaviate · Ollama (local LLM) · LangChain/LangGraph · FastAPI · React (SSE streaming) · Docker Compose.

## Architecture (sketch)
```mermaid
flowchart LR
  U[Upload] --> Mn[(MinIO)]
  Mn --> K[(Kafka)]
  K --> F[Flink: chunk+embed]
  F --> V[(ChromaDB)]
  Q[Question] --> G[LangGraph RAG]
  V --> G
  G --> L[Ollama LLM] --> SSE[Stream to React]
```

## Scope Skeleton
- Epic A: MinIO + Kafka + Flink + Chroma Compose stack
- Epic B: Document ingestion + chunking + embedding pipeline
- Epic C: Retrieval (metadata filter, hybrid search, rerank)
- Epic D: LangGraph orchestration + Ollama serving
- Epic E: React UI with streaming responses
- Epic F: Eval (retrieval quality) + README

## Open-Source Datasets / Corpora

| Dataset | What it is / size | License | Use it for | How to get |
|---|---|---|---|---|
| **Your own PDFs/notes** | Your docs | Yours | The most authentic demo corpus (resume, docs, papers) | Drop into `data/docs/` |
| **SQuAD v2** | 130K+ question/answer pairs over Wikipedia paragraphs | CC BY-SA 4.0 | Retrieval + answer-quality eval with ground truth | `load_dataset("squad_v2")` |
| **MS MARCO** | 1M+ real Bing queries + passages | Non-commercial research | Passage retrieval eval (recall@k, MRR) | `load_dataset("ms_marco", "v2.1")` |
| **HotpotQA** | Multi-hop QA over Wikipedia | CC BY-SA 4.0 | Hard multi-document retrieval eval | `load_dataset("hotpot_qa", "distractor")` |
| **Wikipedia subset / arXiv abstracts** | Seed knowledge base | CC BY-SA / arXiv terms | Bulk seed documents for the vector store | `load_dataset("wikipedia", "20220301.simple")` / arXiv via Kaggle |

> **Recommended:** your own documents for the live demo (relatable + impressive), plus SQuAD v2 to produce real retrieval/answer-quality metrics in the README.

## How to Pursue Them (workflow)
1. **Pick a corpus:** start with your own PDFs; add a SQuAD/Wikipedia subset to make the index non-trivial.
2. **Chunk** with overlap respecting structure (headings, paragraphs); keep `source`, `page`, `section` metadata for citations + filtering.
3. **Embed** with Sentence Transformers `all-MiniLM-L6-v2` (CPU-friendly, free) → upsert into the vector DB.
4. **Retrieve:** dense + BM25 hybrid, then rerank top-k (cross-encoder `ms-marco-MiniLM-L-6-v2`); assemble a token-budgeted context.
5. **Generate** with the LLM, requiring citations; add a no-context guardrail (refuse when nothing relevant retrieved).
6. **Evaluate** retrieval (recall@k, MRR on SQuAD) and generation (faithfulness, citation correctness) — put the numbers in the README.

## How to Access Free LLMs (no cost)
| Option | Model examples | Cost | Best for |
|---|---|---|---|
| **Ollama (local)** | Llama 3.2 3B, Gemma 2 2B, Qwen2.5 3B, Phi-3 | Free, runs on your laptop | Local dev + privacy; no API key |
| **Groq** | Llama 3.3 70B, Llama 3.1 8B | Free tier (fast) | The **deployed demo** — very fast, generous free tier |
| **Google Gemini** | Gemini 1.5/2.0 Flash | Free tier | Deployed demo, long context |
| **OpenRouter** | Many free `:free` models | Free tier | Fallback / model variety |
| **Cerebras / Mistral / Cohere / Together / HF Inference** | Various | Free tiers | Backup providers |

> **Pattern:** Ollama locally so you never pay during development; switch to **Groq or Gemini Flash** for the public deployment (no GPU needed on the host). See `Resources_Free_LLMs_Deployment_Datasets.md` for keys/setup. **Never hardcode API keys** — use env vars / the host's secret store. Delimit retrieved content to defend against prompt injection.

## Full Tool Stack (all free / local)
- **Storage/ingest:** MinIO (uploads) → Kafka → Flink (chunk + embed) — local. (For the deployed slice you can ingest synchronously without Kafka.)
- **Embeddings:** Sentence Transformers (CPU). **Vector DB:** ChromaDB (local) / pgvector / Qdrant.
- **LLM:** Ollama local; Groq/Gemini hosted. **Orchestration:** LangChain / LangGraph.
- **API:** FastAPI (SSE streaming). **Frontend:** React (streamed tokens).
- **Infra:** Docker Compose.

## Free Deployment Map
| Component | Free host | Notes |
|---|---|---|
| RAG API (FastAPI) | HF Spaces (Docker) / Render | No GPU needed (LLM via Groq/Gemini) |
| Vector store | Neon **pgvector** / Qdrant Cloud free / Chroma in-container | Persist embeddings |
| Frontend (React) | Vercel | Streaming UI |
| LLM inference | Groq / Gemini free tier | Public demo |
| Embeddings | Run in the API container (CPU) | MiniLM is light |
| Kafka/Flink/MinIO pipeline | **Local** | Show full streaming arch via README + demo video |

> **Deploy strategy:** the deployed app = upload → ask → streamed cited answer using a hosted free LLM + hosted vector DB; the Kafka→Flink streaming ingestion stays local and is documented.

## Definition of Done
Upload → ask → streamed grounded answer with citations; hybrid search + rerank demonstrated; **live demo link added to portfolio.**
