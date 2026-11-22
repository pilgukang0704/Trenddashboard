# 두 자산 재판정 완료 작업
- 작성: codex, 2026-11-17 KST
- 상태: STOP — 두 자산 로컬 커밋 완료, Snowflake dry-run의 공개 인스턴스 비교 실패
- 이전 파일: 09_claude_prompt.md

09 승인에 따라 Base 갱신과 Detail 상태 초기화를 분리했다. allow_overwrite=False와 기존 validator는 유지했다. 실제 compiler·병합·signals를 사용하는 회귀 테스트에서 동일 Base 키/이미 reviewed 대상의 check·commit, Base 레코드 바이트 보존, 대상 밖 레코드 바이트 보존 및 Base 키 재분류 사례가 통과했다. 최종 결과는 검사와 운영 반영 후 아래에 기록한다.

## 코드·테스트

- 수정: scripts/vlm_flow.py에서 Base 갱신과 Detail 초기화를 분리했다. explicit 대상이고 skip이 아니면 Base 키가 같아도 Detail 상태를 초기화한다. Base 키가 같으면 Base 레코드는 유지한다.
- allow_overwrite=False 및 기존 validator 유지. tests/test_explicit_asset_relabel.py에 실제 compiler·병합·signals 경로로 check·commit을 검사하는 회귀 테스트 추가. 동일 키/이미 reviewed, Base 정규 UTF-8 바이트 보존, 대상 밖 바이트 보존, Base 재분류 사례 모두 PASS.
- tests/ **170개** + 관련 scripts **44개** = **214개 PASS**. explicit 테스트 16개 포함. git diff --check PASS.
- 이번 09 코드 변경 파일: scripts/vlm_flow.py, tests/test_explicit_asset_relabel.py. 03·05부터의 누적 파일은 위 두 개 및 scripts/test_detail_transaction_lane.py, docs/VLM_FLOW.md다.

## 자산별 결과

| 계정 / 자산 | 판정 변화·결과 |
| --- | --- |
| jisoo39 / 18020443580876181 | 이전 COMMITTED 보존, 재실행 없음. piece_02 ID 유지, HD/hoodie → TO/디자인 미확정(어깨·끈·소매 구조 가림). piece_06 ETC ACC/waist_belt는 비착용 허리 묶음이므로 삭제. 나머지 5개 ID·Base 키 유지, 디자인·속성·신뢰도 재판정. 09 전후 Base·Detail 자산 해시 각각 동일. |
| ririri.xx / 18617658439002790 | 저장된 4개 판정 그대로 cleanup-check PASS → CLEANUP_COMMITTED. CT/trench_coat 0.99→0.98, MUFFLER/skinny_scarf 0.83→0.90, OP/sweater_dress 0.84→0.91, JEWELLERY/band_ring 0.99→0.97. ID·Base 키 유지, 속성·신뢰도·증거 재판정. Base 변경 0개. |

두 패키지 실제 commit_report 모두 COMMITTED, pipeline/engine/policy validator 0/0/0.

귀 주변 밝은 부분을 귀걸이로 추가하지 않은 것은 **07에 명시된 Claude의 결정**이다. 신규 ITEM_ID 추가 기능은 만들지 않았다.

## 보존·손상 검사

- v2 scope의 두 자산 밖 Base·Detail 전체 자산 레코드 digest: 각각 baseline과 동일.
- ririri.xx Base 전체 자산 레코드: previous.json과 동일.
- 생존 ID 모두 유지. 삭제 집합은 `18020443580876181:piece_06` 한 개, 신규 0개.
- 운영 로컬 Detail 전체 visible_evidence/separation_evidence/uncertainty_notes에서 `??` 또는 U+FFFD가 있는 ITEM **0개**.
- 로컬 POST **4,376** / ITEM **171,398**.

## 공개 payload 비교

기준은 trend_dashboard.html의 dashboard-data다. persist_classifications=False로 메모리에서 새 payload를 생성했다. 제외는 meta.generated_at_kst, design_signals.generated_at_utc 및 design_instances의 visible_evidence/separation_evidence/uncertainty_notes뿐이다.

두 자산의 이전 Base·Detail만 메모리에서 복원하고 signals를 다시 계산한 payload는 위 제외 후 공개 기준과 **완전히 동일**했다. 따라서 아래 차이는 두 자산 판정에서만 발생한 직접 변화와 파생 집계다. 그 밖 차이 **0개**.

공개 파일 **14개**(trend_dashboard.html, pages_release/index.html, data JSON 12개)는 비교 전후 바이트 동일. 공개 파일 재작성·배포 없음. meta.design_item_instances **171,399 → 171,398**.

아래는 변경 경로 전부다. 배열은 post_id/id/instance_id/signal_key로 대응하고 $order는 순서·멤버 집합 차이다. attributes 한 축, design_types 및 signal_key 하나는 해당 하위 트리 전체를 비교한 뒤 객체 경로 하나로 표시한다.

### 직접 변화 (57개)


공통 접두사 `posts[post_id=17948450187289869].assets[id=18020443580876181]`에 아래 접미사를 이어 붙인다.

- `.design_instances.$order`
- `.design_instances[instance_id=18020443580876181:piece_01].attributes.color_family`
- `.design_instances[instance_id=18020443580876181:piece_01].attributes.fit`
- `.design_instances[instance_id=18020443580876181:piece_01].attributes.garment_length`
- `.design_instances[instance_id=18020443580876181:piece_01].attributes.neckline`
- `.design_instances[instance_id=18020443580876181:piece_01].attributes.opening_type`
- `.design_instances[instance_id=18020443580876181:piece_01].attributes.silhouette`
- `.design_instances[instance_id=18020443580876181:piece_01].attributes.visible_material`
- `.design_instances[instance_id=18020443580876181:piece_02].attributes.fit`
- `.design_instances[instance_id=18020443580876181:piece_02].attributes.neckline`
- `.design_instances[instance_id=18020443580876181:piece_02].attributes.pattern`
- `.design_instances[instance_id=18020443580876181:piece_02].attributes.visible_material`
- `.design_instances[instance_id=18020443580876181:piece_02].base_item_confidence`
- `.design_instances[instance_id=18020443580876181:piece_02].base_item_key`
- `.design_instances[instance_id=18020443580876181:piece_02].design_types`
- `.design_instances[instance_id=18020443580876181:piece_02].reporting_item_key`
- `.design_instances[instance_id=18020443580876181:piece_03].attributes.color_family`
- `.design_instances[instance_id=18020443580876181:piece_03].attributes.fit`
- `.design_instances[instance_id=18020443580876181:piece_03].attributes.garment_length`
- `.design_instances[instance_id=18020443580876181:piece_03].attributes.pocket_type`
- `.design_instances[instance_id=18020443580876181:piece_03].attributes.silhouette`
- `.design_instances[instance_id=18020443580876181:piece_03].attributes.visible_material`
- `.design_instances[instance_id=18020443580876181:piece_03].design_types`
- `.design_instances[instance_id=18020443580876181:piece_04].attributes.color_family`
- `.design_instances[instance_id=18020443580876181:piece_04].attributes.heel_type`
- `.design_instances[instance_id=18020443580876181:piece_04].attributes.toe_shape`
- `.design_instances[instance_id=18020443580876181:piece_04].attributes.visible_material`
- `.design_instances[instance_id=18020443580876181:piece_04].base_item_confidence`
- `.design_instances[instance_id=18020443580876181:piece_04].design_types`
- `.design_instances[instance_id=18020443580876181:piece_05].attributes.color_family`
- `.design_instances[instance_id=18020443580876181:piece_05].attributes.visible_material`
- `.design_instances[instance_id=18020443580876181:piece_05].design_types`
- `.design_instances[instance_id=18020443580876181:piece_06]`
- `.design_instances[instance_id=18020443580876181:piece_07].attributes.color_family`
- `.design_instances[instance_id=18020443580876181:piece_07].attributes.visible_material`
- `.design_instances[instance_id=18020443580876181:piece_07].base_item_confidence`
- `.design_instances[instance_id=18020443580876181:piece_07].design_types`
- `.item_labels`
- `.primary_design_terms`

공통 접두사 `posts[post_id=17992318329010672].assets[id=18617658439002790]`에 아래 접미사를 이어 붙인다.

- `.design_instances[instance_id=18617658439002790:piece_01].attributes.color_family`
- `.design_instances[instance_id=18617658439002790:piece_01].attributes.fit`
- `.design_instances[instance_id=18617658439002790:piece_01].attributes.silhouette`
- `.design_instances[instance_id=18617658439002790:piece_01].attributes.visible_material`
- `.design_instances[instance_id=18617658439002790:piece_01].design_types`
- `.design_instances[instance_id=18617658439002790:piece_02].attributes.color_family`
- `.design_instances[instance_id=18617658439002790:piece_02].attributes.visible_material`
- `.design_instances[instance_id=18617658439002790:piece_02].base_item_confidence`
- `.design_instances[instance_id=18617658439002790:piece_02].design_types`
- `.design_instances[instance_id=18617658439002790:piece_03].attributes.color_family`
- `.design_instances[instance_id=18617658439002790:piece_03].attributes.fit`
- `.design_instances[instance_id=18617658439002790:piece_03].attributes.neckline`
- `.design_instances[instance_id=18617658439002790:piece_03].attributes.visible_material`
- `.design_instances[instance_id=18617658439002790:piece_03].base_item_confidence`
- `.design_instances[instance_id=18617658439002790:piece_03].design_types`
- `.design_instances[instance_id=18617658439002790:piece_04].attributes.color_family`
- `.design_instances[instance_id=18617658439002790:piece_04].attributes.visible_material`
- `.design_instances[instance_id=18617658439002790:piece_04].design_types`

### 파생 집계 (20개)

- `design_signals.weekly.2026-08-24.design_type_signals[signal_key=design_type.coat.trench_coat]`
- `design_signals.weekly.2026-08-24.structural_detail_signals.$order`
- `design_signals.weekly.2026-08-24.structural_detail_signals[signal_key=design_type.coat.trench_coat|fit.relaxed]`
- `design_signals.weekly.2026-08-24.structural_detail_signals[signal_key=design_type.coat.trench_coat|silhouette.oversized]`
- `design_signals.weekly.2026-08-24.structural_detail_signals[signal_key=design_type.dress.sweater_dress|fit.relaxed|neckline.round_neck]`
- `design_signals.weekly.2026-08-24.surface_detail_signals.$order`
- `design_signals.weekly.2026-08-24.surface_detail_signals[signal_key=design_type.coat.trench_coat|color_family.beige|visible_material.plain_woven]`
- `design_signals.weekly.2026-08-24.surface_detail_signals[signal_key=design_type.dress.sweater_dress|color_family.white|visible_material.openwork_knit]`
- `design_signals.weekly.2026-08-24.surface_detail_signals[signal_key=design_type.jewellery.band_ring|color_family.gold|visible_material.metal]`
- `design_signals.weekly.2026-09-28.design_type_signals[signal_key=design_type.shoe.court_sneaker]`
- `design_signals.weekly.2026-09-28.structural_detail_signals.$order`
- `design_signals.weekly.2026-09-28.structural_detail_signals[signal_key=design_type.jacket.hood_zip_up|garment_length.hip_length|silhouette.oversized]`
- `design_signals.weekly.2026-09-28.structural_detail_signals[signal_key=design_type.pants.cargo_pants|garment_length.ankle|silhouette.wide_leg]`
- `design_signals.weekly.2026-09-28.structural_detail_signals[signal_key=design_type.shoe.court_sneaker|heel_type.flat|toe_shape.round]`
- `design_signals.weekly.2026-09-28.surface_detail_signals.$order`
- `design_signals.weekly.2026-09-28.surface_detail_signals[signal_key=design_type.jacket.hood_zip_up|color_family.purple|visible_material.jersey]`
- `design_signals.weekly.2026-09-28.surface_detail_signals[signal_key=design_type.pants.cargo_pants|color_family.purple|visible_material.jersey]`
- `design_signals.weekly.2026-09-28.surface_detail_signals[signal_key=design_type.shoe.court_sneaker|color_family.grey|visible_material.suede]`
- `meta.design_item_instances`
- `posts[post_id=17948450187289869].primary_design_terms`

## Snowflake 사전 집합 비교

SELECT만 사용해 운영과 로컬 집합을 비교했다.

- POST 운영·로컬 각각 **4,376**, 삭제·신규 0.
- ITEM 운영 **171,399** / 로컬 **171,398**.
- 삭제 예상 **18020443580876181:piece_06 한 개**, 신규 **0개**.
- 운영 ITEM 근거 3필드의 `??` 행: 반영 전 **8개**.
- 기존 dry-run의 delete=0/total=null은 초기값이며 삭제 예측이 아니다. 위 ID 집합 비교가 실제 예상 삭제의 근거다.

## 실제 중단: Snowflake dry-run

- 명령: sync_trend_snowflake.py --dry-run, **1회 실행**.
- 저장 보고: outputs/snowflake_sync/20261117_103726.json.
- 실제 결과: **STOP / VALIDATION_FAILED / release_instance_multiset=1**.
- connected=false. POST·ITEM upsert=0, delete=0, total=null. DB 접속 전에 검증에서 멈췄다. **adhoc은 0회**다.
- 반영 후 운영 total 및 손상 0건 검증은 미실행이다. 마지막 읽기 전용 실측은 POST 4,376 / ITEM 171,399 / 근거 3필드의 `??` ITEM 8개다. 로컬 0개와 운영 8개를 구분한다.

실패 후 읽기 전용으로 전체 공개 자산 multiset을 다시 비교했다. 불일치는 승인 대상 **jisoo39 / 18020443580876181 한 자산뿐**이다.

| 공개본에만 있는 (Base, 보고 키, Design Type) | 새 로컬에만 있는 값 |
| --- | --- |
| (HD, HD, design_type.top_shirt.hoodie) 및 (ETC ACC, ETC ACC, design_type.scarf_belt.waist_belt) | (TO, TO, null) |

원인: scripts/sync_trend_snowflake.py의 validate_rows는 pages_release/data의 기존 공개 인스턴스 구성과 새 적재 행의 (Base 키, 보고 키, Design Type) multiset 일치를 요구한다. 이번 승인된 piece_02 재분류·piece_06 삭제로 jisoo39의 구성이 바뀌었고, 공개 재배포는 금지되어 공개본은 이전 구성을 유지하므로 이 검증에 걸렸다. ririri.xx의 디자인 신뢰도·속성 변경은 이 multiset 불일치를 만들지 않았다.

이는 09에서 수정 승인한 vlm_flow explicit 초기화 결함의 재발이 아니라 Snowflake의 기존 공개본 일치 validator 실패다. 03·05·07·09의 중단 조건에 따라 멈췄다. validator를 완화하거나 공개본·적재 원천을 고쳐 우회하지 않았으며 sync_trend_snowflake.py는 수정하지 않았다. 공개 재배포 금지와 검증 완화 금지를 유지하면서 이 승인된 차이를 어떻게 검증할지 후속 지시가 필요하다.

## 다음 및 금지 사항 준수

- 두 자산 로컬 커밋은 완료됐으므로 재판정·cleanup-commit을 반복하지 않는다. 이미 완료한 jisoo39 결과도 그대로 보존했다.
- 다음 작업은 승인된 두 자산 변화와 기존 공개본을 함께 다룰 Snowflake 검증 경로 결정이다. 이후 검증을 통과하면 재집합 비교 → dry-run → adhoc 1회 → 읽기 전용 최종 확인으로 이어간다. 이번에는 adhoc을 아직 소비하지 않았다.
- 마지막 fresh status: finish queued=0 / running=null / worker_alive=false / halted=null.
- status next: `refresh round 2026-11-16 collected (50/50): release once to S3 for the whole round if not yet published (local commit, no push)`. 조건부 일반 안내이며 이번 작업의 공개 재배포 금지에 따라 실행하지 않았다.
- 수집, 공개 재배포, S3 publish, GitHub push, pages_release pull·merge·reset 없음. scope·manifest·운영 저장소 직접 편집 없음.
- 최종 git diff --check PASS. 보고서와 판정의 한글/영어 텍스트는 apply_patch로 저장했다.

