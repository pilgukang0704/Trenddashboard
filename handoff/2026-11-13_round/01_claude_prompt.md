# 최신화 라운드 2026-11-13
- 작성: claude, 2026-11-13 KST (사용자 요청: "신규 라운드 지시서")
- 상태: IN_PROGRESS
- 이전 파일: 없음 (새 주제). 직전 문서는 아래 두 개다.
  - `handoff/2026-11-11_round/05_codex_report.md` (11/11 라운드 DONE)
  - `handoff/2026-11-13_s3-hosting/06_codex_report.md` (S3 단독 호스팅 전환 DONE)

## 시작 전
- `docs/REBOOT_HANDOFF.md`와 fresh `status`를 확인한다.
  - 06 기준 상태: 열린 package 없음, finish queue 0, collector DONE
  - status의 `release once to S3 ... if not yet published` 문구는 11/11 라운드 것이다. 이미 끝났으므로 재배포하지 않는다.
- 시작 가드가 직전 라운드(2026-11-11)의 배포를 확인한다.
  - 증빙은 `data/review/vlm/refresh_20261111_s3_live.json`(`S3_LIVE_BYTES_PASS`, local commit `85e4e40`)이다.
  - 가드가 거부하면 우회하지 않는다. `02_codex_stop.md`에 쓰고 멈춘다.
- GitHub에서 pull·merge하지 않는다. 원격 main에는 S3 이동 안내 커밋이 있지만 local release 이력과 섞으면 안 된다.

## 진행
- `collect-round --round 2026-11-13`로 시작한다. 그 뒤는 AGENTS.md의 Refresh round loop를 따른다.
  - Base와 Detail을 함께 판정한다.
  - 마무리는 `finish-queue`로, 기다릴 때는 `wait`로 한다.
- 멈춤 기준은 AGENTS.md "When not to stop"을 따른다. check 실패는 JSON을 고칠 일이다. 멈출 이유가 아니다.

## 릴리스 (라운드 완료 후 1회, S3 단독)
- 순서는 `docs/VLM_FLOW.md` Release 절(11/13 개정)을 따른다.
  ```text
  dashboard-only → build → validate → diff 요약
  → pages_release 로컬 commit (push 금지)
  → publish_s3_site_release.py → verify_s3_site_live_release.py
  → Snowflake round sync 1회
  ```
- 커밋 메시지: `최신화 라운드 2026-11-13 반영 (전 계정)`
- 이번 라운드는 승인 대기 없이 진행한다. 아래 확인이 모두 PASS이면 S3 publish까지 간다. 하나라도 FAIL이면 `NN_codex_stop.md`를 쓰고 멈춘다.
  - 공개 validator PASS
  - 공개 전체 Base·Detail이 운영 terminal 값과 일치한다. 불일치는 0이어야 한다.
  - 직전 공개본(11/11) 대비 게시물·자산 수가 줄지 않았다. >1 % 감소는 STOP이다.
  - 기존 UI가 유지된다: 4개 탭(Attributes 포함), 모바일 Categories 버튼, 도식화 S3 catalog 참조
- publish 전에 diff 요약을 `02_codex_report.md`에 한 단락으로 덧붙인다. 내용은 계정 수, 게시물·자산 증감, 변경 파일 종류다.
- S3 live verify 증빙은 `data/review/vlm/refresh_20261113_s3_live.json`(`S3_LIVE_BYTES_PASS`)이다.
  - publish나 verify가 실패하면 재시도하지 않는다. 실패 지점을 쓰고 멈춘다.
  - SSO 갱신 실패도 STOP이다.
  - GitHub에 push하지 않는다. Pages 배포 단계는 이제 없다.
  - 브라우저 도구를 쓸 수 없으면 멈추지 않는다. 보고서에 한 줄 남기고 다음으로 간다. 바이트 검증 PASS가 기준이다.
- 그다음 `sync_trend_snowflake.py --kind round --round 2026-11-13`을 1회 실행한다.
  - 보고 항목: POST·ITEM 총행, upsert·delete 수, METRICS_HISTORY 2회 이상인 게시물 수
  - Snowflake STOP이 나면 보고만 한다. 공개 릴리스는 되돌리지 않는다.

## 보고
- 진행 중에는 `02_codex_report.md` 하나에 패키지마다 한 줄씩 덧붙인다.
- 새 파일은 아래 시점에만 만든다.
  - 실제 STOP
  - 라운드 완료: 로컬 커밋, S3 publish·verify, Snowflake 결과
