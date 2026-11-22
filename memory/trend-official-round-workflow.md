---
name: trend-official-round-workflow
description: 11/20 라운드 방식이 공식 절차 — 다음 라운드는 handoff/ROUND_TEMPLATE.md를 복사해 01_claude_prompt.md 작성
metadata:
  type: project
---

사용자 결정(2026-11-20): 11/20 라운드 진행 방식을 공식 워크플로로 삼는다. 다음 라운드도 같은 방식으로 진행한다.

**How to apply:** 사용자가 "다음 라운드 시작"을 요청하면 순서는 아래와 같다.
1. fresh status를 직접 확인한다. 오류 문구가 있으면 호출자를 grep하고, 원인을 먼저 고친다.
2. `handoff/ROUND_TEMPLATE.md`를 복사해 `handoff/<날짜>_round/01_claude_prompt.md`를 만든다.
   - 날짜, 직전 커밋, 직전 공개 수치는 REBOOT_HANDOFF 맨 위에서 채운다.
3. Codex에는 한 줄 지시만 준다.

진행 확인 요청이 오면 템플릿 끝의 "Claude 쪽 점검" 항목을 본다. DONE 보고가 오면 증빙을 직접 대조한다.

**핵심 구성**
- 수집기가 입고 직후 base/를 준비한다(vlm_flow.py prepare_base_packages).
- wait는 한 셀 반복으로 한다.
- 배포는 S3 1회, Snowflake 1회다. push하지 않는다.

**Why:** 11/20 개선 결과
- base-prepare 대기가 회당 약 6분에서 0회로 줄었다.
- wait가 회당 6호출에서 1호출로 줄었다.
- 라운드가 STOP 1회(경로 오류) 외에는 멈추지 않고 끝났다.

관련: [[trend-refresh-round]], [[claude-role-prompts-for-codex]], [[feedback-handoff-verify-premises]]
