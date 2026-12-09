---
title: "レッスン 8 - 機能 PR の作成とマージ"
description: "フィルタリング、instructions、スキル更新、QA プロフィール、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、スキルの更新、品質保証（QA）プロフィール、テストは 1 つのブランチに保存されています。これらをまとめて確認し、プルリクエストを作成します。スター評価のプルリクエストは自分でマージしましたが、今回は **Agent Merge** に残りのプロセスを任せます。

> [!NOTE]
> 通常、機能、instruction の更新、スキルの更新、QA エージェントは複数の PR に分けます。このワークショップでは、フィルタリングと品質ワークフロー全体を 1 回の会話とブランチにまとめ、すべてをこの PR に含めることで作業を簡略化しています。

このレッスンでは、次のことを行います。

- Agent Merge と、マージライフサイクルの自動化方法を理解する。
- 完全な機能変更と検証証跡を確認する。
- フィルタリング PR を作成する。
- レビュー後にのみ Agent Merge を有効化し、PR がマージされたことを確認する。

## シナリオ

フィルタリングワークフロー全体を通して、Copilot を使用して機能の計画、実装、検証を行いました。Tailspin Toys は、マージの承認を開発者が制御したまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** は、プルリクエストを完了するために必要な残りの作業を自動化します。有効化すると、Copilot は失敗した継続的インテグレーション（CI）チェックの修正、レビューコメントへの対応、必要に応じたリベースなど、PR をブロックしている項目を処理し、リポジトリで許可されている場合は GitHub の自動マージを有効化します。

これまで、マージは自分で **Merge pull request** を選択していました。Agent Merge にその責任を任せられます。Agent Merge を有効化する前に、作業を確認して準備が完了したことを判断してください。

## Agent Merge を使用して PR を管理する

作成したコードをすべて確認し、PR を作成して、残りのプロセスを Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. オプション一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドを使用して新しい PR を作成します。
5. `/pr agentmerge` を使用して Agent Merge を有効化します。
6. Copilot は PR の CI プロセスを監視します。すべて成功すると、マージを実行します。
7. 「PR #14 was squash-merged successfully」のような Copilot のメッセージが表示されることを確認します。

> [!IMPORTANT]
> Agent Merge は、必須レビュー、ブランチ保護、マージキュー、リポジトリ設定、権限不足を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合はレビュー済みのマージを手動で完了してください。

## まとめと次のステップ

コード生成、テストと検証、プルリクエスト処理など、開発プロセスの複数の部分を自動化しました。次の内容を確認しました。

- Agent Merge とマージライフサイクルの自動化方法。
- 完全な機能変更と検証証跡。
- フィルタリング PR の作成。
- レビュー後に Agent Merge を有効化し、PR がマージされたことの確認。

次に、コンテキスト、モデル、セッション共有、オプションのクラウド委任に使用できる、より便利な Copilot CLI のスラッシュコマンドを[確認します][next-lesson]。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
