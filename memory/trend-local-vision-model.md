---
name: trend-local-vision-model
description: "11/16 구상 — Codex VLM 판정을 자체 이미지 모델 \"미리 채우기\"로 줄이는 프로젝트, M5 맥북 64GB에서 진행 예정(미착수)"
metadata:
  node_type: memory
  type: project
  originSessionId: 57a70d46-d0b5-4520-848d-600027f752f0
  modified: 2026-11-16T02:41:12.684Z
---

2026-11-16 사용자와 논의. 아직 착수하지 않음(구상 단계).

- 질문: Codex가 이미지를 직접 보고 VLM 판정하는 방식을 LLM 없이 파이썬만으로 할 수 있나 → 규칙 코드로는 불가(이미지 이해 필요).
- 대안 ① VLM API 배치: 파이썬이 이미지를 API로 보내 JSON을 받고 기존 check·commit 재사용. LLM이고 비용 발생.
- 대안 ② 자체 모델: 판정이 끝난 데이터(공개 41,975자산, Snowflake ITEM 약 17만 행)로 이미지 임베딩 + 분류기 학습. LLM 없음.
- 추천(Claude): ②를 Codex 앞단 "미리 채우기"로 사용. 확신이 높고 check를 통과하면 자동 커밋, 낮으면 Codex가 본다. confidence floor·NOT_VISIBLE 규칙은 유지.
- 1단계는 오프라인 평가만: 홀드아웃으로 Base 아이템·핵심 디자인 타입·속성별 일치율과 자동 처리 가능 비율 측정. 운영 스토어·라운드는 건드리지 않음.
- 장비·순서(11/16 사용자 결정): 지금은 라운드 우선, 모델은 아직 만들지 않는다. 운영 PC(i7-13700·RAM 64GB·GTX 1660 SUPER 6GB)로도 1단계는 가능하지만,
  사용자는 **프로젝트 전체를 M5 맥북 64GB로 옮긴 뒤** 이 작업을 하기로 했다. 이전 방법은 미정.
- 이전 방법 논의(11/16): 사용자 제안은 공개 S3에 전체를 올렸다가 맥북으로 받은 뒤 삭제하는 것. 확인 결과 op-milkyway-pub-s3는 IsPublic=true이고 버전 관리가 Enabled라서 삭제해도 이전 버전이 남는다.
  data는 68GB(raw 43G, review 22G)이고 .env에 Meta 토큰이 있다. Claude는 OneDrive F&F(D:\OneDrive - F&F)나 외장 SSD를 권했다. S3를 쓰려면 비밀을 빼고 AES 암호화하고, 버전 삭제 권한을 먼저 확인해야 한다.
- 이미지는 이미 S3 durable URL에 있다. 공개 버킷 op-milkyway-pub-s3는 사이트 공개용이라, 코드·데이터를 여기에 올리면 공개된다. 주의.

**How to apply:** 착수 요청이 오면 맥북용 데이터 내보내기(라벨 + 이미지 URL)부터 정한다. 운영 PC의 라운드 흐름([[trend-refresh-round]])과 섞지 않는다.

**11/16 저장:** 구상 문서는 `docs/VISION_MODEL_PLAN.md`. 같은 날 Trend_dashboard 루트에 새 로컬 git 저장소를 만들었다(첫 커밋 9f2727f, 634파일, 원격·push 없음). 코드·문서만 담았고 data·outputs·pages_release(별도 저장소)·trend_dashboard.html·design_type_flats·docs/archive·.env는 .gitignore로 제외했다. S3 업로드와 GitHub push는 사용자가 "나중에"로 보류했다.
- **11/16 이전 방법 결정: OneDrive F&F**(D:\OneDrive - F&F). 라운드·릴리스가 끝난 뒤에 옮긴다. .env와 키는 OneDrive에 올리지 않고 따로 옮긴다. 맥북에서는 venv를 새로 만들고, AGENTS.md 등의 윈도우 경로를 고친다.
