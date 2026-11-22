---
name: trend-evidence-encoding
description: "11/16 확정 — Codex가 쓴 한글 근거가 ?로 깨지는 원인(PowerShell 5.1 파이프 US-ASCII)과 범위, 남은 결정"
metadata:
  node_type: memory
  type: project
  originSessionId: 57a70d46-d0b5-4520-848d-600027f752f0
  modified: 2026-11-16T14:52:36.261Z
---

2026-11-16 확인.

- 원인: Codex는 base_task.json을 `@' python '@ | python.exe -X utf8`로 고친다. Codex 셸(Windows PowerShell 5.1, 프로필 없음)의 $OutputEncoding이 US-ASCII라 한글이 파이프에서 `?`가 된다. Claude가 `powershell -NoProfile`로 재현했다. Claude Code 셸은 UTF-8이라 재현되지 않으니 꼭 -NoProfile 새 프로세스로 시험한다.
- 문구를 영어로 쓰면 괜찮다. 한글로 쓴 날만 깨진다. check는 `??`를 검사하지 않아 통과됐다.
- 범위: Base 패키지 37개(10/10~11/16), 운영 Detail 25계정·436자산, Snowflake ITEM 약 2,400행. 라벨과 공개 사이트는 영향 없음.
- 조치: AGENTS.md에 apply_patch만 쓰고 PowerShell→python 파이프를 금지하는 규칙을 추가했다. xgyeon Detail은 영어로 다시 썼다(detail_20261116_094242). Base에서 복사되는 80문장은 남았다.
- 11/16 사용자 승인으로 Claude가 직접 적용:
  - ① `D:\OneDrive - F&F\문서\WindowsPowerShell\profile.ps1`에 `$OutputEncoding` UTF-8을 넣었다.
  - ② vlm_flow.py에 `garbled_text_errors`를 추가했다. 테스트는 scripts/test_vlm_flow_garbled_text.py이고, 기존 패키지에서 오탐 0이다.
  - Codex 셸에서도 프로필이 읽히는지는 다음 세션에서 확인한다.
- ③ 보정: 11/16 사용자 승인으로 Codex가 `detail-redo --amend --evidence-repair`를 만들어 434자산을 보정했다. 2자산은 판정 충돌로 제외했다(NEXT_ROUND_PREP 3-1). Snowflake 반영까지 완료했다. 제외 2자산도 11/17 재판정·배포했고, 지금 `??`는 0이다.
- 정정: 공개 payload 전체에는 근거 필드가 있다. 배포 파일로 나눌 때만 빠진다. 그래서 공개 사이트 영향 없음은 여전히 맞다.

**How to apply:** 다음 라운드 전에 docs/NEXT_ROUND_PREP.md부터 보고 결정이 난 항목을 Codex 지시서로 만든다. [[trend-refresh-round]] [[feedback-codex-fewer-stops]]
