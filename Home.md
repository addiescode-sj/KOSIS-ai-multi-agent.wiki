# KOSIS National Statistics AI Agent

**English** · [한국어](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home-KO) · [Repository](https://github.com/addiescode-sj/KOSIS-ai-multi-agent) · [Presentation PDF](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/project-presentation-en.pdf)

> **Ask in plain words, get an answer grounded in official statistics.**
> From a single natural-language question, the service finds the right table among 2,364 KOSIS population tables, has **code** compute the numbers from the source values, and answers with a sentence, a chart, and the source. When there is no evidence, it asks back or explains why instead of making something up.

It was built in three phases based on independant features.

| Phase | Repository | What it built |
|---|---|---|
| Phase 1 | [KOSIS-ai-nlp-summary](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary) | The **calculation module**: computes and summarizes numbers from a given table |
| Phase 2 | [KOSIS-ai-RAG](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki) | The **retrieval module** (RAG): finds the table that answers a question |
| **Integrated (this repo)** | [KOSIS-ai-multi-agent](https://github.com/addiescode-sj/KOSIS-ai-multi-agent) | A **LangGraph agent** that calls both modules as tools, plus the service and operations |

![Cover](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-01.png)

## Results at a glance

| What | Before → after | Measured on |
|---|---|---|
| Retrieval Hit@5 | **50.6% → 94.4%** (Hit@1 86.5%) | 595-question retrieval golden set |
| Embedding · reranker Hit@1 | .349 → .818 · .496 → .761 | Contrastive learning with hard negatives |
| False refusals | **40 → 1** ("no answer" F1 .474 → .882) | 60 answerable questions |
| Unsupported numbers | **0 / 173 turns** | Real-model evaluation |
| Multi-turn conversation success | **.340 → .915** | Multi-turn scenarios |
| Calculation module score (held-out set) | 12 → 56 / 100 | 20 rounds of the improvement loop |
| Bad-session detection recall | 0.69 → 0.96 (precision 1.00) | 206 production turn pairs |

Each number has its own evaluation set and conditions. Numbers from different sets are never merged into one score. Conditions are on each page.

## Contents

| # | Page | What it covers |
|---|---|---|
| 1 | [Problem and principles](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Problem-and-Principles) | What counts as failure, three failure types, design principles, the data |
| 2 | [Retrieval module](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval) | Finding the bottleneck, hybrid search, metadata, contrastive learning |
| 3 | [Calculation module](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation) | Rules → LLM planning, code computes, three-agent improvement loop |
| 4 | [Agent architecture](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Agent-Architecture) | Step-wise LangGraph decisions, tools, multi-turn and multi-query, query rewriting |
| 5 | [Reliability and guardrails](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails) | Number checks, guaranteed sources, balancing wrong answers and false refusals |
| 6 | [Evaluation and observability](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Evaluation-and-Observability) | Five-layer evaluation, adoption rules, OpenTelemetry traces |
| 7 | [Service and operations](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Service-and-Operations) | API and client, production logs, database, infrastructure, admin screens |
| 8 | [How the team worked](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Team-Process) | Risk-driven sprints, AI-native harness, design system |
| 9 | [Limitations and next steps](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Roadmap) | What is still weak and what comes next |

## Team

| Name | Role |
|---|---|
| Sunjoo Lee @addiescode-sj| AI evaluation engineering, product engineering |
| Minki Jeon @SoleMin | AI engineering |
| Doyu Lim @DoyuIm| Data engineering |
| Byungsuk Kim | Backend and infrastructure |

Documentation snapshot: 2026-12-09. This wiki is based on the project presentation ([PDF](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/project-presentation-en.pdf), in Korean) and the records in the repository's `docs/` and `plans/`.
