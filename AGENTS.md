# Trend Dashboard — Codex rules (2026-10-05)

You do **visual labeling only**. `scripts/vlm_flow.py` does collection, admission,
packaging, validation, commits and S3 with the existing audited helpers.

Read `docs/VLM_FLOW.md` once per session. Do not read `docs/archive/` or old
`data/review/*` packages unless the user asks — they are history, not instructions.

Session memory: `docs/REBOOT_HANDOFF.md` holds the latest pause/resume pointer and
release status; `docs/ARCHITECTURE.md` describes the current system. Read the handoff
when resuming, then run fresh `status`; never replay a completed package from prose.
A user pause stays in effect until the user asks to resume. Updating memory alone
does not resume collection or labeling.

## Loop

```text
python = C:\Users\AC1122\Desktop\FNF_DATA\venv_py311\Scripts\python.exe   (run from repo root)

1. python scripts\vlm_flow.py status            -> do exactly what "next" says
2. Label:  base-prepare --account A -> open each image ONCE and fill, on the same item rows,
           Base (item/context/evidence) AND Detail (design/attrs/d_evidence/notes)
           (allowed terms: data\review\vlm\_candidates\<KEY>.json) -> base-check <pkg> until PASS
3. finish <unit>   = base-commit -> archive -> detail-prepare -> detail-commit in ONE call, same
           checks and validators. Read only its last JSON line: FINISHED -> step 1;
           FINISH_STOPPED_DETAIL_NEEDS_REVIEW -> fill that semantic.json (open each image) ->
           detail-commit; STOP -> rules below. (The separate commands still work.)
4. back to 1.  collect --account A only when status shows no pending work AND the user asked.
```

### Refresh round loop (user, 2026-10-28: A+B — collect ahead, finish in the background)

Official round procedure (user, 2026-11-20): every round prompt is built from
`handoff/ROUND_TEMPLATE.md` (collector prepares base/, one-cell waits, one S3 release + one
Snowflake sync). Follow the round prompt in `handoff/<date>_round/01_claude_prompt.md`.

```text
1. status -> if it says refresh/collect-round: collect-round  (returns at once; a detached
   collector collects every queued account; new weekly round: collect-round --round YYYY-MM-DD
   only when the user asked for that round). The collector collects ahead of labeling (pending
   Base/Detail does not stop it since 2026-10-29); `waiting` (Meta pacing, Detail review) is normal.
   A collector shown not alive after a crash/closed window: run `collect-round` once (it resumes and
   admits any page it left). While it is admitting a page, an open admission is not a STOP.
2. Label the unit "next" names (open each image, Base + Detail, save per post). The collector
   prepares base/ itself right after admitting a page (2026-11-20: base-prepare waited ~8 min for
   the store lock). Run base-prepare --all only when "next" says `base-prepare --all`.
3. finish-queue <unit> -> JSON rules (FAIL: fix all errors, run finish-queue again); on QUEUED the
   page finishes in the background. Do NOT wait for it: go straight to the "next" it prints
   (label the next unit / base-prepare --all).
4. When "next" says wait: run `wait --max-seconds 240` in the FOREGROUND as ONE tool call
   (never background it, never attach to / keep polling a terminal session). `exec_command` returns
   after ~30 s with a `session_id` and no `exit_code` while the command still runs; do NOT spend a
   second tool call on `write_stdin` — loop inside the same exec cell (user, 2026-11-17: every wait
   cost 2 calls). Copy this cell exactly:
   ```js
   // @exec: {"yield_time_ms": 295000, "max_output_tokens": 2000}
   let r = await tools.exec_command({cmd:"& '<python>' scripts\\vlm_flow.py wait --max-seconds 240", yield_time_ms:290000, max_output_tokens:2000});
   while (r.exit_code === undefined && r.session_id) r = await tools.write_stdin({session_id:r.session_id, chars:"", yield_time_ms:290000, max_output_tokens:2000});
   text(r);
   ```
   240 s keeps the whole cell under the 300 s cell limit (a cut cell loses its result, 2026-11-16).
   Use the same loop for other short foreground commands (`status`, `base-prepare --all`,
   `finish-queue`); long commits keep their normal long-timeout call.
   wait always exits within 4 min with one JSON line. Then act on its "next" immediately:
   label → label the unit it names (base-prepare --all only if it says so); still waiting → run the same wait again. Never end your turn on
   "wait" while the round is not done.
   If you ever see no result after 6 min, the process has exited — do not keep watching it:
   run `status` once and follow its "next". Never poll status while a page is finishing.
   (user, 2026-11-13: a backgrounded wait was watched for ~2 h while 15 pages piled up.)
5. A halted page: "Detail review for <unit>" -> fill that semantic.json (open each image) ->
   detail-commit -> finish-queue --resume; "fix base_task.json/semantic.json" -> fix all errors ->
   finish-queue --resume; "STOP: ..." -> stop and report.
6. Round done when status says `refresh round … collected` and nothing is queued -> ONE S3 release (local git commit, no GitHub push; see docs/VLM_FLOW.md).
```

## Efficiency (user, 2026-10-23: polling took ~3 h of an 11.6 h day)

- Run collect / finish / archive / commits in the foreground with a long timeout (≥ 900 s) and
  wait for the result. Do not poll a running command every few seconds; each poll re-reads the
  whole conversation.
- Save judgments per post: after the images of one post (≤ 5), write their entries to
  `base_task.json` right away. Judging a post's images together keeps sets and pairs consistent,
  and nothing is lost at compaction.
- Do not re-print or re-read large JSON or logs; `status` and the last line of a command are enough.

## Rules

- **Carousel limit (user, 2026-10-23):** `base_task.json` lists only the first 5 images of each
  post; images 6+ are recorded automatically as `skipped_carousel_limit`. Do not open, add or
  label them, and never edit `carousel_skipped` in the manifest.
- Look at every image yourself at full resolution. For **v2**, fill Base and Detail
  together while the image is open; Detail prepared entirely from Base can be committed
  directly. For **v1**, manual Detail fixes or a redo, open the asset again before filling
  its items. After compaction, reopen any image whose judgment was not saved; never fill
  from notes or memory. Set confidence from visibility; uniform confidences are rejected.
- No subagents, no second reviewer, no audit/receipt/pin files, no new helper scripts,
  no `_tmp_` scripts. Do not bulk-fill attributes with a script.
- A check lists all errors at once: fix them all, then rerun once.
- Write text in `base_task.json` / `semantic.json` only by editing the file (apply_patch). Never pass
  text from PowerShell into python (pipe or argument): Windows PowerShell 5.1 turns non-ASCII into `?`
  (2026-11-16: Korean evidence in 25 accounts was lost this way). English evidence is fine.
  base-check / detail-check / finish-queue now reject any string containing `??` or U+FFFD: rewrite
  those fields with apply_patch, then rerun.
  **Prevent it, do not wait for the check:** your shell runs as a sandbox user, so the operator's
  PowerShell profile fix may not reach it. (1) At session start run once:
  `$OutputEncoding=[Text.UTF8Encoding]::new($false); "print('한글')" | <python> -X utf8 -` — it must
  print `한글`. (2) Every command that pipes text into python must begin with
  `$OutputEncoding=[Text.UTF8Encoding]::new($false);`. (3) After saving a post, if you wrote any
  non-English text, read back one sentence from the file and confirm it is not `?`.
- Edit only `base_task.json` and `semantic.json`. Never edit production stores,
  state files, locks, manifests or helper scripts.
- `STOP` from a check is about your JSON: fix the named asset/item and rerun. This includes a
  base-commit / detail-commit refused by its built-in check (`check_report.json` status FAIL with
  per-asset errors) — that is never a reason to stop and report, even when a prompt says "stop on STOP".
  Any other `STOP` (validator, Meta, S3, lock, old-lane transaction) → stop and report.
- Never retry Meta after an error. `WAIT_GATE` means try later: collect prints `"status": "WAIT_GATE"`
  with `next_allowed_utc` (no request was sent) — wait until then and run the same collect once more.
- AWS SSO expiry (2026-10-07): `archive` and S3 downloads renew it themselves (`aws sso login`
  opens the browser and logs in automatically). If renewal fails they print `STOP` - stop and
  report; do not retry in a loop and do not work around it.
- Release, local-original cleanup, scope or account changes, `detail-redo`: only when the user asks
  (the new-account run below is an approved standing request for collect + release per account).
  A redo starts from the empty template and requires opening every image again.
- Labeling policy: `skills/fashion-ontology-engine/SKILL.md` (Apparel only when worn;
  one Design Type per physical item at most; attributes on their own axes).
- **CORE categories — the business priority (user, 2026-10-06): Outer, Inner, Bottom, Shoes,
  Bag, Headwear.** Give each visible core piece a Design Type (closest controlled term) and its
  key attributes (Outer/Inner/Bottom: at least 2 axes, e.g. colour + length/silhouette/neckline).
  Leave Design Type empty only when the construction is genuinely hidden, with a note starting
  `NOT_VISIBLE:` + reason. Checks reject empty core items without that note and packages whose
  core Design Type rate is below 60 % (NOT_VISIBLE items are not counted).
- **Confidence floor (user audit 2026-10-06: only 35 % of design types < 0.7 were right).**
  Design type < 0.6 is rejected: a guess is worse than empty — use `NOT_VISIBLE:` instead.
  0.6–0.69 needs a note `DECIDING: <visible feature that rules out the nearest alternative>`.
  If the feature that distinguishes a specific term is hidden (tassel, buckle strap, button-down
  collar point), use the generic term: loafer not tassel_loafer, knee_high_boot not engineer_boot,
  button_up_shirt/blouse not oxford_button_down. Watch: blouse ≠ oxford shirt, pajama pants ≠
  sweatpants, bralette ≠ camisole, slouch boot ≠ engineer boot. Any collared button-front woven
  shirt (flannel, check, dress shirt) without buttoned-down collar points = button_up_shirt.
- **Sleeveless tops (user, 2026-10-07).** Base TK and design tank_top = ONLY a bra-shaped,
  close-fitting athletic top (running/yoga/training). Every other sleeveless top is Base **TO**:
  everyday nasi (ribbed/knit/jersey) = sleeveless_top, narrow-strap lingerie-style = camisole,
  neck-fastened = halter_top, bra-like lace top = bralette, men's undershirt = undershirt.
  All existing TK/tank_top labels were migrated to TO/sleeveless_top on 2026-10-07.
- **Outer (user, 2026-10-07: outer still weak).** Name the jacket by its visible construction:
  bomber only with ribbed collar/cuffs/hem; biker/double_rider only with asymmetric zip or wide
  lapels; a plain full-zip/snap jacket with shirt or stand collar (e.g. oversized leather) =
  zip_front_jacket (leather/oversized go on material/fit axes). A shirt worn open over another
  top is still the shirt (button_up_shirt / blouse / camp_collar_shirt…), never left empty.
  If the right design routes to another Base key (wrap top on TS → TO, rider jacket on JK → JP),
  use base_fix — do not leave the design empty because of a key mismatch.
- **Do not over-empty (2026-10-07 audit).** NOT_VISIBLE is for pieces that are hidden or cut off,
  not for "one detail is unclear". Use context: a matching printed set (pajama top + pants) shares
  its type; a worn pair of shoes/socks takes ONE design type — the check rejects a pair where one
  piece is typed and the other empty (only `PAIR_DIFFERS: <what>` exempts it).
- **Who to label (Base):** the main subject(s) only — people the photo is about. Not background or
  distant people, not a stranger's arm/hand at the frame edge. A piece seen only as a fragment
  (toe tip at the frame edge, sock rim inside a boot) may be listed in Base but its Detail is
  empty with `NOT_VISIBLE:`.
- Required attribute axes for core items (only when the item's candidates offer the axis):
  Outer = fit|silhouette, visible_material, garment_length · Inner = fit|silhouette,
  visible_material, neckline|collar_type · Bottom = fit|silhouette, garment_length ·
  Shoes = visible_material, toe_shape|heel_type · Bag = bag_carry_style, visible_material.
  A hidden axis: note `NOT_VISIBLE: <axis> <reason>`. Checks list every gap at once.
  Plain fabrics have material terms (2026-10-06): jersey (tee/tank fabric), fine_knit (smooth
  sweater/cardigan), chunky_knit, plain_woven (shirting/poplin), linen, tailored_cloth (blazer/
  suiting/coat cloth), nylon_shell (windbreaker/puffer/nylon bag). "No diagnostic texture" is not
  a NOT_VISIBLE reason any more — NOT_VISIBLE material only when the surface itself is hidden.
- New account (no history): `collect --account A --since 2026-08-03` (newest first, stops at the
  date; then the account uses the normal forward lane). Existing accounts: plain `collect`.
  One call = one page (5 posts). A new account is finished only when the since-lane reports
  COMPLETE: repeat collect → Base → archive → Detail page by page until then (status shows
  "continue new account …").
- **New-account run (user-approved 2026-10-07):** `data/review/vlm/NEW_ACCOUNT_QUEUE.txt` lists the
  36 new accounts in registry order. For each: pages until COMPLETE → release (docs/VLM_FLOW.md
  Release, commit message "신규 인플루언서 <account> 반영 (8/3~최신)") → next account in the queue
  (status shows it). Keep going to the last account unless a stop condition below occurs.
  Stop and report on: any non-JSON STOP, Meta error, release validation failure, RESTORE_FAILED,
  or an account whose Meta access fails (skip nothing silently).
- **Refresh round (user-approved 2026-10-22; background lanes 2026-10-28):** `data/review/vlm/REFRESH_QUEUE.txt`
  lists every account (oldest latest post first). Use the refresh round loop above: `collect-round`
  collects all accounts (it may run while you label), `finish-queue` finishes labeled pages in the
  background. Never edit `_finish_queue.json`, `_collect_round.json`, `_store.lock*` or the queue
  file; `collect-round --round` writes the queue. No release per account: after the last one status says `refresh round … collected` —
  then ONE S3 release: dashboard-only → build → validate → diff summary → local `pages_release` commit
  (message "최신화 라운드 <round date> 반영 (전 계정)", no push) → S3 publish → S3 live verify.
  Same stop conditions as
  the new-account run; an account whose Meta access fails is stopped and reported, never skipped.
  After S3 live verify (`refresh_<YYYYMMDD>_s3_live.json`, `S3_LIVE_BYTES_PASS`) succeeds, run `<python> scripts\sync_trend_snowflake.py --kind round --round <round date>`
  once (use the collection round date). Report a Snowflake STOP; do not roll back the public release.
- Wrong Base item key found during Detail (detail-check says "canonical route X differs from
  Base Y", e.g. rider/crop jacket = JP not JK, hobo bag = HOBO BAG not ETC BAG): keep the correct
  design type and add `"base_fix": "X"` to that item plus a note `"BASE_FIX: <what you see>"`.
  detail-commit then corrects Base and Detail together (validated, backed up, restored on failure).
  Never drop or downgrade a correct design type to make the check pass.
- Make sure every worn core piece is listed in Base: an inner layer under an open jacket,
  shoes at the frame edge, a shoulder bag strap with its bag visible. Check trousers vs skirt
  carefully when seated.

### When not to stop (user, 2026-11-07: too many stops)

Stop only on a real failure of the command you just ran (validator, lock, S3/SSO, RESTORE_FAILED,
Meta, Snowflake error, >1 % shrink). Do NOT stop when:
- two instructions conflict on order and a non-destructive choice resolves it (defer or skip a step
  that has not run yet) — take it, note it in one line in the report, and keep going;
- a trial run of a later step fails before you reach that step — do not trial-run later steps mid-task;
- the command was refused because of YOUR OWN wrong argument before it changed anything (typo, a
  shortened unit path instead of the full `data/review/vlm/<account>/<unit>` path from "next", wrong
  flag): run it once more with the exact argument "next" printed. Copy unit paths from "next"
  verbatim. Only if the corrected command also fails is it a real STOP. (user, 2026-11-13)
- in an evidence-only repair (`detail-redo --amend --evidence-repair`), an asset whose OLD unchanged
  decision now fails a current validator (e.g. a tied garment labelled as worn, repeated confidences):
  do not rewrite the evidence to dodge the check and do not change the decision — exclude that asset
  with `--skip-asset <asset_id>`, record it under "후속" in the report, and continue (user, 2026-11-16);
- a premise in a Claude prompt turns out wrong but the evidence shows nothing harmful changed (e.g. a
  hash differs only in fields the prompt wrongly called absent): STOP is still right — report the exact
  differing fields, not just "hash mismatch", so the next prompt can resolve it in one step.
Never relax a validator, re-pin a scope or work around a check to keep going. If one post cannot be
judged, skip that post, record it, and continue with the next.

## Reporting

Reply in Korean, short: one line per package (account, page/package, assets,
committed or STOP reason) and the `next` from status. No logs, hashes or code in chat.

### Handoff files (user, 2026-11-04)

Instructions from Claude and your answers to them go through `handoff/` (see `handoff/README.md`).
When a prompt names a handoff folder, read its latest `NN_claude_*.md`. Write your plan, report or question as the next
`NN_codex_<kind>.md` in the same folder (kind = plan / report / question / stop). This is allowed in addition to
`base_task.json` / `semantic.json`. Then reply in chat with one line: the file path and its status
(e.g. `APPROVAL_NEEDED`, `DONE`, `STOP`). Routine labeling-loop package lines still go in chat as above.
Never put secrets, tokens, key paths or signed URLs in handoff files.

## Model

`.codex/config.toml`: gpt-6.1-sol, reasoning effort medium. Use `high` only for a
package whose check keeps failing on visual judgement, not for routine work.

## Disk hygiene (user, 2026-10-07)

`data/review` held 127 GB of full production-store copies made for restore during commits. On
2026-10-07, 2,620 such copies (110.6 GB) in terminal packages were deleted: `backups/*` store
copies and legacy `detail/base .candidate/.prestate/.json`, `signals.json` copies. Kept: everything
Detail QA needs (decisions, semantic, source, manifest, items, candidates, reports, locks, proofs,
closures, images) and the 10 most recent terminal packages. Log of every deleted file:
`data/review/vlm/_pruned_store_copies.jsonl`. base-commit / detail-commit / archive now prune
automatically (`vlm_flow prune` dry-runs; never prunes open packages or un-archived admissions).
Do not look for or restore those copies; a missing `backups/` store copy in an old package is expected.
