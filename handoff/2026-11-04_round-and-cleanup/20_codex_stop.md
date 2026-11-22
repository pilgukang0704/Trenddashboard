# B 중지: 기존 TO → KC가 canonical mismatch보다 먼저 차단됨
- 작성: codex, 2026-11-05 10:03 KST
- 상태: STOP
- 이전 파일: 19_codex_report.md

## 결과

18의 구현·테스트(전체 90개 PASS) 후 B를 계속했다. 현재 **19개 게시물·296장 커밋 완료(직접 102 / skip 194)**, 성공한 base_fix **4/30개**다. 세부 패키지·4개 정정 근거는 19에 기록했다.

| 항목 | 현재 |
|---|---:|
| Meta 소비 | 11/77회(본문 유실 1회 포함) |
| 원본 복구·S3 round-trip PASS | 310장 |
| 원본 불확정 | 0장 |
| 마지막 복구·보관 | slot 9, 16장 |
| 다음 Meta | slot 10(미실행) |
| 열린 패키지 | ahspirin/cleanup_18066939302667458, 16장 판정 저장·미커밋 |
| B adhoc 동기화 | 미실행 |

slot 0은 CONSUMED_NO_BODY이며 0r 및 1~9는 archived=true다. 새 라운드·공개 릴리스·A round 동기화는 반복하지 않았다.

## 승인 조건과 다른 점

18은 정정 조건을 **“Detail check가 `canonical route X differs from Base Y`를 그 item에 대해 낸다”**로 한정한다.

- asset **18099552038052499**, **piece_02**: 기존 TO, 판정 `design_type.cardigan.button_front_cardigan`, 정규 Base **KC**. 흰 코트 사이로 검정 긴소매 니트의 버튼 여밈이 보인다. `base_fix: KC`와 BASE_FIX 가시 근거를 저장했다.
- 기존 TO는 이 Design Type의 allowed_item_keys에 없어 compiler가 canonical 비교 전에 **`design_type.cardigan.button_front_cardigan is not routed to base item TO`**로 거부한다.
- 따라서 18의 정확한 오류 조건을 충족하지 않는다. 올바른 디자인을 낮추거나 비우거나, Base를 직접 KC로 바꾸거나, 허용 용어를 넓히지 않았다. 이 패키지는 커밋하지 않았다.
- 읽기 전용 메모리 입력에서 기존 extract_base_fixes로 KC를 적용한 source는 **실제 compiler PASS**다. 이 확인은 생산 쓰기 0회다.

다른 JSON 오류는 해결했다. 칼라가 잘린 사진의 NOT_VISIBLE 축 표기를 보완하고, 검사 안내에 따라 16장 원본을 다시 열어 Detail 신뢰도를 조정했다. 고정된 Base 원문 신뢰도는 보존했다. 최종 check_report에는 위 조건 불일치 **1건만** 남았다. 단순 JSON 오기를 이유로 멈춘 것이 아니라, 그 1건을 올바르게 처리하려면 18의 정정 허용 조건을 확장해야 하므로 멈춘다.

## 열린 패키지의 정정 제안 — 모두 미반영

총 17개 physical item이다. 전부 승인·커밋해도 누적 **21/30개**로 상한 이내다. TO→KC 이외 16개는 기존 canonical mismatch 조건에서 추가 오류가 없었다.

| asset_id / item | 이전→새 key | 가시 근거 |
|---|---|---|
| 18096521590866041 / piece_03 | LG→WP | 분리된 좁은 바짓단이 종아리 중간에서 끝나는 capri |
| 18096521590866041 / piece_06 | HOBO BAG→BUCKET BAG | 둥근 조임 입구와 긴 원통형 가방 몸체 |
| 18112573651758521 / piece_01 | WJ→JP | 셔츠 칼라와 전체 앞지퍼, 고무줄 끝단 |
| 17963060181063422 / piece_01 | WJ→JP | 셔츠 칼라·전체 앞지퍼·고무줄 소매 |
| 18102498014317064 / piece_01 | WJ→JP | 기본 칼라·고무줄 밑단과 옆으로 보이는 지퍼 |
| 18075658010185657 / piece_01 | WJ→JP | 전체 앞지퍼와 고무줄 손목의 평평한 셸 재킷 |
| 18098862493816134 / piece_03 | LG→WP | 분리된 좁은 바짓단이 종아리 중간에서 끝남 |
| 18098862493816134 / piece_06 | HOBO BAG→BUCKET BAG | 끈으로 조이는 입구와 원통형 몸체 |
| 18123795541611336 / piece_04 | HOBO BAG→BUCKET BAG | 둥근 조임 입구와 긴 원통형 몸체 |
| 18580111627039047 / piece_02 | LG→WP | 두 개의 좁은 바짓단이 종아리 중간에서 끝남 |
| 18099552038052499 / piece_02 | TO→KC | 검정 긴소매 니트의 앞 단추 여밈 |
| 18099552038052499 / piece_03 | LG→WP | 코트 사이로 보이는 분리된 좁은 종아리 길이 바지 |
| 17905046115392615 / piece_03 | LG→WP | 교차한 다리에 분리된 종아리 길이 바짓단 |
| 18166748635419051 / piece_01 | WJ→JP | 기본 칼라·고무줄 밑단의 지퍼 재킷 |
| 17934382185213988 / piece_01 | WJ→JP | 전체 앞지퍼와 고무줄 소매 |
| 18422137573192315 / piece_01 | WJ→JP | 기본 칼라·전체 금속 지퍼·고무줄 밑단 |
| 18098116829087777 / piece_01 | WJ→JP | 셔츠 칼라와 전체 금속 앞지퍼 |

## 필요한 승인과 다음 단계

**추천:** 기존 `not routed to base item Y` 오류도, 선택한 Design Type의 ontology 정규 경로가 정확히 X이고 X를 적용한 실제 compiler가 통과하는 경우에 한해 base_fix 증거로 인정하도록 18의 조건을 확장한다. 광범위한 오류 무시는 하지 않는다. 대상 B·BASE_FIX 메모·30개 상한·원문 보존·세 store 검증/복원은 유지한다.

이 확장을 승인하면 기존 cleanup helper의 증거 판정만 좁게 수정하고, 해당 오류의 정상/잘못된 경로 거부 회귀 테스트를 추가한다. 열린 패키지 재검사·커밋 후 slot 10 이후 복구·판정을 이어간다. 별도 helper·ontology 변경·공개 범위 변경은 필요하지 않다.

완료 시에만 adhoc 1회를 수행한다. URL 없는 확정 ITEM·labeling 게시물의 최종 0건 확인은 아직 수행하지 않았으며, 완료로 보고하지 않는다.
