---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: カスタム指示][previous-lesson]

技術的負債に悩まされていない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残っている機能要望などがあります。GitHub Copilot cloud agent は、コードの更新や機能追加といったタスクを自律的に実行するよう設計されています。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を委任して開発プロセスを加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent では、次の内容を確認します。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲を明確にした Issue の重要性を理解する。
- Copilot に Issue を割り当てる。

## シナリオ

Tailspin Toys には、解決したい技術的負債があります。最初のサイトを構築した請負業者が残したドキュメントは望ましい状態ではなく、実際にはほとんどありません。まず、アプリケーション内のエクスポートされたすべての関数に TSDoc コメントを追加したいと考えています。

さらに、デザインチームはゲームの発見しやすさを改善しようとしています。各ゲームの詳細ページに同じカテゴリの関連ゲームを表示し、ユーザーが閲覧を続けられるようにしたいと考えています。まだ完成度の高い実装は必要なく、UX の受け入れテストに使えるものを求めています。この作業は現在ブロッカーですが、より優先度の高い Issue がほかにあります。

これらはどちらも、優先度が下がりやすいタスクの例で、Copilot cloud agent に割り当てるのに適しています。cloud agent が非同期に作業している間、開発者は別のタスクに取り組み、その後戻って Copilot の成果をレビューし、期待どおりか確認できます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。たとえば [GitHub Issue を Copilot に割り当てる][assign-issue]方法があります。割り当てると Copilot は進捗を追跡するドラフトのプルリクエストを作成し、環境を設定してタスクに取り組みます。作業中でも完了後でもセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot を使っても、考える作業を省略できるわけではありません。一見簡単な操作でも、詳しく見ると複雑なことがあります。[cloud agent に依頼するタスクの範囲を明確にしてください][cloud-agent-best-practices]。AI ペアプログラマーとして扱い、段階的に作業し、結果を学び、試し、必要に応じて調整してください。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## リポジトリのカスタム指示を確認する

Issue を割り当てる前に、次のファイルを GitHub Web UI または Codespace で読み取り専用で確認します。

- `.github/copilot-instructions.md`: **Code standards** の TypeScript 慣行と TSDoc コメントの指針を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` が `**/*.test.ts` に指示を適用することを確認します。

次のセクションで `Code lacks documentation` Issue を割り当てたら、TSDoc、TypeScript 慣行、ファイルヘッダーが反映されているか PR で確認してください。

## cloud agent の開発環境を設定する

cloud agent は GitHub Actions の環境を使います。`.github/workflows/copilot-setup-steps.yml` のセットアップワークフローで必要なツールと依存関係を準備できます。この演習用ワークフローには Node.js、JavaScript の依存関係、Playwright ブラウザー、移行・シード済み SQLite データベースの設定が含まれています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます
on: workflow_dispatch
env:
  ASTRO_TELEMETRY_DISABLED: "1"
jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot の操作には専用のトークンが使われます。
    permissions:
      # セットアップ手順でリポジトリをクローンする場合 (依存関係のインストールなど) は `contents: read` が必要です。ここでクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro と Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      # ローカルの SQLite データベースを移行してシードします。ビルドとテストにデータを使用します。
      - name: Set up the database
        run: npm run db:setup
```

通常の GitHub ワークフローと同じように見えますが、いくつか重要な点があります。

- `copilot-setup-steps` という単一のジョブがあり、Copilot がプルリクエストで作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブから手動で実行できます。Copilot が実行するまで待たずに、セットアップワークフローをテストできます。

## ドキュメントを追加する Issue を割り当てる

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues**、**New issue**、**Blank issue** の順に選択します。
3. タイトルを `Code lacks documentation` にし、説明に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

4. **Create** を選択して Issue を作成します。
5. 右側の **Assign to Copilot** を選び、割り当てダイアログを開きます。

    ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

6. **Assign** を選択します。

    ![Copilot の Issue 割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)
7. **Pull Requests** タブを選びます。
8. `[WIP]: Code lacks documentation` のようなタイトルの新しいプルリクエスト (PR) を開きます。一覧に表示されない場合は少し待ってからブラウザーを更新します。
9. 数分後、Copilot が PR に todo リストを作成したことを確認します。

> [!NOTE]
> タスクリストが PR に表示されるまで数分かかることがあります。Copilot がワークフローを実行し、プロジェクトを分析して、作業方法を検討しています。

10. todo リストと、Copilot が完了する予定のタスクを確認します。
11. PR のタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
12. **View session** ボタンを選択します。

    ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、ウィンドウを更新する必要がある場合があります。

13. ライブセッションをスクロールし、Copilot が問題を解決する様子を確認します。コードを調査して状態を把握し、計画を考えて判断を下し、コードを作成します。

この作業には数分かかる場合があります。cloud agent の主な目的は、作業を非同期で進めている間に別のタスクへ集中できるようにすることです。もう1つのタスクを cloud agent に割り当ててから、アプリケーションに機能を追加する別の作業に取り組みます。

## 関連ゲーム機能を依頼する

cloud agent に作業を分けて任せると、自分が別のタスクに集中できます。デザインチーム向けに関連ゲームを追加する作業を Copilot に割り当てます。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. タイトルを `Show related games on the game details page` に設定します。
6. 説明に次の要件を記述します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選んで割り当てダイアログを開きます。

    ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業を始めたことを示す 👀 が Issue の最初のコメントに表示されます。

![Copilot が Issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼に取り組んでいます。cloud agent はソフトウェアエンジニアのように作業するため、常に監視する必要はありません。完了後に結果をレビューできます。次はカスタムエージェントの作成と使用を確認します。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents]について学びました。cloud agent に Issue を割り当て、非同期で作業させることができます。技術的負債の解消、新機能の作成、フレームワーク間でのコード移行などを依頼できます。

次の内容を確認しました。

- コード生成環境をカスタマイズする方法。
- 操作の安全性を確保する方法。
- 範囲を明確にした Issue が重要であること。
- Copilot に Issue を割り当てる方法。

cloud agent がバックグラウンドで作業する間に、次はカスタムエージェントを作成して使用します。[Copilot cloud agent は MCP サーバー][cloud-agent-mcp]も使用できます。また、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
