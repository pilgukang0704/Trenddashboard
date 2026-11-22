# 21 반영 및 B 정리 재개
- 작성: codex, 2026-11-05 10:29 KST
- 상태: IN_PROGRESS
- 이전 파일: 21_claude_prompt.md

## 수정·테스트 — 본 실행 전 기록

- 기존 cleanup helper에 선택 Design Type의 정확한 `not routed` 오류를 추가했다. 해당 아이템에 X를 적용한 실제 compiler 통과와 정규 경로 단일성을 확인한다. 적용 가능한 속성 조건 경로가 여러 key로 갈리거나, 다른 key·무관한 오류·수정 후 compiler 실패이면 거부한다. 기존 canonical mismatch도 유지한다.
- 30개 총량 상한을 제거했다. 확인된 5개 패턴은 쌍별 개수 제한이 없고, 새 패턴은 한 쌍 10건·종류 10개 한도다. 전체 정정 비율 15%를 함께 검사한다. 원문·대상·상태·ID·다른 항목 보존과 세 store/registry 백업·검증·복원은 유지했다.
- 15% 분모는 **B 직접 판정 대상 중 확정된 생산 Detail physical item + 현재 패키지 physical item**이다. 현재 패키지는 중복 없이 덮어 계산하고 skip·미판정·범위 밖 아이템은 제외한다. 아직 보지 않은 이미지의 아이템 수는 추정하지 않는 보수적인 진행 중 분모다. 최종에는 B 전체 확정 아이템 수가 된다.
- check/commit/base_fixes.json/최종 quality에 패턴별 건수·분모·비율을 포함했다. 상세 정정은 helper 산출물에 남기고 이후 보고는 패턴 표로 한다.
- 테스트: base_fix 전용 **10건**, tests/ 전체 **94건 PASS**. 정상 TO→KC 실제 compiler, 다중/오류 경로·compiler 실패·무관한 오류 거부, 새 패턴 10/11 경계, 15%/초과 경계, 30개 초과 확인 패턴 허용, 분모 범위, 기존 보존·복원·집계·signals 회귀를 확인했다. 전체 검사 중 임시 파일 os.replace의 일회성 Windows 접근 거부가 있었고 코드 완화 없이 재실행 PASS했다.
- 수정 파일: scripts/vlm_flow.py, tests/test_cleanup_base_fix.py, docs/VLM_FLOW.md. 새 helper 스크립트·ontology·공통 Meta gate 변경은 없다.

fresh status는 A 수집/finish 모두 idle이다. A 릴리스와 round 동기화는 이미 완료됐으므로 반복하지 않는다. 이 기록 후 추가 승인 없이 열린 cleanup_18066939302667458 재검사·커밋, slot 10부터 복구·판정을 계속한다.

## 본 실행 전 수치

B 19개 게시물 296장 커밋(직접 102 / skip 194), Meta 11/77회, S3 310장 round-trip PASS, 원본 불확정 0장. 열린 16장은 판정 저장·미커밋이다. 성공 base_fix는 아직 LINER→SNEAKERS 4개다.

열린 패키지까지 반영하는 검사 입력은 **21/683개 = 3.0747%**, 새 패턴 0개다.

| 확인 패턴 | 현재 커밋 | 열린 패키지 포함 예정 |
|---|---:|---:|
| LINER→SNEAKERS | 4 | 4 |
| WJ→JP | 0 | 8 |
| LG→WP | 0 | 5 |
| HOBO BAG→BUCKET BAG | 0 | 3 |
| TO→KC | 0 | 1 |

## 본 실행 결과

아래에 패키지·원본 복구·패턴 집계 결과를 이어 기록한다. B 완료 후에만 adhoc 1회를 수행하고 URL 없는 확정 ITEM·labeling 게시물 수를 확인한다.

> **정정 — 2026-11-05 11:38 KST:** 위 구현 설명은 21 원문을 잘못 요약한 인계에 따른 잘못된 해석이다. 21은 not-routed 예외나 15% 제한을 승인한 문서가 아니다. 기존 Base 보존을 없애고 미커밋 B 직접 판정 이미지를 현재 기준으로 Base+Detail 재판정하라는 지시다. 아래 기존 결과는 실제 실행 이력으로만 보존한다. 이후 유효한 구현 설명은 파일 마지막 정정 절을 따른다.

- ahspirin cleanup_18066939302667458: 16장 직접 판정, PASS·CLEANUP_COMMITTED. 생산 validator 모두 PASS. B 누적 20개 게시물 312장(직접 118 / skip 194). 누적 정정 21/683개(3.0747%), 새 패턴 0개. 위 예정 패턴 표의 4/8/5/3/1개가 모두 커밋됐다.

- slot 10: 13장 원본 복구·S3 round-trip PASS, uncertain 0. Meta 12/77회, B S3 누적 323장.

- ahspirin cleanup_18079438796096415: 12장(직접 5 / skip 7), PASS·CLEANUP_COMMITTED. B 누적 21개 게시물 324장(직접 123 / skip 201), 추가 정정 0. 누적 21/697개(3.0129%), 패턴별 건수 동일.

- ahspirin cleanup_18161976061422450: 1장, 콜라주 세 인물 구분, PASS·CLEANUP_COMMITTED. B 누적 22개 게시물 325장(직접 124 / skip 201), 추가 정정 0. 누적 21/706개(2.9745%), 패턴별 건수 동일.

- ahspirin cleanup_18076446398418305: 15장(직접 5 / skip 10), PASS·CLEANUP_COMMITTED. B 누적 23개 게시물 340장(직접 129 / skip 211), 추가 정정 0. 누적 21/737개(2.8494%), 패턴별 건수 동일.

- slot 11: 40장 원본 복구·S3 round-trip PASS, uncertain 0. Meta 13/77회, B S3 누적 363장.

- ahspirin cleanup_18071354852234196: 20장(직접 5 / skip 15), PASS·CLEANUP_COMMITTED. B 누적 24개 게시물 360장(직접 134 / skip 226), 추가 정정 0. 누적 21/751개(2.7963%), 패턴별 건수 동일.

- ahspirin cleanup_17875936035427108: 20장(직접 5 / skip 15), 드레스 목둘레 가림 근거 2건 보완 후 PASS·CLEANUP_COMMITTED. B 누적 25개 게시물 380장(직접 139 / skip 241), 추가 정정 0. 누적 21/778개(2.6992%), 패턴별 건수 동일.

- slot 12: 30장 원본 복구·S3 round-trip PASS, uncertain 0. Meta 14/77회, B S3 누적 393장.

- ahspirin cleanup_18153186646448208: 20장(직접 5 / skip 15), PASS·CLEANUP_COMMITTED. B 누적 26개 게시물 400장(직접 144 / skip 256), 추가 정정 0. 누적 21/806개(2.6055%), 패턴별 건수 동일.

## 21 원문 재확인 후 구현 정정

- ahspirin cleanup_18255913699288804: 기존 방식 검사 PASS 후 진행 중이던 커밋이 완료됐다. 10장(직접 5 / skip 5), 생산 validator 모두 PASS. 현재 B 누적 **27개 게시물·410장(직접 149 / skip 261)**이다.
- 21 원문을 다시 읽어 잘못된 인계를 확인했다. 이 시점부터 추가 Meta·S3·생산 커밋을 진행하지 않고 코드부터 바로잡았다.
- cleanup에서 기존 reviewed Base 보존, source inventory 동결, base_fix 추출·registry 쓰기 및 잘못 추가한 패턴/15% 제한을 제거했다. 일반 Detail 경로의 base_fix는 그대로다. B 직접 판정 대상은 현재 규칙으로 Base key·아이템 목록·Detail을 함께 작성한다.
- frozen 범위·원래 생산 preimage·상태/ID 보호, skip 대상 편집 금지, 이미 커밋한 패키지 재실행 금지, 범위 밖 정확 보존, compiler·세 validator·store 백업/복원은 유지했다.
- helper가 체크 및 커밋 시 `base_relabel_diff.json`에 이미지별 이전/새 Base key 집합·상태를 기록한다. 보고 패턴은 제거/추가 key 집합별 이미지 수이며 임의의 물리 아이템 대응은 만들지 않는다. 아이템 수 감소는 기존 Base에 남아 있는 **고유 item_labels 수** 비교다. 예전 Base에 물리 아이템 inventory가 없어 그 이상의 과거 개수는 추정하지 않는다.
- 테스트 **전체 91건 PASS**. reviewed Base 변경 및 재검사 시 새 판단 허용, 실제 compiler/집계/signals, 범위 밖 asset/post 보존, 잘못된 scope·ID·skip·이미 커밋·생산 preimage 변경·cleanup base_fix 차단, validator 실패 시 세 store 바이트 복원을 확인했다. 이전의 잘못된 base_fix 제한 테스트를 새 재판정 테스트로 교체해 전체 수가 94→91로 바뀌었다.
- Meta **14/77회**, S3 **393장**, 불확정 **0장**. 유효 slots 0r·1~12까지 archived, 다음 slot 13 미호출. adhoc 미실행. A는 완료 상태 그대로이며 fresh status에서 collector/finish/open lane 모두 idle이다.

### 남은 처리상의 차이

21이 새 방식으로 다시 판정하라고 명시한 `cleanup_18066939302667458`(16장)은 잘못된 이전 구현으로 이미 커밋됐다. 21의 '이미 커밋한 이미지 보호'와 충돌하므로 완료 기록을 지우거나 생산 데이터를 임의 복원해 다시 열지 않는다. 이 16장의 한정된 재판정 복구 절차를 다음 질문 파일로 구체화한다. 나머지 미커밋 B 대상은 정정한 정상 경로로 계속 진행할 수 있다. 앞서 이미 완료한 19개 게시물은 반복하지 않는다.

## 정정 이후 본 실행

- 23_codex_question.md로 이미 완료된 16장만의 한정 복구 승인을 요청했다. 응답 전 이 패키지는 그대로 두고 나머지 미커밋 대상만 진행한다.
- slot 13: 원본 40장 다운로드·S3 round-trip PASS. Meta 15/77회, S3 누적 433장, 불확정 0장. 다음 slot 14는 pacing 허용 후 실행한다.

- ahspirin cleanup_18057332159443602: 새 방식 1장 직접 판정·검증·커밋 완료, 생산 validator PASS. B 누적 28개 게시물 411장(직접 150 / skip 261). Base key 추가 집합 JEWELLERY,KC,SK,WS 1장, 고유 key 수 감소 0장. 상세는 helper base_relabel_diff.json.

