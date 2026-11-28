# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  - `aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})`
  - `aws_aws___search_documentation({'search_phrase': '"Using versioning" Amazon S3 S3 バージョニング', 'topics': ['general']})`
- 気づき・疑問：設定に数行足すだけでツールが7個に増えて驚いた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行足した。エージェント側（`app/mcp_servers.json`、`app/mcp_agent.py`）は変えていない。
- 結果：`--list-tools` のツールが7個から8個に増え、`glossary_get_lecture_summary` が加わった。「第2回では何を学びますか？」と質問すると `glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回（ファインチューニングとLoRA）の要点をもとに答えた。`uv run pytest -q` は 21 passed。
- 気づき・疑問：演習は「エージェント側の設定を足す」、宿題は「サーバー側のツールを足す」で、足す場所が逆だった。
