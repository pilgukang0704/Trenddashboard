# S3 단독 호스팅 구현·첫 배포 결과 — 브라우저 확인 대기
- 작성: codex, 2026-11-13 16:06 KST
- 상태: ANSWER_NEEDED
- 이전 파일: 03_claude_prompt.md

## 요약

S3 단독 호스팅 코드·가드·문서 변경과 첫 업로드를 완료했다. 기존 11/11 릴리스의 HTML 1개·JSON 12개가 CloudFront 전체 바이트 검증을 통과했고 실제 다음 라운드 가드도 S3 증빙을 인정한다.

브라우저 연결 host를 사용할 수 없고 native Chrome 창도 최소화되어 화면 capture가 실패했다. 사용자에게 Chrome 창 복원을 요청했다. **브라우저 확인과 GitHub 리다이렉트는 미완료**다. 03의 “4가 모두 PASS인 경우에만 5 실행” 조건을 지켜 GitHub는 변경하지 않았다.

## 영향 조사

| 확인 대상 | 기존 의존성 | 처리 결과 |
|---|---|---|
| `vlm_flow.py` 다음 라운드 가드 | local pages_release git log·commit의 READY 보고서 + `refresh_*_live.json`의 Pages 성공 | local commit·시각·계정 범위·보고서 SHA·HTML SHA/크기 조건 유지. S3 성공에는 정확한 URL과 모든 data 파일 증빙까지 추가 검사 |
| `vlm_flow.py` status | release once 안내만 표시 | S3 release·local commit·no push 문구로 변경. 이미 완료한 라운드의 고정 안내는 재배포 요청으로 해석하지 않음 |
| `dashboard_media_s3_lane.py` canonical | GitHub Pages URL에서 공개 HTML 검증 | canonical을 S3 index 주소로 변경. 과거 Pages URL을 별도 상수로 보존 |
| media lane cleanup QA | Pages QA schema·remote commit·라이브 HTML·선택 원본의 실제 공개 포함 여부 | S3 성공 증빙·정확한 local commit·보고서·모든 파일 검사를 추가. 기존 Pages QA identity 계약과 원본 선택·overlay·scope 검사를 유지 |
| cleanup 실제 삭제 경계 | pinned index 재다운로드 | S3 증빙이면 HTML 및 전체 data 파일을 다시 검증. 이번 작업에서 cleanup은 실행하지 않음 |
| `verify_github_pages_live_release.py` | canonical helper 기본 URL과 helper SHA 고정 | 과거 Pages URL을 명시해 legacy 명령의 의미를 보존. 03 승인에 따라 수정된 helper의 실제 SHA로 고정값 갱신. 기존 증빙 수정 없음 |
| `sync_trend_snowflake.py` | local release report·data로 공개 범위 대조 | Pages URL·원격 commit·Pages 성공 증빙 의존성 없음. 코드 변경과 재동기화 불필요 |
| build/validate/data split | 정적 artifact 생성·GitHub blob 크기 상한 등 | artifact와 파일명은 그대로 재사용. 원격 push를 실행하는 로직 없음. 첫 공개본 재빌드 없음 |
| 문서·README·도식화 문서의 공개 링크 | Pages 공개 주소와 push 안내 | 현행 링크·절차를 S3로 갱신. 과거 인계·성공 증빙은 역사로 보존 |
| `pages_release/README.md` | 당시 Pages 배포 설명 | 기존 `85e4e40` snapshot의 일부라 수정하지 않음. 현재 운영 절차는 root README·VLM_FLOW가 우선하며 local release 이력을 유지 |

조사 중 cleanup의 기존 split manifest 판별도 수정했다. manifest의 `posts`가 파일 경로 배열인데 list라는 이유로 이미 재구성된 본문으로 오인하고 있었다. `core` manifest가 있으면 검증 대상 split 데이터를 재구성하도록 했으며, 실제 split fixture로 원본 선택·집계·overlay 검사를 통과시키는 회귀시험을 추가했다. 검사 기준을 완화하지 않았다.

## 구현 파일

- 신규: `scripts/publish_s3_site_release.py`, `scripts/verify_s3_site_live_release.py`
- 수정: `scripts/vlm_flow.py`, `scripts/dashboard_media_s3_lane.py`, `scripts/verify_github_pages_live_release.py`
- 시험: 신규 `tests/test_s3_site_release.py`, legacy URL을 명시하도록 수정한 `scripts/test_dashboard_media_s3_lane.py`
- 운영 문서: `docs/VLM_FLOW.md`, `docs/GITHUB_PAGES_S3_DEPLOYMENT.md`, `docs/ARCHITECTURE.md`, `docs/REBOOT_HANDOFF.md`, `docs/DESIGN_TYPE_FLATS.md`, `README.md`
- `AGENTS.md`: Refresh round 절의 release·live verify 문구만 변경

publish는 파일 경로 allowlist·content-hash 파일명·report·Git blob을 먼저 대조하고 기존 공개 validator를 실행한다. SSO는 기존 경로를 사용한다. 공유 distribution의 TTL 0 전제를 확인한 후 데이터 → HTML 순서로 쓰며 S3 전체 round-trip과 헤더를 확인한다. immutable 데이터 key의 다른 바이트는 STOP이며 HTML은 릴리스 진입점으로 교체한다. sync·delete·invalidation을 사용하지 않는다.

live verify는 고정 CloudFront URL에서 identity encoding·redirect 거부·HTTP/MIME/cache 헤더·전체 SHA-256·크기를 확인한다. 성공 증빙을 덮어쓰지 않으며, local commit과 report를 다시 확인한 후에만 기록한다. 기존 Pages 성공과 새 S3 성공은 각각의 엄격한 계약으로 인정한다.

## 시험 결과

| 시험 | 결과 |
|---|---|
| 기존 `tests/` 전체 회귀시험(당시 신규 S3 10개 포함) | 153개 PASS |
| S3 시험 재실행(라운드 가드의 실제 local git 검색 시험 1개 추가 포함) | 11개 PASS |
| media/cleanup 기존 시험 | 50개 PASS |
| 실제 11/11 S3 성공 증빙 → `release_evidence_matches` | PASS |
| legacy verifier의 helper SHA 고정값 → 실제 수정 helper SHA | 일치 PASS |

S3 mock은 데이터 선업로드·HTML 마지막, MIME/cache, immutable key 충돌, 업로드 실패 뒤 HTML 미실행, SSO 실패 뒤 네트워크 미실행, 허용 경로 이탈, local commit 불일치, cache policy 변경 STOP, 공개 바이트 불일치와 재시도 없음, S3 파일별 증빙 변조 거부, 라운드의 S3 증빙 검색, 리다이렉트 제목 거부, cleanup 전체 파일 재검증을 확인한다. 옛 Pages 증빙 수용은 기존 round 및 media 시험으로 유지했다.

전체 회귀시험의 기존 UI 시험은 로컬 미리보기에서 필터·모달·모바일 등을 확인하고 기존 시험 경로의 캡처를 재생성했다. 이것을 이번 S3 실서비스의 브라우저 PASS로 대체하지 않는다.

## 첫 배포 결과

| 항목 | 결과 |
|---|---|
| 공개 주소 | `https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site/index.html` |
| 소스 local commit | `85e4e402289ff7653df45071d2866fccd8da0ba2` (기존 11/11 릴리스 그대로) |
| validator | 기존 공개 validator PASS, 재빌드 없음 |
| 업로드 | 13개 신규 업로드, 재사용 0, 총 103,050,073바이트 |
| 공개 범위 | 50계정·4,078게시물·41,472자산 |
| S3 | 전체 객체 round-trip SHA-256·크기·MIME/cache PASS |
| CloudFront | HTML + JSON 12개 HTTP 200·전체 SHA-256·크기·MIME/cache PASS |
| 증빙 | `data/review/vlm/refresh_20261111_s3_live.json`, `S3_LIVE_BYTES_PASS` |
| 관측 | 2026-11-13 16:02:20 KST |
| 캐시·권한 | 실제 shared 정책 TTL 0 확인, 무효화·권한 변경 없음 |
| local release 상태 | main HEAD 그대로, 작업 트리 clean |

`media/`, `design_type_flats/`, `site_test/` 객체는 수정·삭제하지 않았다. 운영 store·collector·finish queue·manifest도 수정하지 않았다. Snowflake는 이미 완료한 11/11 결과를 유지했다.

## 브라우저 확인과 리다이렉트

| 항목 | 현재 상태 |
|---|---|
| browser connector | `The browser access host is unavailable` |
| native Chrome | 확인된 창을 선택했으나 `window is minimized`로 capture 실패. Chrome launch 후 재선택도 같은 오류 |
| S3 지표·차트·카드·이미지·필터·모달 | 브라우저 확인 대기 |
| 콘솔·브라우저 요청 오류 | 미확인. 0건이라고 보고하지 않음 |
| GitHub 리다이렉트 | 미실행. remote index는 기존 dashboard 그대로 |

다음 사용자 조치는 **Chrome 창 복원**이다. 추가 배포 승인은 필요하지 않다. 복원 후 새 S3 주소에서 UI·콘솔/요청을 확인하고 전부 PASS일 때에만 03에서 승인한 리다이렉트를 진행한다.

리다이렉트는 GitHub connector의 Contents API로 remote main의 `index.html`만 한 번 교체하는 별도 원격 커밋으로 처리할 예정이다. 내용은 새 S3 index로의 meta refresh와 직접 링크다. local `pages_release/main`은 checkout·merge·reset하지 않고 `85e4e40`의 release 이력으로 보존한다. 필요하면 원격 안내 커밋만 별도 이름의 참조로 가져와 보관한다. 안내 커밋의 메시지는 round release 형식을 쓰지 않고, 새 S3 성공 증빙에도 연결하지 않는다. 이 방식은 local release 가드가 안내 commit을 release로 오인하지 않게 한다. 이후 GitHub 배포 갱신은 하지 않는다.

사용자가 나중에 GitHub Pages 설정 끄기·repository 보관/삭제를 처리한다. Pages를 끄면 기존 북마크 리다이렉트도 사라지므로 안내 유지 기간을 정한 뒤 처리하면 된다. Codex는 설정을 변경하지 않는다.

## 다음

Chrome 복원 → 실서비스 브라우저 QA → 조건 충족 시 remote 리다이렉트 1회 → 다음 handoff 보고서. **성공한 S3 publish/verify와 11/11 Snowflake는 반복하지 않는다.**

마지막 fresh status는 scoped pending·열린 Base/Detail 없음, finish queue 0, collector DONE이다. next는 `refresh round 2026-11-11 collected (50/50): release once to S3 for the whole round if not yet published (local commit, no push)`다. 이번 S3 배포가 완료했으므로 이 고정 문구로 재배포하지 않는다.
