---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、Tailspin Toys リポジトリのコピーと作業用 [Codespace][codespaces] を準備し、エディターで GitHub Copilot Chat が使えることを確認します。

## 演習用リポジトリをセットアップする

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. **Use this template**、**Create a new repository** の順に選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft のイベントで参加している場合は、メンターの案内に従います。それ以外の場合は、GitHub Copilot を利用できる組織にリポジトリを作成します。

    ![リポジトリテンプレートの設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス (**organization-or-user-name/repository-name**) を控えます。

> [!NOTE]
> **バックログの準備は完了しています**
>
> テンプレートからリポジトリを作成すると、演習で使う GitHub Issue のバックログも自動的に作成されます。自分で Issue を作成する必要はありません。

## Codespace を作成する

[GitHub Codespaces][codespaces] は、ブラウザーでコードを記述、実行、デバッグできるクラウド開発環境です。

1. 作成したリポジトリを開きます。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する画面](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選び、**+** ボタンを選択します。

    ![新しい Codespace を作成する画面](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかりますが、サービスを手動でインストールするよりも早く完了します。その間に GitHub Copilot の他の機能を確認してみましょう。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] で実行できます。ローカルで作業する場合は、リポジトリを VS Code で開き、表示されたら **Reopen in Container** を選択します。

> [!IMPORTANT]
> 後の演習でもこの Codespace に戻ります。今はブラウザーのタブで開いたままにしてください。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat とエージェントモードを使う

VS Code のエージェントモードを使うには、IDE に GitHub Copilot Chat 拡張機能が必要です。Codespace では通常、すでにインストールされています。

> [!TIP]
> GitHub Copilot Chat 拡張機能がインストールされていない場合は、[Visual Studio Code Marketplace][copilot-chat-extension] からインストールします。または VS Code の Extensions ビューで **GitHub Copilot Chat** を検索し、**Install** を選択します。

拡張機能をインストールしたら、利用開始のため GitHub アカウントで認証が必要な場合があります。

1. Codespace に戻ります。
2. エディター右側に Copilot Chat が表示されていない場合は、上部の **Copilot Chat** アイコンを選択します。
3. Copilot Chat に `Hello world` などのメッセージを入力して <kbd>Enter</kbd> を押します。
4. サインインを求められた場合は、案内に従って認証します。

![Copilot Chat の認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

## まとめ

演習用リポジトリのコピーを作成し、コード作業で使う Codespace の準備を始めました。また、Copilot Chat の認証と起動を確認しました。

## 次のステップ

Copilot を使い始めましょう。[演習 1 - カスタム指示][next-lesson]に進み、Copilot にプロジェクトの慣行を伝えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces のクイックスタート][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
