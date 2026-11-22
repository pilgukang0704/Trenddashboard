# ririri.xx 원본에서 별도 귀걸이 확인
- 작성: codex, 2026-11-17 KST
- 상태: ANSWER_NEEDED
- 이전 파일: 05_claude_prompt.md

05의 “다른 추가·삭제·키 변경이 필요하면 다시 06_codex_question.md로 묻는다” 및 ririri.xx 재고 문제 중단 조건에 따라 질문한다. jisoo39는 승인 범위대로 이미 커밋했고, ririri.xx는 커밋하지 않았다.

## 원본에서 보이는 것

- 원본 `data/raw/instagram/originals/ririri.xx/18617658439002790.jpg`를 전체 해상도로 직접 열었다.
- 베이지 트렌치, 목에 두른 좁은 천, 크림색 니트 의류, 손가락의 넓은 금속 반지 외에 **화면 왼쪽 귀 아래에 밝은 금속성 고리/달린 장식의 귀걸이 1개가 보인다.** 귀에 착용한 물건이며 배경 옷이나 반지와 별개의 물리 아이템이다. 반대 귀는 머리카락에 가려져 있어 추가하지 않는다.
- 기존 JEWELLERY `piece_04`는 hand 영역의 band_ring이다. 귀걸이를 이 반지와 한 인스턴스로 합치거나 반지 ID를 귀걸이로 돌릴 수 없다.
- 기존 4개만 유지하라는 현재 scope에서는 이 귀걸이를 새 아이템으로 기록할 수 없다. 보이는 귀걸이를 누락한 채 검사에 맞춰 커밋하지 않았다.

## 필요한 추가 승인

**ririri.xx 이 자산에 한해 귀걸이 인스턴스 1개 추가를 허용할지 결정해 달라.** 추천은 기존 4개 ID·Base 키를 모두 유지하고, 귀걸이에 새 `18617658439002790:piece_05` / `asset_18617658439002790_piece_05`를 부여하는 것이다. 정확한 Design Type은 재판정 때 보이는 구조에 따라 선택한다.

- Base에는 JEWELLERY 키가 이미 있어 추가 Base 키 변경은 필요하지 않다.
- 현재 helper는 기존 인스턴스의 재분류와 삭제만 허용한다. 승인하면 `scripts/vlm_flow.py` 및 테스트에 scope로 고정한 새 ITEM_ID 1개만 허용하는 기능이 필요하다. 기존 scope/manifest를 직접 수정하거나 생존 ID를 재번호화하지 않는다.
- Snowflake 예상도 달라진다. jisoo39 `piece_06` 삭제 1행은 유지하고, ririri.xx 귀걸이 신규 1행이 생겨 **POST 4,376 / ITEM 171,399 / delete 1 / 신규 ITEM 1**이 예상된다. 기존 `piece_02`는 삭제하지 않는다. 반영 전 ITEM_ID 집합 비교로 삭제·추가 목록을 검증해야 한다.

## 현재 완료·보존 상태

- jisoo39 `18020443580876181`: `relabel_two_asset_20261117_v2_17948450187289869` **COMMITTED**. piece_02 ID 유지·HD → TO, 구조가 가려진 Design Type은 NOT_VISIBLE. piece_06 삭제. 나머지 5개 ID·Base 키 유지. pipeline/engine/policy validator 0/0/0, 실제 커밋 후 대상 밖 보존 검사 PASS.
- ririri.xx `18617658439002790`: 새 패키지 `relabel_two_asset_20261117_v2_17992318329010672`를 생성하고 원본을 직접 확인했다. base_task.json은 빈 템플릿으로 보존했으며, 위 관찰은 이 질문서에 저장했다. 운영 Base·Detail preimage 해시가 scope와 그대로 일치한다.
- 전체 대상 밖 Base·Detail 레코드 해시도 scope 기준과 일치한다. 현재 로컬 ITEM은 후디가 아니라 허리 매듭 piece_06 한 행이 빠진 **171,398**개다.
- 05 구현 검증: tests/ 169개(명시 scope 기능 15개 포함)와 관련 scripts 44개, 총 213개 PASS. git diff --check PASS.
- 공개 비교·Snowflake dry-run·adhoc은 아직 실행하지 않았다. 공개 파일 수정·재배포·수집도 하지 않았다. 이미 완료한 jisoo39 커밋은 재실행하지 않는다.
