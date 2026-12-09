# 4. 에이전트 설계

[홈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Agent-Architecture) · [← 계산 모듈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation-KO) · [신뢰성과 가드레일 →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails-KO)

## 한 줄 요약

**LangGraph 그래프 하나.** LLM이 단계마다 다음 행동(Action)을 고르고, 다음 노드는 그 값으로 조건부 경로가 정한다. 검색·계산 모듈은 다시 짜지 않고 **툴로 감싸서** 부른다. 모든 재시도는 최대 1회, 같은 검색 반복 금지 등 **루프 종료 조건을 코드로** 걸어 무한 반복을 막았다.

![멀티 에이전트 구조 설계](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-09.png)

## 그래프

```mermaid
flowchart LR
    Q([사용자 질문]) --> U
    subgraph S1["① 이해 (LLM 판단)"]
        U{"understand<br/>다음 행동 고르기"} --> RW["rewrite<br/>되묻기 답을 질문에 합침"]
    end
    subgraph S2["② 표 찾기 = 검색 모듈"]
        QR["queries<br/>검색용 문장 재작성"] --> CA["candidates<br/>1차 검색 · 리랭커"] --> PL{"plan<br/>표 하나? 여러 개?"} --> SE["search<br/>LLM 선택기 + gate"]
    end
    subgraph S3["③ 수치 계산 = 계산 모듈"]
        ST["statistics<br/>표 하나 / 함께 읽을 표<br/>표 낱말로 재작성"]
        MU["multi<br/>하위 질문마다"]
    end
    subgraph S4["④ 마무리"]
        CH[chart] --> RV["review<br/>출처·숫자·차트 검수"] --> FI(["finalize<br/>답 · 거절 · 되묻기"])
    end
    U -->|검색| QR
    RW --> QR
    U -.인사 · 되묻기 · 직전 표 재사용.-> FI
    SE -->|답 가능| ST
    PL -->|decompose| MU
    SE -.맞는 표 없음 → 다시 찾기 1회.-> RW
    ST -.이어 묻는 턴, 직전 표에 조건 없음.-> CA
    ST -->|답함| CH
    MU --> CH
```

| 노드 | 툴 | LLM |
|---|---|---|
| understand | `classify_question` | Qwen 27B: template · clarify · rewrite · search 중 선택, 이어 묻기 해석 |
| rewrite | `rewrite_question` | Qwen 27B: 재작성 + 충분성 판단 (불충분이면 1회만 더) |
| candidates | `retrieve_candidates` | 없음 (임베딩 · cross-encoder) |
| plan | `plan_tables` | Qwen 27B: single · multi_table · decompose |
| search | `search_tables` | rerank2 LLM 선택기 |
| statistics | `summarize_stat` | 계산 모듈 안: 계획 · 검사 · 답 문장 (숫자는 pandas) |
| multi | `combine_values` | 없음 (표가 다른 두 하위 답의 숫자를 코드가 합침) |
| chart | `make_chart` | 없음 (차트를 요청한 턴만) |
| review | `review_answer` | 없음 (출처 줄이 없으면 코드가 붙임) |
| finalize | — | 없음 (outcome: answered · refused · clarify · failed) |

### 설계 결정

| 결정 | 이유 |
|---|---|
| supervisor 없는 **단계별 판단** | 매 단계 LLM이 고를 수 있는 행동을 좁혀 두면 판단이 예측 가능하고, 단계별로 채점할 수 있다. 자유로운 supervisor 루프는 같은 검색을 반복하거나 끝나지 않을 위험이 있었다 |
| **모든 단계를 툴로 감쌈** (판단 단계 포함) | 툴 span이 에이전트 계층 채점 근거다. 평가 감점을 피하려고 단계를 툴 밖에 숨기지 않는다 |
| 툴 채점을 **필수 · 선택 · 결과** 세 부류로 | 정보만 모으는 툴(`classify_question`·`retrieve_candidates`·`search_tables` 등)은 더 불러도 감점하지 않는다. 사용자에게 숫자·문장·차트를 내보내는 툴(`summarize_stat`·`make_chart`·`combine_values`)을 정답에 없는데 부르면 `extra_call`이다. 거절해야 할 턴에 계산하거나 차트를 그리는 것이 실제 위험이기 때문이다 |
| LLM 출력은 **JSON 한 줄 + Pydantic 검증** | 경량 서버의 tool calling 지원이 확인되지 않았고, 일부 상용 모델은 해당 파라미터를 거절했다. 형식이 틀리거나 장애가 나면 판단을 버리고 규칙 경로로 간다 |
| 실전 1·2 그래프는 **부모 checkpointer와 분리** | 대화 상태(`thread_id`)에는 에이전트 상태만 남기고, 모듈 내부 상태는 저장하지 않는다 |

## 멀티턴 · 멀티쿼리: 검색 전 라우팅

![멀티 턴 · 멀티 쿼리](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-17.png)

### 멀티턴 (understand)

질문 + 직전 대화로 이번 턴의 행동과 이어 묻기를 해석한다.

- 지시어 · 조건 이월("2020년은?") → 직전 표 재사용
- 지표만 바뀜 · 직전 표에 없는 시도 → 조건을 채운 문장으로 새로 검색
- '거기' · '작년'은 이해 단계에서 시도 · 절대 연도로 바꾼다 (상대 연도는 코드가 계산)
- **LLM이 먼저 해석하고, 원문에 없는 조건은 코드가 걸러낸다** (`verify_reading`). 규칙 필터를 앞에 두던 방식은 규칙이 못 정한 턴만 LLM에 보냈는데, 판단을 놓치는 턴이 많았다
- 지표를 모를 때만 되묻고, 다음 턴 답과 합쳐 다시 판단한다

**결과: 대화 성공률 .340 → .915** (멀티턴 시나리오).

```mermaid
sequenceDiagram
    actor U as 사용자
    participant A as 에이전트
    participant L as LLM(판단)
    participant S as 표 찾기
    participant C as 수치 계산
    U->>A: "그거 알려줘"
    A->>L: understand
    L-->>A: clarify (빠진 것: 지표)
    A-->>U: "어떤 통계를 찾으시나요?"
    U->>A: "서울 출생아 수"
    A->>L: rewrite(원 질문 + 답)
    L-->>A: "서울 출생아 수" · 충분
    A->>S: 검색
    S-->>A: 표 선택
    A->>C: 표 + 질문
    C-->>A: 숫자 · 답 문장 · 차트
    A-->>U: 답 + 출처 + 차트
```

### 멀티쿼리 (plan)

이해 단계에서 표 개수를 정하지 않는다. **실제로 찾은 후보 표 상위 5개**를 보고 필요한 표 수를 판단한다. 질문만 보고 나누면, 한 표에 이미 두 지표가 다 있는데도 쪼개는 일이 생기기 때문이다.

| 판단 | 처리 |
|---|---|
| single | 표 하나로 답함 |
| multi_table | 후보 안의 다른 표 2~3개를 계산 모듈의 다중 표 계산으로 함께 계산 |
| decompose | 따로 답할 하위 질문으로 나눠 각각 검색 · 계산. LangGraph `Send`로 하위 질문을 병렬 워커로 돌리고, 필요하면 `combine_values`가 합친다 |

결과: 오프라인 테스트 통과. 실모델 측정은 [한계](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Roadmap-KO) 참고.

## 쿼리 재작성: 검색용과 계산용을 따로

질문은 한 번 받고, 검색과 계산에는 **각자 맞는 문장으로** 다시 써서 쓴다. 검색은 표를 찾는 낱말이, 계산은 표 안의 항목 이름이 필요하기 때문이다.

| | 검색용 재작성 (candidates) | 계산용 재작성 (statistics) |
|---|---|---|
| 목적 | 새 질문 · 이어 묻기 · 되묻기 답을 표 검색용 한 문장으로 | 고른 표의 항목 이름으로 다시 써서 규칙이 바로 읽게 함 |
| 입력 | 사용자 질문 + 대화 | 검색 문장이 아니라 **에이전트가 해석한 질문** |
| 시점 | '작년'은 오늘 기준 연도로, '거기'는 직전 지역으로 | 오늘 날짜를 줘서 상대 시점을 절대 연도로 |
| 안전장치 | 코드 검사는 기록만, 형식이 깨진 문장만 버리고 원문으로. 맞는 표가 없으면 다시 써서 1회 재검색 | 규칙이 그대로 읽고 **원래 조건을 잃지 않을 때만** 사용, 아니면 원래 질문으로 계산 |
| 예 | "1950년에 여기나라 몇 명이나 있어" → "1950년 한국 인구" | "1950년에 여기나라 몇 명이나 있어" → "1950년 한국 인구는 총 몇 명이었나요?" |

계산용 재작성은 [개선 루프](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation-KO#언제-멈췄나)가 "남은 실패는 자연어 해석 문제"라고 결론 낸 데서 나왔다. 규칙을 더 늘리는 대신, 규칙이 읽을 수 있는 문장으로 바꿔 주는 쪽을 택했다.

![쿼리 재작성](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-18.png)

## 모델 배치

| 역할 | 모델 |
|---|---|
| 판단(understand · rewrite · plan) · 2차 선택 · 계산 검사 | Qwen 27B INT4 (vLLM, 생각 끔) |
| 답 문장 · 핵심 수치 고르기 | Qwen3-8B (vLLM) |
| 임베더 · 1차 리랭커 | 미세조정 bge-m3 · 미세조정 bge-reranker-v2-m3 |

단계별 span · 툴 · LLM 지도: 저장소 [docs/pipeline-tracing-map.md](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/blob/main/docs/pipeline-tracing-map.md)
