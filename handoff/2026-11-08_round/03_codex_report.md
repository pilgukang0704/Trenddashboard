# 2026-11-08 라운드 — push 전 diff

- 상태: READY_TO_PUSH
- 수집 50/50계정 완료, collector DONE/alive=false. finish queue·열린 페이지·Detail·legacy transaction 모두 없음.
- 33패키지 / 새 게시물 48개 / 직접 판정 이미지 184장(착용 품목 있음 168, 패션 대상 없음 16). 나머지 캐러셀 이미지는 기존 자동 건너뜀 규칙 적용.

| 공개본 | 이전 | 이번 | 증감 |
|---|---:|---:|---:|
| 계정 | 50 | 50 | 0 |
| 게시물 | 3,893 | 3,941 | +48 |
| 자산 | 39,650 | 40,121 | +471 |

- 변경 파일: index.html·release_report.json 수정 2개, 내용 해시가 바뀐 core 및 월별 JSON 12개 추가·이전 12개 제거. 합계 26개 경로. 공개 릴리스 범위 설정은 유지.
- 파일럿 재판정 이미지 수: 176장 / 57게시물. 공개본의 Base key·착용 맥락·디자인·속성이 현재 생산 Detail과 176장 전부 일치하며, 해당 물리 인벤토리는 1,285행.
- 보류 24장 / 7게시물: 원본 이미지 재열람·재판정·커밋 없음. 현재 생산 Base·Detail이 고정 범위의 이전 원문과 모두 일치하며, 공개본에도 24장이 그대로 포함됨.
- 도식화: PUBLISHED_VERIFIED S3 catalog 참조 유지. 생성된 공개 HTML에서 82px / opacity 0.85 / multiply 확인. 옛 Pages 표시 파일 411개는 복원되지 않았고 해당 자산 디렉터리 파일은 0개.
- 대시보드 생성·공개 빌드 완료, release validator PASS(50계정·3,941게시물·40,121자산, Meta CDN·로컬 review 경로 0).
- 다음: 승인된 커밋 메시지 `최신화 라운드 2026-11-08 반영 (전 계정)`으로 커밋·push → LIVE_BYTES_PASS → Snowflake round 동기화 1회.
