---
name: trend-s3-hosting
description: 11/13 대시보드 공개를 GitHub Pages → S3+CloudFront 단독으로 전환 완료; 무효화 불필요(CachingDisabled); GitHub에 push 금지
metadata:
  node_type: memory
  type: project
  originSessionId: fcdb3fb9-0eea-433b-b488-f1b90bf2c51f
  modified: 2026-11-15T23:04:40.456Z
---

2026-11-13 사용자 결정·완료: 대시보드는 S3+CloudFront 단독 호스팅. 주소 https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site/index.html (폴더 주소는 403 → index.html 필수). site_test/ 는 11/13 삭제.

**Why:** S3 주소가 잘 뜨고 더 빠름. 11/9 Pages 배포 timeout 같은 문제도 회피.

**How to apply:**
- 릴리스: pages_release 로컬 commit(push 금지) → publish_s3_site_release.py → verify_s3_site_live_release.py(S3_LIVE_BYTES_PASS, refresh_<라운드>_s3_live.json) → Snowflake. 세부는 docs/VLM_FLOW.md Release 절.
- distribution E1FT8F7Y8T1U0G 캐시 정책 Managed-CachingDisabled라 무효화 불필요(SSO 프로필엔 CreateInvalidation 권한 없음, 필요 없음).
- GitHub 원격 main엔 S3 안내 커밋 89b7a93만 있음. local pages_release main에 pull/merge/reset 금지. Pages 끄기는 사용자 몫(공지 후).
- 첫 S3 라운드 11/13(d8e7211) 공개 후 Claude Chrome QA PASS. 기록: handoff/2026-11-13_s3-hosting, handoff/2026-11-13_round.
[[trend-refresh-round]] [[claude-role-prompts-for-codex]]
