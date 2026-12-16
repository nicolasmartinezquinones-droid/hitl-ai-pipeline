# Human-in-the-Loop AI Opportunity Screening Pipeline

**Live interactive showcase:** [https://nicolasmartinezquinones-droid.github.io/hitl-ai-pipeline/](https://nicolasmartinezquinones-droid.github.io/hitl-ai-pipeline/)

**Core thesis:** *AI should kill noise, not replace judgement.*

Most AI initiatives fail because teams either burn LLM tokens on problems deterministic rules solve cleanly, or hand final external decisions to autonomous black boxes where one bad output breaks trust. This repository documents the live production architecture I built to enforce a clean operating boundary between machine automation and human judgement.

---

## Verified Production Metrics

- **11,236** unique opportunities ingested, normalized, and deduplicated across rolling 30-day windows
- **99.3%** irrelevant noise filtered out before human review (81 high-fit items queued)
- **2x / day** scheduled cloud runs on GitHub Actions at £0 server cost (`07:00` and `13:00 UTC`)
- **100%** of final outreach, custom prose, and submissions gated by explicit human sign-off

---

## Five-Stage Architecture & Ownership Boundary

| Stage | Layer | What Runs | Owner |
|---|---|---|---|
| **01 · Ingestion** | Deterministic | Twice-daily GitHub Actions cron + feed APIs + dual-key rolling 30-day deduplication (`slug` and normalized `company\|title`) | **Machine** |
| **02 · Ground Truth** | Deterministic | Regex hard filters + live cross-check against the official **GOV.UK Register of Licensed Sponsors CSV** | **Machine** |
| **03 · Synthesis** | Bounded AI | Batched Gemini triage (`6,000` chars head + tail parsing) outputting strict JSON (`tier`, `chances_score`, `domain_flag`) under a human rubric | **Shared** |
| **04 · Active Learning** | Human Gate | Ambiguous niche sectors (`yellow`) pause for a 30-second human ruling saved to `knowledge_decisions.json`, permanently upgrading future runs | **Human** |
| **05 · Execution** | Human Gate | `protected_companies` guardrail blocks bulk workflows; human retains control of voice, taste, and final submission | **Human** |

---

## Transferability Across Sectors

The same three-layer pattern (**Deterministic Facts & Rules -> Bounded LLM Synthesis -> Mandatory Human Gate**) applies across domains:

- **Private Markets & Venture Ops:** Verify registry/FCA/SEC facts deterministically, synthesize messy GP/syndicate signals with an LLM, and keep partner thesis judgement and compliance sign-off human.
- **Growth & Content Engines:** Ground drafts in verified internal research, cluster angles with an LLM, and keep editorial voice, contrarian taste, and regulatory review human.
- **High-Volume Operations:** Trigger deterministic SLA/telemetry thresholds, compress cross-team blockers into decision-first briefs, and keep floor-level trade-offs and co-ownership human.

---

## Second Proof Point

I applied the same human-in-the-loop pattern to a personal healthcare workflow for my grandmother's cardiac arrhythmia: a daily AI automation pulls readings from her Health app, analyses trend deviations, and sends a concise summary highlighting real risk signals so family attention focuses where human judgement actually matters.

---

**Author:** Nicolás Martínez Quiñones  
BA (Hons) International Business (Minor in Investment & Portfolio Management), Nottingham Business School & Universitat de València  
Previously Operations Intern at Amazon UK & Strategy Consultant at 180 Degrees Consulting  
[LinkedIn](https://www.linkedin.com/in/nicol%C3%A1s-mart%C3%ADnez-qui%C3%B1ones-7b2380329/)
