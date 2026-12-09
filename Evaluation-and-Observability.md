# 6. Evaluation and observability

[Home](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Evaluation-and-Observability-KO) · [← Reliability and guardrails](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails) · [Service and operations →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Service-and-Operations)

## Why evaluation and observability are separate

The quality of an AI product isn't explained by final accuracy alone. A run can complete normally and still fail by using the wrong table, year, or unit.

| Difficulty | What it means |
|---|---|
| Uncertainty | Non-determinism: the same question can produce different outputs and decisions |
| Quality | Errors can arise in retrieval, calculation, or generation |
| Operational efficiency | Latency and cost matter alongside accuracy |

| | Evaluation | Observability |
|---|---|---|
| Flow | Golden set → graders → pass/fail and scores | Execution layer → OpenTelemetry → Jaeger |
| Looks at | Correct table ID · numbers · source · task success | Spans · latency · errors · call paths |
| Question it answers | **What went wrong?** | **Where, how, and for how long did it run?** |

They are linked by `run_id` · `case_id` · `trace_id`. **A trace does not grade correctness by itself**; deterministic code does the grading.

> Define success → evaluate per layer → observe execution → compare to baseline → control regressions

![Separating evaluation and observability](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-12.png)

## Five-layer evaluation

The pipeline is split into five layers, each graded against its own expected behavior. Looking only at the final answer never tells you why it failed. This split is exactly what made the diagnosis "the bottleneck is finding the table, not writing the answer" ([Retrieval](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval)) possible.

| Layer | What it checks |
|---|---|
| L1 Metadata | Are table descriptions good enough for search? |
| L2 Retrieval / refusal | Was the right table found? Was a refusal correct? |
| L3 Condition extraction | Were region, year, and items read correctly? |
| L4 Computation | Are growth rates and totals right? |
| L5 Final response | Do evidence and numbers agree? |

| Golden set | Size |
|---|---|
| Five-layer golden set | 595 questions |
| e2e scenarios | 601 |
| RAG golden set | 142 questions |
| Human-written e2e | 120 turns |

![Layered evaluation](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-13.png)

## Adoption rules (fixed before seeing results)

For any tool or model, **adoption itself is not an achievement**. It's adopted only after a before/after on the same golden set. The rules were fixed in advance so criteria couldn't be picked after seeing the results.

| Criterion | Action |
|---|---|
| Guardrail violations (e.g. numeric hallucination) increase | **Reject** (zero hallucinations is the quality target) |
| Critical e2e failure | Fail |
| Paired bootstrap 95% CI lower bound > 0 | **Approve as an improvement** |
| 95% CI contains 0 | Hold; review further |
| Previously passing questions | Checked with pytest regressions |
| Accuracy up but latency or cost over budget | Hold |

- The baseline is **main at experiment time**, run in the same session. An approved candidate becomes the next baseline.
- `python -m evals.compare` (paired bootstrap 95% + pre-registered adoption rules) makes the call.

![Version baselines](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-15.png)

## Grading methods

| Method | Target | Role |
|---|---|---|
| **Code-based grading** | Compares table ID, JSON, numbers, units, and source directly with the gold answer | **Basis for release decisions** |
| Ragas · LLM-as-a-judge | Answer relevancy, faithfulness | Auxiliary only |
| Trace analysis | Tool order, arguments, and multi-turn state along the agent path | Locating failures |

LLM judges are themselves non-deterministic, so release decisions rely on deterministic code grading only.

```mermaid
flowchart LR
    G[Golden set] --> R[Eval runner] --> GR[Per-layer graders] --> RP[Report / CI gate]
```

![Layer-level grading](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-14.png)

## Observability: how one turn becomes a trace

All spans are opened by a single LangChain callback, shared by the service and evaluation. LLM calls made directly inside Phase 1 and 2 don't trigger callbacks, so their step records are restored as child spans of the node that did the same work. That way LLM call counts, tokens, and cost are counted on one basis (`gen_ai.operation.name == "chat"`).

```text
invoke_agent                                   kosis.outcome = answered
├─ understand
│  ├─ execute_tool retrieve_candidates        (prefetch, side thread)
│  └─ execute_tool classify_question ─ chat (decision LLM)
├─ candidates                                 waits for the prefetched result
├─ search
│  └─ execute_tool search_tables ─ rerank2 ─ chat (selector) · gate
├─ statistics
│  └─ execute_tool summarize_stat
│     ├─ judge · plan_rules · plan_fill_llm ─ chat
│     ├─ compute · chart
│     └─ compose_llm ─ chat · verify · render
├─ chart
├─ review ─ execute_tool review_answer
└─ finalize
```

Improvement cycle at trace level: **failed question → failure type → trace root cause → fix → re-evaluate on the same baseline.**

## Final functional test (2026-12-09)

We asked the production server (build `sha-745499f`) 55 human-style turns (44 single-turn + 4 multi-turn conversations, 11 turns), with gold answers fixed from Parquet values and graded by code.

| Measurement | Result |
|---|---|
| Live QA55 (12/9, code-graded) | **49 / 55 passed** |
| Remaining 6 turns | Two-step calculations, ratio denominator, one of two indicators, picking a projection table |

Details and run conditions: [docs/final_eval.md](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/blob/main/docs/final_eval.md) (Korean)
