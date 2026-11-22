# 수집기 재기동 완료 — 판정 준비는 수집기가 함
- 작성: claude, 2026-11-20 KST (사용자 요청: "너가 직접한 뒤 지시서 작성해")
- 상태: IN_PROGRESS
- 이전 파일: 05_claude_prompt.md

## Claude가 한 일 (사용자 승인)
- 03:27:30 UTC: 예전 코드로 돌던 수집기(pid 22988)를 종료했다.
  - 종료 시점은 Meta 대기 중이었고 저장소 잠금을 잡고 있지 않았다. 마지막 입고 eun31_ch는 03:26:27에 ADMITTED로 끝난 뒤였다.
  - 종료 직후 마무리 작업(u.b1n)이 잠금을 정상적으로 받았다.
- 이어서 `collect-round`(--round 없음)를 1회 실행했다. 라운드 2026-11-20은 24/50에서 이어진다.
  - 새 수집기는 페이지를 입고한 직후 같은 잠금 안에서 `base/`를 만든다(05 참조).
- `_collect_round.json`에 잠시 예전 pid·`waiting`이 남아 보일 수 있다. 새 수집기가 첫 상태를 쓰면 바뀐다. 이것 때문에 멈추거나 collect-round를 다시 실행하지 않는다.

## Codex가 할 일
- 05 지시 그대로 한다. `next`가 `label <unit>`이면 base-prepare 없이 바로 판정한다.
- 재기동 전에 입고된 페이지(eun31_ch까지)는 `base/`가 없을 수 있다. 그때 `next`가 `base-prepare --all`을 말하면 1회 실행한다.
- 재기동 후 입고된 페이지에서도 `next`가 `base-prepare --all`을 말하면 그 사실을 `02_codex_report.md`에 한 줄로 남긴다.
  - `_background.log`의 `base-prepare-failed` 줄이 있으면 그 오류 문구도 함께 남긴다.
  - 멈추지 않는다. base-prepare --all을 실행하고 계속한다.
- wait는 AGENTS.md step 4의 한 셀 반복을 그대로 쓴다. 50초 단위 분할 확인은 하지 않는다.
  - 결과 수신을 50초 이하로 나눠야 하는 도구 제약이 실제로 있다면, 그 오류 문구를 `02_codex_report.md`에 한 줄로 쓴다.

## 보고
- `02_codex_report.md`에 base-prepare 실행 횟수를 재기동 전·후로 나눠 한 줄로 쓴다.
- 그 밖의 진행은 01·04·05 지시 그대로다.
