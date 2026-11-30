# Facilitator guide — Opening, Part 1, Part 2

Dated 2026-10-29; documentation revised 2026-12-01 · R4 + UMRS tutorial · EN ([日本語](../ja/03-facilitator-guide.md))

The core dry run and its client/workflow fixes extend through **2026-11-23**. The multilingual image and offline Japanese smoke test were separately verified on **2026-11-30**. The December documentation revision adds operational corrections; it does not claim another full Parts 1–2 walk-through after 2026-11-23.

**Outcome:** scientists complete the labs, can see what the model, agent, and harness each do, and leave with reproducible outputs. This runbook covers preparation, timing, checkpoints, and recovery. Use slide speaker notes for the talk track, `docs/tutorial/data/README.md` for the full answer key, and `docs/tutorial/tasks/eikonal/README.md` for task notes. The seismic first-arrival case replaced the typhoon case on 2026-10-27.

Attendees work in the R4 console (`r4`): use a slash command, then a chat request, then `!<command>` for short shell output or `/term` + `/term share` for long/interactive output. A plain terminal is used for the documented `./r4-local` lifecycle/check commands (`up`, `status`, `doctor`, `check --tutorial`, and `down`) and the handbook's console-free fallbacks, not only startup and diagnostics. The attendee [console quick reference](01-part1-labs.md#console-quick-reference) is at the **end** of Part 1.

## Before the session

### Complete the minimum preparation

- [ ] About two weeks ahead, send [pre-work](00-prework.md) with its bracketed fields filled. Follow the kit's [hand-off schedule](../kit/README.md#follow-the-hand-off-schedule)—T−28, T−24, T−17, T−15, T−5, and T−3 are the synchronization points; the kit holds the detailed owners and actions.
- [ ] Fill the support/contact and deadline placeholders (`<CONTACT>`, `<REPLY_BY>`, `<REPORT_BY>`, and `<REVIEW_BY>` where used). Prepare **both** `<SUPPORT_OR_CONTACT_URL>` and `<SURVEY_URL>`, test them, and make them available at the opening. Put the support link and closing survey link on slide 53 or in the closing handout if the deck is awaiting synchronization.
- [ ] Fill slide 1's event line. Insert official FugakuNext slides using official RIKEN / R-CCS material only. **Deck synchronization is a preparation gate:** after inserting slides or changing shared commands/timings, rebuild and check the decks, update every shifted number in the timings below, the lecture cut on slide 55, and speaker notes such as “slides 12–31” and “slide 42”. Until the deck editor synchronizes a discrepancy, the attendee handbook and this guide's commands are authoritative; record the discrepancy rather than improvising a third version.
- [ ] Prepare a USB/local-registry mirror with the container images, model, `docs/tutorial/`, and wheels for matplotlib, pandas, and numba; numba is the most likely to fail on a venue network or unusual platform. Include `data/synthetic-kii`, but no ISC data; the repository keeps none (maintainer decision, 2026-10-27).
- [ ] Record the guided task, Lab 1.3, Lab 1.4 A–E, Lab 1.5, and the Lab 2.2 run for a slow network or model.
- [ ] Choose and test the Lab 2.4 shared skill repository: `!r4 skill github install <owner>/<repo>/skills/<name>`.
- [ ] On one fresh machine per OS class offered, rehearse all of Parts 1–2 in the console. Plan §7 requires two rehearsals, one with a fresh user. Confirm the console starts through bun or `r4 tui install`; without either it falls back to a line interface without panes.
- [ ] Rehearse on the stand-alone image re-pinned on 2026-11-23 to r4 `ab208fda` and umrs `cf437b53` (`deploy/standalone/compose.yaml` pins the digest). Check `docker images` / `podman images`: do not use the older `ai4s-standalone-umrs:latest` (umrs `cdb047a8`), which hides Part 2 workflow-version failures. Only for an intentional rebuild of an old local image, run `STANDALONE_BUILD=1 STANDALONE_ENGINE=<docker|podman> STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up`.
- [ ] Update the client with `git pull` and `uv sync --all-packages --extra client --inexact && make tui-deps`; then run `git pull` and `STANDALONE_ENGINE=<docker|podman> STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up` to obtain the published server image. Reuse that full profile on every restart. The dev profile mounts `umrs/src` over the image, so an old image can leave `rag` restarting. Old-server symptoms are `rag bulk-upload` returning `500`, a second run of an unchanged workflow version failing, and failed runs being retried.

### Test the venue and critical labs

1. On the venue Wi-Fi, on the same weekday if possible, configure `/web`, then run:
   ```console
   !.venv/bin/python docs/tutorial/tasks/eikonal/fetch_isc_picks.py --event 621611300 --out docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03
   ```
   Require `25 stations within 2.5°; farthest JHT at 268 km`. If `www.isc.ac.uk` is blocked or throttled, announce the `data/synthetic-kii` fallback at the start of Lab 1.1.
2. Generate the failure-clinic bundles after any `seismic-wf/workflow.json` change:
   ```console
   !.venv/bin/python docs/tutorial/workflows/make_fault_set.py
   ```
   Output is `docs/tutorial/workflows/faults/f1…f4`, with names such as `seismic-f1-bad-entrypoint` and version `1.0.0` inherited from `seismic-wf`. Regenerate bundles made before 2026-11-23 if they contain `"version": "1.0"`; the current server refuses it.
3. Rehearse Lab 1.3. Expect approval prompts for `cd … && pytest` and `python -m pytest` even with allow rules: a prefix rule matches only one simple command starting with its text, and the card names the unmatched rule. Check that `!git status --short docs/tutorial/tasks/eikonal` lists only `my_fast.py`.
4. Rehearse Lab 1.4 D on the attendees' public clone (`R-CCS-HPBD/r4`). `R4.md`, `AGENTS.md`, and `CLAUDE.md` are loaded together. On 2026-11-23 the public overlays (`scripts/public_export/public-overlay/`) used about 4,500 of 8,000 characters (`R4.md` 2,440 of 4,000; `AGENTS.md` 1,845; `CLAUDE.md` 230); the private checkout used about 7,300 (`AGENTS.md` 3,920; `CLAUDE.md` 928), leaving room for one short rule (7,605 loaded; 7,681 with it). Re-measure after every public export with `/context`. Have attendees append—not overwrite—the rule in `R4.md`, or use a lab subfolder/tutorial-specific `R4.md`.
5. Rehearse Lab 1.4 E on current code. The trace must show `mcp.hatch-platform-tools.list_models` and the answer must name the stack's served chat model. Hatch registers `platform-tools` as `hatch-platform-tools`; first-class MCP tools passed the skill limit only after the 2026-11-23 fix. Name the full tool in the prompt: asked only to use `platform-tools`, the 7B model called R4's built-in `list_models`, with no MCP call or MCP taint.
6. Rehearse f3 on the running stand-alone stack: only the server enforces its timeout.
7. On `llama3.2:3b` and `qwen3:30b`, require `/context` to show a 32,768-token window; report any other value. Since 2026-10-30, `r4/src/r4/companion/ollama_window.py` (via `context_budget.context_window_for`) budgets Ollama's actual window, not the name table's 131,072.
8. Use a scratch `XDG_CONFIG_HOME` for rehearsal sessions. Console, headless (`r4 -p`), and bridge sessions go under `$XDG_CONFIG_HOME/r4/companion/` (`sessions.db`, `progress/`), or `~/.config/r4/companion/` when unset; `R4_COMPANION_DB` overrides the database path. Before the 2026-11-23 path fix, headless and bridge sessions still used the real `~/.config/r4`; archive those after rehearsal.

## During the session

### Brief the room before Lab 1.1

1. Run the read-only `./r4-local check --tutorial` and have attendees check `/health`. Actively resolve every red/`FAIL` result before independent work: pair each attendee with a red result with a neighbor whose checks are green, and keep staff with that pair until there is a working path. Do not simply describe red checks and move on.
2. Show the support/contact and survey links prepared above. State which code is running: the preparation commands supply the client and re-pinned server; the core dry run and client/workflow fixes are from 2026-11-23 (ledger 365; umrs `cf437b53`), with the multilingual startup addition verified separately on 2026-11-30.
3. Explain the 7B limit so attendees do not blame their laptops. On `qwen2.5:7b` (16 GB), cards, traces, `/context`, retrieval, rules, and MCP worked, but free-form tasks failed: ISC download 5/5 (invented file id; confident “0 stations”); no passing Lab 1.3 solver despite a success claim; the first pick used as origin time; ignored residual-report steps. Re-check failures included farthest station 2/2 wrong, no Lab 1.2 PNG despite success claims followed by path/syntax loops, and all −1.12 s of Lab 1.5 attributed to Pg.
4. For 3B/7B, name the script/tool in prompts, use reference scripts that print the answer, and have the agent relay that line: `fetch_isc_picks.py` (count/farthest station), `plot_travel_times.py` (largest Pb/smallest Pn/crossover), and `japan_event.py` (per-phase mean residuals). Attendees may run them with `!`. Give Lab 1.3 attendees `answer_key/eikonal_numpy_diag.py`. Lab 1.4 D–E has no fallback; keep recordings ready.
5. Explain tool selection: every tier uses a 32,768-token window, so R4 sends only tool families named by the message (*python* → `python_exec`, *file* → `file_write`/`file_edit`, *shell* → `shell_exec`). If an attendee's prompt omits the needed tool, inspect `/context`; restart with `R4_TOOL_SELECTION_STRATEGY=passthrough r4` to send all schemas, accepting slower responses and less retained history. The 3B and larger tiers were not dry-run.

### Apply the general Lab 1.4 and script-run sequence

For every full-course pair, preserve this Lab 1.4 order:

1. Start with a fresh session and a project that does not already contain the observatory pack. Complete **A and its `/cost` / `/context` measurements before any ingest**; this is the clean retrieval-off and cost arm.
2. Immediately after A, start B's direct folder ingest, using `knowledge-pack/en` in the English course. CPU graph extraction takes minutes, so start it early and monitor F9 rather than waiting until C to begin.
3. Wait until `/rag docs` shows all five indexed documents. Run the two reliable `/rag` queries and inspect their citations before `/rag router on`; then repeat the ordinary-chat question and collect the on-arm `/cost` / `/context` values.
4. Do not enable the router early on an empty project. An empty-project lookup marks the project as empty for the next **60 seconds**. After ingestion, toggle `/rag router off` → `/rag router on` to clear that session state immediately, or let the 60-second TTL expire. This is cached routing state, not a solver or model failure.

For all courses, `/code run <file> --timeout N -- <args>` runs from the repository folder. Its default timeout is **60 s**, it waits up to **N + 10 s** and displays that wait (`running (up to 130 s)` for 120; 70 s by default). Put `--timeout N` **before `--`**; afterward it goes to the script. Live verification on 2026-11-23: `--timeout 150` completed an 84.7 s run and the default killed cleanly. Chat waits and output appears only at the end. Use `/term` when attendees need watched output: the 1 km grid, Lab 1.5 with a slow solver, and Part 2 `run_local.py`.

### Follow the run of show

| Block | Full course (minutes from the start of that Part) | Hyogo 1.5 h / 90 min lecture (2026-12-03), minutes |
|---|---|---|
| Opening (slides 1–7) | 30 min | 0–10 (slides 1–6) |
| Agentic work; model, agent, harness (slides 8–9) | 0–8 | — (folded into next block) |
| Three ways to run an agent + boundary check (slide 10) | 8–15 | — |
| Harness map (slide 11) | 15–20 | 10–45 (slides 9, 11–31) |
| Under the hood: model, agent loop, harness, skills, MCP, knowledge (slides 12–31) | 20–55 | in 10–45 |
| Lab 1.1 guided task (slides 32–33) | 55–65 | 45–60 live demo, slides 32–34 (download, trace, travel-time curve) |
| Lab 1.2 own task (slide 34) | 65–75 | in 45–60 |
| Lab 1.3 agentic coding (slides 35–36) | 75–90 | — (show measured numbers, slides 35–36) |
| Lab 1.4 inference environment A–C; D–E stretch (slides 37–40) | 90–105 | 60–80 live demo, slides 37–39 + Lab 1.5 slide 41 |
| Lab 1.5 compare (slide 41) | 105–112 | in 60–80 |
| Good practice 112–116 + quiz 116–120 (slides 42–43) | 112–120 | 80–85 (slides 42–43) |
| Q&A / bridge to Part 2 (slide 44) | — | 85–90 (slide 44) |
| Part 2: concepts | 0–20 | — |
| Part 2: Lab 2.1 (slide 47) | 20–50 | — |
| Part 2: Lab 2.2 (slide 48) | 50–70 | — |
| Part 2: break | 70–80 | — |
| Part 2: Lab 2.3 (slide 49) | 80–120 | — |
| Part 2: Lab 2.4 (slide 50) | 120–150 | — |
| Part 2: Lab 2.5 (slide 51) | 150–170 | — |
| Part 2: closing (slide 53) | 170–180 | — |

- Full-course Part 1 is about 2 h. Its Labs 1.1–1.5 total **57 min**, and good practice plus quiz adds **8 min**: **65 min on slides 32–43**. Use slack in this order: install stragglers, Lab 1.4 D–E, RAG on/off repeat, optional slide 54 (external models and remote tool servers). Companion reading: `04-background-model-agent-harness.md`, with general versus R4-specific mechanisms tagged as on the slides.
- Full-course Part 2 totals **180 min including the slide 53 closing**. Announce the 10-minute break from slide 48 (Lab 2.2), whose last line says so; there is no break slide.
- The Hyogo minutes and slide numbers also appear on slide 55 (1.5 h lecture cut); change both together. Skip slides 7–8, 10, 40, and 45–54 in that cut.

### Check each lab before advancing

Do not accept a verbal success claim in place of the artifact or check in this table:

| Lab | Gate before the next block |
|---|---|
| 1.2 | The actual `travel_times.png` exists under `docs/tutorial/tasks/eikonal/local-run/<data folder>/`; open it or verify the file, not just the agent's message. |
| 1.3 | `my_fast.py` is the attendee's only new/changed lab file; the eikonal tests pass; benchmark max \|ΔT\| < 1e-6. Both answer keys measured **0**. |
| 2.1 | `my-seismic@1.0.0` exists; `search_low.json` has **82 scores (81 candidates + ak135)**; the bundle has no `__pycache__`; lint's only warning is `name_differs_from_folder`. |
| 2.2 | The finished three-step run completes and `report.md` is downloaded. If a run is still red at the break, staff keep it open and preserve it for repair afterward. |
| 2.3 | Versions **1.0.0 and 1.1.0** both exist, and `rank` receives both parent keys (`search_low.json`, `search_high.json`). |
| 2.4 | The plot step uses stdlib + NumPy, reads the input bucket, and depends on `rank`; `travel_times.svg` is uploaded by the step and declared in `StepResult.output_keys`; version is **1.2.0**, local run + lint pass, and any repair is uploaded as **1.2.1**. |
| 2.5 | The pair's assigned bundle, repaired as **1.0.1**, runs successfully. |

### Run the Hyogo demos

1. **Facilitator:** start the ISC download first because it can be slow. While Lab 1.4 B indexes under the shared sequence above, show Lab 1.5 with the fast solver:
   ```console
   /code run docs/tutorial/tasks/eikonal/japan_event.py --timeout 120 -- --impl answer_key.eikonal_numba --data docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03
   ```
   Real-data results go to `docs/tutorial/tasks/eikonal/local-run/kii-channel-2021-12-03-ak135/`.
2. If the venue is offline or ISC is unavailable, replace the **data**, not merely the story, with `synthetic-kii`, and always call the event and results synthetic:
   ```console
   /code run docs/tutorial/tasks/eikonal/japan_event.py --timeout 120 -- --impl answer_key.eikonal_numba --data docs/tutorial/tasks/eikonal/data/synthetic-kii --out docs/tutorial/tasks/eikonal/local-run/synthetic-kii-ak135
   ```
   Synthetic output goes to `docs/tutorial/tasks/eikonal/local-run/synthetic-kii-ak135/`. Keep the real-data and synthetic answer values below separate; never present real-pick measurements as the result of this synthetic run.
3. When Numba is unavailable, replace `--impl answer_key.eikonal_numba` with `--impl answer_key.eikonal_numpy_diag` in either command. This solver fallback is independent of the real-versus-synthetic data choice.

### Recover common failures

| Symptom | Facilitator action |
|---|---|
| ISC download blocked/throttled | Switch everyone to `data/synthetic-kii` and always call it synthetic; play the recorded demo if needed. |
| Small model invents an answer or omits a tool | Use the named reference script, inspect `/context`, or restart with `R4_TOOL_SELECTION_STRATEGY=passthrough r4`. |
| `rag bulk-upload` returns `500` on every file | Use the old-server fallback: `!r4 knowledge graph-ingest default --file docs/tutorial/data/knowledge-pack/en --project default`. Prefer updating to the re-pinned image. **English dry-run measurement only:** 5 docs / 9 chunks / about 80 s. The English pack/question is a separate diagnostic fallback for JA; do not transfer these measurements to JA ingestion. |
| Editing and re-uploading returns `version_exists` | Bump `1.0.0` → `1.0.1`, upload, then run. Stored versions are immutable. |
| f3 appears stuck | Wait for `search_high`; only when it finishes is the run marked failed, typically about a minute overall. |
| Slow workflow steps | Run one workflow at a time per laptop; seven concurrent runs made a ~50 s step take ~400 s because in-process steps share the umrs container. |
| A watched script produces no intermediate output | Expected with `/code run`; switch long/watched runs to `/term`. |
| Numba or matplotlib import fails | Restart `r4` from the activated `.venv`; the NumPy route works without numba. |
| `/term share` is typed into the shell | Click the chat column first; the terminal pane takes every key and has no keyboard exit. |
| `/quit` only shows a 3-second confirmation | Enter `/quit`, then Ctrl+Q (or Ctrl+Q twice). |
| `synthetic-kii` appears modified after `japan_event.py` | Current code writes to `--out` (default `tasks/eikonal/local-run/<data>-<model>/`, gitignored); older code wrote `residuals.csv` and `comparison.png` into `--data`, overwriting reference files. `--out <data>` selects the old output location. Restore an overwritten reference folder with `git checkout`. |

## Check expected answers

- **Lab 1.1:** 25 stations within 2.5°; farthest JHT at ~268 km. Pg/Pb extend to 128 km; Pn starts at 132 km (JKS). Synthetic: 30 stations, farthest 275 km.
- **Lab 1.2:** crossover ~130 km (last Pb 128 km; first Pn 132 km). `plot_travel_times.py` prints `largest Pb: JJS at 128 km · smallest Pn: JKS at 132 km · crossover ≈ 130 km`. Synthetic: ~102–110 km (`… S10 at 102 km · … S11 at 110 km · crossover ≈ 106 km`). Stretch arithmetic: h = 28 km and v2 = 7.9 km/s give ≈195 km at v1 = 6.7 km/s and ≈147 km at v1 = 5.9 km/s. These exceed observations because the one-layer formula puts the source at the surface; this source is 16 km deep, nearer the Moho. Discuss rather than chase the number.
- **Lab 1.3:** acceptance commands pass; max |ΔT| = 0 for `answer_key/eikonal_numba.py` and `answer_key/eikonal_numpy_diag.py`. On the 1.26 M-node workstation grid: Python 14.6 s, NumPy 1.40 s (~10×), Numba 0.24 s (~60×); 1 km grid 117 s versus 1.5 s (~75×); `bench.py --sizes 21 41 61`: Numba 56–62×.
- **Lab 1.4 question:** KRSO-1D v2 (RM-1), Moho 28 km, mantle 7.9 km/s; reject |residual| > 2.5 s (PQ-3); files 01 and 02. Without the pack, the model can only guess a public model and textbook Moho.
- **Lab 1.4 D:** report KRSO-1D v2, cite ISC, and flag JKS for review (Pn at 132 km; PQ-5 requires >140 km). No KRSO-1D v2 pick exceeds PQ-3; largest |residual| was ~1.2 s at JKN2 on 2026-10-27. 25 accepted stations exceed PQ-7's minimum of 8.
- **Lab 1.5 (2 km):** ak135 mean −1.12 s, RMS 1.32 s; Pn mean −1.39 s and Pb −1.00 s. Give 3B/7B attendees the script line `per phase: Pg +0.09 s (3) · Pb -1.00 s (6) · Pn -1.39 s (16)` to paste into their prompt. KRSO-1D v2: +0.04 s / 0.46 s. Ours minus ISC ak135 residual: −0.36 s at 2 km and −0.18 s at 1 km (ak135 at 1 km: −0.94 s / 1.14 s). Synthetic: ak135 −1.21 s / 1.38 s at 2 km; KRSO-1D v2 at 1 km −0.13 s / 0.17 s.
- **Part 2 report:** synthetic, 4 km, NumPy, 54 s locally: ak135 RMS 1.48 s (mean −1.30 s), best 0.21 s (mean −0.01 s); Moho 26 and 28 km tie. Real picks at 2 km reference: best of 162 models 5.7 / 6.5 / Moho 26 / 7.9 km/s, RMS 0.44 s. Synthetic best: 5.9 / 6.5 / Moho 26 / 7.9, 0.14 s.
- **Quiz (slide 43):** Q1 no—the documents hold the knowledge and RAG presents it to the model. Q2 only as correct as the tests; also check benchmark max |ΔT| and a real case. Q3 the model is too slow on these paths, or location/origin time is wrong.

Teaching checkpoints: ak135 is about 1 s too slow on these Pn paths; Moho depth trades off against lower-crust velocity (several models within 0.02 s); a best value at a search-range edge means extend the range; even the true model has non-zero residual (first-order scheme and picking noise); origin time and hypocentre stay fixed at the ISC solution.

## Run the failure clinic

**Facilitator:** assign **exactly one bundle per pair**; reuse assignments across pairs as needed. Do not ask each pair to cycle through all four. Announce the complete loop before starting: upload **only the assigned bundle folder**, run it by **the manifest's workflow name**, diagnose it, apply the fix, bump **1.0.0 → 1.0.1**, upload, re-run, and confirm success. Re-uploading a fix at the same version fails with `version_exists`. The first pair to confirm its repaired `1.0.1` run explains the symptom, diagnosis, and repair to the room; the other pairs then compare their own result with the answer key.

| Bundle | Symptom | Fix |
|---|---|---|
| f1-bad-entrypoint | `search_low` fails before running: `module 'steps' has no attribute 'ModelSearchSteps'` | `steps:ModelSearchStep` |
| f2-missing-key | `search_high` cannot read `picks.csv`; error names the key and bucket | `picks_key: p_picks.csv` |
| f3-timeout | `search_low` exceeds 5 s (`debug_delay_seconds: 30`). Wait for `search_high`; only when it finishes is the run marked failed, typically about a minute overall. | Remove delay or raise `timeout_seconds` |
| f4-lost-parents | `rank` starts immediately, finds no scores, and raises `StopIteration` at `next(...)`; pre-2026-11-23 servers showed an empty error | `depends_on: ["search_low", "search_high"]` |

Use the manifest name (`/workflow run seismic-f1-bad-entrypoint`), not the folder name; pre-2026-11-23 clients registered folder names and these run lines returned 404. Pairs inspect `/workflow results <id>` and `/job <id>` for their own run. All four pass `r4 workflow lint`, with only the expected `name_differs_from_folder` warning. Enforce one workflow per laptop. A failed run now fails once and is not requeued; older servers requeued up to four times, flapping between failed and submitted. f1, f2, and f4 reproduced through `run_local.py` on 2026-10-27; local f2 fails earlier while staging the missing file. f3 requires the stand-alone stack.

## Use the console reference

### Connect and control the agent

| Task | Attendee command/action | Facilitator note |
|---|---|---|
| Connection | `/source` → `standalone`; `/health` | No console `/doctor`; run `./r4-local doctor` in a plain terminal. |
| Settings, skills, MCP | Ctrl+P → “Open pane: Settings” | `/settings` does not open the pane; F7 is unbound. |
| Chat model | `/models`; `/models default <name>` saves | In `/term`, run `deploy/standalone/standalone.sh model pull NAME && deploy/standalone/standalone.sh model register NAME`. `pull` alone leaves `/models default NAME` failing with “unknown or unprovisioned model”; `register` replaces `standalone-chat`. Never use `!`: no timeout and output floods context. |
| Tool trace | Ctrl+O; F9 Activity tray | — |
| Approvals | y once / a this session / n no; Shift+Tab cycles chat → plan → autopilot; `/settings rules` | Card line 1 gives `[ask: chat mode: …]` or `[fence: …]`. Durable allow: `~/.config/r4/permissions.json`; repository `.r4/permissions.json` can only ask or deny. |
| Headless | `r4 --yolo -p …` = autopilot | Asks are auto-approved and audited; stderr prints `mode: autopilot (--yolo)`. Deny rules hold and deletion is refused. Without `--yolo`, `r4 -p` uses `--mode` (default chat): read-only tools run; asks are refused with an stderr hint. |
| Session | `/export file.md`, `/retry`, `/rewind` (Esc Esc), `/sessions export [id]` | `/sessions export` writes `r4-session-<id8>.md`; no path argument. |

### Download, code, and run scripts

| Task | Attendee command/action | Facilitator note |
|---|---|---|
| ISC download | `/web` with `www.isc.ac.uk` allowlisted, or public; then chat | `web_fetch` strips to text: tell the agent to save raw data with Python or curl. `/web` limits only `web_fetch`/`web_search` unless `/sandbox on`; then its egress proxy applies the choice to shell/Python too (`r4/src/r4/companion/web_access.py`). |
| Coding | `/code on`, then chat; acceptance: `!EIKONAL_IMPL=my_fast .venv/bin/python -m pytest -q docs/tutorial/tasks/eikonal/test_eikonal.py` | Do not use `/code test`: it runs the project root. Allow rule `shell_exec(prefix:EIKONAL_IMPL=my_fast pytest)` only matches a simple command starting with that text—not `cd … &&`, `python -m pytest`, `;`, pipes, `$( )`, backticks, or redirections (pre-2026-11-23 allowed chained `…; touch y`). The prompt passes `cwd`. Attendees answer n to writes on `test_eikonal.py`/`bench.py` and never a on `file_write`. On 3B/7B distribute `answer_key/eikonal_numpy_diag.py` and teach the cards. |
| Run a script | `/code run <file> --timeout N -- <args>` | See timeout rules above. If imports fail, restart with `.venv` activated. `run_local.py` writes `./local-run` in the repository and, since 2026-11-23, no `__pycache__` in the bundle. |
| Long output | `/term`, click pane and run; click chat, `/term share [N]` | `!` uses a login shell and sends all output to the model. Keep it short and call `.venv/bin/python`. |

### Use knowledge, instructions, skills, and MCP

| Task | Attendee command/action | Facilitator note |
|---|---|---|
| Knowledge ingest (human) | `!r4 rag bulk-upload docs/tutorial/data/knowledge-pack/en --project default` (also `r4 knowledge bulk-upload`) | Old-server fallback: `!r4 knowledge graph-ingest default --file docs/tutorial/data/knowledge-pack/en --project default`. Agent `knowledge_ingest` returns `409 proposal_required` without an approved graph-extension proposal: propose → approve → decide → `knowledge_ingest(proposal_id)`, two or three cards; this stretch often fails on small models. `/rag upload` accepts one file. |
| RAG on/off | Fresh off-arm before ingest; ingest immediately after A; `/rag docs`; `/rag <question>`; `/knowledge <query>`; only then `/rag router on` (this session; `off`, `default`) | Wait for all five documents before enabling the router; the empty-project skip/toggle recovery is in the shared sequence above. Since the 2026-11-23 fix, `/rag` answers the full two-part question with `[n]` citations; first dry run abstained at lexical coverage 0.42 < 0.5. The handbook's two separate `/rag` lines remain the reliable path (0.89 and 0.81). Re-test after cutoff changes. Router-off agents may still call `search_docs`, so measure “off” before ingest. |
| Tokens | `/cost`, `/context` | `/context` shows window 32,768 versus request budget 25,395, then instruction-file sizes, skills, sent/callable tool schemas, history k of m, retrieval, reserve, and summed session totals (which can exceed the window). ≤32k windows select named tool families; passthrough sends all. `/usage` is server-side, not session usage. |
| Instructions and skills | Ask the agent to append to `R4.md`; `!mkdir -p .r4/skills && cp -r …`; restart; `/skills` | Skills load at session start; `R4.md` reloads each turn. `/context` lists `R4.md`, `AGENTS.md`, and `CLAUDE.md` sizes. `✦ skill on: residual-report (keyword …)` / `⚙ … · skills: …` indicate activation and `/skills` marks active skills ●; without the notice (as in the 2026-11-23 re-check), `/skills` is the only proof. Residual report needs Lab 1.1 picks or uses `synthetic-kii`. URL install is unsupported: use `!r4 skill github install owner/repo/skills/name`. No custom slash commands; package a task as a skill. |
| MCP | `/term` for Hatch recipe; `/mcp`, `/mcp tools` | `/mcp register` only prints the CLI hint: `r4 mcp register <name> --url <url>`. Name `mcp.hatch-platform-tools.list_models`, not built-in `list_models`. A local `mcp.json` server is invisible until registered through Hatch or its `/mcp` toggle; the toggle needs a proxy URL reachable from the umrs container, where `localhost` resolves. |
| Buckets/files | `!r4 bucket create default seismic`, `!r4 bucket list`, `!r4 files upload … --bucket …`, `!r4 files download …` | No console bucket commands; `/files upload` has no bucket option. |

### Run workflows

| Task | Attendee command/action | Facilitator note |
|---|---|---|
| Lint | `!r4 workflow lint <dir>` | No console form. Checks version format; expected `name_differs_from_folder` warning on every tutorial bundle. |
| Run | `/workflow upload <dir>`, `/workflow run <name> --param bucket=<b>`, `/work` (Alt+W graph), `/workflow status / results / list / show` | Use `workflow.json` `name`: `seismic-model-search`, `my-seismic`, or `seismic-f1-…`. `--wait` caps at 20 s; watch Work or `/term` → `r4 workflow watch <id>`. Since 2026-11-23, watch draws step statuses; old servers show every step at top level with ○. `/workflow list` lists registered workflows, not runs. |
| Versions | `/workflow run NAME` (highest) or `NAME@X.Y.Z`; `/workflow versions NAME`; upload prints `name@version` | Every edited re-upload needs a bump in Labs 2.3–2.5. Re-running an unchanged version works on current servers; it failed silently before 2026-11-23. Version must be `MAJOR.MINOR.PATCH` and stored versions are immutable (ADR-113, 2026-11-08). |
| Logs | `/workflow logs <id>` or `r4 workflow logs <id> [--step NAME] [--tail N]`; `/workflow results <id>`; `/job <id>` | Per-step run logs require the 2026-11-23 server. Server log: `/term` → `./r4-local logs umrs`. |

### Distinguish human commands from agent tool calls

Teach these permission boundaries explicitly rather than treating every visible command as an agent action:

- A human-typed `!<command>` runs directly in the workspace login shell **without the agent's `shell_exec` approval rules**. Its output is shown to the attendee **and reaches the model**, so keep it short and non-sensitive.
- A human-typed `/workflow upload …` or `/workflow run …` slash command calls UMRS directly: there is **no model round and no agent approval card**. Ordinary UMRS authorization still applies.
- Agent-originated `workflow_upload` and `workflow_run` are mutating tool calls and require local approval in chat/plan **unless the session is in autopilot**, which auto-answers and audits local non-deletion asks; deny rules and backend authorization still apply.
- Read-only agent workflow tools (`workflow_list`, `workflow_describe`, `workflow_status`, `workflow_results`, and `workflow_wait`) run **without an approval ask** in chat, plan, or autopilot.

Workflow runs require the quickstart dev profile: steps run in-process with stdlib and NumPy, without installing `requirements` (no Numba or matplotlib). Keep the bundle's NumPy solver. The hardened profile cannot launch steps.

## Handle safety and platform constraints

| Situation | Required action |
|---|---|
| Any slide, report, or figure using ISC material | Cite *International Seismological Centre (2026), On-line Bulletin, https://doi.org/10.31905/D808B830*. Real picks are live downloads; `data/*` is gitignored and the repository holds no copy. Slide 6's two cited images (2026-11-05) are the only repository representations. If offline, use and label `data/synthetic-kii`. |
| Japanese knowledge pack | Default `e5-base-v2` is English-only: PQ-3 ranked 15th of 17 on JA versus 4th on EN; `multilingual-e5-base` ranked 3rd (`background/embedding_probe.json`). Since 2026-11-30 start with `STANDALONE_ENGINE=<docker\|podman> STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up`, which stages the bundled multilingual model locally (older images fetch from network), selects separate me5b, and preserves e5, the minimal package, and volumes. Re-ingest the JA pack into me5b and check citations; existing e5 vectors are not translated. English pack/question is diagnostic fallback only. |
| Agent runs plotting or other Python | `python_exec` runs on the host with the user's rights; OS sandbox is off by default. Use `/sandbox on` to confine it. Prework must install matplotlib, pandas, and numba in `.venv`; NumPy works without numba. |
| Fenced approval after download/MCP | Copying ≥24 characters of downloaded or MCP output into a later call produces `fenced: <reason> — this call only`, with no a/p choices (handbook 04 §11; fixed 2026-10-30). Read the call, then choose y or n. |
| Solver accuracy | Expect ~0.25 s first-order fast-sweeping bias at 2 km and about half at 1 km; even the true model leaves residual. Use this for grid convergence. |
| Console lacks panes | Install bun or the release binary through `r4 tui install` in prework. |

## Track items not verified live

Parts 1–2 were walked lane by lane on 2026-11-23 using a stand-alone stack and `qwen2.5:7b` (ledger 365). The handbook includes subsequent fixes; the 2026-12-01 documentation revision does **not** relabel them as live-tested. These remain open:

- Fixed-code re-verification (re-pinned image or an intentional rebuild using the full profile in preparation): RAG upload, second run of a version, `watch` graph, f3/f4 error text, and console `/rag router` were tested in code only after repair.
- v3 console rendering: Settings pane, Ctrl+O, F9, approval cards, `/web`, `/sandbox`, `/term`, and `/term share`. The dry run inspected companion event data, not their appearance.
- Lab 2.4 agent co-author/debugging and Lab 1.4 D agent editing of `R4.md`.
- Fresh-machine macOS setup: container-engine installation and both native-Ollama and container-Ollama model paths.
- 3B and larger tiers, including Lab 1.1 `model pull` + `register` swap. All model findings above are for `qwen2.5:7b`.
- Headless `--yolo` beyond Lab 1.3, and Part 2 on real ISC picks (dry run used `synthetic-kii`).
- Full two-part RAG question after any cutoff change.
- Windows 11 + WSL2.
- f3-timeout beyond the server-enforced status: the client cannot show whether a timed-out step's thread continues running.

## After the session

1. **Attendees, optional:** export a useful console session with `/export file.md` or `/sessions export [id]`. The latter has no path argument and writes `r4-session-<id8>.md`.
2. **Facilitator:** in closing, show `<SURVEY_URL>` again and leave time for responses. Assign Part 2 homework **only when Part 2 actually ran**; do not assign its workflow homework after a Part 1-only session or the Hyogo lecture cut that skips Part 2.
3. **Attendees:** keep the attendee-built knowledge set distinct from the supplied observatory source pack. The former is the RAG index they built, their own `R4.md` rule and skill, and their generated solvers, workflow versions, and reports; the latter is the supplied `knowledge-pack/en` or `knowledge-pack/ja` material indexed in Lab 1.4 B, not an attendee-created result. Part 2 homework uses the attendee-built workflows and must preserve this distinction.
4. **Attendees, optional:** stop the local services with `./r4-local down`; data remains. On restart, run `STANDALONE_ENGINE=<docker|podman> STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up`, not a bare `up`.
5. **Facilitator:** report unexpected context windows and other discrepancies against the checks above. Distinguish observed failures from the unverified items above, and record whether live ISC data, synthetic data, or a recording was used.
6. **Facilitator:** after a rehearsal on a pre-2026-11-23 client, archive headless/bridge sessions misplaced in the real `~/.config/r4`.
