# Trend Dashboard → Snowflake 적재 설계 (FNF.ORG_MLB_AX)

작성 2026-11-04, 같은 날 개정: 테이블을 2개로 줄였다(활용 편의, 사용자 요청).
구현은 Codex 개발 작업으로 하고, 이 문서를 설계 원본으로 삼는다. 구현 중 사실과 다른 점(필드 위치,
상태값, 게시물 메타 원천 등)이 나오면 임의로 바꾸지 말고 보고한 뒤 이 문서를 고친다.

## 1. 구성 요약

| 테이블 | 단위(1행) | 용도 |
|---|---|---|
| `IG_TREND_POST` | 게시물 1개 | 게시물·계정·반응 수치, 이미지 목록과 S3 위치, 라벨 진행 상태. **반응 합계와 전체 게시물 수 같은 분모**는 여기서 계산 |
| `IG_TREND_ITEM` | 이미지 안의 아이템 1개 | 아이템 코드·디자인 타입·주요 속성 컬럼, 근거. 게시물·이미지 핵심 정보가 함께 들어 있어 **조인 없이** 트렌드 조회 |

- 두 테이블은 `POST_ID`로 연결된다. 뷰, 차원 테이블, 이력 테이블은 만들지 않는다.
- 용어 라벨과 분류(대/중분류)는 각 행에 펼쳐 넣는다.
- 반응 수치 이력은 `IG_TREND_POST.METRICS_HISTORY` 배열에 쌓는다.
- 동기화 이력은 각 행의 `SYNC_ID`, `LOADED_AT`과 로컬 보고서(`outputs/snowflake_sync/<SYNC_ID>.json`)로 남긴다.

## 2. 원칙

- 로컬에 있는 **모든** 데이터(수집, Base·Detail 라벨, S3 원본 메타)를 한 번 백필한다. 이후 라운드마다 같은
  스크립트로 **전체 상태를 동기화**한다. MERGE 후 원천에서 사라진 행은 삭제하므로, 다시 실행해도 결과가 같다.
- **쓰기 원본은 로컬 생산 store** 그대로다. Snowflake는 하류 복제본이다. `vlm_flow.py`, 생산 store, state,
  lock, manifest는 읽기만 한다.
- 미확정 라벨도 적재하고 `IS_LABEL_FINAL`, `IS_RELEASED`로 구분한다. 분석은 `IS_LABEL_FINAL = TRUE`만 쓴다.
- 이미지 바이트는 넣지 않는다. S3 key와 CloudFront URL만 저장한다.
- 넣지 않는 것: 로컬 경로(`decision_file`, `local_avatar_path` 등), 만료되는 Meta CDN URL(`scontent`, `fbcdn`,
  `cdninstagram`), 토큰·비밀값, 검수 패키지 내부 파일.
- 같은 스키마의 `MUSINSA_*`와 관례를 맞춘다. 컬럼은 대문자, `LOADED_AT`, 한국어 COMMENT를 쓰고,
  `ITEM_CODE`·`ITEM_GROUP` 값도 같은 체계를 쓴다.

## 3. 원천과 S3

| 원천(로컬) | 들어가는 곳 |
|---|---|
| `data/processed/instagram_account_profiles.json` | POST의 계정 컬럼 |
| 게시물 메타: `update_trend_dashboard.py`가 대시보드 payload를 만들 때 쓰는 원천 | POST의 게시물·반응 컬럼 |
| `data/processed/instagram_post_metric_observations.jsonl` | 추가 전용 known 게시물 관측 이력. CSV의 원관측과 합쳐 METRICS_HISTORY 복원 |
| `data/processed/instagram_asset_labels.json` (Base) | POST.ASSETS의 Base 상태 |
| `data/processed/instagram_asset_design_labels.json` (Detail) | ITEM 전체, POST.ASSETS의 Detail 상태 |
| `data/processed/durable_media_urls.json` | S3 key, URL, sha256, 크기 |
| `pages_release/release_report.json`, `pages_release/data/*.json` | `IS_RELEASED`, 검증 |
| `data/taxonomy/fashion_design_ontology.json` | 디자인 라벨, 트렌드 기준(0.7 / 0.65), 제외 용어 |
| `data/taxonomy/outfit_mid_categories.json`, `fashion_design_item_routes.json` | 대/중분류, ITEM_CODE 라우팅 |

S3는 `data/reference/dashboard_media_s3_config.json` 기준이다.

- 버킷 `op-milkyway-pub-s3`(ap-northeast-2)
- key `mlb_ax/trend_dashboard/media/{username}/originals/{asset_id}_{sha256_12}.{ext}` (immutable)
- 공개 URL `https://static-dashff.fnf.co.kr/` + key
- 설정의 `public_base_url`에는 `prefix`가 이미 포함된다. URL 검증은
  `public_base_url + (전체 key에서 prefix를 뺀 상대 경로)`로 한다.
  `ASSETS.s3_object_key`에는 durable overlay의 `original_object_key`와 같은 **전체 key**를 저장한다.
- 전송 방식은 무신사 적재와 같다: gzip NDJSON → `PUT @~/ig_trend_sync/<SYNC_ID>/` → 임시 테이블로 `COPY`
  → `MERGE`. Snowflake에 AWS 키나 외부 stage를 만들지 않는다.

## 4. 상태값

- 이미지 `IS_LABEL_FINAL`: Base가 최종이고 Detail이 `reviewed` 또는 `not_applicable_no_fashion`이다.
  판정 집합은 `build_github_pages_release.py`의 `FINAL_BASE`/`FINAL_DETAIL`을 import한다.
- `DETAIL_STATUS` 원문 값: `reviewed`, `not_applicable_no_fashion`, `skipped_carousel_limit`,
  `pending_design_vlm`, `needs_review`
- 게시물 `LABEL_STAGE`:
  - `collected`: Base 이미지가 아직 없음
  - `labeling`: 일부 이미지만 최종
  - `final`: 모든 이미지가 최종이거나 캐러셀 5장 제한으로 건너뜀
- 게시물 `IS_LABEL_FINAL` = (`LABEL_STAGE = 'final'`)
- `IS_RELEASED`: 현재 `pages_release/data/posts-*.json`에 포함되어 있음

## 5. DDL

PRIMARY KEY는 Snowflake에서 강제되지 않으므로 스크립트가 업로드 전에 중복을 검사한다.
컬럼 정의의 원본은 `scripts/trend_warehouse_schema.py` 한 곳이고, 아래 DDL은 그 모듈이 만드는 결과와 같아야 한다.

```sql
CREATE TABLE IF NOT EXISTS FNF.ORG_MLB_AX.IG_TREND_POST (
  POST_ID                 TEXT NOT NULL  COMMENT 'Instagram 미디어 ID(게시물 키). IG_TREND_ITEM.POST_ID와 조인',
  USERNAME                TEXT NOT NULL  COMMENT '인스타그램 계정명(@ 제외)',
  ACCOUNT_NAME            TEXT           COMMENT '프로필 표시 이름',
  ACCOUNT_FOLLOWERS       NUMBER         COMMENT '계정 팔로워 수(최신 프로필 기준)',
  PERMALINK               TEXT           COMMENT '게시물 링크',
  MEDIA_TYPE              TEXT           COMMENT 'IMAGE / VIDEO / CAROUSEL_ALBUM',
  MEDIA_PRODUCT_TYPE      TEXT           COMMENT 'FEED / REELS 등',
  PUBLISHED_AT_KST        TIMESTAMP_NTZ  COMMENT '게시 시각(KST)',
  PUBLISHED_DATE          DATE           COMMENT '게시일(KST)',
  ISO_YEAR                NUMBER         COMMENT '게시 주 ISO 연도(KST, 월요일 시작). MUSINSA_RANKING.ISO_YEAR와 조인',
  ISO_WEEK                NUMBER         COMMENT '게시 주 ISO 주차. MUSINSA_RANKING.ISO_WEEK와 조인',
  WEEK_START              DATE           COMMENT '게시 주 월요일(KST)',
  CAPTION                 TEXT           COMMENT '게시물 캡션 원문',
  LIKE_COUNT              NUMBER         COMMENT '좋아요 수(METRICS_OBSERVED_AT 시점 최신값)',
  COMMENTS_COUNT          NUMBER         COMMENT '댓글 수(최신값)',
  VIEW_COUNT              NUMBER         COMMENT '조회 수(영상만, 없으면 NULL)',
  ENGAGEMENT_TOTAL        NUMBER         COMMENT 'LIKE_COUNT + COMMENTS_COUNT. 반응 합계는 이 테이블에서 계산',
  ENGAGEMENT_RATE         FLOAT          COMMENT 'ENGAGEMENT_TOTAL / 수집 시 팔로워 수',
  FOLLOWERS_AT_COLLECTION NUMBER         COMMENT '반응 수치 수집 시 계정 팔로워 수',
  METRICS_OBSERVED_AT     TIMESTAMP_NTZ  COMMENT '반응 수치 관측 시각(KST). 원천에 없으면 NULL',
  METRICS_HISTORY         VARIANT        COMMENT '반응 수치 이력 [{observed_at, like_count, comments_count, view_count, followers}]. 추가 전용 로컬 관측에서 복원. 라운드 응답에 다시 나온 게시물만 재관측(주로 최근 게시물). 대시보드는 CSV 최초 관측, Snowflake 반응 컬럼은 최신 관측',
  ASSET_COUNT_TOTAL       NUMBER         COMMENT '캐러셀 전체 이미지 수(6번째 이후 포함)',
  ASSET_COUNT_LABELED     NUMBER         COMMENT '라벨 대상 이미지 수(캐러셀 제한 이전 게시물은 5 초과 가능)',
  ASSET_COUNT_SKIPPED     NUMBER         COMMENT '캐러셀 5장 제한으로 라벨하지 않은 이미지 수',
  ASSET_COUNT_FASHION     NUMBER         COMMENT '최종 판정 결과 아이템이 1개 이상인 이미지 수',
  COVER_MEDIA_URL         TEXT           COMMENT '대표(첫) 이미지 CloudFront URL(S3 보관 전이면 NULL)',
  ASSETS                  VARIANT        COMMENT '이미지 목록 [{asset_id, asset_index, media_type, base_status, detail_status, is_label_final, item_count, is_archived, s3_object_key, media_url, source_sha256, source_bytes, width, height, is_released}]',
  ITEM_CODES              VARIANT        COMMENT '게시물에 나온 집계용 아이템 코드 목록(최종 라벨, 중복 제거)',
  DESIGN_TYPES            VARIANT        COMMENT '게시물에 나온 트렌드 대상 디자인 타입 목록(중복 제거)',
  LABEL_STAGE             TEXT           COMMENT 'collected / labeling / final',
  IS_LABEL_FINAL          BOOLEAN        COMMENT '모든 이미지 라벨 확정. 분석은 TRUE만 사용',
  IS_RELEASED             BOOLEAN        COMMENT '현재 공개 대시보드 릴리스에 포함',
  SYNC_ID                 TEXT           COMMENT '마지막 반영 동기화 ID(YYYYMMDD_HHMMSS KST)',
  LOADED_AT               TIMESTAMP_NTZ  COMMENT 'Snowflake 적재 시각(KST)',
  PRIMARY KEY (POST_ID)
) COMMENT = '트렌드 대시보드 인스타그램 게시물(1행 = 게시물). 이미지·S3 위치는 ASSETS, 아이템은 IG_TREND_ITEM';

CREATE TABLE IF NOT EXISTS FNF.ORG_MLB_AX.IG_TREND_ITEM (
  ITEM_ID                 TEXT NOT NULL  COMMENT 'Detail instance_id 원문(asset_id:<접미>)',
  POST_ID                 TEXT NOT NULL  COMMENT '게시물 키 → IG_TREND_POST',
  ASSET_ID                TEXT NOT NULL  COMMENT '캐러셀 이미지 ID',
  ASSET_INDEX             NUMBER         COMMENT '캐러셀 내 순서(0부터)',
  USERNAME                TEXT NOT NULL  COMMENT '계정명',
  PUBLISHED_DATE          DATE           COMMENT '게시일(KST)',
  ISO_YEAR                NUMBER         COMMENT '게시 주 ISO 연도',
  ISO_WEEK                NUMBER         COMMENT '게시 주 ISO 주차',
  WEEK_START              DATE           COMMENT '게시 주 월요일(KST)',
  PERMALINK               TEXT           COMMENT '게시물 링크',
  MEDIA_URL               TEXT           COMMENT '이 이미지의 CloudFront URL(S3 보관 전이면 NULL)',
  PRESENTATION_CONTEXT    TEXT           COMMENT 'worn / carried / held. Apparel은 worn만',
  SUBJECT_REF             TEXT           COMMENT '착용 인물 참조(primary_subject 등)',
  REGION_HINT             TEXT           COMMENT '이미지 내 위치 힌트',
  PHYSICAL_ITEM_REF       TEXT           COMMENT '물리 아이템 참조. 신발 한 켤레는 두 행이 같은 디자인',
  ITEM_CODE               TEXT           COMMENT '집계용 아이템 코드(디자인 라우팅 반영). MUSINSA_*.ITEM_CODE와 같은 체계',
  ITEM_LABEL              TEXT           COMMENT '아이템 표시명(CT · Coat 등)',
  ITEM_GROUP              TEXT           COMMENT 'OUTER/INNER/BOTTOM/Headwear/Shoes/Bag/Acc_etc. MUSINSA_*.ITEM_GROUP과 같은 값',
  PARENT_KIND             TEXT           COMMENT 'Apparel / ACC',
  IS_CORE                 BOOLEAN        COMMENT '핵심 카테고리(Outer·Inner·Bottom·Shoes·Bag·Headwear)',
  BASE_ITEM_CODE          TEXT           COMMENT 'Base 판정 아이템 코드 원문(ITEM_CODE와 다를 수 있음)',
  BASE_ITEM_CONFIDENCE    FLOAT          COMMENT 'Base 판정 confidence(0~1)',
  DESIGN_TYPE             TEXT           COMMENT '디자인 타입(예: bomber_jacket). 비어 있으면 NULL',
  DESIGN_TYPE_LABEL       TEXT           COMMENT '디자인 타입 영문 라벨',
  DESIGN_FAMILY           TEXT           COMMENT '디자인 family(jacket, pants, shoe 등)',
  DESIGN_TYPE_KEY         TEXT           COMMENT '디자인 통제어 전체 키(design_type.<family>.<term>)',
  DESIGN_CONFIDENCE       FLOAT          COMMENT '디자인 confidence(0~1)',
  IS_DESIGN_TREND_ELIGIBLE BOOLEAN       COMMENT '트렌드 집계 대상 디자인(confidence ≥ 0.7, 제외 용어 아님)',
  IS_NOT_VISIBLE          BOOLEAN        COMMENT '가려져서 디자인을 비워 둔 아이템(NOT_VISIBLE: 노트)',
  COLOR                   TEXT           COMMENT '색상(color_family). 여러 개면 confidence 최고값, 전체는 ATTRIBUTES',
  MATERIAL                TEXT           COMMENT '보이는 소재(visible_material)',
  FIT                     TEXT           COMMENT '핏',
  SILHOUETTE              TEXT           COMMENT '실루엣',
  GARMENT_LENGTH          TEXT           COMMENT '기장',
  NECKLINE                TEXT           COMMENT '넥라인',
  COLLAR_TYPE             TEXT           COMMENT '칼라',
  SLEEVE_LENGTH           TEXT           COMMENT '소매 길이',
  PATTERN                 TEXT           COMMENT '패턴',
  TOE_SHAPE               TEXT           COMMENT '신발 앞코',
  HEEL_TYPE               TEXT           COMMENT '굽',
  BAG_CARRY_STYLE         TEXT           COMMENT '가방 착용 방식',
  ATTRIBUTES              VARIANT        COMMENT '전체 속성 {axis: [{term, term_key, confidence, is_trend_eligible}]}. 위 컬럼에 없는 축 포함',
  VISIBLE_EVIDENCE        VARIANT        COMMENT '시각 근거 문장 배열',
  SEPARATION_EVIDENCE     VARIANT        COMMENT '인접 아이템과 구분한 근거 배열',
  UNCERTAINTY_NOTES       VARIANT        COMMENT 'NOT_VISIBLE·DECIDING·BASE_FIX 등 노트 배열',
  IS_LABEL_FINAL          BOOLEAN        COMMENT '소속 이미지 라벨 확정. 분석은 TRUE만 사용',
  IS_RELEASED             BOOLEAN        COMMENT '소속 이미지가 공개 릴리스에 포함',
  ONTOLOGY_ID             TEXT           COMMENT '라벨에 쓰인 온톨로지 ID',
  ROUTE_SET_ID            TEXT           COMMENT 'ITEM_CODE 계산에 쓴 라우팅 규칙 ID',
  SYNC_ID                 TEXT           COMMENT '마지막 반영 동기화 ID',
  LOADED_AT               TIMESTAMP_NTZ  COMMENT 'Snowflake 적재 시각(KST)',
  PRIMARY KEY (ITEM_ID)
) COMMENT = '이미지 속 물리 아이템 1개 = 1행. 트렌드 수는 COUNT(DISTINCT POST_ID)로 센다(캐러셀 중복 제거). 반응 합계는 IG_TREND_POST에서';
```

속성 컬럼 규칙:

- 값은 축 접두어를 뗀 용어로 넣는다(`fit.wide` → `wide`). 전체 키는 `ATTRIBUTES`에 남긴다.
- 컬럼에는 confidence 0.65 이상인 값만 넣는다. 그보다 낮거나 없으면 NULL이다.
  낮은 값도 `ATTRIBUTES`에는 `is_trend_eligible = false`로 남긴다.

## 6. 활용 예

```sql
-- 주간 아이템 착용 게시물 수 (캐러셀 중복 제거)
SELECT ISO_YEAR, ISO_WEEK, ITEM_CODE, COUNT(DISTINCT POST_ID) AS POSTS, COUNT(DISTINCT USERNAME) AS ACCOUNTS
FROM FNF.ORG_MLB_AX.IG_TREND_ITEM
WHERE IS_LABEL_FINAL
GROUP BY 1,2,3;

-- 디자인 × 소재 트렌드
SELECT WEEK_START, DESIGN_TYPE, MATERIAL, COUNT(DISTINCT POST_ID) AS POSTS
FROM FNF.ORG_MLB_AX.IG_TREND_ITEM
WHERE IS_LABEL_FINAL AND IS_DESIGN_TREND_ELIGIBLE AND ITEM_GROUP = 'OUTER'
GROUP BY 1,2,3;

-- 무신사 TOP20 MLB 상품과 같은 주·아이템으로 비교
WITH ig AS (
  SELECT ISO_YEAR, ISO_WEEK, ITEM_CODE, COUNT(DISTINCT POST_ID) AS IG_POSTS
  FROM FNF.ORG_MLB_AX.IG_TREND_ITEM WHERE IS_LABEL_FINAL GROUP BY 1,2,3)
SELECT ig.*, COUNT(DISTINCT IFF(r.IS_MLB, r.GOODS_NO, NULL)) AS MLB_TOP20_GOODS
FROM ig LEFT JOIN FNF.ORG_MLB_AX.MUSINSA_RANKING r
  ON r.PERIOD_TYPE = 'weekly' AND r.ISO_YEAR = ig.ISO_YEAR AND r.ISO_WEEK = ig.ISO_WEEK
 AND r.ITEM_CODE = ig.ITEM_CODE AND r.ITEM_RANK IS NOT NULL
GROUP BY 1,2,3,4;

-- 반응 합계는 게시물 테이블에서 (아이템 테이블에서 SUM하면 중복됨)
SELECT p.WEEK_START, SUM(p.ENGAGEMENT_TOTAL)
FROM FNF.ORG_MLB_AX.IG_TREND_POST p
WHERE p.IS_LABEL_FINAL AND ARRAY_CONTAINS('JP'::VARIANT, p.ITEM_CODES)
GROUP BY 1;
```

## 7. 동기화 동작

명령은 새 스크립트 `scripts/sync_trend_snowflake.py`이고, 스키마 원본은 `scripts/trend_warehouse_schema.py`다.

```text
python -X utf8 scripts\sync_trend_snowflake.py --check        접속·권한(임시 테이블 생성) 확인만
python -X utf8 scripts\sync_trend_snowflake.py --create-only  CREATE TABLE IF NOT EXISTS + 빠진 컬럼 ADD + 변경된 컬럼 주석 반영
python -X utf8 scripts\sync_trend_snowflake.py --dry-run      로컬 행 생성 + 검증만, 업로드 없음
python -X utf8 scripts\sync_trend_snowflake.py --kind backfill|round|adhoc [--round YYYY-MM-DD]
```

마지막 줄에 JSON 한 줄(`status`, `sync_id`, 테이블별 upsert/delete/total 건수)을 출력하고, 같은 내용을
`outputs/snowflake_sync/<SYNC_ID>.json`에 저장한다. 접속 정보, 키 경로, 행 내용은 출력하지 않는다.
보고서의 `connected`는 접속 단계 진입 여부다. 초기값 false이며 connect 호출 직전에 true로 바꾸므로,
접속 자체가 실패해도 true다. false와 upsert/delete 0으로만 접속 전 중지를 증명한다(30 승인).

**접속**

- `C:\Users\AC1122\Desktop\FNF_DATA\.env`에서 `SNOWFLAKE_ACCOUNT`, `SNOWFLAKE_WAREHOUSE`,
  `SNOWFLAKE_SVC_USER`, `SNOWFLAKE_SVC_ROLE`, `SNOWFLAKE_SVC_P8_PATH`만 읽는다.
  키페어 JWT 방식이며 `Musinsa_rank/warehouse/sf_conn.py`와 같다.
- 이 파일에는 `SNOWFLAKE_SVC_*`가 두 번 정의되어 있다. `--check`에서 user/role 이름만 출력해 실제로 쓰이는 값을 확인한다.
- 비밀번호 방식은 쓰지 않는다.
- `QUERY_TAG = 'trend_dashboard_sync'`, `TIMEZONE = 'Asia/Seoul'`, 대상은 `FNF.ORG_MLB_AX`로 고정한다.
- 쓰기 권한이 없으면 STOP으로 보고한다. GRANT나 다른 계정 사용은 시도하지 않는다.

**읽기 일관성**

- 실행 전 `vlm_flow.py status`에 실행 중인 finish/commit이 없는지 확인한다.
- Base·Detail·overlay 및 추가 전용 관측 이력 파일의 sha256을 읽기 전과 후에 계산한다. 다르면 업로드하지 않고
  `WAIT_STORE_CHANGED`로 끝낸다(나중에 한 번 다시 실행).
- lock 파일을 만들거나 지우지 않는다.

**적재(한 트랜잭션)**

1. 두 테이블을 MERGE한다.
2. `METRICS_HISTORY`는 CSV 원관측과 추가 전용 로컬 관측 이력에서 게시물·관측 시각별로 중복 없이
   시간순 복원한다. known 게시물은 이전 원관측과 새 관측을 JSONL에만 추가하고 CSV는 갱신하지 않는다.
   대시보드는 CSV 최초 관측을 사용하며, Snowflake 반응 컬럼은 가장 최근 관측을 사용한다. 재백필로 이력 복구가 가능하다.
   재관측은 라운드 응답에 다시 나온 게시물(주로 최근 게시물)에 한정되며 추가 Meta 호출은 없다.
3. 이번 원천에 없는 `POST_ID` / `ITEM_ID`를 DELETE한다.
4. COMMIT한다. 실패하면 ROLLBACK하고 STOP한다.

**안전장치(하나라도 실패하면 업로드하지 않음)**

- 현재 Snowflake 건수보다 POST나 ITEM이 1% 넘게 줄면 STOP한다. 사용자가 확인한 경우에만 `--allow-shrink`.
- PK 중복이 없어야 한다.
- `ITEM_ID`는 Detail의 `instance_id` 원문을 보존한다. 시기별 접미 형식은 다를 수 있으므로
  `ASSET_ID + ':'`로 시작하는지와 전체에서 고유한지만 검사한다.
- 모든 `ITEM_CODE`가 `outfit_mid_categories.json`에 있고, 모든 디자인·속성 키가 온톨로지에 있어야 한다.
- `ASSET_COUNT_LABELED`는 `skipped_carousel_limit`가 아닌 실제 이미지 수이며,
  `ASSET_COUNT_TOTAL = ASSET_COUNT_LABELED + ASSET_COUNT_SKIPPED`여야 한다.
- `is_archived` 이미지는 전체 key가 `prefix + original_key_template`와 일치하고,
  `media_url = public_base_url + (전체 key에서 prefix를 뺀 상대 경로)`여야 한다.
- 어떤 값에도 로컬 경로, Meta CDN 도메인, 토큰 형태 문자열이 없어야 한다.
  Meta 토큰의 `EAA` 접두 패턴만 대소문자를 구분한다(소문자 hex sha256 해시 오탐 방지).
- `IS_RELEASED` 게시물·이미지·계정 수가 `release_report.json`과 같아야 한다.
- `IS_RELEASED` 이미지마다 (BASE_ITEM_CODE, ITEM_CODE, DESIGN_TYPE_KEY) 다중집합이 공개 JSON의
  `design_instances`와 같아야 한다.
- `ITEM_CODE`는 `update_trend_dashboard.py`의 `reporting_item_for_design_instance`를 import해서 계산한다(재구현 금지).
- 적재 후 Snowflake 건수가 업로드 건수와 같아야 한다.

## 8. 운영 편입

- 최초 1회: `--check` → `--create-only` → `--dry-run` → `--kind backfill`
- 이후: 최신화 라운드 릴리스(live verify 성공) 직후 `--kind round --round <라운드 날짜>`를 1회 실행한다.
  필요하면 언제든 `--kind adhoc`(멱등).
- Snowflake 실패는 공개 릴리스를 되돌리지 않는다. STOP으로 보고하고 원인을 고친 뒤 같은 명령을 다시 실행한다.
- 컬럼 추가는 `trend_warehouse_schema.py`에만 하고, `--create-only`가 `ALTER TABLE ADD COLUMN`으로 반영한다.
  컬럼 삭제·이름 변경, 테이블 추가는 사용자 승인 후에만 한다.
