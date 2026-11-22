# 공개 Base 우선순위 수정·전수 대조 완료 / push 승인 대기
- 작성: codex, 2026-11-10 06:52 KST
- 상태: APPROVAL_NEEDED
- 이전 파일: 06_claude_prompt.md

공개 자산 **40,704장 전체의 운영 Base·Detail 불일치가 각각 0건**이다. 수정·재빌드·검증을 완료했으며 **commit/push·11/09 live verify·Snowflake는 실행하지 않았다.** 수집·라벨링도 다시 실행하지 않았다.

## 수정과 검증

- `update_trend_dashboard.py`: 운영 Base 자산이 없거나 `pending_vlm`일 때만 과거 overlay를 적용한다. reviewed·labeled·reviewed_no_fashion·skipped_carousel_limit은 운영 Base를 사용한다. `nofashion` 별칭의 canonical 상태 전환을 유지했다.
- `scripts/scoped_base_integrity_correction.py`: 보정 후 candidate Base로 실제 대시보드 재구성을 확인한다. 추가로 대상 Base가 없는 경우에도 replay projection만으로 동일 candidate가 재구성되는지 검사한다. overlay 변경 범위 검사와 상태·품목·parent/mid 비교를 모두 유지했다.
- 회귀 테스트: 새 우선순위 5개, integrity 12개 PASS. 잘못된 projection이 candidate를 재구성하지 못하면 거부하는 테스트를 추가했다. 기존 integrity 테스트의 누락된 현재 API 인자 2곳과 이미지 media_type fixture를 보완했다.
- UI 기존 19개(Node 14·HTML 모듈 3·Chromium 2)도 PASS. **총 36개 PASS**, 공개 validator PASS. 다른 helper·validator·스토어·overlay를 수정하지 않았다.
- 운영 Base·Detail·signals 3개와 과거 overlay 1,522개 파일은 작업 전후 해시 동일하다.

| 전수 대조 | 검사 범위 | 불일치 |
|---|---:|---:|
| Base | 3,993게시물 / 40,704자산 | **0** |
| Detail | 40,704자산 / 154,848인스턴스 | **0** |

Base는 item_labels·parent_categories·mid_categories의 집합과 classification_status를 비교했다. Detail은 05와 동일하게 정상 reporting_item_key 계산을 적용한 뒤 공개 인스턴스 필드 전체와 design_status를 비교했다. b1 145·b2 166·b3 44 = **355장 모두 공개본에 존재하고 위 대조를 통과**했다.

## 현재 live 대비 공개 diff

현재 live의 release_report·index·데이터 JSON 12개를 HTTP로 읽었다. index와 JSON의 SHA·크기가 live report와 일치하고, live report는 `pages_release` HEAD의 기존 릴리스와 바이트 동일하다. 이는 비교를 위한 읽기 전용 확인이며, 이번 라운드의 배포 후 live verify 증빙을 만들지 않았다.

| 항목 | 현재 live | 공개 후보 | 증감 |
|---|---:|---:|---:|
| 계정 | 50 | 50 | 0 |
| 게시물 | 3,941 | 3,993 | +52 |
| 자산 | 40,121 | 40,704 | +583 |

기존 공개 자산 삭제 **0장**, 게시물·자산 감소 없음. 1% 감소 중지 조건에 해당하지 않는다. 공개 파일은 index.html·release_report.json 수정과 core 1개·월별 11개 JSON의 교체다.

기존 live 자산 중 **Base 변경 2,814장**:

| 구분 | 변경 자산 |
|---|---:|
| 빈 디자인 고정 범위 | **473** |
| 그 밖의 범위 | **2,341** |
| 합계 | **2,814** |

빈 디자인 범위는 파일럿·b1·b2·b3의 고정 650장(보류 포함)과의 교집합이다. 각각 **158 / 132 / 144 / 39장**이 live와 다르다. 범위에 포함됐다는 이유로 보류 이미지를 다시 판정하지 않았다. 06의 441장은 과거 overlay와 운영 Base 사이 비교이고, 여기의 473장은 **실제 live와 새 공개 후보 사이 비교**여서 기준이 다르다.

주요 키 변화 상위 10개는 아래와 같다. 여러 품목 중 삭제·추가된 키의 집합을 센 것이며, 빈칸은 해당 방향의 변화가 없다는 뜻이다.

| 삭제 키 | 추가 키 | 자산 |
|---|---|---:|
| TK | TO | 2,162 |
| TK | — | 74 |
| TO | TS | 23 |
| ETC BAG | HOBO BAG | 16 |
| — | JEWELLERY | 12 |
| — | ETC ACC | 10 |
| UNSTRUCTURED BALLCAP | STRUCTURED BALLCAP | 10 |
| BOSTON BAG | TOTE BAG | 10 |
| DRESS SHOES | WINTER SHOES | 10 |
| SNEAKERS | RUNNER | 7 |

## Attributes UI 포함·수치 재검증

완료된 UI를 그대로 포함했다. 속성 영역은 콘텐츠 필터 요약에 있고, 기존 Design Type·Structure·Surface **3개 신호 탭을 유지**한다. UI 구현 변경은 없다. 브라우저 테스트는 기존 테스트 파일을 변경하지 않고 대상 경로만 이번 `pages_release`로 지정했다.

| 새 공개 데이터의 화면 = 독립 계산 | 결과 |
|---|---:|
| Jeans / Relaxed Fit | 694/790 · 87.8% |
| Cross Bag·@kkyeongeun_ / Crossbody | 22/24 · 91.7% |
| Jeans·2026-09-14 주차 / Relaxed Fit | 50/59 · 84.7% |
| Relaxed Fit 콘텐츠 | 694 |
| Relaxed Fit AND Blue 콘텐츠 | 309 |
| (Relaxed Fit OR Slim Fit) AND Blue 콘텐츠 | 355 |

모바일 Categories 하단 버튼·모달 숨김·드로어·768/1440px 기존 탭·가로 넘침 검사 PASS. 도식화는 기존 S3 catalog 참조와 **82px / opacity 0.85 / multiply**를 유지하며 공개 디렉터리의 PNG는 0개다. 옛 411개 파일을 재생성하지 않았다.

직접 확인한 [1440px 속성 화면](captures/round06-attributes-summary-1440.png), [390px Categories 화면](captures/round06-category-mobile-attributes-390.png). 나머지 재검증 캡처도 `captures/round06-*`에 보존했다.

## 승인 요청과 다음 단계

06의 **“보고한 뒤 승인을 기다린다. push하지 않는다.”** 지시에 따라 여기서 승인 대기한다.

승인 대상은 위 Base 수정·Attributes UI·355장 재판정·11/09 신규 수집분을 포함하는 **11/09 라운드 1회 공개**다. 승인 후 다음 순서로 진행한다.

1. `최신화 라운드 2026-11-09 반영 (전 계정)`으로 commit/push.
2. live verify: `--output data\review\vlm\refresh_20261109_live.json`.
3. PASS 후 `sync_trend_snowflake.py --kind round --round 2026-11-09` 1회.

fresh status는 수집 DONE·50/50, 열린 Base·Detail·legacy transaction 없음, finish queue 비어 있음이었다. next는 11/09 전 계정 1회 release이며, 현재는 **이 보고에 대한 사용자 승인**을 기다린다.
