# 깨진 근거 문구 보정 (25개 계정, 약 436자산)
- 작성: claude, 2026-11-16 KST (사용자 승인)
- 상태: IN_PROGRESS
- 배경: handoff/2026-11-16_round/06_codex_report.md, docs/NEXT_ROUND_PREP.md

## 목적
- 운영 Detail 스토어와 Snowflake `IG_TREND_ITEM`에서 `?`로 깨진 근거·노트 문구를 영어 문장으로 다시 쓴다.
  - Detail 필드: visible_evidence, separation_evidence, uncertainty_notes
- **판정은 하나도 바꾸지 않는다.** 아이템, item_ref, 디자인 타입, 속성, 모든 신뢰도, base_fix, NOT_VISIBLE 여부는 그대로 둔다.
- 원문은 남아 있지 않다. 각 이미지를 다시 열고 보이는 것으로 문장을 새로 쓴다. 깨진 문구나 메모에서 추측해 채우지 않는다.

## 사용자 승인 범위
- 아래 0~4단계 전부. 단계 사이에 승인을 다시 받을 필요는 없다. 멈출 조건에 걸릴 때만 멈춘다.
- 0단계 스크립트 수정은 이번 보정에 필요한 범위만 허용한다(AGENTS의 "helper script 수정 금지"에 대한 이번 한정 예외).
  - 대상 파일: `scripts/vlm_flow.py`, `scripts/workflow_proposal_compiler.py`, 테스트 파일
- 금지: 공개 재배포, GitHub push, pages_release pull·merge·reset
- 금지: 운영 스토어·잠금·manifest·완료된 패키지 파일의 직접 수정. 반영은 기존 commit 경로(백업 → 검증 → 실패 시 복원)로만 한다.
- 라운드 수집(collect-round)은 이 작업이 끝날 때까지 시작하지 않는다.

## 시작 전 (AGENTS.md 새 규칙)
- 세션 시작 때 한글 파이프를 시험한다. `한글`이 그대로 나와야 한다.
- python에 파이프로 넘기는 명령은 모두 `$OutputEncoding=[Text.UTF8Encoding]::new($false);`로 시작한다.
- 문장은 영어로 쓴다. JSON은 apply_patch로 고친다.

## 0단계: 근거 교체 경로 만들기
지금은 `workflow_proposal_compiler.py`가 source의 `individual_visible_evidence`를 visible_evidence와 separation_evidence에 자동으로 넣는다. 그래서 semantic.json만 고쳐서는 Base에서 온 깨진 문장을 바꿀 수 없다(06 보고서).

1. `detail-redo <pkg> --amend --evidence-repair --reason "..."` 모드를 추가한다.
2. 이 모드에서 각 item의 semantic `evidence` 문장이 Base에서 투영된 근거를 **대체**한다.
   - 대상은 visible_evidence와 separation_evidence다.
   - notes는 semantic 값이 uncertainty_notes가 된다.
3. 이 모드의 detail-check는 아래 경우 FAIL이다.
   - 이전 결정과 비교해 item_ref, 아이템, 디자인 타입, 속성 값, 신뢰도, base_fix 중 하나라도 다를 때
   - 컴파일 결과의 근거·노트 3필드에 `??` 또는 U+FFFD가 하나라도 남을 때
   - 대상 자산의 item에 evidence 문장이 비어 있을 때
4. 기존 모드(일반 detail, 일반 redo, amend)의 동작은 바꾸지 않는다.
5. 테스트를 추가하고 기존 테스트와 함께 PASS를 확인한다.
   - 새 테스트: 대체 동작, 판정 변경 시 FAIL, 잔여 `??` 시 FAIL
   - 기존 테스트: `scripts/test_vlm_flow_garbled_text.py` 포함
6. 시범: xgyeon `detail_20261116_094242`에 남은 Base 근거 80문장을 이 경로로 고쳐 커밋한다. 운영 Detail의 xgyeon 손상이 0이 돼야 한다.

## 1단계: 대상 목록 (읽기만)
- 운영 Detail 스토어를 읽어, 3필드 중 하나라도 `??`·U+FFFD가 있는 자산을 계정별로 뽑는다.
- 자산마다 지금 그 자산을 소유한 최신 커밋 Detail 패키지를 찾는다. 이후 다른 패키지로 다시 커밋된 자산은 그 최신 패키지를 쓴다.
- `targets.json`을 이 폴더에 쓴다. 계정, 패키지, asset_id, 필드별 손상 수를 담는다.
- 보정 전 기준값도 함께 저장한다. 대상 자산의 판정 필드 해시와, 공개 데이터 빌드 결과의 해시다.

## 2단계: 계정별 보정
- `targets.json` 순서대로 패키지마다 `detail-redo --amend --evidence-repair`를 실행한다.
- 대상 자산의 이미지를 하나씩 열고 각 item의 evidence와 notes를 영어로 다시 쓴다.
  - 노트의 영문 접두어(`NOT_VISIBLE:`, `DECIDING:`, `BASE_FIX:`, `PAIR_DIFFERS:`, `CONTROLLED_CLOSEST:`)와 축 이름은 유지하고, 뒤의 이유만 다시 쓴다.
  - 캐러셀 6장째 이후는 대상이 아니다.
- detail-check PASS → detail-commit.
- 한 패키지가 끝날 때마다 `02_codex_report.md`에 한 줄을 쓴다: 계정, 패키지, 자산 수, 문장 수, 커밋 여부.
- 이미지가 없어 판단할 수 없는 자산은 건너뛰고 기록한다. 그 패키지의 나머지는 계속한다.

## 3단계: 결과 검증 (읽기만)
1. 운영 Detail 전체에서 3필드 손상이 0인지 확인한다. 건너뛴 자산이 있으면 그 수만큼만 남아야 한다.
2. 대상 자산의 판정 필드 해시가 1단계 기준값과 같은지 확인한다.
3. 공개 데이터를 빌드만 해서(배포 없음) 1단계 해시와 같은지 확인한다. 공개 데이터에는 근거 필드가 없으므로 같아야 한다.
4. 2나 3이 다르면 STOP한다.

## 4단계: Snowflake 반영
1. `sync_trend_snowflake.py --dry-run`으로 예상치를 확인한다.
   - POST와 ITEM의 total이 지금(POST 4,376 / ITEM 171,399)과 같아야 한다.
   - delete는 0이어야 한다.
2. 맞으면 `--kind adhoc`을 1회 실행한다. `--allow-shrink`는 쓰지 않는다.
3. 실행 후 읽기 전용으로 확인한다.
   - ITEM의 3필드에서 `??`가 들어간 행 수가 0(또는 건너뛴 자산 분)인지
   - 행 수가 그대로인지

## 멈출 조건
- 판정이 바뀜(2단계 check FAIL이 반복되거나 3단계 2번이 다름)
- 공개 데이터 해시가 다름
- 아래 실패: validator, 잠금, RESTORE_FAILED, SSO
- Snowflake dry-run에서 delete가 0보다 크거나 total이 다름. Snowflake 오류도 포함한다.

`detail-check`가 내 JSON 문제로 FAIL하는 것은 멈출 조건이 아니다. 고치고 다시 돌린다.

## 보고
- 진행 중에는 `02_codex_report.md`에 한 줄씩 쓴다.
- 끝나면 같은 파일에 요약을 쓴다.
  - 0단계: 바꾼 파일과 테스트 수
  - 숫자: 보정 계정·자산·문장 수, 건너뛴 자산
  - 3단계 검증 결과
  - Snowflake 결과(upsert, delete, 남은 `??` 행 수)
- 채팅에는 경로와 상태(DONE 또는 STOP) 한 줄만 쓴다.
