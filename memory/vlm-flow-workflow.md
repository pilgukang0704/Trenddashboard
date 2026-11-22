---
name: vlm-flow-workflow
description: 이 프로젝트(인플루언서 VLM 트렌드 대시보드)의 현재 작업 구조 — Codex는 이미지 판정 JSON만, scripts/vlm_flow.py가 나머지; 10/5~10/6 개편 내역과 운영 상태
metadata:
  type: project
---

**역할 분담**: VLM(이미지 판정)은 Codex가 한다(사용자 결정). Claude는 워크플로 설계·점검·모니터링을 맡는다. 상세 규칙은 `AGENTS.md`(Codex용 짧은 규칙)와 `docs/VLM_FLOW.md`에 있다.

**흐름 (`scripts/vlm_flow.py`)**
- 명령: `status`, `collect`, `base-prepare`, `base-check`, `base-commit`, `archive`, `detail-prepare`, `detail-check`, `detail-commit`, `detail-redo`.
- 패키지 위치: `data/review/vlm/<계정>/p<page>_<run>/{admit,base,s3}`, `detail_<ts>/`.
- 생산 반영은 기존 감사된 헬퍼를 쓴다.
  - Base: apply_scoped_base_batch, close_scoped_base_batch
  - Detail: detail_transaction_lane와 workflow_proposal_compiler 함수
- 백업이 있고, 검증기 3개(pipeline, engine, policy)가 실패하면 자동 복구한다.
- v2(10/6~): Codex가 이미지를 한 번 열 때 base_task.json 아이템 행에 Base와 Detail을 함께 쓴다.
  - `detail-prepare`가 판정을 자동으로 옮기고, Codex는 바로 `detail-commit`한다.
  - 후보 용어: `data/review/vlm/_candidates/<KEY>.json`.
- 요청당 게시물 수 단계 시험(10/6 사용자 승인): 3개로 시작해 조건을 채우면 5개로 올린다.
  - 증가분이 10%를 넘거나 사용량이 50% 이상이면 한 단계 후퇴한다.
  - 상태 파일: `data/processed/meta_page_size_trial.json`.
  - 코드 상한은 `MAX_META_MEDIA_PAGE_SIZE=5`다.

**Why**
- 구 방식(워커 제안, 루트 재검토, 독립 감사, 핀맵)은 시간당 6.6장이었다.
- 새 방식 v1은 시간당 36.5장이다(10/5~10/6 20페이지 실측).

**검증 원칙**
- 코드를 바꿀 때는 샌드박스(scratchpad, 짧은 경로 `sb`)에서 실제 페이지를 재생한다. 운영 결과와 같은지 비교한 뒤에 운영에 반영한다.
  - 경로가 260자를 넘으면 실패하므로 폴더 이름을 짧게 유지한다.

**주의할 점**
- Detail을 이미지 재확인 없이 채우는 문제가 첫날 발생했다.
  - `detail-check`가 신뢰도 50% 이상 동일 시 거절한다.
  - 이미 반영된 것은 `detail-redo`로 재작업한다.
- 구 문서와 구 버전 코드는 `docs/archive/legacy_20261005/`에 보관했다.

**핵심 범주 품질 규칙 (10/6, 사용자 지적 후 추가)**
- 핵심 범주는 아우터, 이너, 바텀, 신발, 가방, 모자다. 보이면 디자인 타입을 반드시 정한다.
  - 가장 가까운 용어를 고르고, 확신이 낮으면 신뢰도를 낮춘다.
  - 비울 때는 메모를 `NOT_VISIBLE:`로 시작해 이유를 적는다.
- 아우터·이너·바텀은 속성 2개 이상을 채운다.
- 패키지 핵심 비율이 60% 미만이면 검사가 실패한다.
- 계기: 새 방식 첫 주의 핵심 디자인 타입 비율이 41~67%였다. 예전 두 명 검토 방식은 75~85%였다.
- 재작업 대기열: `data/review/vlm/REDO_QUEUE_20261006.txt`.

**운영 상태 (10/19 13:14 KST, 사용자 재부팅 전)**
- 신규 36계정 큐: 28/36 배포 완료. 29번째 `jindamiin` 4페이지(45자산) Base 판정 15/45 저장, 미커밋.
- Codex 인계 메모: `docs/REBOOT_HANDOFF.md`(Codex가 직접 갱신). 재개 시 그 파일과 fresh status를 기준으로 한다.
- 8/3 이전 보류분(Base 1087 / Detail 1830)은 범위 밖이다.

**S3 publish lock 사고 (10/16)**
- `.dashboard_media_publish.lock`은 정상 종료나 예외 시 finally에서 지워진다. 파일이 남아 있으면 프로세스가 강제 종료된 것이다.
- 확인 순서: lock의 pid가 살아 있는지, plan_sha256이 해당 unit의 `s3/plan.json`과 같은지 본다. 그다음 사용자 승인을 받는다.
- 삭제는 auto-mode 분류기가 막는다. 사용자에게 `! rm ...`로 직접 지우게 한다.
- 이후 archive를 1회 재실행했고 ARCHIVED가 나왔다(이미 올라간 파일은 재사용됨).
- PC가 느릴 때(10/19) 남아 있는 VLM 파이썬은 없었다. 원인은 Defender 스캔, 그리고 10/14에 띄운 Codex CLI와 Snowflake MCP가 계속 떠 있던 것으로 보인다.
