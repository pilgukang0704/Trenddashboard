# 디자인 타입별 도식화 이미지 생성 (Codex 이미지 생성 사용)
- 작성: claude, 2026-11-05 KST (사용자 요청)
- 상태: IN_PROGRESS
- 이전 파일: 없음 (새 주제)

## 목적

대시보드 디자인 타입 카드(예: "03 Chanel Jacket")의 이름 오른쪽 빈칸에 넣을 **도식화(테크니컬 플랫) 이미지**를 디자인 타입마다 1장씩 만든다.
기준 이미지는 `assets/design_type_flats/reference/chanel_jacket__chatgpt_browser.png`다. 사용자가 ChatGPT 브라우저에서 만든 것이다.

- 생성은 **Codex의 자체 이미지 생성 기능**으로 한다.
- OpenAI 이미지 API(`scripts/generate_design_type_flats.py`, `.env`의 키)는 **쓰지 않는다**. API 비용을 쓰지 않으려는 사용자 결정이다.
- 이번 단계는 이미지 생성과 정리까지다. 대시보드 적용과 공개 릴리스는 사용자 검수 뒤 별도로 지시한다.

## 다른 작업과의 관계

- `handoff/2026-11-04_round-and-cleanup/`의 B 정리가 진행 중이다. **그 작업과 섞지 않는다.**
  - 가능하면 별도 Codex 세션에서 한다. 같은 세션이라면 B를 안전한 지점에서 멈춘 뒤에 한다.
- 이 작업은 `assets/design_type_flats/` 아래 파일만 만든다.
  - 생산 store, state, lock, manifest, `vlm_flow.py`, `pages_release/`는 건드리지 않는다. Meta와 S3도 쓰지 않는다.
- 이 작업에 한해 `assets/design_type_flats/` 안의 이미지·manifest·contact sheet 작성은 허용한다. AGENTS.md의 "판정 JSON만 수정" 규칙의 예외다.

## Claude가 API로 시험한 결과 (참고)

| 시험 | 결과 |
|---|---|
| 사용자 문장 그대로 `chanel jacket 의 도식화 형태의 이미지 생성해줘` + chatgpt-image-latest | 회색 배경, 만화풍 (부적합, 파일 삭제) |
| 같은 문장 + gpt-image-2 | 앞·뒤·디테일 시트, **CC 로고** 포함 (부적합): `generated/test_plainprompt_gpt-image-2/` |
| 문장 + `정면 1개만, 흰 배경, 글자와 로고 없이.` + chatgpt-image-latest | 흰 배경이지만 만화풍: `generated/test_suffix_chatgpt-image-latest/` |
| 같은 문장 + gpt-image-2 | **기준 이미지와 가장 비슷**: `generated/test_suffix_gpt-image-2/` |
| 시범 20장 (gpt-image-2, 위 문장) | 17장 양호, 3장 부적합: `generated/pilot_20261105/`, 한눈에 보기 `_contact_sheet.png` |

시범에서 확인한 점:
- 옷 17장은 가는 선, 흰 배경, 정면으로 잘 나왔다.
- 선글라스, 목걸이, 허리 벨트는 선 대신 색을 칠한 실물처럼 나왔다. 허리 벨트는 운동용 복대 모양이었다.
- 트렌치코트와 토트백은 베이지색이 살짝 칠해졌다.
- 그래서 문장에 **"흑백 선화로"**를 더한다(아래).

## 프롬프트 (모든 이미지 동일)

```text
{라벨} 의 도식화 형태의 이미지 생성해줘. 흑백 선화로, 정면 1개만, 흰 배경, 글자와 로고 없이.
```

- `{라벨}`은 온톨로지 `data/taxonomy/fashion_design_ontology.json`에서 `axis == "design_type"`인 term의 `label`을 그대로 쓴다. 예: `chanel jacket`, `Ballet Flat`.
- 앞부분은 사용자가 브라우저에서 쓴 문장이고, 뒷부분은 대시보드 카드용 최소 조건이다. 사용자가 원하므로 이 문장을 바꾸지 않는다.
- 라벨만으로 모양이 모호한 타입은 다시 만들 때만 그 term의 `definition` 핵심 구조를 한 구절 덧붙일 수 있다. 덧붙인 문장은 manifest의 `prompt`에 그대로 남긴다.
- 브랜드 로고나 이름은 그리지 않는다(CC 로고 등). 로고가 들어간 이미지는 부적합으로 처리한다.

## 대상

- 온톨로지 design_type term은 410개다. 실제 데이터에 나온 것은 394개다.
- 순서:
  1. **시범 비교 5장**: 선글라스, 목걸이, 허리 벨트, 트렌치코트, 토트백
     - key: `design_type.eyewear.rectangular_sunglasses`, `design_type.jewellery.pendant_necklace`, `design_type.scarf_belt.waist_belt`, `design_type.coat.trench_coat`, `design_type.bag.tote_bag`
     - 같은 5장을 Codex로 만들어 API 시범과 나란히 볼 수 있게 한다.
     - **여기서 멈추고 보고한다**(`02_codex_report.md`, 상태 `APPROVAL_NEEDED`). 사용자가 스타일을 확정해야 다음으로 간다.
  2. 승인 뒤 나머지 전부를 family 단위로 진행한다.
     - family는 key의 가운데 부분이다(jacket, shoe, bag 등 21개).
     - 시범 20장 중 승인된 것도 Codex 버전으로 다시 만들어 스타일을 통일한다. API 버전은 비교용으로 그대로 둔다.

## 저장 규칙 (`assets/design_type_flats/README.md`와 같음)

```text
assets/design_type_flats/
├─ reference/                                기준 이미지. 수정 금지
├─ generated/<배치>/<family>/<slug>.png      원본. 배치별 분리, 덮어쓰기 금지
├─ generated/<배치>/manifest.jsonl           이미지마다 1줄
├─ generated/<배치>/_contact_sheet_<family>.png   검수용 모아보기
├─ web/                                      (나중) 승인분만 대시보드용 webp
└─ approved.json                             (나중) 사용자 승인 목록
```

- `<family>`/`<slug>`는 key `design_type.<family>.<slug>`에서 나온다.
- 배치 이름: 시범 비교 `codex_pilot_20261105`, 본 생성 `codex_<family>_YYYYMMDD`, 다시 만들기 `codex_fix_NN`.
- 이미지는 정사각형 PNG로 저장한다(1024px 권장). 대상이 한가운데 오게 하고, 여백을 너무 많이 두지 않는다.
- manifest 한 줄 필드: `key`, `label`, `family`, `prompt`, `generator` (`codex_image_gen`), `path`, `sha256`, `created_at_utc`, `review_status` (`pending`), `note`(문제가 있으면).
- contact sheet: family마다 한 장. 5열 그리드, 칸 아래에 번호와 라벨. 기존 `pilot_20261105/_contact_sheet.png`와 같은 형식이다.
- 이 정리(manifest, contact sheet)를 위한 짧은 스크립트는 `scripts/` 아래 하나까지 허용한다. `_tmp_` 스크립트는 만들지 않는다.

## 자체 검수 (생성 직후, 이미지를 직접 보고)

다음에 해당하면 그 이미지만 다시 만든다(최대 2회). 그래도 안 되면 `review_status: "needs_user"`와 이유를 적고 넘어간다.
- 정면 1개가 아니다(앞·뒤 시트, 여러 개).
- 글자, 로고, 치수선, 사람·마네킹이 있다.
- 색이 칠해져 있거나 사진처럼 보인다.
- 배경이 흰색이 아니다.
- 디자인 타입의 핵심 구조가 틀렸다. 해당 term의 `definition`과 대조한다. 예: 테슬 로퍼에 테슬이 없다, 버킷백에 조임 입구가 없다.

## 보고

- `02_codex_report.md`: 시범 비교 5장 결과, 생성 방식(이미지 생성 도구 이름, 1장당 대략 시간), API 시범 대비 차이. 상태 `APPROVAL_NEEDED`.
- 승인 뒤에는 family를 몇 개 마칠 때마다 `NN_codex_report.md`에 적는다.
  - family별 생성 수, 다시 만든 수, `needs_user` 목록, contact sheet 경로
- 채팅에는 한 줄만 쓴다(파일 경로와 상태).

## 중지 조건

다음이면 `NN_codex_stop.md`에 쓰고 멈춘다.
- 이미지 생성 도구를 쓸 수 없거나 사용량 한도에 걸린다.
- 같은 스타일이 계속 안 나온다(한 family에서 `needs_user`가 절반을 넘는다).
- B 작업과 충돌한다(lock, 같은 세션 문맥 문제).
