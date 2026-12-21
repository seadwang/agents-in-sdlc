---
title: "レッスン 2 - 星評価を追加する: すぐできる改善"
description: "GitHub Copilot app で最初のエージェントセッションを開始し、ゲームカードに小さな変更を加えて、最初のプルリクエストをマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

ワークスペースを確認してクイックチャットを試したので、次は**エージェントセッション**を始めて、プロジェクトに最初の変更を加えます。ゲームデータにはすでに星評価がありますが、ホームページのゲームカードには表示されていません。エージェントに表示を依頼し、変更をレビューして最初のプルリクエストとしてマージします。

このレッスンでは、次の操作を行います。

- エージェントセッションを開始し、セッションの構成を確認します。
- エージェントに小規模で対象を絞った変更を依頼します。
- ワークスペースの差分ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。一方、ホームページのカードに表示されるのはタイトル、カテゴリ、パブリッシャー、説明だけです。準備として、各カードに既存の評価を表示する小さな変更をエージェントに依頼します。最初のセッションに適した、独立したタスクです。

## セッションの構成

**セッション**は、専用の分離されたワークスペースで実行されるエージェントとの会話です。各セッションに専用の **git worktree とブランチ**が割り当てられます。そのため、あるセッションで機能を追加しながら、別のセッションでバグを修正しても変更が競合しません。サイドバーではセッションがリポジトリごとにグループ化され、選択すると切り替えられます。

セッション内では、エージェントとの**会話**、ファイルを調査・編集する際の**ツール操作**、差分を確認できる**変更ファイル一覧**を使います。

## セッションを開始して変更を依頼する

[前のレッスン][prior-lesson]で GitHub リポジトリからプロジェクトを追加しました。そのリポジトリ用のセッションを作成して、変更を依頼します。

1. GitHub Copilot app を開きます。
2. サイドバー上部の **+** を選択してセッションを開始します。
3. リポジトリに `tailspin-toys` を選択します。
4. プロンプトボックスの下で **new working tree** と **Interactive** モードを選び、次のプロンプトを送信します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

Copilot app は最初にプロジェクトの分離されたコピーである worktree を作成し、必要なファイルを調査してコードを作成します。

## 差分をレビューする

AI が生成した変更は、小さなものでもマージ前にレビューします。

1. アプリ右上の **Toggle review panel** を選択し、開いたパネルで **Changes** を選んで、変更されたファイルと差分を確認します。

    ![Create PR の右側にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲームカードを表示する `GameCard.astro` にコードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` なら `No rating yet` を表示します。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot を含む生成 AI ツールは確率的に動作するため、コードは上記と異なる場合があります。動作を確認してください。

## 変更を確認する

ブラウザーを開く前に自動チェックの結果をレビューします。数値の `starRating` と `null` の場合の表示をテストしていることを確認してください。前提条件が不足していたり、チェックがスキップされたりしている場合は成功ではありません。インストールの要求は内容を確認してから承認します。

1. 次のプロンプトで、アプリの起動とブラウザーキャンバスでの表示を依頼します。

   ```plaintext
   Start the app and open it in the browser canvas.
   ```

2. 数秒後にアプリが起動し、Copilot app 内にブラウザーが開きます。
3. 評価のあるゲームカードに、5 点満点の評価が表示されることを確認します。
4. 次のプロンプトで、このセッションで起動した開発サーバーを停止します。

   ```plaintext
   Stop the dev server and close the browser canvas.
   ```

> [!TIP]
> キャンバスは Copilot app 内で使えるインタラクティブなウィジェットです。後のレッスンではカスタムキャンバスを確認して作成します。ここでは組み込みのブラウザーキャンバスを使います。

## 最初のプルリクエストを作成してマージする

1. 右上の **Create PR** を選択します。
2. 求められた場合は **Sign in with your browser** を選択し、認証します。
3. PR を作成する前に Issue の関連付けが必要だと Copilot が説明した場合は、その手順に従うことを確認します。
4. Copilot が PR を作成するまで待ちます。
5. チャットのすぐ上にある **PR** バブルを選択し、レビューペインで PR を開きます。
6. 準備ができたら **Ready to merge** を選択します。
7. 表示されたダイアログで **Merge pull request** を選択し、PR をマージします。

## まとめと次のステップ

おめでとうございます。GitHub Copilot app を使って最初の変更をリリースしました。具体的には、次の操作を行いました。

- エージェントセッションを開始し、セッションの構成を確認しました。
- エージェントにゲームカードの小さく対象を絞った変更を依頼しました。
- ワークスペースの差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- 最初の PR を作成し、チェックをレビューして明示的にマージしました。

次は[フィルターの Issue から開始し、Plan と Autopilot モードを使って][next-lesson]より大きな機能を構築します。

## リソース

- [GitHub Copilot app でのエージェントセッション][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
