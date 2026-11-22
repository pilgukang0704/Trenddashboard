# 11/09 수집·라벨 완료 / 공개 Base 대조 실패로 릴리스 STOP
- 작성: codex, 2026-11-09 KST
- 상태: STOP
- 이전 파일: 04_claude_prompt.md
- 패키지별 진행: 02_codex_report.md

50/50계정 수집 DONE, 신규 34페이지 Base·Detail 마무리 완료. fresh status에서 열린 Base·Detail·legacy transaction 없음, finish queue 비어 있음. next: `refresh round 2026-11-09 collected (50/50): release once for the whole round if not yet published`.

11/08 live 증빙 정위치 바이트 복사·SHA-256 일치, Release 출력 경로 명시, 가드 진단 메시지 보강(판정 로직 불변), 회귀 테스트 1개 추가와 관련 9개 PASS는 완료했다. 가드 재거부 없이 11/09 collect-round를 1회 시작하여 끝냈다.

## 실제 중단 사유

요청된 **b1~b3 355장 공개본/생산 값 대조에서 Base 274장 불일치**. 정렬 순서는 무시하고 parent_categories·mid_categories·item_labels 집합과 classification_status를 비교했다. Detail은 대시보드의 정상 reporting_item_key 계산을 적용한 공개 필드 전체를 비교했으며 355장 모두 일치한다.

| 범위 | 재판정 이미지 | Base 불일치 | Detail 불일치 |
|---|---:|---:|---:|
| b1 | 145 | 125 | 0 |
| b2 | 166 | 131 | 0 |
| b3 | 44 | 18 | 0 |
| 합계 | 355 | 274 | 0 |

예: ahspirin / 18126417701494225의 생산 Base는 KC·TS·ETC CAP·JEWELLERY, 공개본은 KC·TS·ETC CAP으로 JEWELLERY가 빠진다. b1에는 생산에서 삭제한 품목이 공개본에 다시 나타나는 경우도 있다.

원인 경로를 읽기 전용으로 확인했다. `update_trend_dashboard.py`의 `ensure_asset_classifications`는 생산 `instagram_asset_labels.json`을 읽은 뒤 `codex_visual_labels.json`의 과거 direct_review를 `previous = {**previous, **direct_review}`로 덮어쓴다. `--dashboard-only`도 이 함수를 사용한다. 공개 builder는 이 대시보드의 품목 값을 그대로 사용한다. 재판정 생산 Base와 과거 overlay 사이 우선순위가 달라 공개 Base만 뒤처진다.

일반 공개 validator는 이 불일치를 검사하지 않아 PASS했지만, 사용자 요청의 355장 일치 조건은 FAIL이다. AGENTS의 release validation failure 중단 규칙에 따라 **push 전에 멈췄다**. validator 완화, baseline 재고정, 생산/overlay 직접 편집, 빌드 우회는 하지 않았다. 원래 허용된 가드 메시지 수정 이외의 helper 수정도 하지 않았다.

## 생성·검증된 로컬 결과 (미공개)

- 대시보드 갱신 및 공개 빌드 완료, 일반 공개 validator PASS.
- 공개 범위: 계정 50→50(0), 게시물 3,941→3,993(+52), 자산 40,121→40,704(+583). 감소 없음.
- 변경 파일: index.html, release_report.json, core JSON 1개·월별 JSON 11개 교체. git commit/push 없음.
- 완성된 Attributes UI 포함: UI 모듈과 contentFilterSummary 있음, 기존 신호 탭 3개 유지. 최신 UI는 네 번째 탭 대신 콘텐츠 속성 영역을 사용한다. UI 구현을 반복하지 않았다.
- 새 공개 데이터로 기존 테스트를 재실행: Node 14·HTML 모듈 3·Chromium 통합 2 = 19개 PASS. 브라우저 테스트는 소스 파일을 바꾸지 않고 입력 경로만 현재 pages_release로 지정했다.

| 새 공개 데이터 재검증 | 화면 = 독립 계산 |
|---|---:|
| Jeans / Relaxed Fit | 694/790 · 87.8% |
| Cross Bag·@kkyeongeun_ / Crossbody | 22/24 · 91.7% |
| Jeans·2026-09-14 / Relaxed Fit | 50/59 · 84.7% |
| Relaxed Fit 콘텐츠 | 694 |
| Relaxed Fit AND Blue 콘텐츠 | 309 |
| (Relaxed Fit OR Slim Fit) AND Blue 콘텐츠 | 355 |

모바일 Categories 버튼·모달 숨김·드로어·768/1440px 기존 탭·가로 넘침 검사 PASS. 도식화 82px·opacity 0.85 검증 PASS, 공개 PNG 파일 0개(옛 411개 재생성 없음). 캡처는 이 폴더 captures/round-20261109-*에 있다. 위 수치는 Base 수정 전의 미공개 빌드 결과이므로 최종 승인된 수정 뒤 다시 계산해야 한다.

## 다음 작업

생산의 최종 Base가 과거 direct-review overlay로 덮이지 않도록 생성 경로를 일반적으로 수정하고 회귀 검증해야 한다. 그 뒤 355장 Base·Detail 대조, 공개 validator·UI 6건을 다시 확인하고 push 전 diff 보고 → 승인된 11/09 라운드 1회 공개 → 지정 경로 live verify → Snowflake 1회 동기화를 이어가야 한다.

**live verify와 Snowflake는 실행하지 않았다.** 현재 공개 사이트는 이전 릴리스 그대로다. 수집·라벨링은 완료되어 재실행할 필요가 없다.
