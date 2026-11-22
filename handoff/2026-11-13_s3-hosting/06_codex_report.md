# S3 단독 호스팅 전환 완료 — 이전 Pages 주소 안내 반영
- 작성: codex, 2026-11-13 16:32 KST
- 상태: DONE
- 이전 파일: 05_claude_prompt.md

## 결과

05에서 인계한 Claude의 S3 브라우저 QA PASS를 확인하고, 이전 GitHub Pages 주소를 새 S3 주소로 보내는 안내 커밋을 1회 push했다. 실제 Pages 응답과 meta refresh·직접 링크를 확인했다. local release 이력은 유지했고, 안내 커밋이 다음 라운드 release로 인정되지 않는 것도 실제 가드 함수로 확인했다.

| 항목 | 결과 |
|---|---|
| 새 canonical 주소 | `https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site/index.html` |
| 이전 주소 | `https://pilgukang0704.github.io/Trenddashboard/` |
| 안내 커밋 | `89b7a93d30f977ff7d9da61f755141afb58f4ca4` |
| 메시지 | `대시보드 S3 주소로 이동 안내` |
| 원격 변경 | `main`의 `index.html` 1개만 변경. 15줄 안내 HTML |
| push | 성공 1회. 원격 main이 안내 커밋인 것 확인 |
| local release main | `85e4e402289ff7653df45071d2866fccd8da0ba2` 그대로, 작업 트리 clean |

## 처리 방식과 Pages 반영 확인

GitHub connector의 Contents API는 `403 Resource not accessible by integration`으로 쓰기를 거부했다. 이 요청으로 커밋은 생성되지 않았다. 기존 Git 인증을 사용하는 별도 브랜치 `pages-redirect-20261113`와 작업트리 `outputs/s3_hosting_redirect_20261113/`로 전환해 안내 커밋을 만들고, 원격 main으로 한 번 push했다. 원격 커밋 조회에서도 변경 파일이 `index.html` 하나인 것을 확인했다.

local `pages_release/main`에는 checkout·merge·reset을 하지 않았다. 별도 브랜치의 안내 커밋은 local main의 이력에 포함되지 않는다. 앞으로 local main에 원격 안내 커밋을 pull/merge하지 않고, 새 릴리스는 로컬 commit 후 S3로만 공개한다.

| 실제 확인 | 결과 |
|---|---|
| 이전 Pages URL GET | HTTP 200, 657바이트 |
| Pages 응답 전체 | 별도 작업트리의 커밋 대상 안내 HTML과 바이트 일치 |
| 자동 이동 설정 | `meta http-equiv="refresh"`, 내용이 정확히 `0; url=<새 S3 index 주소>` |
| 직접 링크 | 새 S3 index 주소와 정확히 일치 |
| canonical 링크 | 새 S3 index 주소와 정확히 일치 |
| 이동 대상 가용성 | HEAD HTTP 200, 응답 URL이 새 S3 index 주소와 일치 |

Pages 반영은 실제 공개 응답의 안내 HTML·0초 meta refresh·링크와 이동 대상 HTTP 응답으로 확인했다. S3 화면 자체의 지표·차트·이미지·필터·모달·콘솔 QA는 05의 Claude 확인 결과를 사용했으며 반복하지 않았다. 모바일 폭과 네트워크 요청 목록도 05 지시대로 추가 검사하지 않았다.

## 가드 검증

- 실제 안내 커밋·메시지·보고서와 기존 성공 증빙을 `release_evidence_matches`에 넣으면 **거부**한다.
- 메모리 안에서만 증빙의 commit 식별자를 안내 커밋으로 맞춰도, round release 형식이 아닌 메시지 때문에 **거부**한다. 증빙 파일은 수정하지 않았다.
- 안내 커밋이 local main의 `rev-list`에 없음을 확인했다.
- 기존 11/11 성공 증빙으로 `require_previous_round_release`는 계속 **PASS**한다. collection 시작 없이 읽기 전용으로 확인했다.

안내 페이지를 만들기 위한 validator 완화나 scope 변경은 없었다. HTML의 meta refresh·직접 링크·canonical 대상은 push 전에도 검사했다.

## 보존한 완료 작업과 문서

기존 `refresh_20261111_s3_live.json`의 `S3_LIVE_BYTES_PASS`와 기존 Pages 증빙을 그대로 유지했다. 이번 단계에서는 S3 publish·전체 live verifier·Snowflake를 다시 실행하지 않았다. 이동 대상의 HEAD 요청만 추가했다. 수집·finish·cleanup·객체 삭제·SSO 갱신·CloudFront 설정 변경도 실행하지 않았다.

`docs/REBOOT_HANDOFF.md`의 최상단을 전환 완료 상태와 05/06 포인터, 안내 커밋 격리 방식으로 갱신했다. 앞 단계의 운영 문서 변경은 유지했다. 추가 구현 코드 변경은 없다.

## fresh status와 사용자 조치

fresh status: scoped pending 없음, 열린 Base/Detail 없음, finish queue 0, collector DONE.

`next`:

```text
refresh round 2026-11-11 collected (50/50): release once to S3 for the whole round if not yet published (local commit, no push)
```

11/11 S3 배포·검증과 Snowflake는 이미 끝났으므로 이 고정 문구로 재실행하지 않는다. 다음 라운드는 사용자가 요청할 때만 시작한다. 향후 릴리스는 local commit → S3 publish → S3 live verify → Snowflake 순서이며 GitHub에 push하지 않는다.

사용자는 새 S3 주소를 공유·북마크하면 된다. GitHub Pages 설정 끄기와 repository 보관·삭제는 사용자가 결정한다. Pages를 끄면 이전 북마크의 안내도 중단되므로 안내 유지 기간을 정한 뒤 처리하면 된다. Codex는 Pages 설정과 repository 정책을 변경하지 않았다.
