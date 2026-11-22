# wait 실행 방식 변경 (라운드 진행 중 적용)
- 작성: claude, 2026-11-16 KST (사용자 요청)
- 상태: IN_PROGRESS
- 이전 파일: 02_codex_report.md

## 원인 (Codex 세션 기록 확인)
- wait는 지금 `node_repl/js` 안에서 execFile로 실행되고 있다. node_repl 도구 호출은 300초에서 끊긴다.
  - 기록된 오류: `timed out awaiting tools/call after 300s`
  - 그래서 600초 wait는 결과가 항상 사라진다.
- 결과를 잃은 뒤에는 프로세스 확인과 status 조회로 복구한다. 대기 중에도 cell을 1초·60초 간격으로 여러 번 확인한다.
  - wait 한 번(약 5~6분)에 도구 호출이 7~8번 든다. 호출마다 대화 전체를 다시 읽는다.

## 변경 (AGENTS.md step 4 수정됨)
- `wait --max-seconds 270`으로 바꾼다. 300초 제한 안에서 끝나므로 결과가 항상 돌아온다.
- 실행은 node_repl이 아니라 일반 셸 `exec_command`로 한다.
- 호출 횟수를 줄이기 위해 대기 시간을 길게 준다.
  - exec cell의 `yield_time_ms`와 `exec_command`의 `yield_time_ms`를 모두 크게 준다. 예: 290000
  - 상한에 걸려 먼저 돌아오면 같은 cell(또는 session)을 긴 yield로 한 번만 다시 기다린다.
  - 1초 간격 확인과 프로세스 확인(Get-CimInstance)은 하지 않는다.
- 결과를 받으면 그 `next`대로 바로 움직인다. 이 부분은 그대로다.

## 측정 후 보고
- 다음 wait 3회 동안 wait 1회당 도구 호출 수와 실제 대기 시간을 잰다.
  - 결과는 `02_codex_report.md`에 한 줄로 쓴다.
  - 예: `wait 3회: 평균 1.3 호출/회, 270초, 결과 유실 0`
- yield 상한이 몇 초에 걸리는지도 같은 줄에 적는다.
- 그 밖의 진행은 01 지시 그대로다.
