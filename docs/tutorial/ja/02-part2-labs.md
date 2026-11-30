# 第 2 部の演習：地震モデル探索ワークフローを作る（約 3 時間）

2026-10-29、2026-11-23 改訂 · R4 + UMRS チュートリアル · 日本語
([English](../en/02-part2-labs.md)) · `slides/tutorial-r4-umrs.ja.pptx` の第 2 部
（スライド 44〜51）

第 1 部では 1 回の計算が 1 秒を大きく下回る速さになりました。このモデル探索では 163 回
（候補 81 個 × 2 と ak135）を計算します。探索を UMRS ワークフローにまとめて
手元で実行し、残差レポートを読み、拡張とデバッグを行います。

2 つの探索ステップが別々のモデル群を採点します。採点は、観測との残差でモデルの
合い具合を評価することです。**rank** ステップが結果を集約します。
`docs/tutorial/workflows/seismic-wf/` をもとに、リポジトリのフォルダに
`my-seismic-wf/` を作ります。

## コンソールと入力データを準備する

Lab 2.1 の前に準備してください。

- リポジトリのフォルダで `r4` を開きます（[第 1 部の早見表](01-part1-labs.md#コンソールの早見表)）。
  `!` コマンドはワークスペースで実行し、長い出力には `/term` を使います。
- 実際の ISC 読み取り値（リポジトリには未収録）
  `docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03/`、または合成データ
  `docs/tutorial/tasks/eikonal/data/synthetic-kii/` を使います。どちらにも
  `event.json` と `p_picks.csv` があります。実データの出典は
  International Seismological Centre (2026), On-line Bulletin,
  https://doi.org/10.31905/D808B830 と明記し、合成データの結果にはその旨を
  書いてください。

第 1 部を飛ばした場合や新しく clone した場合は、実データを一度取得します。

```text
!.venv/bin/python docs/tutorial/tasks/eikonal/fetch_isc_picks.py --event 621611300 --out docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03
```

または、以下のコマンドで `kii-channel-2021-12-03` を `synthetic-kii` に
置き換えてください。

## バンドルの決まりを確認する

ワークフローは、複数のステップを依存関係どおりに実行する処理の定義です。

- **ステップ**：`setup(config)`、`run(ctx) -> StepResult`、`teardown()`
  を持つ Python クラスで、
  `from umrs.pipeline_sdk import Step, StepContext, StepResult`
  でインポートします。
- **`workflow.json`**：`name`、`version`、`source`、`steps` を持つ
  マニフェストです。すべてのステップに `name`、`description`、
  `entrypoint`（`"module:Class"`）、`config`、`depends_on` が必要で、
  アップロード時には `description` と `depends_on` が必須です。
- **バケット**：ディスク上のオブジェクトストレージ（ファイルを名前で出し入れする
  保存場所）です。`bucket` で指定した場所から入力を読み、
  `<bucket>-output` に出力を書きます。
- **キー**：バケット内のオブジェクト名です。ステップは
  `StepResult(output_keys=[…])` で `search_low.json` などのキーを返し、
  依存する次のステップは `ctx.input_keys` から
  `ctx.download_parent_bytes(key)` で読みます。`workflow.json` に
  `inputs` や `outputs` の欄はありません。
- **分岐と集約**：互いに依存しないステップは同時に実行できます。
  `depends_on` に複数の親を書いたステップは、親すべての出力キーを受け取ります。
- **`routing_hints`**：クラスタ上の実行先を指定する `gpu`、`image`、
  `prefer` などを第 3 部で扱います。

### アップロードごとに名前とバージョンを管理する

ワークフローはフォルダ名ではなく `workflow.json` の `name` で登録されます。
`seismic-wf/` は `seismic-model-search`、`my-seismic-wf/` は `my-seismic`
という名前なので、その名前で実行します。（2026-11-23 より前のクライアントは
フォルダ名で登録していました。）

バージョンはセマンティックバージョン（`MAJOR.MINOR.PATCH`）で、`1.0` ではなく
`1.0.0` と書きます。アップロードは不変の `NAME@VERSION` として保存されます。
既存のバージョンのまま変更したファイルをアップロードすると、
``version 1.0.0 already exists with different content; bump `version` in workflow.json``
（`workflows.version_exists`）で拒否されます。再アップロード前に、ステップを
足したらマイナー（`1.0.0` → `1.1.0`）、修正ならパッチ（`1.1.0` → `1.1.1`）を
上げてください。

`/workflow run NAME` は最新版、`/workflow run NAME@1.0.0` はそのバージョンを
実行します。一覧は `/workflow versions NAME` または
`!r4 workflow versions NAME` で確認できます。

### ノート PC 上の制約内で作業する

単体版の dev プロファイルでは、すべてのステップが umrs コンテナ内の UMRS
サーバと同じプロセスで実行され、`requirements` はインストールされません。
`print` などの出力は UMRS のログに出ます。使えるのは標準ライブラリ、NumPy、
umrs SDK だけで、Numba と matplotlib はありません。そのため、バンドルには
NumPy ソルバ（`eikonal.py`、対角の平面ごとに更新する版）が含まれ、
`seismic_core.py` は `csv`、`json`、`math`、`datetime` と NumPy だけを使います。

## Lab 2.1：1 ステップのワークフローを作って確認する（30 分、スライド 47）

目標と前提：準備したコンソールとデータを使い、`my-seismic` のバージョン
`1.0.0` を作り、アップロード前に 1 つの探索を手元で検査します。

1. 完成版のバンドルをコピーします。

   ```text
   !cp -r docs/tutorial/workflows/seismic-wf my-seismic-wf
   ```

2. エージェントに、ステップを 1 つに減らすよう依頼します。

   > ファイル my-seismic-wf/workflow.json を編集して、search_low のステップだけを残し、
   > ワークフローの名前を my-seismic に変えて。version は 1.0.0 のままにすること。
   > steps.py は変更しないこと。

3. 自分の `my-seismic-wf/workflow.json` が次の内容になることを確認します。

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

   4 つの値のリストから、3 × 3 × 3 × 3 = 81 個の 3 層モデル（上部地殻、
   深さ 18 km からの下部地殻、モホ面の深さ、マントル）ができます。比較用の
   ak135 を加えると、採点結果は 82 個です。

4. `entrypoint` が指すステップを `my-seismic-wf/steps.py` で読みます。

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

   `_inputs()` はバケットから 2 つの入力を読みます。UMRS と `run_local.py`
   が `config["step_name"]` を設定するので、同じクラスを複数のステップで
   使えます。`debug_delay_seconds` は失敗クリニック専用です。

5. アップロード前にドライランします（サーバ側にはありません）。約 30 秒、
   ノート PC では 1 分を超えることもあるため、`/term` を開いてペインを
   クリックし、リポジトリのフォルダで実行します。

   ```bash
   .venv/bin/python my-seismic-wf/run_local.py --data docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03 --workflow my-seismic-wf/workflow.json
   ```

   合成データの場合は、代わりに
   `--data docs/tutorial/tasks/eikonal/data/synthetic-kii` を指定します。

6. チャット欄をクリックし、バンドルを lint します。

   ```text
   !r4 workflow lint my-seismic-wf
   ```

期待する結果：

- 手元のフォルダがバケットとして使われ、リポジトリの
  `local-run/local-output/search_low.json` に、モデルの各層、`rms_s`
  （残差の RMS＝二乗平均平方根、秒）、`mean_s`（平均残差、秒）を含む
  82 個の採点結果ができます。
- ドライランはバンドルを変更せず、`__pycache__` も作りません。アップロード
  されるのはソースだけです。`local-run/` は git の除外対象です。
  `my-seismic-wf/` は未追跡の通常の作業コピーで、除外設定はありません。誤って
  ステージしないよう注意してください。
- `name_differs_from_folder` の警告は、実行名が `my-seismic-wf` ではなく
  `my-seismic` であるという意味です。

lint は形式とバージョンの書式だけを検査し、サーバに同じバージョンがあるかは
調べません。この限界を Lab 2.5 で確かめます。

## Lab 2.2：データをアップロードし、実行して結果を読む（20 分、スライド 48）

目標：残りを組み立てる前に、完成版を自分のバケットで実行し、残差レポートを
ダウンロードします。

前提：Lab 2.1 のコピーと入力データが必要です。

1. バケットを作ります。コンソールにはバケットのコマンドがなく、
   `/files upload` にもバケットの指定がないので、`!` を使います。

   ```text
   !r4 bucket create default seismic
   !r4 bucket list
   ```

   `<you>.default.seismic` と `<you>.default.seismic-output` ができます。
   表示された入力バケットの正式名を、以下の `<you>.default.seismic` に使ってください。

2. 2 つの入力をアップロードします。

   ```text
   !r4 files upload docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03/event.json --bucket <you>.default.seismic
   !r4 files upload docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03/p_picks.csv --bucket <you>.default.seismic
   ```

3. 完成版の 3 ステップのバンドルをアップロードして実行します。

   ```text
   /workflow upload docs/tutorial/workflows/seismic-wf
   /workflow run seismic-model-search --param bucket=<you>.default.seismic
   ```

   `seismic-model-search@1.0.0` として保存されます。同じファイルの再アップロードや
   同じバージョンの再実行は問題ありませんが、変更には新しいバージョンが必要です。

4. 1 分以上かかる実行を監視します。

   - `/work`（または引数なしの `/workflow`）を開き、**Alt+W** でグラフを
     表示します。`t` はワークフロー行の実行、ジョブ行のトレース、**Shift+T** は
     実行行のトレースです。
   - コンソールの `--wait` は 20 秒が上限なので、完了は Work ペインで見るか、
     `/term` を開いてペインをクリックし、`r4 workflow watch <execution-id>`
     を実行します。グラフでは `search_low` と `search_high` が `rank` の上に
     横並びになり、ステップの状態が更新されます。

5. 実行後に結果を確認し、レポートをダウンロードします。

   ```text
   /workflow status <execution-id>
   /workflow results <execution-id>
   !r4 files download report.md --bucket <you>.default.seismic-output -o report.md
   ```

6. `report.md` をエージェントと一緒に読みます。バンドルは
   `/workflow show seismic-model-search`、登録済みワークフローは
   `/workflow list` で確認できます。自分の実行は `/work` にあります。

期待する結果：3 ステップの実行が完了し、読める状態の `report.md` が手元にあります。

### 自分の 1 ステップ版を実行する

`/workflow upload my-seismic-wf`、続いて
`/workflow run my-seismic --param bucket=…` を実行します。`my-seismic@1.0.0`
として保存され、出力バケットに `search_low.json` が残ります。

### コンソールを使わない方法

コンソールの外では、
`r4 workflow run docs/tutorial/workflows/seismic-wf -p bucket=<b> --wait`、
`r4 workflow results <id>`、`r4 files download …` を使います。

ここで 10 分休憩します（開始から 70〜80 分の時間帯）。失敗（赤）の実行は
画面をそのままにして、休憩後にスタッフが直せるようにしてください。

## Lab 2.3：2 つの探索に分岐して結果を集約する（40 分、スライド 49）

目標と前提：Lab 2.1〜2.2 のコピーと入力バケットを使い、2 つ目の探索と rank
ステップを戻し、162 個の候補モデルと ak135 を比較します。

1. エージェントに、分岐と集約を戻すよう依頼します。

   > ファイル my-seismic-wf/workflow.json を編集して、search_high と rank のステップを
   > docs/tutorial/workflows/seismic-wf/workflow.json とまったく同じ形で戻し、
   > version を 1.1.0 に上げて。そのうえで、RankStep の ctx.input_keys に何が入るかを説明して。

2. 戻した 2 つの項目が完成版と一致することを確認します。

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

   `search_high` は `search_low` と同じクラスを、違う値で使います。

3. `steps.py` にすでにある集約ステップを読みます。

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

   独立した 2 つの探索は同時に実行できます。`rank` は両方の終了を待ち、両方の親の
   キーを `ctx.input_keys` に
   `["search_low.json", "search_high.json"]` として受け取ります。

4. `"version"` が `"1.1.0"` であることを確認します。そうでなければ、
   `my-seismic@1.0.0` の 1 ステップ版があるため `version_exists` で
   拒否されます。`/term` でドライランします（約 1 分）。

   ```bash
   .venv/bin/python my-seismic-wf/run_local.py --data docs/tutorial/tasks/eikonal/data/kii-channel-2021-12-03 --workflow my-seismic-wf/workflow.json
   ```

5. チャット欄で lint、アップロード、バージョンの一覧表示を行います。

   ```text
   !r4 workflow lint my-seismic-wf
   /workflow upload my-seismic-wf
   /workflow versions my-seismic
   ```

6. ワークフローを実行し、完了後に結果を確認してレポートをダウンロードします。

   ```text
   /workflow run my-seismic --param bucket=<you>.default.seismic
   /workflow results <execution-id>
   !r4 files download report.md --bucket <you>.default.seismic-output -o report.md
   ```

期待する結果：

- `versions` に `1.0.0` と `1.1.0` が並びます。`/workflow run my-seismic`
  は最新版、`/workflow run my-seismic@1.0.0 --param bucket=…` は 1 ステップ版を
  選びます。
- 合成データ（4 km 格子、163 回、手元の PC で NumPy により 54 秒）：ak135 の
  RMS **1.48 秒**（平均残差 −1.30 秒）、最良モデルの RMS **0.21 秒**
  （平均残差 −0.01 秒）です。
- 実データでは、2 km 格子の[解答例](../data/README.md)（ak135 1.32 秒、
  162 モデル中の最良 0.44 秒、KRSO-1D v2 0.46 秒）と比べます。4 km 格子は
  粗いので、値はいくらか異なります。

ランキング上位では、モホ面 **26 km と 28 km が同点**です。4 km 格子では
2 km 違う深さを区別できないためで、レポートにも記されています。モホ面の深さと
速度はトレードオフ（一方を他方で補える関係）なので、複数のモデルがほぼ同じ
合い方になります。これはバグではなく、科学的な結果です。

## Lab 2.4：エージェントとワークフローを拡張・デバッグする（30 分、スライド 50）

目標：既存のスクリプトを 4 つ目のステップに変え、デバッグを練習します。

前提：バージョン `1.1.0` の 3 ステップの `my-seismic-wf/` バンドルが必要です。

1. エージェントに、プロット用コードを再利用するよう依頼します。

   > docs/tutorial/workflows/legacy/plot_travel_times.py を、my-seismic-wf の
   > 'rank' の後に動く 4 つ目のステップ 'plot' にして。ステップでは matplotlib は
   > 使えないので、標準ライブラリだけで（NumPy は可）travel_times.svg を書き出す
   > こと。ctx.upload_bytes("travel_times.svg", …) でアップロードし、
   > StepResult.output_keys に "travel_times.svg" を宣言すること。ファイルの作成と
   > 編集は file_write と file_edit で行うこと。workflow.json の version は 1.2.0 に
   > 上げて。終える前に run_local.py で試しに実行し、r4 workflow lint も
   > shell_exec で実行して。

   自分のスクリプトを使ってもかまいません。どちらもアップロード前に
   バージョンを上げてください。

2. 自分で作ったステップと比べ、次を確認します。

   - matplotlib ではなく、標準ライブラリと NumPy だけを使っていますか。
   - 元のスクリプトの固定された `DATA` パスではなく、入力バケットから
     読み取り値を読んでいますか。
   - `depends_on: ["rank"]` を加え、`ctx.upload_bytes("travel_times.svg", …)` を
     呼び、`StepResult.output_keys` に `"travel_times.svg"` を宣言していますか。
   - バージョンを `1.2.0` に上げていますか。
   - ドライランと `r4 workflow lint` を通していますか。

3. ローカルのドライランで、宣言した成果物ができたことを確認します。

   ```text
   !test -f local-run/local-output/travel_times.svg
   ```

   ドライランが失敗した場合は、ローカルのトレースバックを読み、`file_edit` で修正
   するようエージェントに依頼し、ドライランと lint を再実行します。ローカルでの
   失敗にはサーバの実行 ID がないため、読むべき `/workflow results <id>` はなく、
   修正が必要なアップロード済みバージョンもありません。

4. ドライランと lint に合格したら、バージョン `1.2.0` をアップロードして実行します。

   ```text
   /workflow upload my-seismic-wf
   /workflow run my-seismic@1.2.0 --param bucket=<you>.default.seismic
   ```

   `/workflow run` は、ワークフローの完了前に実行 ID を返します。Work ペイン
   （`/work`、**Alt+W**）で最終状態になるまで待つか、`/term` を開いて
   `r4 workflow watch <id>` を実行します。成功したら結果を確認し、
   `travel_times.svg` が一覧にあることを確かめます。

   ```text
   /workflow results <id>
   !r4 files download travel_times.svg --bucket <you>.default.seismic-output -o travel_times.svg
   ```

5. **サーバでの実行**が失敗した場合は、ダウンロードを行わず、その実際の実行 ID を
   エージェントに伝えます。

   > サーバでの実行が失敗した。`/workflow results <id>` を読んで原因を見つけ、
   > file_edit で修正し、ローカルのドライランと lint を再実行して。workflow.json の
   > パッチバージョンを上げて（1.2.0 → 1.2.1）、アップロードして再実行して。

期待する結果：ワークフロー結果に、ダウンロード可能な `travel_times.svg` が
含まれる、検査済みの 4 つ目のステップができます。失敗は、既存のアップロードを
上書きせず、新しいパッチバージョンで直します。

### 任意：共有スキルをインストールする

講師がスキル集を案内した場合は、その GitHub パスを使います。

```text
!r4 skill github install <owner>/<repo>/skills/<name>
```

完全な URL には対応していません。インストール済みのスキルは `/skills` に出ます。

## Lab 2.5：壊れたワークフローを診断して修復する（20 分、スライド 51）

目標：実行結果とログを使ってマニフェストの誤りを見つけて直し、新しいパッチ
バージョンで再実行します。

前提：各ペアに壊れたバンドルを 1 つ受け取ります。これらは
`docs/tutorial/workflows/make_fault_set.py` で
`docs/tutorial/workflows/faults/` に生成したものです。各 `seismic-wf` のコピーには
`workflow.json` の誤りが 1 つあり、名前は `seismic-<fault>`、バージョンは
`1.0.0` です。

ワークフローは**一度に 1 つだけ**実行してください。ノート PC ではすべての
ステップが同じ umrs コンテナの中で動くので、同時に実行すると互いに大きく
遅くなります。

1. 割り当てられたバンドルをアップロードし、ワークフロー名
   `seismic-<フォルダ名>` で実行します。この例では `f1-bad-entrypoint` を使います。

   ```text
   /workflow upload docs/tutorial/workflows/faults/f1-bad-entrypoint
   /workflow run seismic-f1-bad-entrypoint --param bucket=<you>.default.seismic
   ```

2. エラーを読み、必要な画面で実行を確認します。

   - ステップごとの状態とエラー：`/workflow results <id>` と
     `/workflow status <id>`。
   - ジョブの試行（再試行を含む各回の実行）の履歴：`/job <id>`。
   - アクティビティとイベント：`/logs`（アクティビティペイン）または **F9**。
   - UMRS のプロセス内で動いたステップの出力：`/term` を開いて
     `./r4-local logs umrs`。
   - 実行を最後まで見届ける：Work ペイン（`/work`、**Alt+W**）、または `/term` で
     `r4 workflow watch <id>`。

3. `workflow.json` を直し、`1.0.0` を `1.0.1` に上げ、自分で、または
   エージェントと再アップロードして再実行します。`1.0.0` を再利用すると
   `version_exists` で拒否されます。

期待する結果：修復した `1.0.1` のバンドルが正常に実行できます。

### バージョン、タイムアウト、lint の意外な結果を切り分ける

- 前述のバージョンエラー（`workflows.version_exists`）で拒否された場合は、
  バージョンを上げて（`1.0.0` → `1.0.1`）アップロードし直してください。
  保存済みのバージョンは `/workflow versions <name>` で一覧できます。
- 送信前にアップロードが
  ``workflow.json does not meet the upload contract — version: must be a semantic version MAJOR.MINOR.PATCH (ADR-113), got '1.0'``
  で拒否された場合は、数字を 3 つ書きます。`1.0` ではなく `1.0.1` です。
  `r4 workflow lint` も同じ問題を `invalid_version` として指摘します。
- f3 がタイムアウトしても「実行中」のままなら、`search_high` の終了を
  待ちます。その時点で失敗と記録されるので、後で `/workflow results <id>` を
  確認してください。
- lint を通過しても実行できるとは限りません。壊れた 4 つはすべて通過し、
  フォルダ `fN-…` とワークフロー `seismic-fN-…` の名前が違うという
  `name_differs_from_folder` の警告だけが出ます。

## 自宅で解析を発展させる（スライド 53）

1. ISC Bulletin から別の地震を選びます。エージェントにダウンロードを頼むか、
   `!.venv/bin/python docs/tutorial/tasks/eikonal/fetch_isc_picks.py --event <id> --out docs/tutorial/tasks/eikonal/data/<name>`
   を実行してください。`<id>` は ISC のイベント ID、`<name>` は保存する
   フォルダ名です。
2. 自分のワークフローで実行し、結果と ISC の出典を一緒に記録します。
3. 任意で、モデルを固定し、速度モデルの代わりに震源と発震時刻を探索して
   リロケーションします。解答例では両方を ISC の解に固定していますが、実際の
   研究ではそうしません。
4. Lab 2.4 で未完成の `plot` ステップを仕上げます。
