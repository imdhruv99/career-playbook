# Project 03 — Tickets: LLM-Powered Document Q&A + RAG Pipeline

> 15 Jira-style tickets · Build order 2 (Phase 1). Tech: MinIO, Kafka→Flink (chunk+embed), ChromaDB, Ollama, LangChain/LangGraph, FastAPI, React (SSE), Docker Compose.
> Epics: A Infra · B Ingestion · C Retrieval · D Orchestration · E Frontend · F Quality.

---

### RAG-001 — Compose stack: MinIO + Kafka + Flink + ChromaDB + Ollama
- **Type:** Task · **Epic:** A · **Priority:** Critical · **Points:** 5
- **Description:** Stand up the full local stack so document ingestion and LLM serving have a runnable base.
- **Acceptance Criteria:** `docker compose up` brings up MinIO, Kafka, Flink (JM+TM), ChromaDB, Ollama with a pulled model; healthchecks green.
- **Technical Steps:** 1) Compose services + volumes. 2) Ollama init pulls `llama3`/`gemma`. 3) MinIO bucket bootstrap. 4) Makefile + `.env.example`.
- **Dependencies:** none
- **Config:** `OLLAMA_MODEL`, `MINIO_*`, `KAFKA_BOOTSTRAP`, `CHROMA_URL`.
- **DoD:** Stack boots; `ollama run` responds; README setup written.

### RAG-002 — Document upload service + MinIO storage
- **Type:** Story · **Epic:** B · **Priority:** High · **Points:** 3
- **Description:** API to upload PDFs/MD/TXT to MinIO and emit an ingestion event to Kafka.
- **Acceptance Criteria:** Multipart upload; object stored; `documents.uploaded` event emitted with metadata; dedupe by content hash.
- **Technical Steps:** 1) FastAPI upload route. 2) MinIO put + presigned URLs. 3) Kafka produce. 4) Content-hash dedupe.
- **Dependencies:** RAG-001
- **Config:** `UPLOAD_BUCKET`, `MAX_FILE_MB`.
- **DoD:** Upload returns doc id; event visible on topic.

### RAG-003 — Flink chunk + embed pipeline
- **Type:** Story · **Epic:** B · **Priority:** Critical · **Points:** 8
- **Description:** Flink job consumes upload events, pulls from MinIO, extracts text, chunks with overlap, embeds, and writes vectors+metadata to ChromaDB.
- **Acceptance Criteria:** Configurable chunk size/overlap; embeddings via Sentence Transformers; idempotent upserts keyed by chunk id; backfill supported.
- **Technical Steps:** 1) Flink source from Kafka. 2) Text extraction (pypdf/unstructured). 3) Chunker + embedder. 4) Chroma upsert sink.
- **Dependencies:** RAG-002
- **Config:** `CHUNK_SIZE`, `CHUNK_OVERLAP`, `EMBED_MODEL`.
- **DoD:** Uploaded doc becomes queryable vectors within seconds.

### RAG-004 — Embedding model service
- **Type:** Task · **Epic:** B · **Priority:** High · **Points:** 3
- **Description:** Wrap the embedding model behind a small service/cache for reuse by the pipeline and query path.
- **Acceptance Criteria:** Batch embedding endpoint; LRU cache; consistent model version between index + query time.
- **Technical Steps:** 1) Sentence Transformers loader. 2) Batch endpoint. 3) Redis/LRU cache. 4) Version pin.
- **Dependencies:** RAG-001
- **Config:** `EMBED_MODEL`, `EMBED_BATCH`.
- **DoD:** Same model id used at index and query; cache hit metrics exposed.

### RAG-005 — Retrieval: vector search + metadata filtering
- **Type:** Story · **Epic:** C · **Priority:** Critical · **Points:** 5
- **Description:** Query ChromaDB with top-k vector search plus metadata filters (doc, date, tag).
- **Acceptance Criteria:** Top-k with score threshold; metadata filter support; returns chunk text + source citation.
- **Technical Steps:** 1) Chroma query wrapper. 2) Filter param mapping. 3) Score threshold + dedupe. 4) Citation payload.
- **Dependencies:** RAG-003
- **Config:** `TOP_K`, `SCORE_THRESHOLD`.
- **DoD:** Query returns relevant, cited chunks honoring filters.

### RAG-006 — Hybrid search + reranking
- **Type:** Story · **Epic:** C · **Priority:** High · **Points:** 5
- **Description:** Combine BM25/keyword with vector search and rerank with a cross-encoder for precision.
- **Acceptance Criteria:** Hybrid fusion (RRF); cross-encoder rerank top-N; measurable recall/precision improvement over pure vector.
- **Technical Steps:** 1) Keyword index. 2) Reciprocal Rank Fusion. 3) Cross-encoder reranker. 4) Eval vs baseline.
- **Dependencies:** RAG-005
- **Config:** `RERANK_MODEL`, `HYBRID_ALPHA`.
- **DoD:** Eval shows hybrid+rerank beats vector-only on the test set.

### RAG-007 — LangGraph RAG orchestration
- **Type:** Story · **Epic:** D · **Priority:** Critical · **Points:** 8
- **Description:** Build the answer graph: route → retrieve → (optional) rerank → grounded-generate → cite, with guardrails for no-context cases.
- **Acceptance Criteria:** Graph nodes composable; refuses/asks-to-clarify when no relevant context; returns answer + citations.
- **Technical Steps:** 1) Define LangGraph nodes/edges. 2) Prompt templates w/ context injection. 3) No-context guardrail. 4) Tracing of node IO.
- **Dependencies:** RAG-005, RAG-006
- **Config:** `MAX_CONTEXT_TOKENS`, `TEMPERATURE`.
- **DoD:** Grounded answers with citations; hallucination guardrail demonstrable.

### RAG-008 — Ollama LLM serving integration
- **Type:** Task · **Epic:** D · **Priority:** High · **Points:** 3
- **Description:** Integrate Ollama (Llama 3 / Gemma) as the generation backend behind an OpenAI-compatible interface.
- **Acceptance Criteria:** Streaming token output; model swappable via config; timeout + retry handling.
- **Technical Steps:** 1) Ollama client. 2) Streaming wrapper. 3) Config-driven model choice. 4) Error handling.
- **Dependencies:** RAG-001
- **Config:** `OLLAMA_MODEL`, `OLLAMA_URL`, `GEN_TIMEOUT_S`.
- **DoD:** Switching models needs only an env change; tokens stream.

### RAG-009 — Q&A API with SSE streaming
- **Type:** Story · **Epic:** D · **Priority:** High · **Points:** 5
- **Description:** Expose `/ask` (SSE) and `/documents` endpoints tying retrieval + generation together.
- **Acceptance Criteria:** SSE streams answer tokens then citations; `/documents` lists indexed docs; OpenAPI docs; API-key auth.
- **Technical Steps:** 1) FastAPI SSE route. 2) Stream from LangGraph. 3) Citations trailer. 4) Auth + rate limit.
- **Dependencies:** RAG-007, RAG-008
- **Config:** `API_KEY`, `RATE_LIMIT`.
- **DoD:** `curl` streams a grounded answer with sources.

### RAG-010 — React chat UI with streaming
- **Type:** Story · **Epic:** E · **Priority:** High · **Points:** 5
- **Description:** Chat interface with streamed responses, inline citations, document upload, and a source panel.
- **Acceptance Criteria:** Streaming render; clickable citations open source chunk; upload widget; conversation history.
- **Technical Steps:** 1) Vite+React+TS chat. 2) SSE consumer. 3) Citation/source panel. 4) Upload component.
- **Dependencies:** RAG-009
- **Config:** `VITE_API_BASE`.
- **DoD:** Demo-able chat with citations; screenshot in README.

### RAG-011 — Retrieval evaluation harness
- **Type:** Story · **Epic:** F · **Priority:** Medium · **Points:** 5
- **Description:** Build a labeled QA set and measure retrieval (recall@k, MRR) and answer quality (faithfulness, relevance).
- **Acceptance Criteria:** Eval CLI reports retrieval + RAG metrics; results comparable across configs; logged to a results file.
- **Technical Steps:** 1) Curate QA pairs. 2) Retrieval metrics. 3) LLM-as-judge faithfulness. 4) Report generation.
- **Dependencies:** RAG-007
- **Config:** `EVAL_SET_PATH`.
- **DoD:** One command produces a comparable eval report.

### RAG-012 — Observability + token/cost metrics
- **Type:** Task · **Epic:** F · **Priority:** Medium · **Points:** 3
- **Description:** Track latency, tokens, retrieval hit rate, and per-query cost proxy; ship a Grafana dashboard.
- **Acceptance Criteria:** `/metrics` exposes counters/histograms; dashboard committed; per-stage latency visible.
- **Technical Steps:** 1) Instrument stages. 2) Prometheus + Grafana. 3) Dashboard JSON.
- **Dependencies:** RAG-009
- **Config:** `PROM_PORT`.
- **DoD:** Dashboard shows latency, tokens, retrieval hit rate.

### RAG-013 — Tests (unit + integration + e2e)
- **Type:** Task · **Epic:** F · **Priority:** High · **Points:** 5
- **Description:** Cover chunking, retrieval filters, graph guardrails, and a full upload→ask e2e with Testcontainers.
- **Acceptance Criteria:** ≥80% on core libs; e2e asserts a known answer + citation; CI green.
- **Technical Steps:** 1) Unit tests. 2) Testcontainers (Kafka/Chroma/MinIO). 3) e2e. 4) GitHub Actions.
- **Dependencies:** RAG-009
- **Config:** `CI=true`.
- **DoD:** CI badge green; coverage published.

### RAG-014 — Security + input hardening
- **Type:** Task · **Epic:** F · **Priority:** High · **Points:** 3
- **Description:** Mitigate prompt injection and unsafe uploads; enforce auth, size/type limits, and content sanitization.
- **Acceptance Criteria:** Upload type/size validation; prompt-injection guard on retrieved content; secrets via env only; no PII in logs.
- **Technical Steps:** 1) File validation. 2) Injection guard / delimiting. 3) Secret hygiene. 4) Log scrubbing.
- **Dependencies:** RAG-002, RAG-007
- **Config:** `ALLOWED_TYPES`, `MAX_FILE_MB`.
- **DoD:** Malicious-content test cases are neutralized; no secrets/PII logged.

### RAG-015 — Documentation + architecture README
- **Type:** Task · **Epic:** F · **Priority:** High · **Points:** 2
- **Description:** Portfolio README: Problem → Architecture → Setup → Usage → Design Decisions → Future Work, with Mermaid + demo gif.
- **Acceptance Criteria:** Six sections; diagram renders; design trade-offs (chunking, hybrid, rerank) explained.
- **Technical Steps:** 1) README. 2) Mermaid + screenshots. 3) Demo gif. 4) Decisions section.
- **Dependencies:** all
- **Config:** n/a
- **DoD:** Reviewer can run + understand in < 15 min.

---
**Critical path:** 001→002→003→005→(006)→007→008→009→010.
