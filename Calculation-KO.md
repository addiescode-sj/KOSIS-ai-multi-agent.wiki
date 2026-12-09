# 3. 계산 모듈: LLM은 계획만, 숫자는 코드가

[홈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation) · [← 검색 모듈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval-KO) · [에이전트 설계 →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Agent-Architecture-KO)

## 원칙

**LLM이 만든 숫자는 버그다.** 계산 모듈은 규칙이 먼저 계획하고, LLM은 다시 쓰기·빈칸 채우기·검사만 맡는다. 숫자는 항상 코드(pandas)가 원본 표에서 계산한다.

## 구조

```mermaid
flowchart LR
    IN([질문 + 표]) --> J{"judge<br/>답할 수 있나"}
    J -->|범위 밖 · 기간 없음| NO([안내 문장])
    subgraph PLAN["계획 세우기"]
        RW["표 낱말로 다시 쓰기<br/>LLM · '작년' → 절대 연도"] --> R1["① 규칙"] --> R2["② LLM이 빈칸만"] --> R3["③ LLM이 계획 전체"]
    end
    J --> RW
    R3 --> C["compute<br/>코드가 표에서 값 읽고 계산"]
    C -->|거절| NO
    subgraph CHECK["계산 검사"]
        CK{"LLM 검사기<br/>질문에 맞는 계산인가"} -->|틀림| RP["LLM이 다시 계획<br/>1회 → 다시 검사"]
    end
    C --> CK
    subgraph ANS["답 만들기"]
        K["꼭 말할 수치 고르기<br/>경량 LLM"] --> S["답 문장<br/>경량 LLM"] --> V{"verify<br/>숫자 대조"}
        V -->|틀림 반복| TP["template<br/>고정 문장"]
        CH["chart"]
    end
    CK --> K
    V --> OUT([render<br/>답 · 차트 · 출처])
    TP --> OUT
```

![계산 모듈 구조](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-08.png)

| 결정 | 이유 |
|---|---|
| **규칙 → LLM 빈칸 → LLM 전체 계획** 순서 | 규칙 계획은 결정적이고 검증하기 쉽다. LLM은 규칙이 못 정한 부분만 맡아 비용과 환각 여지를 줄인다. "규칙이 못 세워서 LLM에 넘김"은 오류가 아니라 정상 경로로 기록한다 |
| LLM 계획에도 **숫자는 쓰지 않는다** | 계획은 "어떤 칸을 골라 어떤 계산을 할지"만 담는다. 계산은 코드가 한다 |
| 답 문장은 `{f번호}` **자리표시로만** 숫자를 넣는다 | 문장 LLM이 숫자를 옮겨 적다 틀리는 일을 구조적으로 막는다. `verify`가 다시 대조하고, 반복해서 틀리면 고정 문장으로 바꾼다 |
| **계산 검사기** 추가 | 계산은 맞아도 질문과 다른 계산(예: 비율을 배수로)이면 틀린 답이다. LLM 검사기가 보고 틀리면 1회만 다시 계획한다 |
| LLM이 숫자를 쓰는 유일한 경로(계획 실패 시 폴백)는 **기록하고 검사**한다 | `numbers_origin="model"`로 표시하고, 표·라벨·질문 어디에도 없는 숫자를 `llm_number_hallucination`으로 잡는다 ([가드레일](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails-KO)) |

## 규칙의 빈틈을 찾아 고치는 개선 루프

### 왜 루프를 설계했는가

- 개발 초반에는 사람이 실패 사례를 분석해 규칙을 추가했다. 초기 골든셋 90문항 중 **86문항**을 통과했다.
- 하지만 자연어를 규칙으로 처리하면 데이터에 따라 규칙이 계속 늘어난다. **새 데이터에서는 성능이 다시 떨어졌고**, 사람이 일일이 분석하는 방식에는 한계가 있었다.
- 그래서 **약점 찾기 → 원인 정리 → 코드 수정**을 세 에이전트가 반복하는 루프로 자동화했다.

```mermaid
flowchart LR
    E["평가자<br/>판정 · 실패 원인 요약"]
    A["공격자<br/>약한 유형의 문항 생성"]
    D["방어자<br/>계산 코드 수정"]
    E -->|① 약한 유형| A
    A -->|② 새 문항| E
    E -->|③ 실패 원인 요약만| D
    D -->|④ 수정한 코드| E
```

- **방어자는 문항 원문을 보지 못한다.** 평가 문항에 맞춘 과적합을 막기 위해서다. 평가자가 요약한 실패 원인만 받는다.
- 유지·롤백은 스크립트가 재측정 점수로 결정한다. 처음엔 한 문항만 떨어져도 롤백해서 좋은 수정까지 버려졌다. 그래서 **하락 허용량(2문항 이하 · 오른 문항의 1/5 이하)**과 떨어진 문항 우선 처리로 바꿨다.

### 결과 (100점 기준)

| 평가 | 시작 | 20회 뒤 |
|---|---|---|
| dev 400건 (루프 판정용) | 15점 | **57점** |
| holdout 200건 (루프 밖) | 12점 | **56점** |
| 지난 반복의 공격 문항 | — | 33~38점 |

루프 밖 holdout이 dev와 같은 폭으로 올랐다는 점이 중요하다. 루프가 판정 문항에만 맞춘 것이 아니라는 근거다.

### 언제 멈췄나

- 29회 반복했다. 1~20회는 16회 유지·4회 롤백, **21회 이후로는 유지된 수정이 없었다.**
- 남은 실패 대부분이 규칙으로 다루기 어려운 **자연어 해석 문제**임을 확인하고 종료했다. 이 판단이 에이전트 단계의 [계산용 쿼리 재작성](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Agent-Architecture-KO#쿼리-재작성-검색용과-계산용을-따로)으로 이어졌다.

![계산 모듈 개선 루프](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-32.png)

## 에이전트와 연결: 표가 안 맞으면 다음 표로

계산 모듈(`summarize_stat` 툴)을 부를 때 질문 + 표 + 검색 단계가 읽은 조건(기간·지역·분류)을 같이 넘긴다.

- 함께 읽을 표가 있으면 **여러 표로 먼저** 묻고, 못 풀면 첫 표 하나로 다시 묻는다.
- **'할 수 없는 계산'** 거절은 표를 바꿔도 같으니 바로 안내한다.
- '표가 안 맞음'(기간·항목 없음) 거절이면 다음 후보 표로 1회 재시도할 수 있다. 단, 재생 측정에서 **틀린 표로 답한 사례**가 나와 이 재시도는 스위치(`ALT_TABLE_BUDGET`)로 두고 기본은 껐다. 오거절보다 오답을 더 위험하게 본다는 제품 원칙에 따른 결정이다.

![표가 안 맞으면 다음 표로](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-38.png)

더 자세한 실전 1 기록: [KOSIS-ai-nlp-summary](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary)
