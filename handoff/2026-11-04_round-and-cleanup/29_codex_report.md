# B 판정 완료 / adhoc lock STOP
- 작성: codex, 2026-11-06 10:01 KST
- 상태: STOP — 라벨 커밋 완료, Snowflake 미적재
- 지시: 21·26·28_claude_prompt.md, 사용자 23의 16장 한정 복구 승인

## 완료 결과

| 항목 | 결과 |
|---|---:|
| 일반 B 게시물·패키지 | 146개 전부 COMMITTED (ahspirin 140 / j876my 6) |
| 대상 이미지 | 1,830장 |
| 직접 원본 판정 | 1,091장 |
| pending Base의 6장째 이후 skip | 739장 |
| 원본 S3 확보·checksum·크기·round-trip | 1,446장 PASS |
| Meta 호출 | 77/77회 (소비된 첫 응답 포함) |
| 원본 불확정 | 0장 |
| 기존 16장 한정 복구 | COMMITTED, 재실행 없음 |
| 체크 착장 12장 한정 재확인 | COMMITTED, 아래 참조 |

일반 B 1,830장에 별도 재판정 16장·12장을 중복 합산하지 않았다. 기존 reviewed Base의 6장째 이후 482장도 직접 판정했고 skip으로 바꾸지 않았다. 모든 일반 B 및 별도 재판정은 JSON check와 생산 validator를 통과했다. fresh status에서 공개 범위 밖 보류 Base·Detail 모두 0, 열린 page·Detail 및 legacy transaction 없음, finish queued=0/running=null/halted=null/worker_alive=false, collector DONE 50/50/alive=false/error=null이다.

A의 기존 통합 릴리스·live verify·round 동기화와 별도 도식화 UI 릴리스는 반복하지 않았다. B 공개 릴리스·공개 데이터 재빌드·범위 변경은 없다.

## 체크 의상 12장 재확인

기존 부모 커밋과 23의 16장 기록을 보존하고, 12개 asset ID만 고정한 기존 cleanup-relabel 경로로 원본을 다시 열었다. 독립된 상의 밑단과 별도 주름 스커트가 보이는 9장은 TO/sleeveless_top + SK/dirndl_skirt로 분리했다. 연결부가 머리카락·구도에 가려진 3장은 Base OP를 유지하고 Design Type을 비워 NOT_VISIBLE 근거를 남겼다. 다른 아이템은 유지했다. 고유 Base key 수 감소 0장이다.

| Base key 변경 | 이미지 수 |
|---|---:|
| OP → SK,TO | 9 |
| OP 유지, Design Type NOT_VISIBLE | 3 |

12장 JSON check PASS, CLEANUP_COMMITTED 및 생산 validator PASS. 후보 표기 오류 fit.fitted·silhouette.flared는 후보의 fit.slim·silhouette.flare로 고쳐 PASS까지 검증했다.

## 수정·테스트

28의 한정 범위를 지원하도록 기존 scripts/vlm_flow.py의 cleanup-relabel-prepare에 --post 선택지와 12개 ID 고정을 추가했다. 기존 16장 기본값·백업·validator·실패 시 세 store 복원·대상 밖 보호는 유지했다. 일반 B 전체 커밋 전 재확인 준비, 12장 커밋 전 adhoc을 차단한다. 새 helper 파일은 없다.

tests/ 전체 103건 PASS 뒤 adhoc 사전 차단 테스트 1건을 추가했고 집중 테스트 16건 PASS. 다만 이 테스트는 실제 main의 FileLock을 잡고 자식 status까지 실행하는 통합 경로를 다루지 못했다. 아래 lock 교착을 사전에 발견하지 못한 구현·검증 누락이다. 중지 뒤 코드는 추가 변경하지 않았다.

## adhoc 실행 1회 — STOP

fresh idle status 후 cleanup-finalize를 한 번 실행했다. 부모가 scripts/vlm_flow.py main의 STORE_LOCK을 잡은 채 cmd_cleanup_finalize에서 sync_trend_snowflake.py를 호출했다. 동기화 첫 단계 flow_idle은 자식 vlm_flow status를 실행하므로 같은 STORE_LOCK을 기다렸다. 부모도 그 자식 결과를 기다리는 교착이다.

관련 위치: scripts/vlm_flow.py의 UNLOCKED_COMMANDS·main·cmd_cleanup_finalize, scripts/sync_trend_snowflake.py의 flow_idle. cleanup-finalize는 UNLOCKED_COMMANDS에 없었다. 이는 실행 중 타인의 작업이나 Snowflake 권한 문제가 아니다.

지연 원인을 읽기 전용으로 확인한 뒤, 이번 실행이 만든 status 자식 프로세스의 ID·부모·명령을 확인해 그 자식만 종료했다. 동기화가 FLOW_STATUS_FAILED로 반환했고 부모도 정상 STOP 경로로 종료해 OS lock이 해제됐다. 이어 fresh status가 정상 완료됐고 cleanup-finalize·동기화 실행 프로세스가 없음을 확인했다. 다른 프로세스, lock 파일, state를 수동 편집·삭제하지 않았다.

flow_idle은 load_snapshot·검증·connect보다 먼저 호출되므로 Snowflake 접속·적재·삭제는 시작되지 않았다. 결과 보고: outputs/snowflake_sync/20261106_094735.json.

| 테이블 | 이번 upsert | 이번 delete | 이번 적재 후 총행 |
|---|---:|---:|---|
| IG_TREND_POST | 0 | 0 | 미조회 |
| IG_TREND_ITEM | 0 | 0 | 미조회 |

이번 adhoc의 행 검증·dry-run PASS는 얻지 못했다(사전 status에서 중지). URL 없는 확정 ITEM 수와 labeling 게시물 수의 Snowflake 조회도 실행하지 않았다. 미조회 값을 0으로 보고하지 않는다.

helper가 기록한 sync_attempted는 보존되고 sync_result·complete는 없다. 자동·수동 재시도는 하지 않았다. GRANT·다른 계정·allow-shrink도 사용하지 않았다. 마지막 성공한 A round의 4,051 POST·157,580 ITEM 및 METRICS_HISTORY 2회 이상 161게시물은 이전 기록일 뿐 이번 B 적재 결과가 아니다.

AGENTS.md의 “Any other STOP (validator, Meta, S3, lock, old-lane transaction) → stop and report”와 사용자의 lock 중지 조건에 따라 후속 쓰기를 중지했다.

## 다음 복구안 — 승인 후 구현·실행

1. cleanup-finalize를 전역 STORE_LOCK 안에서 자식 status를 호출하지 않는 경로로 바꾼다. 사전 상태 검사·sync_attempted 기록은 짧은 STORE_LOCK 구간에서 수행하고, 동기화와 읽기 전용 품질 조회는 lock을 놓은 상태에서 호출한다. 공통 FileLock·status·동기화의 안전 검사는 우회하지 않는다.
2. 이번 정확한 FLOW_STATUS_FAILED 보고(kind=adhoc, 검증·접속 전, upsert/delete 0·total 미조회)와 원래 sync_attempted를 대조하는 한정 복구를 기존 helper에 넣는다. 원래 시도 기록을 보존하며 승인된 추가 실행 1회만 허용하고, 결과 불명·다른 오류·이미 SYNCED는 계속 차단한다. state를 수동으로 지우지 않는다.
3. 실제 main lock을 포함한 자식 status 회귀, 동시 finalize 차단, 실패 보고 증빙 불일치 차단, 재실행 1회 제한을 테스트한다.
4. 승인된 복구 실행 뒤 URL 없는 확정 ITEM 수·labeling 게시물 수·테이블별 적재·삭제·총행·METRICS_HISTORY를 보고한다. Meta·이미지 재판정·공개 릴리스는 반복하지 않는다.

## 공개 범위 후속 확인 — 읽기 전용

라벨 커밋 완료 뒤 보고용으로 공개 범위(8/3~)를 기존 post_in_release_window, FINAL_BASE, FINAL_DETAIL 및 primary 디자인 판정으로 집계했다. 기존 store·공개 데이터는 변경하지 않았으며 읽기 전후 원본 fingerprint 동일을 확인했다.

| 항목 | ITEM 수 |
|---|---:|
| 공개 범위 확정 ITEM 전체 | 113,833 |
| primary Design Type이 비어 있고 NOT_VISIBLE이 아님 | 8,119 |
| 위 8,119개 중 Base classified_at_utc의 2026-09 (UTC 원문 월) | 4,130 |
| 같은 시각을 KST 월로 변환한 2026-09 | 4,049 |
| 위 집계 대상 Base 시각 누락 | 0 |

NOT_VISIBLE 판정은 기존 Snowflake 내보내기와 같이 uncertainty_notes의 NOT_VISIBLE: 접두어를 사용했다. 날짜 경계 때문에 UTC와 KST를 구분했다. 이 수는 수정 대상 확정이나 오분류 수가 아니며 후속 수정은 하지 않았다.

## Base key 변경 쌍별 집계

커밋별 base_relabel_diff.json 기록 970건을 집계했다. 이미 커밋한 예전 패키지 중 diff가 없는 것은 소급 작성하지 않았다. 바뀐 key 집합의 차집합 쌍 445종·변경 기록 688건·고유 이미지 679장이다. 한 이미지가 일반 커밋과 한정 재판정에서 두 번 바뀌면 두 기록을 센다. 이는 최초 상태 대비 최종 순변경 수가 아니다.

고유 Base key 수가 감소한 이미지 **41장**(기록 41건)이다. 같은 key의 실제 신발 두 짝처럼 물리 아이템 수와는 다르며, 이전 Base만으로 물리 아이템 수 감소를 단정하지 않는다. 이는 STOP 조건이 아니다.

| 이전에서 빠진 key → 새로 들어온 key | 커밋별 이미지 변경 기록 수 |
|---|---:|
| (none) → BACKPACK,CHUNKY,ETC ACC,JEWELLERY,JP,KC,SK,SOCKS,SUNGLASS,TO | 1 |
| (none) → BACKPACK,CHUNKY,JEWELLERY,JP,SK,SOCKS | 1 |
| (none) → BACKPACK,DJ,KC,SM | 1 |
| (none) → BACKPACK,PD,STRUCTURED BALLCAP,TS | 1 |
| (none) → BEANIE,BUCKET BAG,DRESS SHOES,KP,WP | 1 |
| (none) → BEANIE,CROSS BAG,DP,JEWELLERY,JK,KP,TOTE BAG | 2 |
| (none) → BEANIE,CROSS BAG,JEWELLERY,JK,KP,TOTE BAG | 1 |
| (none) → BEANIE,CT,JEWELLERY,RUNNER,SK,TOTE BAG,WP | 1 |
| (none) → BEANIE,CT,JEWELLERY,SK,TOTE BAG,WP | 1 |
| (none) → BEANIE,CT,RUNNER,SK,TOTE BAG,WP | 1 |
| (none) → BEANIE,DJ,DP,KP,SNEAKERS,SUNGLASS | 1 |
| (none) → BEANIE,DP,TO | 1 |
| (none) → BEANIE,ETC ACC,HD,JP,LG,SNEAKERS,SOCKS,TOTE BAG | 1 |
| (none) → BEANIE,ETC ACC,HOBO BAG,JEWELLERY,JP,KP | 1 |
| (none) → BEANIE,ETC ACC,JP,LG,SNEAKERS,SOCKS,TS | 1 |
| (none) → BEANIE,HD,JP,LG,SNEAKERS,SOCKS,TOTE BAG | 1 |
| (none) → BEANIE,JEWELLERY,JP,SK,TO,WINTER SHOES | 1 |
| (none) → BEANIE,KP,SUNGLASS | 2 |
| (none) → BUCKET BAG,CHUNKY,ETC ACC,JP,KC,PQ,SM | 1 |
| (none) → BUCKET BAG,ETC ACC | 1 |
| (none) → BUCKET BAG,ETC ACC,JEWELLERY,KC,PQ,SM | 1 |
| (none) → BUCKET BAG,ETC ACC,JP,SK,SNEAKERS,SOCKS,STRUCTURED BALLCAP,TS,WS | 1 |
| (none) → BUCKET BAG,HD,JP,RUNNER,SK,SOCKS | 1 |
| (none) → BUCKET BAG,JP,SK,SNEAKERS,SOCKS,STRUCTURED BALLCAP,TS,WS | 1 |
| (none) → CHUNKY | 2 |
| (none) → CHUNKY,DK,SK,STRUCTURED BALLCAP,TOTE BAG,WS | 2 |
| (none) → CHUNKY,DP,ETC ACC,HOBO BAG,JP,LG,SM,TOTE BAG,WINTER SHOES | 1 |
| (none) → CHUNKY,DP,JEWELLERY,JP,TOTE BAG,TS | 1 |
| (none) → CHUNKY,ETC ACC,GLOVES,HOBO BAG,JEWELLERY,JP,WP | 1 |
| (none) → CHUNKY,ETC ACC,JEWELLERY,KC,SK,SOCKS,SUNGLASS,TO | 1 |
| (none) → CHUNKY,HOBO BAG | 1 |
| (none) → CHUNKY,HOBO BAG,JEWELLERY,JP,SUNGLASS,TS,WP | 1 |
| (none) → CHUNKY,MUFFLER,SK,WS | 1 |
| (none) → CHUNKY,SUMMER SHOES | 1 |
| (none) → CROSS BAG,CT,DRESS SHOES,JEWELLERY,SOCKS | 1 |
| (none) → CROSS BAG,CT,DRESS SHOES,JEWELLERY,SOCKS,TO | 1 |
| (none) → CROSS BAG,CT,JEWELLERY,TO | 2 |
| (none) → CROSS BAG,DRESS SHOES,ETC ACC,JEWELLERY,KP,VT,WP,WS | 1 |
| (none) → CT | 1 |
| (none) → CT,DP,DRESS SHOES,JEWELLERY,KP | 1 |
| (none) → CT,DP,DRESS SHOES,JEWELLERY,PQ,TOTE BAG | 2 |
| (none) → CT,DRESS SHOES,ETC ACC,JEWELLERY,WP | 1 |
| (none) → CT,DRESS SHOES,ETC ACC,WP | 1 |
| (none) → CT,ETC ACC,ETC CAP,JEWELLERY,LG,SK,TOTE BAG,WINTER SHOES | 1 |
| (none) → CT,ETC ACC,ETC CAP,JEWELLERY,SK,TOTE BAG,VT | 1 |
| (none) → CT,ETC ACC,ETC CAP,JEWELLERY,TOTE BAG,VT,WS | 1 |
| (none) → CT,ETC ACC,HOBO BAG,RUNNER,SOCKS,WS | 1 |
| (none) → CT,ETC ACC,WS | 1 |
| (none) → CT,HOBO BAG,JEWELLERY,JK,SK,WINTER SHOES | 1 |
| (none) → CT,JEWELLERY,JP,KP | 1 |
| (none) → CT,JEWELLERY,KC,TS,WINTER SHOES,WP | 1 |
| (none) → CT,JEWELLERY,KC,TS,WP | 1 |
| (none) → CT,JEWELLERY,KC,WINTER SHOES,WP | 1 |
| (none) → CT,JEWELLERY,KP | 2 |
| (none) → CT,JEWELLERY,KP,WINTER SHOES,WP | 1 |
| (none) → CT,JEWELLERY,KP,WP | 1 |
| (none) → CT,JEWELLERY,TS,WP | 1 |
| (none) → CT,TS | 1 |
| (none) → DK,JEWELLERY,SK,STRUCTURED BALLCAP,TOTE BAG,WS | 1 |
| (none) → DP,DR,ETC ACC,PQ,UNSTRUCTURED BALLCAP | 1 |
| (none) → DP,DRESS SHOES,ETC ACC,JEWELLERY,JK,SK,SOCKS,TS,WS | 1 |
| (none) → DP,DRESS SHOES,HOBO BAG,JEWELLERY,JK,SK,SOCKS | 1 |
| (none) → DP,DRESS SHOES,JEWELLERY,KP | 1 |
| (none) → DP,DRESS SHOES,JEWELLERY,PQ,TOTE BAG | 1 |
| (none) → DP,DRESS SHOES,JEWELLERY,SOCKS,TS | 1 |
| (none) → DP,DRESS SHOES,JEWELLERY,STRUCTURED BALLCAP,TS,WP | 1 |
| (none) → DP,DRESS SHOES,JP,KP,SK | 1 |
| (none) → DP,DRESS SHOES,TO | 2 |
| (none) → DP,ETC ACC | 2 |
| (none) → DP,ETC ACC,JEWELLERY,JP,KP | 1 |
| (none) → DP,ETC ACC,JEWELLERY,TO | 1 |
| (none) → DP,ETC ACC,SNEAKERS,TR | 2 |
| (none) → DP,HOBO BAG,KC,TO | 2 |
| (none) → DP,JEWELLERY,JP,KP,TOTE BAG | 1 |
| (none) → DP,JEWELLERY,JP,TS | 1 |
| (none) → DP,JEWELLERY,KC,SNEAKERS,TO | 1 |
| (none) → DP,JEWELLERY,KP | 1 |
| (none) → DP,JEWELLERY,TS | 1 |
| (none) → DP,JP | 1 |
| (none) → DP,JP,TS | 1 |
| (none) → DP,KP,TO,TOTE BAG | 1 |
| (none) → DP,KP,TOTE BAG | 1 |
| (none) → DP,SNEAKERS,SOCKS | 1 |
| (none) → DP,SNEAKERS,SUNGLASS | 1 |
| (none) → DP,TS | 1 |
| (none) → DP,WS | 1 |
| (none) → DRESS SHOES | 2 |
| (none) → DRESS SHOES,ETC ACC,HOBO BAG,SM,SOCKS,TS,VT | 1 |
| (none) → DRESS SHOES,ETC ACC,JEWELLERY,JP,TOTE BAG,TS,WP,WS | 1 |
| (none) → DRESS SHOES,ETC ACC,JEWELLERY,WP,WS | 1 |
| (none) → DRESS SHOES,ETC ACC,VT,WP,WS | 1 |
| (none) → DRESS SHOES,ETC BAG,JEWELLERY,JP,SUNGLASS,TR,TS,WP | 1 |
| (none) → DRESS SHOES,HOBO BAG,JEWELLERY,JK,JP,TOTE BAG | 1 |
| (none) → DRESS SHOES,HOBO BAG,JK,WP | 1 |
| (none) → DRESS SHOES,HOBO BAG,JP,SK,WINTER SHOES,WP | 1 |
| (none) → DRESS SHOES,JEWELLERY,KC,TOTE BAG,WP,WS | 2 |
| (none) → DRESS SHOES,JEWELLERY,TOTE BAG,TS,WP | 1 |
| (none) → DRESS SHOES,JEWELLERY,WP,WS | 1 |
| (none) → DRESS SHOES,KP,SM | 1 |
| (none) → DRESS SHOES,OP | 1 |
| (none) → DRESS SHOES,SUNGLASS | 1 |
| (none) → DS | 1 |
| (none) → ETC ACC | 11 |
| (none) → ETC ACC,GLOVES,HOBO BAG,JEWELLERY,JP,TS,WP | 1 |
| (none) → ETC ACC,HD,JP,LG,SNEAKERS,SOCKS,TOTE BAG | 1 |
| (none) → ETC ACC,HOBO BAG,JEWELLERY,JK,SK,SUMMER SHOES | 1 |
| (none) → ETC ACC,HOBO BAG,JEWELLERY,JK,SK,TS,WS | 1 |
| (none) → ETC ACC,JEWELLERY | 2 |
| (none) → ETC ACC,JEWELLERY,JP,KC,SK,SOCKS,SUNGLASS,TO | 1 |
| (none) → ETC ACC,JEWELLERY,JP,SK,SOCKS,STRUCTURED BALLCAP,TS,WS | 1 |
| (none) → ETC ACC,JEWELLERY,KC | 1 |
| (none) → ETC ACC,JEWELLERY,KC,LG,SK,SOCKS,TS,WINTER SHOES | 1 |
| (none) → ETC ACC,JEWELLERY,SK,TO | 2 |
| (none) → ETC ACC,JEWELLERY,SUNGLASS,TO,TOTE BAG,WINTER SHOES,WP | 1 |
| (none) → ETC ACC,JEWELLERY,TO | 1 |
| (none) → ETC ACC,JEWELLERY,TO,WINTER SHOES,WP | 1 |
| (none) → ETC ACC,JEWELLERY,WP,WS | 1 |
| (none) → ETC ACC,JP,RUNNER,SM,SOCKS,SUNGLASS,TS,VT | 1 |
| (none) → ETC ACC,JP,TS | 1 |
| (none) → ETC ACC,KC,SK | 1 |
| (none) → ETC ACC,KC,SK,SOCKS,TO,TOTE BAG,WINTER SHOES | 1 |
| (none) → ETC ACC,KC,SM,SOCKS,WINTER SHOES | 1 |
| (none) → ETC ACC,RUNNER,SK,SOCKS,TS | 1 |
| (none) → ETC ACC,RUNNER,SM,SOCKS,TS,VT | 1 |
| (none) → ETC ACC,SK,WS | 1 |
| (none) → ETC ACC,SM,TOTE BAG | 1 |
| (none) → ETC ACC,SNEAKERS | 1 |
| (none) → ETC ACC,SUNGLASS | 1 |
| (none) → ETC ACC,TO | 1 |
| (none) → ETC ACC,TOTE BAG | 1 |
| (none) → ETC BAG | 2 |
| (none) → ETC BAG,JEWELLERY | 1 |
| (none) → ETC BAG,SK,WINTER SHOES | 1 |
| (none) → ETC BAG,SUMMER SHOES | 1 |
| (none) → ETC CAP,JEWELLERY,VT,WS | 1 |
| (none) → HD,JP,LG,SNEAKERS,SOCKS,SUNGLASS | 1 |
| (none) → HOBO BAG | 7 |
| (none) → HOBO BAG,JEWELLERY,KC,SK,SUMMER SHOES | 1 |
| (none) → HOBO BAG,JEWELLERY,KC,SM,SOCKS,SUNGLASS,WINTER SHOES | 1 |
| (none) → HOBO BAG,JEWELLERY,KP,SM,SOCKS,WINTER SHOES | 1 |
| (none) → HOBO BAG,JEWELLERY,SK,STRUCTURED BALLCAP,TS,WINTER SHOES,WS | 1 |
| (none) → HOBO BAG,JEWELLERY,SK,STRUCTURED BALLCAP,TS,WS | 1 |
| (none) → HOBO BAG,KP,SM,SOCKS | 1 |
| (none) → HOBO BAG,SK,WINTER SHOES,WS | 1 |
| (none) → HOBO BAG,SK,WS | 1 |
| (none) → JEWELLERY | 14 |
| (none) → JEWELLERY,JP,LG,SK,TS,WINTER SHOES | 1 |
| (none) → JEWELLERY,JP,RUNNER,SK,SOCKS,TS | 1 |
| (none) → JEWELLERY,JP,SK,STRUCTURED BALLCAP,WS | 1 |
| (none) → JEWELLERY,JP,SM,SUNGLASS,WINTER SHOES | 1 |
| (none) → JEWELLERY,JP,SUNGLASS,TS | 1 |
| (none) → JEWELLERY,KC | 1 |
| (none) → JEWELLERY,KC,KP,WS | 1 |
| (none) → JEWELLERY,KC,LG,SK,SOCKS,SUNGLASS,TS,WINTER SHOES | 1 |
| (none) → JEWELLERY,KC,SK,WS | 1 |
| (none) → JEWELLERY,KC,SM,SOCKS | 1 |
| (none) → JEWELLERY,KC,SM,SOCKS,SUNGLASS,TS,WINTER SHOES | 1 |
| (none) → JEWELLERY,KC,SM,SOCKS,SUNGLASS,WINTER SHOES | 1 |
| (none) → JEWELLERY,KP,TO,TOTE BAG | 1 |
| (none) → JEWELLERY,OP | 1 |
| (none) → JEWELLERY,PT,TS | 2 |
| (none) → JEWELLERY,RUNNER,SK,SOCKS,TS | 1 |
| (none) → JEWELLERY,SK,STRUCTURED BALLCAP,TS,WS | 1 |
| (none) → JEWELLERY,STRUCTURED BALLCAP,WS | 1 |
| (none) → JEWELLERY,TS | 3 |
| (none) → JEWELLERY,WS | 1 |
| (none) → JP,KC,TS | 1 |
| (none) → JP,LG,SNEAKERS | 1 |
| (none) → JP,RUNNER,SK,TS | 1 |
| (none) → JP,SK,SUNGLASS,TO,WINTER SHOES | 1 |
| (none) → JP,SK,TO,WINTER SHOES | 1 |
| (none) → JP,SM,SUNGLASS,WINTER SHOES | 1 |
| (none) → JP,TOTE BAG,TS,WP,WS | 1 |
| (none) → KC | 1 |
| (none) → KC,SK,TOTE BAG,WINTER SHOES | 1 |
| (none) → KP | 2 |
| (none) → LG,SNEAKERS,TK | 1 |
| (none) → LG,TR | 1 |
| (none) → MUFFLER | 2 |
| (none) → OP | 1 |
| (none) → RUNNER,SK,SOCKS | 1 |
| (none) → SK | 4 |
| (none) → SK,WS | 1 |
| (none) → SM | 1 |
| (none) → SUMMER SHOES | 3 |
| (none) → SUMMER SHOES,TOTE BAG | 1 |
| (none) → SUNGLASS | 2 |
| (none) → SUNGLASS,TS | 1 |
| (none) → TO | 1 |
| (none) → TOTE BAG | 2 |
| (none) → TS | 2 |
| (none) → WP | 5 |
| (none) → WS | 5 |
| ARM COVER,JEWELLERY,OP,SUMMER SHOES → CHUNKY,TOTE BAG,VT,WS | 1 |
| BACKPACK,WJ → BUCKET BAG,JP | 1 |
| CHUNKY → BOSTON BAG,HD,SNEAKERS,SP,TS | 1 |
| CHUNKY → ETC ACC,RUNNER | 1 |
| CHUNKY → RUNNER | 1 |
| CHUNKY,ETC ACC → BOSTON BAG,HD,SNEAKERS,SP,TS | 1 |
| CHUNKY,ETC ACC,WP → DP,RUNNER | 1 |
| CROSS BAG → ETC ACC,TOTE BAG | 1 |
| CROSS BAG → ETC BAG | 1 |
| CROSS BAG → HOBO BAG | 3 |
| CROSS BAG → TOTE BAG | 1 |
| CROSS BAG,OP → HOBO BAG,TO | 1 |
| CROSS BAG,OP,PT → HOBO BAG,SUMMER SHOES,TO,WP | 3 |
| CT → JEWELLERY,OP,PT,TO | 1 |
| DP → DRESS SHOES,WP | 1 |
| DP → SOCKS,WP | 1 |
| DP → WP | 2 |
| DP,JP,SUMMER SHOES → JEWELLERY,KP,PT | 1 |
| DP,KEYRING → SUNGLASS,WP | 3 |
| DP,KEYRING → WP | 1 |
| DRESS SHOES → CHUNKY,OP,SUMMER SHOES | 1 |
| DRESS SHOES → JEWELLERY,WINTER SHOES | 1 |
| DRESS SHOES → TO,WINTER SHOES | 1 |
| DRESS SHOES → WINTER SHOES | 11 |
| DRESS SHOES,FD,TO → JEWELLERY,JP,SNEAKERS,WS | 1 |
| DRESS SHOES,KEYRING → SUNGLASS,WINTER SHOES | 3 |
| DRESS SHOES,KEYRING → WINTER SHOES | 1 |
| DRESS SHOES,KP,SM,SUNGLASS,TOTE BAG → CROSS BAG,SNEAKERS,SOCKS,TS,WP | 1 |
| DRESS SHOES,KP,SM,TOTE BAG → CROSS BAG,SNEAKERS,SOCKS,SUNGLASS,TS,WP | 1 |
| DRESS SHOES,KP,SM,TOTE BAG → CROSS BAG,SNEAKERS,SOCKS,TS,WP | 1 |
| DRESS SHOES,KP,SM,TOTE BAG → CROSS BAG,SNEAKERS,TS,WP | 2 |
| DRESS SHOES,KP,SM,TOTE BAG → CROSS BAG,SNEAKERS,WP | 1 |
| DRESS SHOES,KP,SM,TOTE BAG,WS → CROSS BAG,JK,SNEAKERS,SOCKS,TS,WP | 2 |
| DRESS SHOES,KP,SM,WS → JK,SNEAKERS,SOCKS,TS,WP | 1 |
| DRESS SHOES,PT → LG | 1 |
| DRESS SHOES,SK,TS → DS,SNEAKERS,WS | 1 |
| DRESS SHOES,SOCKS → WINTER SHOES | 1 |
| DRESS SHOES,TO → SUMMER SHOES,TS | 1 |
| DRESS SHOES,VT → CHUNKY,OP,SOCKS,TO | 1 |
| ETC ACC → (none) | 2 |
| ETC ACC → SUMMER SHOES | 1 |
| ETC ACC,JEWELLERY,SNEAKERS,SP → DRESS SHOES,SM,SOCKS | 1 |
| ETC ACC,PT → ETC CAP | 1 |
| ETC ACC,PT → ETC CAP,TOTE BAG | 1 |
| ETC ACC,TOTE BAG → BUCKET BAG | 1 |
| ETC BAG → (none) | 2 |
| ETC BAG → BUCKET BAG | 1 |
| ETC BAG → DP,TOTE BAG | 1 |
| ETC BAG → DRESS SHOES,HOBO BAG | 1 |
| ETC BAG → DRESS SHOES,JEWELLERY | 1 |
| ETC BAG → DRESS SHOES,TOTE BAG | 1 |
| ETC BAG → HOBO BAG | 7 |
| ETC BAG → HOBO BAG,JEWELLERY | 1 |
| ETC BAG → KEYRING,TOTE BAG | 5 |
| ETC BAG → TOTE BAG | 3 |
| ETC BAG,JEWELLERY → KEYRING,TOTE BAG | 1 |
| ETC BAG,OUTDOOR,TO → KP,RUNNER,SOCKS,TOTE BAG | 1 |
| ETC BAG,OUTDOOR,WP → DP,KP,RUNNER,TOTE BAG | 1 |
| ETC BAG,SK,WJ → HOBO BAG,JP,OP | 1 |
| ETC BAG,SK,WJ → JP,KEYRING,OP,TOTE BAG | 1 |
| ETC BAG,SUMMER SHOES,TS → CHUNKY,TOTE BAG,WS | 1 |
| ETC BAG,TS → TOTE BAG,WS | 1 |
| ETC BAG,WS → HOBO BAG,JEWELLERY,OP | 1 |
| ETC CAP → SK,STRUCTURED BALLCAP | 1 |
| ETC CAP,HIPSACK,TOTE BAG,WP → ETC ACC,HOBO BAG,MUFFLER,SK,STRUCTURED BALLCAP | 1 |
| ETC CAP,HIPSACK,TOTE BAG,WP → ETC ACC,HOBO BAG,MUFFLER,SK,STRUCTURED BALLCAP,SUMMER SHOES | 1 |
| ETC CAP,HIPSACK,TOTE BAG,WP → ETC ACC,HOBO BAG,SK,STRUCTURED BALLCAP | 3 |
| ETC CAP,HIPSACK,WP → ETC ACC,JEWELLERY,MUFFLER,SK,STRUCTURED BALLCAP | 1 |
| ETC CAP,HIPSACK,WP → ETC ACC,MUFFLER,SK,STRUCTURED BALLCAP | 1 |
| ETC CAP,TOTE BAG → HOBO BAG,MUFFLER,STRUCTURED BALLCAP | 1 |
| ETC CAP,TOTE BAG → HOBO BAG,SK,STRUCTURED BALLCAP | 1 |
| ETC CAP,TOTE BAG,WP → HOBO BAG,JEWELLERY,SK,STRUCTURED BALLCAP | 2 |
| ETC CAP,TOTE BAG,WP → HOBO BAG,SK,STRUCTURED BALLCAP | 1 |
| ETC CAP,WP → SK,STRUCTURED BALLCAP | 2 |
| FD,TO → CT,HOBO BAG,SNEAKERS,TS | 1 |
| FD,TO → JP,SNEAKERS,WS | 1 |
| FD,TO → JP,WS | 1 |
| HAT → BEANIE | 4 |
| HAT → BEANIE,ETC ACC | 1 |
| HAT → BEANIE,ETC ACC,VT,WP | 1 |
| HAT → BEANIE,HOBO BAG | 2 |
| HAT → BEANIE,JEWELLERY,TS | 1 |
| HAT → BEANIE,KP,PT,SUNGLASS | 1 |
| HAT → BEANIE,TS | 1 |
| HAT → ETC CAP | 1 |
| HAT → ETC CAP,WINTER SHOES | 1 |
| HAT,SUMMER SHOES → ETC CAP,WINTER SHOES | 2 |
| HD → SUNGLASS,TR | 1 |
| HOBO BAG → BUCKET BAG | 5 |
| HOBO BAG → JEWELLERY | 1 |
| HOBO BAG → SUNGLASS,TOTE BAG | 1 |
| HOBO BAG,TS → KP,TOTE BAG | 1 |
| HOBO BAG,WJ → BUCKET BAG,CT | 1 |
| HOBO BAG,WJ → BUCKET BAG,CT,TS | 1 |
| HOBO BAG,WJ → JP,TOTE BAG | 2 |
| JEWELLERY → (none) | 1 |
| JEWELLERY → CHUNKY,ETC ACC | 1 |
| JEWELLERY → ETC ACC | 1 |
| JEWELLERY → WP | 1 |
| JEWELLERY,PT → WP | 1 |
| JEWELLERY,SK → ETC ACC,SM,SUNGLASS | 1 |
| JEWELLERY,SK,SUMMER SHOES → CHUNKY | 1 |
| JEWELLERY,SP,UNSTRUCTURED BALLCAP → ETC ACC,SM,STRUCTURED BALLCAP | 1 |
| JEWELLERY,SUMMER SHOES → CHUNKY | 1 |
| JEWELLERY,TO → WINTER SHOES,WS | 1 |
| JEWELLERY,TS → SK | 1 |
| JP,UNSTRUCTURED BALLCAP → STRUCTURED BALLCAP,TO,WJ | 1 |
| KC → (none) | 1 |
| KC → TS | 1 |
| KEYRING → (none) | 1 |
| KEYRING → JEWELLERY | 2 |
| KP → CROSS BAG,TS | 1 |
| KP → CROSS BAG,TS,WP | 2 |
| KP,SM → CROSS BAG,SNEAKERS,SOCKS,TS,WP | 1 |
| KP,SUMMER SHOES,TOTE BAG → HOBO BAG,KC,WINTER SHOES | 1 |
| KP,TOTE BAG → CROSS BAG,SUNGLASS,TS,WP | 1 |
| KP,TOTE BAG → HOBO BAG,KC | 1 |
| KP,WS → JK,SNEAKERS,TS,WP | 1 |
| LG,SUMMER SHOES,TO → PT,TK | 1 |
| LG,TO → PT,TK | 2 |
| OP → SK,TO | 9 |
| OP → SM | 1 |
| OP,PT → HOBO BAG,TO,WP | 1 |
| OP,PT → TO,WP | 3 |
| OUTDOOR,TO → KP,RUNNER | 1 |
| OUTDOOR,TO → SUNGLASS,TK | 1 |
| OUTDOOR,WP → JEWELLERY,SNEAKERS | 1 |
| OUTDOOR,WP → SM,SNEAKERS | 1 |
| OUTDOOR,WP → SM,SNEAKERS,SUNGLASS | 2 |
| OUTDOOR,WP → SNEAKERS | 4 |
| POUCH → ETC ACC | 1 |
| POUCH → ETC BAG,VT | 2 |
| POUCH → TOTE BAG | 1 |
| POUCH → TOTE BAG,VT | 1 |
| PT → WP | 5 |
| PT,SOCKS → DP,JEWELLERY,TO | 1 |
| SK → ETC ACC,ETC BAG,SM | 1 |
| SK → ETC ACC,SM | 1 |
| SK → ETC ACC,SM,SUNGLASS | 3 |
| SK → HOBO BAG,OP | 1 |
| SK → KEYRING | 1 |
| SK → KEYRING,OP,TOTE BAG | 1 |
| SK → SM | 1 |
| SK,SUMMER SHOES,TOTE BAG,WS → MUFFLER,OP | 1 |
| SK,TO → ARM COVER,CHUNKY,MUFFLER,OP | 1 |
| SK,TO → OP | 1 |
| SK,TS → DS,WS | 1 |
| SK,WJ → HOBO BAG,JP,OP | 1 |
| SK,WS → ETC ACC,OP | 3 |
| SK,WS → JEWELLERY,OP | 1 |
| SK,WS → OP | 5 |
| SM → (none) | 1 |
| SM → ETC ACC,PT | 1 |
| SM → HOBO BAG,SP | 1 |
| SM → SK | 1 |
| SM → SP,TOTE BAG | 1 |
| SM,TOTE BAG → BUCKET BAG,SP | 1 |
| SM,TOTE BAG → HOBO BAG | 1 |
| SM,TOTE BAG → HOBO BAG,SP | 3 |
| SNEAKERS,UNSTRUCTURED BALLCAP → CROSS BAG,RUNNER,STRUCTURED BALLCAP | 1 |
| SOCKS → (none) | 1 |
| SP → DRESS SHOES,TO,WP | 1 |
| SP → OP | 1 |
| SP → WINTER SHOES,WP | 1 |
| SP → WP | 8 |
| SP,SUMMER SHOES → SUNGLASS,WINTER SHOES,WP | 2 |
| SP,SUMMER SHOES → WINTER SHOES,WP | 1 |
| SP,TO → OP | 1 |
| SP,UNSTRUCTURED BALLCAP → SM,STRUCTURED BALLCAP | 1 |
| SP,UNSTRUCTURED BALLCAP → STRUCTURED BALLCAP | 1 |
| STRUCTURED BALLCAP → JEWELLERY,SUNGLASS,UNSTRUCTURED BALLCAP | 3 |
| STRUCTURED BALLCAP → SUNGLASS,TS,UNSTRUCTURED BALLCAP | 1 |
| STRUCTURED BALLCAP → SUNGLASS,UNSTRUCTURED BALLCAP | 7 |
| STRUCTURED BALLCAP → UNSTRUCTURED BALLCAP | 1 |
| STRUCTURED BALLCAP,WP → SUNGLASS,UNSTRUCTURED BALLCAP | 1 |
| SUMMER SHOES → CHUNKY | 11 |
| SUMMER SHOES → CHUNKY,MUFFLER | 1 |
| SUMMER SHOES,TS → CHUNKY,TOTE BAG,WS | 1 |
| SUMMER SHOES,TS,WP → CHUNKY,SK,WS | 1 |
| SUNGLASS → WS | 1 |
| TO → (none) | 2 |
| TO → CHUNKY,TK,TOTE BAG | 1 |
| TO → ETC ACC,OP | 1 |
| TO → ETC ACC,TS | 1 |
| TO → KP,MASK,PT,SOCKS,SUMMER SHOES,SUNGLASS,TK | 1 |
| TO → OUTDOOR,TK | 2 |
| TO → PT,TK | 1 |
| TO → SUNGLASS,TK | 7 |
| TO → SUNGLASS,TK,TR | 1 |
| TO → SUNGLASS,TK,TR,TS,WINTER SHOES | 1 |
| TO → TK,WP | 1 |
| TO → VT | 4 |
| TO,TOTE BAG,WP → HOBO BAG,SP,TS | 5 |
| TO,WP → (none) | 1 |
| TO,WP → SK | 1 |
| TOTE BAG → BUCKET BAG | 6 |
| TOTE BAG → HOBO BAG | 3 |
| TOTE BAG → RUNNER | 1 |
| TOTE BAG,TS → ETC BAG,KP | 3 |
| TOTE BAG,TS → ETC BAG,KP,WP | 1 |
| TOTE BAG,WP → HOBO BAG,SP,SUNGLASS,TS | 2 |
| TOTE BAG,WP → HOBO BAG,SP,TS | 1 |
| TR → CHUNKY,JP | 1 |
| TR → JP | 3 |
| TS → DS,WS | 3 |
| TS → KP | 1 |
| TS → SUNGLASS,WS | 1 |
| TS → VT,WS | 1 |
| TS → WS | 7 |
| TS,WP → CHUNKY,SK,WS | 1 |
| TS,WP → JEWELLERY,SK,WS | 1 |
| TS,WP → SK,SUNGLASS,WS | 1 |
| TS,WP → SK,WS | 4 |
| UNSTRUCTURED BALLCAP → CROSS BAG,RUNNER,SOCKS,STRUCTURED BALLCAP | 1 |
| UNSTRUCTURED BALLCAP → STRUCTURED BALLCAP | 2 |
| VT → JEWELLERY,TO | 1 |
| VT → TO | 2 |
| WINTER SHOES → CHUNKY,HOBO BAG | 1 |
| WJ → CHUNKY,JP | 1 |
| WJ → CT | 3 |
| WJ → CT,HOBO BAG | 1 |
| WJ → CT,HOBO BAG,TO | 1 |
| WJ → ETC ACC,JP | 2 |
| WJ → JEWELLERY,JP | 1 |
| WJ → JP | 9 |
| WJ → JP,PT,TS | 1 |
| WJ → JP,TO | 3 |
| WJ → JP,TOTE BAG | 1 |
| WP → CHUNKY,OP | 1 |
| WP → DP | 5 |
| WP → DP,DRESS SHOES | 1 |
| WP → DP,DRESS SHOES,PT,TO | 1 |
| WP → DP,KP,SUNGLASS | 1 |
| WP → DP,RUNNER | 1 |
| WP → DP,SOCKS | 1 |
| WP → ETC ACC,PT | 1 |
| WP → ETC ACC,SM | 1 |
| WP → HOBO BAG | 1 |
| WP → HOBO BAG,SP,TS | 1 |
| WP → JEWELLERY,SK | 1 |
| WP → JEWELLERY,SK,SUNGLASS,WS | 1 |
| WP → PT | 5 |
| WP → SK | 7 |
| WP → SK,SUMMER SHOES | 1 |
| WP → SP,TS | 2 |
| WS → ETC ACC,JEWELLERY,OP | 1 |
| WS → ETC ACC,OP | 1 |
| WS → HOBO BAG,OP | 1 |
| WS → HOBO BAG,OP,SOCKS | 1 |
| WS → JEWELLERY,OP | 1 |
| WS → OP | 2 |
| WS → TO | 2 |
