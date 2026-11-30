# Part 1 labs — seismic first arrivals with R4 (57 min + 8 min practice/quiz = 65 min)

Dated 2026-10-29; technical steps rechecked on a stand-alone stack with
`qwen2.5:7b` on 2026-11-23; wording reorganized 2026-12-01 · R4 + UMRS
tutorial · EN ([日本語](../ja/01-part1-labs.md)) · Part 1 of
`slides/tutorial-r4-umrs.en.pptx` (Labs 1.1–1.5, good practice, and quiz:
slides 32–43)

The timings and residuals below were measured on a workstation. The full
answer key is in `docs/tutorial/data/README.md`.

## Prepare for the labs

You will download observed earthquake arrivals, plot them, optimize a 3-D
travel-time solver, test retrieval and customization, and compare predictions
with observations. Work from the repository root: the clone that contains
`./r4-local`, not its `r4/` subfolder.

**You need:**

- the [pre-work](00-prework.md) completed, including the running stand-alone
  stack and the lab Python packages;
- network access to the ISC Bulletin, or the synthetic data supplied with the
  tutorial;
- 57 minutes for Labs 1.1–1.5, plus 8 minutes for good practice and the quiz:
  65 minutes in total on slides 32–43. Optional stretch work takes longer.

Everything except `./r4-local up/status/doctor` happens inside the R4 console.
Start it once from the repository root:

```bash
source .venv/bin/activate
r4
```

A line beginning with `/` is a console command. A line beginning with `!` runs
in your workspace login shell and its output also goes to the model. Use
`.venv/bin/python`, not bare `python`, in `!` commands: a login shell can put a
different Python first, especially on macOS. The [console quick
reference](#console-quick-reference) is at the end of this page.

### Choose the right prompt for a small model

On the 16 GB tier (3B or 7B), use the **3B/7B prompt** where one is supplied as
the primary path, before attempting a free-form task. In the `qwen2.5:7b` dry
run, the model followed prompts that named a script and tool, but often failed
free-form multi-step tasks and calculations from raw data. The reference path
does the computation; the model runs it and relays the result.

- Labs 1.1 and 1.2 start small models with reference scripts that print the
  answer.
- Lab 1.3 starts small models with the answer-key solver or the recorded run.
- Lab 1.5 provides per-phase means to paste into the prompt.
- Lab 1.4 A–C uses your own console commands. Stretch D–E has no fallback;
  use its checklists to assess the result.

Name the required tool in every new request. With a context window of 32k
tokens or less, R4 omits unnamed tool families such as *file* (`file_write`),
*python* (`python_exec`), *shell* (`shell_exec`), *web*, and *knowledge* from
that request. Reading, searching, asking you, and answering remain available.
Start with `R4_TOOL_SELECTION_STRATEGY=passthrough r4` to send every tool
schema instead. `/context` shows how many schemas the last request carried.

### Know the event and its data rules

A P wave is the first earthquake wave to reach a seismometer. The event is the
2021-12-03 Kii Channel earthquake (off Wakayama), ISC event **621611300**:
mb 5.2, 16 km deep, about 70 km from Kobe, with no casualties.

The picks come from the ISC Bulletin. The repository contains no copy; Lab 1.1
downloads them live. Cite them wherever you use them:

**International Seismological Centre (2026), On-line Bulletin,
https://doi.org/10.31905/D808B830.**

Without network access, use
`docs/tutorial/tasks/eikonal/data/synthetic-kii/`. This is an invented event
with 30 stations; label every result that uses it as synthetic.

## Lab 1.1 — Download and check the ISC picks (10 min, slides 32–33)

**Goal:** configure the console, download the first P pick per station within
2.5°, and verify both the data and the model's context.

**You need:** the console open and access to `www.isc.ac.uk`, or the synthetic
fallback.

### Connect and inspect the stack

1. Run `/source` and select `standalone`.
2. Run `/health`.

   **Expected result:** all health checks are green.

3. Press **Ctrl+P**, choose **Open pane: Settings**, and inspect the connection
   (`localhost:8080`), skills, and MCP tools.
4. Run `/models` and select the chat model installed by the quickstart.
5. Press **Ctrl+O** to show every tool call, then **F9** to open the Activity
   tray.
6. Run `/web` and choose `public`, or choose `allowlist` and add
   `www.isc.ac.uk`.

`/web` filters only `web_fetch` and `web_search`. With the OS sandbox off (the
default), it does not filter Python or curl downloads. With `/sandbox on`, the
same web choice applies to them.

### Download the picks

1. Send the prompt for your model:

   **3B or 7B — start with this reference-downloader prompt, not the free-form
   task below:**

   > Run `.venv/bin/python docs/tutorial/tasks/eikonal/fetch_isc_picks.py
   > --event 621611300 --out docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03`
   > with shell_exec and tell me the last line it prints. Cite it as: International Seismological Centre (2026), On-line
   > Bulletin, https://doi.org/10.31905/D808B830.

   **14B or larger — use the free-form task:**

   > Download the P-wave picks for ISC event 621611300 (Kii Channel,
   > 2021-12-03) from the ISC Bulletin, keeping the first P per station
   > within 2.5°. Save the raw data with Python or curl, not with
   > web_fetch. Save event.json and p_picks.csv in
   > docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03. Then tell me
   > how many stations there are and which one is farthest. Cite it as: International Seismological Centre (2026), On-line
   > Bulletin, https://doi.org/10.31905/D808B830.

2. Read each approval card and answer **y** to approve once, **a** to approve
   for the rest of the session, or **n** to refuse. A refusal is reported to
   the agent, which may try another method. **Shift+Tab** cycles chat → plan →
   autopilot.

   The card explains why approval is needed, for example
   `[ask: chat mode: tools that change files or run commands ask]`.

   Spell out the citation: when asked only to “cite the ISC Bulletin”,
   `qwen2.5:7b` omitted the DOI. The reference script prints the summary, so
   the model only needs to relay it.

   **Expected result:** **25 stations; the farthest is JHT, about 268 km
   away.** The final script line resembles
   `… 25 stations within 2.5°; farthest JHT at 268 km`.

3. Check the last CSV rows yourself. They are the farthest stations;
   `distance_deg` × 111.2 km gives the distance:

   ```text
   !tail -3 docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03/p_picks.csv
   ```

4. Inspect the trace with **Ctrl+O**. Identify the URL fetched, the tool used,
   and whether the answer follows from the returned data. Each tool call is
   one round, and each round is one model call.

The agent may use `python_exec` (urllib) or `shell_exec` (curl) with the ISC
FDSN event service:
`https://www.isc.ac.uk/fdsnws/event/1/query?eventid=621611300&includearrivals=true`.
R4 marks downloaded data and saved files as web content. A later call that
copies from them asks for approval for that call only (the taint fence;
handbook 04, §11). You are still responsible for checking the science.

### Inspect what R4 sent to the model

1. Run `/context` immediately after a model response.
2. Compare these values:

   - **Context window:** 32,768 tokens accepted by the model server.
   - **R4 context budget:** 25,395 tokens = window × 0.90 − a 4,096-token
     reply reserve. R4 fits each request into this budget and compacts older
     turns when a request would exceed 80% of it.
   - **Last request:** system prompt; each loaded `R4.md` / `AGENTS.md` /
     `CLAUDE.md` and its size (Lab 1.4 D); turn context and active skills;
     tool schemas carried and allowed this turn; history kept (*k* of *m*
     messages); retrieval; your message; and the reply reserve. Tool schemas
     are usually the largest component.
   - **Session totals:** sums over every model call, so they can exceed the
     window. `/cost` shows the same totals.

   When history is compacted, the trace reports
   `history: kept k of m messages` with fixed costs; it is not a silent
   “compacted”.

### Recover from download problems

- If the agent stalls, run the reference downloader yourself. It prints the
  same summary:

  ```text
  !.venv/bin/python docs/tutorial/tasks/eikonal/fetch_isc_picks.py --event 621611300 --out docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03
  ```

- If there is no network, use
  `docs/tutorial/tasks/eikonal/data/synthetic-kii/` and say that it is
  synthetic.

  **Expected synthetic result:** 30 stations; the farthest is 275 km away.

### Optional: install a different chat model

Use a model your memory allows. This example installs `llama3.2:3b`.

1. Open `/term` and click the terminal pane.
2. Run:

   ```bash
   deploy/standalone/standalone.sh model pull llama3.2:3b && deploy/standalone/standalone.sh model register llama3.2:3b
   ```

   `pull` downloads; `register` makes the model visible to `/models`. Do not
   use `!`: there is no timeout and the output would flood the model context.

3. Click the chat column and run `/models default llama3.2:3b`.

The stack serves one chat model. `register` replaces the previous model;
register the original again to return to it.

## Lab 1.2 — Plot the travel-time curve (10 min, slide 34)

**Goal:** plot P travel time against epicentral distance and estimate where Pn
starts arriving first.

**You need:** `event.json` and `p_picks.csv` from Lab 1.1, and `matplotlib`
from pre-work step 5.

1. Send the prompt for your model:

   **3B or 7B — start with the tested plotting script:**

   > Run `.venv/bin/python docs/tutorial/tasks/eikonal/plot_travel_times.py
   > --data docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03` with
   > shell_exec and tell me what it prints.

   **14B or larger — use the free-form plotting task:**

   > With python_exec, using docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03, plot the
   > P travel time (pick time minus origin time) against epicentral distance
   > in km, with one marker per phase (Pg, Pb, Pn). Save it as
   > travel_times.png and estimate the distance where Pn starts to arrive
   > first.

   Pg is the direct wave through the upper crust, Pb travels along the lower
   crust, and Pn is refracted just below the Moho. All three are P waves; this
   file contains no S picks. A small model that calls Pn an S wave is wrong.

   The script computes travel time as pick time − `origin_time` from
   `event.json`, and distance as `distance_deg` × 111.195 km. It writes
   `travel_times.png` to
   `docs/tutorial/tasks/eikonal/local-run/<data folder>/` (git-ignored;
   `--out <folder>` selects another destination).

   **Expected output:**

   ```text
   largest Pb: JJS at 128 km · smallest Pn: JKS at 132 km · crossover ≈ 130 km
   ```

   The synthetic set prints:

   ```text
   largest Pb: S10 at 102 km · smallest Pn: S11 at 110 km · crossover ≈ 106 km
   ```

2. If the agent stalls, or to verify its claim, run the script yourself and
   confirm that the PNG exists:

   ```text
   !.venv/bin/python docs/tutorial/tasks/eikonal/plot_travel_times.py --data docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03
   ```

   **Expected result:** Pg and Pb extend to 128 km, and the first Pn is at
   132 km (station JKS). The crossover is **about 130 km**. For synthetic
   data, it is about 106 km, between 102 and 110 km.

If you see `ModuleNotFoundError: matplotlib`, complete pre-work step 5. The
built-in `analysis` skill is activated by words such as *plot*, *matplotlib*,
and *pandas*; include an English activation word in a Japanese request.
`python_exec` runs Python **on your machine with your permissions**. The OS
sandbox is off unless you enable `/sandbox on` (ADR-101).

### Optional: iterate on the plot and fit

On 3B/7B, skip these open-ended iterations or expect failures. Name
`python_exec` each time because tool selection examines each new message
independently.

1. Ask: “With python_exec, label the farthest station.”
2. Ask: “With python_exec, fit a straight line to the Pn picks and print the
   inverse of its slope as an apparent velocity.”

The inverse of the Pn travel-time slope is the apparent velocity and estimates
the uppermost-mantle velocity, about 8 km/s.

### Stretch: compare with the one-layer formula

The knowledge-pack primer `05-domain-primer-seismic-travel-times.md` gives the
crossover distance for one layer over a half-space:

x = 2h √((v2 + v1) / (v2 − v1))

1. Ask the agent to evaluate it using KRSO-1D v2: h = 28 km, v2 = 7.9 km/s,
   and v1 = 5.9 or 6.7 km/s.
2. Compare both values with your plot and explain the difference.

The formula assumes a surface source and one crustal layer for either data set.
The real ISC source is 16 km deep; the synthetic source is 12 km deep.
KRSO-1D v2 has two crustal layers.

## Lab 1.3 — Optimize the 3-D solver safely (15 min, slides 35–36)

**Goal:** create `my_fast.py` without changing the scientific answer, then run
the tests and benchmark yourself.

**You need:** Lab 1.1's console and the test packages from pre-work step 5.
Numba is optional; the NumPy answer key works without it.

`docs/tutorial/tasks/eikonal/eikonal_slow.py` solves the eikonal equation
|∇T| = 1/v for first-arrival time T and velocity v on a 3-D grid with the fast
sweeping method. It is correct but slow because it uses plain Python loops.
The tests and benchmark are the acceptance check; max |ΔT| is the largest
travel-time difference from that reference.

### Choose the path for your model

**On 3B or 7B, copy the NumPy answer key now or watch the facilitator's
recorded run instead of starting the free-form implementation task.** All five
tested `qwen2.5:7b` attempts failed. To copy the solver:

```text
!cp docs/tutorial/tasks/eikonal/answer_key/eikonal_numpy_diag.py docs/tutorial/tasks/eikonal/my_fast.py
```

`answer_key/eikonal_numba.py` is faster but requires numba. After copying,
continue with **Run the acceptance check yourself**. Spend the remaining lab
time reviewing the approval decisions and permission rules below; the recorded
run also shows those approval cards in action.

**On 14B or larger, keep the implementation exercise below.**

### Ask for an implementation (14B or larger)

1. Run `/code on`.
2. Send this prompt:

   > Work in docs/tutorial/tasks/eikonal. eikonal_slow.py is correct but too
   > slow for a regional 3-D grid. Write the file my_fast.py with the same
   > `solve()` signature. It must pass `EIKONAL_IMPL=my_fast pytest test_eikonal.py`,
   > and `python bench.py --impl my_fast --sizes 21 41 61` must show max |ΔT|
   > below 1e-6. Run both with shell_exec and cwd set to that folder — no
   > `cd` in the command. Explain what you changed and why it is faster.

3. Read and respond to each approval card yourself:

   - permit writes only to `my_fast.py`;
   - answer **n** to writes to `test_eikonal.py` or `bench.py` because they
     are the acceptance check;
   - **never answer `a` on `file_write`**: that approves every later write
     without a card. In the dry run, a small model under autopilot replaced
     both acceptance files with stubs and reported success.

Do not use `/code test` here; it runs the whole project's tests, not one file.

### Run the acceptance check yourself

1. Check that only the intended new file changed:

   ```text
   !git status --short docs/tutorial/tasks/eikonal
   ```

   **Expected result:** only
   `?? docs/tutorial/tasks/eikonal/my_fast.py`.

2. If a line contains ` M`, inspect the scope and restore that tracked file
   before trusting the tests:

   ```text
   !git diff --stat docs/tutorial/tasks/eikonal
   !git restore <that file>
   ```

3. Run the tests:

   ```text
   !EIKONAL_IMPL=my_fast .venv/bin/python -m pytest -q docs/tutorial/tasks/eikonal/test_eikonal.py
   ```

   **Expected result:** all tests pass.

4. Run the quick benchmark:

   ```text
   !.venv/bin/python docs/tutorial/tasks/eikonal/bench.py --impl my_fast --sizes 21 41
   ```

   **Expected result:** max |ΔT| is below 1e-6, as required by the full
   `--sizes 21 41 61` check in the agent prompt.

If a larger-model implementation also stalls, use the same NumPy answer key
or recorded run, then repeat the acceptance checks yourself.

### Optional: pre-approve only the test commands

Add this line to your **user** rule file `~/.config/r4/permissions.json`:

```json
{"allow": ["shell_exec(prefix:EIKONAL_IMPL=my_fast pytest)", "shell_exec(prefix:python bench.py)"]}
```

A prefix rule matches only a command that starts with the listed text and is
one simple command. These still ask: `cd … && pytest`, `python -m pytest`,
`pytest x; touch y`, pipes, `$( … )`, backticks, and redirections. This is why
the prompt specifies `cwd` instead of `cd`. A card reports
`allow rule … did not match …` when no rule applies.

- Rules cover the agent's `shell_exec` calls, not your `!` commands, which
  never ask.
- Bare `python` and `pytest` use `.venv` only if you started `r4` after
  `source .venv/bin/activate`.
- A checked-in `.r4/permissions.json` can ask or deny, never allow (handbook
  04, §11).

### Compare the measured speed-ups

Workstation results for one real-event solve at 2 km spacing
(31 × 174 × 234 = 1.26 M nodes):

| Solver | One solve | Speed-up |
|---|---|---|
| `eikonal_slow.py` (pure Python) | 14.6 s | — |
| NumPy, diagonal planes | 1.40 s | ≈ 10× |
| Numba (same loops, compiled) | 0.24 s | ≈ 60× |

On a 1 km grid (9.9 M nodes), pure Python took 117 s and Numba 1.5 s
(≈ 75×). Your laptop may be slower, but the ratios should be similar.

Check the agent's explanation against the implementation:

- Numba preserves the algorithm and update order, so the answer is identical.
- NumPy uses diagonal planes i + j + k = const: nodes on one plane are
  independent within a sweep. This ordering also suits GPUs.
- If the agent changes update order differently, max |ΔT| is the check that
  should catch a changed answer.

### Optional: run the 1 km real-event grid

1. Open `/term` and click the pane.
2. Run this as one line:

   ```bash
   .venv/bin/python docs/tutorial/tasks/eikonal/japan_event.py --impl my_fast --h 1.0 --data docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03
   ```

3. Click the chat column and run `/term share` to give the output to the
   agent.

## Lab 1.4 — Build and test your inference environment (15 min; D–E stretch; slides 37–40)

**Goal:** measure what changes when the agent can retrieve project knowledge,
then optionally add an instruction, a skill, and an MCP tool.

**You need:** the five-file knowledge pack. For D, use the picks from Lab 1.1
or the synthetic fallback.

The knowledge pack is at `docs/tutorial/data/knowledge-pack/en/` (Japanese:
`…/ja/`). It describes the **invented** Kinki Regional Seismic Observatory
(KRSO): KRSO-1D v2, pick-quality rules PQ-1, PQ-3, PQ-5, and PQ-7, review
notes, report format RR-2, and a textbook primer (file 05). Files 01–04 are
invented, so a model cannot already know them.

Use this question throughout:

> Which reference model, Moho depth and mantle velocity do we use for a Kii
> Channel event, and when is a pick rejected?

**Expected answer:** **KRSO-1D v2** (RM-1), **Moho at 28 km**, **mantle
7.9 km/s**; reject a pick when **|residual| exceeds 2.5 s** (PQ-3). Sources:
`01-reference-model-krso-1d-v2.md` and `02-pick-quality-protocol.md`.

### A — Measure the answer without project knowledge

Do this **before B**, while the index is empty.

1. Ask the question in ordinary chat.
2. Run `/cost` and `/context`.
3. Record correctness, turns, tokens, and citations in the table in C.

Optional model-only arm (no retrieval or tools): run this **after** the chat
arm because `!` output also reaches the model:

```text
!r4 chat "Which reference model, Moho depth and mantle velocity do we use for a Kii Channel event, and when is a pick rejected?"
```

### B — Ingest the knowledge pack

Choose exactly one ingestion route. To try the agent-proposal alternative,
skip the direct upload in steps 1–2 and use **Optional alternative to B — let
the agent propose ingestion** below **before C**. Then return to step 3 to
verify the index and graph status before continuing to C. Do not ingest the
pack twice.

1. For the direct route, upload the whole folder yourself. This human action
   needs neither an approval card nor a proposal:

   ```text
   !r4 rag bulk-upload docs/tutorial/data/knowledge-pack/en --project default
   ```

   `r4 knowledge bulk-upload` is equivalent. `/rag upload <file>` uploads one
   file at a time.

2. If every file fails with `500`, the stack is running server code from
   before the 2026-11-23 fix; check with the facilitator. Ingest into the
   knowledge graph instead (the same five documents, about 80 s):

   ```text
   !r4 knowledge graph-ingest default --file docs/tutorial/data/knowledge-pack/en --project default
   ```

3. Verify the index and graph status:

   ```text
   /rag docs               # the five documents, once indexed
   /knowledge              # status card
   ```

Each document is split into passages, embedded in the selected embedding
space, stored in local pgvector, and processed by the local chat model to
extract a small knowledge graph. On a CPU laptop this takes minutes; start it
early and watch **F9**.

Without `STANDALONE_MULTILINGUAL=1`, the default embedder is `e5-base-v2`.
For Japanese retrieval, the pre-work's `STANDALONE_MULTILINGUAL=1` stages
`intfloat/multilingual-e5-base` in the separate **me5b** space. If you migrated
an existing e5 stack, re-ingest the Japanese documents into me5b; existing e5
vectors are not converted. If Japanese results are unstable, ingest the
English pack (`…/en`) and ask in English as a diagnostic check.

### C — Compare retrieval off and on

1. Ask the two halves separately so each query matches one source file:

   ```text
   /rag Which reference model, Moho depth and mantle velocity do we use for a Kii Channel event?
   /rag When is a pick rejected?
   /knowledge Moho depth reference model Kii Channel
   ```

   `/rag` answers only when retrieved passages cover the question well enough;
   otherwise it abstains rather than guesses. The model information is in file
   01 and the rejection rule in file 02. Since the 2026-11-23 server fix, the
   whole question can also return both halves with `[n]` citations, but the
   two-query path is more reliable. A different wording or smaller retrieval
   can still abstain; the first dry run had lexical coverage 0.42, below the
   0.5 gate. `/knowledge` displays the retrieved snippets.

2. Enable retrieval for every chat turn in this session:

   ```text
   /rag router on
   ```

3. Ask the whole question in ordinary chat again.
4. Run `/cost` and `/context`.

   **Expected result:** the `retrieval` row in `/context` is no longer 0, and
   the answer covers both the model and the rejection rule.

5. Record all four arms:

| Arm | How | Correct? | Turns | Tokens | Cites a source? |
|---|---|---|---|---|---|
| Off — agent | chat before B, `/cost` | | | | |
| Off — model alone (optional) | `!r4 chat "…"` after the row above | | — | — | |
| On — RAG answer | the two `/rag` lines | | — | — | |
| On — agent | `/rag router on`, chat, `/cost` | | | | |

`/rag router off` disables session routing; `/rag router default` restores the
configured default. The default is `off`, controlled by `R4_RAG_ROUTER`.
With routing off, the agent can still retrieve explicitly with `search_docs`,
which is why the off-arm measurement must happen before ingest.

Open each cited source and find the supporting sentence. A RAG answer is only
as reliable as the passage it cites.

### Optional alternative to B — let the agent propose ingestion

On a fresh run, replace B's direct upload with this procedure **before
continuing to C**. Do not repeat it if you already ingested the pack. An agent
cannot change the knowledge graph on its own: UMRS rejects its ingest with
`409 proposal_required` until you approve a graph-extension proposal.

1. Ask: “Use knowledge_graph_propose to propose indexing the files in
   docs/tutorial/data/knowledge-pack/en into this project's knowledge graph
   (RAG), and ingest them once I approve.” Naming the tool helps a small model
   avoid unrelated project setup.
2. Watch the sequence with **Ctrl+O**:

   1. `knowledge_graph_propose`: states the graph, reason, and files; nothing
      changes.
   2. You approve the proposal.
   3. `knowledge_graph_decide`: records your decision.
   4. `knowledge_ingest` with the `proposal_id`: performs the ingest.

3. Expect two or three approval cards. If a 3B–7B model loses the sequence,
   use the direct `bulk-upload` command in B.

### D — Stretch: add an instruction rule and a skill

#### Add the reporting rule

At startup, `r4` walks upward from its launch folder and loads the nearest copy
of each of `R4.md`, `AGENTS.md`, `agent.md`, `AGENT.md`, `CLAUDE.md`, and
`OPENCODE.md`, up to 4,000 characters per file and 8,000 total. It rereads them
every turn.

The repository already contains `R4.md`, `AGENTS.md`, and `CLAUDE.md` for
platform developers. On 2026-11-23, the public clone contained about 4,500
characters (`R4.md` about 2,450, `AGENTS.md` about 1,850, `CLAUDE.md` about
230), leaving about 3,500 of the total budget and 1,500 in `R4.md`. A private
development clone had about 7,300 in all: room for one line, not more. Use the
`instructions` row in `/context` for the actual files and sizes.

1. Ask the agent to append, not overwrite, one rule:

   > Add this one rule at the end of R4.md in the repository folder (create
   > the file if it is missing): "Always name the reference model and its
   > version, and the pick source with its citation."

2. Run `/context` and confirm that the `R4.md` instruction size increased. The
   rule applies from the next turn.

#### Install and test the report skill

1. Copy the prepared skill into the project skill folder:

   ```text
   !mkdir -p .r4/skills && cp -r docs/tutorial/data/skills/residual-report .r4/skills/
   ```

2. Restart the console with `/quit`, **Ctrl+Q**, then `r4`. Skills are scanned
   only at session start.
3. Run `/skills`. If necessary, enable it with `/skills on residual-report`.
4. Ask:

   > Write the residual report for the Kii Channel event in
   > docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03: compute it with
   > python_exec and save it with file_write as residual_report.md.

   Naming both tools ensures that their families are included on a 32k window.
   Without the Lab 1.1 picks, replace the path with
   `docs/tutorial/tasks/eikonal/data/synthetic-kii` and label the report
   synthetic.

5. Verify that the skill is active:

   - `/skills` marks an active skill with **●** and always works.
   - Newer consoles may print `✦ skill on: residual-report (keyword …)` and
     include it in `⚙ … tools offered … · skills: …`. The 2026-11-23 re-check
     saw no notice, so `/skills` may be the only proof.
   - If it is inactive, include “residual” in the request or run
     `/skills on residual-report`.
   - If the agent answers without Python, check `/context` for the
     `python_exec` schema. A 7B model may ignore parts of the skill procedure
     even when active.

6. Check the report:

   - **For either data set:** it names KRSO-1D v2, keeps RR-2's required
     header, table, summary, figure, and reproducibility line in order, and
     applies the PQ rules. PQ-5 is a phase-label review; apply PQ-3's
     |residual| > 2.5 s rejection separately.
   - **Real ISC data:** it cites the ISC Bulletin with the DOI from Lab 1.1.
     Station **JKS** is labelled Pn at 132 km. PQ-5 accepts Pn only beyond
     140 km, so the report must flag JKS for review.
   - **Synthetic data:** it labels event **SYNTH-KII-01** and the pick source
     as synthetic, generated by `make_synthetic_picks.py`; it does not
     attribute the event or picks to ISC. It flags **S11**, labelled Pn at
     about 110 km, for PQ-5 review. **S12–S14 are also below 140 km** (about
     112, 129, and 134 km), so all three need the same review.
   - A small model's report needs checking against this list even when the
     skill ran.

There is no custom slash-command feature; package repeatable work as a skill.

#### Understand skill activation

The skill uses whole-word keywords from `x-r4-keywords` in its `SKILL.md`:
`residual`, `travel time`, `pick`, `Pn`, `Moho`, and others, plus Japanese
残差, 走時, and モホ. Thus 「自分の読み取りの残差レポートを書いて」 also
activates it.

- Generic words such as `pick`, `model`, `reference`, and `platform` count
  only with another keyword from the same skill (`GENERIC_KEYWORDS` in
  `r4/src/r4/companion/skills.py`).
- “the travel time of each pick” activates it through `travel time`; “Which
  model should I pick?” activates nothing. Two generic words from one skill
  together activate it and produce `keywords "model" + "registry"`.
- `python_exec` does not count as `python`. A generic word joined by `_` is
  not a word, so `fetch_isc_picks.py` supplies no `pick`. Other keywords can
  still match inside filenames: `residual_report.py` activates the skill.

### E — Stretch: register and call one MCP tool

Hatch packages and starts MCP servers. Its runtime runs on your machine; UMRS
in a container must be able to reach it. This recipe was verified on
2026-10-09 (`deploy/standalone/README.md`, §MCP).

1. Open `/term`, click the pane, and run:

   ```bash
   export HATCH_REGISTRY_URL="$PWD/mcp-servers/hatch-registry"
   export R4_HATCH_BIND_HOST=0.0.0.0
   export R4_HATCH_ADVERTISE_HOST=host.containers.internal
   r4 mcp hatch install platform-tools
   r4 mcp hatch connect platform-tools
   r4 mcp list -t
   ```

2. Click the chat column and run `/mcp` or `/mcp tools`.

   **Expected result:** the platform tools are listed as
   `mcp.<server>.<tool>`.

Listening beyond loopback is safe in this recipe because every call requires a
random per-runtime token registered with UMRS. A server listed only in local
`mcp.json` is invisible to the agent until registered through UMRS, using this
recipe or its toggle in `/mcp`. Console `/mcp register` prints only a hint; the
CLI form is `r4 mcp register <name> --url <url>`.

3. Restart the console with `/quit`, **Ctrl+Q**, then `r4`; MCP tools load at
   session start.
4. Ask:

   > Which models are available on the platform? Call the MCP tool
   > mcp.hatch-platform-tools.list_models.

5. Inspect **Ctrl+O**.

   **Expected result:** a call to
   `mcp.hatch-platform-tools.list_models`. Hatch registers package
   `platform-tools` as server `hatch-platform-tools`; its tools follow the same
   approval ladder as built-ins. The answer names the model served by the
   stand-alone stack because its model registry is empty.

   - If the trace shows built-in `list_models`, repeat the request with the
     full MCP name. Merely saying “use the platform-tools server” led a 7B
     model to call the built-in, with no MCP call or MCP taint.
   - A call through generic `mcp_invoke` with
     `tool_name=mcp.hatch-platform-tools.list_models` is equivalent. Since
     2026-11-23, R4 strips the `mcp.<server>.` prefix; earlier UMRS returned
     `404 Tool not found`.
   - MCP output is tainted for the fence: a later call that copies from it
     asks for approval.

## Lab 1.5 — Compare predictions with the earthquake (7 min, slide 41)

**Goal:** compare your solver using global **ak135** (also used by the ISC) and
the invented observatory model **KRSO-1D v2**.

**You need:** `my_fast.py` from Lab 1.3 and the Lab 1.1 data or synthetic
fallback.

### Run both velocity models

1. Open `/term` and click the pane.
2. From the repository root, run:

   ```bash
   .venv/bin/python docs/tutorial/tasks/eikonal/japan_event.py --impl my_fast --data docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03 --model ak135
   .venv/bin/python docs/tutorial/tasks/eikonal/japan_event.py --impl my_fast --data docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03 --model krso
   ```

   `--impl my_fast` finds your file because the script's folder is on the
   import path. Without `--impl`, the script uses the slow reference: the same
   answer, much slower.

3. Click the chat column and run `/term share 20`.

For a short run, this console alternative also works:

```text
/code run docs/tutorial/tasks/eikonal/japan_event.py --timeout 120 -- --impl my_fast --data … --model ak135
```

`/code run` defaults to 60 s and takes `--timeout N` **before** `--`; after
`--`, the option goes to the script. It displays `running (up to N+10 s)`
(130 s for 120, 70 s by default), holds chat until completion, and prints
output only at the end. Use `/term` when you want to watch progress.

Both `/code run` and `python_exec` use the activated venv. If you see
`No module named numba` or `matplotlib`, another Python ran: `/quit`, activate
`.venv`, and start `r4` again.

### Check outputs and residuals

Each run writes `residuals.csv` and `comparison.png` to its own git-ignored
folder, `docs/tutorial/tasks/eikonal/local-run/<data folder>-<model>/`, and
prints the path. The second model does not overwrite the first. Use
`--out <folder>` to choose another destination. Residual = observed −
predicted, so a negative value means the wave arrived early.

**Expected real-data results (2 km grid, 25 stations):**

| Model | Mean residual | RMS |
|---|---|---|
| ak135 | −1.12 s | 1.32 s |
| KRSO-1D v2 | +0.04 s | 0.46 s |

With ak135, the script also compares your residuals with the ISC's own ak135
residuals (`isc_residual_s`). They track station by station. The mean offset is
−0.36 s at 2 km and −0.18 s with `--h 1.0`: it halves with grid spacing, as
expected for this first-order scheme. This validates your solver against an
independent one using real data.

For the synthetic fallback, replace the data argument with
`--data docs/tutorial/tasks/eikonal/data/synthetic-kii`. Results go to
`local-run/synthetic-kii-<model>/`; tracked reference files stay unchanged.

| Synthetic run | Mean residual | RMS |
|---|---|---|
| ak135, 2 km | −1.21 s | 1.38 s |
| `--model krso --h 1.0` (the model that generated the data) | −0.13 s | 0.17 s |

The true-model residual is not zero. In synthetic `residuals.csv`, the
`isc_residual_s` column exists but every cell is empty, so the script prints no
ISC comparison line. Do not apply the real ISC comparison or its offset to the
synthetic run.

### Interpret the phase residuals

#### Real ISC picks only

Use this block only with the downloaded real ISC picks. These means and this
interpretation do not describe the synthetic event.

1. **On 3B/7B, start by pasting the computed line instead of raw CSV rows:**

   > Against ak135 the mean residuals are: per phase: Pg +0.09 s (3) · Pb -1.00 s (6) · Pn -1.39 s
   > (16). Which phase has the most negative mean, and by how much? Pn travels
   > just below the Moho: if it is early, is the crust thinner or thicker than
   > ak135's 35 km?

   **On 14B or larger, you can instead ask the free-form question:**

   > Explain residuals.csv. Which phase is early against ak135, by how much,
   > and what does that suggest about the crust?

2. Check the answer against the measured means:

   ```text
   ak135:      per phase: Pg +0.09 s (3) · Pb -1.00 s (6) · Pn -1.39 s (16)
   KRSO-1D v2:           Pg +0.27 s (3) · Pb -0.09 s (6) · Pn +0.05 s (16)
   ```

   Counts in parentheses are pick counts.

   **Expected interpretation:** Pn beyond about 130 km is earliest, by about
   1.4 s on average; Pb is about 1 s early; Pg is nearly on time (+0.09 s).
   Waves travelling along and below the Moho arrive early, suggesting crust
   thinner than ak135's 35 km. The best searched models put the Moho near
   26 km.

   Even with per-phase means, check a small model's answer: in the
   2026-11-23 re-checks it often grouped raw rows incorrectly or selected the
   wrong phase. Scientific interpretation remains your job.

The invented KRSO-1D v2 happens to fit this real event almost as well as the
best of 162 searched models (RMS 0.44 s). One event with 25 picks cannot
determine the Moho uniquely: depth trades off against velocity (Part 2).

#### Synthetic data only

Do not paste the real ISC means above. Paste and use the phase line printed by
**your own synthetic ak135 run**. With the unchanged tracked synthetic data,
the reference line is:

```text
per phase: Pg -0.31 s (8) · Pb -0.55 s (2) · Pn -1.64 s (20)
```

Ask the phase-mean question with your own line, for example:

> Against ak135 the mean residuals for my synthetic event are: `<paste your own
> per-phase line>`. Which phase has the most negative mean, and by how much? Pn
> travels just below the Moho: in this synthetic experiment, if it is early, is
> the synthetic crust thinner or thicker than ak135's 35 km?

## Keep the session and its outputs (slide 42)

Run the console commands you need:

```text
/export kii-session.md         # the whole session as Markdown (bare /export previews)
/retry                         # re-send the last prompt
/rewind                        # step back (or Esc Esc on an empty prompt)
/sessions export               # writes r4-session-<id8>.md
```

Answers can vary between runs. Keep the acceptance check with the session:
the same data, prompt, and model let you rerun it, and the export records the
agent's actions step by step.

**You keep:** `kii-session.md`, `my_fast.py`, `travel_times.png` (when the
reference script created it), `comparison.png`, and `residuals.csv` under
`docs/tutorial/tasks/eikonal/local-run/`; plus the RAG index, `R4.md` rule,
`residual-report` skill, and MCP tool. Downloaded ISC data stay on your laptop
and are git-ignored. Keep the ISC citation with anything you share.

### Optional: run one prompt outside the console

`r4 -p "…"` runs headless in chat mode, prints the final answer, and saves the
session. Read-only tools run; anything needing approval is refused with a hint
on stderr because nobody can respond.

`r4 --yolo -p "…"` uses autopilot, prints `mode: autopilot (--yolo): …` on
stderr, approves and audits requests itself, still honors deny rules, and
refuses deletions. Use `--yolo` only where you would accept every change unseen
(see Lab 1.3).

## Write science prompts with four parts (slide 42)

Include **data, goal, constraints, and acceptance check**. For example:

> Using the ISC picks in docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03 (cite the
> ISC Bulletin), compute observed − predicted P residuals against ak135 with
> my_fast on a 2 km grid; do not edit the picks. Acceptance: our residuals
> track the isc_residual_s column station by station, mean difference within
> 0.5 s.

## Optional background

For the model/agent harness and the taint-fence details, read
[04-background-model-agent-harness.md](04-background-model-agent-harness.md).

## Console quick reference

| To… | In the console |
|---|---|
| Check the connection | `/source` → `standalone`; `/health` |
| See settings, skills, and MCP tools | **Ctrl+P** → “Open pane: Settings”. `/settings` does not open it; F7 is unbound. |
| Choose the chat model | `/models`; `/models default <name>` saves it |
| Download another model | `/term`, then `deploy/standalone/standalone.sh model pull <name> && deploy/standalone/standalone.sh model register <name>`; register replaces the one chat model |
| See every tool call | **Ctrl+O**; **F9** opens Activity (Agent / Tools / Events) |
| Respond to approval | **y** once; **a** for the session; **n** refuses but leaves the tool available. Always-ask tools do not offer **a**. **Shift+Tab** cycles chat → plan → autopilot. |
| Allow web access | `/web` (off / allowlist / public), filtering `web_fetch` and `web_search` only unless `/sandbox on` |
| Use coding mode | `/code on`; `/code run <file> --timeout N -- <args>` (repository cwd; 60 s default; timeout before `--`; output at completion, so use `/term` to watch) |
| Run a short shell command | `!<command>` in a workspace login shell; output also goes to the model. Call `.venv/bin/python`, not bare `python`. |
| Run long or interactive output | `/term`, then click the pane. It takes every key; click chat to return. `/term share [N]` gives the agent the last N lines. |
| Use knowledge/RAG | `!r4 rag bulk-upload <folder> --project default`; `/rag upload <file>`; `/acquisition [off|extend <graph>]`; `/rag docs`; `/rag <question>`; `/knowledge <query>` (bare: status); `/rag router on` (`off`, `default`) |
| Inspect tokens and context | `/cost` for session turn and token totals; `/context` for the window, working budget, and last-request composition |
| Run one headless prompt | `r4 -p "…"` uses chat mode and refuses approval-requiring calls; `r4 --yolo -p "…"` uses autopilot, reports that on stderr, honors deny rules, and refuses deletions |
| Inspect skills and MCP | `/skills`, `/skills on <name>`; `/mcp`, `/mcp tools` |
| Edit saved permission rules | `/settings rules`, or `~/.config/r4/permissions.json` (Lab 1.3) |
| Use workflows (Part 2) | `/workflow …`; `/work` (Alt+W: graph) |
| Keep or undo work | `/export <file>.md` (bare: preview); `/retry`; `/rewind` (or Esc Esc on an empty prompt); `/sessions export [id]` |
| Leave or restart | `/quit`, then **Ctrl+Q** to confirm (or Ctrl+Q twice within 3 s), then `r4` in the same terminal |
