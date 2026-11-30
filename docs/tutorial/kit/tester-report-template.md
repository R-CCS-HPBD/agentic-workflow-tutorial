# Tester report — R4 + UMRS tutorial

Template dated 2026-11-23.

Complete this report while following the [tester runbook](tester-script.md),
then send it and the screenshots to `<CONTACT>`. Step IDs match the runbook.
Do not include names, email addresses, tokens, or configuration files in the
report.

| Run field | Your entry |
|---|---|
| Date of the run | |
| Tester ID (initials or a number the maintainer gave you) | |

## A. Record the machine

| Item | Value |
|---|---|
| Machine (model, chip: e.g. Apple M-series / x86_64) | |
| OS and version (`sw_vers`; or Windows build + `wsl --version` + distribution from `/etc/os-release`) | |
| Memory (RAM, GB) | |
| Memory given to the engine's VM (podman machine / Docker Desktop / `.wslconfig`), GB | |
| Free disk before starting, GB | |
| Container engine (podman machine / Docker Desktop) and version (`podman version` / `docker version`, `docker compose version`) | |
| Ollama app installed on the Mac? (yes / no / not macOS) | |
| GPU (none / model) | |
| `bun --version`, `uv --version`, `git --version` | |
| Repository commit (`git rev-parse --short HEAD`) | |
| Network (home / office / venue Wi-Fi; roughly how fast) | |
| Model chosen by `./r4-local up` | |
| Image warnings in B3 (`predates umrs-docmodels`, `has no umrs.extensions entry points`): saw neither / saw one or both (which?) | |

## B. Run the pre-work

| Step | PASS / FAIL | Start–end (or minutes) | Notes (questions asked and your answers, retries, anything you had to guess) |
|---|---|---|---|
| B1 prerequisites | | | |
| B2 clone | | | |
| B3 `./r4-local up` | | | |
| B4 status + doctor | | | |
| B5 console, `/health`, first answer (seconds to answer: ) | | | |
| B6 lab packages (`labs ok`?) | | | |
| B7 `./r4-local check --tutorial` | | | |

Paste the whole table printed by `./r4-local check --tutorial`, even when every
row passes:

```text

```

## C. Run Lab 1.1

| Step | PASS / FAIL | Minutes | Notes |
|---|---|---|---|
| C1 `/source`, `/health` | | | |
| C2 Settings pane (Ctrl+P) | | | |
| C3 `/models` | | | |
| C3b model swap (optional) | | | |
| C4 Ctrl+O, F9 | | | |
| C5 `/web` | | | |
| C6 download prompt (7B prompt or free-form: which?) | | | number of approval cards: ; card's first line: |
| C7 `tail -3` check | | | last station: |
| C8 `/context` (window / budget shown) | | | |

Paste the agent's final answer in C6:

```text

```

## D. Run Lab 2.2

| Step | PASS / FAIL | Minutes | Notes |
|---|---|---|---|
| D1 workflow lint | | | |
| D2 bucket create / list (full bucket name: ) | | | |
| D3 files upload | | | |
| D4 workflow upload (line printed: ) | | | |
| D5 workflow run (execution id: ) | | | |
| D6 Work pane / `watch` (run wall time: ) | | | |
| D7 status, results | | | |
| D8 report.md (ak135 RMS: ; best RMS: ) | | | |

Data used (choose one): real picks (`kii-channel-2021-12-03`) / `synthetic-kii`

## E. Capture failure output

For each FAIL, provide the step ID, the last 50 lines of the terminal or
console text, and the diagnostic output requested by the runbook:
`./r4-local doctor`, `r4 doctor`, or `/workflow results <id>` + `/job <id>`
for Lab 2.2.

```text
Step:

```

## F. Describe findings in your own words

- Where did you have to guess, search, or do something the page did not say?
- What took much longer than the page's estimate?
- Was anything confusing in the wording of the English or Japanese page?

## G. List screenshots

List each file with the step it shows.

| File name | Step | What it shows |
|---|---|---|
| | B5 | Console with `/health` |
| | B7 | `check --tutorial` table |
| | C2 | Settings pane |
| | C4 | Verbose trace (Ctrl+O), Activity tray (F9) |
| | C5 | `/web` |
| | C6 | One approval card |
| | C8 | `/context` |
| | D6 | Workflow graph |
