# 모바일 Categories 가림 수정 완료 / 재부팅 대기
- 작성: codex, 2026-11-09 16:44 KST
- 상태: DONE
- 이전 파일: 09_claude_prompt.md

768px 미만에서 세로 탭을 하단 중앙의 가로 알약 버튼으로 바꿨다. `Categories · 현재 선택`을 표시하고 기존 드로어 열기·닫기·aria 동작을 유지한다. 768px 이상은 기존 세로 탭 그대로다.

겹침 조사·수정:

- Categories: 하단 위치에 safe-area-inset-bottom을 반영했다. 본문 아래 84px+안전 영역, 드로어 아래 76px+안전 영역을 확보해 마지막 콘텐츠·더 보기·드로어 내용을 가리지 않는다.
- 상단 필터바: 768px 미만에서 고정을 풀어 여러 줄 필터가 본문을 덮지 않게 했다.
- 모달: 미디어·라벨 모달이 열리면 Categories 버튼을 숨긴다. 닫으면 다시 표시한다. 기존 모달 닫기 버튼은 유지했다.

검증 **19개 PASS**(Node 14·HTML 갱신 3·Chromium 통합 2). 공개 빌드 validator·로컬/공개 HTML 구문 검사 PASS. 기존 숫자·클릭 6건과 JP 다섯 조건의 5=5=5도 동일하다.

390px에서 하단 중앙·44px 이상 높이·하단 여백 12px(캡처 환경)을 확인했다. 더 보기 버튼과 겹치지 않으며 클릭해 카드 추가가 동작했다. 두 모달에서 숨김·복귀, 드로어 aria-expanded/aria-hidden/inert 전환, 가로 넘침 없음도 확인했다. 768px·1440px에서는 기존 vertical-rl·왼쪽 고정·중앙 높이를 확인했다.

직접 확인한 캡처:

- [390px 속성 영역](captures/09-category-mobile-attributes-390.png)
- [390px 콘텐츠 맨 아래·더 보기](captures/09-category-mobile-bottom-390.png)
- [390px 드로어 열림](captures/09-category-mobile-open-390.png)
- [768px 기존 세로 탭](captures/09-category-desktop-768.png)
- [1440px 기존 세로 탭](captures/09-category-desktop-1440.png)

변경: `trend_dashboard.html`, `tests/test_dashboard_attributes_browser.py`. 미리보기 빌드 갱신 및 http://127.0.0.1:8765/ 바이트 일치 확인. 검증용 JSON 12개는 이전과 동일하며 생산 라벨·신호·온톨로지·현재 공개본은 변경하지 않았다.

**여기서 멈춘다.** 라운드·가드 복구·증빙 복사·Meta·릴리스·push·Snowflake는 실행하지 않았다. 사용자가 재부팅한 뒤 [라운드 04 지시](../2026-11-09_round/04_claude_prompt.md)로 재개한다. `docs/REBOOT_HANDOFF.md`의 최신 포인터도 갱신했다. 이번 UI 수정은 그 라운드 릴리스에 함께 포함한다.
