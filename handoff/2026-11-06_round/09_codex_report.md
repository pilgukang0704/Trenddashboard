# 릴리스 push 전 diff
- 상태: READY_TO_PUSH
- 라운드: 2026-11-06
- 공개 범위: 2026-08-03 이후, 변경 없음.

| 지표 | 이전 | 이번 | 증감 |
|---|---:|---:|---:|
| 계정 | 50 | 50 | 0 |
| 게시물 | 3,850 | 3,893 | +43 |
| 자산 | 39,270 | 39,650 | +380 |

- 변경 파일: index.html(데이터 manifest 1줄 교체), release_report.json, content-hashed data JSON 12개 교체(이전 12개 삭제·신규 12개 추가).
- 검증: validate_github_pages_release.py pages_release/index.html PASS. Meta CDN URL·로컬 review 경로 0.
- 도식화: display.json의 활성 S3/CloudFront catalog 참조 일치. 카드 82×82px·opacity 0.85·multiply 유지. 옛 GitHub 도식화 표시 파일 0개로 재생성 없음.
- release_report.json의 이전 UI 전용 design_type_flats 메타 블록은 정식 빌드에서 생략됐지만, 실제 HTML의 catalog·렌더 스타일은 유지됨.
- 예정 커밋: 최신화 라운드 2026-11-06 반영 (전 계정)
- 다음: commit·push → LIVE_BYTES_PASS 및 공개 브라우저 확인 → Snowflake round 동기화 1회.
