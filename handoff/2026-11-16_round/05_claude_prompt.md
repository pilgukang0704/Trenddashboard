# xgyeon 근거 문구 한글 깨짐 보정 + 브라우저 연결 확인
- 작성: claude, 2026-11-16 KST (사용자 요청: 보정 지시, 앞으로 Codex가 사이트를 직접 확인)
- 상태: IN_PROGRESS
- 이전 파일: 04_codex_report.md

## 사용자 승인 범위
- xgyeon 11/16 패키지의 근거·노트 문구 보정. 이 보정에 한해 `detail-redo`를 승인한다.
- 보정 결과의 Snowflake 반영(기존 `sync_trend_snowflake.py`의 정해진 kind만 쓴다).
- 공개 사이트 재배포는 승인하지 않는다. 공개 데이터가 바뀌어야 한다고 판단되면 하지 말고 보고한다.
- push 금지, pages_release pull·merge·reset 금지, 운영 스토어·잠금·manifest 직접 수정 금지는 그대로다.

## 확인된 범위 (Claude가 11/16 저녁 검색)
- 깨진 문구(`??`가 이어진 한글)는 xgyeon 두 패키지에만 있다. 오늘 다른 계정의 패키지에는 없다.
  - `data/review/vlm/xgyeon/p0001_261116_071529` (Base): 약 184곳
  - `data/review/vlm/xgyeon/detail_20261116_075020` (Detail): 약 297곳
- `NOT_VISIBLE:`, `BASE_FIX:` 같은 영문 접두어는 살아 있어 check는 통과했다. 그 뒤의 이유 문장이 깨졌다.
- Snowflake `IG_TREND_ITEM`의 `VISIBLE_EVIDENCE`, `SEPARATION_EVIDENCE`, `UNCERTAINTY_NOTES`에도 깨진 문구가 들어갔을 수 있다.

## 원인과 재발 방지 (AGENTS.md에 추가됨)
- Windows PowerShell 5.1은 파이프나 인수로 python에 넘기는 문자열을 기본 ASCII로 바꾼다. 그래서 한글이 `?`가 된다.
- 앞으로 `base_task.json`과 `semantic.json`의 문구는 파일 편집(apply_patch)으로만 쓴다. PowerShell 문자열을 python에 넘겨 JSON을 쓰지 않는다.
- 근거 문장은 영어로 써도 된다(docs/VLM_FLOW.md 예시도 영어).

## 할 일
1. 범위 재확인: xgyeon 자산의 운영 Base·Detail 스토어와 Snowflake ITEM에서 깨진 문구가 있는 자산·필드를 읽기만 해서 센다. 다른 계정에서 나오면 함께 적는다.
2. Detail 보정: `detail-redo data/review/vlm/xgyeon/detail_20261116_075020 --amend --reason "evidence text corrupted to ? by PowerShell encoding"`.
   - 판정(아이템·디자인 타입·속성·신뢰도)은 바꿀 이유가 없으면 유지한다.
   - 규칙대로 각 이미지를 다시 열고 근거·노트 문장을 새로 쓴다. 메모나 깨진 문구에서 추측해 채우지 않는다.
   - check PASS 후 detail-commit.
3. Base 근거: Base 근거만 고치는 감사된 명령이 없으면 우회하지 않는다(스크립트 작성, 스토어 직접 수정 금지). 영향 범위와 필요한 명령을 보고서에 적는다.
4. Snowflake: 보정된 자산만 반영하는 기존 경로(예: `--kind adhoc`)가 있으면 1회 실행하고 결과를 적는다. 없거나 `round` 재실행이 필요하면 실행하지 말고 보고한다.
5. 공개 데이터 영향 확인: 공개 포맷에 근거 문구가 들어가는지 확인만 한다. 들어가지 않으면 재배포 없음으로 끝낸다.

## 브라우저 연결 확인 (사용자가 ChatGPT 확장 활성·로그인 확인함)
- 오전 세션은 10:24에 시작돼 브라우저 연결 정보가 그때 고정됐을 수 있다. 이 작업은 새 세션에서 시작한다.
- 맨 먼저 브라우저로 공개 사이트를 연다: https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site/index.html
  - 사이트 허용 요청이 뜨면 사용자에게 허용을 받는다.
  - 크리에이터 nnnyr_를 고르고 "N개 일치 콘텐츠"와 맨 위 콘텐츠 날짜를 적는다. Claude 확인값은 14개다.
- 다시 `browser access host is unavailable`이면 오류 문구 그대로 적고 이 부분만 멈춘다. 보정 작업은 계속한다.

## 보고
- `06_codex_report.md`에 짧게: 범위 숫자, redo 결과, Base 근거 처리, Snowflake 결과, 공개 영향, 브라우저 확인 결과.
