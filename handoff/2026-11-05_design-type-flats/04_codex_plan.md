# 최종 표시 설정 및 전체 생성 후 Git 푸시 승인
- 작성: codex, 2026-11-05 KST
- 상태: IN_PROGRESS
- 이전 파일: 03_codex_plan.md

사용자가 진행 중 전체 410종 이미지 제작을 승인했고, 모든 가방은 가죽으로 변경하도록 지시했다. 봄버 재킷의 실제 카드 위치를 검토한 뒤 마지막으로 “85%로 하자 이걸로 확정할게 위치도 좋아. 이제 이미지 다 하고 마무리로 이 위치 85%로 해서 깃 푸쉬까지 하자”라고 명시했다.

- 확정: 제목 오른쪽 82×82px, 불투명도 0.85, 흰 배경을 카드에 자연스럽게 섞는 multiply 표시. 모든 생성 이미지에 같은 위치·농도를 적용한다.
- 신발: 한 짝 측면, 앞코 오른쪽. 가방 29종: 가죽 질감, 스티치·거싯·하드웨어가 보이는 도식화. 토트백·숄더백·백팩은 가죽 보정본으로 교체했다.
- 최초 20 + 추가 40 = 60종 생성 완료. 나머지 350종은 `assets/design_type_flats/generated/codex_full_20261105/plan.json` 순서로 진행 중이다. 완료 여부는 현재 manifest와 `inventory.json`을 읽어 확인하며, 이 문서의 숫자로 재생성하지 않는다.
- 검수 통과 원본은 `library/<family>/<slug>/flat.png` 및 `metadata.json`에 정리한다. 모든 생성·보정 원본은 `generated/`에 별도로 보존한다.
- 속도: 원본 전체를 HTML에 내장하던 시험 방식을 취소했다. 192px WebP(현재 최대 약 7KB), 내용 해시가 있는 이미지·작은 비동기 catalog JS, lazy loading·async decoding·low fetch priority를 사용한다. 전체 PNG를 초기 화면에 불러오지 않는다.
- 봄버 70% 예시는 `preview/bomber_jacket_opacity70.html`에 남아 있는 이전 비교본이다. 현재 운영 UI 확정 농도는 85%다.
- 서브에이전트 도구는 이 세션에 없어 사용자에게 설명했다. 이미지 생성과 UI 검증의 독립 작업을 병렬 도구 호출로 처리하고 있다.
- 정리용 단일 스크립트: `scripts/prepare_design_type_flat_library.py --adopt-reviewed`. 직접 본 이미지에만 실행한다.
- 전체 410종 완료 뒤 기존 공개 릴리스 절차를 따른다. 빌드 후 위 스크립트에 `--release-assets`를 추가하여 채택한 WebP와 현재 catalog JS만 `pages_release`에 복사한다. 이 옵션은 410종이 완성되지 않았으면 거부한다. 공개 Base/Detail 자료·잠금·수집 helper는 직접 수정하지 않는다.
- 이후 공개 검증, 실제 Git diff 확인, 커밋·푸시, live verify를 수행한다. 사용자가 이 마지막 푸시를 명시적으로 승인했으므로 같은 승인을 다시 요청하지 않는다.

아직 공개 커밋·푸시는 실행하지 않았다. 생성 제한이나 실제 STOP이 발생하면 만든 파일과 다음 정확한 타입을 남기고 보고한다.
