# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
　　　　　　 [tool call] : aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"Using versioning" Amazon S3 S3 バージョニング'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyに以下の1行を追加し、既存の講義概要取得ツールをMCPサーバーから公開した。
  server.tool()(tools.get_lecture_summary)
- 結果：
  利用可能なツール数が7個から8個に増加し、glossary_get_lecture_summaryが追加されたことを確認した。
  「第2回では何を学びますか？」と質問したところ、以下のツールが呼び出された。
  [tool call]   glossary_get_lecture_summary({'lecture': 2})
  第2回の講義概要に基づいた回答が生成された。また、pytestを実行した結果、21件すべてのテストに成功した（21 passed in 4.70s）。
- 気づき・疑問：
MCPサーバー側に1行追加するだけで、エージェント側を変更せずに新しいツールを利用できることから、機能の追加や一元管理の容易さを実感した。一方で、外部のMCPサーバーを利用する際には、ツールに悪意のある処理が組み込まれていても、利用者が気づかない可能性があると感じた。今後は、利便性だけでなく、提供元の信頼性やツールの処理内容、アクセス権限など、安全性についても十分に考慮した上で利用したい。