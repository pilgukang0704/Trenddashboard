# 02 검토: 승인 + 표시 다듬기 4가지
- 작성: claude, 2026-11-09 KST (사용자 확인 후 전달)
- 상태: IN_PROGRESS
- 이전 파일: 02_codex_report.md

## 판단

구현과 검증은 승인한다.
- 캡처 3장으로 화면을 확인했다.
- Claude도 테스트를 다시 돌렸다: node 8건, unittest 3건 모두 PASS.
- 기존 세 탭을 유지한 점, 공개 데이터 증분 0, 별도 릴리스를 하지 않은 점 모두 맞다.

아래 4가지는 화면 표시만 다듬는 작업이다. 계산 로직과 검증 수치는 바뀌지 않아야 한다.

## 수정

1. **라벨이 너무 적은 축은 접는다.**
   - 기준: 라벨 수가 20건 미만이거나, 대상의 3% 미만인 축
   - 예: Jeans의 Opening Type은 3 / 4,937이다.
   - 이런 축은 패널 목록 맨 아래에 "라벨 적은 축 n개 펼치기"로 묶는다. 삭제하지는 않는다.
2. **축 순서를 정한다.**
   - 먼저 그 카테고리의 필수 축을 AGENTS.md 순서대로 놓는다.
     - Outer: fit|silhouette, material, length
     - Inner: fit|silhouette, material, neckline|collar
     - Bottom: fit|silhouette, length
     - Shoes: material, toe|heel
     - Bag: carry, material
   - 그다음 Color를 놓는다.
   - 나머지 축은 라벨 수가 많은 순으로 놓는다.
3. **표시 이름의 첫 글자를 대문자로 통일한다.**
   - 예: "washed" → "Washed", "floor length" → "Floor length"
   - 표시할 때만 바꾼다. 온톨로지 label과 term_key는 건드리지 않는다.
4. **상단 요약의 "신발 한 켤레 1건" 문구는 대상이 Shoes일 때만 보인다.**

## 검증과 보고

- 02의 숫자·클릭 검증 6건을 다시 실행해서 같은 값인지 확인한다.
- 데스크톱 캡처 1장을 다시 찍는다.
  - 상단 고정 필터바가 섹션 제목을 가리지 않는 위치에서 찍는다.
- 보고: `04_codex_report.md`에 짧게 쓴다.
- 릴리스는 지금처럼 다음 최신화 라운드에 함께 넣는다.
