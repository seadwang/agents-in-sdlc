---
title: "レッスン 4 - カスタム指示で Copilot を導く"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。作業方法に決まりがある場合は、Copilot が参照できるように指示を用意します。[指示ファイル][instruction-files]を使うと、望むコードの内容だけでなく、その構成方法も伝えられます。フィルター機能を実装したので、Copilot が使用した指示を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次の操作を行います。

- リポジトリの指示とパスに応じた指示ファイルがエージェントに適用される方法を確認します。
- コーディング標準が守られるように指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys では、次の開発ガイドラインを採用しています。

- コメントはコードの言い換えではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポートされた関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を追加します。`db` 引数を注入する場合は、そのことも記述します。
- 再利用可能な Astro コンポーネントでは `Props` の契約を説明し、関連するコードを変更した場合はコメントも更新します。
- 既存の書式と lint のガイダンスを維持します。

指示ファイルにこれらの慣行を記述し、Copilot がそれに沿って作業できるようにします。

## 指示ファイル

カスタム指示は、コーディングスタイルなどのコンテキストを Copilot に伝え、より適切な提案を得るために使います。リポジトリ全体に適用する指示と、特定のファイル種別やタスクに適用する指示を設定できます。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストに送るプロジェクト全体向けの指示ファイルです。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスクに向けたガイドラインを指定します。

> [!NOTE]
> その他の指示形式と対応状況は環境によって異なります。利用する形式を決める前に、[カスタム指示の対応リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示を確認する

スターター プロジェクトには、すでに複数の指示ファイルがあります。変更を加える前に内容を確認します。

1. Codespace に戻ります。
2. Codespaces エディターで `.github/copilot-instructions.md` を開きます。ターミナルではなくエディターで開いてください。
3. プロジェクト概要とコーディングガイダンスを確認します。この指示は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` を開き、Astro、Drizzle データ層、テストなどの指示ファイルを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が適用対象のファイルを決める glob であることを確認します。
6. `.github/instructions/drizzle.instructions.md` から他の指示ファイルやプロジェクト内ファイルへのリンクを確認します。指示を小さく再利用可能なファイルに分け、参考例も示せます。

## チームの方針に合わせて指示を更新する

既存の指示には、生成する TypeScript の TSDoc コメントに関するルールがありません。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクション (27 行目付近) を開きます。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。フィルター機能のコンテキストを保ったまま新しい指示を読み込むため、会話を終了して再開します。

1. フィルターの会話が開いている場合は `/exit` で終了します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリルートで、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合はフィルターの会話を選び、`game-filters-cli` ブランチに切り替わっていることを確認します。
3. 次のプロンプトを送信して、更新したガイダンスを適用します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。追加された TSDoc コメントがコードの内容を正確に説明していることを確認してください。

## まとめと次のステップ

Copilot CLI が指示ファイルからコンテキストを得る方法を確認し、新しい標準を機能に適用しました。このレッスンでは、次の操作を行いました。

- リポジトリの指示とパスに応じた指示ファイルがエージェントに伝わる仕組みを確認しました。
- コーディング標準に従うよう指示ファイルを更新しました。
- 指示ファイルがコードに与える影響を確認しました。

次は[再利用可能な quality-checks スキルをカスタマイズして実行します][next-lesson]。

## リソース

- [Copilot CLI にカスタム指示を追加する][instruction-files]
- [カスタム指示の対応状況][custom-instructions-support]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
