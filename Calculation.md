# 3. Calculation module: the LLM plans, code computes

[Home](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation-KO) · [← Retrieval](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval) · [Agent architecture →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Agent-Architecture)

## Principle

**A number produced by an LLM is a bug.** In the calculation module, rules plan first; the LLM only rewrites, fills gaps, and checks. Numbers are always computed by code (pandas) from the source table.

## Architecture

```mermaid
flowchart LR
    IN([Question + table]) --> J{"judge<br/>answerable?"}
    J -->|out of scope · no such period| NO([Guidance message])
    subgraph PLAN["Planning"]
        RW["Rewrite in table terms<br/>LLM · 'last year' → absolute year"] --> R1["① Rules"] --> R2["② LLM fills gaps only"] --> R3["③ LLM writes the whole plan"]
    end
    J --> RW
    R3 --> C["compute<br/>code reads values and calculates"]
    C -->|refuse| NO
    subgraph CHECK["Calculation check"]
        CK{"LLM checker<br/>does the calculation fit the question?"} -->|wrong| RP["LLM re-plans<br/>once → check again"]
    end
    C --> CK
    subgraph ANS["Answer"]
        K["Pick key figures<br/>light LLM"] --> S["Answer sentence<br/>light LLM"] --> V{"verify<br/>number match"}
        V -->|keeps failing| TP["template<br/>fixed sentence"]
        CH["chart"]
    end
    CK --> K
    V --> OUT([render<br/>answer · chart · source])
    TP --> OUT
```

![Calculation module architecture](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-08.png)

| Decision | Why |
|---|---|
| Order: **rules → LLM fills gaps → LLM writes the plan** | Rule plans are deterministic and easy to verify. The LLM only covers what rules can't, which cuts cost and room for hallucination. "Rules couldn't plan, handed to the LLM" is logged as a normal path, not an error |
| LLM plans **contain no numbers** | A plan only says which cells to pick and what to compute. Code does the computing |
| The answer sentence inserts numbers **only through `{f<n>}` placeholders** | Structurally prevents the writing LLM from miscopying a number. `verify` re-checks, and repeated failures fall back to a fixed sentence |
| Added a **calculation checker** | A correct calculation of the wrong thing (e.g. a ratio read as "times") is still a wrong answer. The LLM checker reviews it and triggers at most one re-plan |
| The only path where an LLM writes numbers (fallback when planning fails) is **logged and checked** | Marked `numbers_origin="model"`; any number found in neither the table, its labels, nor the question is flagged as `llm_number_hallucination` ([Guardrails](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails)) |

## An improvement loop that finds and fixes gaps in the rules

### Why a loop

- Early on, people analyzed failures and added rules. That passed **86 of 90** questions in the initial golden set.
- But handling natural language with rules means the rule set keeps growing with the data. **On new data, performance dropped again**, and manual analysis didn't scale.
- So we automated **find weaknesses → summarize causes → fix code** as a loop run by three agents.

```mermaid
flowchart LR
    E["Evaluator<br/>grades · summarizes failure causes"]
    A["Attacker<br/>generates questions of weak types"]
    D["Defender<br/>edits calculation code"]
    E -->|① weak types| A
    A -->|② new questions| E
    E -->|③ failure-cause summary only| D
    D -->|④ updated code| E
```

- **The defender never sees the question text**, to avoid overfitting to the evaluation items. It only receives the evaluator's summary of failure causes.
- Keep or roll back is decided by a script from re-measured scores. At first, a drop of a single question triggered a rollback and good fixes were thrown away, so we switched to a **drop allowance (≤ 2 questions and ≤ 1/5 of the questions gained)** and prioritized the questions that dropped.

### Results (out of 100)

| Evaluation | Start | After 20 rounds |
|---|---|---|
| dev 400 (used to judge the loop) | 15 | **57** |
| holdout 200 (outside the loop) | 12 | **56** |
| Attack questions from earlier rounds | — | 33–38 |

The held-out set rose by the same amount as dev — evidence that the loop wasn't just fitting the questions it was judged on.

### When we stopped

- 29 rounds in total. Rounds 1–20: 16 kept, 4 rolled back. **After round 21, no change was kept.**
- Most remaining failures turned out to be **natural-language interpretation problems** that rules handle poorly, so we stopped. That finding led to the agent's [rewrite for calculation](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Agent-Architecture#query-rewriting-separately-for-search-and-calculation).

![Calculation module improvement loop](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-32.png)

## Connecting to the agent: if the table doesn't fit, try the next one

When the agent calls the calculation module (`summarize_stat` tool), it passes the question, the table, and the conditions the retrieval step parsed (period, region, category).

- If there are tables to read together, it **tries them together first**, then falls back to the first table alone.
- A **"calculation not possible"** refusal won't change with another table, so the user is told right away.
- A "table doesn't fit" refusal (missing period or item) can retry the next candidate table once. However, replay measurements showed **cases that answered from the wrong table**, so this retry sits behind a switch (`ALT_TABLE_BUDGET`) and is off by default — following the product principle that a wrong answer is worse than a refusal.

![If the table doesn't fit, try the next one](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-38.png)

More on Phase 1: [KOSIS-ai-nlp-summary](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary)
