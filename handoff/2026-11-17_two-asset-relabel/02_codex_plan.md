# 두 자산 재판정 경로 확인 및 확장안
- 작성: codex, 2026-11-17 KST
- 상태: APPROVAL_NEEDED
- 이전 파일: 01_claude_prompt.md

기존 경로를 읽기 전용으로 확인했다. Base 항목을 제거하는 cleanup 구현은 있지만, 현재 명령으로 이번 두 자산만 선택하여 그 구현에 진입할 수 없다. 01의 3번 조건에 따라 재판정 패키지 생성·코드 변경·운영 커밋·Snowflake 반영은 실행하지 않았다.

## 확인 결과

| 경로 | 현재 동작 | 이번 작업에 부족한 부분 |
| --- | --- | --- |
| 일반 detail-redo | 원 패키지 전체 자산의 빈 템플릿 생성 | 단일 자산 선택 옵션이 없다. 다른 자산도 이미 다른 패키지로 보정되어 전체 redo가 적합하지 않다. |
| Detail base_fix | 물리 항목의 Base 키를 다른 유효 키로 교체 | 삭제가 아니다. 빈 값은 무시되며 physical_items의 항목을 제외하지 않는다. |
| Detail compiler | source physical_items와 semantic items의 item_ref 집합을 검증 | semantic에서 후디 한 항목만 빼는 방식은 기존 재고 검사에 걸린다. Base의 HD도 제거하지 못한다. |
| cleanup-relabel-prepare --post | 기존 ahspirin 승인 게시물 2개만 선택 가능 | jisoo39·ririri.xx를 선택할 수 없다. 기존 승인을 재사용하지 않는다. |
| cleanup-relabel-prepare --scope 및 full review | 새 Base+Detail 재고를 만들고 Base 항목 제거 가능. 백업·검증·복원 및 대상 밖 보존 검사 존재 | 승인 scope가 먼저 필요하다. 기존 relabel-freeze는 빈 core Design Type·Base 월·참여도 순으로 자동 선정하며, 이번 두 ID의 명시 선택 기능이 없다. scope를 손으로 쓰는 것은 금지다. |

코드 근거: `scripts/vlm_flow.py`의 `cmd_detail_redo`, `extract_base_fixes`, `fixed_base`, `relabel_selection`, `cmd_relabel_freeze`, `read_relabel_scope`, `cmd_scoped_relabel_prepare`, `cleanup_candidate`; `scripts/workflow_proposal_compiler.py`의 `compile_detail`.

운영 Detail의 실제 decision_file은 두 자산 모두 원 패키지다. 11/16 보정 패키지는 skip했으므로 소유권을 넘겨받지 않았다.

| 자산 | 실제 운영 소유 패키지 | 현재 재고 |
| --- | --- | --- |
| jisoo39 / 18020443580876181 | data/review/vlm/jisoo39/detail_20261016_032756 | 7아이템. 삭제 대상은 physical_item_ref asset_18020443580876181_piece_02, instance_id 18020443580876181:piece_02, HD/hoodie 0.88 |
| ririri.xx / 18617658439002790 | data/review/vlm/ririri.xx/detail_20261010_030345 | 4아이템. Base 키 CT·OP·MUFFLER·JEWELLERY |

Base 운영 자산은 item_labels 집합을 저장하며 물리 항목 재고를 별도로 저장하지 않는다. 따라서 jisoo39 Base의 HD 키 제거와 Detail의 해당 물리 아이템 제거를 같은 검증 트랜잭션으로 수행해야 한다.

## 방법 비교

| 방법 | 변경 코드·산출물 | 운영 스토어 영향 | 평가 |
| --- | --- | --- | --- |
| A. 기존 scoped full-review cleanup 경로에 두 ID 명시 선택과 엄격한 변경 제한 추가 | scripts/vlm_flow.py, 관련 테스트. 기존 helper가 scope·새 패키지·Base/Detail 판정 산출물·검사/커밋 보고서를 생성 | Base: jisoo39 HD 하나 제거 및 필요한 게시물 집계. Detail: 두 자산만 재판정. signals: 이에 따른 재계산 | 추천. 기존 Base+Detail 동시 커밋·백업·validator·실패 복원을 재사용한다. |
| B. detail-redo에 자산 선택과 명시적 물리 항목 삭제 기능 추가 | scripts/vlm_flow.py, 관련 테스트. Detail 재고 투영 및 compiler 입력 생성 경로에 삭제 예외 필요 | 위와 동일하되 Detail 경로가 Base 재고 삭제까지 담당 | 가능하지만 키 교체만 하던 Detail 경로에 삭제 기능을 새로 넣어야 하며 변경 범위가 더 넓다. |

## 추천안 A의 구체적 제한

1. 두 ID만 명시 선택하는 별도 scope 모드를 추가한다. 기존 blank_core_preserve_inventory 모드와 기존 scope의 의미는 유지한다. 수동 manifest·scope 작성 및 기존 scope 재고정은 하지 않는다.
2. 판정 전 현재 Base·Detail 원본과 이미지 바이트를 기존 scope/preimage 방식으로 고정한다. 원본은 승인 후 각각 다시 열고 빈 base_task.json에 Base+Detail을 함께 영어로 작성한다.
3. 허용 Base 변경은 jisoo39에서 HD 한 키 제거뿐이다. 나머지 Base 키는 두 자산 모두 유지한다. ririri.xx Base 자산 레코드와 대상 밖 Base 자산 레코드는 그대로 보존한다. 이미지에서 이 제한과 충돌하는 사실이 보이면 임의로 범위를 넓히지 않고 보고한다.
4. jisoo39 후디 instance_id만 삭제를 허용한다. 살아남은 항목 ID는 순번 이동으로 재발급하지 않도록 기존 ref/ID 대응을 유지한다. 다른 삭제·추가가 필요하면 커밋 전에 보고한다. 두 자산의 유형·속성·신뢰도는 이미지에 근거하여 재판정한다.
5. 두 자산 밖 모든 Base·Detail 자산의 정규 UTF-8 레코드 바이트 동일성을 후보 생성과 실제 커밋 후에 검사한다. 해당 게시물 집계와 전체 summary/signals는 허용된 두 자산 변화에서만 재계산한다. 다른 자산이 달라지면 실패·복원한다.
6. 테스트: 두 ID 외 선택 거부, HD 외 Base 키 변경 거부, 다른 아이템 삭제 거부, 생존 ID 유지, 대상 밖 바이트 불변, 검사 실패 시 미반영·복원, 기존 모드 회귀. 기존 세 validator는 완화하지 않는다.

## 승인 후 수행할 검증·Snowflake

- 운영 근거 3필드의 손상 문자열 전체 0, 대상 밖 판정 해시 동일 여부를 검사한다.
- 공개 비교는 01이 지정한 trend_dashboard.html 기준으로 생성 시각 2필드·근거 3필드를 제외한다. 두 자산의 직접 변화와 그에 따른 파생 집계 경로를 모두 기록한다. 후디 제거에 따른 meta.design_item_instances·design_signals 집계 변화는 예상되므로, 직접 변화와 파생 집계를 구분하여 계산 근거를 남긴다. 그 외 차이는 STOP한다.
- Snowflake 기존 --dry-run은 DB에 접속하지 않으며 source 수량만 계산한다. total은 null이고 delete 0은 초기값이라 실제 삭제 예측값이 아니다. 이 한계를 숨기지 않고, 반영 전 읽기 전용으로 운영 ITEM_ID 집합과 새 로컬 집합을 비교하여 삭제가 위 후디 ID 하나인지 확인한다.
- 예상 POST 4,376 / ITEM 171,398 / delete ITEM 1. 실제 재판정이 이 예상과 다르면 자산·ID별 이유를 먼저 검토한다. 대상 밖 삭제는 STOP, --allow-shrink 요구 시에도 실행하지 않고 보고한다.
- 조건 충족 시 adhoc 1회 후 실제 total·delete 및 근거 3필드의 ?? 행 0을 조회한다. 공개 파일 수정·재배포·수집은 하지 않는다.

## 승인 요청 및 현재 상태

**추천안 A에 필요한 scripts/vlm_flow.py 및 테스트 확장을 승인하면**, 두 자산 전용 scope 생성부터 재판정·검사·커밋·Snowflake 1회 반영까지 01의 범위대로 수행한다. 현재 승인된 단일 자산 detail-redo 옵션 추가만으로는 Base 재고 삭제를 해결할 수 없어, 01의 3번 지시에 따라 이 구체적 확장안을 먼저 제출한다. 이번 승인 대기는 스킬의 추가 승인 요구가 아니라 01 지시서의 명시적 조건이다.

- 한글 파이프 시험 PASS.
- fresh status: 열린 페이지/Detail/legacy transaction 없음, finish queue 0. 라운드는 기존 2026-11-16 완료 상태다.
- status next: refresh round 2026-11-16 collected (50/50): release once to S3 for the whole round if not yet published (local commit, no push). 이미 배포한 라운드의 조건부 안내이며 실행하지 않았다.
- 이번 변경 파일은 이 계획서뿐이다. 원본 이미지를 아직 새로 판정하지 않았고 운영 스토어·코드·Snowflake는 변경하지 않았다.
