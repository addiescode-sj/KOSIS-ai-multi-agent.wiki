# 6. 평가와 관측

[홈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Evaluation-and-Observability) · [← 신뢰성과 가드레일](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails-KO) · [서비스와 운영 →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Service-and-Operations-KO)

## 왜 평가와 관측을 분리했나

AI 제품의 품질은 최종 정답률만으로 설명되지 않는다. 정상 실행이어도 잘못된 표 · 연도 · 단위를 쓰면 실패다.

| 어려움 | 내용 |
|---|---|
| 불확실성 | 같은 질문에도 출력 · 판단이 달라지는 비결정성 |
| 품질 | 검색 · 계산 · 생성 중 어느 단계에서도 오류가 날 수 있음 |
| 운영 효율 | 정확도뿐 아니라 지연 시간과 비용도 함께 봐야 함 |

| | 평가 (Evaluation) | 관측 (Observability) |
|---|---|---|
| 흐름 | 골든셋 → 평가기 → 성공/실패 및 점수 | 실행 계층 → OpenTelemetry → Jaeger |
| 보는 것 | 정답 표 ID · 수치 · 출처 · 작업 성공 | 실행 구간 · 지연 시간 · 오류 · 호출 경로 |
| 답하는 질문 | **무엇이 틀렸나?** | **어디서, 어떻게, 얼마나 오래 실행됐나?** |

둘은 `run_id` · `case_id` · `trace_id`로 연결한다. **트레이스 자체가 정답을 채점하지는 않는다.** 채점은 결정적 코드가 한다.

> 성공 기준 정의 → 계층별 평가 → 실행 관측 → 기준선 비교 → 회귀 통제

![평가와 관측 분리](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-12.png)

## 5계층 평가

파이프라인을 계층별 기대 동작에 맞춰 다섯 계층으로 나눠 따로 채점한다. 최종 답만 보면 틀린 이유를 알 수 없기 때문이다. 실제로 이 분리 덕분에 "병목은 답 문장이 아니라 표 찾기"라는 진단([검색](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval-KO))이 가능했다.

| 계층 | 보는 것 |
|---|---|
| L1 메타데이터 | 표 설명이 검색에 쓸 만한가 |
| L2 검색 / 거절 | 맞는 표를 찾았나, 거절이 맞았나 |
| L3 조건 추출 | 지역 · 연도 · 항목을 제대로 읽었나 |
| L4 연산 | 증감률 · 합계가 맞나 |
| L5 최종 응답 | 근거와 숫자가 일치하나 |

| 골든셋 | 규모 |
|---|---|
| 5계층 골든셋 | 595문항 |
| e2e 시나리오 | 601개 |
| RAG 골든셋 | 142문항 |
| 사람이 쓴 e2e | 120턴 |

![계층별 평가 체계](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-13.png)

## 채택 규칙 (결과를 보기 전에 정함)

어떤 도구나 모델이든 **도입 자체는 성과가 아니다.** 같은 골든셋으로 전→후를 보인 뒤 채택한다. 결과를 본 뒤 기준을 고르지 않도록 규칙을 먼저 고정했다.

| 판정 기준 | 조치 |
|---|---|
| 가드레일 위반(수치 환각 등)이 늘면 | **기각** (수치 환각 0건이 품질 목표) |
| 중요 e2e 실패 | 실패 |
| Paired bootstrap 95% 구간 하한 > 0 | **개선으로 승인** |
| 95% 구간에 0 포함 | 개선 보류, 추가 검토 |
| 이전에 맞던 문항 | pytest 회귀로 확인 |
| 정확도가 올라도 지연 · 비용이 기준을 넘으면 | 보류 |

- 기준선은 **실험 시점의 main**으로, 같은 세션에서 돌린다. 승인된 후보는 다음 기준선으로 승격한다.
- 비교는 `python -m evals.compare`(짝 bootstrap 95% + 미리 정한 채택 규칙)가 판정한다.

![버전 업데이트 기준선](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-15.png)

## 채점 방식

| 방식 | 대상 | 위상 |
|---|---|---|
| **코드 기반 채점** | 표 ID · JSON · 숫자 · 단위 · 출처를 정답과 직접 비교 | **배포 판단의 기준** |
| Ragas · LLM-as-a-judge | 답변 관련성 · 근거 충실도 | 보조 지표로만 사용 |
| Tracing 분석 | 에이전트 경로에 따른 툴 순서 · 인자 · 멀티턴 상태 | 실패 위치 추적 |

LLM 심판은 그 자체가 비결정적이라, 배포 판단에는 결정적 코드 채점만 쓴다.

```mermaid
flowchart LR
    G[Golden Set] --> R[Eval Runner] --> GR[계층별 Grader] --> RP[Report / CI Gate]
```

![계층 단위 채점 방식](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-14.png)

## 관측: 한 턴이 어떻게 트레이스로 남는가

모든 span은 LangChain 콜백 하나가 연다(서비스 · 평가 공용). 실전 1·2 안에서 직접 부르는 LLM 호출은 콜백이 오지 않아, 단계 기록을 받아 같은 일을 한 노드의 자식 span으로 복원한다. 그래서 LLM 호출 수 · 토큰 · 비용을 한 기준(`gen_ai.operation.name == "chat"`)으로 센다.

```text
invoke_agent                                   kosis.outcome = answered
├─ understand
│  ├─ execute_tool retrieve_candidates        (미리 검색, 옆 스레드)
│  └─ execute_tool classify_question ─ chat (판단 LLM)
├─ candidates                                 미리 찾은 결과를 기다려 씀
├─ search
│  └─ execute_tool search_tables ─ rerank2 ─ chat (선택기) · gate
├─ statistics
│  └─ execute_tool summarize_stat
│     ├─ judge · plan_rules · plan_fill_llm ─ chat
│     ├─ compute · chart
│     └─ compose_llm ─ chat · verify · render
├─ chart
├─ review ─ execute_tool review_answer
└─ finalize
```

트레이스 단위 개선 사이클: **실패 문항 → 실패 유형 → 트레이스 원인 분석 → 개선 → 동일 기준선 재평가.**

## 최종 기능 테스트 (2026-12-09)

운영 서버(배포본 `sha-745499f`)에 사람 말투 질문 55턴(단발 44 + 멀티턴 4대화 11턴)을 물어, 정답을 Parquet 값으로 고정해 코드로 채점했다.

| 측정 | 결과 |
|---|---|
| 실서버 QA55 (12/9, 코드 채점) | **49 / 55 통과** |
| 남은 6턴 | 두 단계 계산, 비율 분모, 두 지표 중 하나, 추계표 선택 |

상세와 실행 조건: [docs/final_eval.md](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/blob/main/docs/final_eval.md)
