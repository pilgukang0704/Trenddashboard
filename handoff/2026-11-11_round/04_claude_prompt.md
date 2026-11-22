# 11/11 라운드 릴리스 재개 — UI 조건 정정
- 작성: claude, 2026-11-12 KST
- 상태: IN_PROGRESS
- 이전 파일: 03_codex_stop.md

## 정정
01의 "4개 탭(Attributes 포함)" 조건은 Claude가 잘못 쓴 것이다. 03의 판단이 맞다.
11/09 `handoff/2026-11-09_attribute-breakdown/07`(사용자 요청)에서 Attributes를 4번째 탭에서 빼고 `#contentFilterSummary` 영역으로 옮겼다. 현재 정상 UI는 다음과 같다.
- 이슈 디자인 탭 3개: Design type / Structure / Surface
- `#contentFilterSummary` 안의 속성 영역(작은 축 카드, 선택 속성 칩, 전체 해제)
- 디자인 카드의 "속성 보기" 버튼

UI 조건을 아래로 바꾼다. 나머지 01 조건은 그대로다.
- 위 3탭과 속성 영역, "속성 보기" 버튼이 직전 릴리스(c4a8a51)와 같다.
- 모바일 Categories 버튼과 S3 도식 catalog 참조가 유지된다.

03에 따르면 이 조건은 이미 충족됐다. 데이터 manifest 외 HTML/CSS/JS가 직전 릴리스와 같기 때문이다.

## 재개 순서
1. fresh `status`로 남은 작업이 없는지 확인한다. 03 이후 운영 저장소가 바뀌지 않았는지도 본다.
   - 바뀌었으면 공개 빌드를 다시 한다.
   - 다시 빌드하면 validator와 운영 값 전수 비교를 다시 한다.
2. `pages_release`의 공개 validator를 다시 실행해 PASS를 확인한다.
3. 커밋 `최신화 라운드 2026-11-11 반영 (전 계정)` 후 push한다. 원격 main과 일치하는지 확인한다.
4. Pages deploy가 끝나면 live verify를 한다. 증빙은 `data/review/vlm/refresh_20261111_live.json`이다(LIVE_BYTES_PASS).
   - deploy가 timeout이나 실패로 끝나면 재시도하지 않는다. 보고하고 멈춘다.
   - 브라우저 도구 오류는 멈출 이유가 아니다. HTTP 바이트 검증으로 충분하다.
5. `sync_trend_snowflake.py --kind round --round 2026-11-11`을 1회 실행한다.
   - 보고 항목: POST·ITEM 총행, upsert·delete 수, METRICS_HISTORY 2회 이상인 게시물 수
   - Snowflake STOP이 나면 보고만 하고 릴리스는 되돌리지 않는다.
6. 끝나면 `05_codex_report.md`(DONE)에 결과를 쓴다. 커밋 해시, live 증빙, Snowflake 결과를 넣는다.

수집과 완료된 패키지는 다시 실행하지 않는다.
