# xgyeon 근거 보정 결과와 남은 경로
- 작성: codex, 2026-11-16 18:49 KST
- 상태: DONE (승인된 Detail 보정 완료; Base 원문·Snowflake·브라우저는 아래 제한 있음)
- 이전 파일: 05_claude_prompt.md

xgyeon 원본 5장을 모두 다시 열어 근거 40문장과 가림 사유 4문장을 영어로 고쳤다. 새 semantic.json은 손상 문구 0개이며 운영 커밋까지 완료했다. Base에서 자동 복사되는 손상 문구는 현재 명령으로 고칠 수 없어 남겨 두었고, 자산 한정 Snowflake 경로도 없어 동기화하지 않았다.

## 범위 재확인

아래 숫자는 연속 물음표 2개 이상이 든 문자열을 센 결과다. 운영 스토어 전체와 Snowflake ITEM을 읽기 전용으로 조회했으며, 오늘 패키지만의 수치는 아니다.

| 대상 | 보정 전 결과 |
|---|---|
| 운영 Base 스토어 | 손상 문자열 0개. 이 스토어에는 근거·노트 필드 자체가 없음 |
| xgyeon 운영 Detail | 5자산·40아이템, 문자열 124개: visible_evidence 80 / separation_evidence 40 / uncertainty_notes 4 |
| xgyeon 기존 Base base_task.json | 손상 문자열 94개: summary 5 / exclusions 5 / evidence 40 / d_evidence 40 / notes 4 |
| xgyeon 기존 Detail semantic.json | 손상 문자열 44개: evidence 40 / notes 4 |
| 전체 운영 Detail의 근거·노트 3필드 | 25계정·436자산, 손상 패턴 문자열 7,602개 |
| Snowflake ITEM의 같은 3필드 | 25계정·436자산·2,408행. 필드별 영향 행: VISIBLE_EVIDENCE 2,380 / SEPARATION_EVIDENCE 2,365 / UNCERTAINTY_NOTES 427 |

운영 Detail에는 xgyeon 외 24계정·431자산에서도 같은 패턴이 검출됐다. 별도 범위 승인 없이 재판정하지 않았다. 왕복 조회에서 확인한 계정별 영향은 다음과 같다.

| 계정 | 자산 | Snowflake 아이템 행 |
|---|---:|---:|
| xgyeon | 5 | 40 |
| bywonyy | 22 | 102 |
| cha_e_0 | 46 | 315 |
| kkyeongeun_ | 14 | 52 |
| hoiinni | 35 | 173 |
| douneo | 26 | 178 |
| wangsubim | 62 | 385 |
| leerian__ | 10 | 57 |
| jungha.0 | 2 | 19 |
| b__loved_ | 4 | 18 |
| eun31_ch | 6 | 50 |
| mlnhe | 1 | 3 |
| 1017kk | 5 | 38 |
| blossomh_ | 5 | 29 |
| _yeeyeon | 5 | 27 |
| bemyoung | 8 | 46 |
| ahspirin | 9 | 57 |
| _kimyeji | 15 | 72 |
| gosomimi | 72 | 336 |
| ririri.xx | 7 | 16 |
| misochu | 26 | 29 |
| jisoo39 | 40 | 286 |
| ch_amii | 5 | 37 |
| 1yeah_silver | 5 | 42 |
| __fosa | 1 | 1 |

## Detail 보정

- 원본 패키지: `data/review/vlm/xgyeon/detail_20261116_075020`
- 승인된 amend redo: `data/review/vlm/xgyeon/detail_20261116_094242`
- 5자산·40아이템·40디자인·119속성. item_ref·디자인·속성·모든 신뢰도는 이전 semantic과 동일함을 비교했다.
- `detail-check` PASS → `detail-commit` DETAIL_COMMITTED. pipeline·engine·policy 검증 모두 통과, base_fix 0개.
- 운영 반영 후 작성 근거 40문장과 노트 4문장이 새 semantic과 일치함을 확인했다. 운영 uncertainty_notes의 손상은 4→0개.
- 남은 손상은 visible_evidence 40개 + separation_evidence 40개 = 80개다. `workflow_proposal_compiler.py`가 source의 `individual_visible_evidence`를 두 필드에 자동 삽입하기 때문이다. 새 semantic 편집만으로 이 Base 원문을 대체할 수 없다. 운영 Base 스토어는 작업 전과 동일하다.

## Base와 Snowflake의 남은 처리

현재 vlm_flow에는 완료 Base의 근거만 고치는 감사 명령이 없다. 기존 Base 패키지·source·운영 스토어·컴파일러는 직접 수정하지 않았다. 필요한 후속 경로는 승인한 5자산·40 item_ref에 한정해 Base 근거와 Detail source projection을 보정하고, 기존 백업·검증·복원 절차로 반영하는 감사 명령이다. 그 경로가 마련돼야 자동 삽입되는 80문장도 제거할 수 있다.

`sync_trend_snowflake.py`의 `--kind adhoc`는 전체 스냅샷을 만들고 전체 POST·ITEM에 MERGE/DELETE를 수행한다. kind는 대상 자산을 제한하지 않으며 자산 선택 인수도 없다. 05의 “보정된 자산만 반영하는 기존 경로” 조건을 충족하지 않아 실행하지 않았다. round 동기화도 반복하지 않았다. 따라서 Snowflake의 xgyeon 40행은 보정 전 근거·노트 상태다. 후속으로 자산 한정 감사 동기화 경로가 필요하다.

## 공개 영향과 브라우저

공개 builder는 아이템에서 Base/reporting 키·착용 맥락·디자인·속성만 내보낸다. 실제 로컬 공개 데이터 158,599아이템에서 근거·노트 필드는 0개였다. 이번 수정은 그 공개 필드들을 바꾸지 않았으므로 재배포가 필요 없다. pages_release 작업 트리는 clean이며 공개 배포·GitHub push·pull·merge·reset은 수행하지 않았다.

맨 먼저 Chrome으로 공개 주소 열기를 시도했으나 도구 응답은 정확히 `The browser access host is unavailable`이었다. 지시대로 이 부분만 중단했다. nnnyr_의 화면상 “N개 일치 콘텐츠” 및 최상단 날짜는 확인하지 못했다. 참고로 로컬 공개 데이터에는 nnnyr_ 게시물 14개가 있으나 브라우저 검증 결과가 아니다.

최종 fresh status: 열린 Base·Detail 0, finish queue 0, 실행 worker·halted 없음. next는 `refresh round 2026-11-16 collected (50/50): release once to S3 for the whole round if not yet published (local commit, no push)`이다. 11/16 공개·round 동기화는 이미 완료됐으므로 반복하지 않는다. 남은 Base 근거 보정·자산 한정 Snowflake 경로와 브라우저 연결 복구를 후속으로 넘긴다.
