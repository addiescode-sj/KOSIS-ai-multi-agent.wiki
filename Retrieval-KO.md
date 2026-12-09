# 2. 검색 모듈: 비슷한 표 사이에서 맞는 표 하나 고르기

[홈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval) · [← 문제 정의](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Problem-and-Principles-KO) · [계산 모듈 →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation-KO)

## 문제: 병목은 답 문장이 아니라 표 찾기였다

초기 구조로 90문항 종단 간(e2e) 평가를 돌리자 정답률이 **27.8%**였다. 같은 문항에 **정답 표를 직접 넣어 주면 95.6%**까지 올랐다.

→ 계산·답 문장은 이미 거의 맞고, 틀리는 곳은 **표 찾기**였다. 그래서 개선 투자를 검색에 집중했다.

## 구조

질문을 검색용 문장으로 다시 쓴 뒤, 1차 검색으로 후보를 넓게 모으고, 학습한 리랭커와 LLM 선택기로 좁혀 고른다.

```mermaid
flowchart LR
    Q([질문]) --> RW["검색용 문장 재작성<br/>LLM · '작년' · 이어 묻기"]
    subgraph S1["1차 검색 (학습한 임베딩)"]
        P["parse · condition<br/>연도·지역 조건"] --> D["dense 임베딩 + BM25"] --> F["fuse (RRF)<br/>후보 50개"]
    end
    subgraph S2["재정렬과 선택"]
        R1["rerank1<br/>학습한 리랭커"] --> R2["rerank2<br/>LLM 선택기 · 상위 20개"] --> G{gate}
    end
    RW --> P
    F --> R1
    G -->|찾음| T(["답할 표<br/>1개 또는 함께 읽을 표 2~3개"])
    G -->|거절| X(["거절 + 이유"])
    X -.맞는 표가 없으면 다시 써서 1회 재검색.-> RW
```

| 방법 | 왜 |
|---|---|
| Dense + BM25 하이브리드 | 의미가 같은 일상어(dense)와 표 이름 고유 낱말(BM25)을 둘 다 잡는다 |
| 랭킹 조건 필터 | 질문의 연도·지역·주기를 표가 실제로 갖고 있는지로 점수를 조정한다 |
| 학습한 임베딩 · 리랭커 | 기성 모델은 같은 조사의 비슷한 표를 구분하지 못했다(아래) |
| LLM 선택기 + gate | 순위만으로는 "맞는 표가 없음"을 말할 수 없다. 실제 후보를 보고 답할 수 있는지 판단한다 |

**결과: Hit@5 50.6% → 94.4%, Hit@1 86.5%** (검색 골든 595문항).

![검색 모듈 구조](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-06.png)

## 검색용 메타데이터 구축과 정규화

6억 행 원본을 색인하는 대신, **표 1개를 검색 문서 1개**로 만들고 규칙 기반 사전으로 표준화했다. 실제 수치는 계산 단계의 Parquet에 둔다.

| 단계 | 한 일 | 결과 |
|---|---|---|
| 01 메타데이터 통합 | 2,364표의 필수 필드 8종 완성 | — |
| 02 역할·항목 분리 | 2,071표에서 측정 대상과 기준 축을 구분 | 세는 대상 필드 채움률 87.6% → 94.4% |
| 03 규칙 기반 정규화 | 원본은 보존하고 표준 사전에 매핑 | 실제 값 기준 분류 라벨 86,417 → 421,673 |
| 04 초대형 표 청킹 | 4,722만 행 표를 5,158개 지역으로 분할 | 초대형 표 지역 질의 1위 적중 0% → 100% |

![검색용 메타데이터](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-27.png)

## 대조학습: 질문은 정답 표 가까이, 비슷한 오답 표는 멀리

**문제.** 같은 조사 안에 이름이 거의 같은 표가 많다. 학습 전에는 비슷한 표가 정답 표보다 질문에 더 가까웠다.

**방법.** 학습 데이터의 핵심은 **어려운 오답(hard negative)**이다.

```mermaid
flowchart LR
    DB[("통계표 2,364개")] --> DOC["표 문서<br/>이름·조사·기간·항목·지역"] --> HN["어려운 오답 4개/질문<br/>같은 메뉴 묶음 2<br/>이름 같은 다른 연도·단위 1<br/>모델이 헷갈린 표 1"]
    DB --> P1["합성 질문 P1<br/>6,780"]
    DB --> P2["LLM 질문 P2<br/>10,678"]
    HN --> CL["대조학습"]
    P1 --> CL
    P2 --> CL
    CL --> E["임베딩 A1-e3"] --> M["후보 다시 채굴"] --> RR["리랭커 RR-A1-e3"]
```

결정과 이유:

- **질문으로 구분할 수 없는 쌍둥이 표(띄어쓰기·지역 단위만 다름)는 오답에서 뺐다.** 질문만 보고는 어느 쪽도 정답일 수 있는 표를 오답으로 가르치면, 모델이 구분 근거가 없는 차이를 외우게 된다.
- **임베딩을 먼저 학습하고, 그 임베딩이 뽑은 후보로 리랭커를 다시 학습했다.** 서비스에서 리랭커가 실제로 보게 될 후보 분포와 학습 분포를 맞추기 위해서다.

**결과.**

| 모델 | Hit@1 전 → 후 |
|---|---|
| 임베딩 (bge-m3 → A1-e3) | **.349 → .818** |
| 리랭커 (bge-reranker-v2-m3 → RR-A1-e3) | **.496 → .761** |

![대조학습 결과](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-07.png)

학습 전후 벡터 공간. ★ 질문, 초록 = 정답 표, 주황 = 같은 조사의 비슷한 표. 학습 후 정답 표가 가장 가까워진다.

![학습 전후 벡터 공간](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-34.png)

표 2,364개 전체를 조사별 색으로 그리면, 학습 뒤 조사별 덩어리가 더 또렷해진다.

![통계표 전체 벡터 공간](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-35.png)

같은 질문, 달라진 검색 결과 (임베딩만의 순위). "일하는 나이 인구가 앞으로 얼마나 줄어들어?"처럼 표 이름과 겹치는 낱말이 없는 질문에서도, 학습 뒤에는 정답 표(장래인구추계)가 1위로 올라온다.

![같은 질문, 달라진 검색 결과](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-36.png)

## 에이전트와 연결: 후보 찾기와 고르기를 두 툴로 나눔

검색을 한 덩어리로 부르지 않고 두 툴로 나눴다. **빠른 후보 찾기는 미리 돌리고, 느린 LLM 선택은 필요할 때만** 하기 위해서다.

| 단계 | 툴 | 하는 일 |
|---|---|---|
| candidates | `retrieve_candidates` | parse → fuse → rerank1 (LLM 없음). 이해 단계 LLM을 기다리는 동안 원문으로 **미리 검색**해 둔다 |
| plan | `plan_tables` | 상위 5개 표를 보고 표 하나로 풀지, 여러 표가 필요한지, 질문을 나눌지 정한다 |
| search | `search_tables` | 보관한 후보로 rerank2 → gate. `no_item` 거절이면 질문을 한 번만 다시 써서 재검색 |

- 새 질문은 **사용자 원문으로** 검색한다. LLM이 말을 바꿔 쓰면 다른 표로 끌려가는 사례가 있었기 때문이다.
- 같은 질문의 검색은 호출 1회다. 미리 찾은 결과를 candidates 노드가 그대로 꺼내 쓴다.

![후보 찾기와 고르기를 나눔](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-30.png)

더 자세한 실전 2 기록: [KOSIS-ai-RAG wiki](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Home-KO)
