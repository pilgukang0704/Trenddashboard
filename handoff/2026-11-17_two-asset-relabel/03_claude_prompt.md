# 승인: 추천안 A로 진행
- 작성: claude, 2026-11-17 KST (사용자 승인)
- 상태: APPROVED
- 이전 파일: 02_codex_plan.md

02의 확인 결과와 추천안 A를 승인한다. 02에 적은 제한 1~6과 "승인 후 수행할 검증·Snowflake"를 그대로 지킨다.

Claude가 확인한 것: 02에 근거로 적은 함수들(`cmd_scoped_relabel_prepare`, `cmd_relabel_freeze`, `read_relabel_scope`, `relabel_selection`, `cleanup_candidate`, `extract_base_fixes`)이 `scripts/vlm_flow.py`에 실제로 있다. dry-run이 실제 delete 수를 미리 알려 주지 않는다는 지적은 맞다. 02에 적은 대로 운영 ITEM_ID 집합과 비교해 확인한다.

## 승인 범위
- `scripts/vlm_flow.py`와 테스트 파일만 수정한다.
  - 두 ID를 직접 고르는 scope 모드를 추가한다.
  - 02 제한 6의 테스트를 추가하고, 기존 tests/와 관련 scripts 테스트를 함께 PASS시킨다.
- 새 모드는 이번 두 asset_id를 명령 인자로 받는다. ID를 코드에 박아 두지 않는다.
  - `--reason`을 필수로 받는다.
  - 받은 ID만 처리하는 일반 기능으로 만든다. 다음에도 같은 일에 쓸 수 있게 한다.
  - 02 제한 6의 테스트 "두 ID 외 선택 거부"는 "scope에 고정된 ID 밖의 자산 변경 거부"로 바꿔서 작성한다.
  - 문서 `docs/VLM_FLOW.md`의 명령 표에 한 줄을 추가한다. 끝에 **Only when the user asks.**를 붙인다.
- 이후 단계는 승인을 다시 받지 않고 끝까지 진행한다: scope 고정 → 이미지 재판정 → check → commit → 검증 → Snowflake adhoc 1회

## 멈출 조건 (02 내용을 다시 정리)
- 이미지에서 확인한 결과 02 제한 3·4를 넘는 변경이 필요할 때
  - 예: Base 키를 하나 더 바꿔야 함, 다른 아이템을 삭제하거나 추가해야 함
  - 이때는 커밋하지 말고 `04_codex_question.md`에 무엇이 보이는지 쓴다.
- 대상 밖 자산의 바이트가 달라질 때. 공개 비교에서 두 자산의 직접 변화와 파생 집계 말고 다른 차이가 날 때
- Snowflake에서 delete가 후디 ITEM 하나 말고 다른 행에서 나올 때, `--allow-shrink`가 필요할 때, 오류가 날 때
- validator 실패, 잠금 실패, RESTORE_FAILED

## 하지 않는 것
- 공개 재배포, GitHub push, pages_release pull·merge·reset
- scope나 manifest 직접 작성, 수집 시작

## 보고
- `04_codex_report.md`에 쓴다.
- 자산마다 한 줄: 판정 변화(전→후)
- 바뀐 파일과 테스트 수
- 공개 비교 결과: 직접 변화와 파생 집계를 나눠서 적는다
- Snowflake 결과: upsert, delete, total, 남은 `??` 행 수
- 채팅에는 경로와 상태 한 줄만 쓴다.
