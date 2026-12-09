---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定タスクや領域向けに調整された専門 AI アシスタントを作成できます。リポジトリの `.github/agents`フォルダーに markdown ファイルを定義することで、特定の作業をより効果的に実行できる instructions、ベストプラクティス、コーディングパターン、ドメイン固有の知識を Copilot に提供できます。チームは専門知識を再利用可能なエージェントとしてコード化できます。[WCAG][wcag]準拠を強制するアクセシビリティエージェント、セキュアコーディングを実行するセキュリティエージェント、一貫したテストパターンを維持するテストエージェントなどがあります。

カスタムエージェントは、プロジェクトの `.github/agents`フォルダーまたはグローバルな `~/.copilot/agents`にある markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門知識、instructions を定義する markdown プロンプトがあります。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]には論理的な重複があります。どちらも主に markdown ファイルで定義され、AI に操作方法を指示します。役割を分ける簡潔な方法は、**カスタムエージェント**を作業者、**スキル**をツールと考えることです。

カスタムエージェントは独自のコンテキストウィンドウを持ち、作業の一環としてスキルや他のエージェントの調整を行います。このラボでは、アクセシビリティカスタムエージェントがアクセシビリティガイドラインに照らしてサイトを確認・更新し、その過程でプルリクエストワークフロースキルやテストを実行・管理するスキルを呼び出す場合があります。

> [!NOTE]
> カスタムエージェントには唯一の正しい作成方法はありません。AI と同様に、テストと反復によって環境やシナリオに合った方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

カスタムエージェントで次のことを確認します。

- カスタムエージェントの定義方法。
- カスタムエージェントへタスクを割り当てる方法。

## シナリオ

Tailspin Toys は、視覚能力や好みに関係なく、すべてのユーザーがクラウドファンディングプラットフォームを利用できるように取り組んでいます。最近のフィードバックでは、テキストと背景色のコントラスト不足により、現在のダークテーマが読みにくいという指摘がありました。デザインチームは、ユーザーがオン・オフできるハイコントラストモードの実装を要望しています。

アクセシビリティは重要なため、できるだけ迅速に実装する必要があります。カスタムエージェントを使用して機能を生成します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに作成されています。内容を確認して、Copilot をどのように誘導するか理解します。

Codespaceに戻り、アクセシビリティカスタムエージェントファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description`フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントでは `name` と `description`を含む frontmatter が必須です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイトを生成する際の主要責任。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScriptのコード例。
   - よくある落とし穴と誤りの一覧。

## Issue を作成して割り当てる

Mission control は、環境内のすべてのエージェントを操作する中心的な場所です。Copilot cloud agent にタスクを割り当て、タスクを監視し、作業を切り替えて追加ガイダンスを提供できます。ハイコントラストモード作成タスクを割り当てます。

1. リポジトリに移動します。
2. Issues タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** を `Add high contrast mode to website` に設定します。
6. **Description** を次に設定します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して Issueを作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。
9. カスタムエージェント一覧から **Accessibility agent** を選択します。

    ![カスタムエージェントとアクセシビリティを強調した cloud agent 割り当てスクリーンショット](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクの作業を開始します。

## まとめと次のステップ

このレッスンでは、特定タスクと領域向けに調整された専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントを使用すると、チームの専門知識と基準を再利用可能なエージェントとしてコード化し、特定の作業をより効果的に実行できます。

- カスタムエージェントの定義方法。
- タスクをカスタムエージェントに割り当てる方法。

Copilot がハイコントラストモードの実装作業を進める間、mission controlから[エージェントセッションの監視と操作][next-lesson]へ進みます。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使用する準備][org-custom-agents]
- [企業でカスタムエージェントを使用する準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
