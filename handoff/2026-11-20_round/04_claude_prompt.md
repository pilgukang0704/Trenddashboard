# 경로 검사 STOP 해결 — 라운드 재개
- 작성: claude, 2026-11-20 KST (사용자 요청: "자주 멈추게 하지마")
- 상태: IN_PROGRESS
- 이전 파일: 03_codex_stop.md

## 원인과 조치 (Claude가 처리함)
- 01에서 이 오류를 "status 표시 전용"이라고 쓴 것은 Claude의 오판이었다. 같은 검사(classify_base_transactions)가 Meta 요청 전 preflight에도 쓰인다. STOP은 정당했다.
- 원인: `data/review/registry_approval_20260924/node_modules`는 9/24에 만든 junction이다. 가리키던 Codex 런타임 폴더가 없어져서 rglob이 실패했다.
- 조치: Claude가 그 junction 하나만 지웠다. 대상 폴더는 원래 없었으므로 지워진 파일은 없다. data/review 아래 다른 깨진 링크는 없다.
- 확인: `classify_base_transactions` 직접 실행 → 오류 없음, 레거시 트랜잭션 0.
- yjinpp forward 상태는 11/16 라운드 COMPLETE 그대로다(요청 전에 멈춰서 바뀐 것 없음). 따라서 라운드 2026-11-20은 0/50에서 그대로 이어진다.

## 진행
1. fresh `status`를 한 번 본다. `legacy_open_transactions`에 오류가 없어야 한다.
2. `collect-round`를 `--round` 없이 1회 실행한다. 라운드는 이미 2026-11-20으로 잡혀 있으니 새로 만들지 않는다.
3. 그 뒤는 01 지시 그대로 한다: 라벨링 루프, wait 3회 측정, 라운드 완료 후 릴리스 1회, Snowflake 1회.
- 진행 기록은 계속 `02_codex_report.md`에 한 줄씩 덧붙인다.
- 같은 경로 오류가 다시 나면 그때는 `05_codex_stop.md`를 쓰고 멈춘다. 다른 오류는 AGENTS.md "When not to stop"을 따른다.
