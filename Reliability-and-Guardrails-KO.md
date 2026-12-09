# 5. 신뢰성과 가드레일

[홈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails) · [← 에이전트 설계](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Agent-Architecture-KO) · [평가와 관측 →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Evaluation-and-Observability-KO)

## 신뢰성을 확보하기 위한 장치

사용자가 답을 믿으려면, 서비스가 **통계표에서 찾을 수 있는지 없는지**를 정직하게 보여 줘야 한다.

| 장치 | 동작 |
|---|---|
| 숫자 대조 | 답 문장의 숫자가 계산값과 다르면 다시 쓰고, 계속 틀리면 고정 문장으로 바꾼다 |
| 출처 줄 보장 | LLM 출력에 `KOSIS / 조사명 / 통계표명`이 없으면 스키마 검증에서 거르고, 코드가 보완한다. 표 ID는 툴 호출 전 과정에서 보존한다 |
| 거절 이유 안내 | 기간 없음 · 항목 없음 · 할 수 없는 계산 · 범위 밖을 구분해 말한다 |
| 되묻기 | 무엇을 세는지 모를 정도로 모호한 질문만 되묻는다 |
| 계산 검사 | LLM 검사기가 계산이 질문에 맞는지 보고, 틀리면 다시 계획한다 |

![신뢰성을 확보하기 위한 장치](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-10.png)

## 오답변과 오거절의 균형점 찾기

### 문제

가드레일을 강하게 걸자 **과잉 거절**이 생겼다. 답할 수 있는 60건 중 40건을 거절했다.

계산 모듈은 대부분 규칙 기반이라, 통과 조건을 넓히면 오답변이 늘고 좁히면 오거절이 늘었다. 한쪽 지표만 보고 조이면 다른 쪽이 무너진다.

### 방법

- **답변 불가 판단을 여러 단계에 나눠 걸었다.** 질의 이해 단계에서는 명백히 답할 수 없는 질문만 거른다(표가 있을지는 판단하지 않는다 — 검색이 거절한다). 검색 단계에서는 2차 리랭커와 에이전트가 **실제로 검색된 후보를 보고** 답변 가능성을 다시 판단한다. 질문만 보고 거절하던 것을, 근거를 본 뒤 거절하도록 옮긴 것이다.
- 계산 모듈은 오답변과 오거절의 균형점을 찾기 위해, 최종 결과물이 확정될 때까지 [루프 엔지니어링](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation-KO#규칙의-빈틈을-찾아-고치는-개선-루프)으로 모듈을 고도화했다. 공격자 → 평가자 → 방어자가 반복한다.

### 결과

| 지표 | 전 → 후 |
|---|---|
| 잘못된 거절 | **40 → 1** |
| "답 없음" 판정 F1 | **.474 → .882** |
| 근거 없는 숫자 | **0 / 173턴** |

![가드레일 설정](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-16.png)

## 수치 환각은 어떻게 세는가

"LLM이 계산식(계획)을 대신 썼다"는 오류가 아니다. 규칙이 못 세운 계획을 LLM이 채우는 것은 정상 경로다. 위험한 것은 **LLM이 숫자를 직접 쓴 경우**다.

- LLM이 숫자를 쓰는 유일한 경로는 계획이 실패했을 때의 폴백이다. 이 답은 `numbers_origin="model"`로 표시된다.
- 이 답에 다음 **어디에도 없는 숫자**가 있으면 `llm_number_hallucination` 오류다.
  - 답한 표의 값 (Parquet, 반올림 허용)
  - 표의 라벨 (기간 · 항목 · 분류 이름 속 숫자, 예: "1세대")
  - 대화의 질문 숫자, 문장의 연도
- LLM이 직접 계산한 비율 · 차이도 셀에 없으므로 잡힌다. 예: "306181 − 299659 = 6802명"(실제 차이 6522)처럼 LLM 산술 오류가 이렇게 드러났다.
- 이 지표는 전→후 비교의 **가드레일**이다. 정확도가 올라도 환각이 늘면 변경을 기각한다 ([평가와 관측](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Evaluation-and-Observability-KO)).
