# 두 자산 보정 공개 배포 및 Snowflake 반영
- 작성: codex, 2026-11-17 KST
- 상태: DONE
- 이전 파일: 11_claude_prompt.md

11의 이번 1회 공개 재배포 승인을 적용한다. 완료된 두 자산 판정·커밋을 반복하지 않고 기존 Release 절차와 validator를 사용한다.

배포 proof는 `data/review/vlm/fix_20261117_s3_live.json`으로 정했다. 기존 파일 없음 확인. scripts/vlm_flow.py의 require_previous_round_release는 `refresh_*_live.json`만 읽고, Git log 전체에서 제목이 `최신화 라운드 `로 시작하는 커밋의 해당 시점 release_report와 proof를 대조한다. 따라서 별도 fix proof는 라운드 증빙으로 오인되지 않으며 기존 refresh_20261116_s3_live.json과 기존 라운드 커밋을 보존하면 다음 라운드의 기존 완료 확인 경로도 유지된다. 가드·scope·기존 proof는 수정하지 않는다.

## 공개 빌드 및 배포 전 비교

- update_trend_dashboard.py --dashboard-only 완료(전체 원천 4,376게시물).
- build_github_pages_release.py: READY. validate_github_pages_release.py pages_release/index.html: PASS.
- 공개 범위: 50계정 / 4,175게시물 / 42,588자산, 전후 동일. 전체 원천과 공개 범위는 구분한다.
- 직전 로컬 release 커밋 `1c56145eb68b77aa4e2966b750249e533a73c3f9`의 실제 split 파일을 읽어 새 공개 payload와 전 필드 비교했다. 허용 대상 밖 차이 0개. index.html의 데이터 manifest를 제외한 HTML·스크립트·스타일 바이트 동일.
- 실제 payload 차이: jisoo39 자산 design_instances·item_labels·primary_design_terms 및 해당 게시물 item_labels·primary_design_terms, ririri.xx 자산 design_instances, 2026-08-24·2026-09-28 각 주의 design_type/structural_detail/surface_detail signals, meta.design_item_instances(171,399→171,398). 그 외는 meta.generated_at_kst 및 design_signals.generated_at_utc 생성 시각뿐이다.
- 아래 표를 작성하고 git diff --stat을 확인한 뒤 로컬 커밋·publish를 진행한다. 9개 나머지 data JSON 바이트는 그대로다. 새 content hash 파일은 Git staging 전 untracked여서 최초 diff --stat의 5개 경로 외에 새 JSON 3개가 추가로 표시된다.

| 변경 파일(이전 → 새 파일) | 이유 |
| --- | --- |
| data/core-1c772c5812.json → data/core-180ad88fa7.json | 두 주간 signals, item 수 및 생성 시각 변경 |
| data/posts-2026-08-0fc217d927.json → data/posts-2026-08-74d56c7b93.json | ririri.xx 지정 자산의 속성·디자인 신뢰도 재판정 |
| data/posts-2026-09-b774744d01.json → data/posts-2026-09-4681ae773f.json | jisoo39 지정 자산 재판정, piece_02 재분류 및 piece_06 삭제와 게시물 파생 값 |
| index.html | 위 세 파일의 content hash 참조 변경, manifest 외 UI 바이트 불변 |
| release_report.json | source/Base/index hash, data manifest, total_bytes 및 aggregate_progress.updated_at_kst 갱신 |

기존 11/16 round proof의 SHA-256은 `abd81972f23bc099d592db4c0d7aa614a5158babbd3fb3638f3361b4d5e90c56`이다. 종료 시에도 동일하여 보존을 확인했다.

## 공개 배포 결과

- 로컬 pages_release 커밋: `f09b6165ae6e97dd1212056eebf11109365a62d1`.
- 커밋 메시지: `판정 보정 2자산 반영 (jisoo39, ririri.xx)`.
- staged diff: JSON rename 3개 포함 논리 파일 5개, 18 insertions / 18 deletions. 로컬 작업 트리 clean. GitHub push·pull·merge·reset 없음.
- publish_s3_site_release.py: **S3_PUBLISHED**, 총 13파일 / 신규 업로드 4(index+변경 JSON 3) / 재사용 9. TTL 0 정책 확인, invalidation 불필요.
- verify_s3_site_live_release.py: **S3_LIVE_BYTES_PASS**, index와 JSON 12개 전체 실바이트 검증.
- proof: **data/review/vlm/fix_20261117_s3_live.json**. 별도 보정 배포 이름으로 저장했고 기존 round proof는 덮어쓰지 않았다.
- 배포 후 기존 11/16 round proof의 SHA 동일 확인. 실제 require_previous_round_release(2026-11-16, 50계정)를 읽기 전용으로 호출해 **PASS** 확인. 새 수집 라운드는 시작하지 않았다.

## Snowflake 결과

- 배포·live 검증 후 SELECT로 ITEM_ID 집합을 다시 비교: 운영 POST 4,376 / ITEM 171,399, 로컬 POST 4,376 / ITEM 171,398.
- POST 삭제·신규 0, ITEM 삭제 예상은 `18020443580876181:piece_06` 한 개, 신규 0. 승인된 예상과 일치한다.
- dry-run **DRY_RUN_PASS**, sync_id `20261117_111348`. 보고: outputs/snowflake_sync/20261117_111348.json. 공개본 대조 release_multisets를 포함한 기존 검증 전부 PASS.
- --kind adhoc **정확히 1회**, **SYNCED**, sync_id `20261117_111509`. 보고: outputs/snowflake_sync/20261117_111509.json. --allow-shrink 사용 없음. 재시도 없음.

| 운영 테이블 | upsert | delete | 최종 total |
| --- | ---: | ---: | ---: |
| IG_TREND_POST | 4,376 | 0 | 4,376 |
| IG_TREND_ITEM | 171,398 | 1 | 171,398 |

적재 후 Snowflake 연결 도구의 SELECT로 독립 확인했다.

- POST **4,376** / ITEM **171,398**.
- ITEM 근거 3필드 visible_evidence/separation_evidence/uncertainty_notes의 `??` 행: **0개**.
- 삭제 대상 `18020443580876181:piece_06` 존재 행: **0개**.
- `18020443580876181:piece_02`가 BASE_ITEM_CODE=TO인 행: **1개**, 기존 ID 유지.
- jisoo39 지정 자산 ITEM **6개**, ririri.xx 지정 자산 ITEM **4개**.
- 이번 sync_id가 기록된 ITEM **171,398개**.

## 종료 확인 및 다음

- 배포·동기화 후 v2 scope의 두 자산 밖 Base·Detail 전체 레코드 digest는 각각 baseline과 동일하다.
- 기존 refresh_20261116_s3_live.json 불변, 별도 fix proof는 위 커밋과 S3_LIVE_BYTES_PASS에 연결되어 있다.
- 최종 pages_release 작업 트리 clean. 수집·재판정·패키지 재커밋·GitHub push·pull·merge·reset 없음. validator·scope·manifest 직접 수정 없음.
- fresh status: finish queued=0 / running=null / worker_alive=false / halted=null.
- status next: `refresh round 2026-11-16 collected (50/50): release once to S3 for the whole round if not yet published (local commit, no push)`.
- 11/16 round 배포와 이번 1회 보정 배포는 모두 완료됐다. 위 조건부 안내로 재배포하지 않는다. 이번 지시의 남은 실행 작업은 없으며 새 수집 라운드는 사용자 요청을 기다린다.
