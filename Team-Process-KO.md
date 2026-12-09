# 8. 팀이 일한 방식

[홈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Team-Process) · [← 서비스와 운영](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Service-and-Operations-KO) · [한계와 다음 단계 →](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Roadmap-KO)

## 한 스프린트의 흐름

```mermaid
flowchart LR
    A[평가 · 트레이스] --> B[리스크 식별] --> C[우선순위 조정] --> D[제안 · 승인] --> E[전후 검증] --> A
```

- **Linear 마일스톤을 기능이 아니라 제품 리스크**(검색 병목 · 수치 환각 · 오거절) 중심으로 구성했다. 기능을 다 만들어도 리스크가 그대로면 끝난 것이 아니기 때문이다.
- 변경 제안은 **예상 효과 · 비용 · 리스크를 문서로 먼저** 쓰고, 팀 리뷰 뒤 평가 하네스에서 실행했다.
- 우선순위를 바꿀 땐 통제 실험 결과와 전후 예상 효과를 공유해 합의했다.
- 툴 · API 스키마를 먼저 정의해 모델 · 백엔드 · 프론트 작업이 서로 기다리지 않게 했다.

## AI-native 개발 하네스

| 영역 | 방식 |
|---|---|
| 개발 방식 | 작업에 쓸 AI 도구(Claude Code · Codex · Cursor · MCP)를 고르고 워크플로를 정했다. Claude Code 스킬 · 훅과 `CLAUDE.md` · `AGENTS.md`로 개발 전용 하네스를 만들어, **누가 이어받아도 같은 지침으로** 작업한다 |
| 계획 → 결과 문서화 | 모든 태스크가 같은 형식을 따른다. 구현 옵션을 **최소 3개(A/B/C)** 로 제안하고(옵션마다 예상 성능 향상 · 실질 이점 · 비용과 리스크), 확정한 목표를 `plans/<ID>.md`에, 결과를 `docs/current-state.md`에 남긴다 |
| 강제 | `plan-gate` 훅이 **승인된 plan 없이 코드를 고치지 못하게** 막는다. `TASK.md`를 고치면 Linear 이슈가 동기화된다 |
| 제품 품질 검증 | 테스트 통과로 끝내지 않는다. 실제 화면이 웹 표준 · 접근성을 따르는지, 브레이크포인트별 반응형, 첫 화면 JS 크기 같은 성능 지표를 확인한다 (Playwright E2E · axe-core) |

결과물은 항상 **"무엇을 바꿔서 몇 → 몇"** 이다. 과제에 합격 점수는 없으므로, 각 결정은 같은 평가셋의 전→후 수치로 남겼다.

![팀이 일한 방식](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-39.png)

## 기획 산출물

| 항목 | 내용 |
|---|---|
| 문제 | 사용자가 자연어로 물으면 AI 추론과 RAG 검색을 결합해 2,364개 통계표 중 맞는 표를 찾아 답해야 한다 |
| 제품 원칙 | 통계에서 그럴듯한 오답은 답이 없는 것보다 위험하다 → **답변의 근거가 없으면 멈추고 되묻는다** |
| 산출물 | pm-skills로 product discovery · 비즈니스 모델 캔버스 · North Star 지표 · PRD · 유저 스토리. manyfast로 기능 명세 · 와이어프레임(30쪽) · 정책. ID를 코드 계획 문서와 연결 |
| 리스크 정의 | 답변마다 생길 수 있는 리스크를 오류 유형 3가지(검색 오류 · 수치 환각 · 오거절)로 정의하고, 이를 기준으로 가드레일과 수용 기준을 분리 |

![기획 산출물](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-40.png)

## 디자인 시스템

```mermaid
flowchart LR
    W["와이어프레임<br/>manyfast 30쪽"] --> P["pen.dev 프로토타입<br/>고객 25개 상태 + 운영자 3화면"] --> T["디자인 토큰 매핑<br/>색 · 서체 → shadcn 변수"] --> C["컴포넌트화<br/>웹 표준 · 접근성을 갖춘 React"]
```

- 색 · 서체 · 간격 · 그림자 · 모서리를 토큰으로 고정하고, `frontend/DESIGN.md`로 작업 가이드라인을 확정한 뒤 컴포넌트를 만들었다.
- 화면은 의미 토큰만 쓰고, 대비 · 금지 색 클래스를 스크립트로 검사한다.
- 서체는 D2Coding, 주 색은 brand-600 `#2257e8`.

![디자인 시스템](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-41.png)
