# Agentic Workflow Tutorial — R4 + UMRS

A standalone **instruction and exercise pack** for working scientists learning
agentic workflows with R4 + UMRS. The theme is seismic first arrivals and a
Japanese RAG lab with multilingual-e5 embeddings. Updated **2026-11-30**.

This repository deliberately contains tutorial material only: no deployment
secrets, private CI state, or private-repository history.

## Start here

Read the attendee prework in either language **before installing anything**:

- **English:** [`docs/tutorial/en/00-prework.md`](docs/tutorial/en/00-prework.md)
- **日本語:** [`docs/tutorial/ja/00-prework.md`](docs/tutorial/ja/00-prework.md)

**No Docker or Podman yet?** Prework **§1A** gives the supported setup for:

| Your system | Supported engine path |
|---|---|
| Debian / Ubuntu Linux | Rootless Podman with the Compose v2 provider and user socket |
| Fedora / Rocky / AlmaLinux | Rootless Podman with the Compose v2 provider and user socket |
| macOS | Homebrew Podman + `docker-compose`, with `podman machine` |
| Windows 11 | **WSL2 only**: Docker Desktop integration, or rootless Podman inside Ubuntu |

Native Windows is not supported. Do not edit PATH just to point at an assumed
`/opt/podman/bin` location: use the package manager's environment. Verify
`docker compose version && docker info`, or `podman compose version && podman info`,
**before** running `./r4-local up`. If `up` failed because no engine was running,
finish the engine setup first rather than running `doctor` as an installer check.

## What this repository contains

| Path | Contents |
|---|---|
| `docs/tutorial/en/` and `docs/tutorial/ja/` | Attendee prework, Part 1/2 labs, facilitator guidance, and the optional model/harness deep reference |
| `docs/tutorial/slides/` | Finished **55-slide EN and JA decks**, plus their Python sources, code comments, figures, and build/check scripts |
| `docs/tutorial/tasks/` | Eikonal-solver exercises, benchmarks, answer keys, comparison tasks, and the earthquake data downloader |
| `docs/tutorial/data/` | EN/JA knowledge packs, including the Japanese KRSO documents used for multilingual RAG |
| `docs/tutorial/workflows/` | Scientific workflow examples, local dry-run helpers, and material checks |
| `docs/tutorial/background/` | Measured probes and their JSON results, including the English-e5 versus multilingual-e5 comparison |
| `docs/tutorial/kit/` | EN/JA prework announcements, tester script/report template, and review checklist |
| `docs/tutorial/README.md` | Material inventory and data policy, including the ISC citation and synthetic-fallback rules |

The finished slide decks are:

- [`docs/tutorial/slides/tutorial-r4-umrs.en.pptx`](docs/tutorial/slides/tutorial-r4-umrs.en.pptx)
- [`docs/tutorial/slides/tutorial-r4-umrs.ja.pptx`](docs/tutorial/slides/tutorial-r4-umrs.ja.pptx)

## Runtime repository is separate

This is **not** another R4 or UMRS implementation and does not itself boot the
stack. To run the exercises, first obtain a suitable release of the platform:

```bash
git clone --recurse-submodules https://github.com/R-CCS-HPBD/r4.git
cd r4
```

The lab commands refer to `docs/tutorial/...` inside a matching R4 checkout.
Follow this repository's guides alongside that material. The R4 standalone
setup runs **on your own machine**, not in this instructional repository.

For the smallest chat model, run **one** complete standalone invocation from a
compatible R4 checkout:

```bash
# Docker
STANDALONE_ENGINE=docker STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up --model llama3.2:3b

# Podman
STANDALONE_ENGINE=podman STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up --model llama3.2:3b
```

The engine, multilingual embeddings, minimal package and 3B model selection all
travel with `up`; there is no separate `export` to miss. On macOS,
`STANDALONE_MODEL_HOST=native` uses the native Ollama app (Metal) when installed.
Existing e5 vectors and volumes are not reset by opting into the separate `me5b`
multilingual space; **re-ingest the Japanese pack** so it receives multilingual-e5
vectors. English material is only a diagnostic fallback, not the preferred
Japanese path.

Only after `up` succeeds should you run:

```bash
./r4-local doctor
```

## Documentation and licence

Hands-on content is provided in English and Japanese. Where the versions differ,
the English source is currently authoritative; the Japanese pages are the
preferred attendee path. The content remains under the
[Apache License 2.0](LICENSE).
