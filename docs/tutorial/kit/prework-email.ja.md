# 事前準備のご案内メール（日本語）

2026-11-23 作成。

送信前に `<EVENT_NAME>`、`<EVENT_DATE>`、`<VENUE>`、`<REPO_URL>`、
`<REPLY_BY>`、`<CONTACT>` を埋めてください。Markdown をプレビュー表示し、
区切り線より下のレンダリング結果をリッチテキスト形式のメールに貼り付けます。
送信はイベントの約 2 週間前、遅くとも 1 週間前です
（[送付時期の目安](README.md)）。

---

**件名：** 【<EVENT_NAME>】<EVENT_DATE> までにノート PC の事前準備をお願いします（所要 30〜60 分）

参加者各位

このたびは <EVENT_NAME>（<EVENT_DATE>、<VENUE>）にお申し込みいただき、
誠にありがとうございます。<EVENT_DATE> までに、以下の事前準備をお済ませ
ください。所要時間は 30〜60 分で、その大半はダウンロードの待ち時間です。
安定したネットワーク環境で実施してください。うまくいかない場合は、当日を
待たず、「準備がうまくいかない場合のご連絡」に記載の情報を
<REPLY_BY> までに <CONTACT> へお送りください。

当日は 5 分程度の動作確認しか行いません。準備が済んでいない場合は、演習を
見学していただくことになりますので、必ず事前にお済ませください。

## チュートリアルについて

研究者向けの AI エージェント R4 と、そのモデル・文書検索・ワークフローを
動かす基盤 UMRS を、実際に手を動かしながら体験していただきます。モデルも
文書の保存先もローカルで、すべてお手元のノート PC 上で動作します。外部の
AI サービスには何も送信されません。

題材は地震学です。実際の地震の P 波到達時刻をダウンロードし、エージェントと
一緒に 3 次元の走時計算プログラムを高速化し、手元の資料と照らして結果を
確かめます。第 2 部では、モデル探索を小さなワークフローとしてまとめます。
地震学の予備知識は必要ありません。

## お使いの PC の動作条件

| | 動作確認済み | 動作見込み（未検証。ぜひお試しのうえ結果をお知らせください） | 非対応 |
|---|---|---|---|
| OS | Linux x86_64 | macOS（Apple シリコンまたは Intel）、Windows 11 + WSL2 | WSL2 のない Windows |
| メモリ | RAM 16 GB 以上 | — | 16 GB 未満 |
| ディスク | 空き 15 GB ＋ モデル分（5〜19 GB、下表） | — | それ未満 |
| コンテナ | Docker + Compose v2、または Podman 4.7 以上 + Docker Compose v2 | — | Python 版の `podman-compose` |
| GPU | 不要 | NVIDIA の GPU があるとモデルが速くなります | — |
| ポート | 8080 と 5555〜5563 が空いていること | — | — |

セットアップ時に、メモリ量に応じて無料のモデルが自動で選ばれます。

| お使いのマシン | モデル | ダウンロード量 |
|---|---|---|
| RAM 16 GB 以上 48 GB 未満で、GPU メモリ 12 GB 以上の GPU がない（Ollama アプリのない Apple シリコンも含む） | `qwen2.5:7b` | 4.7 GB |
| RAM 48 GB 未満で、GPU メモリ 12 GB 以上の NVIDIA GPU、または RAM 24 GB 以上 48 GB 未満の Apple シリコンで [Ollama アプリ](https://ollama.com/download)をインストール済み | `qwen2.5:14b` | 9.0 GB |
| RAM 48 GB 以上 | `qwen3:30b` | 18.6 GB |

ノート PC の CPU ではモデルの応答に数十秒かかることがありますが、演習は
実施できます。小さなモデルほど誤りも増えますが、その場合に使う指示文を
手引きに用意しています。こうした違いを体感することも、チュートリアルの
ねらいの一つです。

## 事前準備の手順

次の事前準備ページの手順に沿って進めてください。

- 日本語：<REPO_URL>/blob/main/docs/tutorial/ja/00-prework.md
- 英語：<REPO_URL>/blob/main/docs/tutorial/en/00-prework.md

流れは次のとおりです。

1. コンテナ環境（Docker、または Podman と Docker Compose v2）、`git`、
   `python3`、`curl`、`nc`、`openssl`、[`uv`](https://docs.astral.sh/uv/) を
   用意し、続けてコンソールの実行に使う [`bun`](https://bun.sh) 1.3.14 以降を
   インストールします。
2. リポジトリをサブモジュールごと取得します。コマンドは事前準備ページに
   記載しています。
3. リポジトリのフォルダで、使うエンジンに合う完全なコマンドをどちらか 1 つ
   実行します。

   ```bash
   # Docker
   STANDALONE_ENGINE=docker STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up

   # Podman
   STANDALONE_ENGINE=podman STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up
   ```

   エンジン、多言語、minimal の指定を同じ行に置くため、別の `export` を
   見落とす心配はありません。チュートリアル用の小さいイメージ（Docling と
   GLiNER は省略、Markdown RAG と埋め込みは維持）を選び、マシンの確認、
   モデルのダウンロード、ローカル環境の起動、`r4` クライアントの
   インストールまでを自動で行います。時間がかかるのはこの手順です。
4. `source .venv/bin/activate` のあと `r4` を実行してコンソールを開き、
   `/source` で `standalone` を選びます。その後 `/health` を実行し、短い
   メッセージを 1 つ送ってみます。
5. 事前準備ページの説明どおり、演習用の Python パッケージ 3 つ（matplotlib、
   pandas、numba）をコンソールから追加します。
6. `/quit` のあと Ctrl+Q でコンソールを閉じ、セルフチェックを実行します。

   ```bash
   ./r4-local check --tutorial
   ```

## 準備完了を確認する

`./r4-local check --tutorial` は何も変更せず、STATUS 列（PASS / WARN / FAIL）を
持つ表を 1 つ表示します。次のすべてを確認してください。

- [ ] FAIL の行が 1 つもなく、表の最後に
  `Ready for the tutorial (WARN rows are optional).` と表示されている
- [ ] コンソールの `/health` がすべて緑だった
- [ ] 送ったメッセージにモデルが答えた
- [ ] パッケージの確認で `labs ok` と表示された、または失敗が下記の `numba` の WARN のみだった

WARN の行は問題ありません。例えば、`numba` が入らなかった場合や、いまの
ネットワークから ISC Bulletin に接続できなかった場合が該当します。後者の
場合、演習では地震の合成データを使います。

確認が済んだら、当日まで `./r4-local down` で停止しておいてください。データは
残ります。再起動するときは、手順 3 と同じ Docker または Podman の完全な
コマンドを使い、エンジンと 2 つのパッケージ指定もその行に残してください。

## 準備がうまくいかない場合のご連絡

当日を待たずに、<REPLY_BY> までに <CONTACT> へ次の内容をお送りください。

1. `./r4-local check --tutorial` が表示した表全体。
2. コンソールの `/health` の出力。コンソールが起動しない場合は、
   `source .venv/bin/activate` のあとターミナルで `r4 doctor` を実行し、
   その出力をお送りください。
3. 表の `stack doctor` が FAIL の場合や、`./r4-local up` が途中で止まった場合は、
   `./r4-local doctor` の出力と、`./r4-local up` の最後の 30 行程度。
4. OS とそのバージョン、メモリ量、コンテナ環境（Docker か Podman か、
   そのバージョン）。

設定ファイルや `~/.config/r4` の中身はお送りにならないでください。
アクセストークンが含まれています。上記の出力にはトークンは含まれません。

## PC の外に出るデータ

インターネットに接続するのは 1 つの演習だけです。エージェントが、公開されて
いる ISC Bulletin から 1 つの地震の到達時刻をダウンロードします
（International Seismological Centre (2026), On-line Bulletin,
https://doi.org/10.31905/D808B830）。それ以外はすべてお手元の PC の中で
完結します。

ご不明な点がございましたら、お気軽にお問い合わせください。
当日お会いできることを楽しみにしております。

<CONTACT>
