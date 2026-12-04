# add-mcp-to-ai

リモートの MCP サーバーを、Claude・Codex・Gemini・ChatGPT に追加するためのページのサンプルです。`index.html` 1 枚だけで動きます（ビルド不要）。

**デモ:** https://katayama8000.github.io/add-mcp-to-ai/

```sh
open index.html
```

名前と MCP サーバーの URL を入れると、AI ごとの追加方法が出ます。`index.html?name=Backlog&url=https://example.backlog.com/mcp` のように URL に付けると、最初から入った状態で開けます。

## AI ごとの追加方法

| AI | 追加のしかた | 根拠 |
| --- | --- | --- |
| Claude | **ワンクリック**。名前と URL が入った「カスタムコネクタを追加」画面が開き、ユーザーが「追加」を押す | [Anthropic のドキュメント](https://claude.com/docs/connectors/building/directory-vs-custom)の install link |
| Codex | コマンドをコピーして実行（`codex mcp add <名前> --url <URL>`） | Codex CLI の `codex mcp add` |
| Gemini CLI | コマンドをコピーして実行（`gemini mcp add --transport http -s user <名前> <URL>`） | [Gemini CLI のドキュメント](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md) |
| ChatGPT | URL をコピーして、設定画面から手で追加 | 追加画面を開く公式のリンクがない |
| Gemini（Web アプリ） | URL をコピーして、設定画面から手で追加 | 追加画面を開く公式のリンクがない |

## Claude のリンク

`connectorUrl` はパーセントエンコードします。

```
https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Backlog&connectorUrl=https%3A%2F%2Fexample.backlog.com%2Fmcp
```

- リンクは追加画面に値を入れるだけで、追加にはユーザーの確認（「追加」を押す）が要ります。
- ログインしていないユーザーは、先にログインを求められます。
- 組織全体に追加するときは、パスを `admin-settings/connectors` にします（Team / Enterprise の Owner 向け）。

## 注意

- ChatGPT と Gemini の設定画面の名前は、サービス側の変更で変わることがあります。
