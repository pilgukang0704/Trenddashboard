# 최신화 라운드 2026-11-09 (빈 디자인 정리 355장 + Attributes 탭 함께 공개)
- 작성: claude, 2026-11-09 KST (사용자 요청: "지금 라운드 돌리자")
- 상태: IN_PROGRESS
- 이전 파일: 없음 (새 주제). 직전: `handoff/2026-11-08_round/04_codex_report.md`, `handoff/2026-11-08_blank-design-batch/12_codex_report.md`, `handoff/2026-11-09_attribute-breakdown/04_codex_report.md`

## 시작 전
- `docs/REBOOT_HANDOFF.md`와 fresh `status`를 확인한다.
  - collector, finish queue, 열린 package가 비어 있어야 한다.
- 시작 가드가 직전 라운드(2026-11-08, `4713269`) 배포를 확인한다. 거부되면 우회하지 말고 `NN_codex_stop.md`에 쓰고 멈춘다.
- 빈 디자인 정리의 보류 이미지(파일럿 24장, b1~b3 보류분)는 다시 열지 않는다.

## 진행
- `collect-round --round 2026-11-09`로 시작한다. 그 뒤는 AGENTS.md의 Refresh round loop를 따른다.
  - Base와 Detail을 함께 판정한다.
  - 마무리는 `finish-queue`, 기다릴 때는 `wait`를 쓴다.
- 멈춤 기준은 AGENTS.md "When not to stop"을 따른다.

## 릴리스 (라운드 완료 후 1회)
- 커밋 메시지: `최신화 라운드 2026-11-09 반영 (전 계정)`
- push 전 diff 보고 파일에 아래를 쓴다.
  - 계정, 게시물, 자산 증감과 변경 파일 종류
  - **빈 디자인 정리 재판정 이미지**: b1 145 + b2 166 + b3 44 = 355장. 공개본의 Base·Detail이 현재 생산 값과 일치하는지 확인한다.
  - **Attributes 탭 포함 여부**
    - 공개 `index.html`에 네 번째 탭과 UI 모듈이 들어갔는지
    - 기존 세 탭이 유지되는지
    - 04의 검증 6건을 새 공개 빌드 데이터로 다시 계산한 값. 새 게시물이 들어오므로 숫자가 바뀌는 것은 정상이다. 화면 값과 직접 계산한 값이 같은지만 본다.
  - 도식화 유지: S3 catalog 참조, 82px / opacity 0.85 / multiply, 옛 표시 파일 411개가 다시 생기지 않았는지
- live verify(LIVE_BYTES_PASS)를 한다.
  - 브라우저 도구를 쓸 수 없으면 멈추지 않는다. 보고서에 한 줄 남기고 다음으로 간다. Claude가 HTTP로 확인한다.
- 그다음 `sync_trend_snowflake.py --kind round --round 2026-11-09`을 1회 실행한다.
  - 보고 항목: POST·ITEM 총행, upsert·delete 수, METRICS_HISTORY 2회 이상인 게시물 수
  - Snowflake STOP이 나면 보고만 한다. 공개 릴리스는 되돌리지 않는다.

## 보고
- 진행 중: `02_codex_report.md` 하나에 패키지마다 한 줄씩 덧붙인다.
- 새 파일은 아래 시점에만 만든다.
  - push 전 diff 보고
  - Snowflake 동기화 완료
  - 실제 STOP
