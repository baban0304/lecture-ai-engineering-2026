# 第6回 解答

## 演習
<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->
- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング', 'topics': ['general']})
- 気づき・疑問：AWSのサーバーに簡単につなげることがわかりました。AWSができるならGoogleCloudでもできるんじゃないかなと思いました。
---
## 宿題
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

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
