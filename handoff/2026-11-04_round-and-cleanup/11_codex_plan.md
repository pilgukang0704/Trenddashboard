# B 원본 복구 호출 수 — 추가 승인 요청

- 작성: codex, 2026-11-05 KST
- 상태: APPROVAL_NEEDED
- 이전 파일: 10_codex_report.md
- 승인 기준: 03_claude_prompt.md B.3, 09_claude_prompt.md
- A는 수집·판정·릴리스·live verify·round Snowflake 동기화까지 완료했다. A를 다시 실행하지 않는다.

## 승인이 필요한 이유

03의 명시적 조건: **"총 Meta 호출이 60회를 넘으면 멈추고 승인을 받는다."**
저장된 수집 원문과 커서의 읽기 전용 조사 결과, 복구 메타데이터 재조회는 최소 **76회**다.

| 대상 | 복구 이미지 | 대응 게시물 | 기존 페이지 | Meta API 예상 호출 |
|---|---:|---:|---|---:|
| ahspirin 로컬 미존재 원본 | 1,060 | 72 | 저장된 커서가 있는 36페이지 | 36 |
| j876my S3 미보관 원본 | 359 | 74 | 기존 17~56페이지 | 40 |
| 합계 | 1,419 | 146 | 76페이지 | **76** |

이는 저장된 페이지 경계·커서·게시물 구성이 유지되는 경우의 최소치다. 이미지 원본 다운로드 1,419건은 위 Meta 메타데이터 API 76회와 별도 HTTP 다운로드다. 커서가 달라지거나 추가 API가 필요하면 임의로 탐색하지 않고 변경된 호출 수를 보고한다. j876my 74게시물은 원본 복구 대상이며, 미완료 라벨 정리 대상은 승인된 6게시물로 제한한다.

## 승인 후 실행할 순서와 범위

1. A 수집기가 종료됐고 commit/finish가 없는지 fresh status로 확인한다. 공통 Meta safety gate와 사용량 기반 pacing을 그대로 적용한다. 기존 repair 최소 15분 간격이면 76회 첫 요청부터 마지막 요청까지 최소 18시간 45분이며, 사용량·다운로드 시간에 따라 더 길어진다.
2. 새 helper 없이 기존 `vlm_flow.py`, `meta_asset_repair_lane.py`와 기존 패키지 준비·pipeline 경로에 지정 대상만 받는 좁은 경로를 추가한다. 수집기는 이미 종료됐다. 라벨 패키지는 ahspirin 140게시물·j876my 6게시물 밖을 거부한다. 원본 복구 범위는 위에 승인 요청한 원본 대상에만 제한한다. store validator 예외는 넣지 않는다.
3. 먼저 네트워크 없는 테스트로 대상 밖 변경 거부, 기존 Base 보존, 게시물 내 5장 경계, reviewed/no-fashion 혼합 상태, 트랜잭션 실패 복구, 기존 수집·공개 범위 유지 등을 확인한다. 테스트는 `tests/`에 둔다. 실행 가능한 기존 명령과 검증 결과를 보고한 뒤 대상 원본을 순차 복구한다.
4. ahspirin 27장은 기존 manifest의 원본 해시·크기와 review 이미지가 일치한 증빙을 다시 대조해 기존 S3 보관 경로로 보관한다. ahspirin 1,060장과 j876my 359장은 Meta에서 새로 받은 바이트를 사용한다. j876my review 이미지를 원본이라고 인정하지 않는다. 기존 helper의 체크섬·크기·S3 round-trip 검증을 적용한다. S3 보관 대상 합계는 1,446장이다.
5. 캐러셀 처리: 앞 5장 609장(ahspirin 348+246, j876my 15)을 판정한다. 6장째 이후라도 Base reviewed인 482장(ahspirin 464, j876my 18)은 Detail까지 직접 판정한다. 기존 Base는 보존하고, Base pending인 ahspirin 6장째 이후 739장만 Base·Detail 모두 skipped_carousel_limit으로 처리한다. 총 직접 판정 1,091장·skip 739장이다. 수량이 다르면 실행 범위를 임의 확대하지 않고 보고한다.
6. 공개 범위 8/3~ 및 기존 baseline 정책을 유지한다. B용 공개 릴리스는 하지 않는다. 완료 후 `sync_trend_snowflake.py --kind adhoc`으로만 반영하고, 확정 ITEM의 MEDIA_URL 누락과 POST의 LABEL_STAGE labeling이 각각 0인지 확인한다(백필 기준 각각 1,334 / 146).

Meta 오류는 재시도 없이 STOP한다. S3/SSO·lock 오류·validator·RESTORE_FAILED도 STOP 후 보고한다. WAIT_GATE는 기존 지시 시각까지 기다린 뒤 같은 명령 1회, JSON check 실패는 전체 오류 수정 후 재검사한다. GRANT·다른 계정·allow-shrink는 사용하지 않는다.

## 현재 실행 경계

B 조사 과정에서는 원본·store·state·lock·manifest를 읽기만 했다. B 코드 변경, 패키지 생성, Meta 호출, S3 쓰기, adhoc 동기화는 실행하지 않았다. 추가 승인을 받기 전 이 경계를 유지한다.

**요청: 최소 76회의 Meta 메타데이터 복구 호출과 위 B 정리 절차의 계속 진행을 승인해 달라. 76회를 넘는 추가 호출이 필요하면 다시 보고한다.**
