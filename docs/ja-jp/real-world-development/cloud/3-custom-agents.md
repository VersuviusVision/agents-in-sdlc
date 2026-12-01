---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Cloud Agent][previous-lesson] · [次のレッスン: エージェントの管理 →][next-lesson]

カスタムエージェントは、特定の目的、instructions、ツールに特化した Copilot のプロファイルです。この演習ではアクセシビリティ作業用のエージェントを確認し、issue に割り当てて使用します。

この演習で行うこと：

- カスタムエージェントの構成と役割を理解します。
- リポジトリの既存エージェントを確認します。
- issue を作成してカスタムエージェントに割り当てます。

## カスタムエージェントとは

カスタムエージェントは `.github/agents/` 配下の Markdown ファイルで定義します。frontmatter と本文の instructions に目的、動作、利用可能なツールを記述します。

> [!NOTE]
> カスタムエージェントを作成する正しい方法は 1つではありません。環境とシナリオに合わせてテストと反復を行ってください。

## アクセシビリティエージェントを確認する

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む frontmatter を確認します。
3. エージェントの instructions を読み、アクセシビリティ基準、使用するツール、作業の境界を確認します。

## issue を作成して割り当てる

1. github.com のリポジトリで **Issues** を開きます。
2. **New issue** を選択します。
3. タイトルに次を設定します。

   ```text
   Add high contrast mode to website
   ```

4. 説明に、ハイコントラストモードの要件、キーボード操作、保存方法を記述します。
5. 右側の **Assignees** で **Copilot** を選択します。
6. 利用可能なエージェント一覧からアクセシビリティエージェントを選択します。
7. issue を作成します。

## 結果を確認する

1. エージェントダッシュボードでセッションを監視します。
2. 作成された pull request を開きます。
3. Files changed を確認し、アクセシビリティ要件が実装されていることを確認します。
4. 必要に応じて follow-up プロンプトまたは PR コメントで修正を依頼します。

## まとめと次のステップ

- カスタムエージェントの定義と役割を理解しました。
- アクセシビリティエージェントのプロファイルを確認しました。
- issue を作成してカスタムエージェントに作業を割り当てました。

## リソース

- [Enterprise でカスタムエージェントを使用する準備][enterprise-custom-agents]

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[enterprise-custom-agents]: https://docs.github.com/enterprise-cloud@latest/copilot/customizing-copilot/creating-custom-agents
