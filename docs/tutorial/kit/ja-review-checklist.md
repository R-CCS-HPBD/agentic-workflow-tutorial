# Japanese review checklist

Updated 2026-12-01 · for a native Japanese reviewer.

Review the Japanese tutorial and deck, then send your findings to `<CONTACT>` by `<REVIEW_BY>`. You do not need to run the software.

The Japanese pages mirror the English pages. Where they differ in substance, the English pages take precedence (`docs/tutorial/README.md`). Focus on natural Japanese and on places where the Japanese no longer matches the English meaning.

Navigate by the section names below. Earlier versions of this checklist used line numbers, which changed when the pages were reorganized.

## Review the files in priority order

| Priority | Material | Path |
| --- | --- | --- |
| 1 | Prework for every attendee | `docs/tutorial/ja/00-prework.md` |
| 1 | Prework email | `docs/tutorial/kit/prework-email.ja.md` |
| 1 | Part 1 labs used during the session | `docs/tutorial/ja/01-part1-labs.md` |
| 2 | Part 2 labs | `docs/tutorial/ja/02-part2-labs.md` |
| 2 | Slide text and speaker notes | `docs/tutorial/slides/tutorial-r4-umrs.ja.pptx` (55 slides) |
| 3 | Facilitator guide for staff | `docs/tutorial/ja/03-facilitator-guide.md` |
| 3 | Background reading | `docs/tutorial/ja/04-background-model-agent-harness.md` |

The English counterparts have the same file names under `docs/tutorial/en/`.

### Check the built deck

Review the built `.pptx`, including the speaker notes under each slide. Report findings by slide number.

The Japanese source is the second element of each `("English", "日本語")` pair in `docs/tutorial/slides/slides_*.py`. Comments inside code panels come from `docs/tutorial/slides/code_comments_ja.py`.

The build converts half-width `:` `(` `)` in Japanese text to full-width characters. Judge punctuation in the `.pptx`, not in the Python source.

## Check language and fidelity

- [ ] **Use one Japanese term per concept.** Check the tutorial and deck for the alternatives listed in the terminology table. Recommend one form for each concept; the maintainer will apply it consistently.
- [ ] **Keep the intended register.** The rewritten handbook pages and email use です・ます. Concise noun phrases are acceptable in lists and tables. Flag shifts to plain form that feel accidental or make an instruction unclear.
- [ ] **Rewrite machine-like phrasing.** Look for literal English word order, long chains such as の…の…の, nested parentheses, unnecessary katakana, and sentences that need a second reading. Suggest natural Japanese without preserving the English sentence boundaries.
- [ ] **Keep code byte-identical to English.** Commands, flags, paths, filenames, model names, numbers, and output lines in fenced blocks and `inline code` must match. Intentional exceptions are translated code comments, attendee chat prompts, the `knowledge-pack/ja` path, and explanatory labels in the two illustrative background blocks. Report every other difference.
- [ ] **Match English numbers, dates, and units.** Check station counts (25, 30), distances (268 km, 275 km, about 130 km), residuals (−1.12 s, 1.32 s, +0.04 s, 0.46 s), window and budget (32,768 / 25,395), timings, slide numbers, dates, and versions (`1.0.0` → `1.0.1`). Where the English prose uses a minus sign, use `−` (U+2212).
- [ ] **Find meaning drift.** Flag Japanese that adds, removes, or changes information. Pay attention to optional versus required actions, what to type versus what to expect, model-tier boundaries, and warnings such as “never use `!` for this” and “answer **n**.”
- [ ] **Keep fixed names in English.** This includes console keys (Ctrl+O, F9, Shift+Tab, Alt+W), mode names `chat` / `plan` / `autopilot`, `/web` choices `off` / `allowlist` / `public`, approval keys **y** / **a** / **n**, quoted UI labels such as “Open pane: Settings,” and status values PASS / WARN / FAIL. Keep the ISC citation in English.

## Choose consistent terms

The table lists terms to compare across the rewritten pages and the deck. Some alternatives may no longer occur; report only inconsistencies you find, and suggest the clearest form.

| English | Japanese forms to check |
| --- | --- |
| pick (arrival-time reading) | 読み取り値; the first definition may include ピック |
| taint fence | 汚染フェンス |
| harness | ハーネス |
| travel time / travel-time curve | 走時 / 走時曲線 |
| residual | 残差 |
| station | 観測点 |
| first arrival | 初動 |
| origin time / hypocenter | 発震時刻 / 震源 |
| Moho | モホ面 |
| crossover distance | クロスオーバー; consider whether 交差距離 is clearer |
| solver | ソルバ / ソルバー |
| eikonal | アイコナール |
| synthetic fallback event | 合成データ / 合成イベント; keep the invented provenance clear |
| approval card | 承認カード / 確認カード |
| allow rule | 許可のルール / 許可ルール |
| always-ask tools | 毎回確認が必要なツール / 常に確認が必要なツール |
| context window | コンテキストウィンドウ / ウィンドウ / コンテキスト長 |
| context budget / working budget | コンテキスト予算 / 作業用の予算 |
| instruction file | 指示ファイル |
| tool schema | ツールのスキーマ |
| tool call | ツール呼び出し |
| tool trace / Activity tray | ツールトレース / アクティビティ・トレイ |
| terminal pane | ターミナルのペイン / ターミナルペイン |
| Work pane | Work ペイン |
| knowledge pack | ナレッジパック |
| embedding / chunk / re-ranking | 埋め込み / チャンク / 再ランキング |
| skill | スキル |
| step / bundle / bucket | ステップ / バンドル / バケット |
| fan out / gather | ファンアウト / 集約 |
| bump the version | バージョンを上げる |
| model tier | 段; check whether this reads naturally for hardware and model classes |
| 7B prompt | 7B 向けの指示 |
| reference script | 参照用のスクリプト |
| answer key | 解答例 / 正解; check whether the distinction is intentional |
| dry run | ドライラン / 試し実行; distinguish an exercise simulation from a local test run |
| fallback | 代替手段 / 代わりの方法 |
| source (R4 platform source) | 接続先 |
| workspace | ワークスペース / 作業フォルダ |
| rehearsal / ledger / image pin | リハーサル / 台帳 / ピン |

## Report each finding

Send one row per finding in a reply email or spreadsheet. Short findings are welcome; a suggested replacement is the most useful part.

| Where | Current text | Suggested text | Kind | Must fix? |
| --- | --- | --- | --- | --- |
| `ja/01-part1-labs.md`, 「小さなモデルでは結果を出すための指示を使う」 (or slide 33 notes) | Quote the Japanese | Your wording | term / register / phrasing / mismatch with EN / typo | yes / nice to have |

For a term choice that applies everywhere, one row is enough—for example, “allow rule → 許可ルール everywhere.”

## Start with higher-risk passages

If time is short, review these sections first. They contain dense instructions, many technical terms, or safety-critical distinctions.

1. **`ja/01-part1-labs.md` — 「コンソールの早見表」。** Attendees use this throughout the session; every cell should be readable at a glance.
2. **`ja/01-part1-labs.md` — 「小さなモデルでは結果を出すための指示を使う」。** Check the explanation of model limits and why the tutorial supplies smaller-model prompts.
3. **`ja/00-prework.md` — 「5. 演習用パッケージをインストールして最終チェックを実行する」。** Check the self-check table, context window, and budget wording.
4. **`ja/02-part2-labs.md` — 「バンドルの決まりを確認する」。** Check the definitions of steps, `workflow.json`, versions, names, buckets, keys, and fan-out.
5. **`ja/04-background-model-agent-harness.md` — 「8. エージェントループがモデル呼び出しとツールを調整する」。** Check the table cells that mix code names with explanations.
6. **`ja/04-background-model-agent-harness.md` — 「11. 安全装置：許可ゲートと選択式のサンドボックス」。** Check the permission ladder, rule modes, taint fences, and sandbox boundary.
7. **`ja/04-background-model-agent-harness.md` — 「12. スキルと MCP は必要なときに知識とツールを読み込む」。** Check keyword activation and tool-loading behavior.
8. **`ja/03-facilitator-guide.md` — 「セッション前」と「セッション中」。** Check the staff checklists, rehearsal requirements, and run of show.
9. **`ja/03-facilitator-guide.md` — 「期待される答えを確認する」。** Check every number against the same section in the English guide.
10. **`ja/03-facilitator-guide.md` — 「コンソールのリファレンスを使う」と「安全上の注意とプラットフォームの制約に対処する」。** Check command mappings, approval-card terminology, and failure instructions.
