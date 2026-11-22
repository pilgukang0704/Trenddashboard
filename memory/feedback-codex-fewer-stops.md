---
name: feedback-codex-fewer-stops
description: "User finds Codex stops too frequent; Claude's handoff instructions must not contradict each other and must give Codex a decide-and-continue rule"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6c357cac-9caa-4063-8d5d-ad0bf542a457
  modified: 2026-11-13T11:33:49.623Z
---

User (2026-11-07): "너무 잦은 멈춤" after Codex STOP at 17 (9/200 pilot images).

**Why:** The stop was caused by Claude's own contradictory instruction (adhoc sync before release, for already-public posts, so warehouse validate_rows failed by design). Contradictions in handoffs turn into Codex stops.

**How to apply:** Before writing a handoff, check every requested step against the existing validators/order (e.g. adhoc sync only passes for IS_RELEASED=false posts; public-post label changes go via next round release then `--kind round` sync). AGENTS.md now has "When not to stop" (2026-11-07): non-destructive order conflicts are resolved by Codex and noted, not stopped on. 2026-11-13: another idle mode — Codex backgrounded `wait` and watched the dead session ~2 h while 15 pages piled up (wait itself returns in ≤14 min). AGENTS loop step 4 now says foreground `wait --max-seconds 600`, timeout 900 s, never end turn on wait. When user asks "잘하고 있나", check base_task.json mtimes vs collector progress, not just errors. Related: [[claude-role-prompts-for-codex]], [[trend-refresh-round]].
- 11/16: Codex가 wait를 node_repl/js(execFile)로 돌려 300초 MCP 제한(`timed out awaiting tools/call after 300s`)에 결과 유실 → wait 1회당 도구 호출 7~8번. AGENTS step 4를 `wait --max-seconds 270` + 셸 exec_command + 긴 yield로 변경, handoff/2026-11-16_round/03. 진단은 ~/.codex/sessions/<날짜>/rollout-*.jsonl의 function_call/output 쌍으로 함. node_repl의 tool_timeout_sec 올리기는 앱 관리 전역 설정이라 하지 않음.
