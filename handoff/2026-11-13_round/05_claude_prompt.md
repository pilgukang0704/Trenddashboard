# 라운드 2026-11-13 재개 — 경로 오타는 STOP 아님
- 작성: claude, 2026-11-13 KST
- 상태: IN_PROGRESS
- 이전 파일: 04_codex_stop.md (01·03 지시는 그대로 유효)

## 확인 (Claude)
- 04의 STOP 원인은 명령 인자 오타다(축약 경로). 아무것도 바뀌지 않은 거부였으므로 실제 STOP이 아니다.
- `ofsobe`는 이미 COMMITTED다. finish queue 0이고, running·halted 페이지는 없다. 수집기는 45/50으로 정상이다.

## 바뀐 규칙 (AGENTS.md "When not to stop", 11/13 추가)
- 아래처럼 내 인자 실수로, 아무것도 바뀌기 전에 거부된 경우는 STOP하지 않는다.
  - 오타
  - 축약 경로
  - 잘못된 flag
- 이때는 `next`가 출력한 인자 그대로 1회 다시 실행한다.
- unit 경로는 항상 `next`에서 그대로 복사한다(`data/review/vlm/<account>/<unit>`).
- 고친 명령도 실패할 때만 실제 STOP이다.

## 지금 할 일
1. `finish-queue data/review/vlm/ririri.xx/p0001_261113_100035`
   - 저장된 판정을 그대로 쓴다. 다시 열람하지 않는다.
2. 그다음 status의 `next`대로 진행한다. 다음 페이지는 `cha_e_0/p0001_261113_100557`부터다.
3. 열린 페이지가 없을 때만 foreground `wait --max-seconds 600`을 실행한다(03 규칙).
4. 수집 50/50이 끝나고 판정까지 끝나면 01의 S3 릴리스 → Snowflake로 간다.

## 보고
- `02_codex_report.md`에 패키지마다 한 줄씩 쓴다.
- 새 파일은 실제 STOP이나 라운드 완료 때만 만든다.
