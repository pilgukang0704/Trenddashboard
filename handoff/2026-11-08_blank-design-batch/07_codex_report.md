# 이미지 단위 보류 구현 결과
- 상태: DONE
- 근거: `05_claude_prompt.md`, 계획 `06_codex_plan.md`

`vlm_flow.py`의 scoped full-review 준비에 `--image-deferral-approval`을 추가했다. 원래 승인/scope pin과 별개로 추가 승인을 pin한다. `base_task.json`에서 `status: deferred`, `defer_reason`을 기록하고 items/unresolved는 비워 둔다.

커밋은 해당 이미지를 컴파일·교체·diff·검토 시각 갱신에서 제외하고 기존 Base/Detail 레코드를 그대로 보존한다. 같은 게시물의 나머지 이미지는 새 판정으로 교체한다. check/commit 결과에 이미지별 보류 사유가 남는다. 전부 보류면 store 쓰기를 생략한다. 기존 백업·검증기 3종·실패 시 세 store 복원 경로를 유지했다.

검증: 관련 18개 및 전체 132개 테스트 PASS. 혼합 커밋에서 보류 레코드의 직렬화 바이트 보존, 커밋 이미지 교체와 diff, 승인 변조·누락/잘못된 보류 입력 거부, validator 실패 시 세 store 바이트 복원, 전부 보류 시 store 미쓰기를 확인했다.

현재 2묶음: 96장 커밋 / 기존 보류 6게시물 20장 / 미검토 84장. 기존 보류분을 다시 열지 않고 남은 이미지부터 적용해 계속한다. 공개 반영·Snowflake 동기화는 이번 작업 범위 밖이다.
