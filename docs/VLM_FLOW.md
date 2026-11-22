# VLM Flow — the only workflow (2026-10-05)

Codex looks at images and fills one JSON file per package. `scripts/vlm_flow.py`
does everything else with the existing, audited production helpers.

```text
collect ─▶ admit ─▶ base-prepare ─▶ [Codex fills base_task.json] ─▶ base-commit ─▶ archive
                                                                                     │
          status ◀── detail-commit ◀── [Codex fills semantic.json] ◀── detail-prepare ◀┘
```

Python: `C:\Users\AC1122\Desktop\FNF_DATA\venv_py311\Scripts\python.exe`, run from the
repository root. Below, `flow` means `<python> scripts\vlm_flow.py`.

## Commands

| Command | What it does | Writes production? |
|---|---|---|
| `flow status [--account A]` | Pending counts, open pages/packages, Meta wait, **`next`** action. Start every session here. | no |
| `flow collect --account A` | One Meta page (existing forward lane, all safety gates). New posts are admitted to the stores as pending automatically. Refuses while any in-scope Base/Detail work is pending. | yes (admission) |
| `flow collect --account A --since 2026-08-03` | NEW account (no history): one page newest-first via `meta_since_lane.py` (same safety gates); COMPLETE when a post older than the date appears; the account is then handed to the forward lane. | yes (admission) |
| `flow collect --account A` (refresh round) | Forward lane with `--new-round`: when the account's last forward round is COMPLETE, a new round starts from the current saved history and stops at the newest saved post. `data/review/vlm/REFRESH_QUEUE.txt` (`# round YYYY-MM-DD`, one account per line) drives `status`; after the last account, ONE release covers the round (user, 2026-10-22). | yes (admission) |
| `flow detail-redo <pkg> --amend --reason "..."` | Keep the previous Detail decision; `review_items.json` lists only items needing another look (confidence < 0.7, NOT_VISIBLE, missing required axes). | no (commit: yes) |
| `flow detail-redo <pkg> --amend --evidence-repair --reason "..."` | Evidence-only repair (2026-11-16): semantic `evidence`/`notes` replace the Base-projected visible/separation evidence and uncertainty notes; any decision change, remaining `??`/U+FFFD or empty evidence fails. With `--legacy-carousel` it reaches carousel 6+ assets that already have a production decision (never adds assets/items). `detail-check`/`detail-commit --skip-asset <id>` keeps an asset's production record byte-identical. Public release files carry no evidence fields; Snowflake ITEM does. **Only when the user asks.** | no (commit: yes) |
| `flow base-prepare --account A` | One Base package per admitted page: `data/review/vlm/<A>/p<page>_<run>/base/` | no |
| `flow base-check <pkg>` | Validates `base_task.json`, builds the exact candidate in memory. | no |
| `flow base-commit <pkg>` | check → lock → dry-run → apply → close (3 validators). Validator failure restores the stores automatically. | yes |
| `flow archive <unit>` | S3 source → plan → publish (exact originals, checksum + round-trip). | S3 + overlay |
| `flow detail-prepare --account A [--max-assets 60]` | Oldest Base-complete whole posts → `data/review/vlm/<A>/detail_<ts>/` | no |
| `flow detail-check <pkg>` | Compiles `semantic.json` with the proposal compiler + strict ontology validation + candidate build. | no |
| `flow detail-commit <pkg>` | Backup → write Detail + signals → 3 validators → restore on failure. | yes |
| `flow finish <unit>` | base-commit → archive → detail-prepare → detail-commit in one call (2026-10-23); stops before detail-commit if Detail is not fully prefilled. | yes |
| `flow collect-round [--round YYYY-MM-DD]` | Refresh round (2026-10-28): starts a detached collector that runs `collect` for every queued account until each is COMPLETE, sleeping through Meta pacing; returns at once. Unlike `collect` it does not wait for pending labeling. Any Meta/lane error stops it (state `data/review/vlm/_collect_round.json`). `--round` first starts the next weekly round: only when the current round is fully collected and its release commit is in `pages_release`; archives the queue and reorders the same accounts. | yes (admission) |
| `flow base-prepare --all` | `base-prepare` for every admitted page with pending Base. Since 2026-11-20 collect-round does this itself right after each admission (under the store lock it already holds); run it only when `next` asks. | no |
| `flow finish-queue <unit>` | Runs the JSON rules of base-check (no store build, so it never waits), then queues the unit; a detached worker runs `finish` for queued units one at a time. Prints the next unit to label. | yes (worker) |
| `flow finish-queue --resume` | After fixing a halted page (Detail review, JSON error): requeue it and restart the worker. | yes (worker) |
| `flow wait [--max-seconds 840]` | Blocks until there is a page to label, a halted page, a STOP, or the round is done; then prints `next`. Use instead of polling `status`. | no |
| `flow prune [--apply] [--keep-recent 10]` | Deletes production-store copies (backups/, legacy candidate/prestate copies) in terminal packages except the 10 newest; logs to `data/review/vlm/_pruned_store_copies.jsonl`. Runs automatically after base-commit, detail-commit and archive. | review copies only |
| `flow detail-rereview --account A [--max-assets 30]` | Legacy-lane (pre-10/05) Detail assets in the 8/3+ scope, oldest whole posts: pieces rebuilt from production Base (+ legacy Base package when it matches), `semantic.json` prefilled with the old decision, `review_items.json` lists known problems. Open EVERY image; commit overwrites only if the asset is unchanged since. **Only when the user asks.** | no (commit: yes) |
| `flow detail-redo <committed pkg> --reason "..."` | New package over the same assets (empty template). Its commit overwrites only those assets, and only if nothing else changed them since. Marks the old package `superseded_by.json`. **Only when the user asks.** | no (commit: yes) |
| `flow relabel-freeze --scope-id ID --approval <handoff> --report <handoff> --asset-id A [--asset-id B] --reason "..." [--remove-instance ITEM_ID]` | Freeze exact existing labeled images and optional authorized deletions, then `cleanup-relabel-prepare --scope <printed scope> --full-review-approval <handoff> --execution-report <handoff>` → fresh Base+Detail in `base_task.json` (retain original `item_ref`) → cleanup-check/cleanup-commit. Surviving IDs/Base keys stay fixed; other assets remain byte-equivalent. **Only when the user asks.** | no (commit: yes) |

Every command except `collect-round`, `finish-queue`, `wait`, `cleanup-finalize` holds `data/review/vlm/_store.lock`
while it runs; the worker and the round collector hold it per page. A command started while
another holds it prints `waiting for _store.lock (held by …)` and continues afterwards.
Background log: `data/review/vlm/_background.log`; queue: `data/review/vlm/_finish_queue.json`
(never edit either).

`cleanup-finalize` holds a separate cleanup-folder `_finalize.lock` for the job, rejecting
concurrent finalizers. It holds `_store.lock` only for preflight and state/result writes;
sync (including its child `status`) and Snowflake quality queries run outside that lock.

A `STOP:` line means nothing was committed (or the stores were restored).
`check` errors name the asset/item and the problem — fix the JSON and run again.

## Base task (`base_task.json`)

Carousel limit (user, 2026-10-23): only the first 5 images of a post (`asset_index` 0–4) are in
`base_task.json`. base-prepare keeps the rest in `manifest.json` with `carousel_skipped: true`;
base-commit records them as `skipped_carousel_limit` in Base and Detail (no labels, terminal).
They are still archived to S3 and shown on the site ("Not reviewed (first 5 only)"). Already
reviewed posts keep all their judgments.

Open every `image` once at full resolution. For each asset:

```json
{
  "asset_id": "17986847793114165",
  "status": "reviewed",
  "summary": "Single foreground woman, full length: grey zip sweatshirt, dark shorts, socks, cream lace-up shoes.",
  "exclusions": "Bag strap visible but bag body hidden — left unresolved.",
  "items": [
    {"subject": "subject_01", "region": "upper_body", "context": "worn", "item": "TR", "conf": 0.95,
     "evidence": "Central front zipper, sweatshirt fabric, long cuffed sleeves."},
    {"subject": "subject_01", "region": "image_left_foot", "context": "worn", "item": "DRESS SHOES", "conf": 0.95,
     "evidence": "Cream square-toed lace-up shoe on the left foot."},
    {"subject": "subject_01", "region": "image_right_foot", "context": "worn", "item": "DRESS SHOES", "conf": 0.95,
     "evidence": "Matching shoe on the right foot."}
  ],
  "unresolved": [
    {"subject": "subject_01", "region": "right_shoulder", "context": "carried",
     "evidence": "Thin black strap; bag body hidden.", "reason": "bag type not visible"}
  ]
}
```

- `status`: `reviewed` (≥1 item) or `reviewed_no_fashion` (no items).
- One row per **physical piece**: two shoes, two socks = two rows each.
- `item`: Base item key from `item_keys.json` in the package.
- Apparel only `worn`. ACC `worn` / `carried` / `held`. Sunglasses on the face (`worn` or `face_worn`).
- Not labeled: background, displayed, flat-laid, draped or tied garments.
- Code derives labels order, piece IDs, parent/mid category and the legacy decision file.

### Single pass (v2 packages, from 2026-10-06)

While the image is open, add Detail fields to each item row of `base_task.json`:

```json
{"subject": "subject_01", "region": "hips_and_upper_thighs", "context": "worn", "item": "SM",
 "conf": 0.95, "evidence": "Two short structured leg openings with folded hems.",
 "design": [["design_type.shorts.roll_up_shorts", 0.91]],
 "attrs": {"garment_length": [["garment_length.upper_thigh", 0.95]], "color_family": [["color_family.grey", 0.9]]},
 "d_evidence": ["Turned-up cuff visible at the hem; charcoal textured cloth."],
 "notes": []}
```

Allowed terms per item key: `data/review/vlm/_candidates/<KEY>.json` (`index.json` maps keys to
files). `base-check` validates the Detail fields with the same compiler/ontology rules, so
errors appear before the Base commit. After `base-commit` → `archive`, `detail-prepare`
copies them into `semantic.json` (`prefilled_from_base: N/N`) and you run `detail-commit`
directly. Verified by replaying kkyeongeun_ page 9: Detail records identical to production.

## Detail task (`semantic.json`) — v1 packages or manual fixes

Every `item_ref` is already listed. `items.json` gives the image, Base item, region and
Base evidence of each `item_ref`; `candidates.json` lists the allowed terms per Base item
(design types with definitions; `_single_value_axes` take one term).

```json
{"item_ref": "asset_17986847793114165_piece_02",
 "design": [["design_type.shorts.roll_up_shorts", 0.91]],
 "attrs": {"garment_length": [["garment_length.upper_thigh", 0.95]],
           "color_family": [["color_family.grey", 0.9]]},
 "evidence": ["Short legs end high on the thigh with a turned-up cuff."],
 "notes": []}
```

- Open each asset's image again before filling its items (Base notes are not enough for
  colour, material, collar, pocket, finish…).
- Confidence per term reflects visibility (e.g. 0.95 clearly visible, 0.7 partly hidden).
  If more than half of all confidences are the same value, detail-check rejects the file.
- At most one design type.  **Core categories (Outer, Inner, Bottom, Shoes, Bag, Headwear)
  must get one whenever construction is visible** — choose the closest term with a lower
  confidence rather than leaving it empty.  Empty only with a note `NOT_VISIBLE: <reason>`.
  Outer/Inner/Bottom need ≥ 2 attribute axes.  Checks reject violations and any package whose
  core Design Type rate is < 60 % (the first single-reviewer week fell to 41–67 % against a
  75–85 % two-reviewer baseline; user flagged it on 2026-10-06).
- Design type confidence < 0.6 is rejected (use `NOT_VISIBLE:`); 0.6–0.69 needs a note
  `DECIDING: <visible feature>`. Hidden distinguishing feature → generic term (2026-10-06 audit:
  35 % of < 0.7 design types were right, 40 % were guesses on barely visible pieces).
  A NOT_VISIBLE piece with no design type is exempt from required axes and the core rate.
- Only terms listed for that Base item. Length/fit/material/colour stay on attribute axes.
- At least one `evidence` sentence per item. Do not add or remove keys or item_refs.

### Correcting a wrong Base item key (`base_fix`, 2026-10-06)

A Design Type routes to one Base item. If the visible construction belongs to another Base item
(detail-check: `canonical route JP differs from Base JK`), add to that item in `semantic.json`:

```json
"base_fix": "JP",
"notes": ["BASE_FIX: asymmetric zip, snap front, stand collar — rider jacket, not a blazer"]
```

detail-check validates the key and the worn/carried context; detail-commit writes the corrected
Base labels together with Detail and signals (same backup/restore), records `base_fixes.json` in
the package and `data/review/vlm/base_fixes_registry.json`, which later prepares/redos honour.

## Order and gates

1. Finish the open page: Base → archive → Detail (status shows it).
2. `collect` only when status shows no pending work and the user asked for collection.
   Refresh rounds use `collect-round` instead, which may run while pages are being labeled.
3. Meta pacing, cursors, usage limits and lock are enforced by the existing lane; a
   `WAIT_GATE` means try later, never edit state files.
   Posts per request are staged automatically (user-approved 2026-10-06): start 3; after 3 full
   pages with a total_time increase ≤10 % each, go to 5 (hard ceiling). An increase >10 % or
   usage ≥50 % steps back one size and never retries the larger size. State:
   `data/processed/meta_page_size_trial.json` (shown in `status`). Never edit it.
4. Scope is posts on/after 2026-08-03 KST. Older pending (deferred) stays untouched.

## When to stop and ask the user

- `STOP` that is not about your JSON (validator, Meta, S3, lock, "old-lane transaction open").
- `RESTORE_FAILED` in a commit report (should not happen; do nothing else).
- Release / local-original cleanup / account changes — only on explicit request.

## Release (only when the user asks)

```text
<python> update_trend_dashboard.py --dashboard-only
<python> scripts\build_github_pages_release.py
<python> scripts\validate_github_pages_release.py pages_release\index.html
git -C pages_release diff --stat
git -C pages_release add -A
git -C pages_release commit -m "<msg>"
git -C pages_release rev-parse HEAD
<python> scripts\publish_s3_site_release.py --commit <full local commit>
<python> scripts\verify_s3_site_live_release.py --commit <full local commit> --output data\review\vlm\refresh_<round YYYYMMDD>_s3_live.json
```

Since 2026-11-13, the canonical public URL is
`https://static-dashff.fnf.co.kr/mlb_ax/trend_dashboard/site/index.html`.
Show the user the diff summary before publication. `pages_release` is local Git history
for release identity and rollback; do not push it to GitHub. The one-time legacy Pages
redirect is isolated from this local release branch.

For refresh rounds, replace `<round YYYYMMDD>` with the collection round date (for example,
`refresh_20261113_s3_live.json`). The next-round release guard reads evidence from
`data/review/vlm/refresh_*_live.json`; S3 proofs use `S3_LIVE_BYTES_PASS` and bind the
local commit, complete report, HTML and every data file. Existing Pages `LIVE_BYTES_PASS`
proofs remain valid historical evidence and must not be edited or regenerated.

Since 2026-10-07 the release is split: `index.html` (page + small manifest) and `data/*.json`
(core + one file per month, content-hashed names). `git add -A` picks up new and removed data files;
validate and live-verify check every data file against the local committed `release_report.json`.
Only listed `data/*.json` and `index.html` are published, data first and HTML last.
Data is immutable for one year; HTML uses no-cache. Old S3 objects are retained.
No invalidation is requested: publication checks that the shared CloudFront policy still
has Min/Default/Max TTL 0. A policy change, SSO, upload or verification failure is STOP.
Do not retry or roll back an already completed release/Snowflake step automatically.

For a refresh round, after live verify succeeds, run
`<python> scripts\sync_trend_snowflake.py --kind round --round <YYYY-MM-DD>` once
(use the collection round date). Report a Snowflake STOP; it does not roll back the public release.

## Approved one-off historical cleanup (2026-11-05)

`handoff/2026-11-04_round-and-cleanup/12_claude_prompt.md` authorizes only the frozen
ahspirin/j876my target IDs. These commands do not change the normal collection or release scope:

```text
flow cleanup-init                         # once; freezes scope and persistent request counter
flow cleanup-archive --slot retained      # 27 originals, prior manifest SHA/size required
flow cleanup-consume-slot0                # 15: evidence-checked consumed HTTP-200 call, count stays 1
flow cleanup-recover --slot 0r            # replacement pilot: ahspirin archived page 47
flow cleanup-archive --slot 0r            # existing S3 checksum + round-trip verification
flow cleanup-recover --slot 1             # pilot: j876my archived page 17, after WAIT_GATE
flow cleanup-archive --slot 1
flow cleanup-recover --slot N             # slots 2..75 only after both pilots are archived
flow cleanup-archive --slot N
flow cleanup-prepare                      # one ready post, including reviewed Base images 6+
flow cleanup-relabel-prepare               # user 23 approval: only the named completed sixteen
flow cleanup-check <package>              # fill base_task.json, same visual/ontology rules
flow cleanup-commit <package>             # scope check, backup, validators, restore on failure
flow cleanup-finalize                     # only after all work; adhoc sync once + DB quality counts
```

15 approves a maximum of 77 metadata requests, including the consumed original call and
the two successful pilots. The frozen target plan still contains exactly 76 pages.
HTTP-200 body bytes are saved first to `slot_<slot>.response.json` in the cleanup folder.
Later stages resume from this file without another Meta request; raw responses are never
copied into handoff reports. Attempted slots without a body cannot be replayed.
WAIT_GATE sends no request; wait until its timestamp. A pilot identity/order mismatch stops
before downloads. Later uncertain assets remain unchanged and are reported individually;
more than 5% of 1,419 requested originals stops the cleanup. No alternate images are used.
Only pending Base images 6+ may be skipped. Under 21, every uncommitted B direct-review
image receives fresh Base and Detail judgments together using current v2 rules. This includes
the 482 reviewed Base images 6+; their legacy keys do not constrain the new inventory.
Use the newly judged Base key directly, without `base_fix`. The earlier source-inventory
freeze and cleanup Base-preservation check are removed. General Detail-lane base_fix support
is unchanged. No correction-count or percentage cap applies to this fresh review.
The frozen scope, production preimage checks, IDs, pending-carousel skips, completed-package
protection and exact preservation outside the target remain enforced. All three validators
and store backups/restoration remain mandatory.
The helper writes `base_relabel_diff.json` per checked/committed package, recording previous
and new Base keys and statuses. Summary patterns count changed key sets per image; multiple
added/removed keys are kept together rather than inventing physical-item pairings. The
decrease count compares unique Base item_labels, since legacy Base stores no physical-item
inventory. It is reported for review and does not stop a commit. Completed packages are not
replayed. The user's 23 approval adds one exception: the sixteen assets of ahspirin post
18066939302667458 are freshly judged in its `relabel_20261105` child package. The helper
pins the original committed report and the current production preimages; it preserves the
original package and rejects other posts/assets, stale production, and a second commit.
Only those sixteen existing Detail inventories can be replaced inside the same validated
backup/restore transaction. Finalization requires this approved relabel to be committed
and aggregates its audit together with other new cleanup audit records.
Under 30, finalization preserves `sync_attempts` history and decides replay from the last
unique sync report. Only proved pre-connect STOP/WAIT with zero upserts/deletes is replayable.
Connected failures and absent/ambiguous evidence block replay; a known SYNCED result is never
loaded again (only unfinished read-only quality checks may resume). Legacy FLOW_STATUS_FAILED
with zero mutations proves a pre-connect stop without a `connected` field. Each command
invocation attempts at most one sync and reports any new STOP without automatically retrying.
The store validator has no exception. No release is performed. New rounds are blocked while
the cleanup is active. Other Meta/S3/lock/validator STOP conditions remain unchanged.

## What changed vs. the old lanes

| Old (until 2026-10-05) | Now |
|---|---|
| Proposal worker + root re-review of every original | One reviewer, one pass |
| Independent audit agent, pin maps, assertion scripts per package | `check` (deterministic) + 3 production validators |
| 45–70 files per package, hand-written lock/arm/dry/apply/close | 4–8 files; the runner writes lock/dry/apply/close |
| Byte-exact compatibility repairs (CRLF, optional keys) | Code generates every derived file |
| 1.4 MB of startup reading | `AGENTS.md` + this file + `status` |

Base packages are fully compatible with the old gate, the S3 lane and the release
builder (verified by replaying kkyeongeun_ page 9: Base and Detail stores identical
to production except timestamps). Old docs: `docs/archive/legacy_20261005/`.
