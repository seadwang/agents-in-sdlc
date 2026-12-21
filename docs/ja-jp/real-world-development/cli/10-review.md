---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連の作業で GitHub Copilot CLI を使いました。具体的には、次の操作を行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、用意されたフィルターの Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルターの Issue から開始し、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム指示でエージェントを導きました。その後、既存の `quality-checks` スキルをカスタマイズし、ユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認しました。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーの証拠を評価しました。
- フィルター機能の変更全体をレビューし、フィルター PR のマージを Agent Merge に許可しました。
- slash command でコンテキスト、モデル、共有、任意のクラウド委任を確認しました。

## リリースした内容

このワークショップでは、更新済みの `main` からそれぞれ作成したブランチで 2 つの PR を完成させます。

1. **星評価**: 既存の `starRating` と、評価がない場合の状態をゲームカードに表示します。
2. **フィルター機能と品質確認**: フィルターを実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連テストを追加します。

ワークショップを簡潔に進めるため、フィルターの計画から PR 作成まで同じ会話とブランチを使いました。

## 検証方法の違い

自動テスト、自分で行うブラウザー確認、MCP 経由の Copilot によるブラウザー操作という複数の方法でコードを確認しました。`quality-checks` スキルはユニットテスト、lint、型チェックを実行し、指定した形式で結果を報告します。QA エージェントは要件とテスト範囲のレビューをこれらの結果に加えて報告します。

追加テストは実際の不足を埋めるためのものです。QA 実行時に追加テストが不要と判断される場合もあります。マージを許可する前にコードと証拠を確認し、変更後は影響する検証結果を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業結果を左右します。このワークショップでは指示を更新し、スキルをカスタマイズし、QA プロファイルを作成して、MCP サーバーを設定しました。指示は標準を示し、スキルは繰り返し作業をまとめ、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った **モードとモデル** を選びます。**Plan** は実装前に方針を検討するとき、**Interactive** は変更を確認しながら進めるとき、**Autopilot** は範囲が明確なタスクに適しています。単純な編集には高速なモデル、複雑な作業には高性能なモデルを選べます。

インフラストラクチャと同じく、コンテキストも重要です。何を、なぜ、どのように作るかを明確に伝えると、結果が変わります。

## さらに試す

- `/review` でコードレビューエージェントに変更を分析させます。
- `/rubber-duck` で問題を整理し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを委任します。

## 次のステップ

ツールの理解を深めるには、実際に使い続けてください。実務や趣味のコード、作りたいと思っていた小さなアプリなどで試し、チームで学んだことを共有しましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境での作業を比較する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
