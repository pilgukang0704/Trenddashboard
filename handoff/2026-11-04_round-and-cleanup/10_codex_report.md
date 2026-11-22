# 09 승인안 반영 — CSV 최초 관측 복원 및 기존 usage 재확인

- 상태: A_COMPLETE / B_APPROVAL_NEEDED
- 승인 원본: 09_claude_prompt.md
- 08의 넓은 변경안은 실행하지 않았다. 공통 safety gate와 signals 생성/검증 코드는 수정하지 않았다.
- B는 A 완료 후 기존 조건부 승인대로 진행한다.

## 수정 및 테스트

- `scripts/meta_forward_latest_lane.py`: known 응답은 이전·신규 관측을 JSONL에만 추가하고 CSV 행은 그대로 반환한다. known-only 응답에서 CSV 쓰기를 실행하지 않는다. 신규 게시물 저장 경로는 유지한다.
- `scripts/vlm_flow.py collect`와 forward lane에 명시적 `--review-unknown-usage` 전달 인자를 추가했다. collect-round의 기본 호출에는 전달하지 않는다. 공통 `wait_for_meta_api_safety_slot`은 변경하지 않았다.
- CSV 복원은 같은 forward helper의 오프라인 `--restore-known-csv`로 제한했다. 영향 계정·관측 일치·정확히 9개 게시물을 확인하고 CSV 원문을 백업한 뒤 복원했다. signals 검증 실패 시 CSV 원문으로 복구하는 경로를 둔다. JSONL은 수정하지 않는다.
- 스키마와 설계 문서에 대시보드는 CSV 최초 관측, Snowflake 반응 컬럼은 최신 관측이라는 차이를 명시했다.
- 테스트 총 57개 PASS: CSV/usage review 6, round/metric 8, Snowflake 27, DNS recovery 7, 기존 forward/usage pacing 9.
- 감사 2개 PASS: audit_meta_forward_latest.py, audit_meta_collection_policy.py.
- 실제 네트워크 없이 known-only main 경로의 CSV 바이트 보존과 flag 전달을 검증했다. DNS WAIT가 요청 전 state를 복원하면 다음 기본 safety gate를 통과하는 테스트도 PASS다.
- unknown usage는 flag 없이 기존처럼 거부되고, flag를 줘도 30분 경과·state 재확인 규칙이 적용되는 것을 검증했다.

## 실제 CSV 복원

- 결과: CSV_FIRST_OBSERVATIONS_RESTORED.
- 복원 행 수: 9. 서로 다른 게시물 ID 수: 9.
- 백업과 복원 보고: `data/processed/known_metric_csv_restore_20261104/`.
- 각 행은 JSONL의 해당 게시물 최초 관측과 일치한다.
- signals를 쓰지 않고 재계산해 기존 weekly·summary가 모두 같은 것을 확인했다(PASS).
- 추가 전용 JSONL 18관측은 보존했다. 이 복원에 Meta 요청은 없었다.

## 진행 포인터

- 저장된 2pplee 판정 그대로 base-check PASS: 전체 15장, reviewed 4장·no-fashion 1장·자동 skip 10장. 판정 JSON을 수정하지 않았다.
- finish-queue --resume: RESUMED. worker가 Base→S3→Detail을 마무리하는 중이다.
- `collect --account zi.fan_ --review-unknown-usage`를 1회 실행했다. finish worker의 store lock을 기다린 뒤 기존 gate를 통과했고 HTTP 200·COMPLETE였다. 반환 5게시물 중 신규 1게시물을 입고했다. 실제 usage는 3%, 이전 성공은 2%였다.
- `collect-round`를 `--round` 없이 1회 실행: STARTED, 남은 47계정(3/50 완료). 시작 직후의 과거 STOP 문구는 fresh status에서 해소됐다. 새 collector RUNNING·alive=true·error=null·3/50 완료, ch_amii Meta pacing 대기를 확인했다. 동일 시작 명령을 다시 실행하지 않았다.
- 2pplee `p0001_261104_120156`: 15에셋 FINISHED(앞 5장 직접 판정, 이후 10장 자동 skip).
- zi.fan_ `p0001_261104_123819`: 신규 1에셋 직접 열람·Base+Detail 저장, finish-queue QUEUED. 다음은 wait다. 미저장 판정은 없다.

## 라운드 진행 추가

- zi.fan_ `p0001_261104_123819`: FINISHED 확인.
- myname_hana `p0001_261104_125204`: 24에셋, 직접 10장·자동 skip 14장. 게시물마다 Base+Detail 저장, 분류 경로 오류 수정 후 finish-queue QUEUED.
- tiissue `p0001_261104_130131`: 54에셋, 직접 20장·자동 skip 34장. 4게시물별 원본 열람·저장 완료, finish-queue 검사 PASS·QUEUED.
- 이 두 패키지의 미저장 판정은 없다. 공개 릴리스 및 라운드 Snowflake 동기화는 아직 실행하지 않았다. B는 A 완료 뒤 진행한다.

## 라운드 진행 추가 2

- sora_pppp `p0001_261104_130903`: 28에셋, 직접 10장·자동 skip 18장. 두 게시물 판정 저장, 카디건 길이 축을 보완하고 검사 PASS·QUEUED.
- nnnyr_ `p0001_261104_131651`: 12에셋, 직접 5장·자동 skip 7장. 검사 PASS·QUEUED.
- u.b1n `p0001_261104_132238`: 18에셋, 직접 6장·자동 skip 12장. 두 게시물 판정 저장, 검사 PASS·QUEUED.
- misochu `p0001_261104_133311`: 36에셋, 직접 13장·자동 skip 23장. 다섯 게시물별 저장, no-fashion 상태 문자열을 수정한 뒤 검사 PASS·QUEUED.
- 위 네 패키지의 미저장 판정은 없다. 마지막 next의 지시에 따라 `wait` 실행 중이다. 마지막 큐 출력은 u.b1n 실행 중, misochu 대기다.
- 후속 wait에서 finish queue가 queued=0/running=null/halted=null로 모두 종료됐다. collector는 alive=true/error=null, 12/50 완료, hyoiimm Meta pacing 대기였다. next대로 wait를 다시 실행했다.
- 추가 전용 관측 JSONL 읽기 전용 확인: 총 84관측, 42게시물, 이 중 42게시물이 2개 이상의 서로 다른 관측 시각을 가진다. Snowflake 라운드 동기화는 아직 실행 전이다.

## 라운드 진행 추가 3

- hyoiimm `p0001_261104_140256`: 44에셋, 직접 15장(패션 14·비패션 1)·자동 skip 29장. 게시물별 원본 열람·Base+Detail 저장, 용어 키와 비착용 코트 제외 수정 후 base-check PASS·finish-queue QUEUED. 미저장 판정은 없다.
- next에 따라 2ppi를 포함한 `base-prepare --all` 실행 중이다. collector의 정상 store lock 해제를 기다리고 있다.
- B 읽기 전용 조사: j876my S3 미보관 359장은 74게시물이며 기존 수집 원문의 40페이지(17~56)에 모두 대응한다. ahspirin 1,060장 복구 36페이지와 합하면 Meta 재조회는 최소 76회다. 03의 60회 승인 한도를 넘으므로 A 완료 후 구체 계획을 보고하고 추가 승인 전 B Meta 호출을 중지한다. B 패키지·store·S3 쓰기 및 코드 변경은 실행하지 않았다.

## 라운드 진행 추가 4

- 2ppi `p0001_261104_140842`: 17에셋, 직접 6장·자동 skip 11장. 원본 재확인 후 가시성별 confidence와 데님 셔츠 경로를 수정, 검사 PASS·QUEUED.
- ririri.xx `p0001_261104_141327`: 35에셋, 직접 10장(패션 9·비패션 1)·자동 skip 25장. 게시물별 저장, 검사 PASS·QUEUED.
- kkyeongeun_ `p0001_261104_141912`: 16에셋, 직접 10장·자동 skip 6장. 게시물별 저장, 잘못 입력한 용어 namespace를 후보 원문에 맞춰 수정, 검사 PASS·QUEUED.
- 위 세 패키지의 미저장 판정은 없다. `base-prepare --all`은 ririri.xx finish worker의 정상 store lock 해제를 기다리고 있다. 다음 신규 페이지는 bbird.silver다. 릴리스·라운드 Snowflake 동기화는 아직 실행 전이다.

## 라운드 진행 추가 5

- bbird.silver `p0001_261104_142657`: 12에셋, 직접 5장(패션 3·비패션 2)·자동 skip 7장. 검사 PASS·QUEUED. 인쇄물·전시물은 비패션 처리했다.
- xgyeon `p0001_261104_143423`: 16에셋, 직접 5장·자동 skip 11장. 검사 PASS·QUEUED.
- _yeeyeon `p0001_261104_144135`: 5에셋 직접 판정, 검사 PASS·QUEUED. 초상 사진의 화면 밖 부분에는 NOT_VISIBLE 근거를 기록했다.
- goxnniee `p0001_261104_144819`: 13에셋, 직접 7장·자동 skip 6장. 세 게시물별 저장, 용어 키 수정 후 검사 PASS·QUEUED.
- 위 네 패키지의 미저장 판정은 없다. next에 따라 `base-prepare --all` 실행 중이며 xgyeon finish worker의 정상 store lock을 기다린다. 다음 신규 페이지는 mlnhe다. 날짜가 11/05로 넘어가도 현재 라운드는 2026-11-04를 유지한다.

## 라운드 진행 추가 6

- mlnhe `p0001_261104_145720`: 15에셋, 직접 10장(패션 7·비패션 3)·자동 skip 5장. 두 게시물별 저장, 검사 PASS·QUEUED. 미저장 판정은 없다.
- 마지막 큐 출력은 goxnniee 실행 중, mlnhe 대기이며 halted=null이다. next 지시에 따라 `wait` 실행 중이다.
- 로컬 추가 전용 관측 JSONL 읽기 전용 확인: 150관측·75게시물. 75게시물 모두 서로 다른 관측 시각이 2개 이상이다. Snowflake 실제 확인은 라운드 종료·live verify 이후 1회 동기화에서 한다.

## 7. 라운드 진행 — __fosa (2026-11-05 KST)
- __fosa p0001_261104_150857: 원본 20장 중 앞 5장 직접 확인 및 Base+Detail 저장, 15장 carousel limit 제외. base-check PASS, finish-queue QUEUED.
- mlnhe와 goxnniee 후속 큐가 비어 __fosa worker가 새로 시작됨. 다음: base-prepare --all → ahspirin p0001_261104_152030. 공개 릴리스/라운드 Snowflake 동기화는 아직 실행하지 않음.

## 8. 라운드 진행 — ahspirin / jjjohnnyeey (2026-11-05 KST)
- __fosa FINISHED 확인. goxnniee, mlnhe도 FINISHED.
- ahspirin p0001_261104_152030: 17장 중 5장 직접 확인(3 reviewed, 2 no_fashion), 12 skip. base-check PASS → finish-queue QUEUED.
- jjjohnnyeey p0001_261104_152744: 13장 중 5장 직접 확인(4 reviewed, 1 no_fashion), 8 skip. mini_length 용어 표기 3곳 수정 후 finish-queue 검사 통과, QUEUED.
- next: wait. 비정상 STOP 없음. 릴리스/라운드 Snowflake 동기화는 미실행.

## 9. 라운드 진행 — blossomh_ / douneo (2026-11-05 KST)
- blossomh_ p0001_261104_153636: 20장 중 5장 직접 판정, 15 skip. finish-queue 검사 통과, QUEUED. douneo 등록 시 이전 worker 큐가 비어 완료됨 확인.
- douneo p0001_261104_154319: 16장 중 5장 직접 판정, 11 skip. confidence templated JSON 오류로 원본 5장 재확인. 콜라주 패널을 별도 파일처럼 센 판정 대응 오류도 생산 반영 전에 수정(파일 2 collage, 3 raised pose, 4 floor close-up, 5 standing). 부위별 가시성에 따라 확신도 수정 후 finish-queue 검사 통과, QUEUED.
- 마지막 wait 결과 수집 25/50, collector alive, error null. next: wait. 공개 릴리스/라운드 Snowflake 동기화 미실행.

## 10. 라운드 진행 — _kimyeji / eun31_ch (2026-11-05 KST)
- _kimyeji p0001_261104_155222: 37장 중 16장 직접 판정(패션 15·비패션 1), 21 skip. exclusions와 oversized 용어 namespace 수정 후 검사 PASS·QUEUED.
- eun31_ch p0001_261104_155915: 21장 중 6장 직접 판정, 15 skip. turtle_neck 용어 표기 수정 후 검사 PASS·QUEUED. 미저장 판정 없음.

## 11. 라운드 진행 — wangsubim / cha_e_0 (2026-11-05 KST)
- _kimyeji FINISHED 확인. wangsubim p0001_261104_160357: 1장 직접 판정, 검사 PASS·QUEUED.
- cha_e_0 p0001_261104_160842: 19장 중 7장 직접 판정(패션 6·비패션 1), 12 skip. 검사 PASS·QUEUED. 미저장 판정 없음.
- 당시 JSONL 읽기 전용 확인: 216관측·108게시물, 모두 서로 다른 관측 시각이 2개 이상. 공개 릴리스·라운드 Snowflake 동기화 미실행.
## 12. 라운드 진행 — jungha.0 / hoiinni (2026-11-05 KST)

- jungha.0 p0001_261104_162049: 2장 직접 확인·저장, 검사 PASS·QUEUED.
- hoiinni p0001_261104_162710: 32장 중 15장 직접 확인(패션 14·비패션 1), 17 skip. 신뢰도 편중 오류로 15장 재열람, 가시성과 각도에 따른 확신도 수정 후 검사 PASS·QUEUED. 미저장 판정 없음.
- next: base-prepare --all. 수집기 bywonyy의 정상 store lock 해제를 기다리는 중. 공개 릴리스·라운드 Snowflake 동기화 미실행.

## 13. 라벨링 계속
- gosomimi p0001: 14장, 직접 판정 7장·자동 건너뜀 7장. 후보 분류 경로 수정 후 finish-queue 검증 PASS, QUEUED.
- bywonyy p0001: 73장, 직접 판정 21장·자동 건너뜀 52장. RUNNER·TS·WS 경로 수정 후 finish-queue 검증 PASS, QUEUED.

- bywonyy p0002: 17장, 직접 판정 7장·자동 건너뜀 10장. pleated_trousers 용어와 데님 셔츠 DR 경로 수정 후 finish-queue 검증 PASS, QUEUED. next: base-prepare --all. 두 페이지의 미저장 판정 없음.

### 추가 라벨링 진행
- j876my p0001_261104_165312: 13장, 직접 9장·자동 건너뜀 4장. Base 검증 PASS, 완료 큐 등록.
- ofsobe p0001_261104_165756: 11장, 직접 5장·자동 건너뜀 6장. Base 검증 PASS, 완료 큐 등록.
- leerian__ p0001_261104_170449: 직접 대상 15장 판정 저장. ofsobe 정상 완료 작업의 store lock 해제 후 검증 대기.
- leerian__ p0001_261104_170449: 56장(직접 15장: 패션 14·비패션 1, 자동 건너뜀 41장), Base 검증 PASS, 완료 큐 등록. 통제 용어 경로 오류만 수정했고 validator 변경 없음.
- umu131__ p0001_261104_171314: 1장 직접 판정, PASS → QUEUED.
- jindamiin p0001_261104_172001: 12장(직접 판정 5 / 캐러셀 제외 7), PASS → QUEUED.
- jisoo39 p0001_261104_173720: 69장(직접 판정 20 / 캐러셀 제외 49), PASS → QUEUED. 허용 용어 및 canonical Base 경로를 판정 JSON에서 수정.
- b__loved_ p0001_261104_174541: 10장(직접 5장: 패션 4·비패션 1 / 자동 제외 5), PASS → QUEUED.
- avecqmour p0001_261104_175222: 28장(직접 11장: 패션 9·비패션 2 / 자동 제외 17), 허용 용어·분류 경로 수정 후 PASS → QUEUED.

- bemyoung p0001: 32장 중 12장 직접 판정(패션 9·비패션 3), 캐러셀 제한 20장. finish-queue QUEUED.

- surfinyou p0001: 20장 중 5장 직접 판정(패션 3·비패션 2), 제한 15장. finish-queue QUEUED.
- yulriee p0001: 2장 직접 판정, 목 부분 가림 사유 보완 후 검사 통과·finish-queue QUEUED.

- 1017kk p0001: 15장 중 5장 직접 판정(패션 4·비패션 1), 제한 10장. finish-queue QUEUED.
- 1yeah_silver p0001: 16장 중 7장 직접 판정, 제한 9장. 가디건 길이 가림 사유 보완 후 검사 통과·finish-queue QUEUED.

- _s_hj p0001: 9장 중 5장 직접 판정(패션 4·비패션 1), 제한 4장. finish-queue QUEUED.
- noa.kkk p0001_261104_185007: 46장 중 앞 5장 규칙 직접 판정 15장(착장 13 / 비착장 2), 31장 자동 제외. Base+Detail 검사 PASS 후 QUEUED. palazzo pants의 Base 경로 WP 2행 수정.

## A 라운드 마감 완료
- fresh status: 2026-11-04 수집 50/50 COMPLETE, collector DONE/error=null. accounts_with_scoped_work={}, open_pages=[], open_detail_packages=[], legacy transaction 없음, finish queue queued=0/running=null/halted=null.
- next: refresh round 2026-11-04 collected (50/50): release once for the whole round if not yet published.
- 마지막 noa.kkk를 포함한 모든 판정·Base·S3·Detail 완료. 미저장 판정 없음. 통합 릴리스 1회 진행.

## Push 전 diff 요약
- dashboard-only 갱신 및 build READY, local validator PASS.
- 공개본: 50계정·3,850게시물·39,270에셋. 직전 3,751게시물·38,267에셋 대비 +99게시물·+1,003에셋. 누락 계정·삭제 게시물 없음.
- index.html, release_report.json, core와 월별 JSON 12개 교체(총 15개 Git 변경 항목). 기존 3,751게시물은 _o 정렬값만 변경, 원 내용·라벨·반응 수치는 모두 동일.
- 공개 시작 범위 2026-08-03 유지. 빌더 기존 baseline 보존 정책 유지. 이 요약을 채팅과 파일로 push 전에 보고함.
- 커밋 메시지: 최신화 라운드 2026-11-04 반영 (전 계정).

## A 릴리스·Snowflake 완료 (2026-11-05 KST)
- 통합 커밋: 3f8d2e86fbd6e4505dca3c66d1cf1d023493dfd7. 승인 메시지 그대로 커밋·push 완료, 원격 main 일치 및 pages_release clean 확인.
- 첫 live verify는 WAIT_DEPLOY(이전 배포)였고 반영 대기 뒤 LIVE_BYTES_PASS. index 및 데이터 JSON 12개 전체 바이트 일치. 증빙 data/review/vlm/refresh_20261104_live.json.
- 실행 직전 fresh status에서 finish/commit·열린 패키지 없음 재확인 후 round 동기화를 정확히 1회 실행.
- Snowflake SYNCED: IG_TREND_POST upsert/total 4,051행, IG_TREND_ITEM upsert/total 157,580행. 두 테이블 delete=0. source와 total 일치.
- 동기화 검증 PASS: PK 고유성, 제어 용어, 원본 key/URL, 금지 값 부재, 공개본 아이템 multiset, 이미지 수 분할 모두 통과. 공개본 50계정·3,850게시물·39,270에셋과 일치.
- METRICS_HISTORY 2건 이상: Snowflake 161게시물. 로컬 JSONL 322관측·161게시물 모두 서로 다른 관측 시각 2개 이상이며 DB 검증과 일치.
- 동기화 보고: outputs/snowflake_sync/20261105_041724.json. WAIT_STORE_CHANGED·shrink 우회·GRANT·다른 계정 사용 없음. 09 승인 사항 밖의 설계 차이 추가 발견 없음.
- A 완료. B 최소 API 76회가 03의 승인 한도 60회를 초과하므로 11_codex_plan.md에 APPROVAL_NEEDED로 구체 계획을 작성하고 B 실행 전에 중지함.
- docs/REBOOT_HANDOFF.md를 A 완료·B 승인 대기로 최신화. A 수집·릴리스·round 동기화 반복 금지.
