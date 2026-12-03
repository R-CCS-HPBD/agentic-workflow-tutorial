# チュートリアル前にノート PC を準備する

2026-12-02 · R4 + UMRS チュートリアル · 日本語 ([English](../en/00-prework.md))

**イベント当日までに**、手順 1〜5 を必ず完了してください。minimal 構成の
R4 + UMRS、Lab 1.4 で使う多言語埋め込み、コンソール、演習用パッケージを
使える状態にします。所要時間は **30〜60 分**で、その大半はダウンロードです。
当日の確認は 5 分です。問題が起きた場合は、
[セットアップで問題が起きたとき](#セットアップで問題が起きたとき)を確認し、
当日を待たずに運営へ連絡してください。

## 1. 動作環境を確認する

| 項目 | 対応（テスト済み） | 可能な範囲で対応（未テスト） | 非対応 |
|---|---|---|---|
| OS | Linux x86_64 | macOS（Apple シリコンまたは Intel）、Windows 11 + WSL2 | WSL2 のない Windows |
| メモリ（RAM） | 16 GB 以上 | — | 16 GB 未満 |
| ディスク | full は 15 GB、minimal は 10 GB。これに、下記のチャットモデル、多言語埋め込み **1.13 GB**、演習用 **5 GB** を加えた容量。イメージを手元でビルドする場合は、代わりに 30 GB＋各モデル | — | この容量未満 |
| GPU | 不要 | NVIDIA GPU があるとモデルが速くなる | — |

macOS は、新規セットアップの Mac でコマンド 1 つによる起動を実機確認するまでは
「可能な範囲で対応」です。動作する見込みですので、試した結果をお知らせください。

ほかに、次のものが必要です。

- `git`、`python3`、`curl`、`nc`、`openssl`、`uv`
- 空いているポート 8080 と 5555〜5563
- 次の**どちらか一方**のエンジン：Docker + Compose v2、または Podman 4.7
  以上（`podman compose`）で、プロバイダに Docker Compose v2 を使うもの
- そのプロバイダ：macOS では `brew install podman docker-compose`、
  Linux では `docker-compose-plugin` パッケージまたは Compose v2 バイナリ

Python 版の `podman-compose` には対応していません。

### 必要なホストツールをインストールする

まず、すでにインストールされているものを確認します。

```bash
git --version
python3 --version
curl --version
nc -h
openssl version
uv --version
```

見つからないコマンドがある場合は、お使いの OS に合う手順を実行します。

**Debian または Ubuntu Linux、および Windows 11 WSL2 の Ubuntu：**

```bash
sudo apt-get update
sudo apt-get install -y git python3 curl netcat-openbsd openssl
```

`netcat-openbsd` が `nc` コマンドを提供します。Windows では、PowerShell ではなく
必ず Ubuntu 内で実行してください。

**Fedora、Rocky Linux、AlmaLinux：**

```bash
sudo dnf install -y git python3 curl nmap-ncat openssl
```

`nmap-ncat` が `nc` コマンドを提供します。

**macOS：** Apple の Command Line Tools を入れ、Git と Python は Homebrew で
インストールします。`curl`、`nc`、LibreSSL の `openssl` は macOS に最初から含まれ
ています。

```bash
xcode-select --install
eval "$(brew shellenv)"
brew install git python
hash -r
```

macOS、Linux、WSL2 の Ubuntu では、Astral 公式のスタンドアロンインストーラで
**uv** もインストールします。

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

インストールが完了したら新しいターミナルを開き、`uv --version` を実行します。
`uv` が見つからない場合は、インストーラが表示した PATH の手順を確認してください。
その後、上の 6 つの確認コマンドをもう一度実行し、手順 1A のコンテナエンジンの
セットアップに進みます。

### モデルのダウンロード量を確認する

スタックはメモリ容量に合わせて無料のモデルを選びます。上記のディスク容量に、
該当するモデルのサイズを加えてください。

| お使いのマシン | モデル | ダウンロード |
|---|---|---|
| RAM 16 GB 以上 48 GB 未満で、GPU メモリ 12 GB 以上の GPU がない（Ollama アプリのない Apple シリコンも含む） | `qwen2.5:7b` | 4.7 GB |
| RAM 48 GB 未満で、GPU メモリ 12 GB 以上の NVIDIA GPU、または RAM 24 GB 以上 48 GB 未満の Apple シリコンで **[Ollama アプリ](https://ollama.com/download) をインストール済み** | `qwen2.5:14b` | 9.0 GB |
| RAM 48 GB 以上 | `qwen3:30b` | 18.6 GB |
| 運営が指定した場合だけ（[コマンド](#指定があった場合に最小モデルを使う)） | `llama3.2:3b` | 2.0 GB |

ネットワークが遅い場合は、手順 3 で使う Docker または Podman のコマンドに
`--model qwen2.5:7b` を
追加してください。ノート PC の CPU（中央処理装置）でも動作しますが、回答には
数十秒かかる場合があります。

**コンテナ VM のメモリ割り当ては、ノート PC 全体の RAM とは別です。** チュートリアルの
軽量構成（`STANDALONE_MINIMAL=1` と macOS 上のネイティブ Ollama
（`STANDALONE_MODEL_HOST=native`）の組み合わせ）では、Docker Desktop または
Podman の VM を **8 GB** にします。full イメージ（`STANDALONE_MINIMAL=0`）や
Ollama も VM 内で動かす構成では **16 GB** にしてください。大きいモデルには、
上表のモデル用メモリも別途必要です。この VM の既定値を下げても、ノート PC
全体の RAM 16 GB 要件や、Linux／WSL2 の共有メモリの確認は変わりません。

## 1A. コンテナエンジンをインストールして確認する

**最も簡単な方法：** apt／dnf／pacman の Linux、または Homebrew のある macOS では、
`./r4-local up` に任せられます。エンジンの確認の前に、不足しているホストツール、
Docker／Podman＋Compose v2、uv、macOS のネイティブ Ollama をまとめて提示します。
対話での承諾（または `--yes`）により、その取得と起動を許可します。パッケージ
マネージャが sudo の認証を求める場合があります。**承諾しない限り何もダウンロード
せず**、ベンダー提供のリポジトリやシェルの開始ファイルも追加・変更しません。
既存のエンジンはそのまま使い、`STANDALONE_MODEL_HOST=container` を明示した場合は
ネイティブ Ollama をインストールしません。拒否した場合や未対応の OS／パッケージ
マネージャでは、ホストを変更しないまま停止するため、以下の手動手順を使います。

1. インストール済みのエンジンがあれば、該当する確認コマンドを実行します。

   ```bash
   # Docker
   docker compose version && docker info

   # Podman
   podman compose version && podman info
   ```

2. どちらかで確認できた場合は、手順 2 に進みます。できない場合は、`up` の計画を
   承諾するか、OS に合う以下の手順でエンジンを **1 つ**手動でインストールします。

### Linux：ルートレス Podman をインストールする

Docker Desktop は不要です。Debian または Ubuntu では、次を実行します。

```bash
sudo apt-get update
sudo apt-get install -y podman docker-compose-v2 uidmap dbus-user-session
sudo loginctl enable-linger "$USER"
systemctl --user enable --now podman.socket
```

Fedora、Rocky Linux、AlmaLinux では、次を実行します。

```bash
sudo dnf install -y podman docker-compose
sudo loginctl enable-linger "$USER"
systemctl --user enable --now podman.socket
```

次に、Compose とルートレスサービスを確認します。

```bash
podman --version
podman compose version
podman info
```

すでに Docker が動いている場合はそのまま使い、手順 3 で Docker のコマンドを
選んでください。

### macOS：Homebrew で Podman をインストールする

1. Podman と Compose v2 をインストールします。

   ```bash
   eval "$(brew shellenv)"
   brew install podman docker-compose
   hash -r
   ```

2. **下の 8 GB 割り当てが既定なのは、minimal サービスとネイティブ
   [Ollama アプリ](https://ollama.com/download) を使う構成だけです。**
   RAM 16 GB の Mac では、このネイティブアプリを使ってください。full イメージや
   チャットモデルもコンテナで動かす場合は、Mac の全メモリと空き容量に応じて
   16 GB とし、`--memory 8192` を `--memory 16384` に変更します。
   machine がすでにある場合は、`podman machine init` を省略します。

   ```bash
   podman machine init --memory 8192 --disk-size 30
   podman machine start
   ```

3. エンジンを確認します。

   ```bash
   podman compose version
   podman info
   ```

   ここでは、`podman compose` が Homebrew の Compose v2 プラグインを使います。

4. 8 GB の軽量 VM を使うには、ネイティブ Ollama アプリをインストールして開き、
   手順 3 の `up` に `STANDALONE_MODEL_HOST=native` を追加します。アプリは VM の
   外で Mac のメモリと Metal を使うため、VM 内の CPU 実行よりも高速です。

   ```bash
   brew install --cask ollama
   open -a Ollama
   ```

5. 既存環境のボリュームを削除せずに VM のメモリを変更するには、スタックを停止し、
   実際に使う構成に合わせて次を実行します。

   ```bash
   ./r4-local down
   podman machine stop
   podman machine set --memory 16384  # 8192 は minimal＋ネイティブ Ollama の場合だけ
   podman machine start
   ```

   Docker Desktop では、**Settings → Resources → Memory** で同じように変更します。
   minimal＋ネイティブ Ollama だけを 8 GB とし、full／コンテナ内 Ollama は 16 GB にします。

### Windows 11：WSL2 とコンテナエンジンを用意する

Windows ネイティブには対応していません。Ubuntu の Windows Subsystem for
Linux 2（WSL2）を使い、R4 のコマンドはすべて Ubuntu 内で実行します。
次のどちらかを選んでください。

#### 方法 A：Docker Desktop の WSL 連携を使う

1. Docker Desktop for Windows をインストールし、Ubuntu に対して WSL 連携を
   有効にします。
2. Ubuntu で Docker を確認します。

   ```bash
   docker compose version
   docker info
   ```

3. 手順 3 で Docker のコマンドを使います。

#### 方法 B：Ubuntu 内でルートレス Podman を使う

1. 必要に応じて、Windows PowerShell から Ubuntu をインストールします。

   ```powershell
   wsl --install -d Ubuntu
   ```

2. Ubuntu で Podman をインストールし、systemd を有効にします。

   ```bash
   sudo apt-get update
   sudo apt-get install -y podman docker-compose-v2 uidmap dbus-user-session
   printf '[boot]\nsystemd=true\n' | sudo tee /etc/wsl.conf
   ```

3. WSL で開いている作業を保存します。次のコマンドはセッションを閉じますが、
   ファイルとボリュームは残ります。Windows PowerShell で WSL を再起動します。

   ```powershell
   wsl --shutdown
   ```

4. Ubuntu を開き直し、ルートレスサービスを有効にします。

   ```bash
   sudo loginctl enable-linger "$USER"
   systemctl --user enable --now podman.socket
   ```

5. Podman を確認します。

   ```bash
   podman --version
   podman compose version
   podman info
   ```

## 2. R4 とチュートリアル資料を入手する

ガイド用リポジトリと R4 実行環境のチェックアウトは別物です。ガイドからは
スタックを起動できません。R4 を取得すると、実行環境と `docs/tutorial/` の
演習資料がそろいます。

1. サブモジュールごと取得します。

   ```bash
   git clone --recurse-submodules https://github.com/R-CCS-HPBD/r4.git
   ```

2. チェックアウトに移動します。

   ```bash
   cd r4
   ```

3. `--recurse-submodules` を付けなかった場合は、UMRS を初期化します。

   ```bash
   git submodule update --init umrs
   ```

以後のコマンドは、ガイド用リポジトリではなく、この `r4` ディレクトリで実行して
ください。

## 3. 多言語対応のローカルスタックを起動する

1. [Bun](https://bun.sh) 1.3.14 以降をインストールします。チュートリアルでは
   R4 の TUI（ターミナル内で動く操作画面）を使います。`up` がコンソールの
   依存パッケージをインストールするのは、Bun がすでに使える場合だけです。

   ```bash
   curl -fsSL https://bun.sh/install | bash
   ```

2. 新しいターミナルを開き、Bun を確認します。

   ```bash
   bun --version
   ```

3. R4 のチェックアウトで、確認済みのエンジンに合う完全なコマンドを
   **1 つだけ**実行します。

   **Docker：**

   ```bash
   STANDALONE_ENGINE=docker STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up
   ```

   **Podman：**

   ```bash
   STANDALONE_ENGINE=podman STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up
   ```

3 つの選択は `up` の行に指定するため、別途 `export` は不要です。再起動でも
同じ完全なコマンドを使い、minimal パッケージと多言語埋め込みを維持してください。
指定内容は、後から[起動時の指定内容を確認する](#起動時の指定内容を確認する)で
参照できます。

起動コマンドは、メモリ、ディスク、ポート、ツールを確認してモデルを
ダウンロードし、ローカルの UMRS（データベース、オブジェクトストレージ、
モデルサーバ）をコンテナで起動します。続けて、`r4` クライアントを `.venv/` に入れ、
接続先 `standalone` を登録し、チャット、文書のアップロード、検索を 1 回ずつ
確認します。クライアントには [`uv`](https://docs.astral.sh/uv/) が必要で、
ない場合はインストール方法が表示されます。すべての質問に既定値で答える場合は、
`--yes` を追加してください。

Bun をインストールできない場合は、
[セットアップで問題が起きたとき](#セットアップで問題が起きたとき)を参照してください。

## 4. スタックを確認してコンソールを開く

1. R4 のチェックアウトで、サービスを確認します。

   ```bash
   ./r4-local status
   ```

2. `up` が成功した場合に限り、診断を実行します。

   ```bash
   ./r4-local doctor
   ```

   ✓ / ✗ の行を確認してください。最後の `ollama parallel slots` のヒント
   （`OLLAMA_NUM_PARALLEL` と `env/local.env` の設定例）と `plane conformance`
   の警告（`R4_RUN_E2E=1 pytest …`）は開発者向けの表示で、チュートリアル上の
   失敗ではありません。対応は不要です。

3. コンソールを開きます。

   ```bash
   source .venv/bin/activate
   r4
   ```

4. コンソールでローカルの接続先を選び、状態を確認します。

   ```text
   /source                 # standalone を選ぶ
   /health                 # ゲートウェイ、エンドポイント、プラットフォームがすべて緑か確認
   /models                 # 起動時にダウンロードしたチャットモデルを確認
   ```

   行頭の `/` はコンソールコマンド、`!` は作業フォルダで実行するシェルコマンドを
   表します。`!` の出力はモデルにも表示されます。

5. *1 文で挨拶して。* と入力します。1 文の回答が返り、`/health` がすべて緑に
   なれば正常です。

## 5. 演習用パッケージをインストールして最終チェックを実行する

エージェントはノート PC 上で Python を実行します。コンソールの `!` はログイン
シェルを起動して別の Python を選ぶことがあるため、クライアントの
`.venv/bin/python` を次のとおり指定してください。

1. コンソールでパッケージをインストールします。

   ```text
   !uv pip install --python .venv/bin/python matplotlib pandas numba
   ```

2. 必須モジュールを確認し、続いて任意の Numba アクセラレータを確認します。

   ```text
   !.venv/bin/python -c "import numpy, matplotlib, pandas, pytest; print('labs ok')"
   !.venv/bin/python -c "import numba; print('numba ok')"
   ```

   最初のコマンドで `labs ok` と表示されれば成功です。`matplotlib` と `pandas` は
   作図に使います。Numba は Lab 1.3 のソルバを高速化する方法の 1 つですが、
   NumPy の方法には不要です。任意の Numba 確認だけが失敗した場合は、そのまま進めて
   運営にお知らせください。

3. `/quit` と入力し、3 秒以内に **Ctrl+Q** を押します。

4. ターミナルで、設定を変更しない最終チェックを実行します。

   ```bash
   ./r4-local check --tutorial
   ```

   表では、スタック、コンソール、Bun、演習用パッケージとファイル、Lab 1.3 の
   アイコナールテスト、国際地震センター（ISC）が公開する Bulletin への接続、
   ディスクの空き、モデルの
   コンテキストを確認できます。`/context` のコンテキストウィンドウは
   32,768 トークン、作業用の予算はそれより小さい 25,395 です。違いは Lab 1.1 で
   説明します。

5. 結果を確認します。

   - `/health` がすべて緑で、チャットで 1 文の回答が返る。
   - 必須モジュールの確認で `labs ok` と表示され、失敗は任意の Numba 確認だけである。
   - 表に `FAIL` の行がない。`WARN` の行は許容されます。

   `FAIL` の行がある場合は、表全体を運営に送ってください。なければ準備完了です。

6. 当日までスタックを停止します。データはノート PC に残ります。

   ```bash
   ./r4-local down
   ```

   再起動するときは、手順 3 の Docker または Podman の完全なコマンドを使います。

7. **チュートリアル前にアンインストールはしないでください。** 停止したスタックと
   データはそのまま残します。運営が破棄してよい検証用インストールを削除するよう
   指示した場合だけ、実際に使ったエンジンごとに、サービスイメージも含めて次を
   実行します。

   ```bash
   STANDALONE_ENGINE=docker ./r4-local uninstall --yes
   STANDALONE_ENGINE=podman ./r4-local uninstall --yes
   ```

   Docker と Podman の両方がインストールされているという理由だけで、両方を実行
   しないでください。各コマンドは、選択したエンジンのコンテナ、プロジェクト、
   ナレッジベクトル、保存ファイル、ダウンロードしたモデル、サービスイメージを
   削除します。チェックアウト、`env/.env.secrets`、`env/local.env`、r4 クライアント
   設定は残ります。キャッシュしたイメージを残してデータだけを削除する場合は、
   代わりに `deploy/standalone/standalone.sh reset --yes` を使います。

## 6. データの保存先と外部通信を確認する

ファイルと結果はローカルの SeaweedFS に、文書ベクトルはローカルの Postgres +
pgvector に保存し、モデルはローカルの Ollama で動かします。外部の AI サービスには
何も送信されません。別の構成を選ぶ場合とその方法は、チュートリアルで説明します。

1 つの演習だけ、意図的にインターネットに接続します。実際の地震で観測された
到達時刻を、公開されている ISC Bulletin からダウンロードします
（International Seismological Centre (2026), On-line Bulletin,
https://doi.org/10.31905/D808B830 ）。外部へ出るのは、その地震データを求める
リクエストだけです。オフラインでは、計算で作った模擬観測データによる合成イベントを
使い、その結果には必ず合成データであると明記します。

## セットアップで問題が起きたとき

- **`no supported container engine found` が表示された場合**：手順 1A で OS 向けの
  設定を済ませ、`up` を再実行してください。`doctor` をインストールの確認に
  使わないでください。`up` の失敗直後には、ゲートウェイ、UMRS、
  検索拡張生成（RAG）のコンテナが起動しなかったことしか分かりません。
  `up` の成功後に実行します。
- **Bun をインストールできない場合**：手順 3 のあと、R4 のチェックアウトで
  `.venv/bin/r4 tui install` を実行してリリース版バイナリを取得します。
  簡易的な行単位のインターフェースは診断用の代替手段です。ペインを使う演習と
  最終のコンソールチェックには、Bun またはこのリリース版バイナリが必要です。
- **チェックで問題が見つかった場合**：当日まで待たずに、
  `./r4-local check --tutorial` の表全体と `/health`（または `r4 doctor`）の
  出力を[サポート窓口 / メールアドレス — 後日案内]に送ってください。

## 必要に応じた設定と更新

### 起動時の指定内容を確認する

- `STANDALONE_MINIMAL=1` は、Markdown の RAG、埋め込み、通常の PDF/PPTX
  テキスト抽出、チャットを残し、Docling のレイアウト抽出と GLiNER の
  事前タグ付けを省きます。指定しない場合の既定は full イメージです。
- `STANDALONE_MULTILINGUAL=1` は、実測 **1.13 GB** の
  `intfloat/multilingual-e5-base` を独立した **me5b** 空間に配置して日本語の
  検索精度を確保し、元の e5 空間とボリュームは残します。指定しない場合の既定の
  埋め込みモデルは e5-base-v2 です。

### 指定があった場合に最小モデルを使う

運営から `llama3.2:3b`（2.0 GB）を使うよう指定された場合だけ、手順 3 の通常
コマンドの代わりに次の Docker コマンドを使います。

```bash
STANDALONE_ENGINE=docker STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up --model llama3.2:3b
```

### クライアントとコンソールを更新する

手順 3 のあとに Bun をインストールした場合や、その後 `git pull` をした場合は、
クライアントとコンソールを更新してください。`up` を再実行しても、既存の
クライアントは更新されません。

```bash
uv sync --all-packages --extra client --inexact && make tui-deps
```

### コンソールを使わずに R4 を確認する

`.venv` を有効にしたターミナルでは、次のコマンドで接続先、状態、チャットを
確認する代替手順を実行できます。

```bash
r4 source use standalone
r4 doctor
r4 chat "…"
```
