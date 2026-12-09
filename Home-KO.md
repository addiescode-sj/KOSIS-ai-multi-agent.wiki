# KOSIS 국가 통계 AI 에이전트

[English](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home) · **한국어** · [저장소](https://github.com/addiescode-sj/KOSIS-ai-multi-agent) · [발표 자료 PDF](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/project-presentation.pdf)

> **말로 물으면, 근거 있는 통계로 답하는 서비스.**
> 자연어 질문 하나로 KOSIS 인구 분야 통계표 2,364개 중 맞는 표를 찾고, 원본 값을 **코드가** 계산해 답 문장·차트·출처와 함께 돌려준다. 근거가 없으면 지어내지 않고 되묻거나 이유를 말한다.

멋쟁이사자처럼 AI NLP 부트캠프 6기 8팀 최종 프로젝트다. 세 단계로 쌓았다.

| 단계 | 저장소 | 만든 것 |
|---|---|---|
| 실전 1 | [KOSIS-ai-nlp-summary](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary) | 주어진 표에서 수치를 계산하고 요약하는 **계산 모듈** |
| 실전 2 | [KOSIS-ai-RAG](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki) | 질문에 맞는 표를 찾는 **검색 모듈** (RAG) |
| **종합 (이 저장소)** | [KOSIS-ai-multi-agent](https://github.com/addiescode-sj/KOSIS-ai-multi-agent) | 두 모듈을 툴로 묶은 **LangGraph 에이전트** + 서비스·운영 |

![표지](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-01.png)

## 결과 한눈에 보기

| 무엇을 | 전 → 후 | 기준 |
|---|---|---|
| 검색 Hit@5 | **50.6% → 94.4%** (Hit@1 86.5%) | 검색 골든 595문항 |
| 임베딩 · 리랭커 Hit@1 | .349 → .818 · .496 → .761 | hard negative 대조학습 |
| 잘못된 거절 | **40 → 1** ("답 없음" 판정 F1 .474 → .882) | 답할 수 있는 60건 |
| 근거 없는 숫자 | **0 / 173턴** | 실모델 평가 |
| 멀티턴 대화 성공률 | **.340 → .915** | 멀티턴 시나리오 |
| 계산 모듈 점수 (루프 밖 holdout) | 12 → 56점 / 100 | 개선 루프 20회 |
| 나쁜 세션 탐지 재현율 | 0.69 → 0.96 (정밀도 1.00) | 운영 대화 206 턴 쌍 |

숫자마다 측정 집합·조건이 다르다. 서로 다른 집합의 숫자는 한 점수로 합치지 않는다. 조건은 각 페이지에 적었다.

## 목차

| # | 페이지 | 다루는 것 |
|---|---|---|
| 1 | [문제 정의와 제품 원칙](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Problem-and-Principles-KO) | 무엇이 실패인가, 세 가지 실패 유형, 설계 원칙, 데이터 |
| 2 | [검색 모듈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Retrieval-KO) | 병목 진단, 하이브리드 검색, 메타데이터, 대조학습 |
| 3 | [계산 모듈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Calculation-KO) | 규칙 → LLM 계획, 코드 계산, 세 에이전트 개선 루프 |
| 4 | [에이전트 설계](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Agent-Architecture-KO) | LangGraph 단계별 판단, 툴, 멀티턴·멀티쿼리, 쿼리 재작성 |
| 5 | [신뢰성과 가드레일](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Reliability-and-Guardrails-KO) | 숫자 대조, 출처 보장, 오답변과 오거절의 균형 |
| 6 | [평가와 관측](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Evaluation-and-Observability-KO) | 5계층 평가, 채택 규칙, OpenTelemetry 트레이스 |
| 7 | [서비스와 운영](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Service-and-Operations-KO) | API·클라이언트, 운영 로그, DB, 인프라, 운영자 화면 |
| 8 | [팀이 일한 방식](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Team-Process-KO) | 리스크 중심 스프린트, AI-native 하네스, 디자인 시스템 |
| 9 | [한계와 다음 단계](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Roadmap-KO) | 아직 부족한 점과 다음 작업 |

## 팀

| 이름 | 역할 |
|---|---|
| 이선주 | AI 평가 엔지니어링, 프로덕트 엔지니어링 |
| 전민기 | AI 엔지니어링 |
| 임도유 | 데이터 엔지니어링 |
| 김병석 | 백엔드 및 인프라 |

문서 기준일: 2026-12-09. 이 wiki는 발표 자료([PDF](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/project-presentation.pdf))와 저장소 `docs/`·`plans/`의 기록을 바탕으로 썼다.
