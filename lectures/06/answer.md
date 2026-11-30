# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：  [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  [tool call]   glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
  [tool call]   aws_aws___search_documentation({'search_phrase': '"Using versioning" Amazon S3 S3 Versioning overview'})

- 気づき・疑問：
  - 自作・公開・リモートの3種類のMCPサーバーへの接続方法を確認できた。
  - エージェント本体を変更することなく、設定ファイルへの接続情報の追加によって、利用可能なツールを拡張できた。
  - STEP 3では、AIが外部Web情報と講座の用語集を組み合わせて回答したところが、興味深い点でした。
  - STEP 4では、AIが検索キーワードを変更しつつ、再検索する動作を確認できました。
  - MCPによるツールの共有や一元管理は、複数のAIエージェントを構築する際に有効であるのかなと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎

- やったこと：
  - app/mcp_server.py に以下の1行を追加した。
    server.tool()(tools.get_lecture_summary)
  - 基礎宿題の検証時には、エージェント側のコードや設定ファイルを変更せず、サーバー側のみを変更した。
  - ツール一覧を表示し、「第2回では何を学びますか？」と質問して動作を確認した。

- 結果：  - モデルに見えているツールが1個から2個に増えました。
  - glossary_get_lecture_summary が新たに公開された。
  - [tool call]   glossary_get_lecture_summary({'lecture': 2})
  - 第2回の講義内容「ファインチューニングとLoRA」が取得され、回答が生成された。
  - 入力1,274 tokens、出力273 tokens、モデル応答2回。
  - pytest：21 passed in 5.32s（全件合格）。
  - 演習STEP 3・4も実施し、最終的に利用可能なツールが8個。

- 気づき・疑問：
  - MCPサーバー側に機能を追加するだけで、エージェント本体を変更せずに利用可能なツールが増えることを確認できた。
  - MCPによる機能の分離と共通化は、AIエージェントのハーネス構築に有効である。
  - AIエージェントの能力に応じて、役割や利用可能なツール、権限を動的に変更できないか。
  - さらに、AIエージェントの組織構造自体をAIが評価し、再設計することは可能だろうか。
