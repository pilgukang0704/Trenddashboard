# 속성 영역 이동·작은 카드 완료 / 라운드는 재부팅 후
- 작성: codex, 2026-11-09 16:23 KST
- 상태: DONE
- 이전 파일: 07_claude_prompt.md

Attributes를 4번째 탭에서 제거하고 `contentFilterSummary`로 옮겼다. 기존 요약·일치 건수 → 대상 칩 → 작은 축 카드 → 선택 속성 칩/전체 해제 순서다. 기본 펼침이며 접힘 상태도 URL로 복원된다. 디자인 카드의 “속성 보기”는 대상을 정하고 새 영역으로 스크롤한다.

1440px 8열·1024px 4열·640px 이상 2열·그 미만 1열로 표시한다. 같은 줄의 카드 높이는 같고 긴 이름은 말줄임·title 툴팁을 쓴다. 8개 밖의 축은 추가 축 영역으로 보내되 선택 축은 접지 않는다. 선택 축이 8개보다 많으면 모두 보이도록 다음 줄로 이어진다.

| 재검증(게시물 단위) | 직접 계산 | 화면 | 결과 |
|---|---:|---:|---|
| Jeans / Relaxed Fit | 685/778 · 88.0% | 동일 | PASS |
| Cross Bag·@kkyeongeun_ / Crossbody | 22/24 · 91.7% | 동일 | PASS |
| Jeans·2026-09-14 주차 / Relaxed Fit | 50/59 · 84.7% | 동일 | PASS |
| Relaxed Fit | 685 | 상단=결과=실제 카드 685 | PASS |
| Relaxed Fit AND Blue | 300 | 상단=결과=실제 카드 300 | PASS |
| (Relaxed Fit OR Slim Fit) AND Blue | 343 | 상단=결과=실제 카드 343 | PASS |

JP 다섯 조건도 **5=5=5**, 선택 축 5개 모두 노출·대상 칩 1개다. Design Type 추가 클릭은 2=2=2로 일치했다. 기존 3개 탭은 유지했고 각 카드 선택의 원래 POSTS 숫자와 콘텐츠 결과가 일치함을 확인했다. 도식화·모달·정렬·URL·접힘 복원·가로 넘침 검사도 PASS.

테스트 18개(Node 14·HTML 갱신 3·Chromium 통합 1), 로컬/공개 HTML 구문 검사·공개 빌드 validator PASS. 검증용 JSON 12개는 이전과 바이트 동일, 추가 공개 필드 0. 생산 라벨·신호·온톨로지·현재 공개본은 변경하지 않았다.

변경: `trend_dashboard.html`, `assets/attribute_breakdown.js`, 관련 Node·브라우저 테스트. 미리보기 갱신 및 **http://127.0.0.1:8765/** 응답 바이트 일치 확인.

직접 확인한 캡처: [1440px·8개 한 줄](captures/07-attributes-summary-1440.png), [1024px·4열](captures/07-attributes-summary-1024.png), [390px·1열](captures/07-attributes-summary-390.png).

**사용자 최신 지시: UI를 끝내고, 라운드는 재부팅 후 시작한다.** 이번에는 수집·가드 복구·증빙 복사·릴리스·커밋·push·Snowflake를 실행하지 않았다. 재부팅 후 `docs/REBOOT_HANDOFF.md`의 최신 포인터와 `handoff/2026-11-09_round/04_claude_prompt.md`를 읽고 fresh status부터 확인한다. 완료한 UI를 다시 만들거나 11/8 배포·동기화를 반복하지 않는다.
