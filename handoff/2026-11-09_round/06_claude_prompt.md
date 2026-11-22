# 06 — 공개 Base가 옛 overlay에 덮이는 문제 수정 후 릴리스
- 작성: claude, 2026-11-10 KST
- 이전 파일: 05_codex_stop.md
- 상태: 사용자 승인 (Codex 보고를 받은 뒤 사용자가 수정을 요청함)

## 05 STOP 확인 결과 (Claude가 읽기 전용으로 전수 비교)

`update_trend_dashboard.load_direct_review_posts()`가 `codex_visual_labels.json`(8/27)과 `data/review/agent_vlm_*_decisions.json`(1,521개)을 합친다. 그 결과가 `ensure_asset_classifications`에서 운영 Base를 덮는다.
운영 Base에 있는 overlay 자산 41,351장 가운데 **3,109장이 운영 Base와 다르다**.

| 구분 | 장수 | 원인 |
|---|---:|---|
| 빈 디자인 재판정 범위 | 441 | 파일럿 158(이미 11/08에 옛 Base로 공개됨), b1 132, b2 133, b3 18 |
| 그 밖의 범위 | 2,668 | 10/07 TK→TO 이전, detail-commit base_fix, 11/05 B 재판정 등. 운영 Base만 고치고 overlay 조각은 그대로 둠 |
| ↳ 공개 범위(week_start ≥ 2026-08-03) | 688 (+07-27 주 84) | |

예전 무결성 보정 도구(`scoped_base_integrity_correction`, `~0000…` / `zzzzzzzz_replay_projection` 조각)는 overlay에 보정 조각을 써서 이 문제를 피했다. 10월 이후 생긴 경로(base_fix, 규칙 이전, relabel)는 운영 Base만 쓴다.
운영 Base는 모든 commit 검사·validator·Snowflake가 기준으로 삼는 값이다. 그러니 overlay가 운영 Base를 이기는 우선순위 자체가 원인이다. 조각을 하나씩 추가하는 식으로 막지 않는다.

## 할 일

1. **우선순위 수정** (`update_trend_dashboard.ensure_asset_classifications`)
   - 운영 Base 자산의 상태가 terminal이면(reviewed / labeled / reviewed_no_fashion / skipped_carousel_limit) 운영 Base를 그대로 쓴다. overlay는 무시한다.
   - overlay는 운영 Base에 그 자산이 없거나 pending_vlm일 때만 채운다. `nofashion` 별칭 처리는 유지한다.
   - `scoped_base_integrity_correction.py`의 replay 검증이 새 우선순위에서도 같은 뜻으로 통과하게 맞춘다. 조건: 보정 대상은 candidate Base 값으로 재구성되어야 한다. 검사를 빼거나 완화하지 않는다.
   - 이 두 파일의 수정을 이번 프롬프트로 허용한다. 다른 helper·validator·스토어·overlay 파일은 고치지 않는다.
2. **회귀 테스트**
   - 운영 Base가 reviewed이고 overlay가 다른 값이면 운영 Base를 쓴다.
   - 운영 Base가 pending이거나 없으면 overlay로 채운다.
   - integrity 보정 replay 테스트(기존 `test_scoped_base_integrity_correction.py`)가 통과한다.
3. **재빌드와 전수 대조**
   - 대시보드와 공개본을 다시 빌드한다.
   - **공개 자산 전체**(355장만이 아니다)에서 Base(item_labels·parent/mid 집합·classification_status)가 운영 Base와 같은지 확인한다. 기대 결과는 불일치 0이다.
   - Detail은 05와 같은 방식으로 다시 확인한다.
   - 공개 validator와 UI 수치 6건, 19개 테스트를 다시 확인한다.
4. **push 전 보고 후 승인 대기** (`07_codex_report.md`)
   - 공개 Base가 바뀌는 자산 수를 현재 live와 비교해 원인별(빈 디자인 범위 / 그 밖)로 적는다. 주요 키 변화 상위 10개도 적는다(예: TK→TO).
   - 게시물·자산 수 변화를 적는다. 감소가 있으면 1 % 기준으로 판단한다.
   - **보고한 뒤 승인을 기다린다. push하지 않는다.**
5. 승인 후 진행한다:
   - 11/09 라운드 1회 공개. 커밋 메시지는 `최신화 라운드 2026-11-09 반영 (전 계정)`이다.
   - live verify를 `--output data\review\vlm\refresh_20261109_live.json`으로 실행한다.
   - `sync_trend_snowflake.py --kind round --round 2026-11-09`를 1회 실행한다.

## 중지 조건
- 수정 후에도 공개 Base 불일치가 0이 아니면 `08_codex_stop.md`에 남은 사례 5개와 원인을 쓰고 멈춘다.
- validator·RESTORE_FAILED·S3/SSO·lock 실패는 AGENTS 규칙대로 처리한다.
- 수집·라벨은 끝났다. 다시 실행하지 않는다.
