# A — 2026-11-04 최신화 라운드 진행 보고

- 상태: IN_PROGRESS
- 승인 원본: 03_claude_prompt.md
- B는 A 완료 후 진행하며 아직 코드·패키지·Meta·S3 정리를 실행하지 않음.

## 승인된 개발 변경

- `scripts/vlm_flow.py`: 직전 collector 종료 후의 배포 커밋, READY report와 계정 목록, 해당 커밋·report·index에 결합된 기존 LIVE_BYTES_PASS를 대조한다. 메시지 날짜는 비교하지 않는다. Git 이력은 변경하지 않았다.
- `scripts/meta_forward_latest_lane.py`: 추가 Meta 요청 없이 기존 응답의 known 게시물 반응·관측시각만 갱신한다. 신규 admission과 기존 게시물의 ID·게시시각·캡션·캐러셀·라벨은 유지한다. 이전 원관측과 새 관측은 `data/processed/instagram_post_metric_observations.jsonl`에 게시물·관측시각 키로 중복 없이 추가한다. 같은 키의 값이 다르면 거부한다.
- `scripts/sync_trend_snowflake.py`: CSV 원관측과 추가 전용 관측 파일을 합쳐 전체 METRICS_HISTORY를 시간순 복원한다. 재백필로 복구할 수 있고 같은 관측을 중복시키지 않는다. 관측 파일도 읽기 일관성 검사에 포함한다. 적재 트랜잭션에서 관측 2건 이상 게시물 수를 원천과 대조해 보고한다.
- 스키마·설계 문서: 재관측 범위는 라운드 응답에 다시 나온 게시물(주로 최근 게시물)이라는 주석을 반영했다.

## 검증

- 신규 round/metric 테스트 8개 PASS.
- Snowflake 테스트 27개 PASS(문서 DDL 일치, 로컬 이력 복원·중복 제거, 적재 트랜잭션 포함).
- 기존 forward lane 테스트 7개 PASS.
- 실제 직전 2026-11-01 라운드에 대한 증빙 검사 PASS. 사용자 지정 11/05 메시지의 배포를 인정한다.

## 실행 결과

- `collect-round --round 2026-11-04`: STARTED, 50계정 대상. 현재 collector가 수집하며 `wait`로 다음 판정 작업을 기다리는 중이다.
- 첫 계정 응답 확인: known 게시물 5개, 이전·신규 관측 10건, 중복 키 0건. 이는 로컬 관측 파일 확인 결과이며 Snowflake round 적재 결과는 아직 아니다.
- push 전 diff 요약, live verify, round 동기화 및 Snowflake에서 2회 이상 관측 게시물 수는 완료 시 기록한다.
