# 7. 서비스와 운영

[홈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Service-and-Operations) · [← 평가와 관측](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Evaluation-and-Observability-KO) · [팀이 일한 방식 →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Team-Process-KO)

![서비스 화면](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-02.png)

## 그래프 노드 기반 AI 파이프라인과 API · 클라이언트

```mermaid
flowchart TB
    FE["프론트 (Next.js)<br/>질문 · 결과 카드"] <--> API["FastAPI + SSE<br/>요청 · 단계 이벤트"]
    API <--> AG["AI 파이프라인 (LangGraph)<br/>검색 → 계산 → 차트 → 검수"]
    AG <--> GPU["GPU 모델 API<br/>LLM · 임베더 · 리랭커"]
    AG <--> DB[("PostgreSQL<br/>대화 상태 · 로그")]
```

| 결정 | 이유 |
|---|---|
| Pydantic 툴 스키마와 공통 API 스키마를 **먼저 고정** | 모델 · 백엔드 · 프론트를 병렬로 개발 |
| FastAPI **SSE**로 추론 단계 이벤트(표 찾는 중 → 계산 중 → 작성 중)를 바로 표시 | 답이 수십 초 걸릴 수 있어, 사용자가 무엇을 기다리는지 보여 준다 |
| 대화 상태는 LangGraph state + checkpointer(PostgreSQL)로 저장 | "그럼 작년은?" 같은 후속 질문에 이어 답한다 |
| 임베딩 · 리랭커 · LLM은 **GPU 서버의 HTTP API로 분리** | 백엔드는 가볍게 유지하고, 모델은 따로 교체한다 |

![API · 클라이언트 구축](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-11.png)

## 사용자 피드백 기반 운영 로그 설계

사용자는 피드백을 잘 남기지 않는다. 그래서 **암묵적인 행동으로 남는 신호**를 로그로 적재하고, 대화 흐름에서 세션 품질을 탐지하도록 설계했다.

### ① 행동 지표 4종 — 테스트를 통과해도 사용자가 믿고 쓰는지는 따로 본다

| 관점 | 지표 | 의미 |
|---|---|---|
| 신뢰 | 출처 클릭률 | 근거를 확인하려는 사용자가 얼마나 되는지 |
| 유용성 | 답변 복사율 | 답을 실제로 가져다 쓰는지 (숫자 없는 답도 분모에 포함) |
| 이탈 | 스트림 이탈 | 답을 다 받기 전에 떠났는지 |
| 예외 처리 | 재시도율 | `retry_of` 실제 서버값으로 오류 후 / 정상 후 재시도를 구분 |

로그 품질도 지표다. 검사에서 탈락한 이벤트를 사유별로 세어 운영자 화면에 보여 준다.

### ② 멀티턴 세션 품질 자동 탐지 (오프라인)

- **신호 4종:** 같은 질문 반복(10분 내 다른 대화 포함) · 구체화 재질문 · 부정 반응 · 거절 후 이탈
- **탐지:** 규칙(문장 유사도 · 정정 어휘) + LLM 턴 쌍 판정 → 세션 bad / suspect / ok
- **적재:** `turn_quality` 테이블에 턴 × 출처(rule · llm) 1행. 코드값만 저장하고 원문 · 판정 이유는 저장하지 않는다
- **측정:** 라벨 기준표를 탐지 코드보다 먼저 고정하고, 정답 라벨은 탐지 결과를 보지 않고 사람이 직접 달았다
- **운영 경로에는 넣지 않았다.** 적재된 로그를 오프라인으로 판정해 bad 세션을 다음 고도화의 실패 사례로 넘긴다

| 지표 | 규칙만 → 규칙 + LLM |
|---|---|
| 나쁜 세션 재현율 | **0.69 → 0.96** (정밀도 1.00 유지, 오탐 0) |
| 부정 반응 재현율 | **0.33 → 0.92** |

운영 대화 206 턴 쌍 / 121 대화, 이탈 제외 기준.

![운영 로그 설계](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-19.png)

## 로그 적재 파이프라인

질문 · 단계 · 답 · 피드백을 **`request_id` 하나로** 이어, 어느 단계에서 틀렸는지 바로 보이게 했다.

```mermaid
flowchart LR
    U[사용자 질문] --> B["백엔드<br/>턴마다 단계 기록"] --> C["수집기<br/>개인정보 가림"] --> P[("PostgreSQL<br/>로그 테이블")] --> A["운영자 화면<br/>질문 상세 · 피드백"]
```

| 테이블 | 한 행 | 담는 것 |
|---|---|---|
| `request_logs` | 질문 1건 | 결과 · 거절 사유 · 고른 표 · 지연 · 사용자가 본 답과 값 · 단위 |
| `request_spans` | 단계 1개 | 순서 · 시간 · 상태 · 판단 이유 |
| `feedback` | 답 1개 | 마지막 좋아요 / 싫어요와 이유 |
| `ui_events` | 화면 동작 1개 | 출처 클릭 · 답 복사 · 중간 이탈 |
| `turn_quality` | 턴 1개 | 세션 품질 오프라인 탐지 결과 |

- 지연 p50 · p95, LLM 호출 수, 모델별 토큰 · 비용, 재시도율을 요청마다 자동 기록한다.
- 원문은 6개 열에만 가려서 저장하고, **90일 뒤 원문만 삭제**한다. 평가 요청은 원문을 저장하지 않는다.

![로그 적재 파이프라인](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-20.png)

## DB 설계: PostgreSQL

18개 테이블 · Alembic 마이그레이션 · `request_id`(= trace id)로 연결.

| 묶음 | 테이블 |
|---|---|
| 대화 · 회원 | users · conversations · messages · chat_sessions · feedback 등 |
| 로그 | request_logs · request_spans · ui_events · turn_quality 등 |
| 집계 · 색인 · 평가 | 일별 사용량 · vector_collection · vector_item(pgvector) · eval_runs |

**DB가 막는 것**

- `outcome`은 정해진 값만(CHECK), 거절에는 사유 코드 필수, 평가 요청 원문 저장 금지. 앱 코드가 아니라 DB 제약으로 걸어 어느 경로로 들어와도 지켜지게 했다.
- 대화 ID는 **일부러 외래 키로 걸지 않았다.** 회원이 대화를 지워도 운영 로그는 보관 기간까지 남아야 하기 때문이다.

![DB 설계](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-21.png)

## 인프라

```mermaid
flowchart LR
    subgraph AWS["AWS Cloud"]
        subgraph CPU["CPU 서버 2대 (EC2) · k3s"]
            FE[프론트엔드<br/>Next.js]
            BE[백엔드<br/>FastAPI · LangGraph]
            AD[운영자 화면<br/>/admin]
            PG[(PostgreSQL<br/>pgvector)]
        end
        subgraph GPU["GPU 서버 (EC2 · L40S) · Docker"]
            L1[LLM vLLM<br/>Qwen 27B INT4<br/>판단 · 2차 선택 · 계산 검사]
            L2[경량 LLM vLLM<br/>Qwen3-8B<br/>답 문장 · 핵심 수치]
            EM[임베더<br/>미세조정 bge-m3]
            RR[1차 리랭커<br/>미세조정 bge-reranker-v2-m3]
        end
    end
    BE -- 내부 HTTP --> GPU
    CI["GitHub Actions → GHCR<br/>배포: DB 백업 → 마이그레이션 → 교체, 실패 시 되돌림"] --> CPU
    MON["Grafana · Alloy · Prometheus · Jaeger"] -.- CPU
```

| 결정 | 이유 |
|---|---|
| 미세조정한 가중치는 **이미지와 분리해 읽기 전용으로 마운트** | 모델을 바꿀 때 이미지를 다시 빌드하지 않는다 |
| GPU 한 장에서 추론 서비스 여러 개를 함께 돌리고 **메모리(KV 캐시)를 고정 배분** | 서비스끼리 메모리를 뺏지 않게 하고 비용을 GPU 1장으로 묶는다 |
| 배포 스크립트가 **DB 백업 → 마이그레이션 → 교체, 실패 시 되돌림** | 스키마 변경이 있는 배포도 되돌릴 수 있게 |

![인프라 설계](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-22.png)

## 운영자 화면

운영 홈 · 메트릭 대시보드 · 질문 검수 · 로그 분석 · 싫어요 처리함. 질문마다 결과 · 실패 단계 · 고른 표 · 피드백을 한 화면에서 보고, 싫어요 답변은 상태와 Linear 이슈 번호로 처리를 추적한다.

![운영 홈과 메트릭 대시보드](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-42.png)

![질문 검수와 로그 분석](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-43.png)

![싫어요 처리함](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-44.png)
