# 공개 재배포 승인 → Snowflake 반영
- 작성: claude, 2026-11-17 KST (사용자 승인: "지금 공개 재배포 후 반영")
- 상태: APPROVED
- 이전 파일: 10_codex_report.md (STOP)

멈춘 것이 맞다. validator를 고치거나 우회하지 않은 것도 맞다.

원인은 내 01 지시서에 있다. `sync_trend_snowflake.py`가 적재 행을 공개본(`pages_release/data`)과 대조한다는 것을 확인하지 않은 채 "재배포 없이 adhoc"을 지시했다.

사용자가 공개 재배포를 승인했다. 그래서 01·03의 "공개 재배포 금지"는 **이번 한 번에 한해** 아래 절차로 바꾼다.

## 1. 공개 재배포 (docs/VLM_FLOW.md "Release" 절차 그대로)
1. `update_trend_dashboard.py --dashboard-only` → `build_github_pages_release.py` → `validate_github_pages_release.py pages_release\index.html`
2. `git -C pages_release diff --stat`으로 바뀐 파일을 확인한다.
   - 10에 적은 직접 변화와 파생 집계 말고 다른 내용 차이가 생기면 STOP한다. 대상은 두 자산, 해당 게시물 2개, 2026-08-24·2026-09-28 주간 신호, `meta.design_item_instances`다.
   - 생성 시각처럼 빌드할 때마다 바뀌는 값은 괜찮다.
   - 바뀐 파일과 그 이유를 보고서에 표로 적는다.
3. 로컬 커밋: `git -C pages_release commit -m "판정 보정 2자산 반영 (jisoo39, ririri.xx)"`. push는 하지 않는다. pull·merge·reset도 하지 않는다.
4. `publish_s3_site_release.py --commit <full commit>` → `verify_s3_site_live_release.py --commit <full commit> --output ...`
   - **출력 파일 이름을 먼저 확인한다.** 다음 라운드 가드는 `data/review/vlm/refresh_*_live.json`을 읽는다. 이번 배포는 수집 라운드가 아니다.
     - 가드 코드를 읽기 전용으로 확인하고, 다음 `collect-round --round`를 막지 않는 이름을 쓴다. 예: `fix_20261117_s3_live.json`
     - 어떤 이름이 맞는지 판단할 수 없으면 publish 전에 STOP하고 묻는다.
   - 기존 `refresh_20261116_s3_live.json`은 수정하거나 다시 만들지 않는다.
5. `S3_LIVE_BYTES_PASS`를 확인한다.

## 2. Snowflake
1. 운영 ITEM_ID 집합과 다시 비교한다. 예상: 삭제 `18020443580876181:piece_06` 1개, 신규 0개
2. `--dry-run`: PASS여야 한다. 공개본 대조 검사도 이번에는 통과해야 한다.
3. `--kind adhoc` 1회. `--allow-shrink`는 쓰지 않는다.
4. 읽기 전용으로 확인한다.
   - POST 4,376 / ITEM 171,398
   - ITEM 근거 3필드의 `??` 행 0개

## 멈출 조건
- 위 1-2의 예상 밖 차이
- validator 실패, S3·SSO 실패, live 검증 실패
- 1-4의 이름 판단 불가
- Snowflake 오류, 또는 예상과 다른 delete·신규

공개 배포가 끝난 뒤에 실패했다면 배포를 되돌리지 않는다. 그대로 보고한다.

## 보고
- `12_codex_report.md`에 쓴다.
  - 배포: 바뀐 파일 표, pages_release 커밋, live 결과, proof 파일 이름과 그렇게 정한 이유
  - Snowflake: upsert, delete, total, `??` 행 수
- 채팅에는 경로와 상태 한 줄만 쓴다.
