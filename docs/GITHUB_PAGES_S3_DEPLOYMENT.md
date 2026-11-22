# S3 + CloudFront 대시보드 배포 기준

2026-11-13부터 **S3 단독 호스팅**이 현재 운영 방식이다. 문서 파일명은 기존 링크 호환을 위해 유지한다. GitHub Pages는 이전 북마크의 리다이렉트 용도로만 남기고, 이후 릴리스는 GitHub에 push하지 않는다.

공개 주소: <https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site/index.html>

## 구성과 배포 범위

| 용도 | 위치 |
|---|---|
| HTML·지연 로딩 JSON | `s3://op-milkyway-pub-s3/mlb_ax/trend_dashboard/site/` |
| exact original 이미지 | 같은 버킷의 `mlb_ax/trend_dashboard/media/` |
| 디자인타입 도식화 | 같은 버킷의 `mlb_ax/trend_dashboard/design_type_flats/` |
| 로컬 릴리스 이력 | nested Git `pages_release`, local main |
| 배포 보고서 | 로컬 commit의 `pages_release/release_report.json` |

SSO profile은 `fnf-trend-dashboard`, region은 `ap-northeast-2`, distribution은 `E1FT8F7Y8T1U0G`다. Origin은 기존 S3 REST origin이며 site 배포로 bucket 정책·CORS·CloudFront Function·behavior를 변경하지 않는다. bucket을 public으로 바꾸지 않는다. 키·토큰·서명 URL은 파일·로그·handoff에 남기지 않는다.

정적 공개 대상은 `index.html`과 보고서의 content-hashed `data/*.json`뿐이다. `.git`, `.github`, README, 원본 수집 응답, 생산 store, 검수 파일은 올리지 않는다. `release_report.json`은 로컬 검증 기준으로 사용하며 S3에 올리지 않는다.

## 승인된 릴리스 순서

정확한 명령은 [VLM_FLOW.md Release](VLM_FLOW.md#release-only-when-the-user-asks)를 따른다.

```text
dashboard-only → build → validate → diff 요약
→ pages_release 로컬 git commit (push 없음)
→ publish_s3_site_release.py --commit <전체 commit>
→ verify_s3_site_live_release.py --commit <전체 commit> --output <증빙 경로>
→ Snowflake round sync 1회
```

publish는 기존 공개 validator와 로컬 Git commit의 보고서·파일을 대조한 뒤 기존 `ensure_aws_session` 경로로 SSO를 확인한다. 데이터부터 올리고 S3 full round-trip SHA-256·크기·MIME·Cache-Control을 확인한 다음 HTML을 마지막에 올린다. 같은 데이터 hash key에 다른 바이트가 있으면 덮어쓰지 않고 STOP이다. `index.html`은 릴리스마다 교체하는 진입점이다.

- data JSON: `application/json`, `Cache-Control: public, max-age=31536000, immutable`
- HTML: `text/html; charset=utf-8`, `Cache-Control: no-cache`
- sync 전체 업로드, `--delete`, 옛 객체 삭제를 사용하지 않는다.
- 현재·직전 릴리스와 `site_test/`를 유지한다. 오래된 객체 정리는 별도 요청 범위다.

현재 공유 CloudFront 정책은 `Managed-CachingDisabled`, Min/Default/Max TTL 0이다. publish는 이를 매번 읽기 전용으로 확인하고 invalidation을 요청하지 않는다. 캐시 정책이나 behavior가 변경되면 승인된 전제가 달라졌으므로 STOP 후 보고한다. 객체 헤더는 브라우저에도 적용되며, edge 캐시가 1년이라고 해석하지 않는다.

폴더 주소 대신 `index.html`을 포함한 공개 주소를 사용한다. 하위 폴더 index를 붙이는 Function은 배포하지 않는다.

## 라이브 증빙과 가드

CloudFront에서 HTML과 모든 보고서 data 파일을 `Accept-Encoding: identity`로 전체 GET한다. HTTP 200, redirect 없음, MIME, Cache-Control, 전체 SHA-256과 크기를 확인한다. 검증 도중 로컬 release가 변하면 성공으로 기록하지 않는다.

라운드 증빙은 `data/review/vlm/refresh_<라운드YYYYMMDD>_s3_live.json`, 상태는 `S3_LIVE_BYTES_PASS`다. 로컬 release commit·report SHA·파일별 공개 결과를 묶는다. 성공 증빙은 덮어쓰지 않는다. 다음 라운드 가드는 이 증빙과 local commit을 받으며 기존 `refresh_*_live.json`의 Pages `LIVE_BYTES_PASS`도 과거 증빙으로 인정한다. 기존 증빙은 수정하지 않는다. 단순 리다이렉트 commit은 release 메시지·READY 보고서·공개 바이트 증빙이 없으므로 통과하지 못한다.

로컬 원본 cleanup 게이트도 S3 전체 파일과 로컬 commit을 확인하고, 실제 삭제 경계에서 라이브를 다시 읽는다. 이번 호스팅 전환은 cleanup 실행 승인이 아니다.

S3 업로드·검증·SSO 실패는 STOP으로 보고한다. 자동 재시도 루프, 이미 완료한 Pages/Snowflake rollback은 없다. 후속 미실행 Snowflake는 S3 검증 성공까지 시작하지 않는다. 완료한 11/11 Snowflake는 전환 작업에서 다시 실행하지 않는다.

## 이미지 연결

원본 객체 key는 `mlb_ax/trend_dashboard/media/{username}/originals/{asset_id}_{source_sha256_12}.{ext}`다. exact bytes를 유지하며 `dashboard_media_s3_lane.py`가 checksum·전체 재다운로드·공개 응답을 검증한다. `durable_media_urls.json`의 URL을 우선 사용하고 HTML이 bucket key를 임의 조합하지 않는다. 이미지 삭제·로컬 원본 정리는 별도 게이트를 따른다.

GitHub Pages 설정 끄기와 저장소 보관·삭제 처리는 사용자가 한다. 전환 직후 설정을 끄면 기존 북마크의 리다이렉트도 중단되므로, 안내 유지 기간을 정한 뒤 처리한다.
