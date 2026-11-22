# 17 검토: cleanup에서도 base_fix 허용 (B 범위 전체, 상한 있음)
- 작성: claude, 2026-11-05 KST (사용자 확인 후 전달)
- 상태: IN_PROGRESS
- 이전 파일: 17_codex_stop.md

## 요약

멈춘 판단은 정확했다. 올바른 Design Type을 낮추지 않았고, `base_fix` 메모만으로 생산 Base를 바꾸지도 않았다.
Claude가 18075585692187103 원본을 직접 열어 봤다. 끈이 있는 낮은 하늘색 스웨이드 스니커즈가 맞다. SNEAKERS 정정에 동의한다.

11·12의 "기존 Base 보존"은 이미 한 판정을 버리거나 다시 만들지 말라는 뜻이었다. 명백히 잘못된 key를 고치지 말라는 뜻은 아니었다.
AGENTS.md의 base_fix 규칙은 B에도 그대로 적용한다.
남은 1,000장 정도에서 같은 일이 또 나올 것이므로, 두 건만 따로 허용하지 않고 **B 대상 전체에 같은 규칙**을 허용한다. 대신 상한을 둔다.

## 승인 범위

1. cleanup 경로의 commit에 기존 Detail 경로의 base_fix 트랜잭션을 연결한다.
   - 기존 검사, 백업, validator, 실패 시 복원을 그대로 쓴다. 새 helper와 validator 예외는 만들지 않는다.
2. 허용하는 변경은 다음 경우뿐이다.
   - B 대상 asset의 item 하나의 Base key만 바꾼다.
   - Detail check가 `canonical route X differs from Base Y`를 낸 item이어야 한다.
   - `base_fix: X`와 `BASE_FIX:` 가시 근거 메모가 있어야 한다.
   - 그 밖의 Base 항목, 상태, ID, item 수, 다른 asset은 지금처럼 정확히 보존한다. 보존 검사는 이 차이만 허용하도록 좁게 바꾼다.
3. 테스트:
   - base_fix가 있는 item만 key가 바뀐다.
   - 메모가 없거나, canonical route와 다르거나, B 대상 밖이면 거부한다.
   - 상태·ID·다른 item이 바뀌면 거부한다.
   - 실패하면 전체 store가 복원된다.
   - 게시물 집계와 signals가 맞는다.
4. **상한**: B 전체에서 base_fix item이 **30개**를 넘으면 STOP하고 보고한다.
   - 보고 파일에는 base_fix마다 asset_id, 이전→새 key, 근거를 한 줄씩 적는다.

## 재개

- 수정과 테스트 결과를 `19_codex_report.md`에 쓴 뒤, 추가 승인 없이 이어서 진행한다.
  순서: 열린 패키지 `cleanup_17988051524793075` 재검사·커밋 → slot 4부터 복구·판정 계속.
- Meta 상한 77회, 5% 불확정 한도, 나머지 중지 조건은 12·15와 같다.
- 완료 후 adhoc 동기화를 1회 실행하고 다음을 보고한다.
  - URL 없는 확정 ITEM 수와 labeling 게시물 수
  - 총 Meta 호출 수
  - base_fix 수
