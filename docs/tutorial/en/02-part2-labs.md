# Part 2 labs: build a seismic model-search workflow (~3 h)

Dated 2026-10-29, revised 2026-11-23 · R4 + UMRS tutorial · EN
([日本語](../ja/02-part2-labs.md)) · Part 2 of
`slides/tutorial-r4-umrs.en.pptx` (slides 44–51)

Part 1 made one solve take well under a second. This model search needs 163 solves
(2 × 81 candidates plus ak135). You will package it as a UMRS workflow, run it
locally, interpret its residual report, then extend and debug it.

Two search steps score separate model blocks—evaluating fit using residuals
against observations—and a rank step gathers their results. Start from
`docs/tutorial/workflows/seismic-wf/` and build `my-seismic-wf/` in the
repository folder.

## Prepare the console and input data

Before Lab 2.1:

- Open `r4` in the repository folder; see the
  [Part 1 console quick reference](01-part1-labs.md#console-quick-reference). `!` commands run in the
  workspace; use `/term` for long output.
- Use either `docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03/` (real
  ISC picks, not committed) or the synthetic fallback
  `docs/tutorial/tasks/eikonal/data/synthetic-kii/`. Both contain
  `event.json` and `p_picks.csv`. Cite the real data as International
  Seismological Centre (2026), On-line Bulletin,
  https://doi.org/10.31905/D808B830, and label synthetic results as synthetic.

If you skipped Part 1 or use a fresh clone, fetch the real picks once:

```text
!.venv/bin/python docs/tutorial/tasks/eikonal/fetch_isc_picks.py --event 621611300 --out docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03
```

Or replace `kii-channel-2021-12-03` with `synthetic-kii` throughout.

## Learn the bundle rules

A workflow runs steps in dependency order:

- **Step:** a Python class with `setup(config)`, `run(ctx) -> StepResult` and
  `teardown()`, imported with
  `from umrs.pipeline_sdk import Step, StepContext, StepResult`.
- **`workflow.json`:** the manifest, with `name`, `version`, `source` and
  `steps`. Every step needs `name`, `description`, `entrypoint`
  (`"module:Class"`), `config` and `depends_on`; the upload contract requires
  `description` and `depends_on`.
- **Bucket:** object storage on disk. A run reads from its `bucket` parameter
  and writes to `<bucket>-output`.
- **Keys:** a step returns output object names, such as `search_low.json`, in
  `StepResult(output_keys=[…])`. A dependent step reads them from
  `ctx.input_keys` with `ctx.download_parent_bytes(key)`. `workflow.json` has
  no `inputs` or `outputs` fields.
- **Fan-out and gather:** independent steps may run side by side. A step with
  several `depends_on` parents receives all their output keys.
- **`routing_hints`:** Part 3 covers `gpu`, `image`, `prefer` and other hints
  for choosing where steps run on a cluster.

### Name and version each upload

UMRS registers the `name` in `workflow.json`, not the folder name:
`seismic-wf/` contains `seismic-model-search`, and `my-seismic-wf/` will
contain `my-seismic`. Use those names to run them. (Clients before 2026-11-23
registered the folder name.)

Use semantic versions (`MAJOR.MINOR.PATCH`): `1.0.0`, not `1.0`. Uploads are
immutable `NAME@VERSION` records. Changed files under an existing version are
refused with
``version 1.0.0 already exists with different content; bump `version` in workflow.json``
(`workflows.version_exists`). Before re-uploading edits, bump the minor
version for a new step (`1.0.0` → `1.1.0`) or the patch version for a fix
(`1.1.0` → `1.1.1`).

`/workflow run NAME` selects the highest version;
`/workflow run NAME@1.0.0` selects that version. List versions with
`/workflow versions NAME` or `!r4 workflow versions NAME`.

### Work within the laptop constraints

On the stand-alone dev profile, every step runs in-process inside the umrs
container, and `requirements` installs nothing; step output such as `print`
goes to the UMRS log. Only the standard library, NumPy and the umrs SDK are
available—not Numba or matplotlib. The bundle therefore includes its NumPy
solver (`eikonal.py`, diagonal-plane version), while `seismic_core.py` uses
only `csv`, `json`, `math`, `datetime` and NumPy.

## Lab 2.1: Build and check a one-step workflow (30 min, slide 47)

Goal and prerequisites: with the prepared console and data, create
`my-seismic` version `1.0.0` and check one search locally before upload.

1. Copy the finished bundle:

   ```text
   !cp -r docs/tutorial/workflows/seismic-wf my-seismic-wf
   ```

2. Ask the agent to reduce it to one step:

   > Edit the file my-seismic-wf/workflow.json: keep only the step search_low
   > and rename the workflow to my-seismic. Keep version 1.0.0. Do not change
   > steps.py.

3. Compare your `my-seismic-wf/workflow.json` with this expected result:

   ```json
   {
     "name": "my-seismic",
     "version": "1.0.0",
     "description": "Tutorial Part 2: fit a 1-D P-velocity model to first-P picks with 3-D eikonal solves (fan-out search, gather and rank).",
     "source": {"type": "local_path", "path": "."},
     "execution_mode": "in_process",
     "requirements": [],
     "resources": {"gpu_count": 0, "cpu_limit": "2", "memory_limit": "2Gi", "timeout_seconds": 1800},
     "steps": [
       {
         "name": "search_low",
         "description": "Score candidate models with a shallow Moho (24-28 km), plus the ak135 baseline.",
         "entrypoint": "steps:ModelSearchStep",
         "config": {
           "event_key": "event.json",
           "picks_key": "p_picks.csv",
           "grid_km": 4.0,
           "upper": [5.7, 5.9, 6.1],
           "lower": [6.5, 6.7, 6.9],
           "moho_km": [24.0, 26.0, 28.0],
           "mantle": [7.7, 7.9, 8.1],
           "include_ak135": true
         },
         "depends_on": [],
         "timeout_seconds": 900
       }
     ]
   }
   ```

   The four value lists produce 3 × 3 × 3 × 3 = 81 three-layer models: upper
   crust, lower crust from 18 km, Moho depth and mantle. The ak135 baseline
   brings the total to 82 scores.

4. Read the step named by `entrypoint` in `my-seismic-wf/steps.py`:

   ```python
   class ModelSearchStep(Step):
       """Fan-out: score one block of candidate models."""

       name = "search"

       def setup(self, config: dict) -> None:
           self.config = config or {}

       def run(self, ctx: StepContext) -> StepResult:
           time.sleep(float(self.config.get("debug_delay_seconds", 0)))
           event, picks = _inputs(ctx, self.config)
           h = float(self.config.get("grid_km", 4.0))
           scores = [core.score(event, picks, m, h) for m in core.candidates(self.config)]
           if self.config.get("include_ak135"):
               scores.append({**core.score(event, picks, core.AK135_CRUST, h), "baseline": True})
           key = f"{self.config['step_name']}.json"
           ctx.upload_bytes(key, json.dumps(scores).encode(), content_type="application/json")
           return StepResult(output_keys=[key], extra={"models": len(scores)})
   ```

   `_inputs()` reads both inputs from the bucket. UMRS and `run_local.py` set
   `config["step_name"]`, allowing one class to serve several steps;
   `debug_delay_seconds` is only for the failure clinic.

5. Dry-run before upload (there is no server-side dry run). It takes about
   30 s on a workstation and may exceed a minute on a laptop. Open `/term`,
   click its pane, and run this from the repository folder:

   ```bash
   .venv/bin/python my-seismic-wf/run_local.py --data docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03 --workflow my-seismic-wf/workflow.json
   ```

   For synthetic data, use
   `--data docs/tutorial/tasks/eikonal/data/synthetic-kii` instead.

6. Click the chat column and lint the bundle:

   ```text
   !r4 workflow lint my-seismic-wf
   ```

Expected result:

- Local folders act as buckets. The repository's
  `local-run/local-output/search_low.json` contains 82 scores with layers,
  `rms_s` (residual RMS, seconds) and `mean_s` (mean residual, seconds).
- The dry run leaves the bundle unchanged and creates no `__pycache__` there;
  only sources upload. `local-run/` is git-ignored. `my-seismic-wf/` is an
  ordinary untracked working copy, not an ignored directory, so do not stage it
  accidentally.
- One `name_differs_from_folder` warning means run `my-seismic`, not
  `my-seismic-wf`.

Lint checks shape and version format, not whether the server already has that
version; Lab 2.5 demonstrates the limit.

## Lab 2.2: Upload data, run the workflow, and read results (20 min, slide 48)

Goal: run the finished bundle on your bucket and download its residual report
before building the remaining steps.

Prerequisites: your Lab 2.1 copy and input data.

1. Create the buckets with `!`: the console has no bucket commands, and
   `/files upload` has no bucket option.

   ```text
   !r4 bucket create default seismic
   !r4 bucket list
   ```

   This creates `<you>.default.seismic` and `<you>.default.seismic-output`.
   Note the full input-bucket name and use it for `<you>.default.seismic`
   below.

2. Upload both inputs:

   ```text
   !r4 files upload docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03/event.json --bucket <you>.default.seismic
   !r4 files upload docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03/p_picks.csv --bucket <you>.default.seismic
   ```

3. Upload and run the finished three-step bundle:

   ```text
   /workflow upload docs/tutorial/workflows/seismic-wf
   /workflow run seismic-model-search --param bucket=<you>.default.seismic
   ```

   The upload stores `seismic-model-search@1.0.0`. Identical re-uploads and
   repeated runs are harmless; edits need a new version.

4. Watch the minute-or-longer run:

   - Open `/work` (or bare `/workflow`), then **Alt+W** for its graph. `t`
     runs a workflow row or traces a job row; **Shift+T** traces an execution
     row.
   - Console `--wait` is capped at 20 s, so follow completion in the Work pane
     or open `/term`, click its pane, and run `r4 workflow watch <execution-id>`.
     Its graph places `search_low` and `search_high` side by side above `rank`
     and updates step statuses.

5. When it finishes, inspect and download the results:

   ```text
   /workflow status <execution-id>
   /workflow results <execution-id>
   !r4 files download report.md --bucket <you>.default.seismic-output -o report.md
   ```

6. Ask the agent to read `report.md` with you. Use
   `/workflow show seismic-model-search` to inspect the bundle and
   `/workflow list` for registered workflows; your runs are in `/work`.

Expected result: the three-step run completes and `report.md` is ready to
interpret.

### Run your one-step copy

Use `/workflow upload my-seismic-wf`, then
`/workflow run my-seismic --param bucket=…`. This stores `my-seismic@1.0.0`
and leaves `search_low.json` in the output bucket.

### Use the console-free fallback

Outside the console, use
`r4 workflow run docs/tutorial/workflows/seismic-wf -p bucket=<b> --wait`,
`r4 workflow results <id>`, and `r4 files download …`.

Take a 10-minute break (minutes 70–80). Leave any failed (red) run open so
staff can fix it afterwards.

## Lab 2.3: Fan out two searches and gather their results (40 min, slide 49)

Goal and prerequisites: using your Lab 2.1–2.2 copy and input bucket, restore
the second search and rank step and compare 162 candidates with ak135.

1. Ask the agent to restore fan-out and gather:

   > Edit the file my-seismic-wf/workflow.json: add back the steps search_high
   > and rank exactly as in docs/tutorial/workflows/seismic-wf/workflow.json,
   > and bump version to 1.1.0. Then explain what ctx.input_keys holds in RankStep.

2. Check that the two restored entries match the finished bundle:

   ```json
   {
     "name": "search_high",
     "description": "Score candidate models with a deeper Moho (30-35 km).",
     "entrypoint": "steps:ModelSearchStep",
     "config": {
       "event_key": "event.json",
       "picks_key": "p_picks.csv",
       "grid_km": 4.0,
       "upper": [5.7, 5.9, 6.1],
       "lower": [6.5, 6.7, 6.9],
       "moho_km": [30.0, 32.0, 35.0],
       "mantle": [7.7, 7.9, 8.1]
     },
     "depends_on": [],
     "timeout_seconds": 900
   },
   {
     "name": "rank",
     "description": "Gather both searches, rank all models, write the residual report.",
     "entrypoint": "steps:RankStep",
     "config": {
       "event_key": "event.json",
       "picks_key": "p_picks.csv",
       "grid_km": 4.0
     },
     "depends_on": ["search_low", "search_high"],
     "timeout_seconds": 300
   }
   ```

   `search_high` uses the same class as `search_low` with different values.

3. Read the gather step, which is already in `steps.py`:

   ```python
   class RankStep(Step):
       """Gather: rank every scored model and write the report."""

       name = "rank"

       def setup(self, config: dict) -> None:
           self.config = config or {}

       def run(self, ctx: StepContext) -> StepResult:
           scores = []
           for key in ctx.input_keys:
               scores.extend(json.loads(ctx.download_parent_bytes(key)))
           baseline = next(s for s in scores if s.get("baseline"))
           ranked = sorted((s for s in scores if not s.get("baseline")), key=lambda s: s["rms_s"])
           event, picks = _inputs(ctx, self.config)
           h = float(self.config.get("grid_km", 4.0))
           report = core.report_markdown(event, ranked, baseline, len(picks), h)
           ctx.upload_bytes("report.md", report.encode(), content_type="text/markdown")
           ctx.upload_bytes(
               "best_model.json",
               json.dumps(ranked[0], indent=2).encode(),
               content_type="application/json",
           )
           return StepResult(
               output_keys=["report.md", "best_model.json"],
               extra={"best_rms_s": ranked[0]["rms_s"], "ak135_rms_s": baseline["rms_s"]},
           )
   ```

   The independent searches can run side by side. `rank` waits for both and
   receives both parent keys in `ctx.input_keys`:
   `["search_low.json", "search_high.json"]`.

4. Confirm `"version"` is `"1.1.0"`; otherwise `version_exists` rejects the
   upload because `my-seismic@1.0.0` holds the one-step bundle. Dry-run in
   `/term` (about a minute):

   ```bash
   .venv/bin/python my-seismic-wf/run_local.py --data docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03 --workflow my-seismic-wf/workflow.json
   ```

5. In the chat column, lint, upload, and list versions:

   ```text
   !r4 workflow lint my-seismic-wf
   /workflow upload my-seismic-wf
   /workflow versions my-seismic
   ```

6. Run it, then inspect the results and download the report after completion:

   ```text
   /workflow run my-seismic --param bucket=<you>.default.seismic
   /workflow results <execution-id>
   !r4 files download report.md --bucket <you>.default.seismic-output -o report.md
   ```

Expected result:

- `versions` lists `1.0.0` and `1.1.0`. `/workflow run my-seismic` selects the
  highest; `/workflow run my-seismic@1.0.0 --param bucket=…` still selects the
  one-step version.
- Synthetic fallback (4 km, 163 solves, 54 s locally with NumPy): ak135 RMS
  **1.48 s** (mean −1.30 s); best-model RMS **0.21 s** (mean −0.01 s).
- Real picks: compare with the 2 km [tutorial answer key](../data/README.md) —
  ak135 1.32 s; best of 162 models 0.44 s; KRSO-1D v2 0.46 s. The coarser
  4 km grid gives somewhat different values.

At the ranking's top, **26 km and 28 km Moho depths tie** because the 4 km
grid cannot resolve depths 2 km apart; the report notes this too. Moho depth
trades off against velocity, so several models fit nearly equally. This is
science, not a bug.

## Lab 2.4: Extend and debug the workflow with the agent (30 min, slide 50)

Goal: turn an existing script into a fourth step and practise debugging.

Prerequisites: your three-step `my-seismic-wf/` bundle at version `1.1.0`.

1. Ask the agent to reuse the plotting code:

   > Turn docs/tutorial/workflows/legacy/plot_travel_times.py into a fourth
   > step 'plot' in my-seismic-wf, after 'rank'. Steps cannot use
   > matplotlib: standard library only (NumPy is allowed), write
   > travel_times.svg. Upload it with ctx.upload_bytes("travel_times.svg", …)
   > and declare "travel_times.svg" in StepResult.output_keys. Write and edit
   > the files with file_write and file_edit. Bump version in workflow.json to
   > 1.2.0. Dry-run it with run_local.py and run r4 workflow lint with
   > shell_exec before you finish.

   You may use your own script instead; bump the version before either upload.

2. Check the result against your hand-made steps. Confirm that it:

   - uses only the standard library and NumPy, not matplotlib;
   - reads picks from the input bucket, not the legacy script's hard-coded
     `DATA` path;
   - adds `depends_on: ["rank"]`, calls
     `ctx.upload_bytes("travel_times.svg", …)`, and declares
     `"travel_times.svg"` in `StepResult.output_keys`;
   - bumps the version to `1.2.0`; and
   - passes the dry run and `r4 workflow lint`.

3. Check that the local dry run produced the declared artifact:

   ```text
   !test -f local-run/local-output/travel_times.svg
   ```

   If the dry run fails, read the local traceback and ask the agent to fix the
   code with `file_edit`, then repeat the dry run and lint. A local failure has
   no server execution ID, so there is no `/workflow results <id>` to read and
   no uploaded version to patch.

4. After the dry run and lint pass, upload and run version `1.2.0`:

   ```text
   /workflow upload my-seismic-wf
   /workflow run my-seismic@1.2.0 --param bucket=<you>.default.seismic
   ```

   `/workflow run` returns an execution ID before the workflow finishes. Wait
   for a terminal status in the Work pane (`/work`, **Alt+W**), or open `/term`
   and run `r4 workflow watch <id>`. On success, inspect the results and confirm
   that they list `travel_times.svg`:

   ```text
   /workflow results <id>
   !r4 files download travel_times.svg --bucket <you>.default.seismic-output -o travel_times.svg
   ```

5. If the **server run** fails, skip the download and give the agent its real
   execution ID:

   > The server run failed. Read `/workflow results <id>`, find the cause, fix
   > it with file_edit, rerun the local dry run and lint, bump the patch
   > version in workflow.json (1.2.0 → 1.2.1), upload and rerun.

Expected result: a checked fourth step whose workflow results include a
downloadable `travel_times.svg`. Repair failures under new patch versions,
never by overwriting an existing upload.

### Optional: install a shared skill

If the facilitator names a catalogue, use its GitHub path:

```text
!r4 skill github install <owner>/<repo>/skills/<name>
```

Full URLs are unsupported; `/skills` lists installed skills.

## Lab 2.5: Diagnose and repair a broken workflow (20 min, slide 51)

Goal: use run output and logs to find a manifest fault, fix it, and re-run it
under a new patch version.

Prerequisites: each pair receives one broken bundle, generated by
`docs/tutorial/workflows/make_fault_set.py` into
`docs/tutorial/workflows/faults/`. Each `seismic-wf` copy has one
`workflow.json` fault and is named `seismic-<fault>`, version `1.0.0`.

Run only **one workflow at a time**. On the laptop, every step runs in the
same umrs container, so concurrent runs slow each other down substantially.

1. Upload and run your assigned bundle by its workflow name,
   `seismic-<folder>`. This example uses `f1-bad-entrypoint`:

   ```text
   /workflow upload docs/tutorial/workflows/faults/f1-bad-entrypoint
   /workflow run seismic-f1-bad-entrypoint --param bucket=<you>.default.seismic
   ```

2. Read the error and inspect the run using the relevant view:

   - Status and error per step: `/workflow results <id>` and
     `/workflow status <id>`.
   - A job's attempt timeline: `/job <id>`.
   - Activity and events: `/logs` (Activity pane) or **F9**.
   - Output from an in-process step: `/term`, then `./r4-local logs umrs`.
   - Follow a run to completion: Work pane (`/work`, **Alt+W**), or `/term`
     and `r4 workflow watch <id>`.

3. Fix `workflow.json`, bump `1.0.0` to `1.0.1`, then upload and re-run
   yourself or with the agent. Reusing `1.0.0` is refused with
   `version_exists`.

Expected result: the repaired `1.0.1` bundle runs successfully.

### Troubleshoot versioning, timeouts, and lint surprises

- If the version error shown above (`workflows.version_exists`) refuses the
  upload, bump the version (`1.0.0` → `1.0.1`) and upload again.
  `/workflow versions <name>` lists what is stored.
- If upload is refused before it is sent with
  ``workflow.json does not meet the upload contract — version: must be a semantic version MAJOR.MINOR.PATCH (ADR-113), got '1.0'``,
  write three numbers: `1.0.1`, not `1.0`. `r4 workflow lint` reports the same
  problem as `invalid_version`.
- If f3 times out but stays "running", wait for `search_high` to finish; only
  then is the run marked failed. Inspect `/workflow results <id>` afterwards.
- Passing lint does not prove the bundle runs. All four broken bundles pass;
  their only message is `name_differs_from_folder`, because folder `fN-…`
  contains workflow `seismic-fN-…`.

## Extend the analysis at home (slide 53)

1. Pick another ISC Bulletin event. Ask the agent to download it, or run
   `!.venv/bin/python docs/tutorial/tasks/eikonal/fetch_isc_picks.py --event <id> --out docs/tutorial/tasks/eikonal/data/<name>`,
   where `<id>` is the ISC event ID and `<name>` is the output folder.
2. Run your workflow on it and keep the ISC citation with your results.
3. Optionally, hold the model fixed and relocate the event by searching
   hypocentres and origin times instead of velocity models. The answer key
   fixes both to the ISC solution; a real study would not.
4. Finish any incomplete `plot` step from Lab 2.4.
