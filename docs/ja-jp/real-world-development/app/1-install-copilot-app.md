---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使うデスクトップアプリケーションです。GitHub Copilot CLI を基盤として GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。複数のエージェントを分離されたワークスペースで並列に動かし、作業を指示するワークフローに適しています。Node.js のインストールとプロジェクトのコピーができたので、次はアプリをインストールしてリポジトリを接続します。

このレッスンでは、次の操作を行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートで準備されたバックログを含め、ワークスペースの構成を確認します。
- クイックチャットでアプリについて質問します。

## シナリオ

チームは、増え続けるバックログに取り組むために AI エージェントを導入しています。Copilot app では、Issue の選択、エージェントの実行、変更のレビュー、プルリクエストのマージを一か所から指示できます。このレッスンでは、アプリをインストールして接続し、プロジェクトについての会話を始めます。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) を使用してください。Copilot Business または Copilot Enterprise では、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして構成する

アプリは Windows、macOS、Linux で利用できます。インストールして認証し、Tailspin Toys リポジトリを追加します。

1. ブラウザーで [GitHub Copilot app のランディングページ][download-app]を開きます。
2. 使用しているプラットフォーム向けのアプリをダウンロードし、ページの手順に従ってインストールします。
3. アプリを開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com アカウントでサインインします。データ所在地に対応した GitHub Enterprise Cloud を使う場合は **GitHub Enterprise Cloud** を選び、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使う場合は、まずクラウドアカウントでオンボーディングを完了します。その後、**Settings**、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインインガイド][ghes-sign-in]に従って、ブラウザーでアプリを承認してください。

5. オンボーディング中にリポジトリの選択肢が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選択します。選択を省略して、後からプロジェクトを追加することもできます。
6. テーマを選択してオンボーディングを完了します。
7. サイドバーの **Sessions** でリポジトリを探します。すでに表示されている場合は、再度追加する必要はありません。
8. まだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを開始し、**Add GitHub repository** を選びます。前提条件のレッスンで記録した Owner とリポジトリ名を使います。
9. リポジトリがサイドバーに表示されることを確認します。ここで使うレイアウトでは、`tailspin-toys` などのリポジトリフォルダーが **Sessions** の下にグループ化され、各リポジトリの下にセッションが表示されます。

## ワークスペースの構成を確認する

プロジェクトを接続したら、サイドバーの領域を確認します。

- **New**: Copilot との新しいチャットセッションを開始します。
- **Pull requests**: アプリの GitHub 統合でプルリクエストを参照、絞り込み、CI 状態の確認、レビューを行います。
- **Issues**: Issue を参照、絞り込み、Issue からセッションを開始します。
- **Automations**: スケジュールまたはオンデマンドで実行するエージェントタスクを保存します。やることリストや定期的な保守などを任せられます。この機能はワークショップの演習ではなく、まとめで次のステップとして紹介します。
- **Customize**: MCP サーバー、プラグイン、スキルなどを追加します。Playwright MCP の設定で使用します。
- **Chats**: 独自のブランチやワークスペースを必要としない、簡単な質問やブレインストーミングのための会話です。最初のチャットを開始すると表示されます。表示されない場合は、**Sessions** の横にある **+** を選択してチャットを開始します。
- **Sessions**: リポジトリフォルダーとエージェントセッションをまとめます。リポジトリ名を選択するとリポジトリビューが開き、その下のセッションを選択すると会話に戻ります。セッションごとに分離されたワークスペースを使うため、複数を同時に実行できます。最初のセッションは星評価を追加するレッスンで開始します。

ワークショップを進めながら、ワークスペースを使っていきます。

> [!TIP]
> 操作方法がわからない場合や、何かが可能か知りたい場合は、Copilot に質問してください。

### 用意されたバックログを確認する

テンプレートから作成したときに準備されたバックログを確認します。

1. サイドバーの **Sessions** で Tailspin Toys のリポジトリフォルダーを選択します。フォルダー内の個別セッションではなく、リポジトリを選んでください。その後、リポジトリ上部のナビゲーションで **Issues** を選択します。
2. Issue 番号を決めつけず、次のタイトルを探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Issue を選択して詳細を読みます。Issue からエージェントセッションを開始できます。最初の小さな変更を完了してから、フィルターの Issue に取り組みます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧は、Copilot app に追加したリポジトリの項目だけを表示するよう自動的に絞り込まれます。他のリポジトリの項目を確認するには、そのリポジトリをアプリに追加してください。

## クイックチャットを試す

**クイックチャット**を使うと、ブランチや worktree を作らずにアプリについて質問したり、アイデアを検討したりできます。

1. サイドバーで **Chats** の横にある **+** を選択します。**Chats** がまだ表示されない場合は **Sessions** の横にある **+** を選択して最初のチャットを開始します。チャットを始めると **Chats** が表示されます。
2. 次の質問をします。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を確認します。各セッションが独立した git worktree で実行されるため、変更が競合せずに複数のエージェントを並列で動かせることがわかります。会話は続けても、新しいチャットを始めてもかまいません。

## まとめと次のステップ

おめでとうございます。GitHub Copilot app をインストールしてプロジェクトを接続し、ワークスペースを確認しました。次の操作を行いました。

- アプリをインストールして GitHub にサインインしました。
- GitHub リポジトリからプロジェクトを追加しました。
- ワークスペースの構成を確認し、**Issues** で用意されたバックログを見つけました。
- クイックチャットで、すぐに確認したい質問をしました。

次は[最初のエージェントセッションを開始し][next-lesson]、ゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の開始方法][getting-started]
- [GitHub Copilot app のエージェントセッション][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
