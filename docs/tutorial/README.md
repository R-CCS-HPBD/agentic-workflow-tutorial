# R4 + UMRS tutorial materials

Use this page to find the guides, exercises, slides, and supporting data. The subject is **seismic first arrivals**: a 3-D eikonal solver, a Japanese earthquake, and a 1-D velocity-model search.

**Status: draft.** The opening, Part 1 (about 2 hours), and Part 2 (about 3 hours) are complete. Part 3 is an outline pending the platform feature study. Last updated **2026-12-01**.

## Start with a guide

| Path | Purpose |
| --- | --- |
| [`en/00-prework.md`](en/00-prework.md) · [`ja/00-prework.md`](ja/00-prework.md) | Prepare your computer and start the standalone stack |
| [`en/01-part1-labs.md`](en/01-part1-labs.md) · [`ja/01-part1-labs.md`](ja/01-part1-labs.md) | Complete the first hands-on labs |
| [`en/02-part2-labs.md`](en/02-part2-labs.md) · [`ja/02-part2-labs.md`](ja/02-part2-labs.md) | Build and troubleshoot scientific workflows |
| [`en/03-facilitator-guide.md`](en/03-facilitator-guide.md) · [`ja/03-facilitator-guide.md`](ja/03-facilitator-guide.md) | Prepare and run a session |
| [`en/04-background-model-agent-harness.md`](en/04-background-model-agent-harness.md) · [`ja/04-background-model-agent-harness.md`](ja/04-background-model-agent-harness.md) | Read the optional product-specific model and agent-harness reference |

The Japanese directory mirrors the English guides. Where they differ, the English pages are authoritative. A native-speaker review remains open; use the [Japanese review checklist](kit/ja-review-checklist.md).

## Find supporting material

| Path | Contents and useful commands |
| --- | --- |
| `slides/` | Two 55-slide decks with speaker notes. Topics include deployment patterns, a general agent-harness map, models, context, tool calls, loops, permissions, skills, the Model Context Protocol (MCP), and RAG. Part 2, a Part 3 outline, an optional external-services slide, and a 1.5-hour lecture cut follow. |
| `slides/build_tutorial_deck.py` and `slides_*.py` | Editable `python-pptx` deck sources. From the repository root, rebuild with `.venv/bin/python docs/tutorial/slides/build_tutorial_deck.py`. |
| `slides/render_kii_map.py` and `slides/assets/` | Station maps on ETOPO1 relief and travel-time figures. Regenerate the maps with `uv run --script docs/tutorial/slides/render_kii_map.py --lang both`. Cartopy is kept out of the deck build; the PNGs are committed. |
| `background/` | Local probes and JSON results for next-token probabilities and retrieval scores. `kii_story_data.py` in `slides/` loads the real-event story data and synthetic fallback used by the figures. |
| [`tasks/eikonal/`](tasks/eikonal/README.md) | Slow 3-D solver, tests, benchmark, answer keys, ISC downloader, real-event comparison, model search, and synthetic fallback. |
| [`data/`](data/README.md) | English and Japanese knowledge packs for an invented observatory, the `residual-report` skill, and the lab answer key. |
| `workflows/seismic-wf/` | Part 2 fan-out workflow, version `1.0.0`: `search_low` and `search_high` feed `rank`. `run_local.py` performs a local dry run without writing bytecode into the bundle. |
| `workflows/make_fault_set.py` and `workflows/legacy/plot_travel_times.py` | Generator for the failure-clinic bundles and the existing code used in Lab 2.4. Generated fault bundles are not committed. |
| [`kit/`](kit/README.md) | English and Japanese prework emails, tester script and report template for macOS and WSL2, and the Japanese review checklist. |

The concept slides stay implementation-neutral. Product-specific limits, environment variables, internal names, and code paths belong to the practical labs and background reference.

Slide 7 uses the public minimal Docker image, `llama3.2:3b`, and the separate `me5b` multilingual-e5 space for Japanese retrieval. Its notes also retain the 15 GB-plus-model full-image alternative and the 5 GB lab-output allowance. Both GitHub Container Registry (GHCR) image variants passed anonymous manifest and pull checks on 2026-11-29. The multilingual minimal multi-architecture index and offline Japanese smoke test were verified on 2026-11-30.

## Follow the data policy

Real earthquake data come from the **ISC Bulletin**. The agent downloads the data during the lab; do not commit downloaded ISC tables. The offline fallback in `tasks/eikonal/data/synthetic-kii/` is **synthetic** and must always be identified as synthetic.

Cite the real data wherever they appear:

> International Seismological Centre (2026), On-line Bulletin, https://doi.org/10.31905/D808B830

The station map and travel-time figures in `slides/assets/` are the only committed real-data representations. `render_kii_map.py` created them from a fresh download on 2026-11-05. They show real stations and picks and carry the ISC citation, but no table of ISC values is committed.

## Check the material

No CI job collects `docs/tutorial/`; run these checks manually from the repository root when you change the material:

```bash
.venv/bin/python -m pytest \
  docs/tutorial/workflows/test_seismic_wf_material.py \
  docs/tutorial/tasks/eikonal/test_japan_event.py
```

The checks include the workflow's Semantic Versioning (SemVer) value, its local dry run, and the rule that `japan_event.py` writes to `--out` instead of overwriting the tracked `synthetic-kii` reference outputs. The default output directory is `tasks/eikonal/local-run/<data>-<model>/`.

Recorded validation results:

- **2026-10-26/27:** Commands on the slides and in the handbook were checked against the code. The solver answer keys passed their tests and agreed with the reference exactly. A live ISC event comparison used 25 stations and matched the ISC ak135 residuals within 0.2–0.4 seconds. The workflow ran locally in 54 seconds and passed `r4 workflow lint`. Both decks passed Open XML validation and visual checks.
- **2026-11-23:** The workflow version changed from `1.0` to `1.0.0` to satisfy the server's ADR-113 SemVer rule. A live dry run of Parts 1 and 2 used a standalone stack with `qwen2.5:7b`; the handbook follows the fixes made during that run, and the standalone image was re-pinned to the fixed server.
- **2026-12-01:** All 31 Markdown documents were reorganized for human readers. All passed local link, anchor, heading, and code-fence checks. The solver, downloader, plotting, provenance, answer-key, and workflow-material runs produced 29 passes and 2 skips; full NumPy and Numba benchmarks at sizes 21, 41, and 61 reported max |ΔT| = 0. The regenerated synthetic comparison figure explicitly identifies its synthetic source. Both rebuilt decks retain 55 slides and passed text, Open XML, and visual checks. The changed slide Python sources passed compilation and Ruff checks.
- **Still open:** Re-verify the fixed core code and walk the revised Parts 1–2 on a live stack; test fresh macOS and Windows/WSL2 setup, the 3B tier, and larger model tiers; complete the native-speaker Japanese review; and run the deck's runtime-source anchor checks in a matching full R4 checkout. The tutorial-only clone cannot resolve those source anchors.

Earlier revision details remain in Git history rather than in this inventory.
