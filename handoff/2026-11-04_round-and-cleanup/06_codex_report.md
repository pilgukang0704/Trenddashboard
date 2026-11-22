# DNS 요청 미전송 복구 및 라운드 재개

- 상태: IN_PROGRESS
- 승인 원본: 05_claude_prompt.md
- A는 계속 진행하며 B는 A 완료 전 실행하지 않는다.

## 복구 근거와 결과

- 대상은 zi.fan_ page 1의 `20261104_120640_forward` 한 요청으로 제한했다.
- 원본 응답 기록에 ConnectionError 안의 NameResolutionError/getaddrinfo 실패가 있고 HTTP 상태·usage 헤더·원시 사용량은 없다.
- unknown, forward, 응답 보고서와 safety의 요청 시각·계정·커서(None)·페이지(1)가 모두 일치했다. forward는 REQUESTING, 완료 페이지는 0이었다.
- 마지막 성공 관측은 실패 전이며, rate와 모든 forward 계정에도 실패 시각 이후 성공 기록이 없었다. 다른 활성 Meta 오류가 없고 불변 backfill도 일치했다.
- unknown/forward/safety 원문을 `data/processed/meta_dns_recovery/20261104_120640_forward/`에 먼저 백업했다. helper가 해결 시각·근거·요청 ID를 기록하고 unknown을 비활성화했으며, 동일 커서의 READY로 복구했다. 이 복구에 Meta 요청은 없었다.
- `collect-round`를 `--round` 없이 1회 실행: STARTED, 2026-11-04 라운드 2/50 완료·48계정 남음에서 재개했다.
- 재개 시 next: 2pplee 첫 페이지의 Base JSON 검사 오류를 모두 수정한 뒤 base-check PASS → finish-queue --resume.

## 변경과 검증

- `scripts/meta_forward_latest_lane.py`: 한정된 오프라인 `--recover-not-sent` 명령과 검증·백업·해결 기록을 추가했다. 새 요청의 실제 urllib3 NameResolutionError(graph.facebook.com)만 미전송으로 분류하고, forward/safety/rate 원문을 요청 전 상태로 복원한 뒤 5분 WAIT를 반환한다. HTTP·타임아웃·리셋은 기존 outcome/UNKNOWN/STOP 경로를 유지한다. 단순 오류 문자열만으로 DNS 예외를 인정하지 않는다.
- `scripts/vlm_flow.py`: DNS WAIT를 입고·페이지 진행으로 세지 않는다. 라운드·계정·페이지별 재시도를 5분 간격 최대 6회 WAIT로 제한하고 초과하면 STOP한다. 카운터는 재시작 시에도 보존한다.
- `tests/test_forward_dns_recovery.py`: 요청·커서·후속 성공·HTTP·usage·오류 종류 거부, 원문 state 복원, unknown 미생성, 6회 제한, 백업 및 무네트워크 복구를 포함한 7개 테스트 PASS.
- 기존 forward lane 테스트 7개 PASS.
- `audit_meta_forward_latest.py`: PASS. 예전 최대 2게시물 고정 검사를 이미 승인된 동적 크기·최대 5 정책에 맞췄다. DNS 분기가 outcome 변경 전인지, 타입 기반 판정인지, 타임아웃이 제외되는지도 확인한다.
- `audit_meta_collection_policy.py`: 변경 없이 PASS. 기존 usage pacing·원본 검증·오류 중지 정책은 유지한다.

## 후속 결과

- 재개 명령은 STARTED였으나 collector는 zi.fan_의 공통 safety gate에서 다시 STOP했다. `last_outcome.raw_observed_total_time = null`을 게이트가 재해석하기 때문에, `usage_unknown_requires_review = false` 및 DNS_NOT_SENT 해결 기록만으로는 통과하지 못한다.
- 이 STOP은 `wait_for_meta_api_safety_slot` 안에서 발생했고 새 Meta HTTP 요청 전이다. 완료 계정은 계속 2/50이다. 재시도하지 않았다.
- 2pplee `p0001_261104_120156`: 전체 15장 중 앞 5장 직접 열람·Base+Detail 저장, 나머지 10장은 자동 skip 대상. finish-queue는 QUEUED였으나 worker의 Base candidate check가 `signals semantic payload changed`로 멈췄다. per-asset/item JSON 오류는 없으며 Base commit/S3/Detail은 진행되지 않았다.
- 두 STOP의 증빙과 후속 승인안은 07_codex_stop.md / 08_codex_plan.md에 기록했다. A 릴리스·round sync, B는 미실행이다.
