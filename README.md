# 교육 격차 탐색기 (Education Gap Explorer)

UN SDG 4.1.2 완료율 데이터로, 나라 평균 뒤에 숨은 "뒤처진 집단"을 보여주는 인터랙티브 웹 프로토타입입니다.

- 데이터: UN SDG Global Database 2026.Q2.2, 지표 SE_TOT_CPLR(초등·전기중등·후기중등 완료율)
- 집단: 성별(2) × 도농(2) × 소득 5분위(5) = 나라마다 20개 집단
- 화면: 전체 보기(점 격자, 초등→전기중등→후기중등 애니메이션) → 궤도(한 나라 20개 집단) → 카드(PNG 저장)
- 자연어 질문창: 질문을 구조화된 조회로 바꾸고, 숫자는 모두 내장 데이터에서 가져옵니다.

## 실행

`index.html`을 브라우저로 열면 됩니다. 데이터는 파일 안에 들어 있고, 글꼴은 `fonts/`에 있습니다.
AI 해석(Claude)은 claude.ai 아티팩트 안에서만 동작하며, 그 밖에서는 규칙 기반 해석으로 답합니다.

## 글꼴

Pretendard (SIL Open Font License 1.1) — https://github.com/orioncactus/pretendard
