# 최신화 라운드 2026-11-20
- 작성: claude, 2026-11-20 KST (사용자 요청: "다음 라운드 시작하자")
- 상태: IN_PROGRESS
- 이전 파일: 없음 (새 주제). 직전 문서는 `handoff/2026-11-17_two-asset-relabel/12_codex_report.md` (DONE)이다.

## 시작 전 (Claude가 11/20에 fresh status로 확인함)
- `docs/REBOOT_HANDOFF.md`를 읽고 fresh `status`를 한 번 본다.
- status의 `refresh round 2026-11-16 collected (50/50): release once to S3 ... if not yet published`는 이미 끝난 안내다. 다시 배포하지 않는다.
  - 11/16 라운드 증빙: `data/review/vlm/refresh_20261116_s3_live.json` (`S3_LIVE_BYTES_PASS`, local commit `1c56145`)
  - 그 뒤 11/17 보정 배포: local commit `f09b616`, 증빙 `fix_20261117_s3_live.json`. 이것은 라운드가 아니다.
- 대기열은 비어 있다: queued 0, running 없음, halted 없음, open_pages·open_detail_packages 없음.
- `legacy_open_transactions`에 `[WinError 3] ... registry_approval_20260924\node_modules` 오류가 보인다.
  - 원인: 9/24에 만든 symlink가 사라진 Codex 런타임 경로(`.cache/codex-runtimes/...`)를 가리킨다. 레거시 트랜잭션과 무관하다.
  - status 표시만의 문제다. 이것 때문에 멈추지 않는다. 링크·폴더를 고치거나 지우지 않는다.
  - 단, `collect-round`나 commit 명령이 이 오류로 실제로 거부되면 그때는 `02_codex_stop.md`에 쓰고 멈춘다.
- 작업 트리의 `REBOOT_RESUME.txt`, `docs/ARCHITECTURE.md`, `docs/REBOOT_HANDOFF.md` 미커밋 변경은 메모 갱신분이다. 되돌리지 않는다.
- GitHub에서 pull·merge·push하지 않는다.

## 진행
1. 세션 시작 시 AGENTS.md의 한글 확인 1회(`print('한글')`)를 한다.
2. `collect-round --round 2026-11-20`으로 시작한다.
   - 시작 가드가 직전 라운드(2026-11-16) 배포를 확인한다. 거부되면 우회하지 않고 `02_codex_stop.md`에 쓰고 멈춘다.
3. AGENTS.md의 Refresh round loop로 라벨링한다.
   - Base와 Detail을 함께 판정하고, 게시물 하나 저장할 때마다 `base_task.json`에 쓴다.
   - 한글 근거를 썼으면 저장 후 한 문장을 읽어 `?`가 아닌지 확인한다.
   - 마무리는 `finish-queue`, 기다릴 때는 `wait --max-seconds 240`을 AGENTS.md step 4의 셀 그대로 쓴다.
- 멈춤 기준은 AGENTS.md "When not to stop"을 따른다. check 실패는 JSON을 고칠 일이지 멈출 이유가 아니다.

## wait 측정 (이번 라운드에서 확인할 것)
- 11/17에 wait를 "한 셀 안에서 exec_command → write_stdin 반복"으로 바꿨다. 실제로 줄었는지 처음 확인하는 라운드다.
- 처음 wait 3회 동안 회당 도구 호출 수, 실제 대기 시간, 결과 유실 여부를 잰다.
  - `02_codex_report.md`에 한 줄로 쓴다. 예: `wait 3회: 1.0 호출/회, 240초, 결과 유실 0`
  - 셀이 300초에 끊겨 결과를 잃은 적이 있으면 그 사실과 횟수도 쓴다. 멈추지는 않는다.

## 릴리스 (라운드 완료 후 1회, S3 단독)
- 순서는 `docs/VLM_FLOW.md` Release 절을 따른다.
  ```text
  dashboard-only → build → validate → diff 요약
  → pages_release 로컬 commit (push 금지)
  → publish_s3_site_release.py → verify_s3_site_live_release.py
  → Snowflake round sync 1회
  ```
- 커밋 메시지: `최신화 라운드 2026-11-20 반영 (전 계정)`
- 승인 대기 없이 진행한다. 아래가 모두 PASS면 S3 publish까지 간다. 하나라도 FAIL이면 `NN_codex_stop.md`를 쓰고 멈춘다.
  - 공개 validator PASS
  - 공개 전체 Base·Detail이 운영 terminal 값과 일치(불일치 0)
  - 직전 공개본(11/17 보정본 `f09b616`: 50계정 / 4,175게시물 / 42,588자산) 대비 게시물·자산 수가 줄지 않음. 1 % 넘게 줄면 STOP
  - UI 게이트: `f09b616` 대비 HTML/CSS/JS 차이가 없어야 한다(이번 라운드는 화면 변경 없음). 차이가 있으면 STOP
- publish 전에 diff 요약을 `02_codex_report.md`에 한 단락으로 덧붙인다: 계정 수, 게시물·자산 증감, 변경 파일 종류.
- S3 live verify 증빙: `data/review/vlm/refresh_20261120_s3_live.json` (`S3_LIVE_BYTES_PASS`)
  - publish·verify 실패나 SSO 갱신 실패는 재시도하지 않고 실패 지점을 쓰고 멈춘다.
- 그다음 `sync_trend_snowflake.py --kind round --round 2026-11-20`을 1회 실행한다.
  - 보고: POST·ITEM 총행, upsert·delete 수, METRICS_HISTORY 2회 이상 게시물 수, 근거 3필드의 `??` 행 수(0이어야 함)
  - Snowflake STOP은 보고만 하고 공개 릴리스는 되돌리지 않는다.

## 참고: 계정 점검
- 11/16 라운드는 50/50 DONE, 오류 없음.
- yjinpp는 공개 최신 게시물이 10/9이고 Meta가 계속 new=0, COMPLETE다. 사용자 결정으로 계정은 유지한다.
  - 이번에도 new=0이면 보고서에 한 줄 남기고 계속한다. Meta 오류면 기존 규칙대로 STOP.

## 보고
- 진행 중에는 `02_codex_report.md` 하나에 패키지마다 한 줄씩 덧붙인다(wait 측정 줄 포함).
- 새 파일은 아래 시점에만 만든다.
  - 실제 STOP
  - 라운드 완료: 로컬 커밋, S3 publish·verify, Snowflake 결과
- 라운드 완료 후 `docs/REBOOT_HANDOFF.md` 맨 위 포인터를 이 라운드로 갱신한다.
