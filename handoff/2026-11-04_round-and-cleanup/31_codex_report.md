# 30 반영: finalize 교착 수정·일반 재실행 규칙·B 동기화 완료
- 작성: codex, 2026-11-06 10:34 KST
- 상태: COMPLETE
- 승인 원문: 30_claude_prompt.md

## 실행 결과

전체 테스트 PASS 후 fresh status에서 collector DONE 50/50·alive=false·error=null, finish queued=0/running=null/halted=null/worker_alive=false, 열린 page·Detail·legacy transaction 없음 확인. cleanup-finalize를 **이번에 1회** 실행했고 **CLEANUP_COMPLETE**로 종료했다. 추가 재시도는 없다.

| 테이블 | upsert | delete | 총행 |
|---|---:|---:|---:|
| IG_TREND_POST | 4,051 | 0 | 4,051 |
| IG_TREND_ITEM | 163,614 | 209 | 163,614 |

upsert는 신규 삽입과 기존 행 갱신의 합계다. 현재 로컬 원천에 없는 ITEM_ID 209행은 설계대로 같은 트랜잭션에서 삭제했다. POST 삭제는 없다. 이전 ITEM 157,580행 대비 6,034행 증가했다. 1% 감소 조건은 발생하지 않았고 allow-shrink·GRANT·다른 계정을 사용하지 않았다.

| 품질 항목 | 결과 |
|---|---:|
| METRICS_HISTORY 관측 2회 이상 게시물 | 161 |
| URL 없는 확정 ITEM | 0 |
| labeling 게시물 | 0 |
| 원본 불확정 | 0 |
| Meta 누적 호출 | 77/77 |

동기화 내부 로컬 행 검증 **PASS**: PK 고유성·통제어휘·S3 key/URL·금지값 부재·캐러셀 수 분할·공개 데이터 다중집합 일치를 통과했다. 공개 데이터 검증 수는 50계정·3,850게시물·39,270에셋이다. 별도 dry-run이나 별도 sync를 추가 실행하지 않았다.

운영 wrapper가 생산 Base·Detail·signals·durable overlay 및 공개 index·release_report·data JSON의 실행 전후 해시를 비교해 **모두 동일**함을 확인했다. Meta 호출·S3 쓰기·이미지 재판정·공개 릴리스·범위 변경은 없다. B 공개 반영은 다음 라운드에서 사용자 지시를 받은 뒤 한다.

보고: outputs/snowflake_sync/20261106_102900.json
품질: data/review/vlm/cleanup_20261105/quality.json

## 수정 내용

- scripts/vlm_flow.py: cleanup-finalize를 UNLOCKED_COMMANDS에 추가했다. 사전 검사·시도 기록과 결과·품질·완료 state 저장만 짧은 STORE_LOCK 안에서 한다. sync와 Snowflake 품질 조회는 lock 밖이다. 별도 cleanup 폴더의 _finalize.lock OS lock이 전체 작업 동안 동시 finalize를 차단하고 종료 시 해제된다. 공통 FileLock·status 안전 검사는 그대로다.
- 시도 이력은 sync_attempts 목록에 시각·보고서 경로·판정·보고서 집계를 보존한다. 첫 sync_attempted도 유지한다. 특정 날짜·파일·asset의 일회성 예외는 없다.
- scripts/sync_trend_snowflake.py: 보고서에 connected 한 필드만 추가했다. 초기 false, connect 진입 직전 true이므로 인증 실패도 접속 단계 진입으로 간주한다. 연결값·키 경로·예외 상세는 노출하지 않는다.
- 두 테이블 upsert/delete 0·total 미조회이고 접속 전 STOP/WAIT가 증명될 때만 재실행한다. 접속 후 실패·보고서 없음·모호함·변조·다른 시도의 보고서는 차단한다. 새 시도는 자식이 반환한 sync_id와 저장 보고서가 일치해야 한다.
- connected 없는 legacy 시도는 시도 직후 유일한 보고서와 flow_idle에서만 발생하는 FLOW_STATUS_FAILED 등의 원인을 대조한다. 증명할 수 없는 예전 오류는 차단한다.
- 이미 SYNCED이면 재적재하지 않고 미완료 읽기 전용 품질 확인만 마치거나 ALREADY_COMPLETE로 종료한다. 한 호출 안에서는 최대 1회 sync하며 새 STOP 시 자동 재시도하지 않는다.
- docs/VLM_FLOW.md의 lock·재실행 규칙과 docs/SNOWFLAKE_WAREHOUSE.md의 connected 의미를 맞췄다. 테이블·컬럼·ID·라벨·공개 범위 변경은 없다.

## 테스트

| 검증 | 결과 |
|---|---|
| 실제 main·FileLock·sync·별도 프로세스 status (DB·원천은 격리 fixture) | PASS, 교착 없음 |
| 실제 main 두 프로세스 동시 finalize | PASS, 두 번째 차단·첫 번째 1회 완료 |
| 신규 및 legacy 접속 전 중지 | PASS, 재실행·기존 이력 보존 |
| 접속 후 실패·보고서 없음·불명·모호함 | PASS, 재실행 차단 |
| 다른 실행 보고서 차용·저장 보고서 변경 | PASS, 차단 |
| 이미 SYNCED | PASS, sync 없이 품질 확인 후 ALREADY_COMPLETE |
| 새 sync STOP | PASS, 1회 시도·이력 저장·같은 호출에서 재시도 없음 |
| flow/검증 STOP의 connected=false, connect 자체 실패의 true | PASS |
| 접속 예외·키 경로 비노출 및 기존 행·DDL·트랜잭션 회귀 | PASS |
| tests/ 전체 | **114건 PASS** |

tests/test_cleanup_finalize.py를 추가했다. 기존 finalize fixture도 실제 production lock 대신 임시 폴더 lock으로 격리했다. 새 helper 스크립트는 없다. 먼저 전체 111건 PASS 후 보고서 결합·변조/불명 차단·단일 시도를 보강했고, 최종 전체 114건 PASS 뒤 운영했다.

## 이력과 마감 상태

| 시도 | 보고서 | 판정 |
|---|---|---|
| 이전 접속 전 중지 | outputs/snowflake_sync/20261106_094735.json | PRECONNECT_STOP |
| 이번 실행 | outputs/snowflake_sync/20261106_102900.json | SYNCED |

두 이력의 결과와 원본 보고서가 일치한다. 첫 sync_attempted 시각과 이전 보고서를 보존했다. state complete=true, sync_result·quality 저장 완료다.

일반 B 146게시물·1,830장(직접 1,091/skip 739), 기존 16장 복구, 체크 착장 12장 정정 결과를 반영했다. Base key 445쌍·커밋별 688기록·고유 679장·고유 key 수 감소 41장은 29번 표를 따른다.

완료 뒤 fresh status도 collector DONE 50/50, 열린 page·Detail·legacy transaction 없음, finish queue 비어 있음이다. next의 “release if not yet published”는 A에서 완료한 조건이므로 반복하지 않는다. 새 라운드를 시작하지 않는다.

빈 Design Type 8,119건(9월 Base KST 4,049건)은 이번 수정 대상이 아니다. 재판정·공개 반영 없이 29번의 읽기 전용 집계를 참고한다.
