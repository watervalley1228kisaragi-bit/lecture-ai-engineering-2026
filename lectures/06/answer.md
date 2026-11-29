# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning', 'topics': ['general']})
- 気づき・疑問：
  - 複数MCPサーバーのツールにプレフィックス（glossary_、fetch_、aws_）が付与され、用途に応じて使い分けられている。
  - STEP 4では日本語と英語のクエリを並列で呼び出し、情報取得の網羅性を高めている。
  - サーバー名とツール名の重複による命名の冗長化が、ツール選択の精度やトークン消費にどの程度影響するか疑問である。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

### 取り組んだレベル：発展

- やったこと
  - VS CodeのMCPサーバーの設定方法を調べて今回の演習と比べる。

- 結果
  - 調査日：2026年11月27日

  - 参照した公式ドキュメント：
    - https://code.visualstudio.com/docs/agent-customization/mcp-servers
    - https://code.visualstudio.com/docs/agents/reference/mcp-configuration

  - 設定を書く場所  
    Copilot CLIやCopilot系の共通設定は `~/.copilot/mcp-config.json`、VS Codeの標準ユーザー設定は `mcp.json`（プロジェクト共有用にはルートに .mcp.json を配置）。これに対し、今回の演習ではプロジェクト内の app/mcp_servers.json に設定を記述する構成になっているため、ファイル名と保存場所が異なる。

  - コマンドで起動する書き方  
    VS Codeでは `command` に実行するコマンド、`args` に引数を指定する。演習と同様の書き方である。ただし、VS Codeでは通信方式を示す type: "stdio" を追加する。

  - URLで接続する書き方  
    URLで接続する場合は、url に接続先のMCPサーバーのURLを指定する。演習とVS CodeでURLの指定方法は共通しているが、VS Codeでは通信方式を示す type: "http" を明示する点が異なる。

  - 有効になる範囲  
    演習では、プロジェクト内の `app/mcp_servers.json` に設定を記述しているため、その設定ファイルを読み込む演習プロジェクトで利用する。一方、VS Codeでは、ユーザー共通の `~/.copilot/mcp-config.json` に設定すると複数のプロジェクトで利用でき、プロジェクト直下の `.mcp.json` に設定すると、そのプロジェクトで利用できる。


- 気づけ・疑問
  - 演習とVS Codeでは、MCPサーバーをJSON形式で登録し、コマンド起動とURL接続を使い分ける点は共通している。一方、設定ファイルの保存場所や、通信方式を `type` で明示する点に違いがある。
  - VS Codeでは、ユーザー共通の設定とプロジェクト単位の設定を使い分けられるため、個人で利用するMCPサーバーとチームで共有するMCPサーバーを分けて管理できることに気づいた。
  - VS Codeでは通信方式を `type` で明示しているが、演習では明示しなくてもコマンド起動とURL接続を区別できるのか疑問に思った。また、設定ファイルの保存場所によって、MCPサーバーの利用範囲や管理方法がどのように変わるのか、さらに理解を深めたい。
