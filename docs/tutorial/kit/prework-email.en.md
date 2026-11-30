# Pre-work email (EN)

Dated 2026-11-23.

Before sending, fill `<EVENT_NAME>`, `<EVENT_DATE>`, `<VENUE>`, `<REPO_URL>`,
`<REPLY_BY>`, and `<CONTACT>`. Preview the Markdown, then copy the rendered
content below the line into a rich-text email. Send it about two weeks before the event, and no later than one week
before; see the [hand-off schedule](README.md).

---

**Subject:** <EVENT_NAME> — please set up your laptop before <EVENT_DATE> (30–60 min)

Dear participant,

Thank you for registering for <EVENT_NAME> on <EVENT_DATE> at <VENUE>.
Please complete the setup below before the event. It takes 30–60 minutes,
mostly downloads, so use a reliable network. If anything fails, send the
information listed under "Report failures" to <CONTACT> by <REPLY_BY>.

On the day, we will run only a 5-minute check. Without a ready laptop, you
will watch the exercises instead of doing them.

## Learn what you will do

You will work hands-on with R4, an AI agent for scientists, and UMRS, the
platform that runs its models, knowledge search, and workflows. Everything
runs on your own laptop: a local model and a local document store, with
nothing sent to an external AI service.

The tutorial uses seismology examples. You will download the P-wave arrival
times of a real earthquake, work with the agent to make a 3-D travel-time
solver fast, and check the results against your own documents. In Part 2, you
will package a model search as a small workflow. No seismology background is
needed.

## Check your laptop

| | Works (tested) | Should work (not yet tested — please try and tell us) | Does not work |
|---|---|---|---|
| OS | Linux x86_64 | macOS (Apple silicon or Intel), Windows 11 with WSL2 | Windows without WSL2 |
| Memory | 16 GB RAM or more | — | Under 16 GB |
| Disk | 15 GB free, plus the model (5–19 GB, below) | — | Less |
| Containers | Docker with Compose v2, or Podman 4.7 or newer with Docker Compose v2 | — | The Python `podman-compose` |
| GPU | Not needed | An NVIDIA GPU makes the model faster | — |
| Ports | 8080 and 5555–5563 free | — | — |

The setup selects a free model for your memory:

| Your machine | Model | Download |
|---|---|---|
| 16 GB to under 48 GB RAM without a ≥ 12 GB GPU (and Apple silicon without the Ollama app) | `qwen2.5:7b` | 4.7 GB |
| Under 48 GB RAM with a ≥ 12 GB NVIDIA GPU, or Apple silicon with 24 GB to under 48 GB RAM and the [Ollama app](https://ollama.com/download) installed | `qwen2.5:14b` | 9.0 GB |
| 48 GB RAM or more | `qwen3:30b` | 18.6 GB |

On a laptop CPU, the model is slow but works: expect answers to take tens of
seconds. Smaller models also make more mistakes. The handbook provides prompts
for this, and working with these differences is part of the tutorial.

## Complete the pre-work

Follow the pre-work page step by step:

- English: <REPO_URL>/blob/main/docs/tutorial/en/00-prework.md
- Japanese: <REPO_URL>/blob/main/docs/tutorial/ja/00-prework.md

In summary:

1. Install a container engine (Docker, or Podman with Docker Compose v2),
   `git`, `python3`, `curl`, `nc`, `openssl`, and
   [`uv`](https://docs.astral.sh/uv/). Then install
   [`bun`](https://bun.sh) 1.3.14 or newer, which runs the console.
2. Clone the repository with its submodule; the pre-work page has the exact
   commands.
3. In the repository folder, run one complete command for your engine:

   ```bash
   # Docker
   STANDALONE_ENGINE=docker STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up

   # Podman
   STANDALONE_ENGINE=podman STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up
   ```

   Keeping the engine, multilingual, and minimal choices inline avoids a
   missed `export`. The command selects the smaller tutorial image (Docling
   and GLiNER omitted; Markdown RAG and embeddings retained), checks your
   machine, downloads the model, starts the local stack, and installs the `r4`
   client. This is the long step.
4. Open the console by running `source .venv/bin/activate`, then `r4`. Select
   the local stack with `/source` (`standalone`), run `/health`, and enter a
   one-sentence chat message.
5. From the console, install the three lab packages shown on the pre-work
   page: matplotlib, pandas, and numba.
6. Leave the console with `/quit`, then Ctrl+Q, and run the self-check:

   ```bash
   ./r4-local check --tutorial
   ```

## Confirm you are ready

`./r4-local check --tutorial` changes nothing and prints one table with a
STATUS column (PASS / WARN / FAIL). Confirm all of the following:

- [ ] No row says FAIL, and the table ends with
  `Ready for the tutorial (WARN rows are optional).`
- [ ] `/health` in the console was all green.
- [ ] The model answered your chat message.
- [ ] The package check printed `labs ok`, or its only failure was the optional `numba` WARN described below.

WARN rows are acceptable. For example, `numba` may be missing, or the ISC
Bulletin may be unreachable from your current network; in the latter case,
the labs use a synthetic event.

After the check, stop the stack until the event with `./r4-local down`; your
data is kept. To restart it, run the same complete Docker or Podman command
from step 3, keeping the engine and both package choices inline.

## Report failures by <REPLY_BY>

Do not wait until the event. Send the following to <CONTACT>:

1. The whole table printed by `./r4-local check --tutorial`.
2. The output of `/health` in the console. If the console does not start, run
   `source .venv/bin/activate`, then send the output of `r4 doctor` in the
   terminal.
3. If the `stack doctor` row fails or `./r4-local up` stops, the output of
   `./r4-local doctor` and the last 30 lines printed by `./r4-local up`.
4. Your OS and version, memory size, and container engine (Docker or Podman,
   and its version).

Do not send configuration files or anything from `~/.config/r4`; they contain
access tokens. The outputs listed above contain none.

## Know what leaves your laptop

Only one lab connects to the internet on purpose: the agent downloads one
earthquake's arrival times from the public ISC Bulletin (International
Seismological Centre (2026), On-line Bulletin,
https://doi.org/10.31905/D808B830). Everything else stays local.

We look forward to seeing you on <EVENT_DATE>.

<CONTACT>
