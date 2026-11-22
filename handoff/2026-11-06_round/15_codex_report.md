# 빈 Design Type 파일럿 실행 보고
- 상태: STOP
- 승인: handoff/2026-11-06_round/14_claude_prompt.md

scope_pin: data/review/vlm/relabel_scopes/blank_core_20261107.json d799049ba6cfd6b404877e746ddf021ea5d6f91e6e3f0784ab7f643c975cf58f

## 결과

승인 범위 200장·64게시물·빈 대상 299행을 반응 합계 상위 순으로 고정했다. 첫 패키지 준비에서 `STOP: scoped relabel requires unchanged existing inventory`가 발생해 재시도하지 않고 중지했다. 직접 판정 0장, check/commit 0건, adhoc 동기화 미실행이다. 공개 릴리스·생산 Base/Detail/signals·완료된 B state/기록은 변경하지 않았다. Meta 0회다.

직접 판정 시간이 없어 시간당 처리량을 산출할 수 없다. 범위 고정(2026-11-07 10:17:55 KST)부터 중지 원인 확인(10:19:24 KST)까지 약 1.5분이며 준비·읽기 전용 조사를 포함한다. 코드 구현부터의 전체 세션 시간은 별도 계측하지 않았다.

## 구현·검사

- `scripts/vlm_flow.py`: 승인 handoff와 현재 값/원본 해시를 포함한 범위 JSON을 받는 일반 경로, `relabel-freeze`, `cleanup-relabel-prepare --scope`를 추가했다. Base 월·게시일 필터를 인자로 받는다. 기존 B 두 범위의 경로·완료 기록은 호환 상태로 유지했고 옮기지 않았다.
- 범위 JSON은 위 scope_pin으로 별도 handoff 보고서에 고정했다. 파일 내 체크섬 재계산만으로 범위를 바꿀 수 없게 했고, 패키지는 scope·원본·이전 semantic·source projection을 다시 검증한다.
- 기존 instance_id/물리 참조·인벤토리 수를 보존하며 신발 feet 한 행은 분리하지 않는다. 수정하는 신발 한 행에 `PAIR_ROW: legacy single row for both shoes`를 붙이는 경로다. 명백한 기존 디자인 정정은 CORRECTION 근거를 요구하고 Base 수정은 기존 base_fix를 쓴다. 이번 STOP으로 실제 판정·반영은 하지 않았다.
- Detail commit의 파일 쓰기도 validator와 같은 복원 보호 구간에 넣었다.
- `tests/test_approved_relabel.py` 9건 추가, 기존 B·Snowflake·실제 lock 회귀를 포함한 tests/ 전체 **123건 PASS**. 범위 변조·승인 변경·중복/6번째 이미지·선행 상태/원본 변경·기존 ID/신발 한 행 보존·write/validator 실패의 정확한 바이트 복원을 확인했다.
- 단, 실제 legacy Base와 Detail의 key 집합이 다른 경우의 source projection 통합 테스트가 빠졌다. 아래 준비 STOP은 이 공백에서 발생했고, 이 코드는 아직 파일럿 실행 완료 상태가 아니다.

## STOP 원인

첫 게시물: myname_hana / 18137286439607468.
첫 이미지: 17977460873905653 / 원본 순번 1.

| 항목 | 값 |
|---|---|
| 기존 Base keys | TS, WP, HAT, JEWELLERY |
| 기존 Detail 8행의 keys | TS, WP, HAT, ETC ACC, HOBO BAG, SOCKS, DRESS SHOES, JEWELLERY |
| Base에 없는 기존 Detail ID | 17977460873905653:04, :05, :06, :07 |

새 경로에서 재사용한 `legacy_source(..., inventory=None)`는 Detail instances를 Base key 목록으로 필터링한다. 따라서 기존 Detail 8행을 4행으로 투영했고, 신규 경로의 인벤토리 보존 검사에서 이를 거부했다. 현재 데이터에 새 ID를 만들 필요가 있다는 뜻은 아니다. **기존 Detail 전체를 보존해야 하는 이번 요구에 이 재사용 방식이 맞지 않았던 구현 문제**다.

같은 게시물의 뒤 이미지에도 Base에 없는 Detail key가 있고, 일부는 반대로 Base의 SUNGLASS 또는 DRESS SHOES에 대응하는 Detail 행이 없다. 그 이미지들은 아직 다운로드·판정하지 않았다. 첫 이미지 1장은 기존 S3 hydration 경로로 받아 원본 바이트 검증을 통과했지만, source/manifest/semantic 패키지를 쓰기 전에 위 검사로 멈췄다. 이번 범위의 새 패키지·commit_report는 없다.

다음 보완은 기존 Detail instances 전체에서 source를 만들고 각 원래 ID/참조를 일대일로 보존하는 전용 투영이다. Base에만 있는 key 때문에 임의로 placeholder instance를 추가하거나 Detail에만 있는 행을 버리면 안 된다. base_fix의 기존 key 집합 검사도 이 legacy 불일치 상태에서 비대상 key를 보존하면서 작동하는지 통합 테스트로 확인해야 한다. 불일치 이미지를 제외하거나 순서를 바꾸어 우회하지 않았다. 이미 고정한 범위를 다시 만들지 않는다.

## 요청된 결과 항목

| 항목 | 이번 결과 |
|---|---|
| 처리 이미지·빈 행 | 직접 판정 0장 / 빈 대상 299행 미처리 |
| (a) 채움 / (b) NOT_VISIBLE / base_fix | 0 / 0 / 0 |
| (d) 보류 | 시각 판정 전이므로 미분류; 200장 전체 대기 |
| 채운 디자인 상위 key / base_fix 쌍 | 없음 |
| adhoc upsert·delete·총행 | 동기화 미실행, 기존 12번 결과 유지 |

집계 방식 확인: Snowflake ITEM은 instance_id당 한 행이므로 켤레를 둘로 나누면 ITEM 행 수는 증가한다. 반면 `fashion_design_pipeline.aggregate_bucket`의 동일 signal trend support는 게시물별 1회로 중복 제거하므로 같은 유형 신발 두 행만으로 해당 게시물 지원 수가 늘지는 않는다. 이번에는 켤레를 나누지 않았다.

나머지 9월·10월·Acc_etc 확대는 권하지 않는다. 먼저 이 투영 문제와 회귀 테스트를 보완하고 **현재 고정한 파일럿**의 실제 처리량·수정 비율을 얻어야 한다. 123건 PASS만으로 준비/적재가 성공했다고 보고하지 않는다.

## 재개 포인터

14번의 비JSON STOP 중지 조건에 따라 여기서 멈췄다. 생산 데이터 수동 편집, 원래 ID 변경, 새 인스턴스 추가/켤레 분할, 범위 재고정, Meta 호출, 공개 릴리스, round/adhoc 동기화 재실행은 하지 않는다. 재개 시 이 STOP을 보완한 뒤 현재 scope JSON을 사용한다. 승인 파일·scope JSON과 위 scope_pin을 보존한다.
