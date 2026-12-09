# 1. 문제 정의와 제품 원칙

[홈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Problem-and-Principles) · 다음: [검색 모듈 →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval-KO)

## 문제

> "통계 용어를 잘 모르는 사용자도 근거 있는 답을 받을 수 있도록"

KOSIS에는 답이 이미 있다. 어려운 것은 **어느 표에 있는지** 아는 일이다. 사용자는 표 이름이 아니라 "작년 서울 출생아 수"처럼 말로 묻는다. 그 사이에서 서비스는 2,364개 통계표 중 맞는 표를 고르고, 그 표에서 기간·지역·항목을 골라 계산하고, 답 문장과 출처를 내야 한다.

공공 통계 서비스에서 **그럴듯한 오답은 답이 없는 것보다 위험하다.** 사용자의 의사결정과 판단을 왜곡하기 때문이다. 그래서 제품 원칙을 하나로 정했다.

> **답변 근거가 없으면 멈추고 되묻는다.**

## 막아야 할 실패 세 가지

| 실패 | 사용자가 겪는 일 | 막는 장치 |
|---|---|---|
| 검색 오류 | 엉뚱한 통계표로 답을 받음 | 학습한 검색·리랭커, LLM 선택기 + gate ([검색](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval-KO)) |
| 수치 환각 | 표에 없는 숫자를 받음 | 숫자는 코드가 계산, 답 문장 숫자 대조 ([계산](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation-KO)) |
| 오거절 | 답할 수 있는 질문인데 "찾을 수 없다"는 말을 들음 | 단계별 답변 가능성 판단 ([가드레일](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails-KO)) |

세 실패는 서로 당긴다. **너무 조심하면 오거절, 너무 답하면 환각이다.** 프로젝트 내내 이 균형점을 숫자로 찾는 것이 핵심이었다.

![설계 의도](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-04.png)

## 설계 원칙 세 가지

| 사용자 상황 | 원칙 | 구현 |
|---|---|---|
| 통계 용어에 익숙하지 않고, 어느 표에 답이 있는지 모른다 | 자연어 질의로도 맞는 표를 찾는다 | 비슷한 표를 구분하도록 임베딩·리랭커를 학습 |
| 숫자를 지어내면 안 된다 | LLM은 무엇을 계산할지 **계획만**, 숫자는 **코드가** 원본 표에서 계산 | 실전 1 계산 모듈(pandas), `numbers_origin` 기록 |
| 모를 때는 모른다고 해야 한다 | 근거가 없으면 되묻거나 이유를 말한다. 단, 답할 수 있는 건 거절하지 않는다 | 되묻기·거절 사유 코드, 오거절 지표 |

![서비스는 네 단계로 답함](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-28.png)

## 설계 과정: 실패부터 정의했다

```mermaid
flowchart LR
    A[문제 정의<br/>성공·오류 유형] --> B[제품 원칙<br/>PRD·유저 스토리]
    B --> C[화면·로그 명세<br/>기능 명세·와이어프레임·정책]
    C --> D[평가 기준<br/>가드레일·수용 기준]
```

- 사용자 입장에서 "무엇이 실패인가"와 "무엇을 성공으로 볼까"를 먼저 정했다. 기능 목록보다 실패 유형을 먼저 정한 이유는, 평가 기준과 가드레일이 바로 그 실패 유형에서 나오기 때문이다.
- pm-skills로 product discovery·비즈니스 모델 캔버스·North Star 지표·PRD·유저 스토리(US-01~12)를 도출했다. manyfast로 기능 명세·와이어프레임(30쪽)·정책을 정리하고, 그 ID를 코드 계획 문서와 연결했다.
- **툴·API 스키마를 먼저 고정했다.** 모델·백엔드·프론트가 서로를 기다리지 않고 병렬로 개발할 수 있었다.

## 데이터: 왜 표 찾기가 어려운가

KOSIS 인구 분야 **2,364개 통계표** (조사 15종, 기관 5곳). 원본 값은 약 6억 행이다.

| 기준 | 형태 | 표 수 |
|---|---|---|
| 수록 주기 | 5년·2년 등 여러 해 주기 / 매년 / 월·분기 포함 | 1,921 / 414 / 29 |
| 수록 시점 | 한 시점만 / 여러 시점(추이) | 1,926 / 438 |
| 분류 축 수 | 1개 / 2개 / 3개 / 4개 이상 | 176 / 964 / 1,079 / 145 |
| 지역 단위 | 시도 / 시군구 / 읍면동 / 전국만 | 1,725 / 250 / 38 / 351 |
| 값 행 수 | 1천 미만 ~ 100만 이상 | 246 ~ 54 |

조사별로는 인구총조사 1,876 · 인구동향조사 113 · 영주귀국사할린동포실태조사 87 · 지방자치단체외국인주민현황 84 · 출입국자및체류외국인통계 56 등이다.

**같은 조사 안에 이름이 거의 같은 표가 많다.** '서울 출생아 수'를 물으면 인구동향조사 '출생' 묶음의 27개 표가 모두 그럴듯하다. 지역 단위(시도·시군구), 분류(성별·출산순위·월), 수록 기간만 다르다. 그래서 검색의 핵심은 **비슷한 표 사이에서 맞는 표 하나 고르기**와 **맞는 표가 없으면 거절**이다.

![같은 조사 안에 이름이 거의 같은 표](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-29.png)
