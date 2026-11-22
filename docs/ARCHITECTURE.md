# Trend Dashboard Architecture

갱신: 2026-11-17. 현재 운영 절차는 [AGENTS.md](../AGENTS.md)와 [VLM_FLOW.md](VLM_FLOW.md), 변하는 작업 현황은 [REBOOT_HANDOFF.md](REBOOT_HANDOFF.md)에 둔다. 디자인타입 도식화의 확정 규격·저장 위치·복원 방법은 [DESIGN_TYPE_FLATS.md](DESIGN_TYPE_FLATS.md)에 둔다.

## 1. 메모리 구조와 재개 기준

| 자료 | 책임 |
|---|---|
| `AGENTS.md` | 사용자 승인 범위, 시각 판정 정책, 정지 조건 |
| `docs/VLM_FLOW.md` | 현재 helper 명령과 패키지 작업 계약 |
| `docs/REBOOT_HANDOFF.md` | 최신 중지 상태, 열린 패키지, 정확한 다음 파일, 마지막 배포 결과 |
| `docs/ARCHITECTURE.md` | 시스템 구성과 오래 유지되는 설계 원칙 |
| `docs/DESIGN_TYPE_FLATS.md` | 디자인타입 도식화의 스타일·표시 계약, S3 버전과 복원 방법 |
| `data/review/vlm/NEW_ACCOUNT_QUEUE.txt` | 신규 계정 순서 |
| `vlm_flow.py status`와 helper의 저장 원장 | 실행 시 실제 pending, cursor, Meta 대기, 열린 transaction, `next` |
| 현재 패키지와 릴리스 보고서 | 실제 커밋·S3 보관·공개 바이트 검증 결과 |

재개 시 AGENTS → VLM_FLOW → 최신 인계 → fresh status 순서로 확인한다. 인계는 실행 포인터이며 state를 대신하지 않는다. 차이가 있으면 현재 status와 패키지의 실제 저장 결과를 확인한다. 완료된 패키지를 기억이나 과거 문서만 보고 재적용하지 않는다.

사용자의 중지 요청은 재개 요청 전까지 유지한다. 메모리 업데이트만으로 수집·판정·배포를 재개하지 않는다. 중지 시 새 페이지를 시작하지 않고 진행 중 쓰기의 결과와 다음 포인터를 기록한다. 프로세스 확인은 해당 작업 명령만 대상으로 하며 다른 Python 프로세스를 종료하지 않는다.

2026-11-17 재시작 인계의 최신 완료 기준 문서는 `handoff/2026-11-17_two-asset-relabel/12_codex_report.md`다. 두 자산 보정은 별도 S3 공개와 Snowflake adhoc까지 완료했으며, 새 수집 라운드는 시작하지 않았다. 현재 브라우저 연결 오류와 fresh status의 경로 검사 오류는 최신 REBOOT_HANDOFF에 기록한다. 실제 건수·커밋·증빙 경로는 그 문서와 보고서에서 확인한다. status의 `release once ... if not yet published`는 조건부 안내이므로 이미 성공한 공개·동기화를 다시 실행하는 지시로 해석하지 않는다.

재부팅 인계에는 열린 unit·편집 JSON 경로, 저장 자산 수와 배열 index 범위, 첫 미작성 asset_id·원본 경로, 미실행 검증/커밋 단계, fresh status의 next를 기록한다. JSON 초안 저장과 생산 Base/Detail commit 완료는 별개다. 초안 재확인 항목은 원본을 다시 열어야 하는 작업 목록으로 남기며, 인계 문구로 판정 값을 자동 채우지 않는다.

재부팅 전 관련 작업 프로세스 종료 여부를 확인한다. 재개 후 이전 tool session ID·PID를 재사용하지 않고 현재 프로세스와 helper 원장을 확인한다. 기존 base_task.json을 새 템플릿으로 덮어쓰거나 pending 페이지를 다시 수집하지 않는다. 열린 페이지 완료 후에만 status.next에 따라 다음 페이지로 진행한다. 라이브 보고서는 관측 시각이 있는 저장 증거이며 새 실시간 검사와 구별한다.

세션 내부 이미지 경로 배열·tool store는 영속 상태가 아니다. 재부팅 후 asset_id와 image 경로는 현재 base_task.json에서 다시 읽는다. 저장된 행에도 미반영 수정 후보가 있을 수 있으므로 첫 미작성 index와 먼저 다시 열 원본 목록을 따로 기록한다. 이 목록의 판정 후보는 자동 적용하지 않는다.

helper 성공 JSON 출력과 프로세스 종료는 구별한다. commit/archive의 후속 자동 prune까지 정상 종료한 뒤 다음 작업을 시작한다. 긴 무출력만으로 실패를 판단하거나 명령을 중복 실행하지 않는다. 강제 종료 흔적이나 lock STOP이면 잠금을 직접 삭제하거나 재시도하지 않고 보고한다. 사용자가 복구하여 archive 완료까지 확인한 페이지는 이후 인계에서도 완료로 유지한다.

과거 다중 reviewer, worker assignment, pin/receipt/audit 생성, 7개 시작 문서 순회는 현재 운영 절차가 아니다. `docs/archive/`와 완료된 옛 검수 패키지는 요청이 있을 때만 확인한다. 별도 상태 사본이나 새 checkpoint helper를 만들지 않는다.

## 2. 제품과 데이터 모델

여러 Instagram 인플루언서의 콘텐츠에서 이미지별 실제 착용 아이템을 판정하고, 기간·카테고리·디자인의 교집합과 정확한 근거 게시물·자산을 보여준다.

게시물 키는 `post_id`, 캐러셀 각 이미지 키는 `asset_id`다. 라벨의 최소 단위는 이미지 안의 물리적 아이템 인스턴스다. 같은 신발 한 켤레는 두 physical piece 행으로 기록하고 디자인은 일치시킨다. 이미지 간 원본 라벨은 유지하되 신호 집계는 `게시물 × 신호`로 중복 제거한다.

각 인스턴스에는 Base item, subject/region/context, 0개 또는 1개 Design Type, 축별 속성, 시각 근거와 confidence가 연결된다. 원본 Base와 디자인의 canonical reporting route는 구별되며, 올바른 Design Type을 없애 분류 경로를 맞추지 않는다.

Apparel은 실제 `worn`만 허용한다. 주 피사체의 아이템만 기록하며 배경 사람·전시·바닥에 놓인 옷·걸친 옷은 제외한다. ACC는 worn/carried/held 맥락을 사용하되 선글라스는 얼굴 착용만 판정한다.

## 3. 운영 흐름

```text
사용자 승인 + fresh status.next
  → collect (한 계정·한 페이지)
  → 원본 확보·admission
  → base-prepare
  → 원본 직접 판독, base_task v2에 Base + Detail 동시 작성
  → base-check / base-commit (3 production validators)
  → archive (S3 exact originals + publish verification)
  → detail-prepare (Base Detail fields 복사)
  → detail-commit (3 production validators)
  → status
```

Codex는 판정 JSON을 작성하며 수집·admission·검증·잠금·생산 반영·복원·S3는 `scripts/vlm_flow.py`와 기존 helper가 처리한다. 운영 중 직접 편집하는 파일은 `base_task.json`과 필요한 `semantic.json`이다. 생산 store, cursor/state, lock, manifest, helper는 직접 편집하지 않는다. 메모리 문서는 사용자가 업데이트를 요청한 경우에 갱신한다.

v2는 각 원본을 열었을 때 같은 item 행에 Base와 Detail을 함께 작성한다. `detail-prepare`의 `prefilled_from_base: N/N`이면 바로 Detail commit한다. v1, 수동 Detail 수정, redo는 해당 원본을 다시 본다. 세션 전환 후 아직 JSON에 저장하지 않은 판정은 원본을 다시 확인하며 메모만으로 채우지 않는다.

페이지의 Base·archive·Detail pending을 먼저 끝낸다. 새 계정은 `collect --account A --since 2026-08-03`, 기존 계정의 정상 forward 수집은 plain `collect --account A`다. 신규 계정은 날짜를 넘겨 since lane이 `COMPLETE`가 될 때까지 페이지를 반복한다. 신규 36계정은 계정별 COMPLETE → release·live 확인 → 큐 다음 계정 순서로 승인돼 있다. 정지 조건 또는 사용자 중지 전까지 연속 진행한다.

최신화 라운드는 별도 병행 흐름을 쓴다. 사용자 요청으로 새 날짜의 `collect-round --round YYYY-MM-DD`를 시작하면 collector가 전 계정을 선행 수집하며, Base/Detail pending이 수집을 막지 않는다. Codex는 `base-prepare --all`로 준비된 unit을 직접 판정하고 `finish-queue`가 QUEUED를 반환하면 바로 출력된 다음 unit으로 간다. 마무리 worker가 Base commit → archive → Detail commit을 순차 처리한다. 라운드에서는 계정별 릴리스 없이 전 계정 수집·판정·마무리 완료 후 통합 릴리스 1회다.

unit 인자는 `next`에 나온 `data/review/vlm/<account>/<unit>` 전체 경로를 그대로 사용한다. 열린 판정 작업이 없고 next가 wait일 때만 최신 AGENTS 기준 `wait --max-seconds 270`을 plain exec_command의 foreground 단일 호출로 실행한다. node_repl·백그라운드 실행은 사용하지 않는다. 이미 종료된 세션을 반복 확인하거나 마무리 중 status를 폴링하지 않는다. 도구 연결 시간초과와 실제 helper 실패는 구별하며, 결과가 유실됐을 때 실행 여부를 확인해 명령 중복을 막는다. 6분이 지나도 wait 결과가 보이지 않으면 status를 1회 확인하고 next를 따른다.

`collection_complete`, 원본 확보, Base 완료, archive 완료, Detail 완료, 공개 배포는 서로 다른 상태다. 일부 상태의 성공을 나머지 완료로 간주하지 않는다.

## 4. 구성 요소

| 역할 | 파일/경로 |
|---|---|
| 운영 진입점 | `scripts/vlm_flow.py` |
| 승인 계정 레지스트리 | `outputs/influencer_registry/influencers.xlsx` |
| 누적 게시물 | `data/processed/instagram_posts_history.csv` |
| Base 라벨 | `data/processed/instagram_asset_labels.json` |
| Detail 라벨 | `data/processed/instagram_asset_design_labels.json` |
| 집계 신호 | `data/processed/fashion_design_signals.json` |
| 원본 | `data/raw/instagram/originals/<account>/` |
| 현재 검수 패키지 | `data/review/vlm/<account>/` |
| 허용 후보 | `data/review/vlm/_candidates/<KEY>.json` |
| 컴파일된 온톨로지 | `data/taxonomy/fashion_design_ontology.json` |
| canonical 분류 경로 | `data/taxonomy/fashion_design_item_routes.json` |
| VLM 정책과 confuser | `skills/fashion-ontology-engine/` |
| 로컬 대시보드 생성 | `update_trend_dashboard.py --dashboard-only` |
| 로컬 대시보드 | `trend_dashboard.html` |
| 디자인타입 도식화 원본·목록 | `assets/design_type_flats/library/`, `approved.json`, `inventory.json` |
| 도식화 경량화·공개 파일 패키징 | `scripts/prepare_design_type_flat_library.py` |
| 도식화 S3 보관 목록 | `assets/design_type_flats/s3/manifest.json` |
| 도식화의 실제 S3/CloudFront 표시 연결 | `assets/design_type_flats/s3/display.json` |
| durable 이미지 연결 | `data/processed/durable_media_urls.json` |
| 공개 릴리스 생성·검증 | `scripts/build_github_pages_release.py`, `scripts/validate_github_pages_release.py` |
| 릴리스 이력 | nested `pages_release`, local `main`; GitHub push 없이 로컬 commit 보존 |
| 공개 업로드 | `scripts/publish_s3_site_release.py` |
| 라이브 확인 | `scripts/verify_s3_site_live_release.py`; 기존 Pages verifier는 과거 호환용 |

Python은 `C:\Users\AC1122\Desktop\FNF_DATA\venv_py311\Scripts\python.exe`, 실행 위치는 이 저장소 루트다. PowerShell의 Python 출력을 읽을 때 `PYTHONIOENCODING=utf-8`을 사용한다. 인증 값은 출력·메모리·커밋에 넣지 않는다.

## 5. 판정과 검증

통제어와 정확한 enum은 현재 후보 JSON을 따른다. 패션 구성으로 Design Type을 고르고 색·재질·핏·길이·목선은 각 속성 축에 기록한다. 핵심 카테고리는 Outer, Inner, Bottom, Shoes, Bag, Headwear다. 필요한 축과 confidence floor는 AGENTS가 기준이다.

구성 식별 특징이 숨겨졌다면 일반 용어를 사용한다. 실제로 숨겨진 아이템만 `NOT_VISIBLE:`로 남기고, 0.6 미만 추측은 넣지 않는다. 0.6–0.69는 대안을 배제하는 보이는 특징을 `DECIDING:`에 적는다. 동일 confidence를 일괄 복사하지 않는다. 민소매, 셔츠, Outer의 세부 기준은 AGENTS와 ontology skill을 확인한다.

Base v2 작성 단계에서는 실제 canonical item key를 선택한다. Detail 단계에서 잘못된 Base key를 발견하면 올바른 디자인을 유지하고 `base_fix`와 `BASE_FIX:` 근거를 넣어 helper가 Base·Detail을 함께 수정하게 한다.

check는 모든 JSON 오류를 한 번에 나열한다. 모두 수정하고 다시 검사한다. Base와 Detail commit은 helper의 3개 생산 검증을 통과해야 하며 실패 시 기존 restore 계약을 따른다. 별도 reviewer/subagent나 새 audit/receipt/pin/helper를 추가하지 않는다.

## 6. Meta와 정지 조건

Meta 요청은 기존 lane으로 한 페이지씩 실행한다. 저장 cursor·관측 사용량·잠금·최소 간격·쿨다운은 helper가 관리한다. 페이지 크기는 단계적으로 조정되며 상한은 5다. `status`의 당시 사용량·허용 시각을 현재 실시간 관측값으로 오인하지 않는다.

- JSON check 오류: 지적 JSON 수정 후 재검사.
- 오타·축약 경로·잘못된 flag 때문에 변경 전에 거부된 호출: `next`의 정확한 인자로 1회 바로잡는다. 이 인자 거부 자체는 실제 STOP이 아니며, 수정한 명령도 실패하면 보고한다.
- 그 밖의 STOP, Meta 오류·접근 실패, S3/SSO 갱신 실패, release validation 실패, RESTORE_FAILED: 즉시 중지하고 보고.
- Meta 오류를 재시도하거나 실패 계정을 조용히 건너뛰지 않는다.
- WAIT_GATE: helper의 다음 허용 시각을 따르며 state를 바꾸지 않는다.
- AWS SSO는 archive·S3 download helper가 갱신한다. 실패한 갱신을 반복하거나 우회하지 않는다.
- 원본 로컬 정리, scope 변경, Detail redo는 별도 사용자 요청 범위다.

## 7. S3 원본과 디스크

원본은 private S3 `op-milkyway-pub-s3`에 exact bytes로 보관하고 CloudFront로 읽는다. immutable key는 `mlb_ax/trend_dashboard/media/<account>/originals/<asset_id>_<source_sha256_12>.<ext>`다. 페이지와 Detail hydration은 동일한 원본 object를 사용한다.

archive는 checksum·round-trip·publish 검증을 처리하고 로컬 원본은 유지한다. S3 업로드와 로컬 삭제는 별도 작업이다. 만료된 Meta CDN URL을 원본 저장소나 안정 식별자로 취급하지 않는다. 서명 URL·인증 정보는 인계에 복사하지 않는다.

디자인타입 도식화는 같은 버킷의 별도 `mlb_ax/trend_dashboard/design_type_flats/releases/<version>/`에 보관한다. 인플루언서 원본 `media/`와 구분하고, 도식화 보관을 위해 생산 durable overlay나 라벨 저장소를 수정하지 않는다. 채택 PNG·경량 WebP·복원용 catalog와 manifest를 버전 단위로 저장한다. 실제 표시용 catalog는 별도 `display/`에 내용 해시 이름으로 두며 루트의 `current.json`·`README.md`가 현재 경로를 안내한다. 조건부 생성으로 덮어쓰기를 막고, 각 객체의 S3 SHA-256·크기·메타데이터와 전체 재다운로드 SHA-256을 대조한다. 현재 버전과 검증 결과는 도식화 전용 문서와 실제 manifest를 따른다.

Base commit, Detail commit, archive는 오래된 terminal package의 대형 생산-store 복사본을 자동 prune한다. 미완료·미보관 패키지와 최근 10개 terminal package를 보호하고 판정·근거·이미지 등 QA 자료를 유지한다. 옛 package에 backups 복사본이 없는 것은 예상된 상태이며 복원하지 않는다.

## 8. 대시보드와 공개 배포

로컬 대시보드의 저장 데이터 갱신은 기존 CSS/JS UI를 보존한다. 공개 builder는 Base·Detail final이며 durable 원본이 있는 범위만 선별한다. 공개본은 작은 `index.html`과 content-hashed `data/core-*.json`, 월별 `data/posts-*.json`, `release_report.json`으로 구성된다. 로컬 경로·Meta CDN·비밀값·검수 패키지·생산 store는 공개하지 않는다.

공개 URL은 <https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site/index.html>이다. 승인된 release는 VLM_FLOW 순서로 dashboard-only → build → validate → diff 요약 → pages_release 로컬 commit → S3 publish → S3 live verify한다. GitHub에는 push하지 않는다. 신규 계정 커밋 메시지는 `신규 인플루언서 <account> 반영 (8/3~최신)`이다. 로컬 commit의 보고서와 HTML·모든 데이터 파일의 공개 응답 SHA-256·크기가 일치해야 배포 완료다.

사이트는 `mlb_ax/trend_dashboard/site/`에 데이터 먼저, HTML 마지막으로 업로드한다. 데이터는 immutable 1년, HTML은 no-cache다. 현재 CloudFront 캐시 TTL 0을 배포 직전에 확인하며 무효화는 요청하지 않는다. 옛 데이터와 `site_test/`는 삭제하지 않는다. media·도식화·bucket 정책·behavior는 별도 범위다. 이전 Pages 주소는 별도 리다이렉트 커밋으로 안내만 제공하고 로컬 release 이력과 분리한다.

최신화 라운드(주 1회 기준)는 라운드당 release 1회다.
- 커밋 메시지는 `최신화 라운드 <round date> 반영 (전 계정)`이다.
- live verify 증빙은 `data/review/vlm/refresh_<YYYYMMDD>_s3_live.json`(S3_LIVE_BYTES_PASS)에 남긴다.
- 다음 `collect-round --round`의 시작 가드는 직전 라운드의 증빙을 이 경로 패턴에서만 찾는다.
- 기존 Pages `LIVE_BYTES_PASS` 증빙도 과거 증빙으로 유지한다. 새 S3 증빙은 정확한 URL·로컬 commit·report·모든 파일을 추가 대조하며, 리다이렉트 커밋은 release가 아니다.
- S3 live verify 뒤 `sync_trend_snowflake.py --kind round --round <date>`를 1회 실행한다.
- SSO·S3 publish/live verify 실패는 STOP이다. 재시도나 완료 단계 rollback 없이 보고한다.

공개 Base 우선순위(2026-11-09 수정): 운영 Base 저장소의 terminal 상태가 우선한다. 과거 direct-review overlay(`codex_visual_labels`, `agent_vlm_*_decisions.json`)는 운영 값이 없거나 pending일 때만 채운다. 그래야 base_fix·TK→TO·재판정처럼 운영 Base만 고친 변경이 공개본에 반영된다. 라운드 release 전에는 공개 전체 Base·Detail을 운영 값과 대조해 불일치 0을 확인한다.

전체 공개 대조에는 Base 분류와 terminal 상태, Detail의 인스턴스·디자인·속성·reporting route·primary term을 포함한다. `release_data_split.py`는 기존 공개 규격에 따라 `media_url_source`, `classification_source`, `design_source`를 압축 데이터에서 제외한다. 이 출처 필드의 미게시를 판정 값 불일치로 세지 않으며, 필요한 출처 대조는 압축 전 생성물과 운영 저장소 사이에서 한다. 공개 범위와 Snowflake 전체 운영 원천의 총행 차이는 구분하고, Snowflake helper의 공개 release multiset 검증으로 일치를 확인한다.

라운드 release의 UI 게이트는 UI 구조를 따로 적지 않고 비교로 정한다. 데이터 manifest를 뺀 HTML/CSS/JS가 직전 공개 커밋과 같은지 본다. UI를 바꾼 release만 별도 확인 항목을 둔다.

현재 UI의 주요 계약:

- 상단 KST 갱신일과 검색·계정·기간·주차·포맷 필터.
- 교차 신호·급상승·신규·지속 신호 및 대표 이슈의 컴팩트 요약 보드.
- 낮은 주차 흐름 차트와 이슈 변화 목록, 선택 시 정확한 근거 콘텐츠 연결.
- 왼쪽 category/item 드로어, 중분류 기본 접힘 및 한 번에 하나만 펼침. 768px 미만에서는 하단 중앙 가로 버튼 `Categories · 현재 선택`으로 열며, safe-area 여백을 두고 모달이 열리면 숨긴다.
- 이슈 디자인 탭은 Design type · Structure · Surface 3개다. 대표 이미지 4개, 일치 자산부터 시작하는 캐러셀·모달.
- 속성 영역(2026-11-09)은 콘텐츠 목록 위 필터 요약 바 `#contentFilterSummary` 안에 있다. 순서는 요약·일치 건수 → 대상 칩(상위 8개) → 작은 축 카드(1440px 8열, 1024px 4열, 640px 2열, 그 아래 1열) → 선택 속성 칩·전체 해제다. 집계는 게시물 단위이고, 같은 인스턴스 안의 속성은 AND로 필터한다. 접힘 상태는 URL로 복원한다. 디자인 카드의 "속성 보기"는 대상을 정하고 이 영역으로 스크롤한다.
- 디자인 타입명 오른쪽에 검수된 도식화 82×82px, 불투명도 0.85, multiply 표시. 정확한 ontology key로 매핑하며 경량 WebP·비동기 catalog·lazy loading을 사용한다.
- 콘텐츠 카드는 계정·날짜·좋아요·댓글·원문 링크 중심, 상세 라벨은 이미지 모달.
- 콘텐츠 정렬은 최신순 또는 좋아요+댓글순이며 주간 신호 순위에는 영향을 주지 않음.

온톨로지·UI 상세는 [FASHION_DESIGN_ONTOLOGY.md](FASHION_DESIGN_ONTOLOGY.md), [FASHION_VLM_ENGINE.md](FASHION_VLM_ENGINE.md), [GITHUB_PAGES_S3_DEPLOYMENT.md](GITHUB_PAGES_S3_DEPLOYMENT.md)를 필요한 경우에만 확인한다. 최신 개수·계정·패키지·커밋은 이 아키텍처에 중복 기록하지 않고 세션 인계와 실제 보고서에서 확인한다.

## 9. 디자인타입 도식화

도식화는 디자인 타입을 설명하는 UI 자산이다. 실제 착용 콘텐츠의 VLM 판정 근거와 구분한다. 생성은 사용자가 선택한 내장 이미지 생성 도구를 사용하고 외부 이미지 API 스크립트는 실행하지 않는다. 흰 배경의 정교한 흑백 패션 도식화이며 의류·액세서리는 정면, 신발은 한 짝 측면에 앞코 오른쪽으로 통일한다. 가방은 가죽 소재의 구조·결·스티치·하드웨어를 표현한다.

생성본을 각각 육안 검수하고 구조 오류는 보정한다. `generated/`에 생성·보정 이력을 보존하고, 채택본은 `library/<family>/<slug>/flat.png` 및 `metadata.json`, 최종 연결은 `approved.json`으로 관리한다. 생성 시도 전체를 최종 이미지 목록으로 취급하지 않는다.

원본 PNG를 HTML에 내장하지 않는다. 표시용은 최대 192px WebP이며 내용 해시 파일명과 비동기 catalog에서 ontology key를 연결한다. 화면의 크기·위치는 CSS 계약이고 opacity 0.85는 이미지 불투명도다. 사용자는 S3 보관 후 실제 대시보드도 S3에서 읽도록 추가 승인했다. 현재 catalog와 표시 이미지는 S3를 원본으로 하는 CloudFront HTTPS 주소에서 읽는다. HTML에 `s3://`를 넣거나 원본 PNG를 초기 화면에 다운로드하지 않는다. 정확한 연결은 `assets/design_type_flats/s3/display.json`에서 관리한다.

데이터 갱신은 기존 UI를 보존한다. 공개 빌드를 새로 만들 때 도식화 catalog 태그·카드 CSS/렌더링을 유지하고 `prepare_design_type_flat_library.py --release-assets`로 검증한다. S3 모드에서는 검증된 S3 catalog 주소를 사용하며 이미지를 Pages에 중복 복사하지 않는다. UI만 배포할 때는 작업 중인 생산 라벨이 공개본에 섞이지 않도록 기존 공개 데이터 파일을 보존한다. 사용자가 폐기·중복 이미지 정리를 요청했으므로 로컬 최종본과 텍스트 이력만 유지하고, 후속 도식화 작업은 정리된 `library/`를 기준으로 시작한다.
