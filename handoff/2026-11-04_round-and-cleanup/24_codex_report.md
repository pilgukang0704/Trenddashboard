# 21 원문 정정 후 진행 및 16장 한정 재판정 복구
- 작성: codex, 2026-11-05 11:46 KST
- 상태: IN_PROGRESS
- 이전 파일: 23_codex_question.md

사용자가 채팅으로 **16장 한정 재판정 복구 승인**을 전달했다. 23의 별도 패키지·기존 증거 보존·현재 생산 preimage 고정·세 store 백업/검증/복원 방식으로 진행한다. 다른 완료 이미지 재실행은 계속 차단한다.

21 원문 정정 구현은 22 마지막 절과 같으며 전체 tests/ 91건 PASS다. not-routed 예외·패턴/15% 규칙은 21의 지시가 아니었고 폐기됐다. B 미커밋 직접 판정은 현재 Base+Detail을 함께 작성한다. 이전 19개 게시물은 반복하지 않는다.

## 정정 경로 실행

- ahspirin cleanup_18057332159443602: 1장 직접 판정·커밋 완료. 생산 validator PASS. B 28개 게시물 411장(직접 150 / skip 261).
- ahspirin cleanup_17956422834075296: 직접 5장 판정 저장, skip 15장. check PASS 후 commit 실행 중. 원본은 전부 직접 열었으며 미저장 판정은 없다.
- slot 13 원본 40장 복구·S3 round-trip PASS. Meta 15/77회, S3 433장, 불확정 0장. slot 14는 아직 호출하지 않았다.

이 파일에 16장 한정 복구 코드·테스트 결과를 먼저 기록한 뒤 실행 결과를 이어 쓴다. B 완료 후 adhoc 1회와 품질 집계, 공개 범위 빈 Design Type 읽기 전용 집계까지 남아 있다.

## 16장 복구 구현·테스트 — 본 실행 전

- 위 cleanup_17956422834075296 커밋 완료, 생산 validator PASS. B 누적 **29개 게시물·431장(직접 155 / skip 276)**이다.
- 기존 vlm_flow.py에 `cleanup-relabel-prepare`를 추가했다. 승인된 게시물·16개 asset ID를 명시적으로 고정하고 원래 완료 패키지 아래 `relabel_20261105`를 만든다. 기존 파일은 수정하지 않는다.
- 원래 COMMITTED 보고서와 frozen B plan을 검증하고 현재 생산 Base/Detail preimage를 고정한다. 원본 바이트를 확인하고 빈 Base+Detail task를 만든다. 해당 16장의 기존 확정 Detail inventory만 candidate 안에서 새 판정으로 교체하며 다른 완료 asset·post·ID는 거부한다.
- 일반 cleanup-check/commit의 compiler·세 validator·세 store 백업/실패 복원을 그대로 사용한다. 원래 report 변경·생산 preimage 변경·잘못된 asset/패키지·재커밋을 거부한다. 기존 registry에는 쓰지 않는다. Meta·S3 호출은 없다.
- 최종 quality에는 이 재판정 audit도 포함하며, 이 패키지가 완료되기 전 adhoc 동기화를 차단한다.
- **tests/ 전체 95건 PASS(12.744초)**. 새 4개 테스트에서 실제 compiler의 확정 inventory 교체·기존 패키지 바이트 보존·다른 완료 패키지/asset 차단·preimage/이전 보고 변경 차단·validator 실패 복원·최종 audit 포함·재실행 차단을 확인했다. 기존 91건도 통과했다.
- 수정: scripts/vlm_flow.py, tests/test_cleanup_base_fix.py, docs/VLM_FLOW.md. 새 helper 스크립트·ontology·Meta gate·라운드 경로 변경은 없다.

이 기록 후 승인된 16장 패키지 생성·원본 재확인·Base+Detail 재판정·검증·커밋을 진행한다.

## 16장 재판정 본 실행

- 별도 `relabel_20261105` 패키지를 helper로 생성했다. 원본 16장을 모두 다시 열고, 기존 Detail을 이미지와 대조해 재확인하며 Base inventory를 새로 작성·저장했다. base_fix 필드는 없다. 보이지 않는 가방을 제외하고, 실제 보이는 가방과 장신구를 보완했다. 기존 TO의 wrap_top은 민소매 여부와 별개인 정규 타입임도 확인해 보존했다.
- cleanup-check **PASS**, 16장 직접 판정. 현재 생산 preimage 대비 key 변화는 아래 표와 같고, 고유 Base key 수 감소 이미지 **0장**이다. 개별 변화는 helper의 `base_relabel_diff.json`에 남았다. 현재 commit 실행 중이며 결과를 이어 기록한다.

| Base key 변화(제거 → 추가) | 이미지 수 |
|---|---:|
| 없음 → HOBO BAG | 1 |
| 없음 → JEWELLERY | 1 |
| HOBO BAG → JEWELLERY | 1 |

이미 처리한 16장을 다시 세지 않으므로 B 진행 건수는 29개 게시물 431장(직접 155 / skip 276) 그대로다. 재판정으로 기존 완료 패키지·frozen plan·원본·S3·공개 릴리스는 바뀌지 않는다.

- 16장 한정 재판정 commit **CLEANUP_COMMITTED**, 세 생산 validator PASS. 기존 패키지 보존, 미저장 판정 없음. 추가 승인 대기는 해소됐다. slot 14부터 원본 복구·미커밋 B 직접 판정을 계속한다.

- slot 14: 17장 원본 복구·S3 round-trip PASS. Meta 16/77회, S3 누적 450장, 불확정 0장. 다음 slot 15는 pacing 허용 후 실행한다.


- ahspirin cleanup_17977492839001988: 1장 직접 판정·검증·커밋, 생산 validator PASS. B 누적 30개 게시물 432장(직접 156 / skip 276). 추가 Base key 집합 DP,ETC ACC,JEWELLERY,TO 1장, 고유 key 수 감소 0장.


- ahspirin cleanup_17982459074971850: 16장(직접 5 / skip 11), 검증·커밋 및 생산 validator PASS. B 누적 31개 게시물 448장(직접 161 / skip 287). 고유 Base key 수 감소 0장, 패턴 상세는 helper 산출물에 기록.


- slot 15: WAIT_GATE는 호출 없이 허용 시각까지 대기한 뒤 1회 실행. 원본 25장 복구·S3 round-trip PASS. Meta 17/77회, S3 누적 475장, 불확정 0장. slot 16은 아직 미호출.

- ahspirin cleanup_18081166649526445: 20장(직접 5 / skip 15), 목둘레 가림 근거 1건 보완 후 check PASS·CLEANUP_COMMITTED, 세 생산 validator PASS. B 누적 **32개 게시물·468장(직접 166 / skip 302)**. 고유 Base key 수 감소 0장.


- ahspirin cleanup_17965563531023656: 15장(직접 5 / skip 10), check PASS·CLEANUP_COMMITTED, 세 생산 validator PASS. B 누적 33개 게시물 483장(직접 171 / skip 312). 고유 Base key 수 감소 0장.


- ahspirin cleanup_18007029182698587: 10장(직접 5 / skip 5), 검증·커밋 및 생산 validator PASS. B 누적 34개 게시물 493장(직접 176 / skip 317). 고유 Base key 수 감소 0장. slot 16 복구 명령 실행 중.


- slot 16: 40장 원본 복구·S3 round-trip PASS. Meta 18/77회, S3 누적 515장, 불확정 0장. 다음 slot 17 미호출.


- ahspirin cleanup_17851943682684773: 20장(직접 5 / skip 15), 비니 통제어 키 1건 수정 후 check PASS·CLEANUP_COMMITTED, 생산 validator PASS. B 누적 35개 게시물 513장(직접 181 / skip 332). 고유 Base key 수 감소 0장.


- ahspirin cleanup_18076166597621471: 20장(직접 5 / skip 15), 러닝화 4개 Base를 정규 경로 RUNNER로 직접 수정 후 check PASS·CLEANUP_COMMITTED, 세 생산 validator PASS. B 누적 36개 게시물 533장(직접 186 / skip 347). 고유 Base key 수 감소 0장. slot 17 복구 실행 중.


- slot 17: 13장 원본 복구·S3 round-trip PASS. Meta 19/77회, S3 누적 528장, 불확정 0장. 다음 slot 18 미호출.


- ahspirin cleanup_18078706739602028: 4분할 콜라주 1장, check PASS·CLEANUP_COMMITTED, 생산 validator PASS. B 누적 37개 게시물 534장(직접 187 / skip 347). 고유 Base key 수 감소 0장.


- ahspirin cleanup_18076539050614916: 12장(직접 5 / skip 7), check PASS·CLEANUP_COMMITTED, 세 생산 validator PASS. B 누적 38개 게시물 546장(직접 192 / skip 354). 고유 Base key 수 감소 0장.

- slot 18: 원본 16장 복구·S3 round-trip PASS. Meta 20/77회, S3 누적 544장, 불확정 0장. slot 19는 pacing 허용 후 실행한다.
- ahspirin cleanup_18103484714487891: 원본 9장 Base+Detail 재판정, check PASS·CLEANUP_COMMITTED. B 누적 **39개 게시물·555장(직접 201 / skip 354)**. 고유 Base key 수 감소 0장.

| Base key 변경(제거 → 추가) | 이미지 수 |
|---|---:|
| WJ → ETC ACC,JP | 2 |
| WJ → JEWELLERY,JP | 1 |
| WJ → JP | 6 |

다음 열린 패키지 `cleanup_18087082762914934`는 1장으로 아직 미판정이다.

- ahspirin cleanup_18087082762914934: 1장 Base+Detail 판정, check PASS·CLEANUP_COMMITTED. B 누적 **40개 게시물·556장(직접 202 / skip 354)**. 추가 패턴 `(none) → JEWELLERY,WS` 1장, 고유 Base key 수 감소 0장.
- slot 19: 원본 40장 복구·S3 round-trip PASS. Meta **21/77회**, S3 누적 **584장**, 불확정 **0장**. 다음 slot 20은 미호출이다.
- 다음 cleanup_17979990218813254는 15장(직접 5 / skip 10). 앞 5장 원본 판정을 모두 저장했고 check PASS, 커밋 실행 중이다. 서 있는 모습과 움직이는 모습의 연속된 스커트 패널을 대조해 러플 스커트로 확정했다.

- ahspirin cleanup_17979990218813254: **CLEANUP_COMMITTED**, 생산 validator PASS. B 누적 **41개 게시물·571장(직접 207 / skip 364)**, 고유 Base key 수 감소 0장. 다음 cleanup_18096202646303140도 20장(직접 5 / skip 15) 판정 저장·check PASS, 커밋 실행 중이다.

- ahspirin cleanup_18096202646303140: **CLEANUP_COMMITTED**, 생산 validator PASS. B 누적 **42개 게시물·591장(직접 212 / skip 379)**, 고유 Base key 수 감소 0장.
- 다음 cleanup_18097135792946909는 20장(직접 5 / skip 15). 미확정 fragment JSON 형식을 고쳤고, confidence 편중 지적에 따라 앞 5장 모두 원본을 다시 열어 항목별 가시성으로 재평가·저장했다. 재검사 전이다.
- slot 20 원본 40장 복구 성공, 불확정 0장, Meta **22/77회**. S3 보관 명령 실행 중이다.

- slot 20 S3 round-trip **PASS**. 누적 **624장**, Meta 22/77회, 불확정 0장.
- ahspirin cleanup_18097135792946909: 5장 재확인·confidence 보완 후 check PASS·CLEANUP_COMMITTED, 생산 validator PASS. B 누적 **43개 게시물·611장(직접 217 / skip 394)**. 고유 Base key 수 감소 0장.
- 다음 cleanup_17985179156955961는 20장(직접 5 / skip 15), 원본 판정 저장·check PASS, 커밋 실행 중이다. 카페 사진은 주 피사체가 아닌 직원과 장식을 제외했고, 착용 사진은 뒷모습의 겹친 상단 가장자리로 레깅스와 별도 레그워머를 구분했다.

- ahspirin cleanup_17985179156955961: **CLEANUP_COMMITTED**, 생산 validator PASS. B 누적 **44개 게시물·631장(직접 222 / skip 409)**. 고유 Base key 수 감소 0장.
- 다음 cleanup_17853973149628302는 20장(직접 5 / skip 15), 원본 판정 저장·check PASS, 커밋 실행 중이다. 풍경 2장은 reviewed_no_fashion으로 처리했다.

- ahspirin cleanup_17853973149628302: **CLEANUP_COMMITTED**, 생산 validator PASS. B 누적 **45개 게시물·651장(직접 227 / skip 424)**. 고유 Base key 수 감소 0장.
- slot 21: 원본 39장 복구·S3 round-trip **PASS**. Meta **23/77회**, S3 누적 **663장**, 불확정 **0장**. 次 slot 22는 미호출이다.
- cleanup_18428789344190702 1장: 웨지힐 부츠의 실제 정규 경로 CHUNKY를 Base에 직접 적용(디자인 유지), check PASS. 커밋 실행 중이다.

- ahspirin cleanup_18428789344190702: **CLEANUP_COMMITTED**, 생산 validator PASS. B 누적 **46개 게시물·652장(직접 228 / skip 424)**. 변경 패턴 `WINTER SHOES → CHUNKY,HOBO BAG` 1장, 고유 Base key 수 감소 0장. 다음 cleanup_18075074564570747 20장(직접 5 / skip 15)은 준비 완료·미판정이다.

