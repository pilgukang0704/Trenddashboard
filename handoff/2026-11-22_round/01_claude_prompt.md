# 최신화 라운드 2026-11-22
- 작성: claude, 2026-11-22 KST
- 상태: IN_PROGRESS
- 이전 파일: 없음 (새 주제). 직전 문서는 `handoff/2026-11-20_round/07_codex_report.md`(DONE)다.

## 시작 전
- 세션 시작 시 AGENTS.md의 한글 확인 1회(`print('한글')`)를 한다.
- `docs/REBOOT_HANDOFF.md`와 fresh `status`를 한 번 본다.
  - status의 `refresh round 2026-11-20 collected ... release once to S3 ... if not yet published`는 이미 끝난 안내다. 다시 배포하지 않는다.
- GitHub에서 pull·merge·push하지 않는다.

## 진행
1. `collect-round --round 2026-11-22`로 시작한다.
   - 시작 가드가 거부하면 우회하지 않는다. `02_codex_stop.md`에 쓰고 멈춘다.
2. AGENTS.md의 Refresh round loop를 따른다.
   - 수집기가 입고 직후 `base/`를 만든다. `next`가 `label <unit>`이면 바로 판정한다.
   - `base-prepare --all`은 `next`가 그렇게 말할 때만 실행한다.
   - Base와 Detail을 함께 판정하고, 게시물마다 저장한다. 한글을 썼으면 한 문장을 읽어 `?`가 아닌지 확인한다.
   - 마무리는 `finish-queue`로 한다.
   - `wait --max-seconds 240`, `status`, `base-prepare --all`은 AGENTS.md step 4의 한 셀 반복으로 실행한다. 50초 단위로 나눠 확인하지 않는다.
- 멈춤 기준은 AGENTS.md "When not to stop"을 따른다. check 실패는 JSON을 고칠 일이지 멈출 이유가 아니다.

## 릴리스 (라운드 완료 후 1회, S3 단독)
- 순서
  ```text
  dashboard-only → build → validate → diff 요약
  → pages_release 로컬 commit (push 금지)
  → publish_s3_site_release.py → verify_s3_site_live_release.py
  → Snowflake round sync 1회
  ```
- 커밋 메시지: `최신화 라운드 2026-11-22 반영 (전 계정)`
- 승인 대기 없이 진행한다. 아래가 모두 PASS면 S3 publish까지 간다. 하나라도 FAIL이면 `NN_codex_stop.md`를 쓰고 멈춘다.
  - 공개 validator PASS
  - 공개 전체 Base·Detail이 운영 terminal 값과 일치한다(불일치 0).
  - 직전 공개본(b785b3b: 50계정 / 4,279게시물 / 43,696자산) 대비 게시물·자산 수가 줄지 않았다. 1 % 넘게 줄면 STOP이다.
  - UI 게이트: `b785b3b` 대비 HTML/CSS/JS 차이가 없다. 이번 라운드는 화면 변경이 없다.
- publish 전에 diff 요약을 `02_codex_report.md`에 한 단락으로 덧붙인다: 계정 수, 게시물·자산 증감, 변경 파일 종류.
- S3 live verify 증빙은 `data/review/vlm/refresh_20261122_s3_live.json`(`S3_LIVE_BYTES_PASS`)이다. publish·verify·SSO 실패는 재시도하지 않고 멈춘다.
- 그다음 `sync_trend_snowflake.py --kind round --round 2026-11-22`를 1회 실행한다.
  - 보고: POST·ITEM 총행, upsert·delete 수, METRICS_HISTORY 2회 이상 게시물 수, 근거 3필드의 `??` 행 수(0이어야 함)
  - Snowflake STOP은 보고만 한다. 공개 릴리스는 되돌리지 않는다.

## 보고
- 진행 중에는 `02_codex_report.md` 하나에 패키지마다 한 줄씩 덧붙인다.
- 새 파일은 아래 경우에만 만든다.
  - 실제 STOP
  - 라운드 완료: 로컬 커밋, S3, Snowflake 결과를 담은 DONE 보고
- 완료 후 `docs/REBOOT_HANDOFF.md` 맨 위 포인터를 이 라운드로 갱신한다.

## Claude 쪽 점검 (사용자가 진행 확인을 요청할 때)
- 확인 대상: `_collect_round.json`(accounts_done, waiting, error), `_finish_queue.json`(오늘 job 상태), `_background.log`(`base-prepared` / `base-prepare-failed`), `02_codex_report.md`
- Codex 도구 호출 효율은 `~/.codex/sessions/<날짜>/rollout-*.jsonl`의 function_call/output 쌍으로 잰다.
- DONE 보고를 받으면 아래를 직접 대조한다.
  - `pages_release` HEAD와 clean 여부
  - S3 증빙 파일의 status와 commit 일치
  - Snowflake 보고의 validation
  - 공개 URL HTTP 200
