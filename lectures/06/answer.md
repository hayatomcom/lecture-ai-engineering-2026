# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning Amazon Simple Storage Service', 'topics': ['general']})
- 気づき・疑問：STEP4では、エージェントが検索やり直したことがわかる。1回目は、日本語クエリで検索したが、返ってきたのが「'title': 'querying-aws-s3'」だったため、英語クエリ＋`topics: ['general']`で再検索したことがわかる。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
  - 選んだソフトウェア：Claude Code
  - 調べた日付：2026-11-30
  - 参照したドキュメント：https://code.claude.com/docs/ja/mcp の「MCP インストールスコープ」「オプション 1: リモート HTTP サーバーを追加する」「オプション 3: ローカル stdio サーバーを追加する」を読み、演習の`app/mcp_servers.json`と比べた。
- 結果：
  - 設定を書く場所：JSONファイルに手で書く方法と、`claude mcp add`コマンドで登録する方法がある。ファイルは、プロジェクトのルートの`.mcp.json`か、ホームフォルダの`~/.claude.json`に書き込まれる。
  - コマンドで起動する書き方：`.mcp.json`では`"command"`と`"args"`を書く。`type`を書かないとstdioサーバー（コマンドで起動するサーバー）として扱われる。コマンドでは、`claude mcp add glossary -- uv run python -m app.mcp_server`。`--`の後に起動コマンドを書く。
  - URLで接続する書き方：`"type": "http"`と`"url"`を書く。`type`がないと、claude codeではstdioと見なされてエラーになり、読み込まれない。コマンドは、`claude mcp add --transport http notion https://mcp.notion.com/mcp`。演習と比較するコマンドなら、`claude mcp add --transport http aws https://knowledge-mcp.global.api.aws`。
  - 有効になる範囲：3つのスコープがある。
    - local(既定)：このプロジェクトだけ、ローカル(`~/.claude.json`)に保存する。
    - project：このプロジェクトだけ、gitでチームと共有し、`.mcp.json`に保存する。
    - user：自分のすべてのプロジェクトで有効。、`~/.claude.json`に保存する。
- 気づき・疑問：
  - 演習の設定(`app/mcp_servers.json`)は1つだけだった。演習の設定はリポジトリの中だけで有効なので、projectスコープに近いと考えた。
  - 演習の`app/mcp_servers.json`の`glossary`・`fetch`の書き方と同じように、`"command"`と`"args"`が必要だった。
  - ツール名の付け方が違った。演習は`glossary_search_glossary`(サーバー名_ツール名)、claude codeは`mcp__glossary__search_glossary`(区切りは`__`)。どちらもサーバー名をつけて、サーバーにある同じ名前のツールを区別していた。
  - 疑問として、SSEは非推奨とされていたが、HTTPに移るとどういったメリットがあるのか？
  - `.mcp.json`をチームで共有するとき、APIキーなどの秘密の情報はどう扱えばよいか?
