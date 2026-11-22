# 디자인타입 도식화 S3 저장·실제 표시 전환·메모리 갱신·폐기본 정리 완료
- 작성: codex, 2026-11-05 KST
- 상태: DONE
- 이전 파일: 05_codex_report.md

사용자가 추가 요청한 S3 별도 폴더 보관, 대시보드의 S3 이미지 사용, 메모리·아키텍처 갱신과 프로젝트·사용자 `.codex`의 불필요한 이미지 정리를 완료했다. 원본과 공개 표시 전환을 검증한 뒤 정리했다.

[공개 대시보드](https://pilgukang0704.github.io/Trenddashboard/index.html)

## S3 저장 경로

전용 루트:

`s3://op-milkyway-pub-s3/mlb_ax/trend_dashboard/design_type_flats/`

보관 버전:

`s3://op-milkyway-pub-s3/mlb_ax/trend_dashboard/design_type_flats/releases/2026-11-05_3d5250a66161/`

```text
design_type_flats/
  current.json
  README.md
  releases/2026-11-05_3d5250a66161/
    library/<family>/<slug>/flat.png
    web/<family>/<slug>-<hash>.webp
    web/catalog-5887f16f892b.js
    manifest.json
    README.md
  display/catalog-afd7f5f94e68.js
```

- 보관본: 최종 PNG 410개 + WebP 410개 + 복원용 catalog·manifest·README, 총 823객체·650,019,406바이트.
- 실제 표시 catalog와 루트 경로 안내 2개까지 포함하면 총 826객체·650,054,037바이트.
- 모든 객체의 S3 SHA-256 checksum·크기·메타데이터와 전체 GET 재다운로드 일치를 확인했다. 객체 목록과 크기도 대조했다.
- 조건부 생성으로 기존 객체를 덮어쓰지 않았다. 내용이 바뀌면 새 버전을 사용한다.
- [현재 경로 안내](https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/design_type_flats/current.json), [저장소 설명](https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/design_type_flats/README.md).
- 정확한 key·라벨·SHA·바이트·복원 연결은 `assets/design_type_flats/s3/manifest.json`이다. 생성 프롬프트·폐기 초안은 S3 공개 metadata에 포함하지 않았다.

## 대시보드에서 실제 불러오는 주소

브라우저는 S3를 원본으로 하는 CloudFront HTTPS 주소를 사용한다.

- catalog: `https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/design_type_flats/display/catalog-afd7f5f94e68.js`
- 이미지 base: `https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/design_type_flats/releases/2026-11-05_3d5250a66161/`
- 봄버 예시: 위 base의 `web/jacket/bomber_jacket-9e0cccdc4e35.webp`.
- 정확한 활성 연결: `assets/design_type_flats/s3/display.json` (`PUBLISHED_VERIFIED`).

HTML·데이터는 Pages에 두고 도식화 catalog와 이미지 요청을 S3/CloudFront로 전환했다. 더 이상 참조하지 않는 GitHub 표시 파일 411개도 제거했다. 제목 오른쪽 82×82px·불투명도 85%·multiply·lazy loading은 유지했다. 공통 URL prefix를 한 번만 기록해 catalog를 32,326바이트로 줄였다. 큰 PNG 원본을 화면에 추가 다운로드하지 않는다.

기존 정리 도구 `scripts/prepare_design_type_flat_library.py`에 검증된 S3 모드를 반영했다. `--release-assets`는 전체 보관본과 표시 catalog의 검증 상태·해시를 확인하며, S3 모드에서는 이미지를 Pages에 중복 복사하지 않는다. 삭제된 폐기 작업본은 다시 채택하지 않는다.

## 로컬·사용자 .codex 정리

합계 **1,387파일·1,404,116,309바이트(약 1.4GB)**를 정리했다. 이 중 이미지는 1,386개, 나머지 1개는 이전 70% 미리보기 HTML이다.

| 범위 | 파일 수 | 바이트 |
|---|---:|---:|
| 프로젝트 생성 작업본·중복·폐기 이미지 | 480 | 712,149,112 |
| 사용자 `.codex/generated_images`의 이번 작업 사본 | 438 | 689,771,386 |
| 사용 중단된 코드 도식화 CAD 이미지 | 399 | 319,490 |
| 채택되지 않은 옛 WebP 변형 | 61 | 370,300 |
| 이전·중복 미리보기 | 9 | 1,506,021 |

삭제 경계의 절대 경로와 파일 SHA를 확인하고 개별 파일만 삭제했다. `.codex`에서는 프로젝트 생성 이력·이미지 SHA와 일치한 파일만 지웠고, 다른 작업 이미지 18개를 보존했다. 활성 HTML에 옛 CAD 참조가 없는 것도 확인했다.

로컬 최종 PNG 410개·WebP 410개, 사용자 기준 이미지, 최종 분류별 모아보기, 필요한 검수 화면과 텍스트 manifest·생성 프롬프트는 유지했다. 채택본의 활성 `source_path`를 보존된 `library/`로 전환하고, 이전 위치는 `generated_source_path` 이력으로 남겼다. 과거 생성 manifest의 이미지 경로가 없는 것은 승인된 정리 결과다.

정리 뒤 `--adopt-reviewed --release-assets`를 다시 실행하여 410/410 유지와 S3 catalog 일치를 확인했다. 검색 갤러리와 최종 원본 링크도 정상이다. 이 검증으로 폐기본 부재가 다음 패키징을 깨뜨리지 않는 것을 확인했다.

## 메모리·아키텍처

- `docs/DESIGN_TYPE_FLATS.md`: “디자인타입 도식화” 전용 장기 메모리. 확정 스타일·S3 경로·표시 계약·복원·정리 정책과 결과.
- `docs/ARCHITECTURE.md`: 도식화 자산 계층, 별도 S3 prefix, CloudFront 표시 흐름과 S3 모드 패키징.
- `docs/REBOOT_HANDOFF.md`: 별도 도식화 작업의 완료·현재 UI 커밋·검증·정리 포인터. 진행 중인 B 작업 포인터는 보존했다.
- `assets/design_type_flats/README.md`: 현재 폴더와 S3·정리 설명.
- 사용자 `.codex/memories/MEMORY.md`, `memory_summary.md`, `trend_dashboard_design_type_flats.md`: 도식화 검색 항목과 정식 프로젝트 문서 참조.

아래 라벨 작업을 이 메모리 갱신으로 재개하지 않았다. 생산 라벨·수집 상태·잠금·durable overlay를 수정하지 않았고, 공개 데이터 12개를 보존했다.

## Git과 검증

- 커밋: [`de55811eb44c7128a93c17500e1cf2702fc2e212`](https://github.com/pilgukang0704/Trenddashboard/commit/de55811eb44c7128a93c17500e1cf2702fc2e212).
- 메시지: `Serve design type flats from S3 via CloudFront`.
- `pages_release/main` push 완료, 원격 main 일치, 작업 사본 clean.
- [Pages 배포](https://github.com/pilgukang0704/Trenddashboard/actions/runs/42034993851): success. GitHub 연결 도구로 원격 커밋도 별도 확인했다.
- 로컬 HTML·공개 릴리스 validator PASS. 공개 50계정·3,850게시물·39,270자산 유지.
- CloudFront WebP 410/410과 표시 catalog 전체 바이트 일치.
- 데스크톱·모바일 브라우저에서 82px·85%·S3 이미지 URL·192px 표시 원본 확인, 로컬 도식화 요청 0, JavaScript 오류 0.
- 실제 공개 브라우저에서도 catalog 410종과 S3 이미지 경로·85% 표시 확인.
- 기존 live verifier: **LIVE_BYTES_PASS**, 공개 HTML·보고서·데이터 파일 12개 검증 완료. 결과 `data/review/design_type_flats_20261105/s3_display_live_verify.json`. 완료 검증을 재실행하거나 덮어쓰지 않는다.
- 최종 검수 화면: `assets/design_type_flats/preview/s3_live_bomber_jacket_opacity85.png`.

추가 승인 요청이나 남은 작업은 없다.
