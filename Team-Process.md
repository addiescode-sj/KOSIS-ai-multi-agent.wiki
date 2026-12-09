# 8. How the team worked

[Home](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Team-Process-KO) · [← Service and operations](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Service-and-Operations) · [Limitations and next steps →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Roadmap)

## One sprint

```mermaid
flowchart LR
    A[Evaluation · traces] --> B[Identify risks] --> C[Reprioritize] --> D[Propose · approve] --> E[Before/after check] --> A
```

- **Linear milestones were organized around product risks** (retrieval bottleneck, numeric hallucination, false refusal), not features. Shipping every feature isn't done if the risks are unchanged.
- Change proposals were **written up first with expected effect, cost, and risk**, reviewed by the team, then run in the evaluation harness.
- Priority changes were agreed by sharing controlled-experiment results and expected before/after effects.
- Tool and API schemas were defined first so model, backend, and frontend work didn't block each other.

## An AI-native development harness

| Area | How |
|---|---|
| Development | We chose the AI tools for the work (Claude Code, Codex, Cursor, MCP) and defined the workflow. A dedicated harness built from Claude Code skills and hooks plus `CLAUDE.md` and `AGENTS.md` means **anyone who picks up a task follows the same instructions** |
| Plan → result docs | Every task follows the same format: propose **at least three options (A/B/C)**, each with expected performance gain, practical benefit, and cost and risk; record the chosen goal in `plans/<ID>.md` and the outcome in `docs/current-state.md` |
| Enforcement | A `plan-gate` hook **blocks code edits without an approved plan**. Editing `TASK.md` syncs the Linear issue |
| Product quality checks | Passing tests isn't the end. We check that real screens meet web standards and accessibility, responsive behavior per breakpoint, and performance budgets such as first-load JS size (Playwright E2E, axe-core) |

Every deliverable is **"what changed, from X to Y"**. There's no passing score for the course, so each decision is recorded as before/after numbers on the same evaluation set.

![How the team worked](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-39.png)

## Planning artifacts

| Item | Content |
|---|---|
| Problem | When a user asks in natural language, combine AI reasoning with RAG retrieval to find the right table among 2,364 and answer from it |
| Product principle | In statistics, a plausible wrong answer is more dangerous than no answer → **if there is no evidence, stop and ask back** |
| Artifacts | pm-skills for product discovery, business model canvas, North Star metric, PRD, user stories; manyfast for the feature spec, 30 pages of wireframes, and policies; IDs linked to code planning docs |
| Risk definition | Defined per-answer risks as three error types (retrieval error, numeric hallucination, false refusal) and derived guardrails and acceptance criteria from them |

![Planning artifacts](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-40.png)

## Design system

```mermaid
flowchart LR
    W["Wireframes<br/>manyfast, 30 pages"] --> P["pen.dev prototype<br/>25 user states + 3 admin screens"] --> T["Design token mapping<br/>colors · type → shadcn variables"] --> C["Components<br/>standards-compliant, accessible React"]
```

- Color, type, spacing, shadow, and radius are fixed as tokens; `frontend/DESIGN.md` set the working guidelines before components were built.
- Screens use semantic tokens only, and a script checks contrast and banned color classes.
- Typeface D2Coding; primary color brand-600 `#2257e8`.

![Design system](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-41.png)
