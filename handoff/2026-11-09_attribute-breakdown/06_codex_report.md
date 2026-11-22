# 게시물 단위 Attributes 수정 완료
- 작성: codex, 2026-11-09 KST
- 상태: DONE
- 이전 파일: 05_claude_prompt.md

네 가지 수정 모두 PASS. 막대·분모·비중·후보 칩·상단 요약을 게시물 단위로 바꿨다. 같은 인스턴스에 AND를 적용한 뒤 게시물 중복을 제거하며, 게시물 안의 여러 값은 각각 1건·복수값으로 표시한다.

아이템 대상의 첫 패널은 primary Design Type이다(텍스트 막대·클릭 OR/다른 축 AND, 도식화 없음). 디자인 타입 대상으로 진입하면 이 패널을 숨긴다. 축 접힘은 필터 전 대상 통계를 캐시해 판단하고 선택 축은 항상 보인다. 대상 칩은 후보 줄에서 한 번만 강조하고 ×로 해제한다. 신발 문구는 삭제했다.

| 숫자 검증(게시물) | 직접 계산 | 화면 | 결과 |
|---|---:|---:|---|
| Jeans / Relaxed Fit | 685/778 = 88.0% | 동일 | PASS |
| Cross Bag·@kkyeongeun_ / Crossbody | 22/24 = 91.7% | 동일 | PASS |
| Jeans·2026-09-14 주차 / Relaxed Fit | 50/59 = 84.7% | 동일 | PASS |

| 클릭 검증 | 상단 일치 | resultCount | 실제 카드(전체 펼침) |
|---|---:|---:|---:|
| Jeans / Relaxed Fit | 685 | 685 | 685 |
| Jeans / Relaxed Fit AND Blue | 300 | 300 | 300 |
| Jeans / (Relaxed Fit OR Slim Fit) AND Blue | 343 | 343 | 343 |

사용자 사례 JP + Relaxed Fit·Oversized·Smooth Leather·Hip length·Black: **상단 5 = resultCount 5 = 카드 5**, 선택 축 5개 모두 펼쳐져 있고 대상 칩은 1개다. 여기에 Blouson Jacket을 추가 클릭하면 세 건수가 모두 2로 일치했다. [사용자 사례 캡처](captures/05-jp-five-conditions-1440.png)를 직접 확인했다.

테스트 17개(Node 13·HTML 갱신 3·Chromium 통합 1), 공개 빌드 validator·HTML 구문 검사 PASS. 기존 3개 탭·도식화·모달·URL·모바일 회귀 PASS. 속성 조작 렌더 17.2~78.6ms.

변경 파일: `assets/attribute_breakdown.js`, `trend_dashboard.html`, 관련 Node·브라우저 테스트. 검증용 JSON 12개는 이전과 바이트 동일, 공개 필드 추가 0. 미리보기 `outputs/attribute_breakdown_preview/pages_release/` 갱신 및 **http://127.0.0.1:8765/** 응답 바이트 일치 확인. 기존 캡처는 보존했다.

이 단계의 별도 릴리스·커밋·push 없음. 05 지시에 따라 이어서 `handoff/2026-11-09_round/01_claude_prompt.md`의 시작 전 점검 후 11/9 라운드를 진행한다. 라운드 진행은 그 폴더의 `02_codex_report.md`에 기록한다.
