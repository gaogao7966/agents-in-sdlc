---
title: "演習 1 - カスタム instructions（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 準備][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を扱う際はコンテキストが重要です。タスクを特定の方法で実行する必要がある場合、または Copilot が知るべき背景情報がある場合は、そのコンテキストを Copilot が参照できるようにします。Copilot にコード生成のガイダンスを提供する主な方法が[instruction ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリカスタム instructions とパススコープの instruction ファイルを通して、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント基準が Copilot に届く仕組みを確認する。
- 現在の instructions を使用してフィルタリング用の最初のデータスライス（publishers helper）を生成する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい基準を追加する。
- 同じプロンプトを再実行し、生成コードが新しい基準を採用する様子を確認する。
- instructions の更新とフィルタリングスライスを `main` にコミットし、次の演習で更新されたガイダンスを利用できるようにする。

> [!CAUTION]
> 生成コードは設定した基準の一部と一致しない場合があります。Copilot は非決定的です。この演習の目的は、instructions を更新した後の動作傾向を確認することであり、出力を文字単位で一致させることではありません。

## Instruction ファイル

### シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインや要件があります。Tailspin Toys には次の項目があります。

- データレイヤーでは常にユニットテストが必要。
- UI はダークモードでモダンな外観にする。
- TSDoc doc コメントの形式でコードにドキュメントを追加する。
- 各ファイルの先頭に、ファイルの目的を説明するコメントブロックを追加する。

instruction ファイルを使用することで、Copilot に示されたプラクティスに沿ったタスク実行に必要な情報を提供できます。

### カスタム instructions

カスタム instructions を使用すると、Copilot にコンテキストと好みを提供し、コーディングスタイルと要件をより正確に理解させられます。この強力な機能は、より適切な提案やコードスニペットを得るための誘導に役立ちます。好みのコーディング規約、ライブラリ、コメントの種類を指定できます。リポジトリ全体または特定のファイル種別に対して instructions を作成できます。

instruction ファイルには 2 種類あります。

- リポジトリへの**すべての**リクエストに Copilotへ送信される `.github/copilot-instructions.md`。プロジェクトレベルの情報、ほとんどの Chat／CLI リクエストに関連するコンテキスト、使用技術、構築内容、ベストプラクティス、グローバルガイダンスを記載します。
- 特定タスクやファイル種別向けの `.github/instructions/*.instructions.md`。TypeScript や Astro などの言語、UI コンポーネント、ユニットテストなどのガイドラインを提供できます。

> [!NOTE]
> IDE で作業する場合、instruction ファイルは Copilot Chat のコード生成にのみ使用され、コード補完や next-edit suggestionsには使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agentは、コード生成時にリポジトリレベルの instructions と `applyTo` frontmatter を持つ `*.instructions.md` の両方を使用します。
>
> 最後に、Copilot は AGENTS.md や CLAUDE.md など、[他の基準を使用する instruction ファイル][custom-instructions-support]もサポートします。

### instruction ファイル管理のベストプラクティス

instructions ファイル作成についての完全な議論はワークショップの範囲外です。サンプルプロジェクトの例は代表的な方法を示しています。

- `copilot-instructions.md` の instructions は、構築内容の説明、プロジェクト構造、グローバルコーディング基準など、プロジェクトレベルのガイダンスに限定します。
- `*.instructions.md` は、ユニットテスト、Astro コンポーネント、データレイヤーなど、ファイル形式やタスク固有の instructions に使用します。
- 自然言語を使用し、明確なガイダンスと、望ましいコードと望ましくないコードの例を示します。

instructions ファイルには唯一の正解がありません。AI の使用方法にも唯一の正解はありません。実験を通してプロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには、堅牢な instruction ファイルコレクションを用意することをお勧めします。[UI 更新][ui-instructions]や [Astro][astro-instructions]など、多数のタスク用ファイルが存在する場合があります。
>
> Copilot は instruction ファイルの生成も支援できます。各インターフェイスによって操作は異なります（VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`など）。使用中のインターフェイスに関連する方法はレッスンで説明します。
>
> テンプレートや出発点を探す場合は、instruction ファイル、カスタムエージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot]を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム instructions ファイルを確認する

リポジトリには 1 つの主要な `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` コレクションが含まれています。エディターまたは GitHub Web UIで開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下にある **GitHub Actions Workflows** ガイダンスにも注意してください。これらは Copilotとのすべての操作に適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどの instructions があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリルートからの相対 glob を設定し、適用対象を決定します。ここでは、`**/*.test.ts` などの TypeScript テストファイルが一致します。
5. このプロジェクトのユニットテスト作成 instructions を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md`やプロジェクト内の既存ファイルへのリンクを確認します。これにより、instruction セットを再利用可能な小規模セットに分割し、Copilot がコード生成時に参照する例を指定できます（パスは instruction ファイルからの相対パスです）。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** はプロジェクトのコーディング基準を記載していますが、まだコード内ドキュメントを必須としていません。次の手順では、TSDoc doc コメントとファイルコメントヘッダーのルールを追加します。

## 変更用ブランチを作成する

ベストプラクティスに従い、変更用ブランチを作成します。

1. 前の演習の Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instructions 更新前に Copilot Chat を使用する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を開始する前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。重要な箇所は各手順で指定します。

カスタム instructions の影響を確認するため、まず現在の instruction ファイルを使用してプロンプトを送信します。その後、更新して同じプロンプトを再送し、違いを確認します。

1. 前の演習のエディタータブを閉じ、Copilot に必要なコンテキストだけを渡します。
2. Copilot が helper の配置場所を認識できるよう、`src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェントドロップダウンから **Agent** を選択します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調査し、helper ファイルとテストなどのコード更新を適用します。
6. 提案された helper は型付き関数で、最初の引数として `db` クライアントを受け取り、型付きの出版社配列を返します。これは `.github/instructions/drizzle.instructions.md`（`src/lib/*.ts` に適用）のデータレイヤー規約です。
7. 提案コードには TSDoc doc コメントとファイルレベルのコメントヘッダーがありません。

> [!CAUTION]
> Copilot は確率的に動作するため、指示なしでも doc コメントを追加する場合があります。その場合でも問題ありません。instructions 更新後の**一貫性**の改善が目的です。

## 新しいリポジトリ基準を追加する

前述のように、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供します。リポジトリのコーディング基準を文書化し、コード提案を改善します。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27 行付近の **Code formatting requirements** セクションを探します。このセクションにコーディング基準が記載されていますが、コード内ドキュメントのルールがないため、生成された helper に doc コメントがありませんでした。
3. 既存の基準の直下に次の Markdown を追加し、ファイルコメントヘッダーと TSDoc doc コメントを追加させます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリレベルのグローバルガイダンスには `.github/copilot-instructions.md`、特定の言語、ファイル形式、タスクには `*.instructions.md` を使用できます。リポジトリレベルのファイルは、追加した doc コメントルールなどプロジェクト全体の基準に適しています。

## 同じプロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択してバッファをクリアします。
2. `src/lib/publishers.ts` に戻り、Copilot が正しいファイルを対象にできるようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案ファイルの先頭に次のようなコメントブロックが表示されることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案関数に次のような TSDoc コメントが含まれることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

これで Copilot を新しいプロジェクト基準に従わせ、次の演習で利用する実際のコードに適用できました。

## instructions をコミットしてブランチをプッシュする

instruction ファイルはリポジトリの他のアセットと同様にソース管理します。ブランチをコミットしてリポジトリへプッシュします。

1. <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押して新しいターミナルウィンドウを開きます。
2. 次のコマンドを実行し、instructions の更新と helper の変更が存在することを確認します。

   ```bash
   git status
   ```

3. instructions の更新と helper の基礎を構成する Copilot が変更したすべてのファイルをステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加のサポート更新（テストなど）が表示された場合は、そのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリへプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログのドキュメント基準 Issue に関連付けてプルリクエストを作成します。手動でもできますが、Copilot がプロジェクトに接続された GitHubツールを使用して代行できます。Copilot に Issue を検索させ、Issue をクローズする PR を作成し、マージさせます。

> [!NOTE]
> これは Copilot が GitHub に操作を行う最初の演習です。プロジェクトテンプレートは GitHubツールをワークスペースへ接続しているためセットアップは不要です。Copilot が初めてツールを使用すると VS Code が GitHub サインインを求める場合があります。指示に従って許可してください。接続の仕組み（Model Context Protocol）は後の演習で学習します。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）を押して Copilot Chat ビューを開き、エージェントピッカーで **Agent** を選択します。
3. instructions ファイル更新に関連する Issue を検索し、現在のブランチから instructions 更新と新しい publishers helper 基礎の両方を説明する PR を作成するよう依頼します。

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue の検索と PR 作成を開始します。
5. Copilot に GitHub 操作の実行を許可する **Allow** プロンプトが表示されたら、コマンドを確認して必要に応じて **Allow** を選択します。
6. PR 作成後、次のプロンプトで PR をマージし、main にローカルブランチを戻します。

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作とシェルコマンドの実行許可が求められたら、コマンドを確認して必要に応じて **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトの instruction ファイルから Copilot がコンテキストを取得する仕組みを確認し、VS Code の Copilot Chat を使用して次を行いました。

- コード生成プロンプトを送信し、**既存** instructions がある状態で Copilot が生成する内容を確認した。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい基準を追加した。
- 同じプロンプトを再実行し、提案コードが新しい基準を採用する様子を確認した。
- instructions 更新と helper 基礎を `main` にコミットし、次の演習で利用できるようにした。

次は、[エージェントモード][next-lesson]でこれらの instructions を活用し、Copilot がコードベース全体に新機能を追加します。

## リソース

- [GitHub Copilot カスタマイズ用 instruction ファイル][instruction-files]
- [カスタム instructions 作成のベストプラクティス][instructions-best-practices]
- [カスタム instructions をより良く作成する 5 tips][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム instructions][personal-instructions]
- [Awesome Copilot（instruction ファイルなど）][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
