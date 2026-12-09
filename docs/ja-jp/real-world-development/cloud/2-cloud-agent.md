---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム instructions][previous-lesson] |
|:--|

技術的負債に苦労していない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、時間不足でバックログに残っている機能要望が考えられます。GitHub Copilot の cloud agent は、コード更新や機能追加などのタスクを自律的に実行します。エージェントが作業を完了すると、人間の開発者がレビューできるドラフト PR を生成します。これにより、面倒な作業を委任し、開発プロセスを加速して、開発者はより大きな課題に集中できます。

Copilot cloud agentで次のことを確認します。

- コード生成の環境をカスタマイズする。
- 操作が安全に実行されることを確認する。
- 明確にスコープされた Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイト作成に雇われた請負業者がドキュメントを理想的な状態に残さず、実質的に欠落させました。最初のステップとして、アプリケーションのすべてのエクスポートされた関数に TSDoc doc コメントを追加したいと考えています。

また、デザインチームはゲーム発見機能の改善準備ができています。各ゲームの詳細ページに関連ゲーム（同じカテゴリの他タイトル）を表示し、閲覧を継続できるようにします。洗練された実装は不要で、UX の受入テストに使用できる実装を求めています。これは現在ブロッカーですが、より優先度の高い Issueもあります。

これらは優先度を下げられがちなタスクで、Copilot cloud agentに割り当てるのに適しています。cloud agent は非同期で作業し、開発者は他のタスクに集中できます。Copilot の作業を確認し、すべてが期待通りか検証します。

## GitHub Copilot cloud agent を紹介する

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者とほぼ同じ方法でバックグラウンド作業を実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など複数の方法で利用できます。割り当て後、進行状況を追跡するドラフトプルリクエストを作成し、環境をセットアップして作業を開始します。作業中または完了後にセッションを確認できます。提案された解決策のレビュー準備が整うと、プルリクエストでユーザーに通知します。

## 適切にスコープされた instructions の重要性

GitHub Copilot に魔法はありません。考える必要があります。一見単純な操作でも、詳細を掘り下げると複雑になるため、[Copilot cloud agentのタスクスコープには注意][cloud-agent-best-practices]してください。AI ペアプログラマーとして扱い、段階的に作業し、学習し、実験し、状況に応じて調整します。生成 AI が加わってもソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム instructions

前の演習ではカスタム instructions と Copilotへの影響を紹介しました。カスタム instructions のハンズオンを完了している場合は `.github/copilot-instructions.md` を確認済みです。未完了の場合は、作業割り当て前に簡単に確認してください。Copilot cloud agent に作業を割り当てる前に、リポジトリに含まれる instruction ファイルを読み取り専用で確認し、後で影響を見つけられるようにします。

リポジトリまたは Codespaceで次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript規約と TSDoc doc コメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter が instructions を `**/*.test.ts` ファイルにスコープすることを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てるとき、生成プルリクエストで TSDoc doc コメント、TypeScript規約、コメントヘッダーがどのように適用されるか確認してください。後の演習で再度説明します。

## Copilot cloud agentの開発環境をセットアップする

作成者が誰であっても、コード作成には通常特定の環境とセットアップスクリプトが必要です。タスクを Copilot に割り当てる場合も同様で、SWE と同様に作業します。

cloud agent は作業環境に [GitHub Actions][github-actions]を使用します。[特別なセットアップワークフロー][setup-workflow]を作成し、`.github/workflows/copilot-setup-steps.yml`で設定することで、作業開始前に環境をカスタマイズできます。このワークフローにより、必要な開発ツールと依存関係へアクセスできます。ラボでは事前設定済みで、Node.js、プロジェクト依存関係、エンドツーエンドテスト用ブラウザーバイナリ、単一の Astro アプリ用に移行・シード済みの SQLite データベースへアクセスできます。

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

これは通常の GitHub ワークフローに見えますが、重要なポイントがあります。

- `copilot-setup-steps`という単一ジョブを含みます。
- このジョブは、Copilot が PR の作業を開始する前に GitHub Actionsで実行されます。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブから手動実行できます。Copilot実行を待たずにワークフローの成功をテストできます。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古いか存在しません。これは対処されない技術的負債であり、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。幸い、Copilot はドキュメント作成に優れており、これは Copilot cloud agentに割り当てるのに最適です。バックグラウンドで必要なドキュメントを生成します。後の演習で作業をレビューします。

1. 新しいブラウザータブで github.comのリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して Issue作成ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** を `Code lacks documentation` に設定します。
6. **Description** を次に設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issueを作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![Issueを Copilot に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot 割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく生成された PR（タイトルは `[WIP]: Code lacks documentation` など）を開きます。一覧に新しい PR が表示されない場合は、しばらく待ってブラウザーを更新してください。
12. 数分後、Copilot が TODO リストを作成します。

> [!NOTE]
> PR に Copilot の TODO リストが表示されるまで数分かかる場合があります。Copilot は環境（前述のワークフローの実行）を作成し、プロジェクトを分析し、問題解決の最適な方法を決定します。

13. 一覧と実行予定タスクを確認します。
14. プルリクエストタイムラインをスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** を選択します。

  ![Copilot セッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターが表示されるまでブラウザーの更新が必要な場合があります。

16. ライブセッションをスクロールして Copilot が問題を解決する様子を確認します。コード調査、状態理解、考慮事項の判断、コード作成を行います。

作業には数分かかります。Copilot cloud agent の主な目的は、タスクを非同期で実行し、開発者が他の作業に集中できるようにすることです。別のタスクを割り当てる一方で、アプリへ機能を追加するコード作成にも注力できます。

## ゲーム詳細ページに関連ゲームセクションを追加する

Copilot cloud agent の利点は、開発者が一組のタスクに集中する間、エージェントが別のタスクを処理できることです。デザインチーム向けに関連ゲームセクションを追加しても時間がかからないかもしれませんが、その時間を別のタスクに使える可能性があります。Copilot cloud agent に割り当てましょう。

1. github.comのリポジトリへ戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** を `Show related games on the game details page` に設定します。
6. **Description** を次に設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issueを作成します。
8. 右側で **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![Issueを Copilot に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

最初のコメントに Copilot の作業中を示す 👀 が表示されます。

![Copilot の作業中を示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2 番目のリクエストを作業します。cloud agent は SWE と同様に動作するため、常時監視する必要はなく、完了後にレビューします。ここではカスタムエージェントの作成と使用へ進みます。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents]を確認しました。cloud agent に Issue を割り当てると、Copilot が非同期で作業します。技術的負債への対応、新機能作成、フレームワーク移行支援に利用できます。

確認したコンセプトは次のとおりです。

- コード生成環境をカスタマイズする。
- 操作を安全に実行する。
- Issue のスコープを明確にする重要性。
- Issue を Copilot に割り当てる。

cloud agent がバックグラウンドで作業する間、カスタムエージェントの作成と使用へ進みます。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム instructions を利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
