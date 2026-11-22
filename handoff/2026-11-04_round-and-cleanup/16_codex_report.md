# 15 승인 반영 — 원문 우선 저장 및 시범 재개
- 작성: codex, 2026-11-05 KST
- 상태: STOP — 이후 포인터 17_codex_stop.md
- 이전 파일: 15_claude_prompt.md

## 수정·오프라인 검사 완료

cleanup 경로만 수정했다. 공통 Meta gate와 legacy `successful_usage_floor()` 자체는 수정하지 않았다. A 배포·round 동기화는 반복하지 않는다.

- HTTP 200 직후 가장 먼저 정확한 응답 본문 바이트를 `data/review/vlm/cleanup_20261105/slot_<slot>.response.json`에 원자적으로 저장한다. JSON 해석·usage 기록·ID/캐러셀 대조·다운로드보다 먼저 수행한다. raw 본문은 handoff나 채팅에 옮기지 않는다.
- 원문이 존재하면 Meta 재호출·카운터 증가·credential 로딩 없이 로컬 원문에서 이어 간다. 응답 해시 변조를 차단하고, 이미지별 검증 결과를 중간 저장해 완료된 다운로드도 재사용한다. 완료 결과가 있으면 바이트를 재검증하고 재호출하지 않는다.
- usage는 현재 정상 수집의 `meta_api_safety_state.json`에서 읽고, 공통 gate 및 최소 15분 간격을 유지한다. 오래된 응답 재처리가 더 최근 safety 기록을 되돌리지 않도록 했다.
- `cleanup-consume-slot0`는 최초 HTTP 200·시각·계정·페이지·카운터 1·결과/원문 부재를 모두 대조한 뒤에만 slot 0을 `CONSUMED_NO_BODY`로 바꾼다. 전환 전 상태를 보존하고 카운터는 1로 유지한다. 대체 시범은 별도 slot `0r`로 한 번만 허용한다.
- 고정된 대상 plan·76페이지·원본 ID 집합은 그대로 둔다. 15 승인에 따른 총 호출 상한 77회는 state에 별도 기록한다. 78회째는 차단한다. 본 실행은 `0r`·`1` 두 시범의 S3 보관 완료 전 차단한다.
- 기존 S3 source 연결과 완료 확인도 `0r`를 지원한다. 공개 릴리스는 하지 않으며 최종 adhoc 1회 원칙은 유지한다.

| 오프라인 검사 | 결과 |
|---|---|
| B 전용 기존·추가 테스트 | 22개 PASS |
| tests/ 전체 | 83개 PASS |
| 기존 repair 범위·S3·S3 order drift | 59개 PASS |
| 변경 Python 구문 | PASS |

새 테스트는 HTTP 200 → 정확한 원문 저장 → 현재 usage → ID/순서 → 모의 원본 다운로드·검증 → S3 source 검증 전체 경로를 확인한다. 원문·usage·ID 대조·이미지 검증·다운로드 중간 저장·완료 결과 뒤 각각 실패시킨 후 재실행해도 Meta 호출과 카운터가 늘지 않는다. 원문이 있으면 상한 소진 상태에서도 로컬 재개만 가능하다. 증빙이 다른 소비 전환·원문 변조·15분 미경과·78회째 호출은 거부한다. `0r` 전체 경로에서도 소비된 1회가 그대로 보존된다.

13의 legacy 회귀·감사 실패는 15에서 기존 상태로 인정한 그대로 두었다. 이번에 해당 검사나 과거 패키지를 수정하지 않았다.

## 재개 전 상태

- fresh status: collector alive=false, finish queue 비어 있음, 열린 Base/Detail/legacy transaction 없음.
- 이전 ahspirin 27장 S3 보관은 PASS 상태를 유지한다. 재업로드하지 않는다.
- 실제 B Meta 호출은 아직 이전의 1회다. 코드·오프라인 결과를 이 파일에 먼저 기록했으며 다음에 증빙 전환 → ahspirin 47페이지 `0r` → j876my 17페이지 `1` 순서로 재개한다.

## 실행 결과

실제 helper 결과의 경로·건수와 다음 단계를 아래에 기록한다. raw 본문·서명 URL·비밀값은 기록하지 않는다.

- cleanup-consume-slot0: 증빙 대조 PASS, slot 0 CONSUMED_NO_BODY. 전환 시각·근거·이전 state 보존, requests=1 유지, metadata_limit=77. 다음: 0r 재시범.

- ahspirin 재시범 slot 0r: DOWNLOADED 36장, uncertain=0, 기존 게시물 ID·전체 캐러셀 순서·media ID 일치. 응답 원문은 cleanup/slot_0r.response.json에 먼저 보존됐으며 handoff로 복사하지 않았다.
- cleanup-archive --slot 0r: 36장 S3 보관, 체크섬·크기·round-trip PASS. 총 Meta 2/77회(소비 1회 포함). 기존 27장과 합쳐 B 보관 63장. 다음: j876my 17페이지 시범 slot 1.

- slot 1은 WAIT_GATE(다음 허용 2026-11-04T22:26:59.679219+00:00), Meta 요청 없음·총 requests=2 유지. 허용 시각 후 같은 명령을 1회 실행한다.
- 대기 중 패션 Base reviewed를 보존한 채 실제 Detail compiler와 store validator까지 거치는 오프라인 통합 테스트를 추가했다. 테스트 fixture에 실제 ontology ID를 넣어 검증했으며 B 전용 총 23개 PASS다. 생산 판정·Meta 추가 호출은 없다.
- docs/REBOOT_HANDOFF.md를 15 승인·시범 0r 성공·slot 1 pacing 대기 포인터로 최신화했다.

- j876my 17페이지 slot 1: pacing 허용 후 1회 실행, 원문 보존·기존 게시물 ID·전체 캐러셀 순서·media ID 일치, 10장 다운로드, uncertain=0. cleanup-archive --slot 1의 체크섬·크기·S3 round-trip PASS.
- 두 시범 조건 모두 통과. 실제 Meta 3/77회, B S3 검증 완료 73장(27+36+10). 본 실행 slots 2~75와 확보 원본의 게시물별 판정을 진행한다. 공개 릴리스는 하지 않는다.
- 전체 tests/ 최신 84개 PASS.

- ahspirin cleanup_18042274922758846: 16장(직접 5 / skip 11) 원본 직접 확인·게시물별 저장. cleanup-check PASS, cleanup-commit CLEANUP_COMMITTED 및 생산 validator 통과. 다음 cleanup-prepare.

- ahspirin cleanup_18085145594030293: 20장(직접 5 / skip 15), 원본 직접 확인·저장, cleanup-check PASS 및 CLEANUP_COMMITTED. 생산 validator 통과. B 누적 판정 36장(직접 10 / skip 26).
- cleanup-commit도 기존 자동 store-copy prune 경로에 연결했다. 새 삭제 규칙 없이 기존 terminal/최근 10개 보존 규칙을 재사용하며, 이 커밋 뒤 기존 helper가 오래된 store 사본 6개(0.7GB)를 정리했다. 열린 패키지·원본·증빙은 보존한다.

- ahspirin cleanup_18333390733219730: 7장(직접 5 / skip 2), cleanup-check PASS·CLEANUP_COMMITTED. B 누적 3개 게시물 43장(직접 15 / skip 28).

- 본 실행 slot 2(ahspirin 48페이지): 원문·게시물/캐러셀/media ID 대조 PASS, 40장 복구·S3 round-trip PASS, uncertain 0. Meta 4/77회, B S3 누적 113장. 다음 slot 3은 pacing 허용 후 실행.
- ahspirin cleanup_18138790792503754: 20장(직접 5 / skip 15). JSON 검사에서 어깨에 걸친 미착용 가디건을 지적해 제외 후 재검사 PASS·CLEANUP_COMMITTED. B 누적 4개 게시물 63장(직접 20 / skip 43).

- ahspirin cleanup_17976368697006952: 20장(직접 5 / skip 15), 가려진 앞목선 사유 보완 후 cleanup-check PASS·CLEANUP_COMMITTED. B 누적 5개 게시물 83장(직접 25 / skip 58).

- ahspirin cleanup_18094006027876798: 20장(직접 5 / skip 15), sweatpants의 canonical PT 분류로 수정 후 cleanup-check PASS·CLEANUP_COMMITTED. B 누적 6개 게시물 103장(직접 30 / skip 73). 미저장 판정 없음. REBOOT_HANDOFF 포인터를 두 시범 통과·slot 2 보관 완료·slot 3 대기로 갱신.

- slot 3(ahspirin 49페이지) 40장 복구·S3 round-trip PASS. Meta 5/77회, B S3 누적 153장, uncertain 0.
- 다음 기존 Base reviewed 패키지 12장 판정 저장 후 정규 경로 충돌이 발생했다. JSON 수정·재검사 뒤 기존 Base 보존 helper 검사에서 STOP. 상세·제안·재개 포인터는 17_codex_stop.md를 따른다. 이후 Meta·S3·커밋·동기화 없음.
