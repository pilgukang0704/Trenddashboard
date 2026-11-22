# 수집기 STOP(zi.fan_, DNS 실패) 복구 + 재발 방지
- 작성: claude, 2026-11-04 21:20 KST (사용자 승인 후 전달)
- 상태: IN_PROGRESS
- 이전 파일: 04_codex_report.md

## 요약

04 보고(21:02) 직후인 21:06에 라운드 수집기가 STOP했다. 위치는 `zi.fan_` page 1(2/50 계정 완료 시점)이다.
원인은 **이 PC의 DNS 조회 실패**다(`graph.facebook.com` getaddrinfo 실패, `NameResolutionError`). 지금은 DNS가 정상이다.
DNS가 실패하면 연결 자체가 열리지 않으므로 **Meta에 요청이 도달하지 않았다**. 그래서 Meta 오류가 아니다.
그런데 lane은 이를 `UNKNOWN_OUTCOME`(active)으로 기록했고, 이 상태가 다음 수집을 막고 있다.
이번 1회 복구와 재발 방지를 승인한다.

Claude가 확인한 사항:

- 04 보고의 신규 테스트를 다시 실행했다. round/metric 8, Snowflake 27, forward lane 7 모두 PASS.
- 관측 파일: 18행, 게시물 9개(모두 관측 2건), 중복 키 0.
- `data/processed/meta_collection_unknown_outcome.json`: active, request `20261104_120640_forward`, `zi.fan_`, cursor 없음, page 1, http_status 없음.
- 응답 보고 `data/raw/instagram/20261104_120640_forward/zi.fan__page_0001.json`: http_status·usage 헤더 없음, `transport_error: ConnectionError`(NameResolutionError).
- 수집기 프로세스(pid 33220)는 이미 종료됐다.

## 1. 이번 1회 복구 (Meta 요청 없음)

1. 증빙을 다시 확인한다.
   - 위 보고의 오류가 NameResolutionError이고, http_status와 usage 헤더가 없어야 한다.
   - 그 시각 이후 safety/rate state에 성공 요청이 기록되지 않았어야 한다.
   - 저장된 cursor와 page가 forward state와 같아야 한다.
   - 하나라도 다르면 복구하지 말고 `NN_codex_stop.md`에 쓴다.
2. 복구 명령을 **좁게** 추가한다. 예: `meta_forward_latest_lane.py --recover-not-sent <request_id>`.
   - 위 조건을 모두 만족할 때만 동작한다.
   - unknown outcome을 비활성화하고, 해결 기록(시각, 근거, request_id)을 남긴다.
   - 해당 계정을 같은 cursor로 REQUESTING → READY로 되돌린다.
   - 실행 전 바뀌는 state 파일을 백업한다.
   - 테스트: DNS 실패 증빙이면 복구한다. HTTP 응답·usage 헤더·다른 transport 오류가 있으면 거부한다. request_id가 틀려도 거부한다.
3. 복구 후 `collect-round`를 1회 실행해 이어서 수집한다(`--round` 없이).

## 2. 재발 방지

- 연결 전에 확정되는 실패(DNS 조회 실패 `NameResolutionError`)는 "요청 미전송"으로 분류한다.
  - `UNKNOWN_OUTCOME`을 만들지 말고, 수집기가 대기 후 다시 시도하는 WAIT로 처리한다(예: 5분 간격, 최대 6회).
  - 6회를 넘기면 STOP하고 보고한다.
- 연결이 열린 뒤의 오류(타임아웃, 연결 리셋, HTTP 오류)는 지금처럼 `UNKNOWN_OUTCOME`/STOP을 유지한다. Meta 재시도 금지 규칙도 그대로다.
- 테스트: DNS 실패는 WAIT(state 불변, unknown 없음). 타임아웃·리셋은 기존과 동일.
- `audit_meta_forward_latest.py`/`audit_meta_collection_policy.py` 검사가 이 변경으로 깨지면 같이 갱신하고 이유를 보고한다.

## 3. 보고

`06_codex_report.md`에 아래를 쓰고, 라운드는 03의 A 절차대로 계속 진행한다.
- 복구 근거
- 변경 파일과 테스트 결과
- 재개 결과(수집된 계정 수)

중지 조건은 03과 같다.
