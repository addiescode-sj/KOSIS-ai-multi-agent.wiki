# 7. Service and operations

[Home](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Service-and-Operations-KO) · [← Evaluation and observability](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Evaluation-and-Observability) · [How the team worked →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Team-Process)

![Service screen](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-02.png)

## Graph-based AI pipeline, API, and client

```mermaid
flowchart TB
    FE["Frontend (Next.js)<br/>question · result cards"] <--> API["FastAPI + SSE<br/>requests · step events"]
    API <--> AG["AI pipeline (LangGraph)<br/>search → compute → chart → review"]
    AG <--> GPU["GPU model APIs<br/>LLM · embedder · reranker"]
    AG <--> DB[("PostgreSQL<br/>conversation state · logs")]
```

| Decision | Why |
|---|---|
| **Fix** Pydantic tool schemas and shared API schemas first | Model, backend, and frontend develop in parallel |
| Stream reasoning-step events over FastAPI **SSE** (finding table → computing → writing) | Answers can take tens of seconds; show users what they are waiting for |
| Conversation state in LangGraph state + checkpointer (PostgreSQL) | Follow-ups like "what about last year?" continue the conversation |
| Embedding, reranker, and LLMs **behind HTTP APIs on a GPU server** | Keep the backend light and swap models independently |

![API and client](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-11.png)

## Production logs driven by user behavior

Users rarely leave explicit feedback. So we log the **signals their behavior leaves behind** and detect session quality from the flow of the conversation.

### ① Four behavioral metrics — passing tests doesn't tell you whether users trust the answers

| Lens | Metric | Meaning |
|---|---|---|
| Trust | Source click rate | How many users check the evidence |
| Usefulness | Answer copy rate | Whether users actually take the answer (answers without numbers count in the denominator) |
| Abandonment | Stream abandonment | Whether users leave before the answer finishes |
| Error handling | Retry rate | Uses the real server value of `retry_of` to tell retries after errors from retries after success |

Log quality is a metric too: events rejected by validation are counted by reason on the admin screen.

### ② Automatic multi-turn session quality detection (offline)

- **Four signals:** repeating the same question (within 10 minutes, including other conversations) · refining re-asks · negative reactions · leaving after a refusal
- **Detection:** rules (sentence similarity, correction vocabulary) + LLM judgment on turn pairs → session bad / suspect / ok
- **Storage:** one row per turn × source (rule · llm) in `turn_quality`, codes only — no raw text, no judgment reasons
- **Measurement:** the labeling rubric was fixed before the detection code; gold labels were assigned by people without seeing detector output
- **Not in the serving path.** Stored logs are judged offline, and bad sessions are handed over as failure cases for the next improvement round

| Metric | Rules only → rules + LLM |
|---|---|
| Bad-session recall | **0.69 → 0.96** (precision kept at 1.00, zero false positives) |
| Negative-reaction recall | **0.33 → 0.92** |

206 production turn pairs / 121 conversations, excluding abandonment.

![Production log design](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-19.png)

## Log ingestion pipeline

Question, steps, answer, and feedback are tied together by **one `request_id`**, so you can see immediately which step went wrong.

```mermaid
flowchart LR
    U[User question] --> B["Backend<br/>records steps per turn"] --> C["Collector<br/>masks personal data"] --> P[("PostgreSQL<br/>log tables")] --> A["Admin screens<br/>question detail · feedback"]
```

| Table | One row | Contents |
|---|---|---|
| `request_logs` | One question | Outcome · refusal reason · chosen table · latency · the answer, values, and units the user saw |
| `request_spans` | One step | Order · time · status · decision reason |
| `feedback` | One answer | Latest thumbs up / down and reason |
| `ui_events` | One UI action | Source click · copy · mid-stream abandonment |
| `turn_quality` | One turn | Offline session-quality detection result |

- p50 · p95 latency, LLM call count, per-model tokens and cost, and retry rate are recorded automatically for every request.
- Raw text is stored masked in only 6 columns, and **only the raw text is deleted after 90 days**. Evaluation requests never store raw text.

![Log ingestion pipeline](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-20.png)

## Database: PostgreSQL

18 tables · Alembic migrations · joined by `request_id` (= trace id).

| Group | Tables |
|---|---|
| Conversations and members | users · conversations · messages · chat_sessions · feedback, … |
| Logs | request_logs · request_spans · ui_events · turn_quality, … |
| Aggregates, index, evaluation | daily usage · vector_collection · vector_item (pgvector) · eval_runs |

**What the database enforces**

- `outcome` accepts only fixed values (CHECK), refusals require a reason code, and evaluation requests can't store raw text. These are DB constraints rather than app code, so they hold no matter which path writes the row.
- Conversation IDs are **deliberately not foreign keys**: when a member deletes a conversation, operational logs must still survive until their retention period ends.

![Database design](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-21.png)

## Infrastructure

```mermaid
flowchart LR
    subgraph AWS["AWS Cloud"]
        subgraph CPU["2 CPU servers (EC2) · k3s"]
            FE[Frontend<br/>Next.js]
            BE[Backend<br/>FastAPI · LangGraph]
            AD[Admin<br/>/admin]
            PG[(PostgreSQL<br/>pgvector)]
        end
        subgraph GPU["GPU server (EC2 · L40S) · Docker"]
            L1[LLM vLLM<br/>Qwen 27B INT4<br/>decisions · selection · calc check]
            L2[Light LLM vLLM<br/>Qwen3-8B<br/>answer sentence · key figures]
            EM[Embedder<br/>fine-tuned bge-m3]
            RR[First reranker<br/>fine-tuned bge-reranker-v2-m3]
        end
    end
    BE -- internal HTTP --> GPU
    CI["GitHub Actions → GHCR<br/>deploy: DB backup → migrate → swap, roll back on failure"] --> CPU
    MON["Grafana · Alloy · Prometheus · Jaeger"] -.- CPU
```

| Decision | Why |
|---|---|
| Fine-tuned weights are **mounted read-only, separate from images** | Changing a model doesn't require rebuilding images |
| Several inference services share one GPU with **fixed memory (KV cache) allocation** | Services can't starve each other, and cost stays at one GPU |
| Deploy script: **DB backup → migration → swap, roll back on failure** | Even deployments with schema changes can be reverted |

![Infrastructure](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-22.png)

## Admin screens

Operations home · metrics dashboard · question review · log analysis · thumbs-down inbox. For each question you see the outcome, failing step, chosen table, and feedback on one screen; thumbs-down answers are tracked with a status and a Linear issue number.

![Operations home and metrics dashboard](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-42.png)

![Question review and log analysis](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-43.png)

![Thumbs-down inbox](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides-en/slide-44.png)
