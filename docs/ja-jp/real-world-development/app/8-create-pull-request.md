---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルター機能、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルター機能の実装、指示とスキルの更新、品質保証 (QA) プロファイル、テストが1つのブランチに保存されています。星評価のプルリクエスト (PR) は手動でマージしました。今回は **Agent Merge** にマージの作業を任せます。

> [!NOTE]
> 通常は機能、指示、スキル、QA エージェントを複数の PR に分けます。このワークショップでは手順を簡潔にするため、機能と品質確認の一連の作業を1つのセッションとブランチで進めました。

このレッスンでは、次の操作を行います。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを確認します。
- 機能 PR の全体と検証の証拠を調べます。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

フィルター機能のワークフローでは、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys ではマージの承認を開発者の管理下に置いたまま、残りの PR 作業を自動化します。

## Agent Merge とは

**Agent Merge** は、GitHub Copilot app で pull request をマージするために残っている作業を自動化します。有効にすると、アプリのセッションが pull request を読み、失敗した CI チェックの修正、レビューコメントへの対応、必要な場合のリベースなど、マージを妨げている問題を解決します。GitHub が許可すると PR をマージします。バックグラウンドで実行され、アプリを再起動しても継続し、PR のマージ後に自動的に停止します。

これまでは自分で **Merge pull request** を選択しました。Agent Merge に任せることもできますが、コードの編集やマージには明示的な許可が必要です。許可される操作と作業内容を確認してからマージ権限を与えてください。

## Agent Merge で PR を管理する

コードの作成とレビューが終わったら、次の手順で Agent Merge に PR の処理を任せます。

1. エージェントピッカーで **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを開きます。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択し、処理を開始します。ドロップダウンで選択しただけでは開始されません。

Agent Merge は次の作業を行います。

- タイトルと説明を付けてプルリクエストを作成します。
- Issue から開始したセッションの場合、説明本文に関連する Issue を記載します。
- ターゲットブランチへのリベースやマージ競合に対処します。
- CI を監視してすべてのチェックが成功することを確認します。
- 他の開発者や Copilot code review のフィードバックを確認し、コメントを解決するために変更します。
- 必要に応じて、すべてのチェックが成功した後に PR を自動でマージします。

1. マージを許可する前に、PR の差分と検証の証拠をレビューします。
2. **Agent Merge** の横にあるドロップダウンを開きます。
3. **Merge pull request** にチェックが付いていることを確認します。
4. 次のように明示して、エージェントにマージを依頼します。

   ```plaintext
   Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
   ```

5. 進行状況を確認し、ブロッカーが報告された場合は解決します。続行前に PR の状態が **Merged** になっていることを確認します。マージ権限を有効にしたことやエージェントが実行中であることだけでは、マージ完了の確認になりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリ保護や権限不足を回避しません。作業を続ける前に、そのようなブロッカーを解決してください。

## まとめと次のステップ

コード生成、テストと検証、プルリクエストの処理を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを学びました。
- 機能 PR の全体と検証の証拠を確認しました。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認しました。

次は[既存のキャンバスを使い、トリアージ用キャンバスを作成します][next-lesson]。エージェントと一緒に作業を確認、計画、視覚化する方法を学びます。

## リソース

- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
