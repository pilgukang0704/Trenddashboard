---
name: trend-refresh-round
description: "라운드 운영 이력; 최신 11/22 라운드 DONE(a4b0fa8, 4,321게시물), 공식 절차 STOP 0회"
metadata:
  node_type: memory
  type: project
  originSessionId: 3c0ef602-60e0-4b75-8a84-01c6d7ea3df8
  modified: 2026-11-14T02:47:50.923Z
---

2026-10-22: 신규 36계정(8/3~최신) 큐 완료. ofsobin은 아이디가 ofsobe로 바뀌어 레지스트리·큐를 고쳤다.

**코드 변경 (Claude 작성, 10/22)**
- `meta_forward_latest_lane.py`: `--new-round`, `start_round()` (테스트 `scripts/test_meta_forward_latest_lane.py`).
- `vlm_flow.py`: since COMPLETE → forward, collect는 항상 `--new-round`, status는 `REFRESH_QUEUE.txt`로 next(`refresh_next`), WAIT_GATE는 exit 3, `HOOD_NECK_DESIGNS` 목둘레 면제.
- `AGENTS.md`: Refresh round 규칙, 배포는 라운드당 1회("최신화 라운드 <날짜> 반영 (전 계정)").

**교훈:** Codex 프롬프트의 중지 조건은 Meta 오류, S3/SSO/lock, validator, RESTORE_FAILED로만 좁힌다(JSON check 실패는 수정 대상).

**상태 (10/23 08시 KST)**: 라운드 5/50 완료·중간 배포(daisybyy, noa.kkk, 2pplee, ahspirin, yjinpp). 다음 avecqmour. 이미 판정한 5계정은 재작업하지 않는다.

**처리량 결정 (10/23 재부팅 후, 사용자)**
- 사용자 목표는 주 1회 업데이트 후 사업부 배포다. 기존 방식은 주 1,870장, 약 47시간이었다.
- 결정: 캐러셀은 **게시물당 앞 5장(asset_index 0~4)만 판정**한다. 6장째부터는 **새 Base 상태값**(skipped_carousel_limit)으로 기록하고 사이트에는 전체 이미지를 표시한다.
  - 기존 데이터 기준 39.5%만 판정하면 된다(35,181→13,913장). 주 약 740장, 약 18시간.
  - 신호는 게시물·크리에이터 기준이라 수치 단절이 작다.
- 주의: 미판정으로 남기면 배포 빌더가 계정 전체를 incomplete로 제외한다. 그래서 FINAL_BASE 계열 집합에 새 상태를 넣어야 한다.
- B안(API 배치) 시범 여부는 아직 미정이다.

**구현 (10/23, Claude)**
- 상수는 `fashion_design_pipeline.CAROUSEL_REVIEW_LIMIT=5`, `SKIPPED_STATUS`다. Base와 Detail에 같은 이름을 쓴다.
- base-prepare는 manifest에 전체를 넣고 6장 이상에 `carousel_skipped`를 표시한다. task에는 앞 5장만 넣는다.
- build_base_decisions가 skipped 레코드를 자동으로 만든다. base_tx, apply와 close 헬퍼는 `skipped` 카운트를 따로 센다.
- 아래 집합에 새 상태를 추가했다: 배포 빌더·검증기, S3 lane, materialize overlap, update_trend_dashboard, verify_instagram_outputs.
- 사이트 JS 표시는 "Not reviewed (first 5 only)"다.
- Detail summary에는 새 키를 만들지 않았다(호환 유지). completion_rate에만 포함한다.
- 원본 백업: scratchpad `orig_1023/`. 샌드박스(scratchpad `sb`)에서 noa.kkk p5(15장, 9장 skip)를 재생했다. Base·Detail 커밋, S3 source·plan, 배포 build·validate가 모두 통과했다.

관련: [[vlm-flow-workflow]], [[claude-role-prompts-for-codex]]

**속도 진단과 개선 (10/23 저녁)**
- 재부팅 뒤 실측은 시간당 약 21장이었다(목표 40장).
- Codex 로그 분석(09:30~21:07, 도구 호출 1,154번):
  - 판정 5.3시간, flow 명령 실행 3.1시간, 명령이 끝났는지 확인하는 모델 턴 3.1시간이었다.
  - 25초 간격 확인이 576번 있었고, 확인 한 번마다 입력 약 23만 토큰을 다시 읽었다. 문맥 압축은 4번이었다.
  - base_task 저장은 페이지당 1회였다. 20장 판정을 문맥에만 들고 있었다는 뜻이다.
- 조치:
  - `vlm_flow finish <unit>` 추가: base-commit → archive(미아카이브 시) → detail-prepare/commit 반복. 사전 채움이 비면 FINISH_STOPPED_DETAIL_NEEDS_REVIEW로 멈춘다. 샌드박스 1회 3분 15초에 통과했다.
  - status의 next가 finish를 안내하도록 바꿨다.
  - AGENTS.md에 Efficiency 섹션을 추가했다: 긴 timeout으로 전경 실행, 확인 금지, 게시물 단위 저장, 큰 JSON 재출력 금지.
- 10/23 21시 진행: 10/50 계정 완료, 다음 j876my.

**새 세션 실측과 finish 단축 (10/23 23시)**
- 새 세션 실측: 페이지당 17장 판정, 한 바퀴 약 20분이었다. 시간당 약 50장이다.
- finish 6.4분의 내역:
  - S3 publish 2분 35초: 장당 aws CLI 4번을 차례로 실행했다.
  - base-check 재실행 30초: 결과가 apply의 dry-run과 중복이다.
- 수정:
  - `dashboard_media_s3_lane.publish_original` + `PUBLISH_WORKERS=8`로 병렬 처리한다. 장별 검증은 그대로이고, 하나라도 실패하면 overlay와 report를 쓰지 않는다.
  - `vlm_flow.base_check_for_commit`: fingerprint(base_task, manifest, decisions, 코드 3개, production_hashes)가 같으면 직전 PASS를 재사용한다. JSON 규칙 검사는 항상 다시 돌린다.
- 원본 백업: scratchpad `orig_1023b/`. 모의 테스트, 샌드박스 재사용 조건 테스트, S3 lane 단위 테스트 50개가 통과했다. 실 S3 테스트는 권한에서 거부되어 Codex의 첫 finish가 실측이다.

**라운드 완료 (10/24)**
- 50/50 계정 완료. 16:15 KST에 배포 push했다(커밋 54a57a2). 게시물 3,130→3,469(+339), 이미지 31,803→35,185.
- 라이브 검증 실패의 원인: `verify_github_pages_live_release.py`의 `HELPER_SHA`가 `dashboard_media_s3_lane.py`의 해시를 고정해 두는데, 10/23 수정(완료 상태 집합, 병렬 publish)으로 해시가 바뀌었다.
- 조치: pin을 갱신했다. verify_live_public_index는 바뀌지 않았다. 재검증 결과 LIVE_BYTES_PASS(데이터 파일 11개 일치)이고, 증명 파일은 `data/review/github_pages_live_20261024_54a57a2.json`이다.
- **교훈: S3 lane 파일을 고치면 라이브 검증기의 HELPER_SHA도 함께 갱신한다.**

**다음 라운드 큐 (10/24 작성)**
- `REFRESH_QUEUE.txt` 헤더는 `# round 2026-10-25`, 첫 계정은 yjinpp다. 이전 큐는 `REFRESH_QUEUE.round_2026-10-22.txt`로 보관했다.
- 라운드 날짜는 KST 자정 기준이다. 직전 라운드 시작 시각보다 뒤여야 하고, 실제 시작일은 그 날짜 이후여야 한다. 그보다 일찍 시작하면 첫 계정을 끝난 것으로 세지 못해 collect가 반복된다.

**재부팅 시점 상태 (10/24 18시경, 사용자 재부팅)**
- 진행 중인 작업은 없다. 라운드 2026-10-22는 끝났고 배포와 라이브 검증까지 마쳤다. 열린 페이지와 패키지는 0개다.
- Codex는 라이브 검증 STOP 뒤 멈춰 있다. REBOOT_HANDOFF 갱신 프롬프트를 사용자에게 줬지만, 실제로 보냈는지는 모른다. 다음 세션에서 handoff에 라운드 완료가 기록됐는지 확인한다.
- 다음 라운드 시작 프롬프트(라운드 2026-10-25, 배포 후 라이브 검증 포함)는 10/24 대화에서 사용자에게 줬다. 사용자가 시작을 요청하면 같은 내용으로 다시 준다.
- 미정: B안(API 배치 판정) 시범 여부, S3에 보관된 로컬 원본 정리 여부.

**라운드 2026-10-25 완료 (10/25 22:49 KST)**
- 14:40 시작, 50/50 계정. 신규 게시물 44개, 이미지 546장(직접 판정 199장, 나머지 skip), 32페이지 모두 FINISHED.
- 배포 커밋 d600f7f. 게시물 3,469→3,513, 이미지 35,185→35,731. 로컬 검증 PASS, 라이브 LIVE_BYTES_PASS.
- 라이브 증명 파일은 `data/review/vlm/refresh_20261025_live.json`이다. 이전 라운드와 위치가 다르다.
- 계정당 약 10~15분 걸렸다. 대부분 Meta 수집 간격 대기다.
- 프롬프트에 "push 전 diff 보고"만 쓰면 Codex는 보고한 뒤 바로 push한다. 승인을 받으려면 "보고 후 승인 대기"를 명시해야 한다.

**주간 라운드 전환 (10/26, 사용자 승인)**
- 다음 라운드 큐를 `# round 2026-11-01`로 미리 준비했다. 이전 큐는 `REFRESH_QUEUE.round_2026-10-25.txt`로 보관했다.
- `vlm_flow.refresh_next`를 고쳤다. 라운드 날짜 전에는 next가 "idle: … scheduled; start it on <date>"를 낸다. 날짜 전에 collect해서 라운드 완료로 집계되지 않는 문제를 막는다.
- finish 실측(2ppi, 4분 16초):
  - Base dry-run 36초, apply 49초(dry-run과 같은 build를 반복), close와 검증기 3개 28초.
  - S3 52초, Detail prepare/check 33초, Detail 백업 21초, 검증기 24초, 나머지 12초.
- 원인: 운영 스토어가 크다(design_labels 233MB, 로드 2.4초, 쓰기 6.5초). 하위 프로세스마다 다시 로드한다.
- 개선 후보:
  - 수집 선행: 사람 없이 전 계정 수집, 약 3.5시간.
  - finish 백그라운드: 판정과 겹쳐 실행, 약 2.9시간 절감.
  - dry-run과 apply 병합: 페이지당 약 36초 절감.
  - 수집 선행은 collect의 "pending 있으면 금지" 가드를 완화해야 한다. 샌드박스(이전 세션 scratchpad `50b4586c…/scratchpad/sb`)로 검증이 필요하다.

**재부팅 시점 상태 (10/27, 사용자 재부팅)**
- 진행 중인 작업은 없다. 열린 페이지와 패키지는 0개다.
- Codex는 10/25 라운드 완료 뒤 스스로 멈췄다. REBOOT_HANDOFF에는 10/25 라운드 완료가 아직 기록되지 않았다. 필요하면 Codex 프롬프트로 갱신한다.
- status의 next는 "idle: refresh round 2026-11-01 is scheduled"다. 11/1 전에는 수집하지 않는다.
- 사용자에게 개선안 A(수집 선행 `collect-round`), B(finish 백그라운드 + 판정 병행), C(dry-run과 apply 병합)를 제시했다. 추천은 A+B이고, 사용자 선택은 대기 중이다.
- 재부팅 후 할 일:
  - 사용자가 "작업 마저하자"고 했다. 선택을 확인하고 구현한다.
  - 샌드박스에서 실제 페이지를 재생해 검증한 뒤 11/1 전에 반영한다.
  - AGENTS.md(Codex 규칙)도 함께 갱신한다.

**라운드 2026-10-27 (사용자가 11/1 예정분을 당겨 시작)**
- 큐 헤더를 `# round 2026-10-27`로 바꾸고 10:27 KST에 시작했다. yjinpp·eun31_ch는 새 게시물 0개로 COMPLETE, _yeeyeon은 1게시물 15장(판정 5장) Base 진행 중(10:40 점검, 정상).
- 개선안 A/B/C는 아직 미선택·미구현이다. 라운드 진행 중에는 vlm_flow.py를 고치지 않고, 라운드 배포가 끝난 뒤 샌드박스 검증 후 반영한다.
- REBOOT_HANDOFF에는 10/25 라운드 완료가 기록됐다(10/27 확인).
- 10/27 11:15 myname_hana 입고 중단: admit apply가 스토어 쓰기·apply_report까지 마치고 transaction_state(APPLYING→APPLIED_PENDING_VALIDATION) 기록 직전에 끊겼다. Codex 보고는 "출력 디코딩 오류"(자식 stderr가 cp949라 utf-8 replace로 깨진 것으로 추정, 원 예외는 로그 없음). 스토어=candidate 해시 확인 후 사용자 요청으로 Claude가 state를 apply가 쓸 값 그대로 기록하고 `materialize_collected_pending close` 실행 → 검증기 3개 PASS, CLOSED. 재발 방지 후보(라운드 후): write_bytes os.replace 재시도, vlm_flow.tool() 자식에 PYTHONIOENCODING=utf-8. materialize 헬퍼는 plan에 helper_sha256이 고정되므로 열린 admit 없을 때만 수정.
- 라운드 2026-10-27 완료: 10:27 시작 → 20:49 push(pages_release "최신화 라운드 2026-10-27 반영 (전 계정)"). 38페이지, 672장 중 245장 판정. 사용자 체감 "7시간, 주 1회엔 너무 길다" → A+B/판정량 축소/API 배치 논의 중.

**A+B 구현 (10/28, Claude, 사용자 승인)**
- `vlm_flow.py` 새 명령:
  - `collect-round [--round DATE]`: 분리 프로세스로 큐 전 계정 수집, 판정 대기 가드 없음. 상태는 `_collect_round.json`.
    - `--round`는 직전 라운드 전부 수집 + pages_release에 "최신화 라운드 <old> 반영" 커밋이 있을 때만 큐를 보관·재작성한다.
  - `finish-queue <unit>`: base-check JSON 규칙만 검사(스토어 미접근) 후 대기열에 넣는다. 분리된 `finish-worker`가 차례로 finish한다.
    - 실패 시 halted 상태가 되고, 수정 후 `finish-queue --resume`.
  - `base-prepare --all`, `wait`(최대 840초 대기).
- 스토어 잠금 `data/review/vlm/_store.lock`: 위 4개 외 모든 명령, 그리고 워커·수집기(페이지 단위)가 잡는다.
- 입고 재발 방지: os.replace 재시도(vlm_flow, materialize), tool() 자식에 PYTHONIOENCODING=utf-8.
- Meta 게이트 DETAIL_DISPATCH_REQUIRED는 WAIT_DETAIL(대기)로 처리한다.
- 원본 백업 scratchpad `2d656e7f…/scratchpad/orig_1028/`. 샌드박스 `…/scratchpad/sb`(빌더 sb_build.py, 수집 루프 모의 test_round.py).
- 샌드박스 결과:
  - 실제 2페이지 백그라운드 finish FINISHED, Codex 대기 0.3초. 셸 종료 후에도 워커 생존, status는 잠금 대기 확인.
  - 수집 루프 모의(WAIT_GATE·다페이지·STOP·재시작), halt 문구 4종, gate 테스트 22개 통과.
- 미검증: Codex 샌드박스가 분리 프로세스를 죽이는지. 첫 실운영에서 확인한다. 죽으면 status가 "finish-worker ended … STOP"을 낸다.
- AGENTS.md에 "Refresh round loop", VLM_FLOW.md에 명령표를 추가했다.

**라운드 2026-10-29 (A+B 첫 실운영, 17:01 KST 시작)**
- collect-round 수집기가 Codex 셸이 끝난 뒤에도 살아 있음을 확인했다(부모 셸 종료, `_collect_round.json` RUNNING).
- 빈 cmd 창 원인: spawn이 DETACHED_PROCESS를 썼는데, 그러면 venv 런처의 자식 python이 보이는 콘솔을 새로 만든다.
  → `spawn`을 CREATE_NO_WINDOW|CREATE_NEW_PROCESS_GROUP(+breakaway)으로 바꿨다(10/29, 원본 scratchpad `817ec851…/scratchpad/orig_1029/`). 테스트에서 콘솔 창이 생기지 않았다.
  이미 떠 있는 수집기 창은 닫으면 수집기가 죽는다. 최소화만 한다.
- 17:16:45 사용자가 수집기 창을 닫아 수집기가 죽었다. u.b1n p1은 Meta 수집을 마쳤고, admit prepare 도중(base.candidate.json만 있고 스토어는 미변경)이었다.
  status는 u.b1n을 수집 완료로 보고 다음 계정으로 넘어가서, 이 페이지가 조용히 누락될 뻔했다.
  복구(사용자 승인): 부분 패키지를 scratchpad `ub1n_partial_admit/`로 옮기고, FileLock 안에서 admit_page를 실행했다 → ADMITTED(8장).
  코드 수정(10/29):
  - admit_page: plan·state 없는 부분 패키지는 `admit.partial_<ts>`로 옮긴 뒤 다시 prepare한다.
  - `unadmitted_pages()`: collect-round 루프가 매 반복 시작 시 남은 페이지를 먼저 입고한다.
  - status의 next가 미입고 페이지를 띄운다.
  모의 테스트 통과. 남은 빈틈: 수집기가 죽어 RUNNING·alive=false여도 next는 STOP을 내지 않는다(collect-round 재실행으로 재개 가능).
- 17:35 재시작한 수집기가 mlnhe에서 STOP했다. 원인은 Meta preflight `update_trend_dashboard.assert_scoped_normal_collection_drain_clear`다.
  이 검사는 08-03 이후 Base/Detail에 대기 건이 하나라도 있으면 Meta 요청을 거부한다. 요청 전에 막혀서 Meta 호출은 없었다.
  10/28 샌드박스는 Meta lane을 모의로 돌려 이 검사를 놓쳤다. **수집 선행(A)은 이 게이트 때문에 실제로는 불가능하다.**
  - 즉시 조치(10/29): collect_once가 이 메시지를 WAIT_BACKLOG로 반환한다. collect-round는 60초마다 재시도한다.
    결과적으로 판정과 finish가 끝나면 수집이 자동으로 이어지는 순차 방식이 됐다. AGENTS.md에 한 줄 추가했다.
  - 진짜 수집 선행을 하려면 drain 게이트와 continuation gate(DETAIL_DISPATCH/ASSIGNMENT_REQUIRED)를 collect-round에 한해 완화해야 한다.
    안전 게이트 변경이므로 사용자 결정과 샌드박스 검증이 필요하다(미결정).
- 17:45 운영 확인: u.b1n finish를 백그라운드에서 마쳤고(17:45~17:50, 4분 44초), 17:52에 수집기가 mlnhe를 자동 수집·입고했다. 지금 순차 방식이 정상 동작한다.
- **수집 선행 샌드박스 구현·검증 (10/29, 운영 미반영)**
  - 위치: scratchpad `817ec851…/scratchpad/sb`, 빌더 `sb_build2.py`, 테스트 `test_ahead.py`.
  - 변경:
    - `update_trend_dashboard.assert_scoped_normal_collection_drain_clear(allow_backlog=)`: scope 오류 검사는 그대로 하고, 대기 건수만 면제한다.
    - preflight는 env `VLM_COLLECT_AHEAD=1`일 때만 면제한다.
    - vlm_flow collect_once(allow_pending=True)가 lane에 이 env를 넘긴다.
  - continuation gate는 수정이 불필요하다. flow Detail 패키지는 classify_packages(design_codex_*만 스캔)에 잡히지 않는다. halted Detail에서는 WAIT_DETAIL로 대기한다.
  - 결과:
    - T1 플래그 없음: backlog로 차단된다.
    - T2 플래그 있음: preflight 3곳을 통과해 요청 슬롯까지 도달한다(네트워크 stub, 요청 없음).
    - T3: backlog가 있는 상태에서 입고해도 ADMITTED다.
    - 기존 테스트: lane 7개 OK, gate 22개 OK, collector_policy 19개 중 2개 FAIL인데 운영본도 같은 2개가 실패한다(기존 문제). audit_meta_forward_latest FAIL도 운영본과 동일하다.
  - update_trend_dashboard는 해시 고정이 없다(materialize는 자기 파일만 해시한다).
  - 반영 시점은 사용자 결정 대기다.
- **10/29 18:02 수집 선행 운영 반영 (사용자 승인: "지금 반영, 전체 돌고 push까지")**
  - 반영 내용: update_trend_dashboard allow_backlog, vlm_flow lane_env.
  - 오탐 STOP 수정: Codex wait가 수집기의 입고 도중(transaction_state 미CLOSED)을 STOP으로 보고했다. labeling_next가 이제 ROUND_LOCK이 잡혀 있으면 STOP하지 않는다.
  - 옛 수집기는 대기 중(store lock 비었을 때)에 taskkill하고, collect-round로 새로 띄웠다(pid 24376, 45계정 남음).
  - 백업: scratchpad `orig_1029/`. 단, `vlm_flow.py`는 반영 직전 사본으로 덮였다. 최초 원본은 `vlm_flow.after_spawnfix.py`에서 spawn 한 줄만 되돌린 것이다.
  - 사용자가 이번 라운드는 push까지 승인했다(로컬 검증 PASS 시 대기 없이 push).
- 20:45 진단: 계정당 평균 약 9분으로 예상(4~5분)보다 느리다. 원인은 연속 finish가 store lock을 5~10분 잡고, 그동안 수집기가 기다리는 것이다(워커가 즉시 재획득해 굶김).
  - 조치: finish-worker가 페이지 사이에 수집기가 살아 있으면 5초 양보한다(다음 워커 spawn부터 적용).
  - 근본 개선 후보: 수집 단계(Meta·raw·history)는 lock 밖에서, 입고만 lock 안에서 한다. finish가 history를 읽으므로 샌드박스 검증이 필요하다.
- **라운드 2026-10-29 완료**
  - 일정: 17:01 시작, 23:57 수집 50/50, 01:04 42페이지 finish 완료, 01:12 커밋 f5f5777, push 후 LIVE_BYTES_PASS(01:15).
  - 공개본: 3,652게시물·37,248에셋. 증명 파일은 `data/review/vlm/refresh_20261029_live.json`이다.
  - 수집 선행 반영(18:02) 이후 STOP은 0회였다. 총 약 8시간 15분으로, 초반 장애 대응 약 1시간이 포함됐다.
  - 병목은 Meta 간격(계정당 4~5분)과 finish의 store lock 공유(페이지당 5~8분)다. 판정은 페이지당 2~5분이다.
  - 다음 개선 후보: 수집 단계를 lock 밖에서 하기(history 동시 읽기 검증 필요), finish 단축(dry-run·apply 병합 C안).

## 2026-11-01 라운드: 캐러셀 수정 STOP 수정
- flonnii STOP "saved post asset IDs differ from Meta identity": 인플루언서가 저장된 캐러셀(18342554191248613)에서 이미지 2장 삭제(18→16). 기존 검사는 자식 ID 집합이 다르면 전부 오류.
- 수정(scripts/meta_forward_latest_lane.py split_page): 게시물 ID+시각이 같으면 같은 게시물 → 경계 인정, 삭제/추가는 data/processed/meta_known_post_drift.jsonl에 기록(히스토리·에셋 불변). 중복/빈 ID는 여전히 오류. audit_meta_forward_latest.py 체크도 갱신(기존 exact_limit_2·unchanged_shared_page_limit FAIL 2건은 원래부터).
- 복구: --recover-order-only-response(요청 없음)로 REQUESTING→READY, collect-round 재시작 → flonnii 1건 입고, 26/50 이어서 진행. 백업 scratchpad/orig_1101.
- 같은 날 jindamiin STOP은 Codex가 finish-queue 경로에서 data/review/vlm/ 를 빼먹은 것(실제 문제 아님).
- 11/01 라운드 결과: 50/50 수집·전 페이지 finish 완료, 릴리스 18d416a(2026-11-02 01:23 KST) push 완료(main==origin), LIVE_BYTES_PASS(data/review/vlm/refresh_20261101_live.json).
  커밋 메시지가 "2026-11-05"로 잘못 들어감: 내가 준 예시 프롬프트 날짜를 그대로 씀. push된 이력이라 정정 안 함(실제 라운드는 2026-11-01).
  → 다음엔 프롬프트에 실제 라운드 날짜를 미리 채워서 줄 것.

## 2026-11-04 라운드 (handoff/2026-11-04_round-and-cleanup/)
- 11/04 21시 시작 → 11/05 새벽 완료. 50/50, 릴리스 3f8d2e8, LIVE_BYTES_PASS(data/review/vlm/refresh_20261104_live.json). 공개 3,850게시물·39,270에셋.
- 장애 2건: DNS 실패→UNKNOWN_OUTCOME(복구 `--recover-not-sent`, 이후 DNS는 WAIT 5분×6), known 게시물 반응 CSV 덮어쓰기→signals 불일치(CSV 쓰기 철회, 반응 재관측은 `instagram_post_metric_observations.jsonl`에만; Snowflake 반응 컬럼=최신, 대시보드=최초).
- Snowflake round 동기화 SYNC 20261105_041724: POST 4,051·ITEM 157,580, METRICS_HISTORY≥2 161.
- B 정리(ahspirin 140·j876my 6게시물, 원본 1,446장): Meta 76회 필요 → 12_claude_prompt로 76회 상한·시범 2회 조건 승인안 작성(11/05).

- B 진행 중 base_fix STOP이 반복됐다(17·20). 사용자: "왜 자꾸 고치는건데? 문제의 원인을 해결해야".
  원인: B의 reviewed Base 743장은 전부 2026-09에 Base만 판정됐다(10/06~07 규칙과 v2 동시 판정 이전). 여기에 내가 "기존 Base 보존" 조건을 걸었다.
  → 21: 아직 커밋 안 한 B 이미지는 Base도 현행 규칙으로 다시 판정한다.
  **교훈: 예외를 하나씩 늘리지 말고, 반복 STOP이면 내가 건 조건부터 의심한다.**

- **B 완료(11/06 10:34, 31_codex_report)**: 146게시물·1,830장(직접 1,091/skip 739), Meta 77/77, 불확정 0, 체크 착장 12장 재확인(OP→SK,TO 9).
  Snowflake adhoc SYNCED: POST 4,051·ITEM 163,614(delete 209), labeling 0, URL 없는 확정 ITEM 0 (Claude 조회로 확인).
  finalize 교착(STORE_LOCK 안에서 sync→status) 수정 + 재실행 규칙을 "접속 전 중지면 미소비"로 일반화(30).
  B 게시물은 거의 다 8/3 이전이라 공개 범위 밖이다(Snowflake 조회 IS_RELEASED=false). 대시보드에는 거의 나오지 않고, 효과는 Snowflake 품질이다.
  다음 라운드 11/06: handoff/2026-11-06_round/01_claude_prompt.md. 라운드 먼저, 빈 Design Type 진단(읽기 전용, 표본 40장, 계획 후 STOP)은 그다음. 첫 정식 빌드에서 도식화 S3 catalog 유지 확인 포함.
  빈 Design Type: Codex 8,119 vs Claude Snowflake 12,970(핵심 7,344 ITEM/4,298장). 핵심 전부 재판정은 약 100시간이라 진단부터 한다.

## 다음 작업
- 다음 라운드 시작 전 status로 대기열·수집기 정리 상태 확인 후, 그날 날짜로 collect-round --round YYYY-MM-DD 프롬프트 작성. B 진행 중이면 먼저 B를 안전 지점에서 멈춘다.
- 선택 개선 후보(미착수): ① Meta 수집을 store lock 밖으로 ② finish dry-run+apply 통합.
- audit_meta_forward_latest.py의 exact_limit_2·unchanged_shared_page_limit FAIL은 page size 5 변경 이후 원래 상태(미정리).

## 빈 Design Type 파일럿 (2026-11-07, handoff/2026-11-06_round 13~19)
- scope `data/review/vlm/relabel_scopes/blank_core_20261107.json` 200장: 176장 v2 Base+Detail 전체 재판정 커밋, 24장/7게시물 보류(원피스 vs 상하의 등 Base 구조 모호).
- 근거 없는 빈 핵심 행 299→40, 불일치 61→6(보류분). 27장/시간.
- 공개 게시물이라 adhoc 불가(validate_rows 공개본 일치) → 다음 라운드 release+round sync에 포함. push 전 diff에 "파일럿 176장" 표기.
- 남은 후보: 9월 Base ~1,500장, 10월 Base(표본 먼저), Acc_etc(일괄 대상 아님), store 불일치 6,114장.
- 2026-11-08 라운드 배포(4713269): 3,941게시물/40,121자산, 파일럿 176장 공개. Snowflake POST 4,142 / ITEM 165,819(delete 865=파일럿 옛 인스턴스), 공개 핵심 빈 디자인 7,344→7,085.
- 2026-11-09 빈 디자인 9월 Base 후보(8/3+, 앞 5장) 소진: 파일럿+b1+b2+b3 = 650장 확인, 531 커밋, 119 보류(이미지 단위 보류는 05부터). b1~b3 355장은 다음 라운드에 공개.
- 1,689장은 캐러셀 5장 제한 전 수치였음(내가 "남은 1,100장"이라 잘못 안내). Snowflake(11/8 상태) 공개 핵심 빈 7,085행 중 6번째 이후 이미지가 4,375행(2,511장) — 정책상 라벨 금지 영역이라 사용자 결정 필요.
- 6번째 이후 사진(옛 게시물 legacy 라벨)은 ITEM 83,674행(50%)·15,261장·채운 핵심 43,764행 → 사용자 결정(11/09): 그대로 둠. 빈 디자인 행은 디자인 트렌드에 안 들어가므로 무해. 다시 제안하지 말 것.
- 11/09 이슈 디자인 4번째 탭 Attributes(아이템별 속성 비중+클릭 필터, 기존 3탭 유지) 로컬 완료(handoff/2026-11-09_attribute-breakdown 04), 미배포 → 다음 라운드 릴리스에 포함.
- 11/09 대기 순서(재부팅 예정): ① Attributes를 #contentFilterSummary 영역으로 이동·8열 소형 카드(handoff/2026-11-09_attribute-breakdown/07) → ② 11/09 라운드(handoff/2026-11-09_round/04: 11/08 live 증빙을 data/review/vlm/refresh_20261108_live.json으로 복사 후 collect-round). 시작 가드는 data/review/vlm/refresh_*_live.json만 읽음.
- 미리보기: outputs/attribute_breakdown_preview/pages_release 를 python -m http.server 8765 --bind 127.0.0.1 로 띄움(재부팅 시 꺼짐).

## 2026-11-09 라운드: 공개 Base overlay 문제 (05 STOP → 06)
- 50/50 수집·34페이지 완료 후 릴리스 전 STOP: 빈 디자인 b1~b3 355장 중 공개 Base 274장이 운영과 다름.
- 원인: update_trend_dashboard.ensure_asset_classifications에서 overlay(codex_visual_labels + data/review/agent_vlm_*_decisions.json)가 운영 Base를 덮음. 10월 이후 base_fix·TK→TO·B 재판정·relabel은 운영 Base만 고쳐 overlay가 낡음.
  전수: overlay 자산 41,351 중 3,109 불일치(relabel 441: 파일럿 158은 11/08에 이미 옛 Base로 공개됨, 그 밖 2,668 중 공개 범위 688+84).
- 06_claude_prompt: 운영 terminal 상태가 우선, overlay는 없음/pending만 채움 + integrity helper replay 맞춤 + 공개 전체 Base 대조 → push 전 보고 후 승인 대기.
- 07 승인(공개 Base 변경 2,814장, TK→TO 2,162) → c4a8a51 push. Pages deploy가 syncing_files 10분 timeout(GitHub 쪽 일시 장애) → 사용자가 Re-run 후 성공, live 3,993게시물/40,704자산 확인(11/10). gh CLI 없음: 재실행은 사용자가 Actions 화면에서.
- **11/09 라운드 완료(11/10 08:05)**: c4a8a51 LIVE_BYTES_PASS(data/review/vlm/refresh_20261109_live.json), Snowflake round SYNCED POST 4,194·ITEM 167,648(delete 1,564), METRICS_HISTORY≥2 340. 공개 Base 우선순위 수정(운영 terminal 우선)으로 overlay 낡음 문제 해소.
- **11/11 라운드 지시**: handoff/2026-11-11_round/01_claude_prompt.md (collect-round --round 2026-11-11, 가드 증빙 refresh_20261109_live.json 위치 OK, 검증 PASS면 승인 없이 push, live 증빙 refresh_20261111_live.json, 이후 round sync 1회).
- 11/12: 11/11 라운드 50/50·43패키지·+85게시물/+768자산 라벨 완료 후 03 STOP. 원인은 Claude 지시 오류("4개 탭"; Attributes는 11/09에 #contentFilterSummary로 이동해 현재 3탭+속성 영역이 정상). 04로 조건 정정·커밋/push부터 재개. 교훈: 릴리스 UI 게이트는 직전 릴리스와 HTML/CSS/JS 동일 여부로 쓰고, 기억으로 UI 구조를 적지 말 것.
- **11/13 라운드 완료(11/14 00:25, S3 단독 첫 라운드)**: 30패키지·503자산(직접 190), 로컬 커밋 d8e7211(push 없음), S3_LIVE_BYTES_PASS(refresh_20261113_s3_live.json), 공개 4,124게시물/41,975자산, Snowflake 20261114_002113 POST 4,325·ITEM 170,280, METRICS_HISTORY≥2 468. Claude 확인: live index = 로컬 해시 일치. 진행 중 Codex 멈춤 2회(백그라운드 wait 2h 방치, finish-queue 축약 경로 STOP) → AGENTS 규칙 보강. 내가 또 "4개 탭"이라 씀 — UI 게이트는 "직전 릴리스와 HTML/CSS/JS 동일"로 쓸 것. [[trend-s3-hosting]]
- **11/11 라운드 완료(11/12 06:13)**: 85e4e40 push, LIVE_BYTES_PASS(refresh_20261111_live.json), 공개 4,078게시물/41,472자산, Snowflake SYNCED 20261112_061012 POST 4,279·ITEM 169,134(delete 0), METRICS_HISTORY≥2 389. Claude 독립 확인: 원격 main·live index 해시 일치.
- **11/16 "nnnyr_ 10/30 멈춤" 신고 → 데이터 누락 아님**: S3 live에 11/2·11/10 게시물 있음. 원인은 UI. Attributes autoTarget(index.html `view()`: target 없으면 choices[0] 자동 선택)이 콘텐츠 목록을 그 아이템(nnnyr_은 Dress Shoes) 게시물로만 좁혀서, 13개 중 7개만 보임. ×로 해제하면 정상. 모든 계정·필터에 영향. 수정 여부는 사용자 결정 대기. 50계정 수집 기록은 11/13 라운드 50/50 DONE, 오류 없음(yjinpp 최신 공개 10/09는 Meta new=0).

## 2026-11-16 라운드 ~ 11/17 마무리 (세션 57a70d46)
- 11/16 라운드 완료. pages_release 커밋 1c56145, `refresh_20261116_s3_live.json`, Snowflake round POST 4,376·ITEM 171,399. nnnyr_ UI 수정(autoTarget이 목록을 좁히던 문제)도 함께 배포했다.
- 한글 근거 깨짐 보정 완료(handoff/2026-11-16_evidence-repair). 434자산을 보정했고 2자산은 제외했다. 이어서 제외 2자산은 판정부터 다시 했다(handoff/2026-11-17_two-asset-relabel).
  - jisoo39 piece_02: HD → TO
  - jisoo39 piece_06: 허리 묶음이라 삭제
  - ririri.xx: 재판정
- 11/17 보정 배포: pages_release f09b616(라운드 외), proof `fix_20261117_s3_live.json`. 라운드 가드는 refresh_*만 읽으므로 이 파일은 가드에 걸리지 않는다. Snowflake POST 4,376·ITEM 171,398, `??` 0행.
- 새 flow 기능: `detail-redo --amend --evidence-repair [--legacy-carousel]`, `detail-check/commit --skip-asset`, 명시 자산 scope(재분류·삭제 허용 item). 설명은 docs/VLM_FLOW.md에 있다.
- AGENTS 변경:
  - wait는 한 exec 셀 안에서 exec_command→write_stdin을 반복하고, `--max-seconds 240`으로 한다. exec_command가 30초에 끊기던 문제 때문이다. **다음 라운드에서 wait 1회가 호출 1번인지, 결과 유실이 0인지 Codex 세션 로그로 확인할 것.**
  - 근거만 보정할 때 판정 충돌이 나면 `--skip-asset`으로 제외하고 계속 진행한다.
- yjinpp: 10/09 이후 실제로 게시물이 없다(사용자가 직접 확인). 일단 유지하고, 나중에 제거를 검토한다.
- Codex 브라우저 연결: 사용자가 Codex와 직접 해결하기로 했다. Claude는 `~/.codex/browser/config.toml` 허용 목록에 static-dashff.fnf.co.kr만 추가했다. 참고로 OpenAI.CodexPrimaryRuntime 패키지가 NotAvailable 상태였다.
- 남은 일: 맥북 이전(보류), 다음 라운드(사용자 요청 시 시작). 로컬 저장소 최신 커밋은 df9e494, push 없음.

## 2026-11-20 라운드 시작 지시
- handoff/2026-11-20_round/01_claude_prompt.md 작성(collect-round --round 2026-11-20, 기준 공개본 f09b616 4,175게시물/42,588자산, UI 차이 0 게이트, wait 3회 측정).
- 11/20 WinError 3: registry_approval_20260924/node_modules junction이 사라진 codex-runtimes를 가리킴. 내가 "status 전용"이라 썼으나 실제로는 Meta preflight(require_meta_request_ready→classify_base_transactions rglob)에서도 써서 Codex STOP. Claude가 junction 삭제(대상 없음), 검사 PASS, 04_claude_prompt로 collect-round 재개 지시. 교훈: 오류를 "무해"라 쓰기 전 호출자 전부 grep.
- 11/20 비효율 점검: Codex base-prepare --all 8분 대기(마무리 worker 5.5분 + 수집기에 잠금 선점 2분), 셀 50초 폴링 13회. status도 STORE_LOCK이라 20~30초.
  - 잠금 없이 읽기는 불가: Windows에서 FILE_SHARE_DELETE로 열어도 os.replace가 WinError 5(실험 확인) → 감사된 writer들이 실패할 위험.
  - 대신 vlm_flow.py: prepare_base_packages() 분리, collect-round --run이 ADMITTED 직후 같은 잠금 안에서 base/ 생성(실패해도 수집 계속, lane_log base-prepared/base-prepare-failed). AGENTS step 2·VLM_FLOW 갱신, handoff 05. 테스트 tests 170+scripts 전부 OK(tests 일부는 PYTHONPATH="tests;." 필요).
  - 사용자 승인 후 03:27 UTC Meta 대기 구간에 옛 수집기(22988) 종료→collect-round 재기동(새 pid 35764, 24/50부터). handoff 06. taskkill 출력 cp949라 text=True 디코드 오류 주의. 첫 입고 후 _background.log에 base-prepared 줄 확인 필요.
- **11/20 라운드 DONE** (handoff/2026-11-20_round/07): 50/50, 47패키지, 공개 4,279게시물/43,696자산(+104/+1,108), pages_release b785b3b, refresh_20261120_s3_live.json PASS, Snowflake 20261120_174644 POST 4,480·ITEM 173,722, ?? 0. 재기동 후 base-prepare 0회(EXISTS 2회), wait 1호출/회 확인(첫 회만 6). Claude가 증빙 대조 완료.
- **11/22 라운드 DONE** (handoff/2026-11-22_round/02, 단일 보고서): 50/50, 30패키지, 공개 50계정/4,321게시물/44,114자산(+42/+418), pages_release a4b0fa8 clean, refresh_20261122_s3_live.json S3_LIVE_BYTES_PASS(커밋 일치), Snowflake 20261122_054913 SYNCED·PASS(POST 4,522·ITEM 174,572, delete 0, ?? 0), URL 200. 공식 템플릿 첫 적용, 실제 STOP 0회. 후속: cha_e_0 거울 사진 머리 소품 unresolved. Claude가 11/23 증빙 대조 완료.
