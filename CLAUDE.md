# 트레이딩 성과 리포트 (공개 저장소)

MT5 거래 기록을 보여주는 리포트 웹앱. 파일 하나: `TradingPerformanceReport.html` (약 100KB, GitHub Pages).

## 데이터 흐름
- MT5 EA `GistTradeSync.mq5`(사용자 PC, 이 저장소에 없음)가 `OnTradeTransaction`으로 거래를 **GitHub Gist**에 실시간 업로드
- 웹앱은 같은 Gist를 읽어 리포트 표시. Gist ID·토큰은 브라우저 localStorage(`github_gist_id`, `github_gist_token`)에만
- AI 분석용 Claude API 키도 localStorage(`claude_api_key`)에만 — 저장소에 절대 넣지 않기
- **PC 두 대**에서 EA가 돌기 때문에 저장 전 병합(merge-before-push)이 필수. 예전에 서로 덮어쓰는 버그와 saveToGist() 덮어쓰기 버그를 고친 적 있음 → Gist에 쓰는 코드를 고칠 때 이 부분 회귀 주의

## 작업 방법
- 공개 저장소 — 계좌번호·잔고·Gist ID·키 같은 값을 코드나 이 문서에 넣지 않기
- 수정 후 헤드리스 브라우저로 확인(Gist는 가짜 데이터로)
- 한국어로 쉽게 설명
