---
name: trend-snowflake-warehouse
description: "2026-11-04 Trend Dashboard 데이터를 FNF.ORG_MLB_AX에 IG_TREND_POST·IG_TREND_ITEM 2개 테이블로 적재하는 설계(사용자: 테이블 많으면 활용 불편); 설계 원본 docs/SNOWFLAKE_WAREHOUSE.md, 구현은 Codex"
metadata:
  node_type: memory
  type: project
  originSessionId: 6c357cac-9caa-4063-8d5d-ad0bf542a457
  modified: 2026-11-04T10:15:13.317Z
---

2026-11-04: 사용자 요청으로 로컬 전체 데이터(미확정 포함, 상태 플래그로 구분) 백필 + 라운드 릴리스 후 전체 상태 동기화 설계. 설계 원본은 `docs/SNOWFLAKE_WAREHOUSE.md`. 구현(scripts/sync_trend_snowflake.py, scripts/trend_warehouse_schema.py)은 Codex에 프롬프트로 지시([[claude-role-prompts-for-codex]]).

- 접속: `FNF_DATA\.env`의 SNOWFLAKE_SVC_* 키페어(값은 절대 출력 금지). SVC_* 키가 두 번 정의돼 있음. Musinsa_rank/warehouse/sf_conn.py 방식 재사용.
- ITEM_CODE/ITEM_GROUP 값이 MUSINSA_PRODUCT/RANKING과 같은 체계 → ISO_YEAR·ISO_WEEK·ITEM_CODE로 조인.

**Why:** 다른 대시보드·판매 데이터와 SQL 조인 활용. 로컬 store가 원본, Snowflake는 하류.
**How to apply:** 상태 확인은 SYNC_LOG와 Codex 보고로. 설계 변경은 문서 먼저 수정.

- 11/17 확인: sync_trend_snowflake.py는 적재 행을 공개본(pages_release/data)의 인스턴스 구성과 대조한다(release_instance_multiset). 그래서 판정이 바뀌면 공개 재배포를 먼저 해야 Snowflake에 넣을 수 있다. 근거 문구만 바뀐 경우는 공개본에 근거 필드가 없어 재배포 없이 된다.
