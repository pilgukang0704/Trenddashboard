---
name: design-type-flats
description: "디자인 타입 카드용 도식화 이미지 — API 시범(11/05) 후 Codex 이미지 생성으로 전환, handoff/2026-11-05_design-type-flats"
metadata:
  node_type: memory
  type: project
  originSessionId: 6c357cac-9caa-4063-8d5d-ad0bf542a457
  modified: 2026-11-05T06:19:48.670Z
---

카드 이름 옆 빈칸에 디자인 타입별 도식화(테크니컬 플랫)를 넣는 작업이다. 예전 코드 생성 SVG(`assets/design_type_cad/`)는 모양이 이상해서 취소됐다.

- 11/05 Claude가 OpenAI API로 시범 20장을 만들었다(`assets/design_type_flats/generated/pilot_20261105/`).
  - gpt-image-2 + `{라벨} 의 도식화 형태의 이미지 생성해줘. 정면 1개만, 흰 배경, 글자와 로고 없이.`
  - 17장 양호. 액세서리 3장은 색칠된 실물처럼 나왔다 → 문장에 "흑백 선화로"를 추가하기로 했다.
  - 문장만 쓰면 gpt-image-2는 CC 로고가 들어간 시트를, chatgpt-image-latest는 회색 만화풍을 낸다.
- 사용자 결정: API 비용 대신 **Codex 토큰(이미지 생성)**으로 만든다. 지시서는 `handoff/2026-11-05_design-type-flats/01_claude_prompt.md`다(시범 비교 5장 → 승인 → family별 진행).
- 대시보드 적용(web/ webp, approved.json, 카드 연결)은 사용자 검수 뒤에 한다.

관련: [[claude-role-prompts-for-codex]]
