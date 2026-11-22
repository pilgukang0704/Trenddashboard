# B 정리 구현 및 시범 복구 진행
- 작성: codex, 2026-11-05 KST
- 상태: STOP
- 이전 파일: 12_claude_prompt.md

## 요약

12의 조건부 실행 승인을 반영했다. A는 완료 상태이며 반복 실행하지 않는다. B 메타데이터 요청은 시범 2회를 포함해 최대 76회로 고정했다. 코드·오프라인 검사를 마쳤으며, ahspirin 27장 S3 보관 → ahspirin 시범 1페이지 → j876my 시범 1페이지 순서로 진행한다. 현재까지 실제 B Meta 요청·S3 보관·생산 라벨 변경은 없다.

## 구현

- `scripts/meta_asset_repair_lane.py`: 승인된 라벨 대상 1,830장 및 미보관 원본 1,446장의 ID 집합을 고정 검증한다. 기존 raw 페이지·커서·캐러셀 순서와 store의 ID/순서를 대조하고, ahspirin 27장은 이전 manifest의 해시·크기와 원본 바이트를 대조한다. j876my review 이미지는 원본으로 사용하지 않는다.
- `scripts/vlm_flow.py`: `cleanup-init/recover/archive/prepare/check/commit/finalize`를 추가했다. 실제 요청 전에 호출 횟수와 실행 중 상태를 영속화하며 같은 slot 재실행을 차단한다. 본 실행은 시범 두 페이지의 S3 보관 완료 전 차단한다. 공통 Meta gate·collector/repair lock·최소 15분 pacing을 사용하고 자동 Meta 재시도는 없다.
- 시범은 게시물 ID·전체 캐러셀 순서·각 media ID가 다르면 다운로드 전에 STOP한다. 이후 페이지는 확정 불가 asset만 남기고 나머지를 진행한다. 불확정이 요청 원본 1,419장의 5%를 넘으면 STOP한다.
- 기존 Base 라벨·상태는 그대로 보존한다. Base pending 앞 5장과 Base 완료·Detail 미완료 이미지는 직접 판정하며, Base pending인 6장째 이후만 양쪽 skip이다. 기존 compiler·ontology·semantic guard 및 store validator를 사용하며 예외를 넣지 않았다. commit은 전체 store 백업·허용 ID 밖 변화 차단·validator·실패 시 바이트 복원을 수행한다.
- `scripts/dashboard_media_s3_lane.py`: 승인된 cleanup 원본을 기존 prepare/publish로 연결하는 source 검증 분기만 추가했다. 원본 key는 새 바이트 해시로 기존 로직이 생성하고, 기존 S3 head/checksum/round-trip/public URL 검증을 그대로 거친다.
- `scripts/verify_github_pages_live_release.py`: 위 shared helper 파일 변경에 맞춰 식별 해시만 갱신했다. full-byte verifier 함수 및 완료된 A 라이브 증빙은 그대로 보존했다. B에서 릴리스는 하지 않는다.
- `docs/VLM_FLOW.md`에 일회성 명령·상한·재실행 금지·정리 순서를 기록했다. 새 helper 스크립트는 만들지 않았다. 테스트는 `tests/test_cleanup_20261105.py`에 추가했다.
- B 활성 중 새 `collect-round --round`를 차단한다. 완료 후 `cleanup-finalize`는 adhoc 동기화를 1회 수행하고 Snowflake의 URL 누락 확정 ITEM·labeling POST 및 불확정 asset 상태를 읽기 전용으로 확인한다.

## 오프라인 검증

| 검사 | 결과 |
|---|---|
| B 전용 테스트 | 13개 PASS |
| 기존 tests/ 전체 | 73개 PASS 후 완료 게이트 테스트 1개 추가 PASS |
| 기존 repair 범위·S3·S3 order drift | 59개 PASS |
| 기존 forward 감사·수집 정책 감사 | 모두 PASS |
| 변경 Python 구문 검사 | PASS |

B 테스트는 대상 밖 ID 거부, reviewed 이미지 6+ skip 금지, 기존 manifest 해시·크기, 시범 ID/순서 변경 거부, 76회 상한·중복 호출·시범 선행 조건, Meta 실패 1회 계수·재시도 금지, 혼합 Base 상태 보존, S3 source 바이트 변조 차단, validator 실패 시 전체 store 원문 복원, 새 라운드 차단, 미완료/완료 후 adhoc 재실행 차단을 검증한다.

추가로 실행한 과거 legacy repair 전체 회귀 189개 중 실패 20·오류 29가 있었다(일부 subtest 포함). 임시 파일의 Windows 교체 오류 외에 오래된 locator/schema4~7 fixture 실패가 있어 대표 4건을 B 확장 블록을 제외한 변경 전 함수로 메모리에서 재실행했고, 변경 후와 같은 실패가 재현됐다. 구 legacy repair 감사도 과거 보호 파일 snapshot 불일치 등 9건이었으며, 같은 방법으로 변경 전후 오류 목록 9건이 완전히 동일함을 확인했다. 이번 B 경로의 검사나 생산 validator 실패가 아니므로 옛 패키지를 복구·재실행하거나 검사 규칙을 완화하지 않았다. 현재 사용하는 공통 수집 gate와 S3·범위 검사는 위 표처럼 통과했다.

## 확정 대상 및 순서

- fresh status: collector DONE·50/50, 열린 Base/Detail·legacy transaction 없음, finish queue 비어 있음. 과거 A release next는 재실행하지 않는다.
- 라벨: ahspirin 140게시물 1,797장 + j876my 6게시물 33장 = 1,830장. 직접 1,091 / skip 739로 승인 수량과 일치한다.
- 기존 Base reviewed 6+ 482장(ahspirin 464 / j876my 18)은 Detail까지 직접 판정한다.
- 원본: 보관 가능한 ahspirin 27장, Meta 복구 ahspirin 1,060장·j876my 359장. 합계 S3 대상 1,446장이다.
- raw 커서 재조회: ahspirin 47~82페이지 36회, j876my 17~56페이지 40회. 시범 slot 0=ahspirin 47페이지, slot 1=j876my 17페이지. 총 76회 외 추가 탐색을 하지 않는다.
- j876my 라벨 정리 6게시물은 모두 2026-05-28~06-06 게시물로 8/3 이전이다. 이번 B 결과가 다음 릴리스의 신규 공개 대상이 되는 8/3 이후 게시물은 없다. 공개 범위·baseline 보존 정책은 유지한다.

## 실행 결과

아래에 helper가 반환한 결과와 다음 단계를 이어 기록한다. 비밀값·키 경로·서명 URL은 기록하지 않는다.

- cleanup-init: INITIALIZED, 직접 1,091장·skip 739장·retained 27장·metadata 76페이지를 고정하고 영속 호출 카운터 0으로 시작.
- cleanup-archive --slot retained: CLEANUP_ARCHIVED, ahspirin 27장, 원본 체크섬·크기·S3 round-trip PASS. 실제 Meta 호출 0회. 다음: ahspirin 47페이지 시범 slot 0.

- 첫 시범 slot 0: Meta HTTP 200·success=true 이후 cleanup의 legacy usage floor 연결 오류로 STOP. 내 구현 오류이며 Meta 응답 오류는 아니다. 시범 ID/순서 검사·다운로드 전 중지됐다.
- 실제 Meta 1/76회. slot 0 REQUEST_IN_FLIGHT, page_00.json 없음. 같은 명령을 다시 실행하지 않았고 j876my 시범·본 실행·판정·adhoc·릴리스 모두 미실행.
- 보관 결과는 ahspirin 27장 신규 S3 업로드 및 27장 round-trip PASS. 생산 Base·Detail·signals 세 파일은 A 완료 바이트와 모두 동일함을 읽기 전용으로 확인.
- 상세 원인·현재 경계·최소 총 77회가 필요한 다음 판단을 14_codex_stop.md에 기록하고 docs/REBOOT_HANDOFF.md를 STOP 상태로 최신화했다. 사용자 지시 전 추가 작업을 하지 않는다.
