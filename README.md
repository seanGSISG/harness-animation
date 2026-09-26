# 하네스 조립 라인

[revfactory/harness](https://github.com/revfactory/harness)가 요청 한 줄을 에이전트 팀과 스킬로 바꾸는 과정을 2분짜리 애니메이션으로 보여 주는 페이지입니다.

**바로 보기:** https://revfactory.github.io/harness-animation/

## 담긴 내용

"리서치 하네스 구성해줘"라는 요청 하나가 팀이 되기까지를 장면 12개로 나눠 보여 줍니다.

| 장면 | 내용 |
| --- | --- |
| 도입 | 요청 한 줄에 harness 스킬이 발동하고 여덟 단계가 나타남 |
| Phase 0 현황 감사 | 기존 에이전트·스킬·CLAUDE.md를 확인해 신규 구축으로 정함 |
| Phase 1 도메인 분석 | 요청을 조사 4건과 통합 1건으로 나누고 의존 관계를 찾음 |
| Phase 2 팀 아키텍처 설계 | 팀 구조 6가지 중 팬아웃/팬인, 실행 방식은 에이전트 팀을 고름 |
| Phase 3 에이전트 정의 | 팀원마다 `.claude/agents/` 역할 파일을 만듦 |
| Phase 4 스킬 생성 | 스킬을 만들고, 메타데이터·본문·참고 자료를 단계별로 불러옴 |
| Phase 5 통합·오케스트레이션 | 오케스트레이터 스킬로 팀원을 묶고 CLAUDE.md에 규칙을 등록 |
| Phase 6 검증·테스트 | 구조, 스킬 효과, 발동 조건, 데이터 경로를 점검 |
| Phase 7 하네스 진화 | 피드백을 받아 고치고 변경 이력에 기록 |
| 실행 · 효과 · 시작하기 | 다음 세션에서 팀이 실제로 도는 모습, A/B 실험 결과, 설치 방법 |

주소 끝에 `#p5`처럼 붙이면 해당 장면에서 멈춘 채로 열립니다. 쓸 수 있는 값은 `intro`, `p0`~`p7`, `run`, `result`, `start`입니다.

## 참고

- 애니메이션 속 리서치 팀은 harness 저장소의 `references/team-examples.md` 예시 1을 바탕으로 했습니다. 스킬 이름, 파일 이름, 날짜는 설명을 위해 붙인 예시입니다.
- 효과 수치는 [revfactory/claude-code-harness](https://github.com/revfactory/claude-code-harness)의 A/B 실험 결과입니다(n=15, 저자 측정, 제3자 재현 대기 중).
- 파일 하나(`index.html`)로 이루어져 있고, 애니메이션에는 [GSAP](https://gsap.com/)을 CDN으로 불러와 씁니다.
