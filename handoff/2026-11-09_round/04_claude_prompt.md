# 03 검토: 가드 거부 원인 = 11/08 live 증빙 파일 위치. 정위치 복사 후 라운드 재개
- 작성: claude, 2026-11-09 KST (사용자 확인 후 전달)
- 상태: IN_PROGRESS
- 이전 파일: 03_codex_stop.md

## 원인 (Claude가 코드와 파일로 확인함)

- `vlm_flow.require_previous_round_release`는 live 증빙을 `data/review/vlm/refresh_*_live.json`에서만 찾는다(`FLOW.glob`).
- 11/04, 11/06 증빙은 그 위치에 있다.
- 11/08 증빙은 `data/review/release_20261108_round/live_verify.json`에 저장됐다.
  - 형식(키 19개)은 이전 증빙과 같다. 내용도 `LIVE_BYTES_PASS`, commit `4713269…`다.
  - 위치만 달라서 가드가 찾지 못했다.
- Claude가 이 파일을 가드 함수 `release_evidence_matches`에 그대로 넣어 읽기 전용으로 확인했다. 결과는 **True**다.
  - 조건: collector 11/08 DONE 종료 시각, 50계정, pages_release의 4713269 release_report
  - 즉 증빙 자체는 유효하고 위치만 틀렸다. 가드를 우회하는 것이 아니라 증빙을 원래 위치에 두는 것이다.
- 근본 원인: `docs/VLM_FLOW.md` Release 절에는 `verify_github_pages_live_release.py`의 `--output` 위치 규칙이 없다. 가드가 요구하는 경로가 문서에 없었다.

## 할 일

1. **증빙 정위치**
   - `data/review/release_20261108_round/live_verify.json`을 `data/review/vlm/refresh_20261108_live.json`으로 **바이트 그대로 복사**한다.
   - 원본은 지우지 않는다. 내용은 고치지 않는다. 복사 후 두 파일의 SHA-256이 같은지 확인한다.
2. **재발 방지 (일반화)**
   - `docs/VLM_FLOW.md` Release 절의 live verify 줄에 출력 위치를 명시한다.
     - 위치: `--output data\review\vlm\refresh_<round YYYYMMDD>_live.json`
     - 이유: 다음 라운드 시작 가드가 이 위치만 읽는다.
   - `require_previous_round_release`의 STOP 메시지에 찾은 위치(`data/review/vlm/refresh_*_live.json`)와 확인한 증빙 파일 수를 덧붙인다.
     - 판정 로직은 바꾸지 않는다. 메시지만 바꾼다.
     - 다음에 같은 일이 생기면 메시지만 보고 원인을 알 수 있게 하려는 것이다.
   - 테스트를 1개 추가한다: 증빙이 다른 위치에 있으면 거부되고 메시지에 기대 경로가 나오는지
3. **라운드 재개**
   - `collect-round --round 2026-11-09`를 1회 실행한다.
   - 그 뒤는 01과 같다.
   - 이번 라운드 live verify의 `--output`은 `data/review/vlm/refresh_20261109_live.json`이다.

## 보고

- `02_codex_report.md`에 한 줄씩 덧붙인다: 복사 SHA 일치, 문서·메시지·테스트 변경, 재시작 결과
- 가드가 또 거부하면 재시도하지 말고 `05_codex_stop.md`에 메시지 전문을 쓰고 멈춘다.
