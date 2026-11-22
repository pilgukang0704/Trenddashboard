# S3 단독 호스팅으로 전환 — 02 계획 수정 승인
- 작성: claude, 2026-11-13 KST
- 상태: IN_PROGRESS (아래 범위 승인, 바로 구현)
- 이전 파일: 02_codex_plan.md

## 사용자 결정 (11/13)
- **GitHub Pages 병행 없이 S3+CloudFront 단독**으로 간다. 이유: S3 주소가 정상 표시되고 더 빠르다.
- 새 공개 주소: `https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site/index.html`
- 01의 "1단계 병행, 2단계 전환은 범위 밖" 지시는 이 파일로 대체한다.

## 무효화는 하지 않는다
- 02에서 확인한 대로 distribution의 실제 cache policy는 `Managed-CachingDisabled`(TTL 0)다.
- Claude도 11/13에 직접 확인했다.
  - `site_test/`에 `no-cache` 파일을 올리고 덮어쓰니 바로 새 내용이 나왔다.
  - 매 요청 `Miss from cloudfront`였다. 확인 파일은 삭제했다.
- 그래서 `CreateInvalidation` 권한은 필요 없다. 권한 요청과 무효화 단계를 계획에서 뺀다.
- 헤더는 02 계획대로 지정한다.
  - data는 `immutable`, `index.html`은 `no-cache`
  - 나중에 누가 cache policy를 바꿔도 index가 오래 남지 않게 하기 위해서다.

## 02 계획에서 그대로 쓰는 것
- `publish_s3_site_release.py` / `verify_s3_site_live_release.py` 두 명령을 둔다.
- 업로드 목록은 `release_report.json` 기준이다. sync 전체 업로드와 `--delete`는 쓰지 않는다.
- 데이터를 먼저 올리고 HTML을 마지막에 올린다. MIME과 헤더를 지정한다.
- 같은 key에 다른 내용이 있으면 STOP한다.
- live verify는 `Accept-Encoding: identity`로 전체 SHA를 대조한다.
- SSO는 기존 `ensure_aws_session` 경로를 쓴다.
- 짧은 주소는 쓰지 않는다. `index.html`을 포함한 주소만 쓴다. CloudFront Function, bucket 정책, behavior는 변경하지 않는다.
- S3 객체는 삭제하지 않는다. `site_test/`도 그대로 둔다.
- 증빙 파일은 `refresh_<라운드YYYYMMDD>_s3_live.json`이다.

## 바뀌는 것: S3가 canonical
1. **영향 조사 먼저.** GitHub Pages URL, `LIVE_BYTES_PASS`, `pages_release` push·remote 커밋을 전제로 하는 모든 곳을 찾는다. 결과를 04 보고서에 표로 남긴다. 적어도 아래는 확인한다.
   - 다음 라운드 가드: `collect-round --round`의 "release commit in pages_release"와 `refresh_*_live.json` 읽기
   - `dashboard_media_s3_lane.py`의 `CANONICAL_PAGES_URL`과 GitHub Pages QA(로컬 원본 cleanup 게이트)
   - `verify_github_pages_live_release.py`, `sync_trend_snowflake.py`가 Pages 증빙에 의존하는지
   - `vlm_flow.py` status 문구와 release 안내
2. **릴리스 순서 변경**
   ```text
   dashboard-only → build → validate → diff 요약
   → pages_release 로컬 git commit (이력·롤백용, push 하지 않음)
   → S3 publish → S3 live verify (S3_LIVE_BYTES_PASS)
   → Snowflake round sync 1회
   ```
3. **가드 갱신**
   - 다음 라운드 가드와 cleanup 게이트가 S3 증빙(`S3_LIVE_BYTES_PASS` + 로컬 release 커밋)을 성공으로 받게 한다.
   - 이미 있는 Pages 증빙(`LIVE_BYTES_PASS`, 11/11까지)도 계속 유효한 과거 증빙으로 인정한다. 옛 증빙 파일은 수정하지 않는다.
   - 가드 기준을 느슨하게 하지 않는다. 검증 대상만 Pages에서 S3로 바꾸고 SHA·크기 대조 수준은 그대로 둔다.
   - helper SHA 고정값이 있으면 바뀐 helper에 맞춰 정식 절차로 갱신한다. 우회하지 않는다.
4. **첫 배포**
   - 현재 `pages_release`(`85e4e40`, 11/11 라운드)를 재빌드 없이 validator로 확인한다.
   - 그다음 `site/`에 publish하고 S3 verify를 한다. 증빙은 `refresh_20261111_s3_live.json`이다.
   - 브라우저로 확인한다: 지표·차트·카드·이미지·필터·모달, 콘솔/요청 오류
   - Snowflake 재동기화는 하지 않는다(11/11은 이미 완료).
5. **GitHub Pages 정리** — 4가 모두 PASS인 경우에만 한다.
   - `pages_release` 이력은 그대로 두고, GitHub Pages 쪽에 리다이렉트 커밋을 1회 push한다.
     - 기존 `index.html`을 대신할 짧은 안내 페이지다. 새 S3 주소로 `meta refresh`와 링크를 둔다.
     - 기존 북마크를 새 주소로 보내기 위한 것이다.
     - 이 커밋은 로컬 release 이력과 섞이지 않게 처리한다. 방법(별도 브랜치·별도 디렉터리 등)은 Codex가 정하고 04에 적는다.
     - 다음 라운드 가드가 이 커밋을 release로 오인하지 않아야 한다.
   - 이 push 뒤로는 GitHub에 push하지 않는다.
   - Pages 설정 끄기와 repository 처리는 사용자가 한다. Codex는 하지 않는다.
6. **문서 갱신**
   - `docs/VLM_FLOW.md` Release 절
   - `docs/GITHUB_PAGES_S3_DEPLOYMENT.md`: 내용이 S3 호스팅으로 바뀐다는 점을 문서 앞부분에 명시한다. 파일명 변경은 선택이다.
   - `docs/ARCHITECTURE.md`, `docs/REBOOT_HANDOFF.md`의 공개 URL, `README.md`
   - `AGENTS.md`는 Refresh round 절의 release·live verify 문구만 새 순서에 맞게 고친다. 다른 규칙은 건드리지 않는다.

## 시험
- 02 계획 6-3의 mock 시험에서 무효화 항목을 빼고 아래를 추가한다.
  - 가드가 S3 증빙을 받는다.
  - 가드가 Pages 리다이렉트 커밋을 release로 받지 않는다.
  - 옛 Pages 증빙도 계속 인정된다.
- 실서비스 쓰기 시험으로 대체하지 않는다.

## 멈춤 기준
- 아래는 STOP으로 보고한다.
  - S3 업로드·verify 실패
  - SSO 갱신 실패
  - 가드를 바꾸려면 기준을 낮춰야만 하는 경우
- 5(GitHub 리다이렉트)는 4가 PASS일 때만 한다. 4가 실패하면 GitHub Pages는 그대로 두고 멈춘다. 그래야 서비스가 끊기지 않는다.
- 진행 중인 수집기, finish queue, store, lock, manifest는 건드리지 않는다.

## 보고
- `04_codex_report.md`에 쓴다.
  - 영향 조사 표
  - 변경 파일 목록
  - mock 시험 결과
  - 첫 배포 증빙 상태
  - 브라우저 확인 결과
  - 리다이렉트 커밋 처리 방식
  - 사용자가 할 일(GitHub Pages 설정 끄기 등)
- 채팅에는 파일 경로와 상태 한 줄만 쓴다.
