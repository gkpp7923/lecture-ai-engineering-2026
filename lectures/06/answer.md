# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：MCPサーバ側では外部ツールを利用するよう設定することもできるし、自分で書いたMCPツールを利用することができることがわかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Claude Code の MCP サーバーの設定方法を公式ドキュメントで調べ、演習の `app/mcp_servers.json` と比べた
  - 調べた日付：2026-11-28
  - 参照した公式ドキュメント：
    - https://code.claude.com/docs/en/mcp
    - https://code.claude.com/docs/en/mcp-quickstart
- 結果：
  - **設定を書く場所**
    - チームで共有する設定は、プロジェクトのルートにある `.mcp.json` に書く（Git で共有できる）
    - 自分だけの設定は `~/.claude.json` に保存される
    - ファイルを直接書かずに `claude mcp add` コマンドでも登録できる（`claude mcp list` で一覧を表示、セッション中は `/mcp` で状態を確認）
  - **コマンドで起動する書き方**（演習の `"command"` にあたる部分）
    - 演習とほぼ同じで、`command` と `args`、必要なら `env` を書く。`type` を省略すると stdio（コマンド起動）として扱われる
    - コマンドで登録する場合：`claude mcp add --scope project glossary -- uv run python -m app.mcp_server`（`--` より後ろは、サーバーを起動するコマンドとしてそのまま渡される）
  - **URL で接続する書き方**（演習の `"url"` にあたる部分）
    - `"type": "http"` が必須。`url` だけ書いて `type` を書かないと stdio と見なされ、設定エラーとしてそのサーバーは読み込まれない
    - コマンドで登録する場合：`claude mcp add --scope project --transport http aws https://knowledge-mcp.global.api.aws`
  - **有効になる範囲**（スコープ）は3つ
    - local（既定）：`~/.claude.json` の中の、そのプロジェクトのパスの下に保存される。有効なのはそのプロジェクトだけで、自分だけが使う
    - project：`.mcp.json` に保存される。有効なのはそのプロジェクトだけで、チームと共有する
    - user：`~/.claude.json` に保存される。自分のすべてのプロジェクトで有効
    - 同じ名前のサーバーが複数のスコープにあると、local → project → user の順に優先される。設定の中身は混ぜずに、優先されたスコープの定義を丸ごと使う
  - 演習の設定を Claude Code 用の `.mcp.json` に書き直すと次のようになる（違うのは `aws` に `"type": "http"` が加わる点だけ）

    ```json
    {
      "mcpServers": {
        "glossary": {
          "command": "uv",
          "args": ["run", "python", "-m", "app.mcp_server"]
        },
        "fetch": {
          "command": "uvx",
          "args": ["mcp-server-fetch==2026.11.11", "--no-readability-js"]
        },
        "aws": {
          "type": "http",
          "url": "https://knowledge-mcp.global.api.aws"
        }
      }
    }
    ```

- 気づき・疑問：
  - 外側の `mcpServers` も、中の `command` / `args` / `url` というキー名も演習と同じだった。MCP の設定の形は、ツールが違ってもほぼ共通だと分かった
  - 一番大きな違いは `type`。演習のエージェントは `url` があるだけで「URL に接続」と判断していた（`--list-tools` の表示で確認）。一方、Claude Code は `type` を見て判断するので、演習の JSON をそのままコピーすると `aws` だけ読み込まれない
  - project スコープの `.mcp.json` は、他人が書いたコマンドを自分のPCで実行することになる。そのため対話モードでは、使う前に承認を求められる（`claude mcp reset-project-choices` で選択をリセットできる）。演習のエージェントにはこの確認がないので、設定ファイルを信頼できるかどうかが大事だと感じた
  - `${VAR}` や `${VAR:-default}` で環境変数を展開できるので、APIキーなどをファイルに直接書かずに済む
  - SSE 方式は非推奨で、HTTP 方式を使うよう書かれていた
  - 疑問：stdio のサーバーはどのフォルダを作業ディレクトリにして起動されるのか。`uv run python -m app.mcp_server` は `app` が見える場所で動かす必要があるが、公式ドキュメントでははっきり確認できなかった