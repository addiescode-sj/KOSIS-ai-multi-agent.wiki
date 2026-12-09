# 1. Problem and principles

[Home](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Problem-and-Principles-KO) · Next: [Retrieval module →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval)

## The problem

> "Let users who don't know statistical jargon still get answers grounded in evidence."

The answers already exist in KOSIS. The hard part is knowing **which table** holds them. Users don't ask by table name; they ask things like "how many babies were born in Seoul last year". Between that sentence and an answer, the service has to pick the right table out of 2,364, choose the period, region, and category inside it, compute, and reply with a sentence and a source.

In a public statistics service, **a plausible wrong answer is more dangerous than no answer**, because it distorts the user's decisions. So we set a single product principle:

> **If there is no evidence for an answer, stop and ask back.**

## Three failures to prevent

| Failure | What the user experiences | Countermeasure |
|---|---|---|
| Retrieval error | Gets an answer from the wrong table | Trained retriever and reranker, LLM selector + gate ([Retrieval](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval)) |
| Numeric hallucination | Gets a number that isn't in the table | Code computes numbers, numbers in the answer are checked ([Calculation](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation)) |
| False refusal | Hears "can't find it" for an answerable question | Answerability checks at several stages ([Guardrails](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails)) |

These failures pull against each other: **too cautious and you refuse wrongly; too eager and you hallucinate.** Finding that balance point with numbers was the core of the project.

![Design intent](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-04.png)

## Three design principles

| User situation | Principle | Implementation |
|---|---|---|
| Unfamiliar with statistical terms; doesn't know which table holds the answer | Find the right table even from casual language | Train the embedding and reranker to tell similar tables apart |
| Numbers must never be invented | The LLM only **plans** what to compute; **code** computes from the source table | Phase 1 calculation module (pandas), `numbers_origin` recorded |
| When it doesn't know, it must say so | Without evidence, ask back or give the reason — but don't refuse what can be answered | Clarification and refusal reason codes, false-refusal metric |

![The service answers in four steps](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-28.png)

## Design process: failures first

```mermaid
flowchart LR
    A[Problem definition<br/>success and error types] --> B[Product principles<br/>PRD, user stories]
    B --> C[Screen and log specs<br/>feature spec, wireframes, policies]
    C --> D[Evaluation criteria<br/>guardrails, acceptance criteria]
```

- We first decided, from the user's side, "what counts as failure" and "what counts as success". Failure types came before the feature list because the evaluation criteria and guardrails derive directly from them.
- With pm-skills we produced product discovery, a business model canvas, a North Star metric, a PRD, and user stories (US-01–12). With manyfast we wrote the feature spec, 30 pages of wireframes, and policies, and linked their IDs to the code planning documents.
- **Tool and API schemas were fixed first**, so model, backend, and frontend work could proceed in parallel without waiting on each other.

## The data: why finding the table is hard

**2,364 KOSIS population tables** (15 surveys, 5 agencies), about 600 million source rows.

| Dimension | Shape | Tables |
|---|---|---|
| Release cycle | Multi-year (5-year, 2-year) / yearly / includes monthly or quarterly | 1,921 / 414 / 29 |
| Time points | Single point / multiple points (trend) | 1,926 / 438 |
| Category axes | 1 / 2 / 3 / 4+ | 176 / 964 / 1,079 / 145 |
| Region level | Province / city-county / town / national only | 1,725 / 250 / 38 / 351 |
| Value rows | Under 1K … over 1M | 246 … 54 |

By survey: Population and Housing Census 1,876 · Vital Statistics 113 · Sakhalin returnee survey 87 · Foreign residents by local government 84 · Immigration and foreign residents 56, and others.

**Many tables in the same survey have nearly identical names.** Ask for "births in Seoul" and all 27 tables in the Vital Statistics "births" group look plausible; they differ only in region level (province or city-county), categories (sex, birth order, month), and period. So retrieval comes down to **picking the one right table among near-duplicates** and **refusing when none fits**.

![Near-identical tables within one survey](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-29.png)
