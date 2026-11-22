# Fashion Ontology Engine — Design Type Standard

## 목적

이 문서는 `Fashion Ontology Engine`이 Instagram 이미지에서 보이는 패션 아이템을 이미지별·물리 아이템 인스턴스별로 판정하고, 주차별로 여러 인플루언서에게 반복 등장하는 디자인 신호를 계산하는 기준이다. 같은 정책은 프로젝트 스킬 `skills/fashion-ontology-engine/`으로 분리되어 다른 프로젝트에서도 재사용할 수 있다.

`Coat`, `Shoes`, `Bag`처럼 넓은 기본 분류는 기존 `outfit_mid_categories.json`을 유지한다. 새 온톨로지는 그 위에 `Balmacaan Coat`, `Trench Coat`, `Baguette Bag`, `Mary Jane`, `Barrel-leg Pants` 같은 디자인 타입과 실루엣·길이·구조·표면 속성을 추가한다.

## 기준 자료

- Fashionpedia: 46개 패션 범주와 294개 세부 속성을 제공하는 시각 패션 데이터셋이다. 이 프로젝트는 공식 검증 어노테이션의 범주·속성 메타데이터를 원문 그대로 보존하고, 이미지에 적용 가능한 후보군으로 재라우팅한다. <https://github.com/cvdfoundation/fashionpedia>
- Fashionpedia 논문: 인스턴스 세그멘테이션과 세부 속성을 함께 다루는 온톨로지 설계를 설명한다. <https://arxiv.org/abs/2004.12276>
- Getty Art & Architecture Thesaurus: 복식 용어를 상하위 개념과 동의어로 관리하는 참고 체계다. <https://www.getty.edu/research/tools/vocabularies/aat/>
- Costume Core: neckline, collar, sleeve, closure 등의 작은 통제어 목록을 사용해 기록 일관성을 높이는 접근을 참고했다. <https://online.vraweb.org/vrab/vol45/iss2/6/>
- FIT Fashion History Timeline Dictionary: 역사적 디자인명의 정의와 구분을 확인하는 보조 사전이다. <https://fashionhistory.fitnyc.edu/dictionary/>
- Google Product Taxonomy: 소매 상품 분류와 시각 디자인 속성은 서로 다른 문제라는 점을 확인하는 상거래 분류 참고 자료다. <https://support.google.com/merchants/answer/6324436>
- 로컬 `Brand_crawling` 프로젝트: MLB 아이템 코드, 신발 시각 분류, 소재·핏·실루엣 분리 원칙을 승계했다.

패션 업계 전체가 공유하는 단 하나의 공식 디자인명 표준은 없다. 따라서 이 프로젝트는 원천 용어를 보존하되, 실제 대시보드 계산에는 버전이 고정된 통제어와 명시적인 동의어를 사용한다.

## 모델링 원칙

### 1. 분류 단위

분류 단위는 게시물이나 사진 전체가 아니라 `visible_fashion_item_instance`다.

- 한 사진에 코트, 팬츠, 신발, 가방이 보이면 네 인스턴스로 기록한다.
- 여러 사람이 있으면 사람별 아이템을 별도 인스턴스로 기록한다.
- 한 물리 아이템에는 구조상 가장 구체적인 대표 `Design Type`을 최대 1개만 둔다. 서로 배타적인 후보를 여러 개 겹쳐 붙이지 않는다.
- 캐러셀에서 같은 착장이 반복되어도 원본 이미지 라벨은 유지한다.
- 트렌드 집계에서는 `게시물 × 신호`를 중복 제거하여 같은 캐러셀이 빈도를 부풀리지 않게 한다.
- 각 인스턴스는 `worn`, `carried`, `held`, `styled_flat_lay`, `product_display`, `background`, `unknown` 중 하나의 노출 맥락을 가진다.
- Apparel은 사람이 실제 입은 `worn` 인스턴스만 만들며, 손에 든 옷·주변에 놓인 옷·매장 진열·플랫레이·배경 의류는 판정하지 않는다.
- ACC는 비착용 맥락도 감사용 원본 라벨로 보존할 수 있지만 착장 교집합에는 `worn`, `carried`, `held`만 포함한다.

### 2. 디자인명과 속성의 분리

다음 축을 한 문자열에 섞지 않는다.

- `base_item_key`: CT, WP, DRESS SHOES처럼 기존 운영 분류
- `design_type`: Balmacaan Coat, Trench Coat, Mary Jane처럼 디자인명
- `silhouette`, `fit`, `garment_length`: 형태와 비율
- `neckline`, `collar_type`, `lapel_type`, `sleeve_type`, `opening_type`, `pocket_type`: 구조 디테일
- `visible_material`: 화면에서 보이는 재질감. 섬유 조성 추론 금지
- `pattern`, `finish`, `color_family`: 표면 특성
- 신발 전용 `toe_shape`, `heel_type`
- 가방 전용 `bag_carry_style`, `bag_structure`

예를 들어 국내 소매 표현인 `Half Coat`를 독립 디자인명으로 만들지 않는다. `design_type.coat.balmacaan_coat`와 `garment_length.upper_thigh`처럼 디자인과 길이를 분리한다.

### 3. 불확실성

- 보이지 않는 속성은 비워 둔다.
- 재질은 외관만 기록하며 울, 캐시미어 같은 섬유 조성을 추측하지 않는다.
- 캡션은 화면에 보이는 아이템을 구분하는 보조 근거일 뿐, 보이지 않는 아이템을 만들 수 없다.
- 디자인 타입을 확정할 근거가 약하면 `design_types`를 비우고 `uncertainty_notes`를 남긴다.
- 기존 기본 라벨은 힌트이며 정답 강제값이 아니다.

## 산출물

### 온톨로지

- 원천 확장: `data/taxonomy/fashion_design_extensions.json`
- 컴파일러: `scripts/build_fashion_design_ontology.py`
- 컴파일 결과: `data/taxonomy/fashion_design_ontology.json`

현재 컴파일 결과는 통제어 669개, 디자인 타입 399개, 기본 아이템 라우트 74개다. 각 기본 아이템 라우트는 해당 아이템에 적용 가능한 디자인명과 속성만 제공한다.

2026-08-28 직접 시각 검수 보정에서 실제 데이터로 드러난 공백도 반영했다.

- `SW · Swimwear`를 쇼츠 디자인에서 분리하고 Triangle Bikini, One-piece Swimsuit, Tankini, Rash Guard 등 10개 전용 디자인으로 라우팅
- Claw Clip, Barrette, Headband, Scrunchie 등 헤어 액세서리 8개를 `ETC ACC`에 추가
- Uncuffed Beanie, Beret, Headscarf와 Ankle Boot, Strappy Sandal을 추가
- Sheer Tights와 Opaque Tights를 추가하고, 대시보드상 Bottom인 `SW`에도 neckline·sleeve 축이 적용되도록 예외 라우팅

2026-09-01 category route 및 픽셀 QA에서 399개 디자인 타입을 패밀리별로 재검증했다.

- Puffer Coat와 Puffer Jacket은 `DJ`, Puffer Vest는 `DV`
- Quilted Liner Jacket은 `PD`
- Shearling Coat와 Teddy Bear Coat는 소재 주도 fleece route인 `FD`; Mac Coat와 Raincoat는 `CT`
- Windbreaker, Shell Jacket, Anorak은 `WJ`; Parka, Field Parka, Fishtail Parka는 `JP`
- Crop Jacket, Safari Jacket, Classic Military Jacket, Bolero, Pea Jacket은 `JP`; `JK`는 blazer 계열 포멀·테일러드 재킷으로 제한
- Hoodie는 풀오버·하프집업만 `HD`; 전면 풀집업 후드는 `Hood Zip-up`으로 분리해 `TR`
- Muscle Tee는 `TO`; Cold-shoulder Top과 Peplum Top은 `TS`; `Crop Top`은 디자인 타입에서 제외
- Biker Shorts는 `LG`; Boxer Shorts와 Bloomers는 `SM`; Skort는 skirt overlay가 보이는 경우에만 판정
- `SUN CAP`은 Visor만, Wide-brim Sun Hat은 `HAT`, Newsboy Cap은 `ETC CAP`, Sneakerina는 `SNEAKERS`
- `BOSTON BAG`은 Duffle Bag만 허용하고, Backpack과 Sling Bag은 스트랩·몸체 구조 근거를 필수화
- 신발의 platform/wedge 속성은 종류별 기본 route보다 `CHUNKY`를 우선

### 인스턴스 라벨 저장소

`data/processed/instagram_asset_design_labels.json`

핵심 구조:

```json
{
  "asset_id": "181234...",
  "design_status": "reviewed",
  "instances": [
    {
      "instance_id": "181234...:01",
      "subject_ref": "primary_subject",
      "region_hint": "center upper body",
      "presentation_context": "worn",
      "base_item_key": "CT",
      "base_item_confidence": 0.95,
      "design_types": [
        {
          "term_key": "design_type.coat.balmacaan_coat",
          "role": "primary",
          "confidence": 0.86
        }
      ],
      "attributes": {
        "silhouette": [
          {"term_key": "silhouette.loose_fit", "confidence": 0.82}
        ],
        "garment_length": [
          {"term_key": "garment_length.knee_length", "confidence": 0.78}
        ]
      },
      "visible_evidence": ["raglan sleeve", "short collar"],
      "uncertainty_notes": []
    }
  ]
}
```

상태는 다음 네 개만 사용한다.

- `pending_design_vlm`: 아직 세부 디자인 검수 전
- `needs_review`: 이미지가 가려졌거나 후보가 충돌해 재검수 필요
- `reviewed`: 한 개 이상의 보이는 아이템 인스턴스 검수 완료
- `not_applicable_no_fashion`: 검수했으나 라벨 대상인 착용 Apparel 또는 판정 가능한 ACC가 없음

### 주간 중첩 신호

`data/processed/fashion_design_signals.json`

세 수준을 별도로 계산한다.

- `design_type_signals`: Balmacaan Coat 같은 정확한 디자인명
- `structural_detail_signals`: 디자인명 + 실루엣·길이·구조 디테일
- `surface_detail_signals`: 디자인명 + 재질감·패턴·마감·색상

각 신호는 다음을 포함한다.

- 고유 인플루언서 지지 수
- 고유 게시물 지지 수
- 해당 주의 검수 완료 인플루언서 대비 커버리지
- 해당 주의 검수 완료 게시물 대비 출현율
- 평균 VLM 신뢰도
- 근거 게시물·자산·인스턴스
- 인게이지먼트 중앙값은 문맥으로만 표시하며 순위 점수에는 넣지 않는다.

순위 점수는 현재 다음과 같다.

```text
0.65 × creator_coverage
+ 0.25 × post_prevalence
+ 0.10 × average_confidence
```

교집합의 핵심은 좋아요가 아니라 서로 다른 인플루언서가 같은 디자인을 착용했는지이므로, creator coverage에 가장 큰 가중치를 둔다.

## 실행 절차

기본 라벨과 동기화:

```powershell
python scripts/fashion_design_pipeline.py sync
```

기존 로컬 캐시에서 카테고리·계정 순환 방식으로 검수 배치 생성:

```powershell
python scripts/fashion_design_pipeline.py prepare --count 28
```

Codex가 원본 이미지를 직접 확인하여 `decisions.template.json`을 채운 뒤 병합:

```powershell
python scripts/fashion_design_pipeline.py merge <completed-decisions.json>
```

전체 구조와 주간 신호 검증:

```powershell
python scripts/fashion_design_pipeline.py validate
```

## 품질 기준

- 온톨로지에 없는 term key는 병합 거부
- 선택한 기본 아이템에 라우팅되지 않은 term key는 병합 거부
- 한 인스턴스의 복수 Design Type은 병합 거부
- 제외된 `Crop Top` 디자인 타입은 라벨·신호 유입 거부
- single-cardinality 축의 복수값은 병합 거부
- 이미지별 인스턴스 ID 중복은 병합 거부
- 완료 라벨 덮어쓰기는 명시적인 `--allow-overwrite` 없이는 거부
- `worn`이 아닌 Apparel 인스턴스는 병합 거부
- 하나의 게시물이 동일 신호에 두 번 이상 기여하지 못함
- 디자인 신뢰도 0.70 미만과 속성 신뢰도 0.65 미만은 트렌드 계산에서 제외

## 향후 확장

온톨로지 버전 1의 목적은 모든 역사적 복식 명칭을 수집하는 것이 아니라, 현재 Instagram 착장에서 시각적으로 안정적으로 구분할 수 있는 통제어를 만드는 것이다. 실제 검수에서 자주 발생하는 `unknown` 군집은 근거 이미지와 함께 QA한 뒤 새 버전에 추가한다. 용어를 먼저 무한히 늘리는 것보다 반복 오분류를 줄이는 방향으로 확장한다.

## 대시보드 표시와 자동 QA

대시보드의 `패션 디자인 교집합` 영역은 현재 기간·주차·크리에이터·포맷·카테고리 필터에 맞춰 다음 세 수준을 다시 집계한다.

- `Design type`: Overcoat, Cuffed Beanie, Sneakerina처럼 아이템 디자인명 자체
- `Structure`: 디자인명과 실루엣·길이·네크라인·소매·여밈·포켓 등의 조합
- `Surface`: 디자인명과 소재 외관·패턴·가공·색상 조합

교집합 카드는 크리에이터 수, 게시물 수, 평균 VLM 신뢰도와 원문 근거를 표시한다. 비착용 Apparel은 저장 단계에서 제외되며 ACC의 상품 진열·플랫레이·배경 인스턴스는 착장 교집합에서 제외된다. 콘텐츠 카드는 계정·날짜·좋아요·댓글·원문만 간결하게 표시하고, 이미지를 누른 큰 보기에서 자산별 기본 카테고리와 상세 디자인 VLM 값을 확인한다.

전체 산출물과 대시보드 연결 상태는 다음 읽기 전용 검사로 확인한다.

```powershell
python scripts/verify_fashion_design_outputs.py
```

이 검사는 온톨로지 라우팅, 인스턴스 ID, 신뢰도, 캐러셀 게시물 중복 제거, 제외 노출 맥락 유입 여부, 신호 근거 참조, 대시보드 메타데이터와 신호 파일 동기화를 함께 검증한다.

엔진 계약과 재사용 방법은 [Fashion Ontology Engine](FASHION_VLM_ENGINE.md), 전체 시스템 흐름과 최신 운영 상태는 [시스템 아키텍처](ARCHITECTURE.md)와 [재부팅 인계 메모](REBOOT_HANDOFF.md)를 함께 참고한다.
