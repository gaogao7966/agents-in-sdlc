---
title: "演習 1 - カスタム instructions（クラウドエージェント）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 準備][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を扱う際はコンテキストが重要です。タスクを特定の方法で実行する必要がある場合、または Copilot が知るべき背景情報がある場合は、そのコンテキストを参照可能にします。[Instruction ファイル][instruction-files]は、必要な作業だけでなく、実行方法のガイダンスを提供します。

この演習では、次のことを行います。

- リポジトリカスタム instructions とパススコープの instruction ファイルを通して、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント基準が Copilot に届く仕組みを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい基準を追加する。

> [!NOTE]
> VS Code ハーネスや CLI ハーネスと異なり、ここでは *before/after* プロンプトを実行しません。Copilot cloud agent は GitHub Issue 上で非同期に動作するため、その影響をリアルタイムで並べて比較することは困難です。このハーネスでは後で cloud agent が作成したプルリクエストを確認し、instruction ファイルの影響を確認します。

## Instruction ファイル

### シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインや要件があります。Tailspin Toysには次の項目があります。

- データレイヤーには常にユニットテストを追加する。
- UI はダークモードでモダンな外観にする。
- TSDoc doc コメントの形式でコードにドキュメントを追加する。
- 各ファイルの先頭に、ファイルの目的を説明するコメントブロックを追加する。

instruction ファイルを使用することで、Copilotに示されたプラクティスに沿った作業に必要な情報を提供できます。

### カスタム instructions

カスタム instructions を使用すると、Copilot にコンテキストと好みを提供し、コーディングスタイルと要件をより正確に理解させられます。好みのコーディング規約、ライブラリ、コメントの種類を指定できます。リポジトリ全体または特定のファイル形式に対して instructions を作成できます。

instruction ファイルには 2 種類あります。

- リポジトリへの**すべての**リクエストに Copilotへ送信される `.github/copilot-instructions.md`。プロジェクトレベルの情報を記載し、ほとんどのチャットや CLI リクエストに関連するコンテキスト、使用技術、構築内容、ベストプラクティス、グローバルガイダンスを提供します。
- 特定タスクやファイル形式向けの `.github/instructions/*.instructions.md`。TypeScript や Astro などの言語、UI コンポーネント、ユニットテストなどのガイドラインを提供できます。

> [!NOTE]
> IDE で作業する場合、instruction ファイルは Copilot Chat のコード生成にのみ使用され、コード補完や next-edit suggestionsには使用されません。
>
> コード生成時、Copilot Chat、Copilot CLI、Copilot cloud agentはリポジトリレベルと、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> 最後に、Copilot は AGENTS.md や CLAUDE.md など、[他の基準を使用する instruction ファイル][custom-instructions-support]もサポートします。

### instruction ファイル管理のベストプラクティス

instruction ファイル作成に関する完全な議論はワークショップの範囲外です。サンプルプロジェクトの例は代表的な方法を示しています。

- `copilot-instructions.md` は、構築内容の説明、プロジェクト構造、グローバルコーディング基準など、プロジェクトレベルのガイダンスに限定します。
- `*.instructions.md` は、ユニットテスト、Astro コンポーネント、データレイヤー、特定タスクなど、ファイル形式固有の instructions に使用します。
- 自然言語を使用し、ガイダンスを明確にして、望ましいコードと望ましくないコードの例を示します。

instruction ファイルには唯一の正解がありません。AI の使用方法にも唯一の正解はありません。実験を通してプロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには、堅牢な instruction ファイルコレクションを用意することをお勧めします。プロジェクト内には [UI 更新][ui-instructions]や [Astro][astro-instructions]など多数のタスク用ファイルがあります。
>
> Copilot は instruction ファイルの生成も支援できます。インターフェイスによって操作は異なります（VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`など）。使用中のインターフェイスに関連する方法はそのレッスンで説明します。
>
> テンプレートや出発点を探す場合は、instruction ファイル、カスタムエージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot]を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム instructions ファイルを確認する

リポジトリには主要な `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` コレクションが含まれています。エディターまたは GitHub Web UIで開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure**などのセクションを確認します。**Code standards** の下にある **GitHub Actions Workflows** ガイダンスにも注意してください。これらは Copilotとのすべての操作に適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどの instructions があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリルートからの相対 glob を設定し、適用対象を決定します。たとえば `**/*.test.ts` に一致する TypeScript テストファイルに適用されます。
5. このプロジェクトのユニットテスト作成 instructions を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md`などの instruction ファイルや既存プロジェクトファイルへのリンクを確認します。これにより、大規模な instruction セットを再利用可能な小規模ファイルへ分割し、Copilot がコード生成時に参照する例を指定できます（パスは instruction ファイルからの相対パスです）。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** はプロジェクトのコーディング基準を記載していますが、コード内ドキュメントをまだ必須としていません。次の手順では、TSDoc doc コメントとファイルコメントヘッダーのルールを追加します。

## 新しいリポジトリ基準を追加する

前述のように、`.github/copilot-instructions.md` は Copilotにプロジェクトレベルの情報を提供します。リポジトリのコーディング基準を文書化し、コード提案を改善します。

1. Codespace ターミナルから新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のように、`.github/copilot-instructions.md` はプロジェクトレベルの情報を Copilot に提供します。リポジトリのコーディング基準を文書化して、コード提案を改善します。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27 行付近の **Code formatting requirements** セクションを探します。プロジェクトのコーディング基準を記載していますが、コード内ドキュメントのルールがないため、生成 helper に doc コメントがありませんでした。
3. 既存の基準の直下に次の Markdown を追加し、ファイルコメントヘッダーと TSDoc doc コメントを追加させます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリレベルのグローバルガイダンスには `.github/copilot-instructions.md`、特定の言語、ファイル形式、タスクには `*.instructions.md` を使用できます。リポジトリレベルのファイルは、追加した doc コメントルールなどプロジェクト全体の基準に適しています。

## instruction 更新をコミット、プッシュ、マージする

cloud agent はIssueの対象ブランチから instruction ファイルを読み取ります。次の演習で Issue を Copilot に割り当てる場合、Copilot は `main` からブランチを作成するため、instruction の変更を `main` に反映する必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.comで `custom-instructions-cloud` から `main` へのプルリクエストを開いてマージします。その後、cloud agent は次の演習で割り当てられる Issue にこれらの instructions を適用します。

> [!TIP]
> このワークショップでは `main` に直接作業しても構いません。その場合はブランチ作成とコミットを省略して直接 `main` にコミットできます。ブランチ手順は、実際のプロジェクトでの扱い方を再現するためにあります。

## まとめと次のステップ

このプロジェクトの instruction ファイルから Copilot がコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい基準を追加しました。このハーネス全体で cloud agent が生成するプルリクエストで基準が適用される様子を確認します。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ用 instruction ファイル][instruction-files]
- [カスタム instructions 作成のベストプラクティス][instructions-best-practices]
- [カスタム instructions をより良く作成する 5 tips][copilot-instructions-five-tips]
- [Awesome Copilot（instruction ファイルなど）][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
