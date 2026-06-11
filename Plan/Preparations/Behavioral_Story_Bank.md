# Behavioral Story Bank (STAR) — Tailored to Dhruv

> 10 rehearsed stories from real experience. Each maps to common behavioral prompts. Keep each to ~90 seconds spoken.
> Source: `Prompts/00_Candidate_Context.md`. Quantify; own the "I"; end with impact + lesson.

---

## 1. ML in Production — XGBoost Lag Prediction
- **Prompt fit:** "Most impactful project", "ML you shipped", "reduced operational pain".
- **S:** On-call across 14 environments was drowning in 50–70 PagerDuty pages tied to Storm/Kafka/Flink lag.
- **T:** Give on-call early warning before lag escalated, without adding noise.
- **A:** Built XGBoost models predicting lag in Storm topologies, Kafka topics, and Flink views; integrated with real-time streams; tuned thresholds to avoid alert fatigue.
- **R:** Live in production; cut 50–70 PD alerts across 14 envs; eased the rotation for 100+ engineers.
- **Lesson:** A "boring" model with the right thresholds beats a fancy one that cries wolf.

## 2. End-to-End Ownership — TSI Analyzer
- **Prompt fit:** "Built something from scratch", "ownership", "ambiguity".
- **S:** 60+ TSEs needed faster diagnostics for Juniper 128T/SSR routers; nothing existed.
- **T:** Architect and build a full platform solo.
- **A:** Owned HLD/LLD, infra, backend (Flask), frontend (React/D3), Postgres/Redis/MinIO, plus ML sub-systems and LLM infra — for ~2.5 years.
- **R:** Production platform used by 60+ TSEs; multiple ML sub-systems (anomaly detection, RCA, forecasting) + RAG triage.
- **Lesson:** Solo ownership forces ruthless prioritization; ship the spine first, iterate sub-systems.

## 3. Scale Under Risk — 56 Storm Cluster Upgrades
- **Prompt fit:** "High-stakes change", "scale", "attention to detail".
- **S:** 4 Storm clusters × 14 environments (5–150+ VMs each) needed AMI + Python + topology upgrades.
- **T:** Upgrade without dropping live streaming workloads.
- **A:** Sequenced rolling upgrades, validated per environment, automated the repetitive steps.
- **R:** 56 clusters upgraded; streaming stayed up.
- **Lesson:** At this scale, automation + staged rollout isn't optional — it's the only safe path.

## 4. Throughput at the Edge — Kafka at 1M msg/sec
- **Prompt fit:** "Hardest technical problem", "performance".
- **S:** Kafka upgrades across 14 envs, 3–135 nodes, peaks near 1M messages/sec on 256GB nodes.
- **T:** Upgrade with zero message loss.
- **A:** Backward-compatible producers/consumers, careful rollout, monitored lag throughout.
- **R:** Zero message loss across the migration.
- **Lesson:** Respect the data plane; compatibility + observability carry you through.

## 5. Business Impact — $40K/Month Savings
- **Prompt fit:** "Impact beyond code", "cost", "initiative".
- **S:** Metrics ingestion was carrying unused pipelines at real cost.
- **T:** Cut waste without losing needed signal.
- **A:** Identified unused metrics, removed ingestion pipelines, validated nothing critical broke.
- **R:** $40,000/month saved per environment.
- **Lesson:** Engineers who watch the bill get trusted with bigger decisions.

## 6. Reliability — Blue-Green for 80+ Microservices
- **Prompt fit:** "Reliability", "release safely", "multi-cloud".
- **S:** 80+ K8s microservices needed upgrades across multiple clouds.
- **T:** Release without user-facing downtime.
- **A:** Owned the blue-green deployment cycle; validated before cutover.
- **R:** Smooth, boring releases across clouds.
- **Lesson:** "Boring releases" is a feature, not an accident.

## 7. Bootstrapping — 4 Cloud Bringups
- **Prompt fit:** "Greenfield", "infra from zero".
- **S:** Needed Kafka, Airflow, Storm, K8s services stood up on new clouds.
- **T:** Bootstrap end-to-end and validate.
- **A:** Provisioned clusters, configured DNS, validated connectivity before handoff.
- **R:** Four clouds brought up from scratch.
- **Lesson:** Validate connectivity early; DNS/edge issues hide until you test end-to-end.

## 8. LLM Infra on Constraints — Self-Hosted GPUs
- **Prompt fit:** "Learned something new fast", "resourcefulness".
- **S:** Wanted LLM-backed triage without sending data to external APIs.
- **T:** Serve LLMs on limited in-house hardware (2× L40).
- **A:** Deployed Llama 3 / Gemma via Ollama, ChromaDB vectors, Flink ingestion, LangGraph agents; managed VRAM via quantization + batching.
- **R:** RAG triage cut resolution time materially.
- **Lesson:** Constraints sharpen design — quantization and batching made limited GPUs enough.

## 9. Leadership/Enablement — Knowledge Sessions
- **Prompt fit:** "Leadership without authority", "mentoring".
- **S:** Team + TSEs lacked depth on platform internals.
- **T:** Spread operational knowledge.
- **A:** Ran 6+ sessions (100+ attendees each) on platform fundamentals, infra flows, automation codebase.
- **R:** Broader ownership; fewer single-points-of-knowledge.
- **Lesson:** Teaching scales you beyond your own keyboard.

## 10. Conflict / Trade-off — Model Choice (Champion–Challenger)
- **Prompt fit:** "Disagreement", "data-driven decision".
- **S:** Multiple candidate models for anomaly detection, differing opinions on "best".
- **T:** Pick objectively, not by preference.
- **A:** Built a Champion–Challenger evaluation that auto-selects the best ensemble on held-out data and promotes it.
- **R:** Removed bias from promotion; production always runs the measured winner.
- **Lesson:** Let the eval harness settle debates; design the referee, not the opinion.

---

## Delivery Tips
- Lead with the **result** for senior interviews ("I cut 50–70 pages across 14 envs — here's how").
- Use **"I"** for your contribution, **"we"** for context.
- Have a **failure story** ready (e.g., an early threshold that was too noisy → how you fixed it).
- Map each company's values to 2–3 of these before the interview.
