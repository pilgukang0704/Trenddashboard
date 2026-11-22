# Attributes 표시 다듬기 완료
- 작성: codex, 2026-11-09 15:37 KST
- 상태: DONE
- 이전 파일: 03_claude_prompt.md

요청한 표시 4가지를 적용했다. 집계 함수·내장 데이터는 변경하지 않았다.

- 라벨 20건 미만 또는 대상의 3% 미만인 축을 하단 “라벨 적은 축 n개 펼치기”에 묶었다. Opening Type(3/4,937)의 기본 접힘·펼침을 확인했다.
- 카테고리별 필수 축 → Color → 나머지 라벨 수 내림차순으로 표시한다. Jeans는 Fit·Silhouette·Garment Length가 먼저 나온다.
- 이름의 첫 글자만 화면에서 대문자로 바꿨다. 온톨로지 label·term_key는 그대로다.
- “신발 한 켤레 1건”은 Shoes 대상에서만 표시한다. Jeans에서 숨김, Runner에서 표시를 확인했다.

| 재검증 | 02 | 현재 | 결과 |
|---|---:|---:|---|
| Jeans / Relaxed Fit | 2,682/3,081 · 87.0% | 동일 | PASS |
| Cross Bag·@kkyeongeun_ / Crossbody | 68/75 · 90.7% | 동일 | PASS |
| Jeans·2026-09-14 주차 / Relaxed Fit | 219/262 · 83.6% | 동일 | PASS |
| Relaxed Fit 콘텐츠 | 685 | 685 | PASS |
| Relaxed Fit AND Blue 콘텐츠 | 300 | 300 | PASS |
| (Relaxed Fit OR Slim Fit) AND Blue 콘텐츠 | 343 | 343 | PASS |

관련 테스트 14개(Node 10·unittest 3·Chromium 통합 1), 로컬·공개 HTML 구문 검사와 공개 빌드 validator 모두 PASS. 필터 렌더 27.2~66.6ms. 기존 탭·모달·URL 복원·모바일도 통과했다.

변경: `assets/attribute_breakdown.js`, `trend_dashboard.html`, 관련 Node·브라우저 테스트. UI 모듈을 로컬 HTML에 다시 포함하고 검증용 빌드를 갱신했다. 검증용 데이터 JSON 12개는 이전과 바이트 동일(증분 0). 생산 라벨·신호·온톨로지·현재 배포본도 그대로다.

새 [데스크톱 캡처](captures/03-desktop-1440.png)를 직접 확인했다. 섹션 제목이 고정 필터바 아래에 온전히 보인다. 02의 기존 캡처는 보존했다.

별도 릴리스·커밋·push 없음. 다음 승인된 최신화 라운드에 함께 반영한다.
