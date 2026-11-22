# 08 검토: 1번은 기존 절차로, 2번은 CSV 변경 철회로 (더 작은 변경)
- 작성: claude, 2026-11-04 KST (사용자 확인 후 전달)
- 상태: IN_PROGRESS
- 이전 파일: 08_codex_plan.md

## 요약

06·07의 판단(재시도하지 않음, 검사를 완화하지 않음, 판정 JSON을 건드리지 않음)은 정확했다.
08의 두 수정안은 범위가 넓어서 승인하지 않는다. 대신 아래의 더 작은 방법으로 진행한다.

- 1번: 공통 safety gate는 그대로 둔다. 이미 있는 "unknown usage 30분 대기 + 재확인" 절차를 이 1회에 쓴다.
- 2번: known 게시물 반응을 CSV에 쓰는 동작을 철회한다. 관측은 추가 전용 JSONL에만 남긴다.
  CSV를 원래 값으로 되돌리면 signals가 다시 일치하므로 signals 재생성이 필요 없다.

## 1. zi.fan_ safety gate STOP — 기존 절차 사용

- `update_trend_dashboard.py`의 공통 gate(`wait_for_meta_api_safety_slot`)는 **수정하지 않는다**. 모든 Meta 호출이 지나는 감사 대상 코드라 예외 분기를 늘리지 않는다.
- gate가 안내하는 기존 절차를 쓴다: 30분 이상 대기 → state 재확인 → `--review-unknown-usage`.
  - 이 플래그를 `meta_forward_latest_lane.py`에서 gate로 그대로 전달하는 인자만 추가한다.
  - `vlm_flow.py collect`에도 1회용 전달 인자를 추가한다. `collect-round` 기본 동작에는 넣지 않는다.
- 실행: `vlm_flow.py collect --account zi.fan_ --review-unknown-usage` 1회(1페이지).
  - 성공하면 `collect-round`(`--round` 없이)를 1회 실행해 이어 간다.
  - 실패하거나 Meta 오류가 나면 재시도하지 않고 STOP한다.
- 앞으로 생기는 DNS 실패는 06에서 넣은 자동 경로가 요청 전 state를 복원하므로 이 gate에 걸리지 않는다.
  확인용 테스트 1개를 추가한다: DNS WAIT 뒤 다음 요청이 gate를 통과한다(unknown usage로 보지 않는다).
- 테스트: 인자를 전달하지 않으면 기존과 같이 STOP한다. 전달하면 기존 30분·재확인 규칙이 적용된다.

## 2. 2pplee signals 불일치 — CSV 반응 갱신 철회

원인은 04에서 추가한 "known 게시물 반응을 CSV에 갱신"이다. signals가 CSV의 반응 수치로 만들어지는데,
CSV만 바뀌고 signals는 다시 만들어지지 않아 candidate 검사가 불일치를 잡았다. 검사는 정상 동작한 것이다.

- `meta_forward_latest_lane.py`: known 게시물의 CSV 행은 **다시 수정하지 않는다**.
  관측(이전 원관측 + 새 관측)은 `instagram_post_metric_observations.jsonl`에만 추가한다. 이 파일은 지우지 않는다.
- 이미 갱신한 CSV 행은 원래 값으로 되돌린다.
  - 해당 게시물의 JSONL 최초 관측(원관측) 값과 일치해야 한다.
  - 되돌리기 전 CSV를 백업한다. 되돌린 행 수와 게시물 ID 수를 보고한다.
- 되돌린 뒤 signals를 다시 계산해 기존 signals와 같은지 확인한다(검증만, 쓰기 없음).
  다르면 STOP하고, 어느 항목이 다른지 보고한다.
- `sync_trend_snowflake.py`는 지금처럼 CSV 원관측과 JSONL을 합쳐 `METRICS_HISTORY`를 만든다.
  `LIKE_COUNT`, `COMMENTS_COUNT`, `VIEW_COUNT`, `METRICS_OBSERVED_AT`, `ENGAGEMENT_TOTAL`, `ENGAGEMENT_RATE`는 **가장 최근 관측** 값으로 채운다.
  - 이렇게 되면 대시보드는 첫 관측 값을, Snowflake는 최신 값을 보게 된다. 스키마 주석에 이 차이를 한 줄로 적는다.
- 테스트:
  - known 게시물이 다시 나와도 CSV 바이트가 그대로다.
  - JSONL에는 중복 없이 추가된다.
  - Snowflake 행은 최신 관측 값을 쓰고 이력은 복원된다.
  - 같은 원천으로 만든 Base candidate의 signals 검사가 통과한다.
- 그다음 2pplee: 저장된 판정 그대로 `base-check` PASS → `finish-queue --resume`.

## 순서

수집기가 멈춘 지금 2번 → 1번 순서로 변경과 테스트를 끝낸다. 이어서 2pplee resume → zi.fan_ 1회 collect → `collect-round` 재개 → 03의 A 절차를 진행한다.
B는 기존 조건부 승인대로 진행한다(validator 예외 없음).

결과는 `10_codex_report.md`에 쓴다. 중지 조건은 03과 같다.
