---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置き、指示、ベストプラクティス、コードパターン、専門知識を指定します。チームの知識を、アクセシビリティ、セキュリティ、テストなどの再利用可能なエージェントとして共有できます。

プロジェクト内の `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルでエージェントを定義します。各ファイルには、少なくとも `name` と `description` の YAML frontmatter を記述し、その後に動作、専門性、指示を記述するプロンプトを続けます。

### カスタムエージェントとエージェントスキルの違い

カスタムエージェントは作業を行う担当者、スキルは作業に使うツールと考えると区別しやすくなります。カスタムエージェントには独自のコンテキストウィンドウがあり、スキルや他のエージェントを調整できます。この演習では、アクセシビリティエージェントがサイトをレビューし、プルリクエストワークフローやテスト管理のスキルを利用できます。

> [!NOTE]
> カスタムエージェントの作成に唯一の正解はありません。プロジェクトやシナリオに合わせて、試行と改善を繰り返してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

カスタムエージェントについて、次の内容を確認します。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスクの割り当て方。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず誰もが利用できるクラウドファンディングプラットフォームを目指しています。現在のダークテーマはテキストと背景のコントラストが足りず、読みにくいというフィードバックがありました。デザインチームは、利用者が切り替えられる高コントラストモードを求めています。アクセシビリティエージェントを使って機能を実装します。

## アクセシビリティエージェントを確認する

すでに用意されているエージェントが Copilot をどう導くか確認します。

1. Codespace で `.github/agents/accessibility.md` を開きます。
2. `name` と `description` の YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` を含む frontmatter が必要です。

3. アクセシブルな Web サイトを生成する際の責任、ベストプラクティス、HTML/CSS/JavaScript のコード例、よくある問題を読みます。

## Issue を作成して割り当てる

1. Codespace のターミナルで `main` からアクセシビリティ作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. リポジトリの **Issues** タブで **New issue**、**Blank issue** を選びます。
3. タイトルを `Add high contrast mode to website` にします。説明には次を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

4. **Create** を選び、**Assign to Copilot** ダイアログで **Accessibility agent** を選択して **Assign** を選びます。

![カスタムエージェントと Accessibility が選択された cloud agent 割り当て画面のスクリーンショット](../../../_images/ex5-select-custom-agent.png)

Copilot はバックグラウンドで作業を始めます。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に合わせた専門的な AI アシスタントである [カスタムエージェント][custom-agents]について学びました。カスタムエージェントを使うと、チームの専門知識や標準を再利用可能なエージェントに反映し、Copilot が特定の作業をより効果的に行えるようにできます。

次の内容を確認しました。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスクの割り当て方。

Copilot が高コントラストモードの実装に取り組んでいる間に、次は Mission Control から[エージェントセッションを監視して方向付けます][next-lesson]。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使う準備][org-custom-agents]
- [エンタープライズでカスタムエージェントを使う準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
