# Tester runbook for macOS and Windows WSL2

Dated 2026-11-23 · R4 + UMRS tutorial.

Test the pre-work, Lab 1.1, and Lab 2.2 as an attendee would. Send your results
with the [tester report template](tester-report-template.md) to `<CONTACT>` by
`<REPORT_BY>`.

The tutorial has run live only on Linux. The pre-work page lists macOS and
Windows 11 + WSL2 as "best effort (not yet tested)", and the one-command setup
has not run on either platform (`deploy/standalone/README.md`, "Not yet run
live"). Your results determine what we tell attendees using those machines.

## Prepare for the test

Use a machine or user account that has not run the stack before, the attendee's
clone, and the attendee's commands. Allow about 2 hours:

- Pre-work: 30–60 minutes, mostly downloads.
- Lab 1.1: 10 minutes planned.
- Lab 2.2: 20 minutes planned.
- Additional time for notes.

You also need a reliable network, a screenshot tool, and either a stopwatch or
clock times for the start and end of every step.

Follow these attendee pages; this runbook adds only the timing and reporting
instructions:

- `docs/tutorial/en/00-prework.md` (or `ja/00-prework.md`)
- `docs/tutorial/en/01-part1-labs.md`, cheat sheet and Lab 1.1
- `docs/tutorial/en/02-part2-labs.md`, Lab 2.2

Record every place where you must guess, search the web, or do something the
page does not explain. These are the most important findings. Do not send
configuration files or anything from `~/.config/r4`; they contain access
tokens. The command outputs requested below contain none.

## Review the known platform notes

These notes come from `deploy/standalone/README.md`,
`docs/user-manual/29-standalone-deployment.md` ("Prerequisites per OS"),
`deploy/standalone/lib/preflight.sh`, and the facilitator guide. Record any
other platform issue as a finding.

### Test on macOS (Apple silicon)

- **Engine:** Use either Podman with a Podman machine and Docker Compose v2 as
  its compose provider (`brew install podman docker-compose`), or Docker
  Desktop with Compose v2 included and running. If Docker Desktop is installed
  but not running and no Podman machine exists, `./r4-local up` stops and asks
  you to start Docker Desktop or select `STANDALONE_ENGINE=podman` inline in
  the complete `up` command from pre-work step 3. Record which engine you use.
  If possible, run once with each engine; a second user account keeps them
  separate.
- **Podman machine:** `./r4-local up` creates, starts, or resizes it only after
  your yes (or `--yes`). Otherwise, it prints the exact command
  (`podman machine stop && podman machine set --memory … --cpus … && podman
  machine start`). It needs 8 GB when the model runs on the Mac's own Ollama,
  or 16 GB when the model runs inside the machine; the Mac keeps at least
  4 GiB. Its disk is a sparse file on the Mac's disk. Building images with
  `STANDALONE_BUILD=1` consumes about 16 GB that the machine never returns.
- **Docker Desktop memory:** Check Settings > Resources > Memory. The setup
  check prints the required amount.
- **Ollama app:** Install it from https://ollama.com/download if possible. The
  model then uses Metal instead of the CPU inside the VM, and the VM needs only
  about 8 GB. On a 16 GB Mac without the app, the VM needs 16 GB and starves
  macOS (`deploy/standalone/README.md`, Requirements). The app must serve a
  32,768-token window: `./r4-local up` offers
  `launchctl setenv OLLAMA_CONTEXT_LENGTH 32768` and an Ollama restart. Setup
  selects `qwen3:30b` at ≥ 48 GB. Below 48 GB, it selects `qwen2.5:14b` with
  the app on ≥ 24 GB Apple silicon, and `qwen2.5:7b` without the app. Record
  the selected model and whether you used the app.
- **Host tools:** `xcode-select --install` provides most of them. Setup names
  any missing tool.
- **Console Python:** `!` in the console runs a login shell. On macOS, this can
  put another `python` ahead of the activated one, so always type
  `.venv/bin/python` as the attendee pages do.

### Test on Windows 11 + WSL2 (Docker Desktop)

- **Use WSL2 for everything.** Native Windows is unsupported because the
  console binary has no Windows build. Run every step below in the WSL2
  distribution's terminal.
- **Enable Docker Desktop WSL integration** for your distribution. Compose v2
  is included.
- **Check memory.** The stack sees the WSL VM's limit. If it is under 16 GB,
  setup prints the fix: in Windows, edit `%UserProfile%\.wslconfig` to contain

  ```text
  [wsl2]
  memory=16GB
  ```

  Then run `wsl --shutdown` in PowerShell and reopen the terminal. Under Docker
  Desktop, the check measures the memory Docker's VM reports, in a line reading
  `Docker Desktop VM … GiB`, but the suggested fix is still the `.wslconfig`
  change (`deploy/standalone/lib/preflight.sh`). Record the line you see and
  whether the fix works.
- **systemd:** With Docker Desktop, disabled systemd is only a warning. Rootless
  Podman requires it, but this runbook does not cover rootless Podman.
- **Keep the clone on the Linux file system**, for example under `~`, not under
  `/mnt/c`.
- **Expect slow model responses.** Under WSL2, the model runs inside a container
  by default and uses the CPU unless an NVIDIA GPU is passed through.

### Check both platforms

- Free ports 8080 and 5555–5563, and install `git`, `python3`, `curl`, `nc`,
  `openssl`, [`uv`](https://docs.astral.sh/uv/), and
  [`bun`](https://bun.sh) ≥ 1.3.14. Setup explains how to install `uv` if it is
  missing. To install `bun`, run
  `curl -fsSL https://bun.sh/install | bash`, then open a new terminal.
- `./r4-local up` should print neither "predates umrs-docmodels" nor "has no
  umrs.extensions entry points"; the image was re-pinned on 2026-11-23. If you
  see either warning, record it because your stack is running an old image.
- `./r4-local doctor` ends with an `ollama parallel slots` hint and a
  `plane conformance` warning. Both are for developers and are not failures.

## 1. Record the machine (report section A)

In the terminal you will use—macOS Terminal or the WSL2 distribution—run the
commands for your engine:

```bash
uname -a
git --version
bun --version
uv --version
docker version
docker compose version
podman version
podman machine inspect
```

Run the `podman …` commands only with Podman and the `docker …` commands only
with Docker. On macOS, also run `sw_vers`. On WSL2, also run
`cat /etc/os-release` and run `wsl --version` in Windows PowerShell. Note the
Docker Desktop version from its About window.

## 2. Run the timed pre-work (report section B)

Follow `00-prework.md` from §1. For every row, record the start and end times
and PASS / FAIL. If a step needs a retry, mark it FAIL and add a note even when
the retry succeeds.

| Step | Action | PASS when |
|---|---|---|
| B1 | Install the prerequisites named by the page and the platform notes above: engine, `bun`, `uv`, and host tools | All are present. Time this step separately because it varies most |
| B2 | Follow page §2: run `git clone --recurse-submodules <REPO_URL>` (the page has the exact URL), then `cd r4`, then `git submodule update --init umrs` | The folder exists and `umrs/` is not empty. Also record `git rev-parse --short HEAD` |
| B3 | Follow page §3: run the complete command for your verified engine (`STANDALONE_ENGINE=<docker\|podman> STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up`), answering its questions as an attendee would. Note every question and your answer | It finishes the smoke test—one chat, one document upload, and one query—without an error. Note the selected model and engine/profile |
| B4 | Follow page §4: run `./r4-local status`, then `./r4-local doctor` | The ✓ / ✗ lines above the two developer lines are all ✓ |
| B5 | Follow page §4: run `source .venv/bin/activate`, then `r4`. In the console, use `/source` to select `standalone`, then run `/health`, `/models`, and the chat message *Say hello in one sentence.* | The console opens with panes rather than the plain line interface, `/health` is all green, and you receive a one-sentence answer. Record how many seconds the answer takes |
| B6 | Follow page §5: in the console, run `!uv pip install --python .venv/bin/python matplotlib pandas numba`, then `!.venv/bin/python -c "import numpy, matplotlib, pandas, pytest; print('labs ok')"`, then `!.venv/bin/python -c "import numba; print('numba ok')"` | The required imports print `labs ok`. If only the optional `numba` check fails, note the failure and continue |
| B7 | Follow page §5: enter `/quit`, then Ctrl+Q. In the terminal, run `./r4-local check --tutorial` | No row is FAIL and the last line is `Ready for the tutorial (WARN rows are optional).` Paste the whole table into the report either way |

Take screenshots of the console after B5, including `/health`, and the B7
table for the report.

If a step fails:

1. Paste the last 50 lines of the terminal into the report.
2. Run `./r4-local doctor` and paste its output.
3. If the console does not start, activate `.venv`, run `r4 doctor`, and paste
   that output instead.
4. Try the fix suggested by the error message, note what you tried, and
   continue if possible.

## 3. Run the timed Lab 1.1 (report section C)

From the repository folder, open the console with
`source .venv/bin/activate`, then `r4`. Follow Lab 1.1 in
`01-part1-labs.md` step by step.

The console's appearance and controls—panes, Ctrl+O, F9, approval cards as
drawn, `/web`, and `/term`—have not been checked on a real screen yet
(facilitator guide, "Track items not verified live"). Screenshots are especially
useful here.

| Step | Action | PASS when |
|---|---|---|
| C1 | In “Connect and inspect the stack,” steps 1–2: run `/source`, then `/health` | All indicators are green |
| C2 | In “Connect and inspect the stack,” step 3: press Ctrl+P, then choose "Open pane: Settings" | The pane shows `localhost:8080`, skills, and MCP tools. Take a screenshot |
| C3 | In “Connect and inspect the stack,” step 4: run `/models` | The quickstart's model is listed. C3b below is optional |
| C4 | In “Connect and inspect the stack,” step 5: press Ctrl+O, then F9 | Verbose trace is on and the Activity tray opens. Take a screenshot of each |
| C5 | In “Connect and inspect the stack,” step 6: run `/web`, then choose `allowlist` with `www.isc.ac.uk`, or choose `public` | The setting is accepted. Take a screenshot |
| C6 | In “Download the picks,” steps 1–2: on 3B/7B, send the reference-downloader prompt as the primary path; on 14B or larger, send the free-form prompt. Answer the approval cards with **y** | The answer relays `25 stations within 2.5°; farthest JHT at 268 km` and the citation. Record the number of approval cards and the card's first line (`[ask: chat mode: …]`). Take a screenshot of one card |
| C7 | In “Download the picks,” step 3, check the data yourself with `!tail -3 docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03/p_picks.csv` | For real picks, the last row is `JHT`; for `synthetic-kii`, it is `S30` |
| C8 | In “Inspect what R4 sent to the model,” steps 1–2: run `/context` and compare the values | The first lines show window 32,768 and budget 25,395, followed by the last request part by part. Take a screenshot |

If the download fails because of the network or model, run the reference
downloader as the page instructs and note it:

```text
!.venv/bin/python docs/tutorial/tasks/eikonal/fetch_isc_picks.py --event 621611300 --out docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03
```

If you cannot connect to the ISC at all, use
`docs/tutorial/tasks/eikonal/data/synthetic-kii` (30 stations, farthest at
275 km) and state this in the report. In C7 and both D3 upload commands,
replace `kii-channel-2021-12-03` with `synthetic-kii`.

### Try the optional C3b model swap

The model swap in Lab 1.1, “Optional: install a different chat model,” has not
been run by anyone yet.

1. Note your current model from `/models`.
2. Open `/term`, click the pane, and run:

   ```bash
   deploy/standalone/standalone.sh model pull llama3.2:3b && deploy/standalone/standalone.sh model register llama3.2:3b
   ```

3. Click the chat column, run `/models default llama3.2:3b`, and send one chat
   message.
4. To restore your original model, open `/term` and run
   `deploy/standalone/standalone.sh model register <your original model>`, then
   run `/models default <your original model>`.
5. Record the time taken and take a screenshot of the `/term` pane.

## 4. Run the timed Lab 2.2 (report section D)

Follow Lab 2.2 in `02-part2-labs.md` in the console. Use the picks downloaded
in C6, or `synthetic-kii` if needed. Start with the lint step from Lab 2.1 on
the finished bundle.

| Step | Action | PASS when |
|---|---|---|
| D1 | Run `!r4 workflow lint docs/tutorial/workflows/seismic-wf` | The only output is the `name_differs_from_folder` warning |
| D2 | Run `!r4 bucket create default seismic`, then `!r4 bucket list` | A bucket `<you>.default.seismic` and its `-output` twin exist. Record the full name |
| D3 | Run `!r4 files upload docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03/event.json --bucket <you>.default.seismic`, then the same command for `p_picks.csv` | Both files are uploaded |
| D4 | Run `/workflow upload docs/tutorial/workflows/seismic-wf` | The output line names `seismic-model-search@1.0.0` |
| D5 | Run `/workflow run seismic-model-search --param bucket=<you>.default.seismic` | You receive an execution ID. Record it |
| D6 | Run `/work`, then Alt+W for the graph; alternatively, open `/term`, click the pane, and run `r4 workflow watch <execution-id>` | `search_low` and `search_high` are side by side, `rank` is below, and all finish green. Record the run's wall time and take a screenshot of the graph |
| D7 | Click the chat column, then run `/workflow status <execution-id>` and `/workflow results <execution-id>` | Status is completed and the results list the outputs |
| D8 | Run `!r4 files download report.md --bucket <you>.default.seismic-output -o report.md`, then ask the agent to read `report.md` with you | `report.md` exists in the repository folder. Record the ak135 RMS and best model's RMS it reports |

On `synthetic-kii`, the workstation run gave ak135 RMS 1.48 s (mean −1.30 s)
and best 0.21 s (`docs/tutorial/data/README.md`). There is no published number
yet for real picks on the workflow's 4 km grid, so record your figure.

Run only one workflow at a time; parallel runs share the umrs container and
slow down considerably.

If the run fails:

1. Paste `/workflow results <execution-id>` and `/job <execution-id>` into the
   report.
2. In `/term`, run `./r4-local logs umrs` to follow the server log. Press
   Ctrl+C to stop it and paste the last 50 lines.

## 5. Finish and send the report

1. Run `./r4-local down`; your data is kept.
2. Complete sections A–D and the free-text findings in the
   [tester report template](tester-report-template.md). Add failure output in
   section E for any FAIL and complete the screenshot list.
3. Send the report and screenshots to `<CONTACT>`. Do not attach anything from
   `~/.config/r4` or the stack's `env/` folder.
