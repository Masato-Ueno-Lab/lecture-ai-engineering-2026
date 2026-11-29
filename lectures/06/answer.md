# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：MCPを利用することで、エージェント本体のコードを書き換えることなく、設定ファイルに数行追加するだけで、外部のツールを使用できることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に get_lecture_summary をMCPツールとして公開するコードを1行追加した。
- 結果：今回の演習の時間では、mcp_servers.jsonを変更することでAIが使えるツールを変更していたが、この宿題ではmcp_server.pyを変更してもAIが使うツールを変更することが出来た。
- 気づき・疑問：MCPではエージェントが起動するごとにMCPサーバーに利用可能なツールを問い合わせており、エージェント側が独立しているために、エージェントのコードを編集せずに機能を拡張できた。
