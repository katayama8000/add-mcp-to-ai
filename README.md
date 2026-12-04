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
| ChatGPT | **ボタン + 貼り付け**。押すと URL をコピーして [Plugins 画面](https://chatgpt.com/plugins)を開く。「Add custom MCP server」に貼る | [OpenAI のヘルプ](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)。値を入れて開くリンクはない |
| Gemini（Web アプリ） | **ボタン + 貼り付け**。押すと URL をコピーして [Connected Apps の設定](https://gemini.google.com/apps)を開く。「Add a custom app」に貼る | [Google のヘルプ](https://support.google.com/gemini/answer/17209137)。値を入れて開くリンクはない |

## Claude のリンク

`connectorUrl` はパーセントエンコードします。

```
https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Backlog&connectorUrl=https%3A%2F%2Fexample.backlog.com%2Fmcp
```

- リンクは追加画面に値を入れるだけで、追加にはユーザーの確認（「追加」を押す）が要ります。
- ログインしていないユーザーは、先にログインを求められます。
- 組織全体に追加するときは、パスを `admin-settings/connectors` にします（Team / Enterprise の Owner 向け）。

## 注意

- ChatGPT で使えるのは Business・Enterprise・Edu プランの Web 版です。
- Gemini で使えるのは、個人の Google アカウントで米国・18 歳以上・英語設定などの条件を満たす場合です。
- ChatGPT と Gemini の設定画面の名前は、サービス側の変更で変わることがあります。
