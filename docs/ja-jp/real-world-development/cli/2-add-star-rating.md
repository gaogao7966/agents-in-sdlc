---
title: "レッスン 2 - 星評価を追加する：すぐに成果を出す"
description: "Copilot CLI を使用してゲームカードを小規模に変更し、転送されたブラウザーで確認して、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したところで、プロジェクトへの最初の変更を行います。変更は小規模にします。ゲームにはすでにデータ上の星評価がありますが、ホームページのゲームカードには表示されていません。エージェントに評価を表示させ、変更をレビューし、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- 機能ブランチで Copilot に集中したタスクを依頼する。
- エージェントにプロジェクトへ小規模な変更を依頼する。
- `/diff` を使用して変更をレビューする。
- 転送されたブラウザーでアプリを実行し、変更を確認する。
- 最初のプルリクエストを作成してマージする。

## シナリオ

Tailspin Toys の各ゲームには星評価を設定でき、ゲーム詳細ページにはすでに表示されています。ただし、ホームページのゲームカードにはタイトル、カテゴリ、出版社、説明しか表示されていません。ウォームアップとして、エージェントに既存の評価を各カードへ表示させます。これは小規模で独立した変更であり、最初のセッションに適しています。

## 会話の構成

**会話**は、Copilot CLI でタスクを実行する場です。Copilot app とは異なり、通常の CLI 会話では専用 worktree を作成せず、ターミナルで現在チェックアウトされているリポジトリと Git ブランチを使用します。保存した会話から同じやり取りを再開できますが、ファイルとブランチはディスク上の通常の Git 状態として保持されます。

会話では主に次の 3 種類の情報を確認します。

- プロンプトとエージェントの応答
- プロジェクトを調査してファイルを編集するエージェントのツール活動
- `/diff` で確認できる変更

## 会話を開始して変更を依頼する

新しい会話を開始して機能を実装します。

1. Codespace に戻ります。
2. ターミナルが前の操作で開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
3. Copilot を起動するには、次のコマンドを使用します。

   ```bash
   copilot --yolo
   ```

4. スラッシュコマンド `/new` を使用し、<kbd>Enter</kbd> を押して新しいセッションを開始します。
5. 次のプロンプトを使用して変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot はプロジェクトを調査し、ゲームの詳細表示に使用するファイルを特定し、必要なコードを作成します。これで Copilot CLI を使用した新機能の追加が完了します。

## 差分を確認する

小規模な変更でも、AI が生成した変更はマージ前にすべて確認します。

1. `/diff` を入力し、変更されたファイルをすべて確認します。
2. 評価がある場合は数値、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilot が実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. 確認が完了したら、<kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot を含む生成 AI は確率的に動作するため、生成されるコードは環境ごとに異なる場合があります。特定の実装に固定せず、動作が要件を満たすことを確認してください。

## 変更を確認する

コードを読むだけで動作していると考えるべきではありません。Copilot に Web サイトを起動させ、Codespaces が転送するブラウザーで更新された UI を確認します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. ゲームカードに評価が 5 点満点で表示されることを確認します。
4. Copilot に戻り、起動したサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。新しいコードをプロジェクトにマージするプルリクエスト（PR）を作成します。

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI は既存のコミットをプッシュしながら PR を作成し、PR URL を表示します。
3. <kbd>Command</kbd>（Mac）または <kbd>Ctrl</kbd>（Windows/Linux）を押しながら Copilot CLI が表示した URL を選択して PR を開きます。
4. 変更されたファイルとチェックを確認します。
5. 準備ができたら **Merge pull request** を選択し、マージを確定します。
6. Codespace に戻り、`/exit` で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

GitHub Copilot CLI を使用して、最初の変更を実装しました。

- 機能ブランチで Copilot に集中した会話を開始しました。
- エージェントにゲームカードへ小規模な変更を依頼しました。
- `/diff` を使用して変更をレビューしました。
- 転送されたブラウザーでアプリを実行し、星評価を確認しました。
- 最初のプルリクエストを作成してマージしました。

次は、フィルタリング Issue から開始し、Plan モードと Autopilot モードを使用して[大規模な機能を作成します][next-lesson]。

## リソース

- [GitHub Copilot CLIについて][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
