# Attributes 탭 구현·검증 완료
- 작성: codex, 2026-11-09 15:17 KST
- 상태: DONE
- 이전 파일: 01_claude_prompt.md (기존 탭 유지 수정본)

Design type·Structure·Surface를 유지하고 네 번째 Attributes 탭을 추가했다. 디자인 카드의 “속성 보기”로 진입하며, 사이드바 아이템 → 디자인 타입 → 핵심 상위 8개/기본 1위 순으로 대상을 정한다. 대상 해제, 축별 비중·건수, 상위 6개와 펼치는 기타, 선택 칩·개별/전체 해제, URL 해시 복원을 구현했다.

같은 이미지·같은 reporting key·같은 primary 디자인의 신발 짝은 1건으로 묶는다. 유효한 값이 있는 인스턴스만 축 분모에 넣고 복수값을 표시한다. 같은 축 OR·다른 축 AND는 같은 아이템 인스턴스에 적용한다. 축 분포는 해당 축의 선택만 제외하고 다른 축 조건을 적용한다. 게시물 묶음·첫 일치 이미지·모달 시작 이미지·결과 건수를 유지한다.

## 바꾼 파일

- `trend_dashboard.html`: 탭·진입점·패널·칩·URL·기존 콘텐츠 필터 연결, 반응형 CSS. 모바일 Attributes에서만 기존 긴 필터바의 고정을 풀어 본문 가림을 줄였다.
- `assets/attribute_breakdown.js`: 브라우저용 인스턴스 인덱스·신발 짝 묶기·교차 집계 모듈. 운영 helper가 아닌 UI 소스이며 HTML에 인라인되어 추가 네트워크 요청이 없다.
- `update_trend_dashboard.py`: 로컬 갱신 때 UI 모듈을 인라인 갱신한다. 생산 데이터 생성·라벨 계산은 변경하지 않았다.
- `tests/test_dashboard_attributes.mjs`: 집계·분모·복수값·같은 인스턴스 교집합·우선순위·신규 축 등 8개 테스트.
- `tests/test_dashboard_attribute_embedding.py`: 모듈 갱신·중복 방지·데이터 보존 3개 테스트.
- `tests/test_dashboard_attributes_browser.py`: 공개 빌드 데이터를 별도로 직접 계산해 브라우저 수치·클릭·모달·URL·기존 탭·모바일을 비교하는 통합 테스트.

## 숫자 검증

검증용 공개 빌드 50계정·3,941게시물·40,121이미지에서 비교했다. 아래 표본뿐 아니라 각 표본의 모든 축·모든 값의 건수와 분모, 표시 비중을 비교해 PASS했다. 비중은 소수 첫째 자리다.

| 표본 | 대상 인스턴스 | 값 | 데이터 직접 계산 | 화면 | 결과 |
|---|---:|---|---:|---:|---|
| Jeans 전체 | 4,937 | Fit / Relaxed Fit | 2,682 / 3,081 = 87.0% | 2,682 / 3,081 = 87.0% | PASS |
| Cross Bag / @kkyeongeun_ | 80 | Carry / Crossbody | 68 / 75 = 90.7% | 68 / 75 = 90.7% | PASS |
| Jeans / 2026-09-14 주차 | 448 | Fit / Relaxed Fit | 219 / 262 = 83.6% | 219 / 262 = 83.6% | PASS |

| 클릭 조건(Jeans) | 데이터 직접 계산 게시물 | 화면 resultCount | 결과 |
|---|---:|---:|---|
| Relaxed Fit | 685 | 685 | PASS |
| Relaxed Fit AND Blue | 300 | 300 | PASS |
| (Relaxed Fit OR Slim Fit) AND Blue | 343 | 343 | PASS |

각 조건의 모든 축 분포 재계산도 일치했다. 표시된 카드의 대표 이미지가 실제 조건에 맞는 이미지인지, 모달이 그 이미지부터 시작하는지 확인했다. URL 재로드 복원, 기타 펼치기, 전체 해제도 PASS했다.

## 회귀·성능·validator

- 관련 테스트 **12개 PASS**: 모델 8 + HTML 갱신 3 + 실제 Chromium 통합 1.
- Design type·Structure·Surface 카드, 도식화 82px/불투명도 0.85, 카테고리 드로어, 인게이지먼트 정렬, 모달 PASS. 기존 신호 집계·근거 이미지·정렬·드로어·모달의 5개 함수 구간은 기존 공개본과 동일하다.
- `verify_fashion_design_outputs.py` PASS(errors=0), `validate_github_pages_release.py` PASS. 로컬·검증용 공개 HTML 구문 검사도 PASS.
- 최종 브라우저에서 Attributes 조작 후 렌더 **27.5~68.1ms**, 200ms 목표 충족. 최초 진입/재로드는 인덱스·기존 요약 계산 포함 **219.8ms**였고 이전 실행은 약 323ms까지 관측했다. 최초 진입 비용은 필터 변경 시간과 구별한다.
- 390px 폭에서 축 패널 1열, 가로 넘침 없음. 계산 예약 중 표시와 aria-busy를 적용했다.

## 데이터 크기·배포

추가 공개 데이터 필드 **0개**, UI 기능을 위한 JSON 증분 **0바이트**. 생산 Base·Detail·signals·온톨로지와 현재 `pages_release`는 변경하지 않았다(해시 일치·공개 저장소 clean). Meta 호출·S3 쓰기·Snowflake·커밋·push·라이브 배포 없음.

검증 전용 산출물은 `outputs/attribute_breakdown_preview/pages_release/`다. 현재 생산 데이터를 읽어 다시 만든 이 산출물의 JSON 합계는 **100,513,633바이트**, 기존 공개본은 **99,868,592바이트**로 차이는 **+645,041바이트**다. 이는 앞서 완료된 라벨 정리와 갱신 메타데이터를 다시 읽은 차이이며 새 속성 필드 추가가 아니다. 검증용 HTML은 **160,159바이트**(기존 공개 HTML 138,927 대비 +21,232). 검증 산출물을 현재 공개 폴더에 복사하지 않았다.

## 캡처

직접 확인한 캡처:

- [데스크톱 1440px](captures/desktop-1440.png)
- [모바일 390px](captures/mobile-390.png)
- [Relaxed Fit AND Blue 필터 결과·선택 칩](captures/filtered-results-1440.png)

결과 캡처 시 실제 콘텐츠 이미지 5개 로딩을 확인했다. 일부 카드는 캡처 순간 이미지 로딩 중이며 기존 지연 이미지 로딩 동작이다.

## 확인 사항·다음

문서에는 월별 파일을 지연 로딩한다고 적혀 있으나 실제 기존 로더는 모든 월 파일을 Promise.all로 읽은 후 화면을 시작한다. 로더를 변경하지 않고 데이터 준비 완료 후에 집계한다. 축과 값의 영문 표시는 기존 온톨로지 label을 그대로 사용했다. 추가 승인 필요한 설계 결정은 없다.

로컬 `trend_dashboard.html` 준비 완료. 별도 릴리스 없이 다음 사용자 승인 최신화 라운드에 함께 반영한다.
