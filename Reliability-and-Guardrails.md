# 5. Reliability and guardrails

[Home](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails-KO) · [← Agent architecture](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Agent-Architecture) · [Evaluation and observability →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Evaluation-and-Observability)

## Mechanisms for trust

For users to trust an answer, the service has to show honestly **whether the statistics tables can answer it or not**.

| Mechanism | Behavior |
|---|---|
| Number matching | If a number in the answer differs from the computed value, rewrite; if it keeps failing, use a fixed sentence |
| Guaranteed source line | If the LLM output lacks `KOSIS / survey / table name`, schema validation rejects it and code fills it in. Table IDs are preserved across all tool calls |
| Refusal reasons | Distinguishes missing period, missing item, unsupported calculation, and out of scope |
| Asking back | Only for questions so vague that it's unclear what is being counted |
| Calculation check | An LLM checker reviews whether the calculation fits the question and triggers a re-plan if not |

![Mechanisms for trust](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-10.png)

## Balancing wrong answers and false refusals

### Problem

Tightening the guardrails caused **over-refusal**: 40 of 60 answerable questions were refused.

The calculation module is mostly rule-based, so loosening its pass conditions increased wrong answers, and tightening them increased false refusals. Optimizing one metric alone broke the other.

### Method

- **Spread the "unanswerable" decision across stages.** The understanding step filters only clearly unanswerable questions (it does not guess whether a table exists — retrieval refuses that). At the retrieval step, the second reranker and the agent judge answerability again **after seeing the actual retrieved candidates**. Refusal moved from "based on the question" to "based on the evidence".
- For the calculation module, we iterated with [loop engineering](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation#an-improvement-loop-that-finds-and-fixes-gaps-in-the-rules) until the final output was settled, to find the balance point between wrong answers and false refusals. Attacker → evaluator → defender, repeated.

### Results

| Metric | Before → after |
|---|---|
| False refusals | **40 → 1** |
| "No answer" decision F1 | **.474 → .882** |
| Unsupported numbers | **0 / 173 turns** |

![Guardrail tuning](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-16.png)

## How numeric hallucination is counted

"The LLM wrote the calculation plan" is not an error; an LLM filling in a plan the rules couldn't build is a normal path. The risk is **the LLM writing numbers itself**.

- The only path where an LLM writes numbers is the fallback when planning fails. Such answers are marked `numbers_origin="model"`.
- In those answers, any number found **in none of the following** is an `llm_number_hallucination` error:
  - values of the answered table (Parquet, rounding allowed)
  - table labels (numbers inside period, item, or category names, e.g. "1st generation")
  - numbers in the conversation's questions, years in the sentence
- Ratios and differences the LLM computed itself are not in any cell, so they are caught too. For example, "306181 − 299659 = 6802" (the real difference is 6522) surfaced an LLM arithmetic error this way.
- This metric is a **guardrail** in before/after comparisons: if hallucinations increase, the change is rejected even if accuracy rises ([Evaluation and observability](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Evaluation-and-Observability)).
