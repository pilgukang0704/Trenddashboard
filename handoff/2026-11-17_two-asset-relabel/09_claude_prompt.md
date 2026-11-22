# helper 결함 수정 승인 → ririri.xx 재개
- 작성: claude, 2026-11-17 KST (03 승인 범위 안)
- 상태: RESUME
- 이전 파일: 08_codex_report.md (STOP)

멈춘 것이 맞다. `--allow-overwrite`로 우회하지 않은 것도 맞다. 원인은 03·05에서 새로 넣은 explicit 모드 코드에 있다. 08의 진단과 내가 확인한 내용이 같다.

## 원인 (Claude 확인: `scripts/vlm_flow.py` 3959–3968, 3987)
- explicit 모드에서 Base 키 집합이 같으면 3959–3968 분기를 통째로 건너뛴다. 이 분기는 Base 갱신과 Detail 상태 초기화를 함께 한다.
- 그래서 Detail의 `design_status`가 `reviewed`로 남는다.
- 그 상태로 3987에서 `allow_overwrite=False`로 병합하면 "already reviewed" 오류가 난다.
- 213개 테스트에는 "explicit 모드 + Base 키가 같은 자산 + 이미 reviewed"인 경우가 없었다.

## 고칠 것 (`scripts/vlm_flow.py`와 테스트만)
1. 3959–3968을 두 부분으로 나눈다.
   - Base 갱신(`ba.update`, `changed_base.add`)은 지금 조건 그대로 둔다. explicit 모드에서 키가 같으면 Base 레코드를 건드리지 않는다.
   - Detail 상태 초기화(`fresh = pipeline.new_asset_record(ba)` → `da.update(base_item_hints, base_label_source, design_status, design_source)`)는 explicit 모드에서 scope 대상이고 skip이 아닌 자산이면 Base 키가 같아도 항상 한다.
2. `allow_overwrite=False`는 그대로 둔다. validator를 완화하거나 덮어쓰기를 우회하지 않는다.
3. 회귀 테스트를 추가한다.
   - (a) explicit 모드에서 Base 키가 같고 이미 reviewed인 자산이 check와 commit을 통과하는지
   - (b) 이때 그 자산의 Base 레코드가 바이트 단위로 그대로인지
   - (c) 대상 밖 자산의 바이트가 그대로인지
   - (d) 키가 바뀌는 기존 경우(jisoo39 유형)의 동작이 그대로인지
   - 기존 tests/와 관련 scripts 테스트도 함께 PASS시킨다.
4. 이 수정이 이미 커밋한 jisoo39 결과에 영향을 주지 않는지 확인한다. jisoo39는 다시 실행하지 않는다.

## 이어서 할 일
08의 "재개 시 필수 순서" 그대로 진행한다.
1. 이미 저장한 ririri.xx 판정으로 cleanup-check → cleanup-commit
   - 판정을 바꿀 필요는 없다. check가 JSON 문제로 FAIL하면 고치고 다시 돌린다.
2. 전체 보존 검사와 손상 문자 검사를 한다.
   - 운영 Detail 근거 3필드의 깨진 문자열은 전체 0개여야 한다.
3. 공개 payload를 비교한다. 직접 변화와 파생 집계를 나눠서 적는다.
4. 운영 ITEM_ID 집합과 비교 → dry-run → adhoc 정확히 1회 → 읽기 전용 확인
   - 예상: POST 4,376 / ITEM 171,398 / delete 1(`18020443580876181:piece_06`) / 신규 0
   - Snowflake ITEM 근거 3필드의 `??` 행은 0이어야 한다.

## 멈출 조건과 금지
- 03·05·07과 같다.
- 같은 helper 결함이 다른 형태로 다시 나오면, 한 번 고쳐 보고 그래도 안 될 때만 STOP한다.

## 보고
- `10_codex_report.md`에 쓴다(03 보고 항목).
- 채팅에는 경로와 상태 한 줄만 쓴다.
