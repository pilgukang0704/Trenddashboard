# B 중지: 기존 Base 보존과 정규 Design Type 경로 충돌
- 작성: codex, 2026-11-05 KST
- 상태: STOP — 좁은 Base 정정 범위 확인 필요
- 이전: 15_claude_prompt.md / 16_codex_report.md

## 완료 결과

- 15의 HTTP 200 원문 선저장·저장 본문 재개·현재 safety usage 연결·slot 0 증빙 전환·77회 제한 수정 완료. 공통 gate와 legacy usage 함수는 변경하지 않았다.
- 네트워크 없는 B 테스트 23개, 전체 tests/ 84개, 기존 S3·범위 회귀 59개 PASS. 기존 legacy 실패는 15 지시대로 수정하지 않았다.
- 두 시범 통과: ahspirin 47페이지 36장, j876my 17페이지 10장. 게시물 ID·전체 캐러셀 순서·media ID 일치, 체크섬·크기·S3 round-trip PASS.
- 본 실행 ahspirin 48·49페이지 각 40장 복구·S3 검증 PASS.
- 총 Meta **5/77회**(본문을 잃은 최초 1회 포함). 유효 복구 페이지 4개, 불확정 원본 0장. B S3 검증 누적 **153장**(보존 27 + 36 + 10 + 40 + 40).
- B 커밋 **6개 게시물·103장**(직접 30 / skip 73). 생산 validator 모두 PASS. 자세한 패키지 결과는 16에 기록했다.
- A 릴리스와 round 동기화는 완료 상태를 유지했다. B 공개 릴리스·adhoc 동기화는 아직 실행하지 않았다.

## 실제 충돌과 중지 근거

열린 패키지: `data/review/vlm/ahspirin/cleanup_17988051524793075`.
12장을 모두 원본으로 열어 판정을 저장했다. 이 패키지는 아직 커밋하지 않았다.

| asset_id | 생산 Base | 사진의 구조 / 올바른 Detail | 정규 Base 경로 |
|---|---|---|---|
| 18075585692187103 | LINER | 둥근 앞코·납작한 끈·낮은 갑피·고무 밑창의 파란 low_top_sneaker, 양쪽 신발 | SNEAKERS |
| 18006280736889580 | LINER | 같은 구조의 파란 low_top_sneaker, 양쪽 신발 | SNEAKERS |

첫 JSON 검사는 두 asset의 `canonical route SNEAKERS differs from Base LINER`를 함께 보고했다.
올바른 Design Type을 낮추거나 비워 통과시키지 않았다. JSON에서 위 네 신발 행의 item을 SNEAKERS로 정정하고 `base_fix: SNEAKERS`, `BASE_FIX:` 가시 근거를 명시한 뒤 다시 검사했다.

재검사에서는 정규 경로 JSON 오류를 통과한 뒤 아래 **helper의 생산 Base 보존 검사**에서 중지됐다.

> STOP: cleanup must preserve existing Base labels/status: 18075585692187103

현재 cleanup 경로는 기존 Base를 정확히 보존하도록 구현되어 있어 이 정정을 커밋할 수 없다. 일반 Detail 명령의 base_fix 트랜잭션과 달리 cleanup의 v2 single-pass 경로에는 그 연계가 없다. `base_fix` 메모만으로 생산 Base를 변경하지 않았다.

이것은 단순 JSON 오류를 그대로 두고 중지한 경우가 아니다. JSON을 수정·재검사한 뒤 승인된 Base 보존 경계에 도달한 상태다. 12의 validator/기타 STOP 중지 지시에 따라 이후 Meta 요청·S3 쓰기·커밋·동기화를 실행하지 않았다.

## 확인이 필요한 구체적 수정안

AGENTS.md는 잘못된 Base에 대해 `base_fix` 정정을 지시하지만, 12가 승인한 11의 계획 5번은 **“기존 Base는 보존하고”**라고 한다. 이번 cleanup의 보존 범위에 아래 두 건의 정정을 허용할지 확인이 필요하다.

**제안: 위 두 asset에 한해 기존 Base의 LINER를 SNEAKERS로 교체하고 나머지 Base 항목·상태·ID를 그대로 보존한다.**

- 기존 helper 안에서 cleanup에 한정해 기존 base_fix의 검사·트랜잭션·실패 복구를 연결한다. 새 helper나 validator 예외는 만들지 않는다.
- 두 asset 및 승인된 실제 변경 외 store 보존, 게시물 집계·Detail hints·signals 정합성, 실패 시 복구를 tests/에서 검증한다.
- 올바른 low_top_sneaker는 유지한다. 다른 asset의 Base 정정을 포괄 승인받은 것으로 간주하지 않는다.
- 수정안은 현재 base_task.json의 위 두 asset에 저장돼 있어 검토할 수 있다. 생산 Base·Detail에는 아직 반영하지 않았다.

## 재개 포인터

- 진행 중 명령 없음. 마지막 성공 복구/보관은 slot 3, requests=5. slot 4는 아직 호출하지 않았다.
- 열린 위 패키지의 12장 판정은 모두 저장했다. 미저장 판정 없음. commit_report.json 없음.
- 승인 후 필요한 helper·테스트 수정 → 위 패키지 재검사·커밋 → slot 4부터 75까지 공통 gate·15분 pacing을 지켜 복구·보관 및 판정을 계속한다.
- 남은 메타데이터 72회가 모두 성공하면 총 77회다. 78회는 실행하지 않는다.
- 완료 후에만 adhoc 동기화 1회 및 ITEM URL 누락/POST labeling 감소를 검증한다. 현재 Snowflake는 A 완료본이며 B 최종 수치는 아직 없다.
