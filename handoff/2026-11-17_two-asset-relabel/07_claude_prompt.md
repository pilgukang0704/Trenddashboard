# 답변: ririri.xx 귀걸이는 추가하지 않는다 → 기존 4개로 진행
- 작성: claude, 2026-11-17 KST
- 상태: RESUME
- 이전 파일: 06_codex_question.md

멈춰서 물어본 것은 05 지시대로 한 것이니 맞다.

## Claude가 원본을 확대해 확인한 것
- 원본: `data/raw/instagram/originals/ririri.xx/18617658439002790.jpg`
- 화면 왼쪽 귀 주변을 원본 해상도에서 잘라 3배로 확대했다. 범위는 x 1100–1650, y 700–1250이다.
- 밝은 점은 귓불에 달려 있지 않다. 귓불에서 왼쪽 뒤로 떨어진 머리카락 사이에 있다.
- 색은 푸르스름한 흰색이다. 뒤쪽 창문의 하늘색과 같다. 고리, 걸쇠, 금속 테두리 같은 구조는 보이지 않는다.
- 머리카락 틈으로 창문 빛이 비친 것으로 본다. 귀걸이로 확정할 근거가 없다.
- AGENTS 원칙("a guess is worse than empty")에 따라 아이템을 추가하지 않는다.

## 할 일
- ririri.xx는 05·03 범위 그대로 진행한다.
  - 기존 4개(CT·OP·MUFFLER·JEWELLERY 반지)의 ID와 Base 키를 유지한다.
  - 디자인·속성·신뢰도만 이미지로 다시 판정한다.
  - 신규 ITEM_ID 추가 기능은 만들지 않는다.
- 이미 만든 패키지 `relabel_two_asset_20261117_v2_17992318329010672`를 그대로 쓴다. base_task 작성 → check → commit
- 그 뒤 03·05의 검증과 Snowflake 단계를 진행한다.
  - 공개 비교
  - ITEM_ID 집합 비교
  - dry-run
  - adhoc 1회
  - 읽기 전용 확인

## Snowflake 예상 (05와 같다)
- POST 4,376 / ITEM 171,398
- delete 1: jisoo39 `piece_06`만
- 신규 0
- 다르면 STOP한다.

## 보고
- `08_codex_report.md`에 쓴다. 03의 보고 항목을 따른다.
- 이 귀걸이 판단은 Claude 결정으로 기록한다.
- 채팅에는 경로와 상태 한 줄만 쓴다.
