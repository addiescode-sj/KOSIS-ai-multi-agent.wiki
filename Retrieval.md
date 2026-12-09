# 2. Retrieval module: picking the one right table among near-duplicates

[Home](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval-KO) · [← Problem](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Problem-and-Principles) · [Calculation module →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation)

## The problem: the bottleneck was finding the table, not writing the answer

With the initial architecture, a 90-question end-to-end (e2e) evaluation scored **27.8%**. Feeding the **correct table directly** on the same questions raised it to **95.6%**.

→ Calculation and answer writing were already mostly right; what failed was **finding the table**. So we concentrated improvement effort on retrieval.

## Architecture

Rewrite the question into a search sentence, collect candidates broadly with first-stage retrieval, then narrow down with a trained reranker and an LLM selector.

```mermaid
flowchart LR
    Q([Question]) --> RW["Rewrite for search<br/>LLM · 'last year' · follow-ups"]
    subgraph S1["Stage 1 (trained embedding)"]
        P["parse · condition<br/>year and region"] --> D["dense embedding + BM25"] --> F["fuse (RRF)<br/>50 candidates"]
    end
    subgraph S2["Rerank and select"]
        R1["rerank1<br/>trained reranker"] --> R2["rerank2<br/>LLM selector · top 20"] --> G{gate}
    end
    RW --> P
    F --> R1
    G -->|found| T(["Table to answer from<br/>1 table, or 2–3 read together"])
    G -->|refuse| X(["Refusal + reason"])
    X -.no fitting table: rewrite and retry once.-> RW
```

| Method | Why |
|---|---|
| Dense + BM25 hybrid | Catches both everyday paraphrases (dense) and distinctive table-name terms (BM25) |
| Condition-aware ranking | Adjusts scores by whether a table actually covers the question's year, region, and cycle |
| Trained embedding and reranker | Off-the-shelf models could not separate similar tables within one survey (below) |
| LLM selector + gate | Ranking alone cannot say "no table fits"; the selector reads the real candidates and judges answerability |

**Result: Hit@5 50.6% → 94.4%, Hit@1 86.5%** (595-question retrieval golden set).

![Retrieval architecture](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-06.png)

## Building and normalizing search metadata

Instead of indexing 600 million source rows, we turned **each table into one search document** and standardized it with rule-based dictionaries. Actual values stay in Parquet for the calculation step.

| Step | What we did | Result |
|---|---|---|
| 01 Merge metadata | Completed 8 required fields for 2,364 tables | — |
| 02 Separate roles and items | Split the measured subject from the breakdown axes in 2,071 tables | "What is counted" field fill rate 87.6% → 94.4% |
| 03 Rule-based normalization | Kept the original, mapped to standard dictionaries | Category labels from actual values 86,417 → 421,673 |
| 04 Chunk huge tables | Split a 47.22M-row table into 5,158 regions | Top-1 hit for regional queries on huge tables 0% → 100% |

![Search metadata](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-27.png)

## Contrastive learning: pull the right table close, push look-alikes away

**Problem.** Many tables in one survey have nearly the same name. Before training, look-alike tables sat closer to the question than the correct one.

**Method.** The key ingredient is **hard negatives**.

```mermaid
flowchart LR
    DB[("2,364 tables")] --> DOC["Table document<br/>name · survey · period · items · regions"] --> HN["4 hard negatives per question<br/>2 from the same menu group<br/>1 same name, other year or unit<br/>1 the model confused"]
    DB --> P1["Synthetic questions P1<br/>6,780"]
    DB --> P2["LLM questions P2<br/>10,678"]
    HN --> CL["Contrastive learning"]
    P1 --> CL
    P2 --> CL
    CL --> E["Embedding A1-e3"] --> M["Re-mine candidates"] --> RR["Reranker RR-A1-e3"]
```

Decisions and reasons:

- **Twin tables that a question cannot distinguish (differing only in spacing or region level) were excluded from negatives.** Teaching the model that an equally valid table is "wrong" makes it memorize differences it has no evidence for.
- **The embedding was trained first, then the reranker was retrained on candidates mined by that embedding**, so the reranker's training distribution matches what it actually sees in production.

**Results.**

| Model | Hit@1 before → after |
|---|---|
| Embedding (bge-m3 → A1-e3) | **.349 → .818** |
| Reranker (bge-reranker-v2-m3 → RR-A1-e3) | **.496 → .761** |

![Contrastive learning results](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-07.png)

Vector space before and after training. ★ question, green = correct table, orange = similar tables from the same survey. After training, the correct table is the closest.

![Vector space before and after](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-34.png)

Plotting all 2,364 tables colored by survey, clusters per survey become sharper after training.

![Whole-catalog vector space](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-35.png)

Same question, different results (embedding-only ranking). Even for a question that shares no words with the table name, like "how much will the working-age population shrink?", the correct table (population projections) rises to rank 1 after training.

![Same question, different results](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-36.png)

## Connecting to the agent: candidate retrieval and selection are separate tools

Retrieval is not one monolithic call but two tools, so the **fast candidate search runs early and the slow LLM selection runs only when needed**.

| Step | Tool | What it does |
|---|---|---|
| candidates | `retrieve_candidates` | parse → fuse → rerank1 (no LLM). **Prefetched** from the raw question while the understanding LLM is still thinking |
| plan | `plan_tables` | Looks at the top 5 tables and decides: one table, several tables, or split the question |
| search | `search_tables` | rerank2 → gate on the stored candidates. On a `no_item` refusal, rewrite the question once and search again |

- New questions are searched with the **user's original wording**. When the LLM paraphrased, it sometimes dragged retrieval to a different table.
- The same question costs one search call: the candidates node reuses the prefetched result.

![Splitting candidate retrieval and selection](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-30.png)

More on Phase 2: [KOSIS-ai-RAG wiki](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki)
