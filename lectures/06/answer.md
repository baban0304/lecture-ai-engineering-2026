# 第6回 解答

## 演習
<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->
- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング', 'topics': ['general']})
- 気づき・疑問：AWSのサーバーに簡単につなげることがわかりました。AWSができるならGoogleCloudでもできるんじゃないかなと思いました。
---
## 宿題（基礎）
- 取り組んだレベル：基礎
- やったこと：
  - ブランチ `lec06-homework-basic` を作成し、`app/mcp_server.py` の TODO の下に次の1行を書き足した。
    ```python
    server.tool()(tools.get_lecture_summary)
    ```
  - `git status` で、変更されたファイルが `app/mcp_server.py` だけであることを確認した。
  - `uv run python -m app.mcp_agent --list-tools` でツールの一覧を確認した。
  - `uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"` で質問し、トレースを確認した。
  - `uv run pytest -q` でテストを実行した。
- 結果：
  - エージェント側（`app/mcp_servers.json`、`app/mcp_agent.py`）を変えていないのに、一覧に `glossary_get_lecture_summary` が増えた。説明文と、引数 `lecture`（整数）も表示された。
  - 質問すると、トレースに `[tool call] glossary_get_lecture_summary({'lecture': 2})` と出て、書き足したツールが呼ばれた。「第2回」という言葉から整数の 2 が引数として渡されていた。
  - 回答は「第2回はファインチューニングとLoRA」という内容で、`[tool return]` の内容と対応していた。モデル応答は2回だった。
  - テストは `22 passed` ですべて通った。
- 気づき・疑問：
  - サーバー側に1行書き足しただけで、エージェント側は何も変えずにツールが使えるようになることがわかった。エージェントが起動のたびにサーバーへ一覧を問い合わせているから、という説明が実際の動きで確認できた。
  - `tests/test_tools.py` を読んで、`get_lecture_summary` は `tools.py` に前からあった関数で、今回の1行は関数を作ったのではなく「公開」しただけだとわかった。
  - 起動時に glossary、fetch、aws の3つのサーバーにつながっていて、AWS の MCP サーバーにもいろいろなツールがあることはわかった。ただ、それぞれが何のためのツールで、どういう質問のときに使われるのかは、まだよくわからない。
  ---
## 宿題（実装）
- 取り組んだレベル：実装
- やったこと：
  - ブランチ `lec06-homework-impl` を作成し、第3回で作った `make_quiz` を `app/mcp_server.py` で公開した。
    ```python
    server.tool()(tools.make_quiz)
    ```
  - `app/tools.py` の `make_quiz` で、範囲外の回を渡されたときのメッセージを改良した。改良前は「別の回を指定してください」までだったので、クイズを作れる回の一覧も返すようにした。
  - 改良の前後で、同じ質問を `--trace` 付きで実行して比べた。
    - `"第99回のクイズを作って"`
    - `"make_quiz ツールを使って、第99回の確認問題を出して"`
  - ツール名を言わないと呼ばれなかったので、`make_quiz` の説明文に「その回が存在するかどうかは自分で判断せず、必ずこのツールを呼んで確かめる」などを書き足し、もう一度同じ質問を3回実行した。
  - `uv run pytest -q` でテストを実行した。
- 結果：
  - `--list-tools` の一覧に `glossary_make_quiz` が増え、「第2回のクイズを作って」では `glossary_make_quiz({'lecture': 2})` が呼ばれた。
  - 「第99回のクイズを作って」では、最初は `[tool call]` がなく、モデル応答は1回だった。モデルはツールを呼ばずに「第99回は存在しない」と答えた。
  - ツール名を明示した質問では `glossary_make_quiz({'lecture': 99})` が呼ばれ、`[tool return]` に返したメッセージがそのまま出た。
  - メッセージ改良前の最終回答は「有効な回を指定して（例：第1回）」で、例はツールが返した文にはない内容だった。改良後は、ツールが返した一覧（第1回、第2回、第3回、第4回、第6回）をそのまま挙げ、どの回にするかを尋ねる内容になった。
  - 第5回を指定したときも同じメッセージが返り、用語集に第5回の用語が登録されていないことがわかった。
  - 説明文を書き足したあとは、ツール名を言わない「第99回のクイズを作って」でも、3回中3回 `glossary_make_quiz({'lecture': 99})` が呼ばれ、回の一覧が回答に入った。
  - テストは `22 passed` ですべて通った。
- 気づき・疑問：
  - ツールが返すメッセージを良くしても、ツールが呼ばれなければモデルには届かないことがわかった。モデルは呼んでいないのに「確認したところ」と答えていて、トレースを見ないと気づけなかった。
  - ツール名を言わなくても呼んでもらう方法があるのか気になり、説明文を書き足したら呼ばれるようになったのがおもしろかった。説明文はモデルへの指示にもなっているとわかった。
  - 説明文には2つの内容を同時に足したので、どちらが効いたのかは確かめていない。
  - 作れる回の一覧を返すようにしたことで、第5回が用語集にないことに気づけた。
  ---
## 宿題（発展）Claude Code
### 取り組んだレベル
発展

### やったこと
- 対象：Claude Code（VS Code 上で使用）
- 調べた日付：2026-11-29
- 参照した公式ドキュメント：
  - https://code.claude.com/docs/ja/mcp
  - https://code.claude.com/docs/ja/mcp-quickstart
- 演習の app/mcp_servers.json と、4 つの観点で比べた

### 結果
| 観点 | 演習（app/mcp_servers.json） | Claude Code |
|---|---|---|
| 設定を書く場所 | app/mcp_servers.json を手で編集 | `claude mcp add` コマンド、またはプロジェクトルートの `.mcp.json` / ホームの `~/.claude.json` |
| コマンドで起動 | `"command": "uv"` と `"args": [...]` | `claude mcp add <name> -- <command> [args...]`。JSON では `command` / `args` / `env` |
| URL で接続 | `"url": "https://…"` | `claude mcp add --transport http <name> <url>`。JSON では `"type": "http"` と `"url"` の両方が必要 |
| 有効になる範囲 | そのファイルを読む app/mcp_agent.py だけ | local（既定・そのプロジェクトだけ・自分だけ）／project（そのプロジェクト・チームと共有）／user（すべてのプロジェクト） |

### 気づき・疑問
- `mcpServers` の下に `command` と `args` を書く形は、演習と Claude Code で共通だった
- 演習は「url があれば外部に接続」と判断するが、Claude Code は `type` がないとコマンド起動として読むため、url だけではエラーになる
- 演習にはない「範囲（スコープ）」の考え方があり、同じ設定でも保存先で効く範囲が変わる
- `.mcp.json` は Git で共有する前提のため、使う前に承認を求められる。他人が書いた設定でコマンドが起動する点への対策と理解した
- 疑問：演習の glossary / fetch の設定は、そのまま `.mcp.json` に写して動くのか（未検証）  

 ---
## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
