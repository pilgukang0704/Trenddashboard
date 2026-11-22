# 다음 라운드 전 준비 목록 (2026-11-16 작성)

## 1. 근거 문구 한글 깨짐: 원인 분석 (확인 완료)

### 증상
- `base_task.json`의 summary·exclusions·evidence·d_evidence·notes에서 한글이 `?`로 바뀌었다.
  - 예: `[KC] ?? ?? ??? ???? ? ?? ??`
- 깨진 문구는 운영 Detail 스토어로 들어갔고, Snowflake `IG_TREND_ITEM`의 아래 열에도 들어갔다.
  - `VISIBLE_EVIDENCE`, `SEPARATION_EVIDENCE`, `UNCERTAINTY_NOTES`
- 아이템·디자인 타입·속성·신뢰도와 공개 사이트는 영향이 없다. 공개 builder가 근거 필드를 내보내지 않는다.

### 원인 (재현함)
- Codex는 base_task.json을 고칠 때 PowerShell here-string으로 python 코드를 만들어 stdin으로 넘긴다.
  - 형식: `@' ...python... '@ | python.exe -X utf8`
- Codex가 쓰는 Windows PowerShell 5.1(프로필 없음)은 `$OutputEncoding`이 **US-ASCII**다. 그래서 파이프로 넘기는 순간 한글이 `?`로 바뀐다.
  - `-X utf8`는 python 쪽 설정이라 소용없다. python이 받기 전에 이미 바뀐다.
  - 재현 결과(11/16): `print(repr('한글 테스트'))` 출력이 `'?? ???'`
- Codex는 거의 항상 이 방식으로 쓴다(11/16 base_task 쓰기 약 110회 중 apply_patch 3회).
  - 문구를 **영어로 쓰면 문제가 없고, 한글로 쓴 날만 깨진다.**
  - 11/16도 j876my까지는 영어였고, xgyeon에서만 한글로 썼다.
- check가 막지 못했다. `NOT_VISIBLE:`, `BASE_FIX:` 같은 영문 접두어가 살아 있으면 통과하고, `??` 문구는 검사하지 않는다.

### 범위
- Base 패키지 37개, 10/10 ~ 11/16.
  - 10/10~10/20: 13개
  - 11/1: 9개
  - 11/5: 6개
  - 11/6: 2개
  - 11/8: 6개
  - 11/16: 1개 (xgyeon)
- 운영 Detail: 25개 계정, 436자산
- Snowflake ITEM: 약 2,400행 (전체 171,399행의 약 1.4 %)
- 11/16 xgyeon은 Detail 근거를 영어로 다시 썼다(detail_20261116_094242). 다만 Base에서 자동 복사되는 근거 80문장은 아직 깨져 있다.

### 왜 한 달 넘게 몰랐나, 보정은 왜 두 번 멈췄나 (11/16 분석)

| 원인 | 막는 장치 |
|---|---|
| Codex 셸의 파이프가 US-ASCII라 한글이 `?`로 바뀌었다 | AGENTS 규칙: apply_patch만 쓰고, 파이프마다 UTF-8 접두어를 붙이고, 세션 시작 때 한글 시험을 한다. 운영자 PowerShell 프로필도 UTF-8로 바꿨다 |
| check가 영문 접두어만 보고 문장 내용은 보지 않았다 | base-check·detail-check·finish-queue가 `??`·U+FFFD를 거부한다(`garbled_text_errors`) |
| 근거 열을 아무도 보지 않았다. 공개 사이트에는 근거가 나가지 않는다 | 위 check가 Snowflake로 가기 전 단계에서 막는다 |
| Detail 근거는 Base 문장을 복사한다. semantic만 고쳐서는 Base에서 온 깨진 문장이 그대로 남았다 | `detail-redo --amend --evidence-repair` 경로를 만들었다(docs/VLM_FLOW.md) |
| 지시서 오류 1: "캐러셀 6장째 이후는 대상 아님"을 Codex가 이미 있던 151자산에도 적용했다 | handoff/README.md "Claude 지시서 작성 전 확인" 2번: 범위를 수로 적는다 |
| 지시서 오류 2: "공개 데이터에는 근거 필드가 없다"고 썼다. 실제로는 전체 payload에 있고 배포 파일을 만들 때만 빠진다. 그래서 해시가 달라져 STOP했다 | 같은 README 1·3번: 전제는 코드로 확인하고, 불변 검증은 실제 배포 파일로 한다 |
| 옛 판정 2건이 지금 검사와 충돌했다. 한글 근거일 때는 영어 키워드 검사에 걸리지 않았다 | AGENTS "When not to stop"에 추가: 근거만 보정할 때는 `--skip-asset`으로 제외하고 계속한다. 판정은 항목 3-1에서 따로 고친다 |

## 2. 다음 라운드 전에 정할 것 / 할 것

| # | 항목 | 상태 | 할 일 |
|---|---|---|---|
| 1 | 인코딩 재발 방지 규칙 | 완료 | AGENTS.md에 추가했다: 파일 편집(apply_patch)만 쓰고, PowerShell→python 파이프 금지, 영어 근거 허용 |
| 2 | 인코딩 원천 차단 | 완료(11/16, Claude) | 아래 둘 다 적용 |
|   | ㄱ. PowerShell 기본값 수정 | 완료 | `D:\OneDrive - F&F\문서\WindowsPowerShell\profile.ps1`에 `$OutputEncoding = UTF-8` 추가. 프로필을 읽는 새 powershell.exe에서 한글 파이프가 정상인 것을 확인했다. **다음 Codex 세션 시작 때 Codex 셸에서도 `$OutputEncoding.EncodingName`이 UTF-8인지 한 번 확인한다**(샌드박스가 다른 사용자로 돌면 프로필이 안 읽힐 수 있다) |
|   | ㄴ. check에 가드 추가 | 완료 | `scripts/vlm_flow.py`의 `garbled_text_errors()`를 추가하고, `build_base_decisions`(base-check·finish-queue·finish)와 `compile_detail`(detail-check·detail-commit)에 연결했다. 기존 패키지 1,826개에서 깨진 37+35개만 걸리고 오탐은 0개였다. 테스트: `scripts/test_vlm_flow_garbled_text.py` 4개 PASS |
| 3 | 깨진 근거 보정(25계정·436자산) | 완료(11/17, Snowflake 포함) | 434자산을 보정했다(앞 5장 283, 6장째 이후 151). 2자산은 제외했다. 판정 해시는 같고, 공개 payload도 근거 3필드 말고는 차이가 0이다. 경과: handoff/2026-11-16_evidence-repair/ |
| 3-1 | 제외 2자산 판정 검토 | 완료(11/17) | jisoo39: piece_02를 HD에서 TO 이너로 재분류했고, 허리에 묶은 옷 piece_06을 삭제했다. ririri.xx: 아이템 4개는 유지하고 신뢰도와 속성을 다시 판정했다. 새 명시 자산 scope 경로로 처리했다. 공개 보정 배포(pages_release f09b616, `fix_20261117_s3_live.json`)를 거쳐 Snowflake ITEM 171,398행, `??` 0행이다. 경과: handoff/2026-11-17_two-asset-relabel/ |
| 4 | Codex 브라우저 연결 | 미해결 | 새 세션에서도 `The browser access host is unavailable`이 나온다. 크롬 재시작 뒤에도 Codex 연결 프로그램(codex-chrome-native-host)이 한 번도 실행되지 않았다. 확인 순서: Codex 앱 설정의 브라우저 연결 항목 → ChatGPT 확장 재설치 → 앱 재시작. 새 공개 주소 `static-dashff.fnf.co.kr`은 Codex 허용 목록에 아직 없다 |
| 5 | wait 호출 수 | 적용(11/17), 다음 라운드에서 측정 | 11/16 세션 기록으로 확인했다. exec_command는 요청값(290초)과 상관없이 30초 만에 `session_id`만 돌려주고, 그래서 write_stdin을 한 번 더 부른다. AGENTS 4단계에 한 셀 안에서 반복하는 코드를 넣고, wait를 240초로 줄였다(최악 약 260초, 셀 한도 300초 안). 다음 라운드에서 wait 1회가 호출 1번으로 끝나는지와 결과 유실이 0인지 확인한다 |
| 6 | yjinpp | 유지(11/17 사용자 결정) | 11/13과 11/16 두 라운드 연속 new=0이다(최근 공개 게시물 10/09). 계속 0이면 대상 계정 유지 여부를 정한다 |
| 7 | 맥북 이전 | 라운드 후 | OneDrive F&F로 옮기고 `.env`·키는 따로 옮긴다(docs/VISION_MODEL_PLAN.md) |

## 3. 이번 라운드에서 해결된 것
- nnnyr_ 10/30 멈춤처럼 보인 문제: 자동 대상이 콘텐츠 목록을 좁히던 UI 버그를 고쳤다. 11/16 공개 사이트에서 nnnyr_ 14개 표시를 확인했다.
- wait 결과 유실: node_repl을 일반 셸로 바꿔 유실 0이 됐다.
