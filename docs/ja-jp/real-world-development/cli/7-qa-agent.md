---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "Issue 要件、quality-checks スキル、Playwright MCP を組み合わせた QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCPでブラウザーからフィルタリングを確認しました。ここでは、明確に定義された QA プロセスを持つカスタムエージェントにこれらの機能を統合します。

このレッスンでは、次のことを行います。

- カスタムエージェントが instructions、スキル、MCPツールをどのように連携させるかを理解する。
- 再利用可能な品質保証プロファイルを作成して確認する。
- QA エージェントを選択し、フィルタリング Issue に対する結果を確認する。

## シナリオ

Tailspin Toys は、プルリクエスト（PR）を作成する前に要件、コード品質、自動チェック、テストカバレッジ、ブラウザー動作を一貫してレビューしたいと考えています。カスタムエージェントは QA プロセスを調整し、再利用可能なレポートを提供できます。

## カスタムエージェントとは

カスタムエージェントは、Markdown プロファイルで定義する Copilot の専門バージョンです。プロファイルには目的、instructions、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLIで選択します。

これまで使用したカスタマイズには異なる役割があります。リポジトリ instructions はチーム基準を記述します。`quality-checks` スキルは反復可能なチェックをまとめます。Playwright MCP はブラウザーツールを提供します。QA プロファイルは Copilot に、これらの機能を使用して要件を評価し、結果を報告する方法を指示します。既存機能を置き換えるものでも、別の会話を必要とするものでもありません。

## QA プロファイルを作成する

機能 PR を作成する前に、再利用可能な QA プロファイルを作成します。プロファイルには QA が実行するチェックと遵守すべき境界を定義します。

1. Codespace に戻り、フィルタリング会話が Interactive モードであることを確認します。
2. デフォルトエージェントに新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロフィールを確認する

新しいエージェントを使用する前に、プロファイルを確認し、Copilot が意図した QA ワークフローと境界を記録したことを確認します。これにより、機能を検証するだけなのに不完全または広すぎるエージェントが変更を加えるのを防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須、`name` は任意ですが、指定するとエージェントに明確な表示名を付けられます。
3. プロファイル instructions を読み、QA が要件から始まり、リポジトリ instructions に従い、`quality-checks` スキルを実行し、Playwright MCP を使用することを確認します。
4. QA が証跡を提示し、実装コード変更前に確認を求め、コミットや PR 作成を行わないことを確認します。
5. これらの責任または境界が不足している場合は、続行前にデフォルトエージェントへ修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクトエージェントを読み込みます。プロファイル作成後に同じフィルタリング会話を再開し、QA を選択して、Issue と計画判断をコンテキストに利用できるようにします。

1. 次のプロンプトでエージェントを有効化します。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりの場合、利用可能エージェントの一覧に表示されないことがあります。エージェントは存在するので、上記のコマンドで有効化できます。

2. 次のプロンプトを使用して QA エージェントに機能レビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 完了後に提示されたレポートを確認します。

## まとめと次のステップ

再利用可能な専門的役割をワークフローに追加し、その作業を確認しました。このレッスンでは、次のことを行いました。

- カスタムエージェントが instructions、スキル、MCPツールを連携させる仕組みを理解しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QA エージェントを選択し、フィルタリング Issue に対する結果を確認しました。

実装、スキル更新、QA プロフィール、テスト、検証レポートをレビュー可能な状態にできました。次は、これらを機能 PR に統合し、[Agent Merge を使用します][next-lesson]。

## リソース

- [Copilot CLI 用カスタムエージェントを作成する][create-agents]
- [カスタムエージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
