# 디자인타입 도식화 — 프로젝트 메모리

갱신: 2026-11-05. 검색어: 디자인타입 도식화, 디자인 타입 도식화, 패션 도식화, technical flats, design_type_flats.

## 사용자 확정 사항

- 온톨로지 디자인 타입 전체 410종 생성·개별 육안 검수 완료. 최초 20종 → 추가 40종 → 나머지 350종으로 확장했다.
- 내장 이미지 생성 도구를 사용한다. 외부 이미지 API 스크립트는 실행하지 않는다.
- 흰 배경의 정교한 흑백 패션 테크니컬 플랫. 의류·액세서리는 정면, 신발 43종은 한 짝 측면이며 앞코를 오른쪽으로 통일한다.
- 가방 29종은 모두 가죽 소재다. 토트백도 에코백 형태를 피하고 가죽 결·마감·스티치·거싯·하드웨어를 표현한다.
- 카드의 디자인 타입명 오른쪽, 82×82px, 불투명도 85%(opacity 0.85), multiply. 위치와 농도는 사용자가 검토 후 확정했다. 85%는 작업 진행률이 아니다.
- 구조·시점·여밈 오류가 있으면 개별 보정하고 다시 육안 검수한다. 코드로 그린 대체 이미지로 바꾸지 않는다.

## 로컬 파일

기준 폴더는 `assets/design_type_flats/`다.

| 경로 | 역할 |
|---|---|
| `index.html` | 410종 검색·분류별 미리보기. 이미지 클릭 시 최종 원본 |
| `library/<family>/<slug>/flat.png` | 해당 디자인 타입의 최종 채택 PNG |
| 같은 폴더의 `metadata.json` | 정확한 key, 생성 프롬프트·출처·검수 상태 |
| `approved.json` | 최종 채택본 410종의 매핑 |
| `inventory.json` | 전체 온톨로지 대비 ready/pending |
| `generated/` | 생성 계획·manifest 등 텍스트 이력. 중복·폐기 이미지 정리는 사용자 승인 |
| `contact_sheets/<family>.png` | 분류별 모아보기 |
| `web/<family>/<slug>-<hash>.webp` | 경량 표시용 파일 |
| `web/catalog-<hash>.js` | ontology key → 표시용 WebP 경로 |
| `s3/manifest.json` | S3 보관 상태, 버전, 객체 경로·SHA-256·바이트 수·복원 매핑 |
| `s3/README.md` | 보관본에 함께 저장하는 간단한 사용·복원 설명 |
| `s3/display.json` | 실제 대시보드의 S3/CloudFront 이미지 base와 검증된 catalog 주소 |
| `s3/current.json`, `s3/STORAGE.md` | S3 루트의 현재 경로 안내와 저장소 설명의 로컬 사본 |

`generated/`에 존재한다는 이유만으로 채택하지 않는다. 실제 확정본은 `approved.json`과 `library/`를 따른다. 사용자는 S3 전환을 마친 뒤 프로젝트 폐기·중복 이미지와 사용자 `.codex`의 이번 작업 이미지를 정리하도록 추가 지시했다. 로컬 채택 PNG·WebP, 기준 이미지, 최종 모아보기와 텍스트 이력은 유지한다. 다른 작업의 `.codex` 이미지는 삭제하지 않는다.

## 화면과 성능

원본 PNG는 대시보드 HTML에 내장하지 않는다. 192px WebP·비동기 catalog·lazy loading·async decoding·low fetch priority와 내용 해시 파일명을 사용한다. 410종 WebP 합계는 1,327,886바이트, 평균 3,239바이트, 최대 7,968바이트다. catalog는 42,401바이트다. 초기 데스크톱 검증에서 도식화 요청은 목록 1개와 이미지 8개였다.

정리 명령은 `scripts/prepare_design_type_flat_library.py --adopt-reviewed`다. 직접 본 검수 완료 생성본에만 사용한다. 정리된 폐기 파일을 manifest만 보고 다시 채택하지 않는다. 공개 빌드 뒤 `--release-assets`로 확인한다. 현재 S3 모드에서는 전체 보관본과 S3 catalog의 검증 상태·내용 해시가 맞아야 통과하며, Pages에 이미지를 중복 복사하지 않는다.

현재 표시 이미지는 S3를 원본으로 하는 CloudFront HTTPS 주소에서 읽는다. HTML·데이터는 GitHub Pages에 남고 도식화 catalog와 WebP만 S3/CloudFront에서 제공한다. 기존 82px·85%·lazy loading 계약은 유지하며 초기 화면에 원본 PNG 다운로드를 붙이지 않는다. S3 전환용 catalog는 공통 URL prefix를 한 번만 기록해 32,326바이트로 줄였다.

실제 이미지 base:

`https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/design_type_flats/releases/2026-11-05_3d5250a66161/`

실제 catalog:

`https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/design_type_flats/display/catalog-afd7f5f94e68.js`

예시: 봄버 재킷은 위 이미지 base 뒤의 `web/jacket/bomber_jacket-9e0cccdc4e35.webp`를 읽는다. URL을 타입명으로 추측하지 말고 검증된 catalog를 사용한다.

## S3 폴더와 복원 계약

- 버킷: `op-milkyway-pub-s3`.
- 전용 루트: `mlb_ax/trend_dashboard/design_type_flats/`.
- 버전 폴더: `releases/2026-11-05_3d5250a66161/`.
- 전체 URI: `s3://op-milkyway-pub-s3/mlb_ax/trend_dashboard/design_type_flats/releases/2026-11-05_3d5250a66161/`.
- S3 상태 `ARCHIVED_VERIFIED`: 원본 410개·WebP 410개 등 823객체, 650,019,406바이트. S3 checksum·크기·메타데이터·전체 재다운로드 검증 통과.
- 별도 `display/`의 catalog 1개도 S3와 CloudFront 전체 바이트 검증을 통과했다. 표시 상태는 `s3/display.json`의 `PUBLISHED_VERIFIED`를 확인한다.
- 정확한 검증 시각은 실제 manifest를 따른다. 문서만 보고 완료 업로드를 반복하지 않는다.

```text
design_type_flats/releases/<version>/
  library/<family>/<slug>/flat.png
  web/<family>/<slug>-<hash>.webp
  web/catalog-<hash>.js
  manifest.json
  README.md
```

완료 구성은 원본 PNG 410개 + WebP 410개 + 복원용 catalog 1개 + README 1개 + manifest 1개, 총 823객체다. 복원용 manifest에는 안전한 타입명·ontology key·경로·SHA-256·크기를 기록한다. 생성 프롬프트와 실패 초안의 정보는 로컬 텍스트 이력으로 유지하며 폐기 이미지 파일은 정리했다. 대시보드용 별도 catalog와 루트의 안내 파일 2개까지 포함하면 전용 S3 루트에 826객체, 650,054,037바이트다.

처음 S3 폴더를 찾았을 때는 [current.json](https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/design_type_flats/current.json)과 [저장소 설명](https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/design_type_flats/README.md)을 읽는다. 버전 안의 README는 보관 시점의 스냅샷이며, 그 뒤의 폐기본 정리 정책은 루트 설명과 이 문서를 따른다.

버전은 파일 내용과 표시 규격에 묶인다. 같은 버전의 객체를 덮어쓰지 않으며 S3 조건부 생성(`If-None-Match: *`)을 사용한다. 각 파일의 서버 SHA-256 checksum·크기·MIME·메타데이터를 확인하고 전체 GET 재다운로드 SHA-256과 대조한다. 마지막으로 manifest를 저장하고 버전 prefix의 객체 집합과 크기를 대조한다.

복원할 때는 manifest의 `archive_relative_path`를 `assets/design_type_flats/` 아래에 연결한다. 먼저 SHA-256과 바이트 수를 대조하고 정확한 ontology key로 연결한다. 변경본은 새 버전에 저장한다. 기존 `media/`의 인플루언서 원본, 생산 durable overlay·Base·Detail·수집 상태·잠금 파일은 이 작업으로 수정하지 않는다.

## 공개 배포 기록

- [공개 대시보드](https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site/index.html).
- 최초 전체 도식화 UI 커밋: `fb900b84c0bf950fc09898bbc1da8c0fe135e20e`, `pages_release/main` 푸시 완료.
- S3/CloudFront 전환 커밋: `de55811eb44c7128a93c17500e1cf2702fc2e212`, `pages_release/main` 푸시 완료. 중복 GitHub 표시 파일 411개를 제거하고 HTML은 검증된 S3 catalog를 읽는다.
- 410종 연결·85% 표시를 실제 공개 브라우저에서 확인했다. 공개 이미지 410개와 catalog 1개 전체 바이트 일치 검증 완료.
- 기존 live verifier `LIVE_BYTES_PASS`: `data/review/design_type_flats_20261105/live_verify.json`. 완료 검증을 재실행하거나 덮어쓰지 않는다.
- S3 전환 live verifier도 `LIVE_BYTES_PASS`: `data/review/design_type_flats_20261105/s3_display_live_verify.json`. 실제 공개 브라우저에서 S3 이미지 base·410종 catalog·192px 표시 원본·opacity 0.85·JS 오류 없음 확인.
- 공개 데이터 12개는 이전 배포와 동일하다. 도식화 UI 배포를 위해 진행 중인 라벨 정리 자료를 재빌드하지 않았다.
- 최초 생성·UI 적용 결과: [05_codex_report.md](../handoff/2026-11-05_design-type-flats/05_codex_report.md). 최신 S3·표시 전환·메모리·정리 결과: [06_codex_report.md](../handoff/2026-11-05_design-type-flats/06_codex_report.md).

## 사용자 승인 정리 결과

2026-11-05 S3 보관·표시 전환·공개 검증 뒤 1,387파일(이미지 1,386개와 이전 70% 미리보기 HTML 1개), 1,404,116,309바이트를 정리했다.

| 범위 | 정리 파일 수 |
|---|---:|
| 프로젝트 생성 작업본·중복·폐기 이미지 | 480 |
| 이번 작업 SHA가 일치하는 `.codex/generated_images` 사본 | 438 |
| 사용 중단된 코드 도식화 CAD 이미지 | 399 |
| 채택되지 않은 예전 WebP 변형 | 61 |
| 이전·중복 미리보기 파일 | 9 |

로컬 채택 PNG 410개와 WebP 410개, 기준 이미지, 분류별 최종 모아보기, 필요한 검수 화면과 텍스트 이력은 유지했다. 다른 작업의 `.codex` 이미지 18개는 보존했다. 삭제는 확인한 전용 경계 안의 개별 파일에만 수행했다.

채택 metadata의 활성 `source_path`는 보존된 `library/`를 가리킨다. 이전 작업본 위치는 `generated_source_path`에 이력으로 남긴다. `generated/`의 과거 이미지 경로가 없어도 이를 생산 데이터 손상이나 재생성 필요로 해석하지 않는다. 정리 명령은 없어진 작업본을 다시 채택하지 않고 현재 확정본을 유지한다.

이 도식화는 UI 설명 자산이다. 실제 콘텐츠 판정용 이미지나 착용 근거를 대신하지 않는다. 이 문서 갱신은 수집·판정 작업의 재개 지시가 아니다.
