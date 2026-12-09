---
title: "演習 0: 準備"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、必要な準備を整える必要があります。Tailspin Toys リポジトリのコピーを作成し、instruction ファイルの編集と cloud agent が生成した作業のレビューに使用できる [Codespace][codespaces] を起動します。

## ラボリポジトリをセットアップする

作成するコードを保存するリポジトリのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれており、演習を進めながら使用します。

1. 新しいブラウザーウィンドウで、[Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボリポジトリページで **Use this template** ボタンを選択し、リポジトリのコピーを作成します。その後、**Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環としてワークショップを受講している場合は、メンターの指示に従ってください。それ以外の場合は、GitHub Copilot にアクセスできる組織に新しいリポジトリを作成できます。

    ![リポジトリテンプレート設定の入力](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス（**organization-or-user-name/repository-name**）をメモします。このラボで後ほど参照します。

## Codespace を作成する

次に、ラボ演習を完了するための Codespace を使用します。

[GitHub Codespaces][codespaces] は、ブラウザーでコードの作成、実行、デバッグを行えるクラウドベースの開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全な IDE を提供します。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

    ![新しい Codespace を作成する](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかりますが、すべてのサービスを手動でインストールするよりもずっと高速です。その間に、次の演習で利用する GitHub Copilot の機能を確認できます。

> [!CAUTION]
> Codespace は後の演習で使用します。今回はブラウザーのタブを開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] 内で実行できます。どちらもスムーズに利用するために必要な前提環境が整っています。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択します。VS Code が Codespace と同じ dev container をビルドします。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボリポジトリのコピーを作成し、Copilot cloud agent とともに作業する Codespace の作成も開始しました。

## 次のステップ

cloud agent が従うカスタム instructions を追加します。[演習 1: カスタム instructions][next-lesson] に進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使ってみる][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
