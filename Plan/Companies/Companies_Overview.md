# Companies Workstream Plan

> Source: `Prompts/03_Company_Targeting_Prompt.md` + `Prompts/00_Candidate_Context.md`
> Output: 5 ranked lists × 50 companies = 250 researched targets.

---

## Candidate Filter (applies to every list)

- Senior+ roles only (Senior / Staff). No junior, mid, pure-frontend, or QA-only.
- Value system design + ML depth + distributed systems over LeetCode grinding.
- Current CTC ~₹XX–XX LPA → target ₹80L–₹1Cr+.
- India-based; remote (India office or international) both valid.

## Required Columns (every entry)

`Rank | Company | Domain | Why It Fits (XYZ-specific) | Likely Role Title | DSA Level | Interview Style | Hiring Signal`

## The Five Lists

| File                             | List                              | Count | Rank meaning              | Special columns                                       |
| -------------------------------- | --------------------------------- | ----- | ------------------------- | ----------------------------------------------------- |
| `List_1_Remote_LowDSA.md`        | Remote-first, low DSA (primary)   | 50    | 1=easier entry → 50=dream | —                                                     |
| `List_2_Remote_MedHighDSA.md`    | Remote, medium-hard DSA (stretch) | 50    | 1=warmup → 50=FAANG-tier  | —                                                     |
| `List_3_Hybrid_India.md`         | India office, hybrid, low DSA     | 50    | 1=least → 50=most desired | Location (BLR>PUN>MUM>HYD>CHN>DEL)                    |
| `List_4_International_Remote.md` | Intl remote hiring from India     | 50    | 1=least → 50=most desired | Entity/EOR · CTC range · TZ overlap                   |
| `List_5_Visa_Sponsorship.md`     | Visa sponsorship / relocation     | 50    | 1=least → 50=most desired | Country/visa · track record · base range · cap-exempt |

## Application Strategy

- Start at **Rank 1** of List 1 + List 3 (lower competition) as interview reps; climb to Rank 50 (dream).
- List 2 & List 5 are later-phase (months 3–6) once DSA + portfolio are strong.
- Full month-by-month execution lives in `Plan/Applications/Application_Calendar.md`.

## Seed Companies (from prompt — expand to 50 each via research)

- **List 1 seeds:** Weights & Biases, Hugging Face, Cohere, Modal, Replicate, Anyscale, Prefect, Dagster Labs, Astronomer, dbt Labs, Monte Carlo, Arize, WhyLabs, Evidently, BentoML, Seldon, ZenML, Tecton, Qdrant, Weaviate, Pinecone, Chroma, LlamaIndex, LangChain, Grafana Labs, Temporal, Neon, PlanetScale, Supabase.
- **List 2 seeds:** Google (Vertex/DeepMind), Meta (PyTorch/AI Infra), Amazon (SageMaker), Microsoft (Azure ML), Uber (Michelangelo), Airbnb ML, LinkedIn AI, Stripe, Cloudflare, OpenAI, Anthropic, Databricks, Snowflake, Scale AI, Palantir.
- **List 3 seeds:** Cisco/Meraki, Nutanix, Rubrik, Arista, NetApp, Pure Storage, Cloudera, Confluent, Elastic, Splunk, Razorpay, Meesho, PhonePe, Groww, CRED, Flipkart, Swiggy, Zomato, Juspay.
- **List 4/5:** derive from research per the special-column requirements.

> Each `List_*.md` file contains the ranked table scaffold — fill rows during the research pass.
