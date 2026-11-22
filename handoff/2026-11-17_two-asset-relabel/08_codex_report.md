# 두 자산 재판정 후속 보고

- 작성: codex, 2026-11-17 KST
- 상태: STOP — ririri.xx cleanup-check의 기존 리뷰 덮어쓰기 validator 오류
- 지시: 07_claude_prompt.md (03·05 승인 범위 유지)

## 판정 및 패키지

- jisoo39 / `18020443580876181` / `relabel_two_asset_20261117_v2_17948450187289869`: 이전 실행에서 CLEANUP_COMMITTED. 이번에는 재커밋하지 않았다. piece_02 ID 유지, HD/hoodie → TO/디자인 미확정(구조 가림); 비착용 허리 묶음 piece_06 삭제. 나머지 5개 ID·Base 키 유지. 실제 commit_report COMMITTED, pipeline/engine/policy validator 0/0/0.
- ririri.xx / `18617658439002790` / `relabel_two_asset_20261117_v2_17992318329010672`: 원본 전체 해상도를 다시 열고 기존 4개 ID·Base 키를 유지한 새 Base+Detail 판정을 base_task.json에 저장했다. CT/trench_coat 0.98, MUFFLER/skinny_scarf 0.90, OP/sweater_dress 0.91, JEWELLERY/band_ring 0.97. 드레스는 원본에서 몸통 아래로 이어지는 긴 니트 패널과 마감된 하단이 확인된다. 트렌치·드레스의 정확한 길이 구분은 접힌 다리와 가림으로 NOT_VISIBLE 처리했다. 속성·증거·신뢰도도 새로 작성했으며 모두 영어이다.
- 귀 주변의 밝은 부분을 귀걸이로 추가하지 않은 것은 **07에 명시된 Claude의 결정**이다. 신규 ITEM_ID 추가 및 추가 기능 구현은 하지 않았다.

## 실제 중단 원인

ririri.xx에 cleanup-check를 1회 실행했으나 다음 예외로 종료했다.

`fashion_design_pipeline.ValidationError: 18617658439002790: already reviewed; use --allow-overwrite deliberately`

- 위치: scripts/vlm_flow.py:3987 → scripts/fashion_design_pipeline.py:1752.
- 읽기 전용 진단: explicit 모드에서 Base 키 집합이 같으면 Base와 Detail 상태 초기화 분기를 건너뛴다. 이후 instances만 비우고 design_status는 reviewed인 상태로 allow_overwrite=False 병합을 호출해 거부된다. Base 키가 바뀐 jisoo39는 이 분기에 진입했으므로 앞선 커밋이 통과했다.
- JSON의 개별 항목 오류로 제시된 FAIL이 아니라 helper 병합 경로의 validator 예외다. 03의 validator 실패 중단 조건에 따라 중단했다. validator 완화, 덮어쓰기 우회, helper 추가 수정 및 커밋 재시도는 하지 않았다.
- ririri.xx cleanup-commit은 실행하지 않았고 commit_report.json도 없다. 저장한 판정은 다음 수정·재검사에 재사용할 수 있다.

## 보존 확인

실패 후 읽기 전용으로 확인했다.

- ririri.xx 운영 Base 및 Detail 전체 레코드: 패키지 previous.json과 각각 동일.
- v2 scope가 지정한 두 자산 밖 Base 및 Detail 전체 레코드 digest: 각각 scope baseline과 동일.
- 로컬 POST 4,376 / ITEM 171,398. jisoo39의 앞선 삭제 1개가 반영된 상태다.
- scope, manifest, 운영 저장소를 직접 편집하지 않았다.

## 변경 파일과 검사

- 앞선 03·05 작업: scripts/vlm_flow.py, tests/test_explicit_asset_relabel.py, scripts/test_detail_transaction_lane.py, docs/VLM_FLOW.md. 관련 설명과 고정 scope/full-review pin은 06_codex_report.md에 보존되어 있다.
- 앞선 최종 코드 검사: tests/ 169개 + 관련 scripts 44개 = **213개 PASS**, 신규 기능 테스트 15개 포함. git diff --check PASS. 이 결과는 이번 실물 패키지의 실패를 대신하지 않는다. 동일 Base 키를 유지한 실물 cleanup-check에서 위 결함이 확인되었다.
- 이번 07 후속 작성: ririri.xx 패키지 base_task.json 및 이 보고서. 코드 추가 수정 없음.

## 공개 비교 및 Snowflake

- 두 자산 완료 전 validator에서 멈췄으므로 공개 payload 비교 미실행. 직접 변화/파생 집계의 최종 비교 결과는 아직 없다.
- Snowflake ITEM_ID 집합 비교, dry-run, adhoc, 사후 읽기 전용 확인 모두 미실행. 이번 작업에서 Snowflake upsert/delete는 실행하지 않았다. 운영 total 및 남은 `??` 행 수를 이번 결과로 확인했다고 주장하지 않는다.
- 재개 시 필수 순서: helper 결함 수정과 회귀 검사 → 저장된 ririri.xx cleanup-check/cleanup-commit → 전체 보존·손상 문자 검사와 공개 비교 → 운영 ITEM_ID 집합 비교 → dry-run → adhoc 정확히 1회 → 읽기 전용 검증.
- 예상값은 그대로 POST 4,376 / ITEM 171,398, 삭제는 `18020443580876181:piece_06` 한 개, 신규 0. 다른 집합 변화이면 STOP. 완료된 jisoo39는 재실행하지 않는다.
- 수집, 공개 재배포, S3 publish, GitHub push 및 pages_release 조작 없음.
- 마지막 fresh status next: `refresh round 2026-11-16 collected (50/50): release once to S3 for the whole round if not yet published (local commit, no push)`. 이는 조건부 일반 안내이며, 이번 지시의 공개 재배포 금지에 따라 실행하지 않았다. 현재 작업의 next는 위 validator 결함 수정 후 ririri.xx 재검사다.
