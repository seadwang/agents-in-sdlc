---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザー体験の改善と機能追加のため、Copilot cloud agent に複数のタスクを依頼しました。cloud agent は自律的に非同期で動作しますが、進行中の作業を監視することも重要です。

GitHub.com の[agents ページ][agents-page]では、オープンなプルリクエスト (PR) があるエージェントのタスクを確認できます。処理内容を調べ、進行中のセッションに追加の指示を送れます。

このレッスンでは、agents ページでタスクを監視し、実行中のセッションに追加機能を依頼します。

## シナリオ

高コントラストモードを作成するよう依頼した後、チームはライトモードも必要だと気づきました。同じスタイル変更と切り替え UI の作業が進んでいるため、セッションを案内して両方のモードを追加します。

## cloud agent のタスクを確認する

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン領域と左側の一覧に、割り当てたタスクが表示されていることを確認します。たとえば、次のタスクが表示されます。
   - コードのドキュメントを追加する。
   - ゲームを変更する API を生成する。
   - Web サイトに高コントラストモードを追加する。
3. 実行中のタスクを選択し、Copilot が実行した手順を確認します。たとえば、次のような手順があります。
   - リポジトリからコードをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するために、さまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側の PR パネルで、PR と変更されたファイルを確認します。

## cloud agent に追加の指示を送る

1. 高コントラストモードのセッションを選択します。表示名はセッションの状態によって異なる場合があります。

    ![ミッションコントロールのアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セッションのセットアップが完了し、作業が始まるまで数分間確認します。Copilot のメッセージで作業開始を確認できます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

    ![Copilot が作業中のセッションに指示するダイアログを示すスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して送信します。
5. Copilot が指示を受け取り、作業に加えたことを確認します。

## Copilot に作業を続けてもらう

Copilot は現在のステップを完了してから、ライトモードの依頼を反映します。完了するまで数分かかることがあります。

## まとめと次のステップ

このレッスンでは、cloud agent タスクの監視と案内を行う中心的な場所である Copilot agents ページを確認しました。進行中と完了済みのタスクを追跡し、作業をレビューし、実行中のタスクの範囲を変更したりガイダンスを追加したりできます。

- ミッションコントロールとして agents ページを使い、cloud agent のタスクを監視しました。
- 進行中のセッションに追加の機能を依頼しました。

アクセシビリティ機能を Copilot が完成させている間に、次は [Copilot が作成した PR を反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
