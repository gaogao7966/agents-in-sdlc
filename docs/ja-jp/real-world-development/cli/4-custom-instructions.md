---
title: "レッスン 4 - カスタム instructions を使用して Copilot を誘導する"
description: "リポジトリ instructions を確認し、ドキュメント基準を追加してフィルタリングコードへ適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を扱う際は、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合は、その指示を Copilot が利用できるようにします。[Instruction ファイル][instruction-files]では、必要なコードだけでなく、その構造方法も記述します。フィルタリングを構築したので、Copilot が使用した instructions を確認し、ドキュメント基準を追加してコードに適用します。

このレッスンでは、次のことを行います。

- リポジトリ instructions とパススコープの instruction ファイルがエージェントに届く仕組みを確認する。
- instructions ファイルを更新してコーディング基準に従わせる。
- instruction ファイルがコードへ与える影響を確認する。

## シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインや要件があります。Tailspin Toys では次の基準を設定しています。

- コメントはコードを繰り返すのではなく、意図と分かりにくい判断を説明する。
- `db/` と `src/lib/` のエクスポートされた関数は、目的、パラメーター、戻り値を TSDoc/JSDoc で文書化し、存在する場合は注入可能な `db` 引数も記載する。
- 再利用可能な Astro コンポーネントは `Props` 契約を文書化し、関連コードが変更された場合はコメントを最新に保つ。
- 既存のフォーマットと lint ガイドラインを維持する。

instruction ファイルを使用することで、Copilot に要件への対応に必要な情報を提供できます。

## Instruction ファイル

カスタム instructions を使用すると、Copilot にコンテキストと好みを提供し、コーディングスタイルと要件をより正確に理解させられます。この強力な機能は、より適切な提案やコードスニペットを得るための誘導に役立ちます。リポジトリ全体の指示や、特定のファイル形式に対するタスクレベルのコンテキストを指定できます。

instruction ファイルには 2 種類あります。

- リポジトリからの**すべての**リクエストに Copilotへ送信される単一の `.github/copilot-instructions.md`。プロジェクトレベルの情報と、ほとんどのリクエストに関連するガイドラインを記載します。
- 特定の言語、ファイル形式、タスクのガイドラインを提供する `.github/instructions/*.instructions.md`。

> [!NOTE]
> instruction の形式とサポートは環境によって異なる場合があります。特定の形式に依存する前に、[カスタム instructions サポートリファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム instructions ファイルを確認する

スタータープロジェクトには instructions ファイルのセットがあらかじめ含まれています。変更を行う前に、既存の内容と影響を確認します。

1. Codespace に戻ります。
2. Codespaces エディター（ターミナルではなく）で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイドラインを確認します。これらの instructions は、このリポジトリで Copilot と行うすべての操作に適用されます。
4. `.github/instructions` フォルダーを開いてファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどの instructions が含まれています。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、instructions の適用対象を決定する glob を設定します。
6. `.github/instructions/drizzle.instructions.md` を開き、他の instruction ファイルやプロジェクトファイルへのリンクを確認します。これにより、大規模な instruction セットを再利用可能な小規模ファイルに分割し、Copilot が生成時に参照する例を指定できます。

## チームガイドラインに合わせて instructions を更新する

既存のファイルは良い出発点ですが、不足があります。コアの `copilot-instructions.md` を変更し、新しく生成する TypeScript に TSDoc コメントを追加させます。

1. `.github/copilot-instructions.md`で、35 行付近にある **Code formatting guidance** セクションを探します。
2. 最後の箇条書きとして次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動保存されます。

## 更新したガイドラインを使用する

Copilot CLI は会話開始時にリポジトリ instructions を読み込みます。instructions を保存したら、フィルタリング機能のコンテキストを失わずに会話を終了して再開し、新しいガイドラインを Copilot に適用させます。

1. フィルタリング会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動保存します。
2. `game-filters-cli` ブランチのリポジトリルートから保存済み会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示された場合はフィルタリング会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイドラインの適用を Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction ファイルからコンテキストを取得する仕組みを確認し、新しい基準を機能へ適用しました。具体的には、次のことを行いました。

- リポジトリ instructions とパススコープの instruction ファイルがエージェントへ届く仕組みを確認した。
- instructions ファイルを更新してコーディング基準に従わせた。
- instruction ファイルがコードに与える影響を確認した。

次は、再利用可能な quality-checks スキルを[カスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI 用カスタム instructions を追加する][instruction-files]
- [カスタム instructions のサポート][custom-instructions-support]
- [カスタム instructions 作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot（instruction ファイルなどのコレクション）][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
