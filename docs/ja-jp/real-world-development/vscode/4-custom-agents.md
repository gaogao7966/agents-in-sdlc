---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定タスクや領域向けに調整された専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに markdown ファイルを定義することで、特定の作業をより効果的に実行できる instructions、ベストプラクティス、コーディングパターン、ドメイン固有の知識を Copilot に提供できます。チームは専門知識を再利用可能なエージェントとしてコード化できます。たとえば、[WCAG][wcag]準拠を強制するアクセシビリティエージェント、セキュアコーディングを実行するセキュリティエージェント、一貫したテストパターンを維持するテストエージェントです。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` にある markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、そのエージェントの動作、専門知識、instructions を定義する Markdown プロンプトがあります。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]には論理的な重複があります。どちらも主に markdown ファイルで定義され、AI に操作方法を指示します。役割を分ける簡潔な方法は、**カスタムエージェント**を作業者、**スキル**をツールと考えることです。

カスタムエージェントは独自のコンテキストウィンドウを持ち、作業の一環としてスキルや他のエージェントの調整を行います。このラボでは、アクセシビリティカスタムエージェントがアクセシビリティガイドラインに照らしてサイトを確認・更新します。その際、プルリクエストワークフロースキルやテストを実行・管理するスキルなどを呼び出す場合があります。

> [!NOTE]
> カスタムエージェントには唯一の正しい作成方法はありません。AI と同様に、テストと反復により環境とシナリオに合った方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みに関係なく、すべてのユーザーがクラウドファンディングプラットフォームを利用できるように取り組んでいます。最近のフィードバックでは、テキストと背景色のコントラストが不足しているため、現在のダークテーマが読みにくいという指摘がありました。このアクセシビリティ課題に対して、デザインチームはユーザーがオン・オフできるハイコントラストモードの実装を要望しています。

アクセシビリティは重要なため、できるだけ迅速に実装する必要があります。カスタムエージェントを使用して機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティカスタムエージェントを確認する。
- Copilot Chat でアクセシビリティエージェントを使用してハイコントラストモードを実装する。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに用意されています。内容を確認して、Copilot をどのように誘導するか理解します。

Codespace に戻り、ターミナルを開いてアクセシビリティ作業用に `main` から新しいブランチへ切り替えます（演習 3 のフィルタリング PRとは分けて管理します）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントでは、`name` と `description` を含む frontmatter が必須です。

3. 続くセクションを確認し、次の内容を把握します。
   - アクセシブルな Web サイト生成時の主要責任。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScriptのコード例。
   - よくある落とし穴と誤りの一覧。

## Copilot Chatでカスタムエージェントを使用する

VS Code は `.github/agents`で定義されたすべてのカスタムエージェントを、Copilot Chat ビュー下部のエージェントドロップダウンに表示します。カスタムエージェントを選択すると、そのエージェントの instructions とツールにチャットセッションを限定できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を開始する前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な箇所は各手順で指定します。

1. まだ選択していない場合は、チャットビューのエージェントドロップダウンから **Agent** を選択します。

   ![チャットビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. チャットビュー下部のエージェントドロップダウンを選択します（現在のエージェント名が表示されます。既定は **default**）。
3. 利用可能なエージェント一覧から **Accessibility agent** を選択します。
4. アクセシビリティエージェントに次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が作業を開始し、コードベースを調査して変更案を提示し、プロジェクトファイルを編集します。各編集はチャット内にファイルパスと確認可能な差分とともに表示されます。
6. 編集が反映されると、**Files changed** インジケーターが更新され、エージェントが変更した作業セットを確認できます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot はリポジトリに実際の変更を加えます。Astro コンポーネント、CSS、関連テストなどの既存ファイルを編集します。

次の演習では、この進行中の作業を確認して操作します。

## まとめと次のステップ

このレッスンでは、GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントは特定タスクや領域向けの専門 AI アシスタントです。チームの専門知識と基準を再利用可能なエージェントとしてコード化し、Copilot の作業を特定の方法へ誘導できます。

- カスタムエージェントの定義方法。
- Copilot Chat のエージェントモードでカスタムエージェントを使用する方法。

次は、同じセッションにライトモード切り替えを追加しながら、[エージェントの作業を監視して操作][next-lesson]します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの設定][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP で機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
