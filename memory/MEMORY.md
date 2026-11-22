# Memory Index

- [VLM 플로우 워크플로](vlm-flow-workflow.md) — Codex는 판정 JSON만, vlm_flow.py가 나머지; 10/19 상태 28/36 배포·jindamiin 진행, S3 lock 사고 대응
- [디스크 정리](trend-disk-prune.md) — 10/7 data/review 스토어 사본 110.6GB 삭제, prune 자동, 로그 _pruned_store_copies.jsonl
- [최신화 라운드](trend-refresh-round.md) — 11/22 라운드 DONE(a4b0fa8, 4,321게시물·44,114자산), 템플릿 첫 적용 STOP 0; 다음 라운드는 사용자 요청 시
- [운영은 Codex에 프롬프트로](claude-role-prompts-for-codex.md) — flow 단계는 직접 실행 말고 Codex 지시; 11/4부터 handoff/<날짜_주제>/NN_*.md 파일로 주고받음
- [Codex 멈춤 줄이기](feedback-codex-fewer-stops.md) — 지시끼리 충돌하면 STOP 남발; 11/13 wait 방치·경로 오타 STOP → AGENTS 보강; 진행 확인은 base_task 갱신 시각까지
- [디자인 타입 도식화](design-type-flats.md) — 11/05 API 시범 20장 후 Codex 이미지 생성으로 전환, handoff/2026-11-05_design-type-flats
- [S3 단독 호스팅](trend-s3-hosting.md) — 11/13 전환 완료, 공개 주소 site/index.html, push 금지·무효화 불필요
- [Snowflake 적재 설계](trend-snowflake-warehouse.md) — 11/4 IG_TREND_POST·ITEM 2개 테이블 설계(docs/SNOWFLAKE_WAREHOUSE.md), 구현은 Codex, SVC 키페어
- [근거 한글 깨짐](trend-evidence-encoding.md) — 11/16 원인(PowerShell 파이프 US-ASCII)·재발 방지 적용; 11/17 보정 완료, 운영·Snowflake `??` 0
- [지시서 전제 확인](feedback-handoff-verify-premises.md) — 11/16~17 내 지시서 오류로 Codex STOP 반복; 전제는 코드·원본 이미지로 확인, 범위는 수로, 검증은 배포물로
- [자체 비전 모델 구상](trend-local-vision-model.md) — 11/16 Codex 판정을 자체 모델 미리 채우기로 줄이는 안, 라운드 우선, 라운드 후 OneDrive로 맥북 이전 뒤 진행(미착수)
- [공식 라운드 절차](trend-official-round-workflow.md) — 11/20 방식이 공식; 다음 라운드는 handoff/ROUND_TEMPLATE.md 복사해 01 지시서
