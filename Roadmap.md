# 9. Limitations and next steps

[Home](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Roadmap-KO) · [← How the team worked](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Team-Process)

## What is still weak, and what comes next

| Area | Now | Next |
|---|---|---|
| Agent | No loop that looks at tool results and re-chooses the next action | Block unverified numbers · ask back after checking the table |
| Multi-table questions | Calculations linking 2–3 tables are still weak | Expand linked calculations that write formulas over named values |
| User reactions | Complaint-turn detection is offline analysis only | Real-time complaint detection |
| Evaluation scale | 173 real-model turns · 120 e2e turns; multi-turn not measured | Validate with real usage logs |
| Operations | CI/CD and monitoring done | Load testing |

![Limitations and next steps](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-23.png)

## Failure types left after the final test

The 6 turns that failed the 12/9 live QA55 and the open issues from production QA point the same way: **question understanding is the weakest part**.

| Type | Example |
|---|---|
| Two-step calculations | Subtract two indicators, then rank → refused with "could not decide how to compute" |
| Ratio denominator | Flipped numerator and denominator in "divorces relative to marriages" |
| One of two indicators | Answered a different item in place of the second indicator |
| Projection table for "now" | Picked a population projection table for a current-value question |
| Carrying an indicator across turns | Failed to carry over the indicator from two turns earlier |

In production logs (11/25–12/8), the largest failure type was also **table not found (12.4%)**. Details: [docs/final_eval.md](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/blob/main/docs/final_eval.md) (Korean)

## Caveats in interpreting measurements

- The last full layered evaluation ran on 11/18, so its code differs from the 12/9 build.
- Production QA questions were chosen by the team, deliberately skewed toward hard types from round 7 on. Those ratios are not accuracy.
- Code grading looks only at numbers and outcomes; issues of meaning, notation, or correcting a false premise can still pass.
