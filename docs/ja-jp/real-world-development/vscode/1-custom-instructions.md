---
title: "演習 1 - カスタム instructions"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent モード →][next-lesson]

コンテキストは生成 AI を扱う上で重要です。[instruction ファイル][instruction-files]は、目的だけでなく、コードの構造方法やドキュメント標準も Copilot に伝えます。

この演習で行うこと：

- プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準がリポジトリ instructions とパススコープ instructions を通じて Copilot に伝わる仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 新しい guidance がフィルタリング作業に与える影響を確認します。

## Instruction ファイル

Tailspin Toys には、開発方法に関するガイドラインがあります。

- コメントはコードを繰り返すのではなく、意図や重要な判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には TSDoc/JSDoc を記述します。
- 再利用可能な Astro コンポーネントには `Props` 契約を記述します。
- 既存のフォーマットと lint ガイドラインを維持します。

カスタム instructions は、リポジトリ全体または特定のファイルタイプ向けに作成できます。

- `.github/copilot-instructions.md` はリポジトリ全体に適用される単一の instruction ファイルです。
- `.github/instructions/*.instructions.md` は特定の言語、ファイルタイプ、タスク向けです。

> [!NOTE]
> instruction ファイルは Copilot Chat のコード生成に使用されます。コード補完や次の編集候補には適用されない場合があります。

## プロジェクトの instructions を確認する

1. Codespace のエディターで `.github/copilot-instructions.md` を開きます。
2. プロジェクト概要とコーディングガイドラインを確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle、テスト向けの instructions を確認します。
4. `.github/instructions/unit-tests.instructions.md` の先頭にある `applyTo` フィールドを確認します。

## 新しいリポジトリ標準を追加する

1. `.github/copilot-instructions.md` の末尾を開きます。
2. 次の内容を追加します。

   ```markdown
   - Comments should explain intent and non-obvious decisions rather than restate code.
   - Exported functions in `db/` and `src/lib/` must document purpose, parameters, return values, and any injectable `db` argument with TSDoc/JSDoc.
   - Reusable Astro components must document their `Props` contracts.
   ```

3. ファイルを保存します。
4. 新しいブランチを作成し、変更をコミットしてプッシュします。

## 更新した guidance を適用する

1. Copilot Chat を開きます。
2. 次のプロンプトを送信します。

   ```plaintext
   Review the filtering implementation and update exported functions in db/ and src/lib/ to follow the repository instructions, including TSDoc/JSDoc comments that describe purpose, parameters, return values, and any injectable db argument.
   ```

3. 作業中のファイルと差分を確認します。
4. 新しい TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

- リポジトリ instruction とパススコープ instruction の適用方法を確認しました。
- リポジトリ全体のドキュメント標準を追加しました。
- 更新した guidance がコードに与える影響を確認しました。

## リソース

- [Awesome Copilot: instruction ファイル等のコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot
[awesome-copilot]: https://github.com/github/awesome-copilot
