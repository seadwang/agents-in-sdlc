---
title: "レッスン 3 - エージェントモード: Plan と Autopilot"
description: "Plan で方針を確認し、Autopilot で Issue に基づくフィルターを構築して、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

最初の小さな機能を追加しました。より大きな変更には、さらにしっかりしたプロセスが必要です。GitHub Copilot CLI は既存の開発フローに沿って作業できます。このレッスンでは、Issue から機能を実装し、コードの有効性と動作を確認し、プロジェクトにマージするまでのエージェント主導の開発プロセスを始めます。

> [!NOTE]
> 機能開発を続ける間は、同じ会話とブランチを使います。通常、異なるファイル種別の作業ではブランチや PR を分けますが、ここでは主な概念に集中するため手順を簡略化しています。

このレッスンでは、次の操作を行います。

- GitHub Issue から Copilot の会話を開始します。
- Plan モードで要件を決めます。
- Autopilot モードで機能を実装します。
- コードをレビューします。
- 転送されたブラウザーで手動検証します。

この機能開発を続けながら、リポジトリの指示を更新し、既存の `quality-checks` スキルをカスタマイズし、MCP による検証を追加して QA エージェントを作成し、機能の PR を開きます。

## シナリオ

Tailspin Toys のカタログが増えているため、利用者がカテゴリとパブリッシャーでゲームを絞り込めるようにします。バックログの Issue には機能が記載されていますが、カテゴリを組み合わせる方法など、実装前に合意すべき詳細もあります。Plan モードで要件を決め、範囲を明確にしてから Autopilot に実装を許可します。

## 背景

AI コーディングエージェントを開発に取り入れても、基本的な工程は変わりません。一般的な流れは次のとおりです。

1. 作業内容を記述した Issue から始めます。
2. 実装する内容を計画します。
3. コードを作成してレビューします。
4. テストを実行して検証します。
5. 新機能を手動で確認します。
6. プルリクエスト (PR) を作成します。
7. コードレビューと継続的インテグレーションが成功したら、変更をマージします。

> [!NOTE]
> 詳細な手順はチームや組織によって異なりますが、多くの場合は上記の流れを基本にしています。

この標準的な進め方に従うと、AI が生成したコードが要件を満たし、手作業で書いたコードと同じレビューと検証を受けていることを確認できます。

## 会話モード

**会話モード**はエージェントに許可する自律性を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> でモードを切り替えます。

- **Interactive**: エージェントが変更を提案し、次の操作の前にユーザーの入力を待ちます。
- **Plan**: エージェントが先に計画を作成します。プロジェクトファイルは編集できません。
- **Autopilot**: エージェントがコードを書き、テストを実行し、タスクが完了するまで反復します。

最初に Plan モードで計画を確認し、その後 Autopilot で実装します。

## Issue から開始する

1. Codespace に戻ります。停止している場合は再起動してください。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルター作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** というタイトルの Issue を選びます。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトに `#7` (または同様の番号) が追加されます。`#` を使うと、GitHub 上の Issue やプルリクエスト (PR) をコンテキストに含められます。

## フィルター機能を計画する

計画を立てると、Copilot に実装を任せる前に機能やタスクの進め方を決められます。複雑な作業では特に重要です。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替え、プロンプト下のモード表示が **Plan** になっていることを確認します。
2. 先ほど追加した Issue の後ろに、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調査し、最適な実装方法を検討します。

3. フィルターの動作について質問されたら、希望する仕様に基づいて回答します。正解はありません。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して展開します。
5. 計画を上下にスクロールして確認します。
6. 計画の内容が決定事項と異なる場合は、Copilot に修正を依頼します。

## Autopilot を承認する

計画を確認したら、Autopilot を使って実装します。Autopilot はタスクが完了したと判断するまで処理を反復します。

1. **Accept plan and build on autopilot (recommended)** またはインストール済みバージョンで同様のラベルの項目を選択します。
2. プロンプト下のモード表示が **Autopilot** になっていることを確認します。
3. Copilot が計画に沿ってコードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認すると実装がすぐに始まる場合があるため、先に計画を確認してください。依存関係が不足している場合やポートが競合する場合は、チェック完了とみなす前にセットアップを修正します。

## 実装をレビューして検証する

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替えます。モード表示が **Plan** または **Autopilot** でないことを確認します。
2. `/diff` を入力し、フィルター機能とテストを確認します。
3. Issue と、計画時に決めた内容に照らして変更をレビューします。
4. レビューが終わったら <kbd>Esc</kbd> で差分表示を終了します。
5. プロジェクトのチェック結果を確認し、失敗があれば修正を依頼します。

## 新機能を確認する

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces でポート `4321` が利用可能になったら **Open in Browser** を選択します。
3. 計画で決めたカテゴリ、パブリッシャー、組み合わせのフィルターを試します。
4. リセットと結果が空の場合の動作が、Issue と決定内容に合っていることを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## まとめと次のステップ

複数の会話モードを使って機能を構築し、レビューしました。このレッスンでは、次の操作を行いました。

- GitHub Issue から Copilot の会話を開始しました。
- Plan モードで要件を決めました。
- Autopilot モードで機能を実装しました。
- コードをレビューしました。
- 転送されたブラウザーで機能を手動で検証しました。

次は[カスタム指示を使って、コードが文書化された慣行に従うようにします][next-lesson]。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンドリファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
