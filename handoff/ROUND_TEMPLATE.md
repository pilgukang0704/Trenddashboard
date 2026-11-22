# 최신화 라운드 표준 지시서 (공식, 사용자 2026-11-20)

2026-11-20 라운드에서 확정한 절차다. 다음 라운드부터 Claude는 이 파일을 복사해
`handoff/<YYYY-MM-DD>_round/01_claude_prompt.md`를 만든다. `<...>` 값만 채운다.
라운드 중 문제가 생기면 같은 폴더에 02 이후 번호로 추가 지시를 쓴다.

## Claude가 지시서 쓰기 전에 할 일
- fresh `status`를 직접 실행한다. 확인할 것: finish queue 0, open_pages·open_detail_packages 비어 있음, 직전 라운드 S3 증빙 존재.
- status에 오류 문구(예: `legacy_open_transactions.error`)가 있으면 "무시"라고 쓰기 전에 그 함수의 호출자를 모두 grep한다. 수집 preflight에도 쓰이면 라운드 전에 원인부터 고친다.
  - 2026-11-20 사례: 깨진 junction 하나 때문에 첫 계정에서 STOP이 났다.
- 지시서에 쓰는 기준 수치는 직전 공개본 값이다(`docs/REBOOT_HANDOFF.md` 맨 위). 날짜는 실제 라운드 날짜로 미리 채운다.
- `scripts/vlm_flow.py`를 라운드 중에 고쳤다면, 실행 중인 수집기는 예전 코드다.
  - 반영하려면 수집기가 `waiting: Meta pacing`이고 저장소 잠금을 잡지 않은 순간에 종료한 뒤, `collect-round`를 1회 실행한다.
  - 강제 종료는 사용자 승인을 받는다.

---

# 최신화 라운드 <YYYY-MM-DD>
- 작성: claude, <YYYY-MM-DD> KST
- 상태: IN_PROGRESS
- 이전 파일: 없음 (새 주제). 직전 문서는 `<직전 라운드 최종 보고 경로>`다.

## 시작 전
- 세션 시작 시 AGENTS.md의 한글 확인 1회(`print('한글')`)를 한다.
- `docs/REBOOT_HANDOFF.md`와 fresh `status`를 한 번 본다.
  - status의 `refresh round <직전 날짜> collected ... release once to S3 ... if not yet published`는 이미 끝난 안내다. 다시 배포하지 않는다.
- GitHub에서 pull·merge·push하지 않는다.

## 진행
1. `collect-round --round <YYYY-MM-DD>`로 시작한다.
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
- 커밋 메시지: `최신화 라운드 <YYYY-MM-DD> 반영 (전 계정)`
- 승인 대기 없이 진행한다. 아래가 모두 PASS면 S3 publish까지 간다. 하나라도 FAIL이면 `NN_codex_stop.md`를 쓰고 멈춘다.
  - 공개 validator PASS
  - 공개 전체 Base·Detail이 운영 terminal 값과 일치한다(불일치 0).
  - 직전 공개본(<직전 커밋>: <계정>계정 / <게시물>게시물 / <자산>자산) 대비 게시물·자산 수가 줄지 않았다. 1 % 넘게 줄면 STOP이다.
  - UI 게이트: `<직전 커밋>` 대비 HTML/CSS/JS 차이가 없다. 화면 변경을 함께 배포하는 라운드면 허용 범위를 여기에 적는다.
- publish 전에 diff 요약을 `02_codex_report.md`에 한 단락으로 덧붙인다: 계정 수, 게시물·자산 증감, 변경 파일 종류.
- S3 live verify 증빙은 `data/review/vlm/refresh_<YYYYMMDD>_s3_live.json`(`S3_LIVE_BYTES_PASS`)이다. publish·verify·SSO 실패는 재시도하지 않고 멈춘다.
- 그다음 `sync_trend_snowflake.py --kind round --round <YYYY-MM-DD>`를 1회 실행한다.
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
