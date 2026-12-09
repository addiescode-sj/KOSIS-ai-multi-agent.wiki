# 4. Agent architecture

[Home](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Agent-Architecture-KO) · [← Calculation](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation) · [Reliability and guardrails →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails)

## In one line

**One LangGraph graph.** At each step the LLM picks the next action, and a conditional edge routes on that value. The retrieval and calculation modules are not rewritten; they are **wrapped as tools**. Every retry is capped at one, repeating the same search is forbidden, and other **loop-termination conditions live in code**, so the agent can't loop forever.

![Agent architecture](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-09.png)

## The graph

```mermaid
flowchart LR
    Q([User question]) --> U
    subgraph S1["① Understand (LLM decision)"]
        U{"understand<br/>choose next action"} --> RW["rewrite<br/>merge clarification answer"]
    end
    subgraph S2["② Find the table = retrieval module"]
        QR["queries<br/>rewrite for search"] --> CA["candidates<br/>stage-1 search · reranker"] --> PL{"plan<br/>one table or several?"} --> SE["search<br/>LLM selector + gate"]
    end
    subgraph S3["③ Compute = calculation module"]
        ST["statistics<br/>one table / tables read together<br/>rewrite in table terms"]
        MU["multi<br/>per sub-question"]
    end
    subgraph S4["④ Finish"]
        CH[chart] --> RV["review<br/>check source, numbers, chart"] --> FI(["finalize<br/>answer · refuse · ask back"])
    end
    U -->|search| QR
    RW --> QR
    U -.greeting · clarify · reuse previous table.-> FI
    SE -->|answerable| ST
    PL -->|decompose| MU
    SE -.no fitting table → search again once.-> RW
    ST -.follow-up turn, previous table lacks condition.-> CA
    ST -->|answered| CH
    MU --> CH
```

| Node | Tool | LLM |
|---|---|---|
| understand | `classify_question` | Qwen 27B: picks template · clarify · rewrite · search; interprets follow-ups |
| rewrite | `rewrite_question` | Qwen 27B: rewrite + sufficiency check (one more try if insufficient) |
| candidates | `retrieve_candidates` | None (embedding · cross-encoder) |
| plan | `plan_tables` | Qwen 27B: single · multi_table · decompose |
| search | `search_tables` | rerank2 LLM selector |
| statistics | `summarize_stat` | Inside the calculation module: plan · check · answer sentence (numbers by pandas) |
| multi | `combine_values` | None (code combines numbers from two sub-answers on different tables) |
| chart | `make_chart` | None (only on turns that ask for a chart) |
| review | `review_answer` | None (code adds the source line if missing) |
| finalize | — | None (outcome: answered · refused · clarify · failed) |

### Design decisions

| Decision | Why |
|---|---|
| **Step-wise decisions**, no supervisor | Narrowing the actions available at each step makes decisions predictable and gradable per step. A free-form supervisor loop risked repeating the same search or never finishing |
| **Every step is a tool**, including decision steps | Tool spans are the evidence for agent-layer grading. Steps are never hidden outside tools to dodge penalties |
| Tool grading in three classes: **required · optional · result** | Tools that only gather information (`classify_question`, `retrieve_candidates`, `search_tables`, …) are never penalized for extra calls. Tools that emit numbers, sentences, or charts to the user (`summarize_stat`, `make_chart`, `combine_values`) count as `extra_call` when the gold answer doesn't call them — computing or charting on a turn that should refuse is the real risk |
| LLM output is **one JSON line + Pydantic validation** | Tool-calling support on the lightweight server was unconfirmed, and one commercial model rejected the parameter. On bad format or outage, the decision is dropped and the rule path takes over |
| Phase 1 and 2 graphs are **detached from the parent checkpointer** | Conversation state (`thread_id`) holds only agent state; module internals are not persisted |

## Multi-turn and multi-query: routing before search

![Multi-turn and multi-query](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-17.png)

### Multi-turn (understand)

The question plus the previous exchange determine this turn's action and how to read a follow-up.

- Demonstratives and carried-over conditions ("what about 2020?") → reuse the previous table
- Only the indicator changed, or a province not in the previous table → search again with a completed sentence
- "there" and "last year" become a province and an absolute year in the understanding step (relative years are computed by code)
- **The LLM reads first; code filters out conditions not present in the original text** (`verify_reading`). The earlier rule-first design only sent undecided turns to the LLM, and many turns were misread
- Ask back only when the indicator is unknown, then decide again with the next turn's answer

**Result: conversation success .340 → .915** (multi-turn scenarios).

```mermaid
sequenceDiagram
    actor U as User
    participant A as Agent
    participant L as LLM (decision)
    participant S as Find table
    participant C as Compute
    U->>A: "Tell me that"
    A->>L: understand
    L-->>A: clarify (missing: indicator)
    A-->>U: "Which statistic are you looking for?"
    U->>A: "Births in Seoul"
    A->>L: rewrite(original + answer)
    L-->>A: "Births in Seoul" · sufficient
    A->>S: search
    S-->>A: table picked
    A->>C: table + question
    C-->>A: numbers · sentence · chart
    A-->>U: answer + source + chart
```

### Multi-query (plan)

The understanding step does not decide how many tables are needed. Instead, plan looks at the **top 5 candidate tables actually retrieved**. Splitting from the question alone would sometimes split a question whose two indicators already live in one table.

| Decision | Handling |
|---|---|
| single | Answer from one table |
| multi_table | Compute across 2–3 different candidate tables with the calculation module's multi-table mode |
| decompose | Split into sub-questions answered separately (search + compute each). Sub-questions run as parallel workers via LangGraph `Send`; `combine_values` merges results when needed |

Result: offline tests pass. For real-model measurement, see [Limitations](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Roadmap).

## Query rewriting: separately for search and calculation

The question is received once, then rewritten **into the sentence each consumer needs**. Search needs words that find tables; calculation needs the item names inside the chosen table.

| | Rewrite for search (candidates) | Rewrite for calculation (statistics) |
|---|---|---|
| Goal | Turn a new question, follow-up, or clarification answer into one search sentence | Rewrite in the chosen table's item names so rules can read it directly |
| Input | User question + conversation | **The agent's interpreted question**, not the search sentence |
| Time | "last year" → year relative to today; "there" → previous region | Today's date is given so relative times become absolute years |
| Safety | Code checks only log; only malformed sentences are dropped in favor of the original. If no table fits, rewrite and retry once | Used **only if rules read it and no original condition is lost**; otherwise compute from the original question |
| Example | "how many people were in this country in 1950" → "1950 Korea population" | same → "What was Korea's total population in 1950?" |

The calculation rewrite came out of the [improvement loop's](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation#when-we-stopped) conclusion that the remaining failures were natural-language interpretation problems. Rather than adding more rules, we chose to turn the question into a sentence the rules can read.

![Query rewriting](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-18.png)

## Model placement

| Role | Model |
|---|---|
| Decisions (understand · rewrite · plan) · second-stage selection · calculation check | Qwen 27B INT4 (vLLM, thinking off) |
| Answer sentence · picking key figures | Qwen3-8B (vLLM) |
| Embedder · first reranker | Fine-tuned bge-m3 · fine-tuned bge-reranker-v2-m3 |

Span, tool, and LLM map per step: [docs/pipeline-tracing-map.md](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/blob/main/docs/pipeline-tracing-map.md) (Korean)
