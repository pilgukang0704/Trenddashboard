---
name: feedback-handoff-verify-premises
description: Codex 지시서의 전제·범위는 코드/데이터로 확인하고 수로 적기 — 11/16 근거 보정에서 내 지시서 오류로 STOP 2번
metadata:
  node_type: memory
  type: feedback
  originSessionId: 57a70d46-d0b5-4520-848d-600027f752f0
  modified: 2026-11-16T14:52:35.320Z
---

11/16 근거 보정에서 Codex가 두 번 멈췄는데, 둘 다 내가 쓴 지시서 문구 때문이었다.
- "캐러셀 6장째 이후는 대상이 아니다"를 Codex가 이미 라벨링된 151자산에도 적용했다.
- "공개 데이터에는 근거 필드가 없다"는 틀린 전제였다. 전체 payload에는 근거 필드가 있고, 배포 파일로 나눌 때만 빠진다. 그래서 해시 비교가 실패했다.

사용자는 원인을 분석하고 다시는 반복하지 않게 세팅하라고 했다.

**Why:** Codex는 지시서를 문자 그대로 따르고, 전제가 틀리면 STOP한다. 확인하지 않은 전제 하나가 왕복 한 번과 사용자 대기 시간으로 이어진다.

**How to apply:**
- 지시서에 "X에는 Y가 없다" 같은 전제를 쓰기 전에 grep이나 직접 실행으로 확인한다.
- 대상과 제외 범위는 데이터에서 센 수로 적는다.
- 불변 검증은 실제로 배포되거나 적재되는 결과로 정의한다.
- 체크리스트는 handoff/README.md "Claude 지시서 작성 전 확인"에 있다.

[[claude-role-prompts-for-codex]] [[trend-evidence-encoding]] [[feedback-codex-fewer-stops]]

11/17 두 자산 재판정에서도 같은 일이 세 번 더 있었다.
- 손상된 근거를 보고 "piece_02 = 묶은 후디"라고 추측했는데 틀렸다. 실제 묶은 옷은 piece_06이었다.
- Snowflake dry-run이 delete 수를 미리 알려 준다고 가정했지만 그렇지 않다.
- 공개본 대조 검사를 모르고 "재배포 없이 adhoc"을 지시했다.
판정이 걸린 지시는 원본 이미지를 직접 보고 쓰고, 적재·배포 경로는 스크립트의 검사를 읽고 쓴다.

- 11/20: 지시서에 "WinError 3은 status 표시 전용"이라고 썼는데, 같은 함수가 Meta preflight에도 쓰여 첫 계정에서 STOP. 사용자: "자주 멈추게 하지마". → 경고를 무시하라고 쓰기 전에 그 함수의 호출자를 전부 grep하고, 고칠 수 있는 원인(깨진 링크 등)은 라운드 시작 전에 먼저 고친다.
