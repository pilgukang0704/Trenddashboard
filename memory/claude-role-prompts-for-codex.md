---
name: claude-role-prompts-for-codex
description: 트렌드 대시보드 운영 작업(판정·commit·archive·collect·release)은 Claude가 직접 실행하지 말고 Codex용 프롬프트를 써 준다
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6c357cac-9caa-4063-8d5d-ad0bf542a457
  modified: 2026-11-04T11:50:51.223Z
---

flow 단계(detail-prepare, commit, collect, release 등)는 Claude가 직접 실행하지 않는다. 사용자가 Codex에 붙여넣을 한국어 프롬프트를 써서 준다.
여기에는 현재 상태, next, 진행 순서, 중지 조건을 담는다.

**Why:** 10/16에 Claude가 archive 뒤 Detail까지 이어서 하겠다고 제안했다. 사용자가 "너가 하지 말고 코덱스한테 시켜야지 프롬프트"라고 정정했다. 운영은 Codex가 맡는다.

**전달 방식 (2026-11-04, 사용자):** 지시는 채팅 블록이 아니라 `handoff/YYYY-MM-DD_<주제>/NN_claude_prompt.md` 파일로 쓴다. Codex는 같은 폴더에 `NN_codex_plan|report|stop.md`로 답한다(규칙은 handoff/README.md, AGENTS.md "Handoff files"). 사용자가 Codex 보고를 확인해 달라고 하면 그 폴더의 최신 codex 파일부터 읽는다. Codex에는 "handoff/<폴더>/<파일> 읽고 진행" 한 줄만 보내게 한다.

**How to apply:** Claude는 점검·진단만 한다(status, lock, 프로세스 확인). 사용자가 명시적으로 승인한 단발 복구(예: stale lock 제거 후 archive 1회)만 직접 실행한다. 그 뒤는 프롬프트로 넘긴다. 관련: [[vlm-flow-workflow]]
