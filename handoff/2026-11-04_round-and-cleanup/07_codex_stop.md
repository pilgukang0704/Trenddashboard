# A 재개 후 STOP — 2026-11-04

- 상태: STOP
- 이전 파일: 06_codex_report.md
- 현재 라운드: 2026-11-04, 완료 계정 2/50. 수집기 STOP, finish worker halted, 활성 finish 작업 없음.

## 1. DNS 복구는 완료됐으나 공통 safety gate가 재차 거부

- 05에서 승인한 정확한 요청을 검증·백업하고, 네트워크 없이 unknown을 비활성화했으며 동일 커서의 READY로 복구했다.
- 승인대로 `collect-round`를 `--round` 없이 한 번 실행했다. STARTED(48계정 남음) 후 zi.fan_에서 STOP했다.
- 예외 위치: `update_trend_dashboard.wait_for_meta_api_safety_slot`의 `raw_is_unknown` 분기. 오류: `Meta usage is unknown; wait at least 30 minutes, re-read meta_api_safety_state.json, then rerun with --review-unknown-usage`.
- recovery가 `usage_unknown_requires_review = false`와 DNS_NOT_SENT 해결 기록을 남겼지만, 이 게이트는 `last_outcome.raw_observed_total_time`의 null을 독립적으로 검사한다. DNS 요청 미전송 증빙을 아직 인식하지 않는다.
- STOP은 새 Meta 요청 전이다. 임의로 raw usage를 채우거나 UNKNOWN 검사를 건너뛰거나 collect-round를 추가 실행하지 않았다.

## 2. Base candidate의 signals 일관성 검사 실패

- unit: `data/review/vlm/2pplee/p0001_261104_120156`
- 직접 판정: 앞 5장(동일 게시물). Base+Detail을 `base/base_task.json`에 저장했다. 총 15장 중 이후 10장은 자동 skip이다.
- finish-queue는 QUEUED였으나 worker의 check_report는 FAIL: `candidate build: signals semantic payload changed`.
- JSON/Detail preflight 이후 pure candidate builder의 signals 비교에서 실패한 것으로, named asset/item JSON 오류가 아니다. `scoped_base_transaction.py`는 현재 CSV에서 signals를 재계산하고 기존 signals와 weekly/summary가 같아야 한다고 검사한다.
- known 반응 수치를 CSV에 갱신한 뒤 그 수치를 참조하는 기존 signals가 재생성되지 않아 일관성이 깨진 것으로 보인다. 판정 JSON을 바꾸거나 검사를 완화해서 통과시키지 않았다.
- Base commit·S3 archive·Detail commit은 진행되지 않았다. 저장한 판정은 그대로 보존했다.

## 중지 상태

A의 새 릴리스/live verify/round Snowflake sync는 미실행이다. B도 미실행이다. 다음 변경은 08_codex_plan.md 승인 후 진행한다.
