# 최신화 라운드 2026-11-11
- 작성: claude, 2026-11-11 KST (사용자 요청: "다음 라운드 진행")
- 상태: IN_PROGRESS
- 이전 파일: 없음 (새 주제). 직전: `handoff/2026-11-09_round/09_codex_report.md` (11/09 라운드 DONE)

## 시작 전
- `docs/REBOOT_HANDOFF.md`와 fresh `status`를 확인한다.
  - Claude 확인(11/11): collector 11/09 라운드 50/50 DONE·alive=false, error null. 열린 package와 finish queue가 비어 있어야 한다.
- 시작 가드가 직전 라운드(2026-11-09, `c4a8a51`)의 배포를 확인한다. 증빙은 이미 `data/review/vlm/refresh_20261109_live.json`에 있다.
  - 가드가 거부하면 우회하지 않는다. `02_codex_stop.md`에 쓰고 멈춘다.
- 11/09 릴리스와 Snowflake 동기화는 끝났다. 다시 실행하지 않는다.
- 빈 디자인 정리의 보류 이미지는 다시 열지 않는다.

## 진행
- `collect-round --round 2026-11-11`로 시작한다. 그 뒤는 AGENTS.md의 Refresh round loop를 따른다.
  - Base와 Detail을 함께 판정한다.
  - 마무리는 `finish-queue`로, 기다릴 때는 `wait`로 한다.
- 멈춤 기준은 AGENTS.md "When not to stop"을 따른다. check 실패는 JSON을 고칠 일이다. 멈출 이유가 아니다.

## 릴리스 (라운드 완료 후 1회)
- 커밋 메시지: `최신화 라운드 2026-11-11 반영 (전 계정)`
- 이번 라운드는 승인 대기 없이 진행한다. 아래 확인이 모두 PASS이면 push까지 간다. 하나라도 FAIL이면 `NN_codex_stop.md`를 쓰고 멈춘다.
  - 공개 validator PASS
  - 공개 전체 Base·Detail이 운영 terminal 값과 일치한다(11/09에 고친 우선순위 그대로). 불일치가 0이어야 한다.
  - 직전 live 대비 게시물·자산 수가 줄지 않았다(>1 % 감소는 STOP).
  - 기존 UI가 유지된다: 4개 탭(Attributes 포함), 모바일 Categories 버튼, 도식화 S3 catalog 참조
- push 전에 diff 요약을 `02_codex_report.md`에 한 단락으로 덧붙인다. 내용은 계정 수, 게시물·자산 증감, 변경 파일 종류다.
- push 후 live verify를 한다. 증빙은 `data/review/vlm/refresh_20261111_live.json`에 남긴다(LIVE_BYTES_PASS).
  - Pages deploy가 timeout이나 실패로 끝나면 재시도하지 않는다. 보고서에 실패 지점을 쓰고 멈춘다. Actions 재실행은 사용자가 한다.
  - 브라우저 도구를 쓸 수 없으면 멈추지 않는다. 보고서에 한 줄 남기고 다음으로 간다.
- 그다음 `sync_trend_snowflake.py --kind round --round 2026-11-11`을 1회 실행한다.
  - 보고 항목: POST·ITEM 총행, upsert·delete 수, METRICS_HISTORY 2회 이상인 게시물 수
  - Snowflake STOP이 나면 보고만 한다. 공개 릴리스는 되돌리지 않는다.

## 보고
- 진행 중에는 `02_codex_report.md` 하나에 패키지마다 한 줄씩 덧붙인다.
- 새 파일은 아래 시점에만 만든다.
  - 실제 STOP
  - 라운드 완료: 커밋, live verify, Snowflake 결과
