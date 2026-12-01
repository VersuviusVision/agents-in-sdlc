---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

この演習では、アクセシビリティ作業に特化したカスタムエージェントを確認し、VS Code の Copilot Chat agent モードで使用します。

この演習で行うこと：

- カスタムエージェントの定義と用途を理解します。
- リポジトリのアクセシビリティエージェントを確認します。
- エージェントを選択してハイコントラストモードを実装します。

## カスタムエージェントとは

カスタムエージェントは `.github/agents/` 配下の Markdown プロファイルです。目的、instructions、利用可能なツールを定義します。

> [!NOTE]
> カスタムエージェントの作成方法は 1つではありません。環境とシナリオに合わせてテストと反復を行ってください。

## アクセシビリティエージェントを確認する

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む frontmatter を確認します。
3. エージェントの instructions を読み、アクセシビリティ基準と作業範囲を確認します。

> [!TIP]
> frontmatter の `name` と `description` はカスタムエージェントに必須です。

## アクセシビリティエージェントを使用する

1. Copilot Chat ビューでエージェントのドロップダウンから **Agent** を選択します。
2. 利用可能なエージェント一覧からアクセシビリティエージェントを選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Implement high-contrast mode for the Tailspin Toys website. Follow repository accessibility instructions, update relevant styles and components, preserve keyboard navigation, and add tests where appropriate.
   ```

4. エージェントの提案と変更を確認します。
5. 必要に応じて修正を依頼します。

> [!NOTE]
> エージェントの作業を開始する前に、変更範囲とアクセシビリティ要件を確認してください。

## まとめと次のステップ

- カスタムエージェントの定義と用途を理解しました。
- アクセシビリティエージェントを確認しました。
- Copilot Chat の agent モードでエージェントを使用しました。

## リソース

- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [Awesome Copilot のカスタムエージェント][awesome-copilot-agents]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[creating-custom-agents-ide]: https://docs.github.com/copilot/customizing-copilot/creating-custom-agents
[awesome-copilot-agents]: https://github.com/github/awesome-copilot
