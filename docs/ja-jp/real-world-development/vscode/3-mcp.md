---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を作成しました。プルリクエストの前にブラウザーで動作を確認します。**Playwright MCP サーバー**を接続し、Copilot にブラウザーを操作させて機能をテストします。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する仕組みを学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルター機能を手動テストするよう依頼します。
- ブランチを公開し、フィルター機能のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、Copilot などの AI エージェントが外部ツールやサービスと通信するための標準です。MCP サーバーがエージェントと外部 API やローカルツールの橋渡しをします。MCP を通じて、エージェントはリソースを使って最新情報にアクセスしたり、ツールを使ってユーザーに代わって操作したりできます。

![エージェントモードがコンテキスト、LLM、ツール (MCP サーバーや VS Code 拡張機能が提供するものを含む) と連携する仕組みを示す図](../../../_images/ex1-mcp-diagram.png)

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)** は GitHub リポジトリ、Issue、プルリクエストを管理する API にアクセスします。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)** はブラウザーを自動操作します。

さまざまなツールやリソースを提供する MCP サーバーがほかにも数多くあります。GitHub は、エコシステムへの貢献と発見を促進する [MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> MCP サーバーも他の依存関係と同様に扱ってください。ソースコードと発行元を確認し、機密リソースや操作へのアクセスを許可する際の影響を検討してください。

## MCP の設定を確認する

`.vscode/mcp.json` は VS Code ワークスペースで使う MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに設定されている `github` サーバーを確認します。

   ```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
   ```

この `github` エントリはプロジェクトテンプレートに含まれているため、前の演習で Copilot は Issue のバックログを確認できました。リモート GitHub MCP サーバーを使うため、ローカルへのインストールは不要です。VS Code は HTTP 経由で接続し、Copilot が初めてツールを使うときに GitHub 認証を行います。

## Playwright MCP サーバーを追加する

1. `.vscode/mcp.json` の `github` と並べて `playwright` エントリを追加し、ファイルを次のようにします。

   ```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
   ```

2. ファイルを保存します。

Playwright は VS Code が `npx @playwright/mcp@latest` を実行して起動するローカルサーバーです。`--headless` は画面のない Codespace でブラウザーを表示せずに実行します。必要な場合、ブラウザーは `npx playwright install chromium` でインストールします。

> [!NOTE]
> Tailspin Toys では E2E テストに Playwright を使うため、必要なブラウザーは通常すでにインストールされています。ブラウザーが見つからないという報告があれば、`npx playwright install chromium` を実行して再試行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを必要なときに起動します。初めて Copilot がサーバーのツールを使う際、VS Code がサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に表示される **Start** を選び、サーバーを起動して構成を確認します。
2. 信頼を確認するダイアログが表示されたら、構成を確認し、信頼して起動します。

手動での起動は省略できます。その場合、次の演習で Copilot がツールを初めて使うときに VS Code がサーバーを起動し、信頼を確認します。

## フィルター機能をテストする

Playwright MCP サーバーを使うと、Copilot が操作できる実際のブラウザーを利用できます。自分でアプリをクリックして確認する代わりに、エージェントにページを開かせ、移動やフィルターの適用を行わせ、結果を読み取らせて、確認内容をまとめてもらえます。会話を離れずに機能の動作を確認できます。

サーバーはスクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を使います。エージェントは支援技術と同じように、ラベル付きのボタン、リンク、リスト項目などの構造化された要素を判断するため、簡単な機能確認をアクセシビリティの確認にも活用できます。

サーバーを接続し、アプリを実行した状態で、Copilot に次のプロンプトを送信してフィルター機能をテストします。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバーを通じてブラウザーを起動し、各手順を実行して結果を報告します。

報告内容を Issue の受け入れ条件と照らし合わせてください。問題があれば、プルリクエストを作成する前に追加の質問をするか、コードを修正するよう依頼します。

> [!NOTE]
> テストするには `http://localhost:4321` でアプリを実行しておく必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動してください。Playwright MCP サーバーを初めて使うときにブラウザーのダウンロードが必要な場合があります。見つからないという報告があれば、`npx playwright install chromium` を実行して再試行します。

## ブランチを公開してプルリクエストを作成する

1. Codespace の **Source Control** パネルで Copilot の変更をレビューします。
2. **+** を選択して変更をステージし、**Sparkle** ボタンでコミットメッセージを作成します。

   ![Copilot が変更したファイルを示す Source Control パネル](../../../_images/ex3-source-control-changes.png)

3. **Publish** を選択してブランチをプッシュします。

## プルリクエストを作成する

GitHub.com や GitHub CLI など、プルリクエストを作成する方法はいくつかあります。この演習では Copilot に関連する Issue を見つけ、Issue に関連付けた PR を作成してもらいます。

1. Copilot Chat で **New Chat** を選びます。
2. GitHub ツールを使えるよう、エージェント選択で **Agent** を選びます。
3. 次のように依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を集めて操作を行う際は、必要に応じて **Continue** を選択して許可します。初めて GitHub ツールを使用するときは、GitHub での認証が求められる場合があります。画面の案内に従ってください。
5. Copilot が Issue を検索し、適切なものを見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選び、PR をレビューします。まだマージしないでください。

## まとめと次のステップ

おめでとうございます。この演習では、次の操作を行いました。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にツールを追加する仕組みを学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- Copilot にブラウザーでフィルター機能を手動テストさせました。
- ブランチを公開し、フィルター機能のプルリクエストを作成しました。

MCP サーバーを使って機能を**テスト**しましたが、MCP は Copilot を拡張する方法の 1 つです。次は[カスタムエージェントを作成します][next-lesson]。アクセシビリティレビューなど、対象を絞ったタスクを効率化できます。

## リソース

- [MCP とは何か][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
