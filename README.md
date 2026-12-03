# Agentic workflow tutorial: R4 + UMRS

Learn agentic workflows by solving a scientific problem. You will speed up a 3-D seismic solver, compare its results with earthquake observations, run a model search, and build a Japanese retrieval-augmented generation (RAG) lab.

The hands-on material is available in English and Japanese. This public repository contains only tutorial material, not deployment secrets, private CI state, or private-repository history. Updated **2026-12-01**.

## Start with the prework

Read the prework before installing anything:

- **English:** [Attendee prework](docs/tutorial/en/00-prework.md)
- **日本語：** [受講前の準備](docs/tutorial/ja/00-prework.md)

The prework helps you choose a supported container setup, install the prerequisites, and check that everything works.

| Your system | Supported setup |
| --- | --- |
| Debian or Ubuntu Linux | Rootless Podman with the Compose v2 provider and user socket |
| Fedora, Rocky, or AlmaLinux | Rootless Podman with the Compose v2 provider and user socket |
| macOS | Homebrew Podman, `docker-compose`, and `podman machine` |
| Windows 11 | Windows Subsystem for Linux 2 (WSL2) with Docker Desktop integration, or rootless Podman inside Ubuntu |

Native Windows is not supported. Use the environment provided by your package manager; do not point `PATH` at an assumed `/opt/podman/bin` directory.

Before starting the stack, verify your container engine:

```bash
# Docker
docker compose version && docker info

# Podman
podman compose version && podman info
```

If `./r4-local up` fails because the engine is not running, finish the engine setup first. Run `./r4-local doctor` only after `up` succeeds.

## Choose your guide

| Guide | Use it to |
| --- | --- |
| [Part 1 labs (English)](docs/tutorial/en/01-part1-labs.md) · [日本語](docs/tutorial/ja/01-part1-labs.md) | Start the stack, work with an agent, optimize the solver, and try RAG |
| [Part 2 labs (English)](docs/tutorial/en/02-part2-labs.md) · [日本語](docs/tutorial/ja/02-part2-labs.md) | Build scientific workflows and extend the exercises |
| [Facilitator guide (English)](docs/tutorial/en/03-facilitator-guide.md) · [日本語](docs/tutorial/ja/03-facilitator-guide.md) | Prepare and run a tutorial session |
| [Model and agent-harness reference (English)](docs/tutorial/en/04-background-model-agent-harness.md) · [日本語](docs/tutorial/ja/04-background-model-agent-harness.md) | Explore the optional technical background |

## Install and start the runtime

This repository contains tutorial material, not the R4 or UMRS runtime. The lab commands use `docs/tutorial/...` inside a matching R4 checkout on your own machine.

Clone the runtime with its submodules:

```bash
git clone --recurse-submodules https://github.com/R-CCS-HPBD/r4.git
cd r4
```

From that R4 checkout, start the minimal standalone stack. The prework normally
selects a model tier automatically. If we asked you to use the smallest
3-billion-parameter (`3B`) chat model, run the command for your container engine:

```bash
# Docker
STANDALONE_ENGINE=docker STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up --model llama3.2:3b

# Podman
STANDALONE_ENGINE=podman STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up --model llama3.2:3b
```

If host tools, Docker/Podman + Compose v2, uv, or native Ollama on macOS are missing, `up` presents one download/start plan. Approve it interactively or with `--yes`; supported apt/dnf/pacman/Homebrew packages may request sudo. Nothing downloads without approval, no vendor repository or shell startup file is added, and healthy reruns leave the existing installation alone. Declining keeps the manual prework as the fallback.

These settings start multilingual embeddings alongside the minimal model. On macOS, `STANDALONE_MODEL_HOST=native` uses the native Ollama app with Metal when Ollama is installed.

The `me5b` multilingual space is separate from the existing e5 space and does not reset existing vectors or volumes. Re-ingest the Japanese knowledge pack so that it receives multilingual-e5 vectors. Use the English pack only as a diagnostic fallback, not as the preferred Japanese retrieval path.

After `up` succeeds, check the installation:

```bash
./r4-local doctor
```

## Stop, reset, or uninstall

Stop the stack without deleting data:

```bash
./r4-local down
```

To delete its projects, knowledge, stored files, and downloaded models but keep the cached service images, run `deploy/standalone/standalone.sh reset --yes`.

**Only to destroy a disposable installation**, including its service images, run this separately for each engine you actually used (not automatically for both):

```bash
STANDALONE_ENGINE=docker ./r4-local uninstall --yes
STANDALONE_ENGINE=podman ./r4-local uninstall --yes
```

Each command removes that engine's stack containers, volumes, and service images, including optional profiles. It does not remove the repository checkout, `env/.env.secrets`, `env/local.env`, or your r4 client configuration. Never run it against data you need. The tutorial prework asks you to `down` and keep the stack, not to uninstall it.

## Explore the material

| Path | Contents |
| --- | --- |
| `docs/tutorial/en/` and `docs/tutorial/ja/` | Prework, labs, facilitator guides, and the optional deep reference |
| `docs/tutorial/slides/` | Finished 55-slide English and Japanese decks, Python sources, figures, and build checks |
| `docs/tutorial/tasks/` | Eikonal-solver exercises, benchmarks, answer keys, and the earthquake data downloader |
| `docs/tutorial/data/` | English and Japanese RAG knowledge packs, including the Japanese KRSO documents |
| `docs/tutorial/workflows/` | Scientific workflow examples, local dry-run helpers, and material checks |
| `docs/tutorial/background/` | Measured probes and JSON results, including the embedding comparison |
| `docs/tutorial/kit/` | Prework emails, tester materials, and the Japanese review checklist |

Slide decks: [English PowerPoint](docs/tutorial/slides/tutorial-r4-umrs.en.pptx) · [Japanese PowerPoint](docs/tutorial/slides/tutorial-r4-umrs.ja.pptx)

For the full inventory and data policy, see the [tutorial materials guide](docs/tutorial/README.md).

## Language and license

The Japanese pages are the preferred attendee path. If the two versions differ, the English source is authoritative. The material is provided under the [Apache License 2.0](LICENSE).
