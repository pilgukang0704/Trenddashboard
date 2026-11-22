# 판정 준비 대기 줄이기 (라운드 진행 중 적용)
- 작성: claude, 2026-11-20 KST (사용자 요청: "패키지 준비명령이 오래 걸린다, 비효율 점검")
- 상태: IN_PROGRESS
- 이전 파일: 04_claude_prompt.md

## 확인한 원인 (Codex 세션 기록 + _background.log)
- 23:29:23에 시작한 `base-prepare --all`이 약 23:37에야 끝났다. 약 8분 대기다.
  - 23:29~23:34:51: 마무리 작업(yjinpp commit·archive·Detail)이 저장소 잠금을 잡고 있었다.
  - 23:34:52: 잠금이 풀린 1초 뒤 수집기(_yeeyeon)가 먼저 잡아서 23:37까지 또 기다렸다.
  - 기다리는 동안 셀을 50초씩 13번 다시 확인했다. 확인할 때마다 대화 전체를 다시 읽는다.
- `status`도 같은 잠금을 쓴다. 그래서 한 번에 20~30초가 걸린다.

## 변경 (Claude, AGENTS.md step 2 수정됨)
- 수집기가 페이지를 입고한 직전, 이미 잡고 있는 잠금 안에서 그 계정의 `base/`를 바로 만든다.
  - 따라서 `next`가 `label <unit>: fill .../base_task.json`이면 base-prepare 없이 바로 판정한다.
  - `base-prepare --all`은 `next`가 그렇게 말할 때만 실행한다.
- 지금 돌고 있는 수집기는 예전 코드다. 다시 띄워질 때까지는 `next`가 `base-prepare --all`을 말할 수 있다. 그때는 실행하되 아래 방식으로 기다린다.

## 기다리는 방식
- `base-prepare --all`, `status`도 AGENTS.md step 4의 한 셀 반복(긴 yield, 290000)으로 실행한다. 50초 yield로 여러 번 확인하지 않는다.
- 판정 대상이 이미 있으면(next가 label이면) 그것부터 판정한다. 준비 명령 결과를 기다리느라 판정을 미루지 않는다.

## 보고
- `02_codex_report.md`의 wait 측정 줄 옆에 `base-prepare --all` 실행 횟수와 회당 대기 시간도 한 줄로 쓴다.
- 그 밖의 진행은 01·04 지시 그대로다.
