# Background reference: model, agent, harness, and knowledge

Dated 2026-10-29 · R4 + UMRS tutorial · EN ([日本語](../ja/04-background-model-agent-harness.md))

This optional deep reference accompanies the “under the hood” block of Part 1 (slides 11–31, minutes 15–55). It is for readers who want to inspect the mechanisms, evidence, safety boundaries, and source code after viewing the slides; it is not required before the labs.

It explains four layers: how a **model** scores text, how an **agent** turns text into actions, how the **harness** builds each request and controls execution, and how **knowledge retrieval** supplies evidence. RAG means retrieval-augmented generation: retrieving document passages and adding them to the model’s input.

**Main takeaway:** only the model computes token probabilities. The agent loop and the rest of the harness are ordinary software. Retrieval changes what the model reads, not what it knows, and neither fluent prose nor a retrieved citation guarantees a correct answer.

## Contents

- [Model fundamentals: tokens, sampling, and parameters (§1–5)](#1-text-becomes-tokens-slide-12)
- [Context, tool calls, and memory management (§6–10)](#6-the-context-window-is-the-models-only-working-memory-slide-17)
- [Permissions, sandboxing, skills, and MCP (§11–12)](#11-guardrails-permissions-and-an-opt-in-sandbox-slide-21)
- [Embeddings and retrieval-augmented generation (§13–14)](#13-embeddings-represent-meaning-as-768-numbers-slide-27)
- [Console checks, source map, and classification summary (§15–17)](#15-see-it-yourself-in-the-console)

## Evidence, references, and scope tags

Probe outputs and measured examples below are recorded results, not invented illustrations. Configuration values and thresholds are separately cited to their source files. Next-token results use the 3-billion-parameter `Qwen/Qwen2.5-VL-3B-Instruct` model, from the same family as the stack’s default `qwen2.5:7b`, with plain-text prompts. Retrieval results use the stack’s `e5-base-v2` embedder and `multilingual-e5-base`.

The probes live in `docs/tutorial/background/`:

- [Next-token probe script](../background/next_token_probe.py) and [recorded next-token results](../background/next_token_probe.json)
- [Embedding probe script](../background/embedding_probe.py) and [recorded embedding results](../background/embedding_probe.json)

Statements labelled **Measured** come from those probes or an identified dry run. **Interpretation** marks an explanation of the results, not another measurement. Unless stated otherwise, source paths are relative to `r4/src/r4/`; line numbers refer to 2026-10-29, commit `d1569ef38`. The W5 update replaced drifted line numbers in §7–8 with symbols and moved context-pack and retrieval-profile code to `umrs/protocol/src/umrs_protocol/`. References to ADR-nnn are architecture decision records.

Most mechanisms are not R4 inventions. The tags below distinguish the general idea from R4’s implementation choices.

| Tag | Meaning |
|---|---|
| **[General pattern]** | Used in mainstream harnesses such as Claude Code / Claude Agent SDK, OpenAI Agents SDK, opencode, and LangChain / LangGraph. |
| **[General · R4 settings]** | A general pattern with R4-specific values or choices, stated beside the mechanism. |
| **[R4-specific]** | Added by R4, usually for small self-hosted models, shared high-performance computing (HPC) platforms, or research data. |

“Elsewhere” comparisons name one or two other implementations. They describe the versions reviewed on the stated dates, not a permanent feature matrix.

## The whole picture: one turn (slide 11)

1. **Context builder:** your request joins system rules, history, active skills, and retrieved text (§6, §9).
2. **Model:** one HTTP request carries that context and the tool list (§1–5, §7).
3. **Agent loop:** the reply is either a plain-text answer or a tool call (§7–8).
4. **Permission gate:** the harness runs the call, asks you, or blocks it (§11).
5. **Tools:** execution happens locally, or through Model Context Protocol (MCP) or knowledge search on UMRS (§12–14). The result enters the context and the loop returns to step 2.

A small copy of this map appears at the top right of each background slide; the current topic is highlighted in amber.

## 1. Text becomes tokens (slide 12)

**[General pattern]** Every large language model (LLM) uses tokens. R4 sends text without tokenizing it; the model server, such as Ollama or vLLM, performs the split.

A tokenizer maps text to pieces from a fixed vocabulary—151,665 pieces in this probe—and the model receives their numeric IDs. `␣` below marks a leading space.

**Measured:**

| Text | Characters | Tokens |
|---|---|---|
| `The Pn wave arrived 33.5 s after the earthquake.` | 48 | 15: `The` `␣P` `n` `␣wave` `␣arrived` `␣` `3` `3` `.` `5` `␣s` `␣after` `␣the` `␣earthquake` `.` |
| `紀伊水道の地震の深さは 12 km だった。` | 22 | 17: `紀` `伊` `水` `道` `の` `地震` `の` `深` `さ` `は` `␣` `1` `2` `␣km` `␣` `だった` `。` |
| `p_picks.csv` | 11 | 4: `p` `_p` `icks` `.csv` |

These examples show why token boundaries matter:

- `33.5` is four tokens: `3` · `3` · `.` · `5`. The model does not receive a numeric value, so arithmetic belongs in a tool such as Python.
- “Pn” is two tokens, ` P` + `n`; a domain term need not be one unit.
- Japanese used more tokens per character here (17 for 22 characters) than English (15 for 48). Some kanji split further: in the probe, 観 in 観測所 became two unreadable byte-level pieces.
- Context-window limits and external AI charges are both measured in tokens.

## 2. A model scores every possible next token (slide 13)

**[General pattern]** Given all tokens so far, the model assigns a probability to every vocabulary item; the probabilities sum to 1. The harness samples one, appends it, and calls the model again. R4’s chat loop does not read these probabilities.

**Measured at temperature 1:**

| Prompt | Leading next tokens | Uncertainty |
|---|---|---|
| “Seismic waves refracted along the Moho and recorded far from the source are called head ___” | `␣waves` 0.87 · `waves` 0.06 · `␣and` 0.01 · `␣wave` 0.01 | 1.12 bits |
| 「地震波には P 波と S 波があり、先に到達するのは ___」 | `␣P` 0.70 · `␣S` 0.07 | 2.72 bits |

“Bits” is distribution entropy: 0 means certainty, while 17.2 means all 151,665 tokens are equally likely. **Interpretation:** these familiar physics prompts produce relatively sharp distributions; the examples alone do not establish why.

## 3. Temperature changes sampling, not knowledge (slide 13)

**[General · R4 settings]** R4 sends **T = 0.4** by default (`_DEFAULT_TEMPERATURE`, `companion/agent.py:248`). `R4_COMPANION_TEMPERATURE` accepts 0–2 and also applies to sub-agents (`agent.py:251-264`). `top_p` is sent only when `R4_COMPANION_TOP_P` is set.

Before sampling, temperature reshapes probability as `p_i ∝ exp(z_i / T)`, where `z_i` is the model’s raw score, or logit, for token `i`.

**Measured for the “head ___” prompt:** ` waves` had probability **1.00 at T = 0.2, 0.87 at T = 1.0, and 0.38 at T = 1.5**.

Low temperature favors the top token and supports repeatable analysis; high temperature spreads choices, which may suit brainstorming but is less suitable for numeric work. For repeatable analysis, start the console with `R4_COMPANION_TEMPERATURE=0 r4`. Different answers to the same prompt can result from sampling alone. Temperature never adds knowledge.

Elsewhere: OpenAI Agents SDK uses `ModelSettings(temperature=…)`; LangChain sets it on the chat-model constructor; Claude Code does not expose it.

## 4. A model still produces an answer when it lacks evidence (slide 14)

**[General pattern]** The countermeasures—retrieval, citations, and checks—belong to the harness. R4 uses RAG and the evidence rules in its base prompt (`agent.py:545-592`).

The observatory and its 28 km Moho depth (the crust–mantle boundary) were invented for this tutorial; the knowledge pack supplies the reference fact for the probe. **Measured at temperature 1:**

| Prompt | Leading next tokens | Uncertainty |
|---|---|---|
| “Our observatory's reference model puts the Moho under the Kii Channel at a depth of ___” | `1` 0.26 · `3` 0.16 · `2` 0.14 · `4` 0.11 · `7` 0.07 · `5` 0.07 | 3.03 bits |
| Same, with the KRSO-1D v2 passage before it | **`2` 0.54** · `1` 0.16 · `3` 0.14 · `4` 0.06 | 2.08 bits |
| 「私たちの観測所の参照モデルでは、紀伊水道の下のモホ面の深さは ___」 | `1` 0.26 · `2` 0.18 · `3` 0.14 | 3.38 bits |
| Same, with the Japanese passage | `2` 0.27 · `1` 0.24 · `3` 0.13 | 2.93 bits |

Without the passage, probability spreads across digits. At T = 0.2 the model still starts with “1…” with 87% probability in English and 82% in Japanese: fluent, confident, and invented. This is a hallucination—the normal next-token mechanism operating without evidence, not a separate software bug.

With the passage, the correct first digit “2” leads. It reaches 54% at T = 1 and 99.7% at T = 0.2 in English; in Japanese it is only 27% versus 24% at T = 1 and 64% versus 34% at T = 0.2. **Interpretation:** RAG shifts the odds but does not create certainty, so the cited source still needs checking. The tutorial reports better results from its 7B lab model with R4’s instructions; Lab 1.4 lets you test that on your own setup.

## 5. Training stores parameters; inference supplies context (slide 15)

**[General pattern]** Training happens once at the model developer, adjusting billions of parameters using trillions of tokens of public text and ending at a knowledge cutoff. Inference reads those fixed parameters for every question. Chat does not update them; new session-specific knowledge must enter through context.

R4’s only choice here is which stand-alone model to install by available RAM (`deploy/standalone/lib/model.sh:7-10`).

| Model selected by the stack | Parameters | 16-bit | 4-bit download |
|---|---|---|---|
| `llama3.2:3b` | 3 B | ≈ 6 GB | ≈ 2 GB |
| `qwen2.5:7b` | 7 B | ≈ 14 GB | ≈ 4.7 GB |
| `qwen2.5:14b` | 14 B | ≈ 28 GB | ≈ 9 GB |
| `qwen3:30b` (mixture of experts, ≈ 3 B active per token) | 30 B | ≈ 60 GB | ≈ 18.6 GB |

Weight memory is approximately parameters × bytes per parameter; context needs additional memory. Four-bit quantization makes a 7-billion-parameter model fit on a laptop at some accuracy cost. A mixture-of-experts (MoE) model stores all 30 B parameters but activates only about 3 B per token, improving speed without reducing storage to 3 B.

## 6. The context window is the model’s only working memory (slide 17)

**[General pattern]** Chat-completions harnesses reconstruct and resend session context on each call, including Claude Code, OpenAI Agents SDK’s `Runner`, opencode, and LangChain. Server-side state can hide this transfer but does not remove the model’s input limitation.

The request must contain everything needed for the session: system prompt, `R4.md` rules, tool definitions, retrieved passages, retained conversation, and tool results. The stand-alone stack serves a **32,768-token** window (`OLLAMA_CONTEXT_LENGTH`, `deploy/standalone/env/base.env:36`). R4 plans against a smaller budget:

`window × 0.90 − 4,096 = 25,395 tokens` on 32k (`companion/context_budget.py:17-18, 80-85`).

The practical consequences are:

- The model is stateless between calls; the harness must supply the relevant state each turn.
- Information outside the window is unavailable to the model.
- A 50 MB CSV does not fit; ask the agent to compute over it rather than read it all.
- An external AI service would see the contents of the equivalent request.

The console’s `/context` shows the window, budget, last request breakdown—system prompt, instruction files, skills, tool schemas, retained history, retrieval, and reply reserve—and then session totals (2026-11-23). At windows of 32k or less, tool schemas can dominate, so message-based tool selection can limit which schemas R4 sends (`tool_selection.resolve_strategy`; override with `R4_TOOL_SELECTION_STRATEGY`). Selection may change between messages (§9). **Measured in a tutorial dry run on 2026-11-23:** the full request—including system and other required parts, plus all ~125 schemas, which accounted for ~19k tokens—retained no conversation history within the 25,395-token budget. The ~19k schema contribution alone does not exceed that budget.

R4 resolves the served window rather than trusting its model-name table. That table lists 131,072 for `llama3.2` and `qwen3` (`r4/src/r4/model_context.py:73,95`) and is used only when endpoint information is unavailable. The stand-alone endpoint publishes `max_model_len` = 32,768 (`resolve_model_context_limit`, `companion/context_budget.py`). A directly connected Ollama server supplies the minimum of trained and served window through `/api/ps` and `/api/show`, or 32,768 if it does not answer (`companion/ollama_window.py`). `R4_MODEL_CONTEXT_WINDOW` overrides these sources; `/context` shows the value in use. This Ollama step, added 2026-10-30, replaced the earlier “known gap” note.

## 7. Tool calls turn text into requested actions (slide 18)

**[General pattern]** The model asks; the harness executes. Claude uses `tool_use` / `tool_result`, OpenAI function calling uses `@function_tool` in the Agents SDK, and LangChain uses `bind_tools`; opencode has its own tools. JSON shapes differ: Anthropic places `input` in `tool_use` and returns a `tool_result` block in a user message, while OpenAI’s Responses API uses `function_call` / `function_call_output`. Cloud-hosted tools such as web search and code execution run on provider servers.

The model never runs anything. The harness decides whether to run its request, executes approved work, and returns the result. The following is the real OpenAI-compatible `/v1/chat/completions` shape, normally through `<gateway>/gw/llm`; streamed agent rounds are reassembled by `Client._stream_request_collect` in `client.py`. Content is shortened; checked 2026-11-07.

```text
1  harness → model
POST <gateway>/gw/llm/v1/chat/completions
{"model": "qwen2.5:7b", "temperature": 0.4, "stream": true,
 "messages": [{"role": "system", "content": "..."},
   {"role": "user", "content": "How many stations are in p_picks.csv, and which is farthest?\n\n<turn_context>...</turn_context>"}],
 "tools": [{"type": "function", "function": {
   "name": "python_exec", "description": "Run Python ...",
   "parameters": {"type": "object", "properties": {
     "code": {"type": "string", ...},
     "timeout": {"type": "integer", "default": 180, ...}},
     "required": ["code"]}}}, ...]}

2  model → harness: a request, not an action (streamed; R4 joins the pieces)
{"role": "assistant", "content": null,
 "tool_calls": [{"id": "call_1", "type": "function",
  "function": {"name": "python_exec",
   "arguments": "{\"code\": \"df = pd.read_csv(...); ...\"}"}}]}

3  harness runs it, appends the result, calls the model again
{"role": "tool", "tool_call_id": "call_1",
 "content": "25 stations; farthest JHT 267.6 km"}
```

Tool definitions travel in a separate JSON field; the model server’s template inserts them into prompt text, which costs input tokens. Qwen places them in the system turn. For the `python_exec` schema, see `companion/tools.py:1782-1798`. One assistant message containing `tool_calls`, plus `reasoning_content` when supplied, is followed by one `role: tool` message per call (`_record_tool_round`, `companion/agent.py:3109-3159`).

R4 adds two compatibility layers:

- **[General · R4 settings] Text fallback.** For models without native tool calling, R4 parses `<tool_call>{json}</tool_call>`, `<invoke name=…>`, and Kimi dialects in this order: native `tool_calls` → `<tool_calls_section_begin>` → Kimi `<|open|>` → `<tool_call>` / `<invoke>` (`_extract_tool_calls`, `companion/agent.py:5062-5085`). This derives from ReAct’s text-based thought/action pattern. vLLM and Ollama can parse on the server when configured with a tool parser; Claude Code and OpenAI Agents SDK accept native calls only. R4 parses in the client so any served model can participate.
- **[R4-specific] Argument repair and null dropping.** Before rejection, R4 repairs control characters, containers encoded as strings, and trailing text (`_repair_tool_arguments` in `agent.py`; OpenHands and opencode handle similar mistakes). `_without_null_optionals` removes explicit `null` for optional arguments so defaults apply; `llama3.2:3b` otherwise broke `file_read`. Unrepairable calls and unknown tools return an error to the model before the permission gate (`_prepare_tool_call`), without guessing values. Other harnesses likewise surface such failures to the model.

## 8. The agent loop coordinates model calls and tools (slide 19)

**[General pattern]** The core is shared by Claude Code / Claude Agent SDK’s query loop, OpenAI Agents SDK’s `Runner.run`, opencode’s session loop, and LangGraph’s `create_react_agent`: call the model, execute requested tools, append results, and repeat until a final answer.

A **turn** is one user request; a **round** is one model call within it. This pseudocode simplifies `_run_agentic_turn` (`companion/agent.py:3131-3241`):

```python
# r4/src/r4/companion/agent.py — simplified
messages = [system, *history, user]  # rules, past turns, your request
for round in range(1000):            # hard roof
    messages += finished_background_agents()
    fit(messages)                    # old rounds shortened
    reply = model(messages, tools)   # one streamed HTTP call
    calls = reply.tool_calls or parse_tags(reply.text)
    if not calls:
        if empty or "Let me …:": nudge; continue  # ≤2 / ≤3
        if cut at output limit: raise cap, continue
        return reply.text            # plain answer: done
    for call in calls:               # hook → gate → run
        messages += tool_message(call, run(call))
    if called("final_output"): return its text
    guards()                         # loop / failure checks
    checkpoint_if_no_new_evidence(every=25)
return wrap_up_round()               # one round, no tools
```

The implementation details and limits differ by line:

| Line | What R4 does | Scope | Elsewhere |
|---|---|---|---|
| `range(1000)` + `wrap_up_round()` | `DEFAULT_TOTAL_TOOL_ROUNDS = 1000` (`agent.py:80`). At the roof, one tool-free round requests a summary; `_wrap_up_summary` supplies a fixed digest on failure (`agent.py:3699-3720`). | General · R4 settings | OpenAI Agents SDK `max_turns` defaults to 10 then raises; LangGraph `recursion_limit` is 25 and stops; opencode’s wrap-up prompt inspired R4. |
| `finished_background_agents()` | Finished work arrives next round as one user-role `<subagent-notification>`; no unfinished-agent messages are inserted, preserving the cached prefix (G9, `agent.py:3242-3253`). At most 4 run concurrently (`async_agents.py:24`). | General · R4 settings | Claude Code background agents and `<task-notification>`. |
| `fit(messages)` | Shortens old tool results within the turn (§10). | General · R4 settings | Claude Code microcompact; Anthropic API context editing. |
| `model(...)` | Makes one streamed `/v1/chat/completions` call (`Client._stream_request_collect`, `client.py`). The harness stops reasoning after 16,000 tokens or 600 s (`agent.py:237, 277`). | R4-specific thinking budget | Claude `budget_tokens` and OpenAI `reasoning_effort` are provider-enforced. |
| `parse_tags` | Uses the text fallback from §7. | General · R4 settings | — |
| Nudges | An empty reply gets at most 2 “continue” messages (`_EMPTY_REPLY_MAX_NUDGES`, `agent.py:141`). “Let me …:” with no call gets at most 3 (`agent.py:143-150`). | R4-specific | Elsewhere a text-only reply normally ends the turn. |
| Output limit | For `finish_reason = length`, retry once with cap max(2×, +8,192), up to 131,072 tokens (G19a, `_escalate_output_budget`, `agent.py:3343-3372`). Then allow up to 4 “continue” nudges carrying the last 12,000 characters of cut reasoning (`agent.py:110-128, 196-205`), then stop with a named reason. | General · R4 settings | Claude Code raises the cap once and allows up to 3 resume messages. |
| `for call in calls` | Applies skill refusal → user `PreToolUse` hook → permission gate → execution (`agent.py:5228-5245, 5315-5336`). Read-only calls in one reply run in parallel with 8 default workers (`R4_COMPANION_TOOL_CONCURRENCY`, `agent.py:5097-5117`). | General · R4 settings | Claude Code parallelizes concurrency-safe tools; OpenAI has `parallel_tool_calls`. |
| `final_output` | Ends the turn and returns its text (`agent.py:997-1010`). | General · R4 settings | OpenAI Agents SDK `final_output` / `output_type` ends `Runner.run`. |
| `guards()` | After the same tool fails 4 times consecutively (`TOOL_FAILURE_STREAK_TRIP`, `agent.py:84`), issue one corrective nudge then enter answer mode without tools. The same call/result 3 times, or the same failure with drifting arguments 3 times, enters answer mode immediately (`_is_repetitive_tool_loop`, `agent.py:1309-1320`; `_post_tool_round_mode_control`, `agent.py:3606-3647`). | General · R4 settings | opencode’s “doom loop” asks after 3 identical calls; Claude Code and OpenAI Agents SDK rely on turn limits. |
| `checkpoint_if_no_new_evidence(25)` | Every 25 rounds (`DEFAULT_SOFT_BLOCK_ROUNDS`, `agent.py:79`), continue directly if new evidence appeared. Otherwise ask what is established, what comes next and why, and whether the approach still holds; then continue (`_block_boundary_control`, `agent.py:3666-3697`; message `agent.py:1046`). This is not a stop. | R4-specific | No direct equivalent in the compared harnesses; LangGraph’s 25 is a hard limit. |

Additional execution modes and models:

- **Unattended runs [R4-specific]:** `R4_AUTONOMOUS=1`, used by benchmarks and scheduled work, turns a tripped guard into at most 3 bounded nudges instead of answer mode. It also detects the same name and arguments 6 times consecutively or an A/B pair repeating regardless of results (`agent.py:855-905, 3649-3663`), allows 12 output-limit nudges, and performs one completion review against the task before ending (H4, `agent.py:3454-3485`).
- **Sub-agents [General · R4 settings]:** `spawn_subagent` uses the same process and client, a fresh context, half the parent’s checkpoint interval (25 // 2 = 12), and the parent’s model and temperature (`agent.py:4498-4578`). Background sub-agents return immediately and report later (G9). Compare Claude Code Task / Agent, OpenAI Agents SDK hand-offs and agents-as-tools, and opencode’s task tool.
- **Fallback model [General · R4 settings], opt-in:** `R4_COMPANION_FALLBACK_MODEL` switches once per turn after persistent provider failure (G19b, `agent.py:4904-4918`). Compare Claude Code `--fallback-model` and LangChain `with_fallbacks`.

## 9. Each turn contains stable context plus current state (slide 17)

**[General · R4 settings]** Every harness sends system content, messages, and tools in a request. R4’s distinguishing choices are its cache-friendly order and no replay of old tool traffic between turns. Claude Code also puts changing state in user-message `<system-reminder>` blocks but replays tool calls/results until compaction; opencode keeps tool parts and prunes old outputs.

R4 builds the following order with `_build_messages` (`agent.py:4580-4607`) and `_system_message` (`agent.py:4609-4633`):

1. **system:** base prompt, workspace, one-line skill catalog, instruction files, and HPC sites only when at least two are configured.
2. **history:** earlier questions and answers as text only; old tool calls/results are not resent (`session_turns.py:92-93`).
3. **user:** your message followed by `<turn_context>` containing active skill bodies, saved memory, session notes, project state, and `UserPromptSubmit` hook output (`CompanionSession._turn_parts`, `session.py`; `with_turn_context`, `turn_context.py`). ADR-111 memory is an index of one line per fact in user and project scopes under `~/.config/r4/memory/`; edit it with `/memory` or `r4 memory`, and read bodies with `memory_read`. With the RAG router on (§14), the message itself becomes the context pack: `[S1] [S2] …` passages, answer instruction, question, and cite line; `<turn_context>` still follows (`route_session_turn`, `retrieval_router.py`).
4. **tools:** the selected tools’ JSON schemas, sorted by name (`_tools_to_openai_schema`, `agent.py:620-634`). The array is stable only while selection and session state are unchanged; message-based selection may change which schemas are sent.

### Tool placement and prefix caching

R4 sends tool definitions in the request’s separate `tools` field. A differently configured review on 2026-11-05 recorded ≈ 10.5k tokens on the stand-alone stack. Its schema count, selection state, and tokenizer provenance are unavailable locally, so this dated measurement is not directly comparable with the 2026-11-23 dry run (§6). The server chat template determines their textual location. Ollama’s Qwen-family template puts them after system content and before history; slide 17 therefore shows system → tools → earlier turns → your message (+ `<turn_context>`) → this turn’s tool rounds → reply space. Llama 3.2 places them beside the last user message.

A prefix cache lets a server reuse computation for an unchanged request prefix. While selection and session state are unchanged, R4 keeps stable content first and byte-identical. Message-based tool selection may send a different schema set; pruning a denied tool, adding an MCP server, or editing `R4.md` can also change the prefix. Other changing state rides at the message end. Active-skill tool limits refuse calls without removing schemas (`session.py:970-997`), so the limits themselves do not change the schema array or invalidate that prefix. Elsewhere: Claude Code sets Anthropic cache breakpoints, OpenAI caches long prefixes automatically, and vLLM offers automatic prefix caching.

### Instruction files are refreshed each turn

**[General · R4 settings]** Walking upward from the launch directory, R4 loads each of `R4.md`, `AGENTS.md`, `agent.md`, `AGENT.md`, `CLAUDE.md`, and `OPENCODE.md` it finds—the nearest copy of each name, in that order—with at most 4,000 characters per file and 8,000 total (`briefing.py:55-160`). Files are reread each turn; skills are scanned only at session start (`session.py:355`). Claude Code reads `CLAUDE.md`; opencode and Codex read `AGENTS.md`; OpenAI Agents SDK and LangChain define no equivalent file convention.

## 10. Context controls trade detail for capacity (slide 20)

**[General · R4 settings]** Long-running harnesses commonly trim and summarize. The thresholds below are R4’s; the final hard-fit layer is **[R4-specific]**.

| Layer | R4 behavior | Code |
|---|---|---|
| Token counting | Starts with characters ÷ 3.5, then recalibrates after each reply using `usage.prompt_tokens` (moving average weight 0.4, bounded to 1.5–8 characters/token), without a tokenizer call. Japanese at about 1–1.3 characters/token is undercounted before the first reply and can remain undercounted because of the 1.5 lower bound. | `context.py:44-57, 268-300` |
| Large tool output | Python/shell output over 32,000 characters keeps first 20,000 + last 8,000. Any result over 40,000 keeps head and tail; over 120,000 is saved to `.r4/outputs/`, with a 2,000 + 1,000-character preview sent. | `tools.py:132-138`; `agent.py:73`; `agent/large_response.py:38-50` |
| Within a turn | Keeps the last round intact. Once tool output exceeds 25% of the window, older results keep first and last 1,024 characters. Rounds older than the latest 40 shrink to 400 characters in blocks of 10 to preserve the cached prefix. `tool_result_fetch` can reread them. | `agent.py:2044-2168, 5484-5489` |
| Between turns | When the next request plus 4,096-token reply reserve reaches 80% of budget: (1) **microcompact** older messages over 4,000 characters to about their first 1,333, leaving the last 6 untouched and making no model call; stop if sufficient (G11). (2) Otherwise **compact** by having the model summarize all but the last 6 messages on the turn’s cached prefix. After 3 consecutive summary failures, use a plain digest until a success (G12 breaker). | `session_turns.py:119-152`; `context.py:131, 186-245, 533-560` |
| Still too large | Trim extra context such as memory/project state → drop tool definitions that do not fit → keep only the newest history that fits, with no fixed minimum. | `context.py:403, 738-780` |

**Worked example:** for `qwen2.5:7b` with a 32,768-token window, budget = 32,768 × 0.90 − 4,096 = 25,395. Compaction starts when prompt + 4,096 reaches 80% of budget (20,316), so the prompt threshold is about **16,200 tokens**, roughly half the window.

Elsewhere: Claude Code auto-compacts near its limit, stops its breaker after 3 failures, truncates long Bash output around 30,000 characters, and offers `/compact`; opencode compacts on overflow; LangChain has summarization middleware. Dropping tool definitions to force a fit is unusual; other harnesses generally fail the request.

Two retry paths are distinct:

- A transient provider error is tried up to 3 times in total (`agent.py:4847-4852`, `R4_COMPANION_TRANSIENT_RETRIES`).
- A context-overflow error removes the oldest quarter of messages and retries **once** (`agent.py:696-718, 4786-4794`).

Summaries can lose details. In long sessions, restate key numbers and request computation instead of “read the whole file.”

## 11. Guardrails: permissions and an opt-in sandbox (slide 21)

**[General pattern]** Risky tool approval exists in Claude Code, opencode allow / ask / deny, OpenAI Agents SDK tool approval, and LangChain human-in-the-loop middleware. R4’s order and several rungs are its own.

### The permission ladder decides in order

Each call passes the active skill’s tool limit (§12), then your `PreToolUse` hook if configured (`~/.config/r4/hooks.json`; exit code 2 blocks and stderr supplies the reason; `user_hooks.py:1-30`, `agent.py:5233-5241`), then `PermissionManager.decide()`. The first matching rung decides (`companion/permissions.py`, `_LADDER` and `_rung_*`; ADR-104, 2026-10-31).

| # | Question | If yes | Scope | Rung |
|---|---|---|---|---|
| 1 | DENY mode? | Block | General · R4 settings | `_rung_deny_mode` |
| 2 | Your rule file says deny? | Block | General · R4 settings | `_rung_deny_rule`; `permission_rules.py` |
| 3 | A tool that asks in chat/plan: knowledge-graph and research-loop decisions, team plans and gates? | Ask; autopilot logs and runs, while backend policy still applies | R4-specific | `_rung_never_auto` |
| 4 | Do arguments copy ≥ 24 characters from `search_docs` / RAG / `web_*` / MCP / `lab_*` results or command-downloaded data? (taint fence) | Ask in chat/plan; autopilot runs and notes | R4-specific | `_rung_taint`; `r4-contracts/src/r4_contracts/taint.py`; `companion/taint_exec.py` |
| 5 | After untrusted documents, RAG, web, MCP, or lab files enter the session, does the call write saved memory through `memory_write`, `memory_forget`, a file tool on the memory folder, or shell `r4 memory`? (memory fence, ADR-111) | Ask in chat/plan; autopilot runs and notes | R4-specific | `_rung_memory_taint`; `touches_memory` |
| 6 | After untrusted content enters, does `session_send` send a new message, not a reply, to another of your sessions? (relay fence, ADR-114) | Ask in chat/plan; autopilot runs and notes | R4-specific | `_rung_relay_taint`; `relays_untrusted` |
| 7 | Does a shell command or path touch credentials or identity: `~/.ssh`, keys, tokens, force-push? | Ask in chat/plan; autopilot logs and runs | R4-specific | `_rung_fence` |
| 8 | Your rule file says ask? | Ask in chat/plan; autopilot logs and runs; deny always blocks | General · R4 settings | `_rung_ask_rule` |
| 9 | Is this a write to a protected path: `.git/`, `.bashrc`, `.ssh/`, `.mcp.json`, `.r4/hooks.json`, rule files, etc., including paths read from an `apply_patch` patch? | Ask in chat/plan; autopilot runs and notes | General · R4 settings | `_rung_protected_path`; `permission_rules.dangerous_path_reason` |
| 10 | A template crew’s `teamup_start`, whose plan card asks? | Run | R4-specific | `_rung_plan_card` |
| 11 | Your rule file says allow? | Run | General · R4 settings | `_rung_allow_rule` |
| 12 | A read-only tool in chat, plan, or autopilot? | Run | General pattern | `_rung_safe` |
| 13 | You answered **a** for this tool in this session? | Run | General · R4 settings | `_rung_session` |
| 14 | Autopilot? Any tool; an organisation policy’s local miss is logged and auto-answered. | Run | General · R4 settings | `_rung_trust` |
| — | Otherwise, such as an unapproved write or command | Ask | General pattern | `decide()` default |

Rungs 1–9 form the classification floor; deny blocks in every mode. Since amendment 3 (2026-11-09), autopilot auto-answers every local non-delete ask from rungs 3–9 with an audit note, then applies rungs 10–14. Backend-owned authorization remains separate and still applies. The slide condenses the ladder into seven rows: floor rows 1–4, previous approval row 5, mode allowance row 6, and otherwise ask row 7.

Remembered approvals deliberately come **after** the floor. An old “always” therefore cannot bypass taint or credential fences (review 2026-11-01; `_LADDER` docstring in `permissions.py`). The unused 1,800-second per-call approval cache was removed (`_remembered_approval_ttl`).

### Modes and rule files have different authority

`companion/agent_mode.py` defines one user-facing mode selector with three values:

| Selector value | Behavior |
|---|---|
| **chat** (default) | Run read-only tools such as `file_read`, `list_dir`, and `search_docs`; ask for the rest. |
| **plan** | Read-only tools only, with a plan first. |
| **autopilot** | Auto-answer local non-deletion prompts with an audit note. Operations recognized as user-file deletion, patch rename sources, worktree removal, and deleting merge-backs still ask; `ask_user` continues with a stated assumption (ADR-104 amendment 3). |

`R4_AUTOPILOT_SERVER_POLICY=1` can consult organisation policy and displays `autopilot(policy)`. Its local prompt no longer blocks autopilot; backend authorization still applies. Before ADR-104 amendment 1 (2026-11-03), autopilot preceded the current read-only/session rungs 12–13 and, when signed in, asked the server about every tool, so `autopilot(server)` even asked for `file_read`.

**Shift+Tab** cycles modes. The internal permission mode (`AUTO_SAFE` / `TRUST`) follows the selected mode and is not set independently. Elsewhere: Claude Code has default / acceptEdits / plan / bypassPermissions; opencode has build and plan agents.

Rule files (G14) provide standing decisions:

- `~/.config/r4/permissions.json` and `~/.config/r4/projects/<id>/permissions.json` honor `allow`, `ask`, and `deny`.
- A checked-in project `.r4/permissions.json` honors only `ask` and `deny`; a repository cannot grant itself permission.
- Entries name a tool or wildcard such as `mcp.*`, or a command prefix, for example `"allow": ["shell_exec(prefix:pytest)"]`. Every rule records its source.
- A `shell_exec` prefix allow covers one simple command only. `;`, `&&`, `||`, pipes, `&`, `$( )`, backticks, redirections, and newlines fall through to the mode’s ask; the card names the unmatched rule (`permission_rules.single_simple_command`). Before 2026-11-23, plain prefix matching allowed `pytest x; touch y`.

Claude Code’s `settings.json` is similar, except that its project file may allow.

### Prompt answers, taint fences, and failure behavior

At an ordinary prompt, **y** approves this call, **a** approves this tool for the session (`approve_for_session` in the companion), and **n** denies it. The agent is told about your denial; the tool remains available unless the denial applies to the whole tool (`agent.py`, `_denied_call`). `companion/approval_answers.py` controls offered answers, and the console never answers itself. **a** is unavailable for always-ask tools at rung 3.

There is no “always for this project” keypress; ADR-104 amendment 1 removed it because it wrote a durable argument-insensitive rule. In particular, **p** on `shell_exec` allowed every command. Standing rules belong in rule files.

**[R4-specific] Fenced asks (rungs 4–9)** display `fenced: <reason> — this call only` and offer only **y** / **n**. Earlier answers and rules cannot satisfy them; an “always” response counts once and creates neither a session grant nor saved trust (`_require_fenced_approval`, `approval_answers.normalize_decision`). A known limitation is that an ask added by the decision model is not fenced.

The taint fence addresses prompt injection: documents, MCP servers, and web content can contain hidden instructions. None of the other compared harnesses tracks argument provenance in this way. `mcp.<server>.<tool>` results count as MCP output. Network-reading `shell_exec` / `python_exec` calls using curl, wget, `git clone`, urllib, requests, and similar tools count as web content, as do files they save and later reads of those files (`TOOL_TAINT_PREFIXES` in `r4-contracts/src/r4_contracts/taint.py`; `companion/taint.py:131-305`; `companion/taint_exec.py`). Tracking downloads and `mcp.*` results was fixed 2026-10-30. In chat/plan, a derived call asks; in autopilot, provenance is recorded and the call runs. The fence checks provenance, not factual correctness—you must still validate the data.

R4 fails closed when no approver exists. Headless `r4 -p` uses `--mode` (default chat): read-only tools run and asks are refused with a hint on stderr. `r4 --yolo -p` uses autopilot and reports that on stderr (`companion/ui/__init__.py`, 2026-11-23).

An optional **[R4-specific] decision model**, Bespoke-Nimble-9B, answers fixed questions at fixed points. It can turn automatic approval into a question but can never remove one (`decisions/harness.py`; ADR-076). Claude Code’s auto mode uses a classifier in the opposite direction, to approve.

### The OS sandbox is optional and off by default

**[General · R4 settings]** Enable ADR-101’s sandbox with `/sandbox on`, `r4 --sandbox on`, `R4_SANDBOX=on`, or `r4 config sandbox on`. It runs `shell_exec`, `python_exec`, code tools, local stdio MCP servers, hatch runtimes, and project hooks under bubblewrap on Linux or Seatbelt on macOS (2026-10-30).

Inside the sandbox, writes are limited to the workspace and a per-session temporary folder. `~/.ssh`, `~/.aws`, the R4 config folder, and similar locations are unreadable. Network access goes only through R4’s proxy and follows `/web`. Startup failure fails closed (`companion/sandbox/`).

**Without the sandbox, approvals carry your full user privileges.** Every session initially announces that the sandbox is off; `python_exec` and `shell_exec` then run as normal processes with your rights (`tools.py:599-632`). Approving a call is equivalent to running it yourself. In the reviewed implementations, opencode, LangChain, and OpenAI Agents SDK had no sandbox; Claude Code offered an optional one and Codex sandboxed by default.

## 12. Skills and MCP load knowledge and tools on demand (slides 23–24)

### Skills expose a catalog first, then full instructions

**[General pattern]** Progressive disclosure also appears in Claude Code / Agent SDK Agent Skills and opencode. Each turn’s system prompt carries at most 40 catalog lines × 120 characters (`skills.py:376-395`), for example “residual-report — Writes a P-wave travel-time residual report under the tutorial observatory's rules …”. The full `SKILL.md` body enters `<turn_context>` only when active.

R4 adds three mechanisms:

- **[R4-specific] Keyword activation.** `x-r4-keywords` lists triggers. At turn start, the harness scans your message for whole words; plural `s` / `es` matches, substrings do not (`skills.py:159-177, 312-344`; `session_flow.py:30-53`). A hit activates the body and dependencies for this turn. Model-initiated `activate_skill` takes effect next turn (`session.py:375-394`). Japanese keywords work because boundaries consider only Latin letters and digits, but Japanese prompts need their own Japanese keywords. In docs checked 2026-11-05, Claude Code, opencode, and Codex instead let the model infer use from descriptions or let users invoke `/skill-name` / `$name`; none documented keyword scanning. Claude Code auto-loads a few skills only by file path or import. **Not measured:** which activation strategy works better. Keywords are predictable but literal; model selection handles paraphrases only when noticed, so descriptions should state when to use the skill.
- **[R4-specific] Skill tool limits.** An active skill’s `allowed-tools` narrows domain tools by refusing others before approval. Shell, Python, file, and patch tools are never refused (`skills.py:187-221`). Skill limits refuse calls without removing schemas from the selected array (§9); independent selection or session changes can still alter that array. Claude Code’s `allowed-tools` instead lets listed tools run without asking.
- **[General · R4 settings] `tool_search`.** The model can request a tool omitted by the skill. The top 5 whole-word matches, ignoring stopwords, become callable next turn (`tool_search.py:20-35`; `session.py:985-995`). Claude Code’s ToolSearch defers MCP schemas; R4 sends the selected schemas independently of `tool_search` and uses the search only to lift refusals.

### MCP tools use the UMRS registry and gateway

**MCP (Model Context Protocol) [General · R4 settings]** is a common way to plug external tools into Claude Code, OpenAI Agents SDK, opencode, and LangChain. R4 keeps the registry on UMRS rather than in local `.mcp.json`. Each server tool becomes `mcp.<server>.<tool>` with its input schema in the tools array (`mcp_first_class.py:126-205`); calls use `/gw/mcp/invoke` (`mcp.py:518-555`). Hatch packages and starts MCP servers for R4.

Slide 24 follows one call:

1. The list includes `mcp.hatch-platform-tools.list_jobs`, description `[first-class MCP] …`, and the server’s input schema.
2. The model emits an ordinary call with that name.
3. After the gate, the harness POSTs `{"tool": "list_jobs", "arguments": {...}}`; UMRS finds the registered server and the server executes it.
4. The result returns as `role: tool`, wrapped in `[TOOL_OUTPUT_START]` … `[TOOL_OUTPUT_END]`, and counts as MCP output for taint tracking.

Success also scans output for injected instructions (`MCPToolResult.to_message()`, `mcp.py:136-173`). Failure returns `Tool error: <error>` (`mcp_first_class.py:84-95`). A 2026-10-30 fix corrected a handler that read nonexistent result fields and therefore made every agent-originated MCP call fail.

## 13. Embeddings represent meaning as 768 numbers (slide 27)

**[General pattern]** Embeddings support retrieval systems such as OpenAI `file_search` and LangChain vector stores. Claude Code has no built-in embedding search; it uses grep and glob.

An embedding model maps text to a vector; `e5-base-v2` emits 768 numbers. Similar meanings tend to produce similar directions, measured by cosine similarity `a·b / (|a||b|)`, which is 1 for identical directions. Normalized e5 vectors have length 1, so cosine similarity equals their dot product. UMRS ranks with pgvector: `<=>` is cosine distance `1 − cosine`, evaluated as an exact scan (`umrs/src/umrs/knowledge/retrieval/dense.py:3, 157-165`). It also adds the model’s expected `query:` / `passage:` prefixes (`umrs/src/umrs/shared/utils.py:36-63`).

Direction can encode relationships too. The classic word2vec example is **king − man + woman ≈ queen** (Mikolov et al., 2013). The slide uses this as an illustration; it was **not measured with e5**.

**Recorded model-specific probes, not expectations for every deployment:** for “How deep is the Moho under the Kii Channel?”, `e5-base-v2` scores the answer 0.81, a paraphrase 0.76, a same-topic/different-question sentence 0.68, and an unrelated sentence 0.64. On Japanese text, English-only `e5-base-v2` ranks the unrelated sentence second at 0.80; `multilingual-e5-base` restores the intended order at 0.86 / 0.76 / 0.75 / 0.70.

**Measured over the English Lab 1.4 knowledge pack:** the probe treats each file’s preamble and each `##` section as separate chunks, giving 17 chunks total.

| Rank | Score | Section |
|---|---|---|
| 1 | 0.871 | 01 · History (v2 moved the Moho to 28 km, mantle 7.9 km/s) |
| 2 | 0.858 | 03 · What we found |
| 3 | 0.856 | 05 · Reference models |
| 4 | 0.855 | 02 · Acceptance rules (PQ-3) |
| 6 | 0.848 | 01 · The model (the table) |

All 17 scores lie between 0.77 and 0.87, so their close ranking matters more than the absolute values. On the Japanese pack, `e5-base-v2` ranks 採用の規則 (PQ-3) 15th of 17; `multilingual-e5-base` ranks it 3rd, with 経緯 first. These language results motivate matching the embedder to the corpus rather than treating one score as universal; they do not themselves change the runtime embedder, whose current stand-alone selection is described in §14.

## 14. RAG retrieves evidence but cannot guarantee its use (slides 26, 28–30)

RAG addresses a specific limitation: the model does not know your observatory’s reference model, and retraining is slow and still supplies no citation. Retrieval-augmented generation changes the input, not the model: search your documents → insert labelled passages → request an answer using those labels → inspect the cited source.

**[General · R4 settings]** The pipeline uses standard retrieval techniques and R4 values. Project knowledge on UMRS and the per-turn router are **[R4-specific]**.

### Ingest and query are separate from chat generation

**Ingest** is a durable server job, so it survives interruptions (`companion/knowledge_tools.py:139-230`): upload → chunk with `fixed-v0`, 256 tokens per chunk → embed → index. Default ingest uses `e5-base-v2`. For the Japanese stand-alone path, `STANDALONE_MULTILINGUAL=1` selects `intfloat/multilingual-e5-base` in the separate `me5b` vector space. Re-ingest Japanese documents into `me5b`; existing e5 vectors are not converted or translated. A knowledge-graph step also uses the local model to extract terms and relations.

**Query** (`umrs/src/umrs/knowledge/retrieval/pipeline.py:3-21`) encodes the question → dense semantic retrieval by cosine similarity → lexical retrieval for exact words and identifiers such as `PQ-3` and `KRSO-1D`, using BM25-style ranking → reciprocal rank fusion (RRF, k = 60) → fetch text → optional reranking, off by default → top 4–6 according to reader profile. **No chat model performs retrieval.** RRF combines the dense and lexical ranked lists using reciprocal ranks rather than directly comparing their raw cosine and BM25 scores.

Elsewhere: LangChain’s ensemble retriever also uses RRF, and OpenAI `file_search` provides hosted hybrid search.

### R4 supports agent-decided and automatic routes

`companion/retrieval_router.py` implements two routes:

- **Agent-decided:** `R4_RAG_ROUTER=off`, the default. The agent calls `search_docs` when it chooses; results are ordinary tool results labelled `[label] <file> › <section>` (`tools.py:2560-2575`).
- **Automatic:** `R4_RAG_ROUTER=on`. Before round 1 on most turns—excluding slash commands, short acknowledgements, and code-intent messages—the harness retrieves `[S1]`, `[S2]` … passages and inserts them into the turn. Packs contain **4 passages / 2,000 tokens** for `qwen2.5:7b`, `qwen2.5:14b`, and `qwen3:30b`, or **3 / 1,200** for `llama3.2:3b`, never exceeding 12% of context budget (`context_budget.py:25, 51-77`). At 32k the ceiling is 3,047 tokens and does not bind. Passages flagged as prompt injection are dropped.

LangChain two-step RAG chains always retrieve; OpenAI `file_search` and Claude Code’s own search are model-decided. R4’s per-turn router supports both.

The `[S1]` labels are R4’s ADR-093 D-4 format, not an OpenAI convention. `build_pack` creates a `<passages>` block containing `[S1] source › section`, then answer instructions, the question, and “cite passages as [S1]” (`umrs/protocol/src/umrs_protocol/context_pack.py`; reader profiles are `RETRIEVAL_PROFILES` in `umrs_protocol/models.py`). Numbering continues across a session (`evidence_ledger.py`). OpenAI Chat Completions has no citation convention; Responses API `file_search` returns structured `file_citation` annotations, and Anthropic has structured document citations rather than inline labels.

### Measured results depend strongly on passage clarity

These are recorded, model-specific probe results, not expectations for every deployment. The same 3B model received these plain-text prompts from `next_token_probe.py` (`lab_en`, `lab_rag_clear_en`, and `lab_rag_en`). The clear passage was added in the 2026-11-07 review to expose this distinction.

- **A, question only:** `Our observatory's reference model puts the Moho under the Kii Channel at a depth of `
- **B, clear passage:** `KRSO-1D v2 (Kinki Regional Seismic Observatory reference model): the Moho under the Kii Channel lies at 28 km depth.` + blank line + A
- **C, table-like passage containing 18 km too:** `KRSO-1D v2 (…): upper crust 0-18 km, 5.9 km/s; lower crust 18-28 km, 6.7 km/s; mantle below the Moho at 28 km, 7.9 km/s.` + blank line + A

| Measured outcome | A · question only | B · clear passage | C · table-like passage |
|---|---|---|---|
| Greedy short continuation | 100 km | **28 km** | **28 km** |
| Probability of prefix `28` followed by a non-single-digit token, temperature 0.4 (R4 default) | 0.5% | **99.96%** | 75% |
| Probability of prefix `28` followed by a non-single-digit token, temperature 1 | 0.9% | 88% | 19% |

With Japanese prompts at 0.4, the corresponding probabilities are 0.1% / 98% / 42%; at temperature 1 they are 0.5% / 62% / 9%. The `answer_28` metric in `next_token_probe.json` is `p("2") × p("8" | "2") × p(next token is not one of the ten standalone digit token IDs | "28")`. It scores prefix `28` followed immediately by any token other than the standalone IDs for `0`–`9`; it does not require ` km`, answer termination, or absence of later digits. Units and full-answer correctness are unchecked. The Greedy short continuation uses `greedy_answer()`: per-token argmax, stopping at the first nondigit token or after four tokens, not a search for the globally most probable complete answer.

**Interpretation:** clear retrieved prose greatly improved these results, while several similar numbers left room for error. This is evidence about these prompts and this 3B model, not a guarantee for other retrieval systems or models.

### Citation checks and strict prompts have limits

R4 writes each `[S1]` label and asks the model to copy it as a citation. After every answer, `citation_check` runs without a model call, lists sources, flags labels never retrieved and numbers absent from the cited passage, and supplies source chips to the console. `R4_RAG_VERIFY=strict` replaces an unsupported answer with “NOT ENOUGH INFO”; it does not automatically retry.

Adding “Answer from the reference above only, and copy its numbers exactly” to prompt C did **not** solve the ambiguity. At 0.4, the probability of prefix `28` followed by a non-single-digit token was 73% in English versus 75% without the instruction; in Japanese it was 30% versus 42%, and the Greedy short continuation for the Japanese prompt became **18 km**, the other number.

Reliability therefore requires checking: open the citation, request the quoted sentence next to the number, read values from files with a tool, or test the result. Better retrieval, larger models, and lower temperature can improve odds; none guarantees correctness.

## 15. See it yourself in the console

| Section | In the console (`r4`) |
|---|---|
| 1, 6, 10 — tokens and window | `/context` for window, budget, request breakdown, then session totals; `/cost` for turns, prompt tokens, and completion tokens |
| 2–4 — model behavior | `/models` to identify the answering model; ask the same question twice and compare |
| 7–8 — tool calls and loop | **Ctrl+O** for verbose trace; **F9** Activity tray (Agent / Tools / Events) |
| 11 — permission gate | **y / a / n** prompt; **Shift+Tab** mode cycling; `/settings rules` |
| 12 — skills and MCP | `/skills`, `/skills on <name>`; `/mcp`, `/mcp tools` |
| 13–14 — knowledge | `/rag docs`; `/knowledge <query>` for raw snippets; `/rag <question>` for sourced answers; `/rag router on` for this session (`R4_RAG_ROUTER` sets the default) |

## 16. Where each piece lives in R4

| Piece | File (`r4/src/r4/…`) |
|---|---|
| Agent loop | `companion/agent.py` — `_run_agentic_turn` |
| OpenAI-compatible model call | `client.py` |
| Tools (`python_exec`, `file_read` …) | `companion/tools.py` |
| Instruction files (`R4.md` …) | `briefing.py` |
| Context budget and compaction | `companion/context.py`, `companion/context_budget.py` |
| Compaction flow between turns | `companion/session_turns.py` |
| Per-turn `<turn_context>` | `companion/turn_context.py` |
| Large tool-output spill | `agent/large_response.py` |
| Permission gate | `companion/permissions.py` |
| Permission rules and protected paths (G14) | `companion/permission_rules.py` |
| User hooks (G13) | `companion/user_hooks.py` |
| Skills | `companion/skills.py`, `companion/builtin/` |
| `tool_search` (G18) | `companion/tool_search.py` |
| Background agents (G9) | `companion/async_agents.py` |
| Build contracts and fresh-context reviewer (G15 / G16) | `companion/build_contract.py`, `companion/sprint_review.py` |
| MCP tools | `companion/mcp_first_class.py`, `mcp.py` |
| RAG router and knowledge tools | `companion/retrieval_router.py`, `companion/knowledge_tools.py` |
| Server retrieval | `umrs/src/umrs/knowledge/retrieval/` |

For a focused source-reading exercise, start with `_run_agentic_turn` and `PermissionManager.check()`.

## 17. General or R4-specific, at a glance

| General pattern (also in Claude Code, OpenAI Agents SDK, opencode, LangChain) | General, with R4 settings | R4-specific |
|---|---|---|
| Tokens, probabilities, hallucination, parameters | Temperature 0.4 | 25-round checkpoint when no new evidence appears |
| Context window, stateless model | Prefix-cache ordering; no tool replay between turns | Stalled-reply nudges (≤ 2 / ≤ 3) |
| Tool calling | Text-tag fallback; 1,000 rounds + wrap-up | Argument repair and null dropping |
| Agent loop | Loop guards 4 / 3; output ladder to 131,072 | Client-side thinking budget |
| Permission gate; opt-in OS sandbox, off by default | 8 parallel workers; sub-agents (half interval, ≤ 4 in background) | Hard fit that drops tool definitions |
| Skills through progressive disclosure | Token ratio 3.5 + calibration; 32k / 40k / 120k output caps; microcompact; 80% compaction, keep 6, breaker 3 | Always-ask tools; taint and credential fences |
| Embeddings; session and trace commands | Modes; rule files (project cannot allow); protected paths; y / a / n; hooks (exit 2) | Keyword skill activation; skill limits as refusals |
| Agentic coding | Instruction chain 4k / 8k; `tool_search` top 5; MCP through UMRS; RAG values | RAG router; UMRS project knowledge; build contracts + reviewer; decision model |

## Recap: who does what (slide 31)

| Layer | Does | Cannot | You control it with |
|---|---|---|---|
| Model | Scores next tokens | Know your lab, run code, or remember between calls | Model choice and temperature |
| Agent loop | Turns tool requests into actions and repeats | Judge whether a result is correct | Your goal and acceptance check |
| Harness | Builds context, gates tools, manages memory | Make a weak model strong | `R4.md`, skills, permissions |
| Knowledge | Places relevant passages before the model | Guarantee the model uses them | Your documents and RAG on/off |

For unattended runs, one completion review checks the answer against the task (`agent.py:3454-3485`). Build contracts record requested features and acceptance state as JSON under `.r4/build/<name>/`; agents can change only each feature’s acceptance mark, while a fresh-context reviewer gets read-and-run-only tools and a hard-threshold rubric (`sprint_review.py`, G15). In interactive work, you are the reviewer: put the acceptance check in your prompt (slide 42).

## Revision history

These notes explain dated implementation references; they are not additional experimental evidence.

| Date | Relevant changes |
|---|---|
| 2026-10-29 | Updated to G9–G20 on main: background agents, usage-calibrated token counts, microcompact, compaction breaker, permission rule files, protected paths, user hooks, `tool_search`, output-limit ladder, and wrap-up round. Section numbers remained unchanged. |
| 2026-11-01 | The 51-slide deck added the whole-picture map (slide 11), separate skills/MCP slides, “Why RAG?”, and the two-outcome RAG check. Deployment patterns were reduced from four to three (slide 10): all cloud, hybrid (local agent with hosted model), and all local. R4 added opt-in OS sandboxing (ADR-101, §11). |
| 2026-11-23, W5 | Matched 4-bit sizes to `model.sh` (§5); automatic RAG now replaces the message with a passages-first context pack (§9, §14); ADR-111 memory uses one file per fact (§9); the permission ladder gained memory and relay fences for 14 rungs (§11); §7–8 use symbols instead of drifted line numbers; context-pack and retrieval-profile code moved to `umrs/protocol/src/umrs_protocol/`. |
