---
name: trend-disk-prune
description: Trend_dashboard data/review 127GB→17GB 정리(10/7) — 무엇을 지웠고 무엇을 남겼는지, 자동 정리 규칙
metadata:
  type: project
---
2026-10-07 사용자 승인으로 Trend_dashboard `data/review`의 운영 데이터 사본 2,620개(110.6GB)를 삭제했다. 127GB → 17GB, C: 여유 401 → 512GB.
- 원인은 이미지가 아니라 커밋마다 Base/Detail/신호 스토어를 통째 복사한 백업(backups/*)과 옛 레인의 detail/base .candidate/.prestate/.json, signals.json 사본이었다(이미지는 약 11GB).
- 삭제 대상은 terminal 패키지(COMMITTED/ABORTED, 닫힌 design_codex, PASS proof, CLOSED이면서 archive된 admission)이고, 크기 5MB 이상인 사본 파일명만이다. 최근 terminal 10건과 진행 중 패키지는 남겼다.
- 남긴 것은 Detail QA(amend/rereview)에 필요한 decisions, semantic, source, manifest, items, candidates, reports, locks, proofs, closures, 이미지다. 이미지(4번)는 사용자 지시로 정리하지 않았다.
- 삭제 목록 로그는 `data/review/vlm/_pruned_store_copies.jsonl`. 명령은 `vlm_flow prune [--apply]`(기본은 dry-run). base-commit / detail-commit / archive 성공 후 자동 실행된다. AGENTS.md "Disk hygiene" 절과 VLM_FLOW.md 표에 Codex용 안내를 넣었다.

**Why:** 신규 35명을 진행하면 사본이 커밋당 150~250MB씩 다시 쌓인다. 
**How to apply:** 옛 패키지에 backups 사본이 없는 건 정상이다. 복구가 필요하면 production 스토어와 decisions에서 재구성한다. 관련: [[trend-vlm-flow]]
