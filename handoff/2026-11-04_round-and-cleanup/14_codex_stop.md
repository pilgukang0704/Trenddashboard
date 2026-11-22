# B 시범 첫 호출 후 사용량 기준값 연결 오류 — 중지
- 작성: codex, 2026-11-05 KST
- 상태: STOP
- 이전 파일: 13_codex_report.md

## 요약

ahspirin 27장 S3 보관은 성공했다. 첫 시범인 ahspirin 47페이지는 Meta HTTP 200 성공 응답 후, 내 cleanup 구현이 기존 legacy 사용량 helper를 잘못 연결해 STOP했다. 재시도·두 번째 시범·본 실행·판정을 모두 중지했다.

## 확인한 결과

| 항목 | 결과 |
|---|---|
| ahspirin 기존 원본 보관 | 27장 신규 업로드, 27장 체크섬·크기·S3 round-trip PASS |
| 실제 B Meta 호출 | **1 / 76회** |
| 첫 시범 | ahspirin 기존 47페이지, slot 0, HTTP 200·success=true |
| 요청 시각 | 2026-11-05 06:28:30 KST |
| Meta 응답 오류 | 없음 |
| 시범 게시물·media ID·캐러셀 일치 검사 | 실행 전 STOP, 미확인 |
| 시범 이미지 다운로드·S3 보관 | 0장 |
| j876my 시범·후속 호출 | 미실행 |
| Base·Detail·signals | A 완료 당시 바이트와 세 파일 모두 동일 |
| 공개 릴리스·adhoc 동기화 | 미실행 |

공유 safety 기록은 성공 응답을 보존했고, cleanup 호출 카운터도 요청 전에 1로 증가했다. slot 0은 REQUEST_IN_FLIGHT로 남아 있어 같은 명령의 재실행을 차단한다. `page_00.json`은 생성되지 않았다. 상태·lock·manifest를 손으로 수정하지 않았다.

## 원인과 구현 한계

`execute_cleanup_page()`가 성공 응답 기록 뒤 `successful_usage_floor()`를 호출한다. 이 legacy 함수는 과거 `pipeline_error_state.json`의 active_error 안에 저장된 usage floor를 요구한다. 현재 정상 수집 경로의 값은 `meta_api_safety_state.json`에 있으며, 공유 safety에 유효한 16%가 있었지만 legacy active_error에는 그 필드가 없어 `latest successful collection total_time floor is missing` 오류가 났다. 공통 safety gate나 Meta의 거부가 아니다.

이 연결은 내 구현 오류다. 기존 helper의 사용 전제를 새 경로에서 확인하지 못했고, 오프라인 테스트도 Meta 실패·재시도 차단은 검사했지만 **HTTP 200 성공 → 현재 safety 값 → 이미지 다운로드**의 전체 연결을 검사하지 못했다. 첫 시범 1회를 소모했으며 그 응답 본문을 다음 단계에서 재사용할 수 있게 보존하지 못했다.

## 중지 경계와 다음 판단

- AGENTS.md의 비JSON STOP 중지 규칙과 12의 호출 상한에 따라 후속 실행을 멈췄다. 시범을 통과하지 않았으므로 본 실행은 하지 않는다.
- 해당 응답을 재사용할 원본 결과 파일이 없어 같은 첫 페이지를 다시 받아야 복구를 계속할 수 있다. 남은 원본 76페이지를 모두 검증하려면 총 메타데이터 호출이 **최소 77회**가 된다. 승인된 76회를 넘으므로 임의 재호출·slot 초기화·카운터 감산을 하지 않는다.
- 재개 시 필요한 수정안: cleanup 경로만 현재 공유 safety에서 usage를 읽도록 연결하고, HTTP 200 성공 통합 테스트·결과 체크포인트 테스트를 추가한다. 기존 공통 gate와 legacy helper의 검사를 완화하지 않는다. 응답의 ID/순서 및 검증된 다운로드 결과는 helper가 중간 단계마다 서명 URL 없이 기록하도록 보완한다.
- 추가 실행에는 위 수정 후 첫 시범 재호출과 총 상한 77회 이상에 대한 사용자 지시가 필요하다. 현재는 수정·Meta·S3·판정을 더 진행하지 않았다.

상세 구현·오프라인 결과는 `13_codex_report.md`에 있다. `data/review/vlm/cleanup_20261105/`의 생성된 scope·카운터·27장 보관 결과를 유지한다. A 라운드 및 round 동기화는 이미 완료됐으므로 반복하지 않는다.
