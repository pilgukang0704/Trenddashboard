# 대시보드 S3 병행 호스팅 계획 및 권한 확인
- 작성: codex, 2026-11-13 15:43 KST
- 상태: ANSWER_NEEDED
- 이전 파일: 01_claude_prompt.md

## 요약

현재 공개 릴리스를 그대로 S3에 병행 배포하는 계획을 작성했다. 읽기 전용 IAM 확인 결과 `site/` 업로드는 허용되지만, 지정 distribution의 `cloudfront:CreateInvalidation` 허용이 없다. 01의 “권한이 없으면 … ANSWER_NEEDED” 조건을 적용했다. 필요한 권한 확인과 계획 승인이 다음 단계다.

이번에 쓴 파일은 이 계획서뿐이다. 스크립트·운영 문서 수정, 업로드, 무효화 생성, 설정 변경, GitHub 배포·커밋·push, Snowflake 동기화는 실행하지 않았다.

## 1. 확인 결과

| 항목 | 읽기 전용 확인 결과 |
|---|---|
| fresh flow status | scoped pending 없음, 열린 Base/Detail 없음, finish queue 0, collector DONE·50/50·alive=false |
| status.next | `refresh round 2026-11-11 collected (50/50): release once for the whole round if not yet published` |
| 완료 여부 해석 | 최신 인계에 따라 11/11 공개·Snowflake는 이미 완료. 재실행하지 않음 |
| `pages_release` | main 최신 커밋 `85e4e40`, `최신화 라운드 2026-11-11 반영 (전 계정)`, 작업 트리 변경 없음 |
| 현재 업로드 대상 | HTML 1개 + data JSON 12개 = 13개, 총 103,050,073바이트 |
| 로컬 바이트 대조 | 위 13개 모두 현재 `release_report.json`의 SHA-256·크기와 일치 |
| SSO | `fnf-trend-dashboard`의 STS 조회 성공, 갱신 불필요 |
| IAM 구성 | ReadOnlyAccess + AmazonS3FullAccess + inline 제한 정책, permissions boundary 없음 |
| `s3:PutObject` | `site/index.html`, `site/data/*` 모두 정책 시뮬레이션 `allowed`, 누락 context 없음 |
| `cloudfront:CreateInvalidation` | `E1FT8F7Y8T1U0G`에 `implicitDeny`, 누락 context 없음 |
| `cloudfront:GetInvalidation` | 정책 시뮬레이션 `allowed` |
| CloudFront | alias 일치, default root object 빈 값, 별도 cache behavior 없음, Function 연결 없음 |
| 실제 캐시 정책 | default behavior는 `Managed-CachingDisabled`, Min/Default/Max TTL 모두 0 |

시뮬레이션은 inline 정책의 허용 사내 네트워크 조건과 직접 호출 조건을 명시해 수행했다. 이는 실제 현재 송신 IP를 측정한 결과가 아니다. 누락 context를 보완한 최종 결과에서도 무효화 생성은 허용되지 않았다. 실제 PutObject/CreateInvalidation 요청은 보내지 않았다. 시뮬레이션은 identity 정책의 판단이며 bucket 정책·조직 정책 등을 포함한 실제 쓰기 성공을 보증하지 않는다. [AWS 정책 시뮬레이터 설명](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)

권한 보완 요청은 기존 SSO permission set 관리자가 아래 허용을 추가하는 것이다. Codex가 IAM 정책을 변경하지 않는다.

```json
{
  "Effect": "Allow",
  "Action": "cloudfront:CreateInvalidation",
  "Resource": "arn:aws:cloudfront::<redacted>:distribution/<redacted>"
}
```

추가 S3 쓰기 권한은 현재 확인 범위에서 필요하지 않다. `GetInvalidation`은 이미 허용되어 있다. 무효화 경로 하나만 허용하는 것은 배포 코드의 고정 allowlist로 통제하고, 위 distribution 단위 IAM 권한과 구별한다. 기존 사내 네트워크 제한은 유지한다.

## 2. 구현 위치와 재사용

승인 후 기존 release 스크립트 옆에 운영용 명령 두 개를 추가한다. 시각 판정용 임시 helper를 만드는 작업이 아니라 이번 호스팅 추가를 위한 정식 배포 명령이다.

- `scripts/publish_s3_site_release.py`: 기존 공개 결과의 검증, 대상 목록 구성, 데이터 선업로드, HTML 마지막 업로드, 단일 경로 무효화와 완료 대기.
- `scripts/verify_s3_site_live_release.py`: CloudFront의 HTML·모든 data JSON을 전체 다운로드해 로컬 릴리스 보고서와 대조하고 S3 전용 증빙 저장.

공개 build와 기존 validator는 그대로 사용한다. validator의 실제 인자는 `pages_release/index.html`이다. 기존 Pages verifier는 canonical URL, helper SHA 고정, Pages 전용 증빙 계약이 있으므로 S3용 URL 옵션을 억지로 추가하지 않는다.

`dashboard_media_s3_lane.py`의 `aws_executable`·`run_aws`와 기존 SSO 확인·갱신 동작을 재사용한다. `run_aws` 자체에는 SSO 자동 갱신이 없으므로 호출 전 `vlm_flow.ensure_aws_session`의 기존 경로를 사용한다. 갱신 실패는 STOP이며 반복 로그인 루프를 추가하지 않는다. media helper의 파일 내용, media 동작, `CANONICAL_PAGES_URL`, 기존 helper SHA 고정값은 바꾸지 않는다.

배포 목적지는 아래 값으로 제한한다.

- S3: `s3://op-milkyway-pub-s3/mlb_ax/trend_dashboard/site/`
- 공개: `https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site/index.html`
- 무효화: `/mlb_ax/trend_dashboard/site/index.html` 정확히 한 경로
- distribution: `E1FT8F7Y8T1U0G`

## 3. 배포·검증 계약

1. 첫 쓰기 전에 기존 validator와 로컬 SHA-256·크기 검사를 모두 통과시킨다. 보고서의 data 목록과 HTML manifest의 경로가 같아야 하며, 절대경로·상위경로 탈출·예상하지 않은 확장자는 거부한다.
2. 업로드 목록은 로컬 `release_report.json`의 `data_files`와 `index.html`로만 만든다. 디렉터리 전체 sync나 `--delete`는 사용하지 않는다. report는 검증 기준으로 로컬에서 읽으므로 S3 업로드가 필요 없다.
3. 모든 data JSON을 먼저 올린다. `Content-Type: application/json`, `Cache-Control: public, max-age=31536000, immutable`을 지정한다. 기존 content-hash key가 있으면 실제 바이트·크기를 검증해 재사용하며, 같은 key의 다른 내용은 STOP 처리한다.
4. 데이터 객체의 바이트·크기·헤더 확인이 끝난 뒤 HTML을 마지막에 올린다. `Content-Type: text/html; charset=utf-8`, `Cache-Control: no-cache`를 지정한다. 새 index를 활성화한 뒤 실패하면 임의 rollback하지 않고 현재 단계와 상태를 보고한다.
5. 지정 index 한 경로만 무효화하고 완료를 기다린다. `/*`나 공유 media·도식화 경로는 요청하지 않는다. 완료 대기는 동일 요청 상태 확인이며 무효화 생성 재시도가 아니다. 실패·timeout은 STOP이다.
6. S3 live verifier는 고정 CloudFront URL에서 HTML과 보고서에 나오는 모든 JSON을 GET한다. HTTP 200·redirect 없음·MIME·Cache-Control·전체 응답 SHA-256·크기를 확인한다. 압축에 의한 비교 혼선을 피하도록 `Accept-Encoding: identity`를 사용한다. 로컬 보고서의 SHA도 증빙에 묶는다.
7. 성공 증빙은 `data/review/vlm/refresh_<YYYYMMDD>_s3_live.json`에 관측 시각, 공개 URL, 소스 커밋, 보고서 SHA, 파일별 기대/관측 SHA·크기·HTTP 결과를 남긴다. 이미 성공한 증빙은 덮어쓰지 않는다.

**가드 충돌 방지:** 현재 가드의 glob `refresh_*_live.json`은 `_s3_live.json`도 읽는다. 따라서 S3 성공 상태는 **`S3_LIVE_BYTES_PASS`**로 정하고, Pages 전용 `LIVE_BYTES_PASS`를 쓰지 않는다. 기존 가드는 `LIVE_BYTES_PASS`만 후보로 받으므로 그대로 유지할 수 있다. Pages 증빙의 필드·파일명·형식은 수정하지 않는다.

CloudFront는 현재 edge 캐시가 비활성화되어 있다. 위 Cache-Control은 객체·브라우저 정책으로 적용하되 edge에서 1년 캐싱된다고 표현하지 않는다. 이번 1단계에서는 공유 behavior/cache policy를 변경하지 않고, 지시된 index 무효화 절차도 유지한다.

업로드·무효화·live verify 실패는 각각 STOP으로 보고하고 자동 재시도하지 않는다. 이미 완료된 Pages나 Snowflake는 되돌리지 않는다. 새 정기 릴리스에서 S3 단계가 실패하면 뒤의 미실행 Snowflake는 보류하고 STOP을 보고한다.

## 4. 운영 순서와 문서 변경안

향후 정기 릴리스의 순서는 다음과 같다.

```text
dashboard-only → build → validate → diff 요약
→ Pages commit/push → 기존 GitHub live verify
→ S3 publish(데이터 → HTML → 단일 경로 무효화 완료)
→ S3 live verify → Snowflake round sync 1회
```

승인 후 아래 부분을 수정한다.

| 문서 | 변경 내용 |
|---|---|
| `docs/VLM_FLOW.md` Release 절 | Pages live verify 다음에 S3 publish/verify 추가, 성공 후 Snowflake 순서 명시. Pages verifier의 실제 필수 pin 인자와 validator의 index 인자도 명시 |
| `docs/GITHUB_PAGES_S3_DEPLOYMENT.md` | Pages canonical + S3 병행 주소, `site/` allowlist, 헤더·무효화·보존·STOP·권한 요건 추가. 현재와 다른 “미배포”, public bucket 등의 과거 상태 문구를 실제 구성에 맞게 정리 |
| `docs/ARCHITECTURE.md` 4·8절 | 새 배포/검증 명령, 병행 호스팅 구성, 별도 S3 증빙 상태, 릴리스 순서 반영 |

다음 라운드의 가드, `refresh_*_live.json`의 기존 Pages 형식, 수집·finish queue·store·lock·manifest는 수정하지 않는다.

## 5. 주소 선택과 오래된 파일

이번에는 **index.html을 포함하는 주소만 사용**하는 것을 추천한다. 현재 root object 설정이 비어 있고, root object만 설정해도 하위 디렉터리 index 해결은 되지 않는다. [AWS default root object 설명](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html)

CloudFront Function을 붙이는 선택지도 있지만 default behavior를 media·도식화와 공유한다. 후속 요청이 있을 때에만 정확한 `/mlb_ax/trend_dashboard/site/` 요청을 해당 index로 바꾸는 제한된 Function을 설계하고 별도 승인받는다. 이번 계획에는 Function 배포·연결이나 bucket 정책·CORS·behavior 변경을 포함하지 않는다.

이 단계는 S3 파일을 삭제하지 않으므로 직전 릴리스의 데이터를 자연스럽게 보존한다. `site_test/`도 그대로 둔다. 2릴리스보다 오래된 파일 정리는 후속 제안으로만 남긴다. 구현한다면 현재·직전 성공 릴리스의 manifest 합집합과 최소 보존기간을 보호한 뒤 삭제 대상·크기를 먼저 보고하고 별도 승인받는다.

## 6. 승인 후 첫 실행과 확인 기준

1. 담당자가 무효화 생성 권한을 보완하고 이 계획의 구현·첫 배포를 승인한다.
2. 읽기 전용 권한 확인을 다시 하고, 명령 두 개와 위 문서 변경을 구현한다.
3. AWS mock 기반으로 데이터 선업로드/HTML 마지막, 허용 경로 이탈 거부, 업로드 실패 시 후속 단계 미실행, 무효화 단일 경로, 검증 불일치 STOP, S3 증빙이 기존 가드의 Pages 성공으로 인정되지 않는 것을 확인한다. 실서비스 쓰기 시험으로 대체하지 않는다.
4. 기존 11/11 `pages_release` 결과를 재빌드하지 않고 기존 validator로 검증한다. `85e4e40`의 대상 바이트와 로컬 보고서 일치 여부를 다시 확인한다.
5. 해당 13개 파일을 `site/`에 올리고 index 한 경로의 무효화를 완료한다. Pages 배포·커밋·push·기존 Pages 증빙 재생성·Snowflake 재동기화는 하지 않는다.
6. `refresh_20261111_s3_live.json`에 `S3_LIVE_BYTES_PASS`를 남긴다. 날짜는 이번 실행일이 아니라 원본 수집 라운드 날짜다.
7. 브라우저에서 새 index 주소를 열어 지표·차트·디자인 카드·인플루언서 이미지 표시, 필터·모달 동작, 콘솔/요청 오류를 확인한다. 바이트 검증과 브라우저 표시 결과를 다음 handoff 보고서에 함께 남긴다.

이번 계획을 승인하면 위 정식 명령·문서 구현과 현재 릴리스의 S3 첫 배포·검증까지 진행한다. 필요한 답변은 **지정 distribution의 CreateInvalidation 권한 보완 확인 및 이 계획 승인**이다. 권한을 추가하지 않는다면 필수 무효화를 생략하는 다른 범위에 대한 명시적 지시가 필요하며, 현재 계획에서 임의로 생략하지 않는다.
