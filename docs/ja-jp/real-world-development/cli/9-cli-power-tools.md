---
title: "レッスン 9 - GitHub Copilot CLI の slash command"
description: "コンテキストの管理、モデルの選択、セッションの共有、cloud agent への任意の委任に使える slash command を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI には、多くの slash command が用意されています。これらのコマンドを使うと、高度な機能、内部情報、追加の構成オプションを利用できます。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` を使いました。このレッスンでは、次の操作を行います。

- `/context` と `/compact` で、Copilot が会話のコンテキストを管理する方法を確認します。
- `/model` で、利用可能なモデルを確認します。
- `/share` でセッションをエクスポートまたは共有します。
- 並列作業、worktree、cloud agent への委任に使える任意のコマンドを確認します。

## シナリオ

CLI の基本的なワークフローを終えました。ここではコンテキストの管理、モデルの切り替え、セッションの共有、[Copilot cloud agent][about-cloud-agent]への任意の委任など、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

大きなタスクでは、モデルのコンテキストウィンドウの上限に近づくことがあります。Copilot CLI は必要に応じて会話を自動的に圧縮しますが、slash command で確認や圧縮もできます。

1. Codespace に戻り、リポジトリのルートから Copilot CLI を起動します。
2. `/context` を入力して、モデル、トークンの使用状況、システム指示、ツール、メッセージ、空き領域の内訳を確認します。
3. `/compact` を入力して会話を圧縮します。
4. もう一度 `/context` を実行して結果を比較します。会話が短い場合は、大きな違いが見られないことがあります。

> [!NOTE]
> Copilot CLI はコンテキストウィンドウが埋まると自動的に圧縮します。圧縮するタイミングを選ぶ場合は `/compact` を使います。関係のない別タスクを始める場合は `/clear` または `/new` で新しい会話を開始します。

## モデルを選ぶ

モデルごとに得意分野が異なります。Copilot CLI では、利用可能なモデルを確認して選択できます。

1. `/model` を入力します。
2. 利用可能なモデルと使用状況を確認します。
3. 現在のモデルを維持するか、別のモデルを選ぶか、<kbd>Esc</kbd> で一覧を閉じます。

## セッションを共有する

`/share` は、セッションを Markdown または HTML ファイルにエクスポートしたり、共有リンクや GitHub gist を作成したりできます。

1. `/help` を入力し、インストール済みバージョンで利用できる `/share` のオプションを確認します。
2. セッションを共有する場合は、目的に合った出力先を選びます。たとえば `/share file` はローカルに Markdown を出力します。
3. 送信または公開する前に内容をレビューします。エクスポートにはプロンプト、応答、プロジェクト情報が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容を公開しないでください。

## オプション: 作業を並行化または委任する

基本のワークショップはここで終了です。Copilot CLI には大きなタスク向けのコマンドもあります。

- `/fleet` は独立したサブタスクをサブエージェントに分配して並列実行できます。
- `/worktree` は別のタスク用に独立した Git worktree を作成できます。
- `/delegate` はタスクを Copilot cloud agent に送り、非同期で作業させたり、プルリクエストを作成させたりできます。

これらのコマンドを使うと、worktree やリモート作業が増えることがあるため、任意の演習です。範囲が明確な新しいタスクから始め、通常の手順で結果をレビューしてください。非同期エージェントについて詳しく知りたい場合は、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

このレッスンでは、次のことを行いました。

- `/context` と `/compact` で、Copilot がコンテキストを管理する方法を確認しました。
- `/model` で利用可能なモデルを確認しました。
- `/share` でセッションをエクスポートまたは共有できることを学びました。
- 並列作業、worktree、cloud agent への委任に使える任意のコマンドを確認しました。

Copilot CLI にはさらに多くの slash command があります。次は[学んだことを振り返り、今後の学習に向けたステップを確認します][next-lesson]。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
