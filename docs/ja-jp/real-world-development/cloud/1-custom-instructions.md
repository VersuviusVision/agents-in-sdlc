---
title: "演習 1 - カスタム instructions（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

コンテキストは生成 AI を扱う上で重要です。タスクを特定の方法で実行する必要がある場合、または Copilot が知るべき背景情報がある場合は、そのコンテキストを利用可能にする必要があります。[instruction ファイル][instruction-files]を使用すると、目的だけでなく実行方法も Copilot に伝えられます。

この演習では、次の操作を行います。

- リポジトリのカスタム instructions とパススコープ instruction ファイルによって、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に伝わる仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code ハーネスや CLI ハーネスと異なり、ここでは変更前後の比較プロンプトを実行しません。Copilot cloud agent は GitHub issue 上で非同期に作業するため、リアルタイムで並べて影響を確認することは難しいからです。このハーネスの後半で cloud agent が作成する pull request を確認するときに、instruction ファイルの影響を確認できます。

## Instruction ファイル

Tailspin Toys には開発方法に関するガイドラインがあります。

- コメントはコードを繰り返すのではなく、意図や重要でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で記述し、該当する場合は注入可能な `db` 引数を含めます。
- 再利用可能な Astro コンポーネントには `Props` 契約を記述し、関連コードが変更されたらコメントを最新に保ちます。

カスタム instructions は、Copilot にコーディングスタイルや要件を理解させるためのコンテキストと設定です。

- `.github/copilot-instructions.md` はリポジトリ全体に適用される単一の instruction ファイルです。
- `.github/instructions/*.instructions.md` は、特定のファイルタイプまたはタスクに適用されます。

## プロジェクトの instruction を確認する

1. Codespace に戻り、リポジトリが開いていることを確認します。
2. `.github/copilot-instructions.md` を開き、プロジェクト概要とコーディングガイドラインを確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle、テスト向けの instruction を確認します。
4. `unit-tests.instructions.md` の先頭にある `applyTo` フィールドを確認します。ファイルの glob がどのテストに instructions を適用するかを決定します。

> [!NOTE]
> IDE で instruction ファイルを使用する場合、Copilot Chat のコード生成に適用されます。コード補完や次の編集候補には適用されない場合があります。

## 新しいリポジトリ標準を追加する

1. `.github/copilot-instructions.md` の末尾を開きます。
2. 次の箇条書きを追加します。

   ```markdown
   - Comments should explain intent and non-obvious decisions rather than restate code.
   - Exported functions in `db/` and `src/lib/` must document purpose, parameters, return values, and any injectable `db` argument with TSDoc/JSDoc.
   - Reusable Astro components must document their `Props` contracts.
   ```

3. ファイルを保存します。
4. 変更をコミットし、デフォルトブランチまたは作業ブランチにプッシュします。

## まとめと次のステップ

- プロジェクトのコンテキストと instruction ファイルの適用方法を確認しました。
- リポジトリ全体の新しいドキュメント標準を追加しました。
- 次の演習では、この instruction を Copilot cloud agent に適用します。

## リソース

- [Awesome Copilot: instruction ファイル等のコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot
[awesome-copilot]: https://github.com/github/awesome-copilot
