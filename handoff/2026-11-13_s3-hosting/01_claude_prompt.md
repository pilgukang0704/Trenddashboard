# 대시보드 S3(CloudFront) 호스팅 추가 — 계획 먼저
- 작성: claude, 2026-11-13 KST (사용자 요청: "GitHub Pages 대시보드를 S3 주소로도 서비스")
- 상태: APPROVAL_NEEDED (계획 `02_codex_plan.md` 승인 후 구현)
- 이전 파일: 없음 (새 주제)

## 배경 (Claude가 11/13에 확인한 것)
- `pages_release`의 `index.html` + `data/*.json` 13개(약 103MB)를 `s3://op-milkyway-pub-s3/mlb_ax/trend_dashboard/site_test/`에 수동 업로드했다(`aws s3 sync`, profile `fnf-trend-dashboard`).
- `https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site_test/index.html`이 정상 표시됐다.
  - HTML·JSON 모두 200, Content-Type도 맞다.
  - 지표, 차트, 디자인 카드, 인플루언서 이미지가 표시됐고 콘솔 오류는 0건이었다.
  - 데이터는 상대경로로 fetch한다. 그래서 폴더째 올리면 그대로 동작한다.
- 폴더 주소(`.../site_test/`)는 403이다. CloudFront는 하위 폴더에서 `index.html`을 자동으로 붙이지 않는다.
- `site_test/`는 지우지 말고 그대로 둔다. 삭제 여부는 사용자가 정한다.

## 목표
- 릴리스할 때 같은 정적 결과를 S3+CloudFront에도 배포한다.
- 공개 주소: `https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site/index.html`
- 1단계는 **병행 배포**다.
  - GitHub Pages가 계속 canonical이다.
  - 기존 release 순서, 다음 라운드 가드, `refresh_*_live.json` 증빙은 그대로 둔다.
- 2단계(canonical을 S3로 전환하고 GitHub Pages를 중지)는 사용자가 따로 요청할 때만 한다. 이번 범위가 아니다.

## 정해진 것
- 대상 prefix: `mlb_ax/trend_dashboard/site/`
- 기존 `media/`와 `design_type_flats/` prefix는 건드리지 않는다.
- 올리는 파일은 `index.html`과 `data/*.json`이다.
  - `release_report.json`은 S3 live verify에 필요할 때만 올린다.
  - `.git`, `.github`, `README.md`, `.nojekyll`, `.gitattributes`는 제외한다.
- 업로드 순서: `data/*.json`을 먼저, `index.html`을 마지막에 올린다. 그래야 새 HTML이 아직 없는 데이터를 가리키는 순간이 생기지 않는다.
- 캐시
  - `data/*.json`: 파일명에 content hash가 있다. `Cache-Control: public, max-age=31536000, immutable`
  - `index.html`: `no-cache`(또는 max-age 60 이하)
  - 릴리스마다 `index.html` 경로 하나만 CloudFront invalidation을 한다. 전체 `/*` 무효화는 하지 않는다.
- 옛 데이터 파일: 바로 지우지 않는다. 직전 릴리스의 파일은 남긴다(이미 열린 탭 보호). 2릴리스보다 오래된 파일 정리는 계획에 제안만 한다.
- S3 live verify
  - CloudFront 주소로 `index.html`과 모든 data 파일을 받는다.
  - `release_report.json`의 SHA-256·크기와 비교한다.
  - 증빙은 별도 파일로 남긴다: `data/review/vlm/refresh_<YYYYMMDD>_s3_live.json`. 기존 `refresh_*_live.json` 형식과 가드 로직은 바꾸지 않는다.
- 실패 처리
  - S3 업로드·invalidation·S3 verify 실패는 STOP으로 보고한다.
  - 이미 끝난 GitHub Pages 릴리스와 Snowflake 단계는 되돌리지 않는다.
  - 재시도 루프는 없다. SSO 만료는 기존 helper의 자동 갱신 규칙을 따른다.
- 자격 증명: 기존 SSO profile만 쓴다. 키, 토큰, signed URL을 파일·로그·handoff에 남기지 않는다.

## 계획에 담을 것 (`02_codex_plan.md`)
1. 구현 위치
   - 새 스크립트를 만들지, `build/validate/verify_github_pages_*` 옆에 S3 publish/verify를 추가할지 정한다.
   - 기존 helper 재사용을 우선한다.
   - `scripts/dashboard_media_s3_lane.py`의 media 로직과 `CANONICAL_PAGES_URL`은 1단계에서 바꾸지 않는다.
2. 권한 확인 결과(읽기 전용으로 확인하고 계획에 적는다)
   - `fnf-trend-dashboard` profile에 `site/` prefix `s3:PutObject`, `cloudfront:CreateInvalidation`(distribution `E1FT8F7Y8T1U0G`) 권한이 있는지
   - 권한이 없으면 필요한 권한을 적고 `ANSWER_NEEDED`로 둔다.
3. `docs/VLM_FLOW.md` Release 절의 새 순서
   - 제안: GitHub live verify 다음에 S3 publish, S3 verify, 그다음 Snowflake
   - `docs/GITHUB_PAGES_S3_DEPLOYMENT.md`와 `docs/ARCHITECTURE.md`의 고칠 부분
4. 짧은 주소 선택지(`.../site/` → `index.html`)
   - CloudFront Function 추가와 "index.html 포함 주소만 사용" 중 추천을 하나 적는다.
   - distribution이 media와 공유되므로 영향 범위도 적는다.
   - CloudFront 설정 변경은 사용자 승인 전까지 하지 않는다.
5. 첫 실행 계획
   - 구현 후 현재 `pages_release`(11/11 라운드 커밋, 라이브와 동일)를 `site/`에 올린다.
   - S3 verify PASS와 브라우저 표시 확인까지 한다.

## 하지 말 것
- 계획 승인 전에 스크립트·문서를 수정하거나 `site/`에 업로드하지 않는다.
- GitHub Pages 배포, 커밋, push, Snowflake 동기화를 이번 작업에서 다시 실행하지 않는다.
- 진행 중인 수집기와 finish queue, store, lock, manifest는 건드리지 않는다.
- bucket 정책, CORS, CloudFront behavior를 승인 없이 바꾸지 않는다.

## 보고
- `handoff/2026-11-13_s3-hosting/02_codex_plan.md`에 계획을 쓴다. 상태는 `APPROVAL_NEEDED`다.
- 채팅에는 파일 경로와 상태 한 줄만 쓴다.
