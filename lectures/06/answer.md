# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：
  [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets overview', 'topics': ['general']})
  [tool call]   glossary_search_glossary({'query': 'S3'})
- 気づき・疑問：
  MCPを利用することで、エージェント本体のコードを変更せず、設定ファイルに接続先を追加するだけで、利用可能なツールを1個から7個に拡張できることを確認した。また、AIモデルが質問内容に応じてツールを選択し、複数回呼び出す仕組みについて理解できた。自身のAIアプリケーション開発においても、外部サービスとの連携や機能拡張に活用したいと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加し、各回の講義内容を取得する機能をMCPツールとして公開した。
- 結果：利用可能なツール数が7個から8個に増加し、glossary_get_lecture_summary が追加された。「第2回では何を学びますか？」という質問に対して、以下のツールコールが実行され、適切な回答が生成された。また、自動テストでは21件すべてに合格した。
- 気づき・疑問：MCPサーバー側にコードを1行追加するだけで、エージェント本体を変更せずに機能を拡張できることを確認した。MCPを利用することで、エージェントとツールを分離し、効率的に機能を追加できることを学んだ。現在、自身でもAIアプリケーションの開発に取り組んでいるため、今後はMCPを活用した外部サービスとの連携や、AIエージェントの導入にも挑戦したいと感じた。
