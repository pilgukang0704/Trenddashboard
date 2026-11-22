# 손상 근거 보정 진행 보고
- 작성: codex, 2026-11-16 KST
- 상태: DONE (04 비교 PASS, Snowflake 반영·조회 완료; 승인된 2자산 제외)
- 이전 파일: 01_claude_prompt.md

25계정·434자산의 근거 보정과 Snowflake 반영을 완료했다. 승인된 제외 2자산은 그대로 유지했다. 04 지시에 따라 배포 당시 HTML payload와 현재 빌드를 직접 비교하여 근거 3필드·생성 시각 2필드 외 차이가 0임을 확인했고, Snowflake adhoc 1회 반영과 읽기 전용 조회까지 통과했다. 이전 STOP 기록은 경과 기록으로 보존했다. 기존 미커밋 변경은 유지했다.

## 진행

- 0단계: 전용 `--amend --evidence-repair` 경로와 판정 불변·손상 문구 차단 검사를 구현했다. 수정 파일은 `scripts/vlm_flow.py`, `scripts/workflow_proposal_compiler.py`, `scripts/test_vlm_flow_evidence_repair.py`다.
- 대상 목록: `targets.json`, 25계정·436자산·36패키지·손상 문자열 7,558개. 지시의 캐러셀 6장째 이후 제외 규칙에 따라 151자산은 범위 제외하고 첫 5장 내 285자산을 보정한다. 최신 소유 패키지만 선택하며, 패키지의 정상 자산과 다른 패키지로 넘어간 자산은 새 보정 범위에 넣지 않는다.
- 테스트: 최종 코드 기준 `tests/` 154개 및 관련 scripts 테스트 34개, 합계 188개 PASS. 전용 테스트는 8개이며 일반 모드 회귀, 범위 제한, 노트 축 보존 검사를 포함한다.
- xgyeon | `detail_20261116_102249` | 5자산·근거 40문장·노트 4문장 | COMMITTED, pipeline·engine·policy PASS.
- xgyeon 시범 후 운영 Detail의 손상 문자열은 0개다.
- 1017kk | `detail_20261116_102833` | 5자산·근거 38문장·노트 11문장 | COMMITTED, pipeline·engine·policy PASS.
- 1yeah_silver | `detail_20261116_103349` | 5자산·근거 42문장·노트 13문장 | COMMITTED, pipeline·engine·policy PASS.
- __fosa | `detail_20261116_103743` | 1자산·근거 6문장·노트 2문장 | COMMITTED, pipeline·engine·policy PASS.
- _kimyeji | `detail_20261116_104152` | 15자산·근거 72문장·노트 23문장 | COMMITTED, pipeline·engine·policy PASS.
- _yeeyeon | `detail_20261116_104739` | 5자산·근거 27문장·노트 6문장 | COMMITTED, pipeline·engine·policy PASS.
- ahspirin | `detail_20261116_105302` | 9자산·근거 57문장·노트 18문장 | COMMITTED, pipeline·engine·policy PASS.
- b__loved_ | `detail_20261116_105653` | 4자산·근거 18문장·노트 13문장 | COMMITTED, pipeline·engine·policy PASS.
- bemyoung | `detail_20261116_110002` | 8자산·근거 46문장·노트 5문장 | COMMITTED, pipeline·engine·policy PASS.
- blossomh_ | `detail_20261116_110404` | 5자산·근거 29문장·노트 6문장 | COMMITTED, pipeline·engine·policy PASS.
- bywonyy | `detail_20261116_110725` | 16자산·근거 84문장·노트 18문장 | COMMITTED, pipeline·engine·policy PASS.
- bywonyy | `detail_20261116_111506` | 6자산·근거 32문장·노트 18문장 | COMMITTED, pipeline·engine·policy PASS.
- ch_amii | `detail_20261116_111858` | 5자산·근거 37문장·노트 24문장 | COMMITTED, pipeline·engine·policy PASS.
- cha_e_0 | `detail_20261116_112226` | 5자산·근거 45문장·노트 10문장 | COMMITTED, pipeline·engine·policy PASS.
- 최종 코드 기준 테스트: `tests/` 154개 + 관련 scripts 테스트 34개 = 188개 PASS. 일반 컴파일의 기존 Base 근거 투영 동작도 유지됨을 검증했다.
- 공개 데이터 해시는 운영 스토어를 읽기 전용으로 실제 빌드해 보관했다. 자동 생성 시각인 `meta.generated_at_kst`, `design_signals.generated_at_utc` 두 필드만 제외한 내용 해시를 사용하며 초기 미정규화 해시도 보존했다. 시범 커밋 이전 백업을 읽어 동일한 보정 전 기준을 만들었다. 원본 공개 HTML·공개 데이터 파일 해시도 별도로 보관했다.
- cha_e_0 | `detail_20261116_112600` | 16자산·근거 100문장 | COMMITTED, pipeline·engine·policy PASS.
- cha_e_0 | `detail_20261116_113247` | 7자산·근거 39문장 | COMMITTED, pipeline·engine·policy PASS.
- cha_e_0 | `detail_20261116_113618` | 6자산·근거 43문장 | COMMITTED, pipeline·engine·policy PASS.
- douneo | `detail_20261116_113938` | 9자산·근거 51문장 | COMMITTED, pipeline·engine·policy PASS.
- eun31_ch | `detail_20261116_114334` | 6자산·근거 50문장 | COMMITTED, pipeline·engine·policy PASS.
gosomimi / detail_20261017_065831 -> detail_20261116_114712 / 23 assets / PASS, DETAIL_COMMITTED; decisions unchanged.
gosomimi / detail_20261017_074442 -> detail_20261116_115539 / 13 assets / PASS, DETAIL_COMMITTED; 20 carousel-limit exclusions untouched.
hoiinni / detail_20261116_115957 (redo_of detail_20261013_053732) / 12 assets, 36 items / PASS, DETAIL_COMMITTED, validators 0/0/0.
hoiinni / detail_20261116_120518 (redo_of detail_20261101_130315) / 7 assets, 69 items / PASS, DETAIL_COMMITTED, validators 0/0/0.
hoiinni / detail_20261116_120906 (redo_of detail_20261104_164647) / 9 assets, 50 items / PASS, DETAIL_COMMITTED, validators 0/0/0.

## 중단 결과

이 절은 03 승인 전 중단 시점의 기록이다. 아래 재개 기록이 현재 상태다.

- 완료: 17계정, 24패키지, 202자산, item evidence 1,177문장 작성·커밋. 각 문장은 컴파일 시 visible_evidence와 separation_evidence에 각각 투영된다. 노트도 이미지에 근거해 영어로 복구했다. 각 커밋의 판정 불변 검사와 pipeline·engine·policy 검증은 통과했다.
- 현재 패키지: `data/review/vlm/jisoo39/detail_20261116_121249` (원본 `detail_20261016_032756`). 13자산 모두 원본 이미지를 다시 열고 91개 item의 evidence 및 notes를 저장했으나 커밋하지 않았다. 캐러셀 제한으로 제외된 27자산은 열거나 수정하지 않았다.
- 실제 실패: `detail-check`가 자산 `18020443580876181`, item `asset_18020443580876181_piece_02`에서 기존 Apparel 착용 validator에 의해 FAIL했다. 이미지에서 회색 후디는 허리에 묶여 있으며 semantic evidence도 이를 그대로 기술했다. 오류는 Apparel을 tied/draped/held 등 비착용 상태로 기술했다는 것이다.
- 이 item의 기존 판정은 `design_type.top_shirt.hoodie` 0.88, 기존 HD base_fix다. 이번 지시는 판정·base_fix 불변을 요구한다. 보이는 비착용 상태를 숨기는 문장으로 바꾸거나 validator를 완화하지 않았다. 이 충돌을 해결하려면 기존 판정 보정 또는 해당 자산의 명시적 범위 제외가 필요하다. 현재 승인 범위에서는 수행하지 않았다.
- 미완료: 12패키지·83자산(현재 13자산 포함). 이미지 부재로 건너뛴 자산은 없다. 최초 범위 제외 151자산은 유지한다.
- 3단계 전체 잔여 손상 집계·전체 판정 해시 비교·최종 공개 빌드 해시 비교는 미실행이다. 패키지별 불변 검증 통과를 전체 최종 검증 완료로 간주하지 않는다.
- 4단계 Snowflake dry-run·adhoc 동기화·라이브 확인은 모두 미실행이다. 공개 재배포, S3 publish, GitHub push, pages_release 변경은 수행하지 않았다.
- 새 status의 next: `finish Detail package data/review/vlm/jisoo39/detail_20261116_121249 (fill semantic.json -> detail-check -> detail-commit)`. 수집·finish 큐는 비어 있으며 수집 라운드는 DONE이다. 중단 패키지를 해결하기 전 next의 커밋을 실행하지 않는다.

## 03 승인 후 재개

- 자산 `18020443580876181`은 이번 보정에서 제외한다. 후속: 허리에 묶은 옷이 착용 hoodie로 라벨링돼 있음(판정 수정 필요). 이번 작업에서는 고치지 않는다.
- `detail-check` / `detail-commit`의 보정 전용 `--skip-asset` 옵션을 추가했다. manifest에 제외 자산과 전체 운영 레코드의 기준값을 기록하고, 후보 생성 및 실제 commit 검증 안에서 제외 레코드의 UTF-8 직렬화 바이트가 같은지 비교한다. 불변 판정 검사는 제외 자산에도 유지한다.
- 제외 기능 추가 후 전용·문자 손상 테스트 16개 및 `tests/` 154개 PASS. jisoo39 나머지 12자산·84 items detail-check PASS. commit 진행 중이다.
- 03에 따라 기존 캐러셀 6장째 이후 151자산도 앞 5장 범위가 끝난 뒤 복구한다. 신규 판정·item 추가는 하지 않는다.
jisoo39 / detail_20261116_121249 / 12자산·근거 84문장 / DETAIL_COMMITTED, validator 0/0/0. 제외 자산 18020443580876181 전체 레코드 바이트 동일 검증 PASS.
jungha.0 / detail_20261116_123802 / 2자산·근거 19문장 / DETAIL_COMMITTED, validator 0/0/0.
- kkyeongeun_ / detail_20261116_124114 / 앞 5장 범위 12자산·50아이템 증거 복구 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- kkyeongeun_ / detail_20261116_124816 / 앞 5장 범위 2자산·18아이템 증거 복구 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- leerian__ / detail_20261116_125109 / 앞 5장 범위 10자산·57아이템 증거 복구 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- misochu / detail_20261116_125548 / 앞 5장 범위 8자산·70아이템 증거 복구 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- misochu / detail_20261116_130035 / 앞 5장 범위 3자산·30아이템 증거 복구 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- mlnhe / detail_20261116_130408 / 앞 5장 범위 1자산·3아이템 증거 복구 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- ririri.xx / detail_20261116_130712 / 앞 5장 범위 1자산·근거 3문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- 제외 추가: ririri.xx 자산 `18617658439002790`. 기존 신뢰도 분포가 현행 semantic_guard의 과도한 0.99 반복 검사와 충돌한다. 판정을 바꾸거나 검사를 완화하지 않고 03 지시에 따라 제외했다. 전체 운영 레코드 바이트 동일 검증 PASS. 후속: 기존 신뢰도 판정 별도 검토 필요.
- wangsubim / detail_20261116_131207 / 앞 5장 범위 10자산·근거 66문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- 컴파일 손상 검사를 01 지시의 근거·노트 3필드(evidence/separation/notes)에 정확히 한정했다. 보정 대상이 아닌 기존 region 문자열은 수정하지 않고 판정 불변 검사로 계속 보호한다. 회귀 테스트 추가 후 관련 17개 PASS.
- wangsubim / detail_20261116_131650 / 앞 5장 범위 19자산·근거 149문장 / PASS, DETAIL_COMMITTED, validator 0/0/0. 기존 tests/ 154개도 PASS.
- wangsubim / detail_20261116_132327 / 앞 5장 범위 1자산·근거 4문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- 앞 5장 범위 완료: 25계정·36패키지, 285대상 중 283자산 보정, 2자산 제외. 이어서 캐러셀 후반 151자산을 진행한다.
- 캐러셀 후반 보정 모드 추가: 최신 보정 패키지에서 원 판정 패키지를 추적하고, 이미 운영에 존재하며 원 판정과 일치하는 후반 자산만 선택한다. 신규 자산·아이템 추가는 거부하고 carousel_skipped는 유지한다. 관련 테스트 20개, 기존 tests/ 154개 PASS.
- cha_e_0 / detail_20261116_132734 / 캐러셀 후반 5자산·근거 51문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- cha_e_0 / detail_20261116_133330 / 캐러셀 후반 7자산·근거 37문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- douneo / detail_20261116_133720 / 캐러셀 후반 17자산·근거 127문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- gosomimi / detail_20261116_134352 / 캐러셀 후반 16자산·근거 101문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- gosomimi / detail_20261116_135131 / 캐러셀 후반 20자산·근거 69문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- hoiinni / detail_20261116_135812 / 캐러셀 후반 7자산·근거 25문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- jisoo39 / detail_20261116_140320 / 캐러셀 후반 27자산·근거 195문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- misochu / detail_20261116_141243 / 캐러셀 후반 15자산·근거 117문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- ririri.xx / detail_20261116_142020 / 캐러셀 후반 5자산·근거 22문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- wangsubim / detail_20261116_142352 / 캐러셀 후반 13자산·근거 82문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- wangsubim / detail_20261116_142944 / 캐러셀 후반 19자산·근거 121문장 / PASS, DETAIL_COMMITTED, validator 0/0/0.
- 2단계 완료: 앞 5장 283자산·근거 1,730문장, 캐러셀 후반 151자산·근거 947문장. 총 434자산 보정, 제외 2자산. 3단계 전체 검증을 진행한다.

## 최종 결과 — STOP

- 보정 완료: 25계정, 기존 36패키지에 대한 앞 5장 보정 36회와 후반 보정 11회, 총 47회 DETAIL_COMMITTED. 모든 커밋의 pipeline·engine·policy validator는 PASS다.
- 앞 5장: 대상 285자산 중 283자산·1,730아이템 보정. 저장 결과 근거 1,730문장, 노트 445문장이다.
- 캐러셀 6장째 이후: 기존 판정이 있던 151자산·947아이템 전부 보정. 저장 결과 근거 947문장, 노트 163문장이다. 신규 자산·아이템을 추가하지 않았다.
- 합계: 434자산·2,677아이템. item당 새 근거 1문장이 visible_evidence와 separation_evidence 양쪽에 반영되어 근거 필드 문자열은 5,354개, 저장된 노트 문자열은 608개다.
- 제외 1: jisoo39 `18020443580876181` — 허리에 묶인 회색 상의가 착용 hoodie로 판정되어 있다. 별도 판정 검토 필요. 이번에는 깨진 근거까지 포함한 전체 운영 자산 레코드를 그대로 유지했다.
- 제외 2: ririri.xx `18617658439002790` — 기존 신뢰도 반복이 현행 0.99 분포 검사와 충돌한다. 별도 신뢰도 검토 필요. 이번에는 전체 운영 자산 레코드를 그대로 유지했다.
- 0단계 최종 검증: 전용 보정·손상 문구 관련 테스트 20개와 기존 tests/ 154개 PASS. 수정 범위는 위에 기재한 helper 2파일과 전용 테스트 파일이다.

### 3단계 검증

1. 운영 Detail 전체 손상은 위 제외 2자산의 8아이템에만 남았다. visible_evidence 16개, separation_evidence 8개, uncertainty_notes 2개, 총 26개 문자열이다. 대상 목록의 최초 7,558개 중 7,532개 손상 문자열이 해소되었다. 제외 밖 잔여 손상은 0이다.
2. targets.json의 대상 436자산 모두 판정 해시가 기준값과 일치했다. 비교는 instances에서 허용된 근거·노트 필드만 제외하고 UTF-8 정규 JSON으로 수행했다. 제외 2자산은 manifest에 고정된 전체 레코드 바이트 해시도 일치했다. Base 스토어 파일 해시도 기준값과 같다.
3. 공개 데이터를 `build_dashboard_payload(..., persist_classifications=False)`로 읽기 전용 빌드했다. 기준과 동일하게 `meta.generated_at_kst`, `design_signals.generated_at_utc` 두 생성 시각만 제외했다. 내용 해시는 **불일치**다.
   - 기준: `2bc7fde63d25b7ead7a02eae256d191fc4a466cde163a53bacef7689ebc0e378`
   - 현재: `7a3435dcc06c9c2570eeae2c246b8b9aa2345b3adc35e3bbd3834677b90c5089`
   - 01 지시의 공개 데이터 해시 불일치 STOP 조건을 적용했다. 원인은 아직 확정하지 않았다. 기준을 다시 고정하거나 추가 필드를 제외해 통과시키지 않았다.
4. 실제 pages_release의 공개 데이터 12파일과 index.html은 보정 전 파일 해시와 모두 같다. 배포는 실행하지 않았다.
5. 운영 수량 유지: POST 4,376 / assets 45,966 / ITEM 171,399 / Design 149,478 / 추세 적격 Design 148,575 / attributes 405,527.

### Snowflake 및 다음 작업

- Snowflake dry-run·adhoc 반영·반영 후 조회는 모두 미실행이다. 공개 빌드 내용 차이를 먼저 설명하고 STOP을 해소해야 한다.
- 최종 fresh status: open_pages 0, open_detail_packages 0, legacy transaction 0, finish queue queued 0·running 없음·halted 없음. 2026-11-16 refresh round는 DONE, 50/50이다.
- status next: `refresh round 2026-11-16 collected (50/50): release once to S3 for the whole round if not yet published (local commit, no push)`.
- 이 라운드의 공개 배포는 이번 보정 이전에 이미 완료된 상태이며, 이번 지시에서는 재배포가 금지되어 있다. 해당 조건부 next를 재실행하거나 새 수집을 시작하지 않았다.
- 재개 시: 공개 빌드 내용 해시 차이 조사 → 허용된 판정·공개 내용 불변 검증 → Snowflake dry-run의 POST 4,376·ITEM 171,399·delete 0 확인 → adhoc 1회 → 읽기 전용 잔여 손상 및 행 수 확인. 현재는 STOP 상태다.

## 04 지시 재개 기록

- 이전 STOP 절은 04 재개 전의 기록이다. 아래가 현재 진행 상태다.
- `trend_dashboard.html`의 `dashboard-data` JSON을 읽었다. 기준 생성 시각은 2026-11-16T16:54:01+09:00이며 게시물은 4,376개다.
- 현재 운영 스토어를 같은 `build_dashboard_payload(..., persist_classifications=False)`로 읽기 전용 빌드했다. 두 payload에서 `meta.generated_at_kst`, `design_signals.generated_at_utc` 및 각 `posts[].assets[].design_instances[]`의 `visible_evidence`, `separation_evidence`, `uncertainty_notes`만 제외했다.
- 전체 구조 직접 비교 결과 **차이 0, PASS**. 정규 JSON SHA-256은 양쪽 모두 `111b2061fbeb33e548f4cd846503bc4913306affe3e0bfa7fe39f39f434284f3`이다. 01의 근거 필드 부재 전제가 잘못되어 이전 전체 payload 해시가 달라졌음을 직접 확인했다. targets.json의 기존 기준값은 변경하지 않았다.
- 비교 전후 `trend_dashboard.html` 파일 해시가 같고, pages_release 공개 데이터 12파일·index.html도 기존 기준과 모두 같다. 파일을 다시 쓰거나 재배포하지 않았다.
- fresh status에서 열린 Base/Detail·legacy transaction·finish queue는 없다. 4단계 dry-run을 진행한다.
- Snowflake dry-run `20261116_235251`: DRY_RUN_PASS. 소스 POST 4,376 / ITEM 171,399, 보고된 delete는 양쪽 0이다. PK·통제어·보관 키/URL·공개 범위 검증 모두 PASS. 이 dry-run은 DB 미접속이며 total은 null, 위 수량은 source다. 실제 total과 delete는 이어지는 adhoc 결과에서 확인한다.
- Snowflake `--kind adhoc`을 **1회** 실행했다. `--allow-shrink`는 사용하지 않았다. `20261116_235413` 결과 SYNCED, validation PASS.

## 최종 요약 — DONE

- 25계정·434자산 보정 완료: 앞 5장 283자산·근거 1,730문장, 기존 캐러셀 후반 151자산·근거 947문장. 제외 2자산은 위 목록과 같다.
- 판정 불변: 전체 436대상 해시 일치, 제외 2자산 전체 레코드 바이트 일치, Base 스토어 해시 일치.
- 공개 내용 불변: 04 방식의 HTML payload 대 현재 빌드 비교 차이 0. 근거 3필드·생성 시각 2필드만 제외했다. HTML·pages_release 파일 수정 및 재배포 없음.
- Snowflake 반영 결과:

| 테이블 | upsert | delete | total |
| --- | ---: | ---: | ---: |
| IG_TREND_POST | 4,376 | 0 | 4,376 |
| IG_TREND_ITEM | 171,399 | 0 | 171,399 |

- 반영 후 연결된 Snowflake 도구로 `FNF.ORG_MLB_AX`를 읽기 전용 SELECT했다. 실제 POST 4,376 / ITEM 171,399로 수량 유지 확인.
- ITEM의 visible_evidence·separation_evidence·uncertainty_notes 중 하나라도 `??`를 포함한 행은 **8개**다. 자산별 조회는 jisoo39 `18020443580876181` 7행, ririri.xx `18617658439002790` 1행이며, 승인된 제외 2자산 밖 손상 행은 0이다.
- 후속 별도 검토만 남음: jisoo39의 허리에 묶인 hoodie 판정, ririri.xx의 기존 신뢰도 분포. 이번 보정 범위의 0~4단계는 모두 완료했다.
- status next는 위에 기록한 완료 라운드의 조건부 S3 release 안내다. 이미 배포된 라운드이므로 재실행하지 않았고 새 수집도 시작하지 않았다.
