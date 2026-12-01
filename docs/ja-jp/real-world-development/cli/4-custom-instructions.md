---
title: "レッスン 4 - カスタム instruction で Copilot をガイドする"
description: "リポジトリ instructions を確認し、ドキュメント標準を追加してフィルタリングコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コンテキストは生成 AI を扱う上で重要です。特定の方法でタスクを実行する必要がある場合は、そのガイドラインを Copilot が利用できるようにします。[instruction ファイル][instruction-files]は、必要なコードだけでなく、コードの構造方法も Copilot に伝えます。フィルタリングを構築したため、Copilot が使用した instructions を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次の操作を行います。

- リポジトリ instructions とパススコープ instruction ファイルがエージェントに渡される仕組みを確認します。
- コーディング標準を反映して instruction ファイルを更新します。
- instruction ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys は開発方法に関するガイドラインを定めています。

- コメントはコードを繰り返すのではなく、意図や重要な判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、TSDoc/JSDoc で目的、パラメーター、戻り値を記述し、該当する場合は注入可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントには `Props` 契約を記述し、関連コードの変更時にはコメントを最新の状態に保ちます。
- 既存のフォーマットと lint ガイドラインを維持します。

## Instruction ファイル

カスタム instruction は、Copilot にコーディングスタイルや要件を理解させるためのコンテキストと設定です。リポジトリ全体または特定のファイルタイプ向けに instruction を作成できます。

instruction ファイルには 2 種類あります。

- `.github/copilot-instructions.md`: リポジトリへの各リクエストに送信される単一の instruction ファイルです。ほとんどのリクエストで必要なプロジェクトレベルの情報を記述します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイルタイプ、タスク向けのガイドラインを提供します。

> [!NOTE]
> instruction の形式とサポート状況は環境によって異なります。特定の形式に依存する前に、[カスタム instruction のサポートリファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム instruction を確認する

1. Codespace に戻ります。
2. ターミナルではなくエディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイドラインを確認します。これらの instructions は、このリポジトリで Copilot と行うすべての対話に適用されます。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テストなどの instruction を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。これは instruction を適用する対象を決定する glob を指定します。
6. `.github/instructions/drizzle.instructions.md` を開き、関連 instruction ファイルや既存プロジェクトファイルへの参照を確認します。

## チームのガイドラインに合わせて instruction を更新する

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します。
2. 次の内容を最後の箇条書きとして追加します。

   ```markdown
   - Add a TSDoc/JSDoc comment for every exported function in `db/` and `src/lib/`. Include the function's purpose, each parameter, and the return value. When a function accepts a database client, document the injectable `db` argument.
   - Do not restate code in comments. Comments should explain intent and non-obvious decisions.
   ```

3. ファイルを保存します。

## 更新したガイドラインを使用する

1. フィルタリングの会話が開いている場合は `/exit` を入力して終了します。Copilot CLI は会話を自動保存します。
2. リポジトリルートの `game-filters-cli` ブランチで保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

3. 更新したガイドラインの適用を Copilot に依頼します。

   ```plaintext
   Review the filtering implementation and update exported functions in db/ and src/lib/ to follow the repository instructions, including TSDoc/JSDoc comments that describe purpose, parameters, return values, and any injectable db argument.
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

- リポジトリ instruction とパススコープ instruction がエージェントに渡される仕組みを確認しました。
- コーディング標準を反映して instruction ファイルを更新しました。
- instruction ファイルがコードに与える影響を確認しました。

## リソース

- [Copilot CLI にカスタム instruction を追加する][instruction-files]
- [カスタム instructions のサポート][custom-instructions-support]
- [カスタム instructions 作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot: instruction ファイル等のコレクション][awesome-copilot]

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot
[custom-instructions-support]: https://docs.github.com/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot
[instructions-best-practices]: https://docs.github.com/copilot/customizing-copilot/best-practices-for-using-copilot
[awesome-copilot]: https://github.com/github/awesome-copilot
