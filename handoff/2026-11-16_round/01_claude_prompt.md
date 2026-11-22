# 최신화 라운드 2026-11-16 + 콘텐츠 목록 자동 대상 필터 수정
- 작성: claude, 2026-11-16 KST (사용자 요청: "화면 수정도 같이 넣어서 라운드 시작 지시")
- 상태: IN_PROGRESS
- 이전 파일: 없음 (새 주제). 직전 문서는 `handoff/2026-11-13_round/06_codex_report.md` (11/13 라운드 DONE)이다.

## 시작 전
- `docs/REBOOT_HANDOFF.md`와 fresh `status`를 확인한다.
  - status의 `release once to S3 ... if not yet published` 문구는 11/13 라운드 것이다. 이미 배포를 마쳤으므로 다시 배포하지 않는다.
- 시작 가드가 직전 라운드(2026-11-13)의 배포를 확인한다.
  - 증빙은 `data/review/vlm/refresh_20261113_s3_live.json`(`S3_LIVE_BYTES_PASS`, local commit `d8e7211`)이다.
  - 가드가 거부하면 우회하지 않는다. `02_codex_stop.md`에 쓰고 멈춘다.
- GitHub에서 pull·merge·push하지 않는다.

## 진행
1. `collect-round --round 2026-11-16`로 시작한다.
   - 수집기는 백그라운드로 돈다. 그동안 아래 2번 화면 수정을 먼저 한다.
2. 화면 수정 (아래 "화면 수정" 절)
3. 수정이 끝나면 AGENTS.md의 Refresh round loop로 라벨링한다.
   - Base와 Detail을 함께 판정한다.
   - 마무리는 `finish-queue`로, 기다릴 때는 `wait`로 한다.
   - 라벨할 unit이 이미 있으면 라벨링을 먼저 해도 된다. 화면 수정은 릴리스 전까지만 끝나면 된다.
- 멈춤 기준은 AGENTS.md "When not to stop"을 따른다. check 실패는 JSON을 고칠 일이다. 멈출 이유가 아니다.

## 화면 수정: 자동 선택된 속성 대상이 콘텐츠 목록을 좁히는 문제
**증상 (사용자 신고, Claude 재현).** 크리에이터를 nnnyr_로 고르고 다른 필터는 모두 비운다. 그러면 콘텐츠 목록에 13개 중 7개만 나오고, 맨 위가 10/30이다. 11/2와 11/10 게시물은 공개 데이터에 있는데도 목록에 보이지 않는다.

**원인.**
- `assets/attribute_breakdown.js`의 `view()`에는 아래 코드가 있다. 사용자가 대상을 고르지 않으면 최다 아이템(nnnyr_은 Dress Shoes)이 자동으로 대상이 된다.
  ```js
  this.target || (this.autoTarget && choices.length ? `item:${choices[0][0]}` : '')
  ```
- `trend_dashboard.html` render()의 3738행과 3753행 부근은 `attributeView?.target`이 있으면 콘텐츠 목록을 그 대상의 게시물로만 좁힌다.
- 그래서 자동으로 고른 대상까지 목록 필터로 쓰인다. 모든 계정과 필터 조합에서 같은 일이 생긴다.

**고칠 동작.**
- 자동으로 고른 대상은 속성 패널(비중 표시)에만 쓴다. 콘텐츠 목록과 "N개 일치 콘텐츠" 수는 좁히지 않는다.
- 아래 경우에만 콘텐츠 목록을 대상 게시물로 좁힌다. 지금 동작 그대로다.
  - 사용자가 대상 아이템을 직접 골랐을 때(`this.target`)
  - 카테고리가 `item:`일 때
  - 사용자가 속성값을 하나 이상 골랐을 때. 자동 대상의 패널에서 값을 골라도 여기에 해당한다.
- 요약줄 처리
  - 자동 대상만 있을 때는 요약줄 대상 표시와 ×를 "필터"로 보이지 않게 한다. 예: 대상 이름만 쓰고 × 없이 표시
  - 직접 고른 대상은 지금처럼 × 해제를 둔다.
- 디자인 시그널 선택(activeSignal)에 따른 필터는 바꾸지 않는다.
- 수정 범위는 `assets/attribute_breakdown.js`와 `trend_dashboard.html`의 이 동작뿐이다. 레이아웃, 탭, 다른 필터는 건드리지 않는다.

**확인 (로컬 빌드 미리보기, 브라우저 사용 가능 시).**
- nnnyr_만 고르고 다른 필터를 비운다. 목록에 13개가 나오고 맨 위가 11/10 릴스, 그다음이 11/2여야 한다. 속성 패널은 Dress Shoes 비중을 그대로 보여야 한다.
- 같은 상태에서 Dress Shoes를 직접 누른다. 그러면 7개로 줄어야 한다. 속성값(예: Derby Shoe)을 눌러도 줄어야 한다.
- 필터를 모두 비운 첫 화면의 게시물 수가 전체 게시물 수와 같아야 한다.
- 결과는 한 줄씩 `02_codex_report.md`에 쓴다. 브라우저 도구를 쓸 수 없으면 그 사실을 한 줄 남기고 계속한다.

## 릴리스 (라운드 완료 후 1회, S3 단독)
- 순서는 `docs/VLM_FLOW.md` Release 절을 따른다.
  ```text
  dashboard-only → build → validate → diff 요약
  → pages_release 로컬 commit (push 금지)
  → publish_s3_site_release.py → verify_s3_site_live_release.py
  → Snowflake round sync 1회
  ```
- 커밋 메시지는 `최신화 라운드 2026-11-16 반영 (전 계정)`이다.
- 승인 대기 없이 진행한다. 아래 확인이 모두 PASS이면 S3 publish까지 간다. 하나라도 FAIL이면 `NN_codex_stop.md`를 쓰고 멈춘다.
  - 공개 validator PASS
  - 공개 전체 Base·Detail이 운영 terminal 값과 일치한다. 불일치는 0이어야 한다.
  - 직전 공개본(11/13: 4,124게시물 / 41,975자산) 대비 게시물·자산 수가 줄지 않았다. 1 %를 넘게 줄면 STOP이다.
  - UI 게이트: 직전 릴리스(d8e7211)와 비교해 HTML/CSS/JS 차이가 위 "화면 수정" 변경뿐이다. 그 밖의 UI 차이가 있으면 STOP이다.
- publish 전에 diff 요약을 `02_codex_report.md`에 한 단락으로 덧붙인다.
  - 계정 수, 게시물·자산 증감, 변경 파일 종류
  - "콘텐츠 목록 자동 대상 필터 수정" 한 줄
- S3 live verify 증빙은 `data/review/vlm/refresh_20261116_s3_live.json`(`S3_LIVE_BYTES_PASS`)이다.
  - publish나 verify가 실패하면 재시도하지 않는다. 실패 지점을 쓰고 멈춘다.
  - SSO 갱신 실패도 STOP이다.
- 공개 사이트에서 nnnyr_ 확인을 한 번 더 한다. 목록 13개 이상, 맨 위 11/10 이후 게시물이어야 한다. 브라우저 도구를 쓸 수 없으면 한 줄 남긴다.
- 그다음 `sync_trend_snowflake.py --kind round --round 2026-11-16`을 1회 실행한다.
  - 보고 항목: POST·ITEM 총행, upsert·delete 수, METRICS_HISTORY 2회 이상인 게시물 수
  - Snowflake STOP이 나면 보고만 한다. 공개 릴리스는 되돌리지 않는다.

## 참고: 계정 점검 (Claude, 11/16)
- 11/13 라운드는 50/50 DONE이었고 오류가 없었다. 공개 계정 50개와 큐가 일치한다.
- yjinpp는 공개된 최신 게시물이 10/9다. Meta 수집 결과가 계속 new=0, COMPLETE였다.
  - 이번 라운드에서도 new=0이면 보고서에 한 줄 남긴다. 멈추지는 않는다.
  - Meta 오류가 나면 기존 규칙대로 STOP이다.

## 보고
- 진행 중에는 `02_codex_report.md` 하나에 패키지마다 한 줄씩 덧붙인다. 화면 수정 결과도 같은 파일에 쓴다.
- 새 파일은 아래 시점에만 만든다.
  - 실제 STOP
  - 라운드 완료: 로컬 커밋, S3 publish·verify, Snowflake 결과
