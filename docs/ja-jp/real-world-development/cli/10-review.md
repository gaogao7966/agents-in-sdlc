---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI ワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

継続的な Tailspin Toys ワークフローで GitHub Copilot CLI を使用しました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、シード済みのフィルタリング Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト（PR）を手動でマージしました。
- フィルタリング Issue から開始し、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビューしました。
- カスタム instructions でエージェントを誘導し、既存の `quality-checks` スキルをカスタマイズしてユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol（MCP）サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- 要件、カバレッジ、スキルの結果、ブラウザーの証跡を評価する QA カスタムエージェントを作成して選択しました。
- 完全なフィルタリング変更をレビューし、フィルタリング PR に Agent Merge を承認しました。
- コンテキスト、モデル、共有、オプションのクラウド委任に使用するスラッシュコマンドを確認しました。

## 作成した成果

ワークショップには、更新された `main` からそれぞれ別のブランチに作成される 2 つの PR マイルストーンがあります。

1. **星評価:** ゲームカードに既存の `starRating` と明示的な未評価状態を表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instructions を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロフィールを作成し、関連テストを含めます。

フィルタリングの計画から PR の作成まで、同じ会話とブランチを使用しました。ワークショップを簡略化するため、これらの作業を 1 つの PR に統合しました。

## 検証の種類

コードを複数の方法で確認しました。自動テスト、ブラウザーでの直接確認、MCP を使用した Copilot のブラウザー確認です。`quality-checks` スキルはユニットテスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA はこれらの結果を要件とテストカバレッジのレビューと統合してから PR を作成しました。

追加するテストは、実際の不足を埋める必要があります。新しいテストが不要な QA 実行でも正しい場合があります。マージを承認する前にコードと証跡を確認し、変更後は影響を受ける証跡を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、その作業を左右します。このワークショップでは、instructions を更新し、スキルをカスタマイズし、QA プロフィールを作成し、MCP サーバーを設定しました。これらのカスタマイズは会話間で再利用し、チームのニーズに応じて調整してください。instructions は基準を定め、スキルは反復可能なタスクを記述し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて **モードとモデル** を選択します。構築前にアプローチを検討する場合は **Plan**、集中した変更で進行状況を確認する場合は **Interactive**、適切にスコープされたタスクには **Autopilot** を使用します。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選択します。

インフラと同じようにコンテキストも重要です。作成する内容、目的、方法を明確に記述すると、出力が大きく変わります。

## さらに確認する項目

主要なワークフローは完了しました。確認する価値のある CLI 機能をいくつか紹介します。

- `/review` を使用してコードレビューエージェントに変更を分析させる。
- `/rubber-duck` を使用して問題について対話し、別の視点を得る。
- `/fleet` を使用して独立したサブタスクを並行に調整する。
- `/worktree` を使用して個別タスクを分離する。
- `/delegate` を使用してタスクを Copilot cloud agent に送信する。

## 次のステップ

ツールを上達させる最善の方法は、継続して使用することです。本番コード、趣味のコード、長年構想しているのに着手していない小さなアプリに活用してください。チームで学習内容を共有し、チームメンバーから学びましょう。そして、いつものようにドキュメントを確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Conciergeシリーズ][foundry]に進んでください。環境を比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [プルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
