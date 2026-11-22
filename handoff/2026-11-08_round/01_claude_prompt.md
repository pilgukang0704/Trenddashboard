# 최신화 라운드 2026-11-08 (빈 디자인 파일럿 176장 함께 공개)
- 작성: claude, 2026-11-08 KST (사용자 확인 후 전달)
- 상태: IN_PROGRESS
- 이전 파일: 없음 (새 주제). 직전: `handoff/2026-11-06_round/19_codex_report.md` (DONE_WITH_DEFERRALS)

## 시작 전
- `docs/REBOOT_HANDOFF.md`와 fresh `status`를 확인한다.
  - collector, finish queue, 열린 package가 비어 있어야 한다.
- 시작 가드가 직전 라운드(2026-11-06) 배포를 확인한다. 거부되면 우회하지 말고 `NN_codex_stop.md`에 쓰고 멈춘다.
- 파일럿 보류 24장/7게시물은 이번 라운드에서 다시 열지 않는다.

## 진행
- `collect-round --round 2026-11-08`로 시작한다. 그 뒤는 AGENTS.md의 Refresh round loop를 따른다.
  - Base와 Detail은 함께 판정한다.
  - 마무리는 `finish-queue`를 쓰고, 기다릴 때는 `wait`를 쓴다.
- 멈춤 기준은 AGENTS.md "When not to stop"을 따른다.

## 릴리스 (라운드 완료 후 1회)
- 커밋 메시지: `최신화 라운드 2026-11-08 반영 (전 계정)`
- push 전 diff 보고 파일에 아래를 쓴다.
  - 계정, 게시물, 자산 증감과 변경 파일 종류
  - 빈 디자인 파일럿 재판정 이미지: 176장 / 57게시물, 보류 24장
  - 도식화 유지 여부: S3 catalog 참조, 82px / opacity 0.85 / multiply, 옛 표시 파일 411개가 다시 생기지 않았는지
- live verify(LIVE_BYTES_PASS)를 한다.
  - 브라우저 도구를 쓸 수 없으면 멈추지 않는다. 보고서에 한 줄 남기고 다음으로 간다. Claude가 HTTP로 확인한다.
- 그다음 `sync_trend_snowflake.py --kind round --round 2026-11-08`을 1회 실행한다.
  - 파일럿 176장이 공개본에 들어간 뒤이므로 공개 일치 검증을 통과해야 한다.
  - 보고 항목: POST·ITEM 총행, upsert·delete 수, METRICS_HISTORY 2회 이상인 게시물 수
  - Snowflake STOP이 나면 보고만 한다. 공개 릴리스는 되돌리지 않는다.

## 보고
- 진행 중: `02_codex_report.md` 하나에 패키지마다 한 줄씩 덧붙인다.
- 새 파일은 아래 시점에만 만든다.
  - 릴리스 push 전 diff 보고
  - Snowflake 동기화 완료
  - 실제 STOP
