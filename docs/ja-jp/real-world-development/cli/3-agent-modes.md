---
title: "レッスン 3 - エージェントモード：Plan と Autopilot"
description: "Plan モードでアプローチを合意し、Autopilot モードでフィルタリングを構築し、Interactive モードで結果を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

最初に小規模な機能をプロジェクトへ追加しました。規模の大きい変更には、より堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存ワークフローに合わせて動作し、適切なものを適切な方法で構築できるよう設計されています。ここでは、Issue を使用して新機能を作成し、コードの妥当性、機能の動作、マージの成功を確認する、典型的なエージェント駆動開発プロセスを複数のレッスンで実践します。

> [!NOTE]
> 機能ワークフロー全体で、同じ会話とブランチを継続して使用します。通常はファイルタイプごとに異なるブランチまたは PR を使用しますが、ここでは主要なコンセプトに集中できるよう、簡略化しています。

このレッスンでは、次のことを行います。

- GitHub Issue から新しい Copilot 会話を開始する。
- Plan モードで要件を定義する。
- Autopilot モードで新機能を実装する。
- コードを確認する。
- 転送されたブラウザーで機能を手動確認する。

機能を拡張する際は、リポジトリ instructions の更新、既存の `quality-checks` スキルのカスタマイズ、MCP 検証、QA エージェントの作成、機能 PR の作成を行います。

## シナリオ

Tailspin Toys のカタログは拡大しており、訪問者はカテゴリと出版社でゲームを絞り込む必要があります。バックログの Issue に機能は記載されていますが、カテゴリの組み合わせ方法など、コーディング前に合意すべき詳細があります。Plan モードを使用して判断を確定し、Autopilot モードで範囲を制限した実装を承認します。

## 背景

AI コーディングエージェントを開発フローに導入しても、基本は変わりません。むしろ、さらに重要になります。ほとんどの開発者は次のような流れに従います。

1. 実行内容を記載した Issue を作成する。
2. 作成する内容の計画を立てる。
3. コードを作成して確認する。
4. テストを実行してコードを検証する。
5. 新機能を手動で検証する。
6. プルリクエスト（PR）を作成する。
7. コードレビューと CI の成功を確認後、コードをマージする。

> [!NOTE]
> チームや組織によって詳細は異なりますが、ほとんどの場合、上記の流れをバリエーションとして持っています。

標準的な方法に従うことで、AI が生成したコードが要件を満たし、手作業で作成したコードと同じ審査プロセスを経ることを確認できます。

## 会話モード

**会話モード**は、エージェントに与える自律性を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd>を押してモードを切り替えます。

- **Interactive:** エージェントと協力します。エージェントは変更案を提示し、続行前に入力を待ちます。
- **Plan:** エージェントはまず計画を作成し、プロジェクトファイルの編集をブロックします。
- **Autopilot:** エージェントはコード作成、テスト実行、タスク完了までの反復を自律的に行います。

まず Plan モードで開始し、計画を確認してから Autopilot モードで実装します。

## Issue から開始する

フィルタリング作業を開始する前に、Codespace に戻り、リポジトリとターミナルの準備を確認します。

1. Codespace に戻ります。停止している場合は続行前に再起動します。
2. 星評価 PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
4. `main` を更新し、フィルタリング作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** という Issue を選択します。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトの先頭に `#7`（または同様の番号）が追加されます。`#` を使用すると、GitHub の Issue またはプルリクエスト（PR）をコンテキストに取り込めます。

## フィルタリング機能を計画する

計画では、Copilot に作業を任せる前に機能実装またはタスク実行のアプローチを定義できます。複雑な作業では時間をかけて計画を立てることをお勧めします。Plan モードに切り替えて、Copilot に計画を作成させます。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。プロンプト下部のモード表示が **Plan** になったことを確認します。
2. 前の手順で追加した Issue 参照の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Copilot が計画の作成を開始します。まずプロジェクトを調査し、最適なアプローチを決定します。
4. 設計中にフィルタリングの動作について質問された場合は、自分の希望に基づいて回答します。正解は一つではありません。
5. 計画が完了したら、<kbd>Control</kbd>+<kbd>E</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）を押して計画を展開します。
6. 上下にスクロールして計画を確認します。
7. 自分の判断と一致しない部分があれば、Copilot に計画の修正を依頼します。

## Autopilot を承認する

計画を作成して確認したら、実装を開始します。Copilot に作業を任せるため、Autopilot を使用します。

1. **Accept plan and build on autopilot (recommended)** またはインストールされているバージョンに表示される同様のオプションを選択します。
2. プロンプト下部のモード表示が **Autopilot** になったことを確認します。
3. Copilot が確定した計画に沿って反復し、コードを生成してテストを実行する様子を確認します。

> [!NOTE]
> 承認すると直ちに実装が開始される場合があります。承認前に計画を確認してください。Copilot が依存関係の不足やポート競合を報告した場合は、チェック完了と判断する前にセットアップの問題を解決してください。

## 実装を確認して検証する

コードが生成されたら、他のコードと同様にマージ前にレビューします。コードとサイトを確認して問題がないことを確認します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd>を押して Interactive モードに切り替えます。モード表示に **Plan** または **Autopilot** が表示されないことを確認します。
2. `/diff` を入力し、フィルタリングの実装とテストを確認します。
3. 結果を Issue と計画中の判断と比較します。
4. コードを確認したら、<kbd>Esc</kbd> を押して差分ビューを終了します。
5. プロジェクトのチェック出力を確認し、失敗があれば Copilot に解決を依頼します。

## 新機能を確認する

コードは問題ないように見えますが、実際に動作するでしょうか。前回と同様にアプリを起動し、Codespaces の転送ポート経由でサイトを開きます。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. カテゴリフィルター、出版社フィルター、および計画で合意した組み合わせを試します。
4. リセットと結果なしの場合の動作が Issue と判断に一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## まとめと次のステップ

異なる会話モードを使用して機能を作成し、レビューしました。このレッスンでは、次のことを行いました。

- GitHub Issue から新しい Copilot 会話を開始しました。
- Plan モードで要件を定義しました。
- Autopilot モードで新機能を実装しました。
- コードを確認しました。
- 転送されたブラウザーで機能を手動確認しました。

次は、コード生成にどのような仕組みでドキュメント化された作業内容が反映されるか、[カスタム instructions を使用して確認します][next-lesson]。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンドリファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
