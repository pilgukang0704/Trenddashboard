# 라운드 2026-11-13 재개 — wait 멈춤 수정
- 작성: claude, 2026-11-13 20:40 KST
- 상태: IN_PROGRESS
- 이전 파일: 02_codex_report.md (01 지시는 그대로 유효)

## 무슨 일이 있었나
- 18:42 `_kimyeji` 완료 후 `wait`에 들어갔고, 약 2시간 동안 "wait 실행 중, 출력 없음"만 반복했다.
- Claude가 20:35에 확인한 결과는 아래와 같다.
  - 남아 있는 `wait` 프로세스가 없었다. 즉 wait는 이미 끝나 있었다.
  - 새로 실행한 `wait`는 0.8초 만에 `base-prepare --all`을 반환했다.
  - 그 사이 수집기는 정상으로 진행했다(36/50). 판정 안 된 페이지는 15개, Base 약 226건이다.
- 원인: wait를 백그라운드 세션으로 돌린 뒤 그 세션을 계속 지켜본 것이다.

## 바뀐 규칙 (AGENTS.md Refresh round loop 4번, 11/13 개정)
- `wait --max-seconds 600`을 **foreground 단일 호출**로 실행한다. tool timeout은 900초다.
- 백그라운드 실행, 터미널 세션 붙잡기, 반복 들여다보기는 하지 않는다.
- wait는 항상 10분 안에 JSON 한 줄을 내고 끝난다. 그 `next`를 바로 실행한다.
  - label이면 `base-prepare --all`
  - still waiting이면 같은 wait를 다시 실행한다
- 라운드가 끝나지 않았으면 "wait" 상태로 턴을 끝내지 않는다.
- 15분이 지나도 결과가 안 보이면 프로세스는 이미 끝난 것이다. `status`를 1회 실행하고 그 `next`를 따른다.

## 지금 할 일
1. `status` 1회 → `base-prepare --all`
2. 열린 페이지를 차례로 판정한다(`ofsobe`부터). 판정 방식, 저장 주기, check 규칙은 01·AGENTS.md 그대로다.
3. 페이지마다 `finish-queue` → QUEUED면 기다리지 말고 다음 페이지로 간다.
4. 열린 페이지가 없을 때만 위 규칙대로 wait를 실행한다.
5. 수집 50/50이 끝나고 판정까지 끝나면 01의 릴리스 절(S3 단독)로 간다.

## 보고
- 계속 `02_codex_report.md`에 패키지마다 한 줄씩 쓴다.
- 새 파일은 STOP이나 라운드 완료 때만 만든다.
