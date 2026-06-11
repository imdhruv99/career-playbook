# Interview Playbook — End-to-End Navigation

> Everything from "Hi, tell me about yourself" to "I accept the offer." Read the overview, then open the file for the round you're prepping. Built for your real positioning: senior platform/MLOps engineer, 6.5+ yrs, CKA/CKS/AWS-ML, deployed ML portfolio.

---

## The Files in This Folder
| File | Use it for |
|---|---|
| [01_Self_Introduction.md](01_Self_Introduction.md) | "Tell me about yourself", elevator pitch, first impression |
| [02_Answering_Questions_Framework.md](02_Answering_Questions_Framework.md) | How to answer ANY question (technical, ambiguous, "do you know X?") |
| [03_Multiple_Rounds_Single_Company.md](03_Multiple_Rounds_Single_Company.md) | Strategy to pass every round at one company |
| [04_Managing_Multiple_Companies.md](04_Managing_Multiple_Companies.md) | Running many pipelines in parallel without burning out |
| [05_Behavioral_Rounds.md](05_Behavioral_Rounds.md) | STAR, leadership, conflict, "why leaving" |
| [06_System_Design_Rounds.md](06_System_Design_Rounds.md) | ML + distributed system design rounds |
| [07_HR_And_Negotiation_Round.md](07_HR_And_Negotiation_Round.md) | HR screen, comp expectations, bargaining more |

> Deep companions already in the repo: [Behavioral_Story_Bank.md](../Preparations/Behavioral_Story_Bank.md), [ML_System_Design_Guide.md](../Preparations/ML_System_Design_Guide.md), [Salary_Negotiation_Guide.md](../Preparations/Salary_Negotiation_Guide.md), and `Questions/*.json`.

---

## The Typical Interview Funnel (what to expect)
```mermaid
flowchart LR
  A[Recruiter Screen] --> B[Online Assessment / Take-home]
  B --> C[Tech Phone Screen]
  C --> D[Onsite Loop]
  D --> D1[Coding / DSA]
  D --> D2[ML / System Design]
  D --> D3[Behavioral / Bar-raiser]
  D --> D4[Hiring Manager]
  D1 & D2 & D3 & D4 --> E[HR / Compensation]
  E --> F[Offer + Negotiation]
```

| Stage | Who | What they're really testing | Your edge |
|---|---|---|---|
| Recruiter screen | Recruiter | Fit, comp range, motivation | Clear pitch + range |
| OA / take-home | Auto/peer | Baseline coding/ML | Your DSA + project depth |
| Tech screen | Engineer | Can you code & reason | `Questions/` bank + projects |
| Coding loop | Engineers | DSA under pressure | `Questions/DSA.json` |
| System/ML design | Senior eng | Architecture judgment | Your real Kafka/Spark/MLOps work |
| Behavioral | Manager/bar-raiser | Ownership, collaboration, scope | 10 STAR stories |
| Hiring manager | Future boss | Will I want you on my team | Genuine interest + impact stories |
| HR / comp | Recruiter | Close you at lowest comp | [Negotiation guide](07_HR_And_Negotiation_Round.md) |

---

## The 5 Universal Rules (apply in every round)
1. **First 60 seconds set the frame.** Strong intro + warmth buys goodwill for the whole loop.
2. **Think out loud.** Interviewers score your *reasoning*, not just the final answer. Silence reads as "stuck."
3. **Clarify before you solve.** Restating the question and asking 1–2 scoping questions prevents solving the wrong problem.
4. **Lead with structure.** A framework (STAR, design template, problem-solving steps) beats rambling every time.
5. **Tie back to real impact.** You have rare, genuine production scale — bring it up naturally with numbers.

---

## Before Any Interview (15-min prep ritual)
- [ ] Re-read the JD; note the 3 skills they emphasize.
- [ ] Know which **resume** you sent (ML vs platform) and have it open.
- [ ] Pick **2 STAR stories** likely relevant to this round.
- [ ] Have **1 question per interviewer** ready (shows genuine interest).
- [ ] Test mic/camera/link; quiet room; water; notepad.
- [ ] Re-read the company's product + recent news (1 specific thing to mention).

## After Any Interview (5-min ritual)
- [ ] Send a short thank-you (template in [Outreach_Templates.md](../Applications/Outreach_Templates.md)).
- [ ] Log questions asked + how you did in the [tracker](../Applications/Application_Calendar.md).
- [ ] Note any knowledge gap → add to `Questions/` or your study list.

---

## My Honest Take (read this once)
You are not a fresh grad gambling on potential — you're a senior engineer with **production scale most candidates can only theorize about** (Kafka at ~1M msg/sec, 56 Storm clusters, a log-analytics engine you owned solo for 2.5 years). Most of your "interview prep" is **packaging** that into crisp stories and connecting it to ML systems. Your two real risks are (1) **DSA rust** under time pressure and (2) **underselling** — being too humble about genuinely impressive work. The whole funnel rewards structured communication; if you think out loud and lead with frameworks, you'll outperform people with shallower experience and better polish. Prepare the stories, drill DSA, and walk in knowing you belong in the room.
