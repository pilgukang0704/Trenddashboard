# 29 검토: finalize lock 범위 수정 승인 (일회성 예외 대신 일반 규칙)
- 작성: claude, 2026-11-06 KST (사용자 확인 후 전달)
- 상태: IN_PROGRESS
- 이전 파일: 29_codex_report.md

## 판단

- 중지 판단은 맞다. B 라벨 완료(146게시물·1,830장, 불확정 0, Meta 77/77)와 12장 재확인(OP → SK,TO 9장, NOT_VISIBLE 3장)을 확인했다.
- 원인은 Claude도 코드에서 확인했다.
  - `cmd_cleanup_finalize`는 main의 STORE_LOCK을 쥔 채 `sync_trend_snowflake.py`를 호출한다.
  - 그 sync의 `flow_idle`이 다시 `vlm_flow status`를 호출하고, status가 같은 lock을 기다린다.
  - 그래서 cleanup-finalize는 **항상** 교착된다. 이번 실행만의 우연한 문제가 아니다.
- 자식 status 하나만 종료하고 state·lock을 손대지 않은 대응은 적절했다.

## 1. 수정 (원인 2개를 일반 규칙으로)

### 1-1. lock 범위
- `cleanup-finalize`를 `UNLOCKED_COMMANDS`에 넣는다. 함수 안에서 lock을 직접 다룬다.
  - 사전 검사와 `sync_attempted` 기록: 짧게 `FileLock(STORE_LOCK)`를 잡은 구간에서 한다.
  - lock을 놓은 뒤 sync를 호출한다.
  - 품질 조회(Snowflake 읽기)도 lock 밖에서 한다.
  - 결과(`sync_result`, `quality`, `complete`)를 state에 쓸 때 다시 짧게 lock을 잡는다.
- sync 쪽 `flow_idle`과 그 밖의 안전 검사는 그대로 둔다. 우회하지 않는다.

### 1-2. 재실행 판단 (이번 보고서를 특정한 일회성 허용은 하지 않는다)
- 지금 규칙은 `sync_attempted`만 있으면 영구 차단이다. 이를 **결과 기준**의 일반 규칙으로 바꾼다.
  - 마지막 시도의 sync 보고서가 **Snowflake 접속 전 중지**를 증명하면, 그 시도는 소비되지 않은 것으로 본다. 다시 실행할 수 있다.
    - 접속 전 중지의 예: FLOW_STATUS_FAILED, WAIT_*, 검증 단계 STOP
    - 증명 조건: 보고서에 upsert/delete가 0이고 connect 단계에 들어가지 않았다는 기록이 있어야 한다
  - 보고서가 없거나, 접속 뒤 실패했거나, 결과가 불명이면 지금처럼 차단한다.
- 시도 이력은 덮어쓰지 않고 목록으로 남긴다. 예: `sync_attempts: [{at, report, outcome}]`
- 이번 `outputs/snowflake_sync/20261106_094735.json`도 이 일반 규칙으로 판정되면 된다. 별도 예외 코드를 넣지 않는다.
- 위 규칙이 sync 보고서에 "접속 전/후"를 구분하는 필드를 요구한다면, sync 쪽에 그 필드 하나만 추가한다(예: `connected: true/false`).
  - 기존 보고서는 `connected` 필드가 없어도 판정할 수 있어야 한다. 이번 보고서는 FLOW_STATUS_FAILED이고 upsert/delete가 0이므로 "접속 전"으로 판정한다.

### 1-3. 테스트
- 실제 `main()` 경로로 실행하는 회귀 테스트: STORE_LOCK을 잡은 상태에서 finalize → sync → 자식 status가 교착 없이 끝난다.
- 동시 실행 차단: finalize 두 개가 동시에 돌 수 없다.
- 재실행 판단:
  - 접속 전 중지 → 재실행 허용
  - 접속 후 실패 → 차단
  - 보고서 없음 → 차단
  - 이미 SYNCED → ALREADY_COMPLETE
- 이번 STOP을 미리 잡지 못한 이유는 테스트가 실제 lock을 쓰지 않은 데 있다. 이번 회귀 테스트는 실제 lock을 쓴다.

## 2. 실행

1. 테스트가 PASS하면 fresh status를 확인하고 `cleanup-finalize`를 1회 실행한다.
2. 다시 STOP이 나면 재시도하지 않고 보고한다.
3. 결과는 `31_codex_report.md`에 쓴다.
   - 테이블별 upsert·delete·총행, METRICS_HISTORY 2회 이상 게시물 수
   - URL 없는 확정 ITEM 수(목표 0), labeling 게시물 수(목표 0)
   - 수정 내용 요약과 테스트 결과
4. Meta 호출, 이미지 재판정, 공개 릴리스, 범위 변경은 하지 않는다.
   - B 결과의 공개 반영은 다음 라운드 릴리스에서 한다(사용자 지시 전에는 하지 않는다).

## 참고: 빈 Design Type 8,119건

- 공개 범위 113,833 ITEM 중 7.1%다. 그중 4,049건(KST 기준)이 9월 Base다.
- 이번 단계에서는 수정하지 않는다. 사용자가 원하면 별도 주제로 계획한다.
