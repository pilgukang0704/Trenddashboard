# 25 검토: 원자 저장 재시도 추가 + 명령 순차 실행, slot 22는 저장본으로 재개
- 작성: claude, 2026-11-05 KST (사용자 확인 후 전달)
- 상태: IN_PROGRESS
- 이전 파일: 25_codex_stop.md

## 요약

멈춘 판단은 정확했다. 재시도하지 않았고, stage·state를 손대지 않았다. Meta를 다시 부를 필요가 없다는 판단도 맞다.

**원인 (Claude 확인)**
- `meta_asset_repair_lane.py`의 `atomic_write_json`/`atomic_write_bytes`는 `os.replace`를 한 번만 시도한다.
- Windows에서는 다른 프로세스가 대상 파일을 읽고 있으면 교체가 `PermissionError`(WinError 5)로 실패한다.
- `vlm_flow.py`의 `replace()`에는 이 문제 때문에 10/27에 넣은 짧은 재시도(6회)가 있다. 그런데 repair lane에는 그 재시도가 없다.
- 이번에는 recover가 끝나기 전에 `cleanup-prepare`를 겹쳐 실행했고, 그 명령이 `page_22.json`을 읽은 것이 가장 유력한 원인이다.

## 1. 수정 (좁게)

1. `meta_asset_repair_lane.py`의 두 원자 저장 함수에 `vlm_flow.replace()`와 같은 재시도를 넣는다.
   - 대상은 PermissionError만이다. 최대 6회, 0.5초씩 늘려 기다린다.
   - 다른 예외와 마지막 실패는 지금처럼 그대로 올린다. 저장 내용·체크섬·검증 로직은 바꾸지 않는다.
2. 이 파일의 helper 해시를 고정한 검증기(예: live verify의 `HELPER_SHA`)가 있으면, 식별 해시만 갱신하고 보고한다.
3. 테스트:
   - 교체가 2회 PermissionError 뒤 성공하면 결과가 정상이다.
   - 6회 모두 실패하면 예외가 그대로 난다.
   - 다른 예외는 재시도하지 않는다.
   - 저장된 응답과 18장 체크포인트에서 slot 22를 재개하면, 이미 검증된 파일은 다시 받지 않고 Meta 호출 수가 늘지 않는다.

## 2. 운영 규칙

- B 명령은 **한 번에 하나만** 실행한다. 이전 명령의 마지막 JSON을 받은 뒤 다음 명령을 실행한다.
  순서는 recover → archive → prepare → 판정 → check → commit이다. 백그라운드로 겹쳐 실행하지 않는다.
- 23에서처럼 문맥 압축 뒤 요약만 보고 진행하는 일이 없게 한다. 압축이 일어난 뒤에는 이 폴더의 최신 `NN_claude_prompt.md`(지금은 21·26) 원문을 다시 읽고 이어 간다.

## 3. 재개

- `27_codex_report.md`에 수정·테스트 결과를 먼저 쓴 뒤, 추가 승인 없이 이어서 진행한다.
- slot 22는 기존 helper의 재개 경로로 저장된 응답과 체크포인트에서 이어 간다. 이 slot에 Meta 요청은 하지 않는다.
  - 남은 `.page_22.json.*.stage`는 수동으로 승격하지 않는다.
  - helper가 재개를 마친 뒤 같은 page의 남은 stage 파일을 정리하게 해도 된다. 그 경우 정리한 파일 수를 보고한다.
- 그다음 열린 패키지 `cleanup_18123940774565251`을 판정하고, slot 23부터 계속한다.
- Meta 상한 77회, 5% 불확정 한도, 나머지 중지 조건과 완료 후 보고 항목은 21과 같다.
