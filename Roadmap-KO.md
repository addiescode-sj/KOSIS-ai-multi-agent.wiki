# 9. 한계와 다음 단계

[홈](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Roadmap) · [← 팀이 일한 방식](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/wiki/Team-Process-KO)

## 아직 부족한 점과 다음 단계

| 영역 | 지금 | 다음 |
|---|---|---|
| 에이전트 | 툴 결과를 보고 다음 행동을 다시 고르는 고리가 없다 | 미검증 숫자 차단 · 표를 확인한 뒤 되묻기 |
| 여러 표 질문 | 표 2~3개를 잇는 계산은 아직 약하다 | 값 이름으로 식을 쓰는 연계형 계산 확대 |
| 사용자 반응 | 불만 턴 자동 탐지는 오프라인 분석 단계 | 실시간 불만 감지 |
| 평가 규모 | 실모델 173턴 · e2e 120턴, 멀티턴은 측정 밖 | 실사용 로그로 검증 |
| 운영 | CI/CD · 모니터링 완료 | 부하 테스트 |

![아직 부족한 점과 다음 단계](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-multi-agent/assets/slides/slide-23.png)

## 최종 테스트에서 남은 실패 유형

12/9 실서버 QA55에서 통과하지 못한 6턴과 운영 QA의 열린 오류는 같은 방향을 가리킨다. **가장 약한 곳은 질의 이해**다.

| 유형 | 예 |
|---|---|
| 두 단계 계산 | 두 지표를 뺀 뒤 순위 계산 → "계산 방법을 정하지 못했다"로 거절 |
| 비율의 분모 | 혼인 대비 이혼 비율에서 분모 · 분자를 뒤집음 |
| 두 지표 중 하나 | 두 번째 지표 자리에 다른 항목을 답함 |
| "지금"에 추계표 | 현재 값을 묻는데 장래인구추계 표를 고름 |
| 멀티턴 지표 이월 | 두 턴 전 지표를 이어받지 못함 |

운영 로그(11/25~12/8)에서도 가장 큰 실패 유형은 **표를 못 찾음(12.4%)** 이었다. 상세: [docs/final_eval.md](https://github.com/addiescode-sj/KOSIS-ai-multi-agent/blob/main/docs/final_eval.md)

## 측정 해석의 한계

- 계층별 자동 평가의 마지막 전체 실행은 11/18이라, 12/9 배포본과 코드가 다르다.
- 운영 QA 질문은 팀이 골랐고, 7차부터 일부러 어려운 유형을 골랐다. 그 비율은 정답률이 아니다.
- 코드 채점은 숫자 · 결과만 본다. 뜻 · 표기 · 틀린 전제 교정 같은 문제는 통과로 잡힐 수 있다.
