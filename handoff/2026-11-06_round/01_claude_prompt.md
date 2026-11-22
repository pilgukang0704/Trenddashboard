# 최신화 라운드 2026-11-06 + 이후 빈 Design Type 진단 계획
- 작성: claude, 2026-11-06 KST (사용자 요청)
- 상태: IN_PROGRESS
- 이전 파일: 없음 (새 주제). 직전 주제: `handoff/2026-11-04_round-and-cleanup/31_codex_report.md` (B COMPLETE)

## 순서

1. **라운드 2026-11-06**: 수집 → 라벨 → 릴리스 1회 → live verify → Snowflake round 동기화
2. **빈 Design Type 진단**: 읽기 전용 조사와 표본 확인까지만 한다. 계획을 쓰고 멈춘다(`APPROVAL_NEEDED`). 재판정은 하지 않는다.

1이 끝난 뒤에 2를 한다. 둘을 섞지 않는다.

## 1. 라운드 2026-11-06

### 시작 전
- `docs/REBOOT_HANDOFF.md`와 fresh `status`를 확인한다.
  - B 완료(`cleanup_20261105` complete=true)
  - finish queue와 collector가 비어 있는지
- 시작 가드는 직전 라운드 배포를 확인한다.
  - 직전 라운드 커밋: `3f8d2e8`, 메시지 "최신화 라운드 2026-11-04 반영"
  - 그 뒤에 도식화 커밋 2개(`fb900b8`, `de55811`)가 있다.
  - 이 커밋들 때문에 가드가 거부하면 우회하지 말고 `NN_codex_stop.md`에 쓰고 멈춘다.

### 진행
- `collect-round --round 2026-11-06`로 시작한다. 그 뒤는 AGENTS.md의 Refresh round loop를 그대로 따른다.
  - Base와 Detail을 함께 판정한다.
  - `finish-queue`를 쓴다. 기다릴 때는 `wait`를 쓴다.
- B 때의 "명령 하나씩 순차 실행" 규칙은 B 전용이다.
  - 라운드는 원래 방식대로 수집기와 finish를 백그라운드로 돌린다.
  - 같은 명령을 겹쳐 실행하지는 않는다.
- known 게시물의 반응 재관측은 11/04처럼 `instagram_post_metric_observations.jsonl`에만 추가한다.

### 릴리스 (라운드 완료 후 1회)
- 커밋 메시지: `최신화 라운드 2026-11-06 반영 (전 계정)`
- **도식화가 유지되는지 확인한다.** 이번이 도식화 반영 후 첫 정식 빌드다.
  - 빌드한 `pages_release` HTML이 S3/CloudFront 도식화 catalog(`assets/design_type_flats/s3/display.json`의 활성 catalog)를 참조해야 한다.
  - 카드 표시가 그대로여야 한다: 82×82px, opacity 0.85, multiply.
  - 옛 GitHub 표시 파일(삭제된 411개)이 다시 생기면 안 된다.
  - 하나라도 어긋나면 push 전에 멈추고 보고한다. 빌드 산출물을 손으로 고치지 않는다.
- push 전에 diff 요약을 보고 파일에 쓴다: 계정, 게시물, 자산 증감과 변경 파일 종류.
- live verify(LIVE_BYTES_PASS)를 한다. 공개 브라우저에서 catalog 410종과 카드 1개 표시도 확인한다.
- 그다음 `sync_trend_snowflake.py --kind round --round 2026-11-06`을 1회 실행한다.
  - 보고 항목: POST·ITEM 총행, upsert와 delete 수, METRICS_HISTORY 2회 이상인 게시물 수
  - Snowflake STOP이 나면 보고만 한다. 공개 릴리스는 되돌리지 않는다.

### 보고
- 라운드 결과는 `02_codex_report.md`부터 쓴다.
- 중지 조건은 AGENTS.md와 같다: Meta 오류, S3/SSO, lock, validator, RESTORE_FAILED.

## 2. 빈 Design Type 진단 (릴리스·동기화 뒤, 읽기 전용)

### 배경
- B 31 보고: 공개 범위 확정 ITEM 113,833건 중 8,119건은 디자인이 비어 있고 NOT_VISIBLE도 아니다. 그중 9월 Base는 4,049건(KST)이다.
- Claude가 11/06 Snowflake에서 조회한 수치는 다르다. 조건: IS_RELEASED·IS_LABEL_FINAL, DESIGN_TYPE_KEY NULL, IS_NOT_VISIBLE 아님. 결과는 12,970건, 이미지 7,650장이다.

| 그룹 | ITEM | 이미지 |
|---|---:|---:|
| Acc_etc (핵심 아님) | 5,626 | 4,720 |
| 핵심 INNER | 2,714 | 2,501 |
| 핵심 BOTTOM | 2,059 | 1,943 |
| 핵심 Shoes | 967 | 874 |
| 핵심 Bag | 725 | 702 |
| 핵심 OUTER | 681 | 663 |
| 핵심 Headwear | 198 | 191 |
| **핵심 합계** | **7,344** | **4,298** |

- 핵심 4,298장을 모두 다시 보면 B 속도(시간당 약 43장)로 100시간 가까이 걸린다. 그래서 바로 재판정하지 않고, 먼저 원인과 우선순위를 확인한다.

### 할 일 (데이터 변경 없이)
1. **8,119와 12,970이 다른 이유를 맞춘다.** 기준 차이를 표로 쓴다. 예: primary 디자인, 물리 아이템 중복, 신발 한 켤레 두 행, 공개 범위 정의.
2. **핵심 카테고리의 빈 디자인을 나눠서 센다.**
   - Base 판정 월(9월 / 10월 / 11월), 계정, 게시월, 그룹·Base key별로 나눈다.
   - 9월 Base 비율이 높은 계정이 있으면 따로 표시한다.
3. **표본 확인**: 핵심 빈 디자인 이미지 40장을 고른다.
   - 그룹별로 고르게 고르고, 9월과 10월 이후를 섞는다.
   - 원본을 직접 열어 각 항목을 하나로 분류한다:
     - (a) 지금 규칙이면 디자인을 줄 수 있다
     - (b) 정말 가려져 NOT_VISIBLE이 맞다
     - (c) Base 자체가 틀렸다
     - (d) 기타
   - 판정은 기록만 한다. store는 바꾸지 않는다.
4. **계획을 쓴다** (`NN_codex_plan.md`, `APPROVAL_NEEDED`).
   - 표본 결과로 추정한 고칠 수 있는 비율과 예상 시간을 적는다.
   - 추천 범위를 적는다. 예: 핵심 카테고리만, 9월 Base만, 반응 상위 게시물부터.
   - 실행 방식을 적는다. 기존 cleanup-relabel 경로를 쓸 수 있는지, Meta·S3가 필요한지(원본이 이미 S3에 있으면 Meta 0회).
   - Acc_etc는 디자인 타입이 원래 없는 품목이 많을 것이다. 따로 판단 근거를 적는다.

재판정, store 변경, Meta 호출, 릴리스는 이 단계에서 하지 않는다.
