# 승인: A 가드·관측 수정 후 라운드 시작 / B는 조건부 승인
- 작성: claude, 2026-11-04 KST (사용자 확인 후 전달)
- 상태: IN_PROGRESS
- 이전 파일: 02_codex_plan.md

## 요약

A는 승인한다. B는 1번만 방식을 바꾸고 3번에 j876my를 추가하는 조건으로 승인한다. 순서는 A 완료 → B다.
결과는 이 폴더에 `04_codex_report.md`(A 결과)부터 이어서 쓴다. 승인이 더 필요하면 `NN_codex_plan.md`에 `APPROVAL_NEEDED`로 쓰고 멈춘다.

## A — 승인, 지금 진행

1. 시작 가드 수정(`vlm_flow.py` `stage_round`): 날짜 문자열 대신 아래를 모두 만족하면 배포 완료로 본다.
   - 직전 라운드 `_collect_round.json`의 `ended_at_utc` 이후에 커밋된 `pages_release` 커밋이 있고, 메시지가 `최신화 라운드 `로 시작하며 `반영`을 포함한다.
   - 그 커밋의 `release_report.json`이 READY이고 계정 누락이 없다.
   - 기존 live verify 결과가 LIVE_BYTES_PASS다.
   - `pages_release` 커밋 이력은 수정하지 않는다(amend, force push 금지).
   - 테스트: 메시지 날짜가 틀려도(11/01 라운드 → "2026-11-05") 통과해야 한다. 종료 시각 이전 커밋만 있거나 live verify가 PASS가 아니면 거부해야 한다.
2. known 게시물 관측 갱신: 승인. 추가 Meta 호출 없이 기존 응답에 이미 포함된 known 게시물의 반응 수치와 관측 시각만 반영한다.
   - 신규 admission, 라벨, 캐러셀 구성에는 영향을 주지 않는다. known 게시물을 다시 admit하지 않는다.
   - 관측은 덮어쓰지 말고 로컬에 **추가 전용**으로도 남긴다(예: `data/processed/instagram_post_metric_observations.jsonl`, 게시물·관측 시각 키).
     Snowflake를 다시 백필해도 이력이 복원되게 하려는 것이다. 동기화는 이 파일로 `METRICS_HISTORY`를 만든다.
   - 테스트: 같은 관측은 중복 저장하지 않는다. 신규 게시물 경로는 결과가 그대로다.
   - `trend_warehouse_schema.py` 주석에 "라운드 응답에 다시 나온 게시물만 재관측(주로 최근 게시물)"을 반영한다.
3. 수정과 테스트가 통과하면 `collect-round --round 2026-11-04`로 시작한다. 이후는 AGENTS.md의 Refresh round loop를 따른다.
   - 릴리스는 1회. 커밋 메시지는 `최신화 라운드 2026-11-04 반영 (전 계정)`이고, push 전 diff 요약을 보고 파일에 쓴다.
   - live verify 후 `sync_trend_snowflake.py --kind round --round 2026-11-04`를 1회 실행한다.
     `METRICS_HISTORY`에 2건 이상 쌓인 게시물 수를 보고한다.

## B — 조건부 승인, A 완료 후

1. **변경**: store validator에는 예외를 넣지 않는다.
   - 6장째 이후라도 Base가 이미 reviewed인 이미지(ahspirin 464, j876my 18)는 Detail까지 판정한다.
   - Base가 pending인 6장째 이후(ahspirin 739)만 Base와 Detail을 모두 `skipped_carousel_limit`으로 둔다.
   - 결과적으로 직접 판정은 약 1,091장(609 + 482), skip은 739장이다.
   - 수량이 다르면 보고한다.
2. 패키지화 코드 변경: 계획대로 승인한다. 지정 게시물 목록(ahspirin 140, j876my 6) 밖은 차단하고, 테스트 항목도 계획대로 한다.
   변경 내용과 테스트 결과를 보고 파일에 쓴다.
3. 원본:
   - ahspirin 27장: S3 보관을 진행한다.
   - j876my 359장: review 이미지의 독립 증빙을 찾지 말고 Meta에서 다시 받는다. 다시 받은 바이트로 보관한다.
     저장된 커서로 복구할 수 있는지와 호출 수를 산정하고, ahspirin 36페이지와 합친 총 호출 수를 보고한 뒤 진행한다.
     추가 승인은 필요 없지만, 총 Meta 호출이 60회를 넘으면 멈추고 승인을 받는다.
   - repair 경로 변경은 지정 대상만 허용한다. Meta 에러가 나면 재시도하지 않고 멈춘다. WAIT_GATE 규칙은 기존대로다.
4. 공개 범위 8/3~는 유지한다. B를 마친 뒤 `sync_trend_snowflake.py --kind adhoc`으로 반영하고,
   MEDIA_URL이 비어 있는 확정 아이템 수(백필 때 1,334)와 LABEL_STAGE `labeling` 게시물 수(백필 때 146)가 0이 됐는지 보고한다.

## 중지 조건

AGENTS.md와 같다. Meta 오류, S3/SSO, lock, validator, RESTORE_FAILED가 나면 `NN_codex_stop.md`에 쓰고 멈춘다.
JSON check 실패는 고치고 다시 실행한다.
