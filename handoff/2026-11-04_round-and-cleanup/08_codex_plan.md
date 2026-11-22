# 추가 승인 요청 — DNS 공통 게이트 및 관측/파생 신호 일관성

- 상태: APPROVAL_NEEDED
- 이전 파일: 07_codex_stop.md
- 근거: 03/05의 기타 STOP·validator 중지 조건. 현재 두 오류는 판정 JSON으로 해결할 수 없어 중지했다.

## 1. 검증된 DNS_NOT_SENT를 공통 게이트가 인식

- 변경 범위: `scripts/meta_forward_latest_lane.py`, `update_trend_dashboard.py`의 공통 safety gate 및 관련 테스트/감사.
- 해결 기록의 요청 ID, 백업된 원증빙, 현재 last_attempt/last_outcome, report hash와 unknown 비활성화를 다시 결합해서 검사한다. 검증된 미전송 DNS 결과만 원시 usage 미관측을 새 UNKNOWN으로 취급하지 않도록 한다.
- 사용량 수치를 만들어 넣지 않는다. 마지막 실제 성공 사용량과 기존 pacing은 보존한다. HTTP/타임아웃/리셋 및 근거 없는 request_sent=false는 계속 거부한다.
- 테스트: 실제 recovery 형식의 원시 usage null + 증빙이면 통과; 해결 기록 변조·해시 불일치·후속 요청·HTTP/다른 오류는 거부. 기존 공통 usage/pacing 테스트와 두 감사도 통과시킨다.

## 2. known 관측 갱신과 파생 signals를 일관되게 반영

- 변경 범위: `scripts/meta_forward_latest_lane.py`의 CSV 반응 갱신 경로와 기존 signals 생성/검증 helper 연결 및 테스트. 필요할 경우 기존 transaction helper를 재사용한다.
- 기존 공유 mutation lock 아래에서 CSV의 known 반응 갱신과 signals 재생성을 함께 검증·반영한다. Base/Detail 라벨과 캐러셀, 신규 admission은 변경하지 않는다.
- signals는 기존 `fashion_design_pipeline.build_signals`/`validate_signals`를 사용한다. candidate의 signals 동일성 검사는 유지한다.
- CSV/signals 변경 전 백업을 만들고 실패 시 복구한다. 이미 실제로 관측한 추가 전용 JSONL 이력은 지우거나 덮어쓰지 않는다.
- 현재 어긋난 signals도 검증된 기존 helper로 한 번 재생성한다. 새 Meta 요청은 필요 없다.
- 테스트: known 반응 갱신 후 동일한 원천으로 만든 Base candidate가 PASS; CSV/signals 반영 중 실패 시 복구; 신규 게시물·라벨·ID·캐러셀 구성 보존; 로컬 관측은 중복 없이 남고 재백필로 이력 복원.

## 재개 순서

수집기가 STOP한 상태에서 위 변경·테스트 → 현재 signals 검증·복구 → 저장된 2pplee 판정으로 base-check PASS → finish-queue --resume → collect-round 재개. 이후 03의 A 라운드·릴리스·live verify·round sync를 완료하고 B를 진행한다.

B는 기존 조건부 승인대로 유지한다. validator 예외는 추가하지 않는다.
