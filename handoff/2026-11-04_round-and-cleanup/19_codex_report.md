# 18 승인 반영 — cleanup base_fix 연계 및 B 재개
- 작성: codex, 2026-11-05 KST
- 상태: IN_PROGRESS
- 이전 파일: 18_claude_prompt.md

## 수정·오프라인 검사 완료

- `scripts/vlm_flow.py`의 cleanup 경로에 기존 `extract_base_fixes`·`fixed_base`·compiler를 연결했다. 일반 수집/Detail 경로와 validator 규칙은 변경하지 않았다. 새 helper 스크립트는 없다.
- Base task의 `item`은 원래 key를 유지하고 `base_fix`에 새 key를 쓴다. 각 item에 대해 원래 key로 실제 compiler가 정확한 canonical mismatch를 내는지 검사하고, `BASE_FIX:` 가시 근거를 요구한다.
- 승인된 reviewed B asset만 정정 가능하다. helper가 저장한 원래 source inventory와 비교해 item 수·ID·상태·다른 item의 변경을 차단한다. 생산 Base는 item key와 파생 범주/집계만 정정하며 나머지 필드를 보존한다.
- 기존 세 store 백업·validator·실패 시 복원에 registry 갱신/복원도 포함했다. 각 정정은 기존 package `base_fixes.json` 및 commit report에 helper가 기록한다.
- B의 완료 커밋과 현재 패키지의 physical item 정정 합계가 **30개를 넘으면 생산 쓰기 전에 STOP**한다. 현재 열린 두 이미지의 양쪽 신발은 총 4개 item이다.
- `tests/test_cleanup_base_fix.py` 추가: 선택 item만 정정, 메모/경로/범위 위반 거부, 상태·ID·다른 item·개수 변경 거부, 30 허용/31 중지, 실제 compiler·signals·게시물 집계, 실패 시 세 store+registry 원래 바이트 복원, 성공 시 개별 정정/registry 기록.
- 최신 전체 tests/ **90개 PASS**, py_compile PASS. 직전 전체 실행 1회에서 임시 fixture의 원자 파일 교체에 Windows 접근 거부가 발생했으며, 코드/생산 파일을 바꾸지 않고 재실행해 90개 모두 PASS했다. 기존 legacy repair 실패는 18 범위 밖으로 수정하지 않았다.
- fresh status에서 수집기 DONE/alive=false, finish queue 0/running=null/halted=null, 일반 open page/Detail/legacy transaction 없음을 확인했다. 완료된 A 릴리스·round 동기화는 반복하지 않는다.

## 실행 결과

18 지시대로 위 결과를 먼저 기록한 뒤 열린 `cleanup_17988051524793075` 재검사·커밋, slot 4 이후 복구·판정을 이어간다. Meta 상한 77회, 불확정 원본 5%, 기존 STOP 조건을 유지한다.

## base_fix 기록

성공한 커밋마다 asset_id·item_ref·이전→새 key·가시 근거를 한 줄씩 아래에 기록한다.

- 18075585692187103 / piece_03 / LINER→SNEAKERS: 납작한 끈·둥근 낮은 갑피·고무 밑창이 보이는 스니커즈.
- 18075585692187103 / piece_04 / LINER→SNEAKERS: 반대쪽도 같은 낮은 갑피·납작한 끈·고무 밑창.
- 18006280736889580 / piece_03 / LINER→SNEAKERS: 납작한 끈·둥근 낮은 갑피·고무 밑창이 보이는 스니커즈.
- 18006280736889580 / piece_04 / LINER→SNEAKERS: 반대쪽도 같은 파란 스니커즈이며 둥근 앞코가 보임.

## 재개 후 누적

- ahspirin cleanup_17988051524793075: 12장 직접 판정, cleanup-check PASS·CLEANUP_COMMITTED, 생산 validator 통과. 기존 상태·ID·다른 Base 항목 보존. B 누적 7개 게시물 115장(직접 42 / skip 73), base_fix 4/30개.

- slot 4: 22장 원본 복구·S3 체크섬/크기/round-trip PASS, uncertain 0. Meta 6/77회, B S3 누적 175장.
- ahspirin cleanup_17992740176944669: 11장(직접 5 / skip 6), 길이 누락 4건 보완 후 PASS·CLEANUP_COMMITTED. base_fix 추가 0. B 누적 8개 게시물 126장(직접 47 / skip 79), base_fix 4/30개.

- ahspirin cleanup_18130544512558626: 11장(직접 5 / skip 6), cleanup-check PASS·CLEANUP_COMMITTED. B 누적 9개 게시물 137장(직접 52 / skip 85), base_fix 4/30개.

- slot 5: WAIT_GATE 동안 호출 없이 대기 후 1회 요청. 39장 원본 복구·S3 round-trip PASS, uncertain 0. Meta 7/77회, B S3 누적 214장.
- ahspirin cleanup_18105217720934074: 20장(직접 5 / skip 15), PASS·CLEANUP_COMMITTED. B 누적 10개 게시물 157장(직접 57 / skip 100), base_fix 4/30개.

- ahspirin cleanup_17907598293365227: 19장(직접 5 / skip 14), PASS·CLEANUP_COMMITTED. B 누적 11개 게시물 176장(직접 62 / skip 114), base_fix 4/30개.

- ahspirin cleanup_18084682694008523: 20장(직접 5 / skip 15), PASS·CLEANUP_COMMITTED. 단체 사진의 주인공 7명은 각각 구분했다. 후보집에 apron Base key가 없어 실제 앞치마를 드레스라고 바꾸지 않고 unresolved로 보존했다. 이는 원본 복구 불확정과 별개인 일반 시각 fragment다. B 누적 12개 게시물 196장(직접 67 / skip 129), base_fix 4/30개.

- slot 6: 30장 원본 복구·S3 round-trip PASS, uncertain 0. Meta 8/77회, B S3 누적 244장.
- ahspirin cleanup_18149151304415630: 20장(직접 5 / skip 15), PASS·CLEANUP_COMMITTED. B 누적 13개 게시물 216장(직접 72 / skip 144), base_fix 4/30개.

- ahspirin cleanup_18106812700889336: 20장(직접 5 / skip 15), 직접 확인한 5장은 모두 no-fashion. PASS·CLEANUP_COMMITTED. B 누적 14개 게시물 236장(직접 77 / skip 159), base_fix 4/30개.

- slot 7: 17장 원본 복구·S3 round-trip PASS, uncertain 0. Meta 9/77회, B S3 누적 261장.
- ahspirin cleanup_17964587918906050: 10장(직접 5 / skip 5), PASS·CLEANUP_COMMITTED. B 누적 15개 게시물 246장(직접 82 / skip 164), base_fix 4/30개.

- ahspirin cleanup_18060775613467437: 7장(직접 5 / skip 2), PASS·CLEANUP_COMMITTED. B 누적 16개 게시물 253장(직접 87 / skip 166), base_fix 4/30개.

- ahspirin cleanup_17938471239187833: 10장(직접 5 / skip 5), 양말 용어 경로 오기 수정 후 PASS·CLEANUP_COMMITTED. B 누적 17개 게시물 263장(직접 92 / skip 171), base_fix 4/30개.

- slot 8: 33장 원본 복구·S3 round-trip PASS, uncertain 0. Meta 10/77회, B S3 누적 294장.

- ahspirin cleanup_18079121561573645: 14장(직접 5 / skip 9), 신규 판정 용어·정규 경로 수정 후 PASS·CLEANUP_COMMITTED. B 누적 18개 게시물 277장(직접 97 / skip 180), base_fix 4/30개.

- ahspirin cleanup_18164536228418287: 19장(직접 5 / skip 14), 신규 모자 정규 경로 수정 후 PASS·CLEANUP_COMMITTED. B 누적 19개 게시물 296장(직접 102 / skip 194), base_fix 4/30개.

- slot 9: WAIT_GATE 안내 시각 이후 1회 실행, 16장 원본 복구·S3 round-trip PASS, uncertain 0. Meta 11/77회, B S3 누적 310장.

## 최종 상태: STOP (2026-11-05 10:03 KST)

열린 cleanup_18066939302667458의 16장 판정을 모두 저장했다. 다른 JSON 오류 수정 후 TO→KC 정정의 증거 조건 불일치 1건만 남았다. 기존 TO에는 cardigan Design Type이 허용되지 않아 compiler가 canonical 비교 전에 거부한다. 18의 정확한 canonical mismatch 조건을 임의로 넓히지 않고 중지했다. 상세·17개 미반영 정정 목록·승인 제안은 **20_codex_stop.md**다. 현재 B 19개 게시물 296장 커밋, 성공 base_fix 4개, Meta 11/77회, S3 310장, 원본 불확정 0장. slot 10 및 adhoc 미실행.
