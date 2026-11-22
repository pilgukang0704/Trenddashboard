# Fashion Ontology Engine

`Fashion Ontology Engine`은 이미지에서 물리 아이템 인스턴스를 분리하고, 구조 기반 `Design Type`과 독립 속성을 선택한 뒤, 기간별 교집합 집계에 사용할 대표 아이템 코드를 결정하는 모델 독립형 분류 엔진이다. 엔진 ID는 `fashion_ontology_engine_v1`이다. 기존 파일명 `fashion_vlm_engine.py/json`은 호출 호환을 위해 유지하며, 그 VLM 계약은 온톨로지 엔진의 시각 판정 계층이다.

엔진 자체는 Meta API나 외부 VLM API를 호출하지 않는다. 픽셀 판정기와 무관하게 동일한 용어·라우팅·증거·검증 규칙을 강제한다.

## 엔진 계층

1. canonical term과 시각 정의
2. Design Type과 reporting item route
3. 한 아이템당 대표 Design Type 1개 및 축 분리 정책
4. 실제 착용 중심 인스턴스·증거 규칙
5. 기존 데이터용 픽셀 검수 오버라이드와 dry-run/apply 마이그레이션
6. 신호·대시보드까지 이어지는 구조 및 회귀 검증

## 핵심 연결

각 `design_type`에는 정확히 하나의 `reporting_item_key`가 있다. 이 값이 사이드바의 item/subcategory 선택과 기간별 디자인 순위를 연결한다.

- `design_type.top_shirt.camisole` → `TO` (Inner)
- `design_type.shoe.flip_flop` → `SUMMER SHOES` (Shoes)
- `design_type.coat.puffer_coat`, `design_type.jacket.puffer_jacket` → `DJ` (Outer)
- `design_type.jacket.quilted_liner_jacket` → `PD` (Outer)
- `design_type.coat.shearling_coat`, `teddy_bear_coat` → `FD` (Outer)
- `design_type.coat.mac_coat`, `raincoat` → `CT` (Outer)
- `design_type.jacket.parka`, `field_parka`, `fishtail_parka` → `JP` (Outer)
- `design_type.jacket.hood_zip_up` → `TR`; 풀오버·하프집업 `hoodie` → `HD`

과거 라벨의 `base_item_key`는 감사 이력으로 그대로 보존한다. 대시보드 필터와 트렌드 집계는 온톨로지에서 계산한 `reporting_item_key`를 사용한다. 소재 속성에 따라 코드가 달라지는 denim 계열과 platform/wedge 신발의 `CHUNKY` 경로는 조건부 route를 적용한다.

한 물리 아이템에는 대표 Design Type을 최대 1개만 둔다. Apparel 판정은 사람이 실제 입은 `worn` 인스턴스만 허용한다. 손에 든 옷, 어깨·허리에 묶은 옷, 주변에 놓인 옷, 플랫레이·제품 진열·배경 의류는 신규 판정 단계에서 거부한다. ACC는 별도 예외로 원본 판정을 보존할 수 있지만, 주간 착장 신호에는 `worn`, `carried`, `held`만 들어간다.

## 소스와 생성물

- `data/taxonomy/fashion_design_item_routes.json`: 디자인명 → 대표 item/subcategory 규칙
- `data/taxonomy/fashion_design_visual_definitions.json`: 시각 판별용 디자인 정의 보강
- `data/taxonomy/fashion_design_extensions.json`: 확장 용어와 제외·축 이동 정책
- `data/taxonomy/fashion_ontology_manual_overrides_v3.json`: 픽셀 검수 기반 기존 라벨 예외
- `data/taxonomy/fashion_design_ontology.json`: 빌드된 온톨로지
- `data/taxonomy/fashion_vlm_engine.json`: 컴파일된 시각 판정 계약
- `data/processed/instagram_asset_design_labels.json`: 이미지별 원본 판정과 시각적 근거
- `data/processed/fashion_design_signals.json`: 주차별 디자인 교집합과 canonical item 경로
- `skills/fashion-ontology-engine/`: 다른 프로젝트에서도 쓸 수 있는 프로젝트 소유 스킬
- `C:\Users\AC1122\.codex\skills\fashion-ontology-engine`: Codex 전역 설치본

## 실행

프로젝트 Python 환경에서 다음 순서로 실행한다.

```powershell
python scripts/build_fashion_design_ontology.py
python scripts/fashion_vlm_engine.py build
python scripts/fashion_vlm_engine.py audit
python scripts/audit_design_policy.py
python scripts/migrate_fashion_ontology_v3.py
python scripts/fashion_design_pipeline.py signals
python update_trend_dashboard.py --dashboard-only
python scripts/verify_fashion_design_outputs.py
```

특정 item/subcategory에 허용된 디자인 후보와 설명은 다음처럼 조회한다.

```powershell
python scripts/fashion_vlm_engine.py context TO --axis design_type
python scripts/fashion_vlm_engine.py context "SUMMER SHOES" --axis design_type
```

새 판정 파일은 병합 전에 별도로 검증한다.

```powershell
python scripts/fashion_vlm_engine.py validate path/to/decisions.compact.json
```

마이그레이션은 기본적으로 dry-run이며 `--apply`를 명시했을 때만 비덮어쓰기 백업을 만든 뒤 저장한다. 검증기는 정의가 없는 디자인명, 대표 아이템 경로가 없는 디자인명, 한 인스턴스의 복수 Design Type, 근거 문장이 없는 판정, 비착용 Apparel, 제외된 `Crop Top`, canonical item 경로 충돌을 거부한다. `scripts/audit_design_policy.py`는 399개 디자인 타입의 패밀리별 route와 핵심 term route, 조건부 route를 함께 회귀 검사한다.

다른 프로젝트로 옮길 때는 `skills/fashion-ontology-engine/SKILL.md`를 시작점으로 읽고, 코드북이 다르면 구조 판정은 유지한 채 reporting code만 교체한다. portable bundle 검증은 다음과 같다.

```powershell
python skills/fashion-ontology-engine/scripts/validate_ontology_bundle.py --ontology <ontology.json> --store <instance-label-store.json>
```

전체 데이터 흐름과 재개 절차는 [시스템 아키텍처](ARCHITECTURE.md)와 [재부팅 인계 메모](REBOOT_HANDOFF.md)에 정리되어 있다.
