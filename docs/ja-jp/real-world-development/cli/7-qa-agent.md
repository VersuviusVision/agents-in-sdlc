---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザー上のフィルタリングを確認しました。次に、明確に定義された QA プロセスを持つカスタムエージェントでこれらの機能を組み合わせます。

このレッスンでは、次の操作を行います。

- カスタムエージェントが instructions、skills、MCP ツールと連携する仕組みを確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QA エージェントを選択し、フィルタリング issue に照らして結果を確認します。

## シナリオ

フィルタリング機能の実装、テスト、ブラウザー確認結果が揃いました。QA エージェントで要件、カバレッジ、検証結果を評価します。

## カスタムエージェントとは

カスタムエージェントは、Markdown プロファイルで定義する Copilot の専門バージョンです。プロファイルには目的、instructions、利用可能なツールを記述します。このワークショップでは `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

## QA プロファイルを作成する

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. デフォルトエージェントに新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   Create a custom agent in .github/agents/qa.agent.md. Give it a clear QA role that starts by reading the issue requirements, follows repository instructions, runs the quality-checks skill, and uses Playwright MCP to verify the feature. It should report evidence, ask before changing implementation code, and never commit or open pull requests.
   ```

## プロファイルを確認する

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は任意ですが、指定するとエージェントの表示名が明確になります。
3. プロファイルの instructions を確認し、QA が要件から開始し、リポジトリ instructions に従い、`quality-checks` skill を実行し、Playwright MCP を使用することを確認します。
4. QA が根拠となる証拠を報告し、実装コードを変更する前に確認を求め、コミットや PR 作成を行わないことを確認します。
5. 必要な責任や境界が欠けている場合は、続行前にデフォルトエージェントに修正を依頼します。

## issue に対して QA を実行する

1. 次のプロンプトでエージェントを有効にします。

   ```plaintext
   Use the QA agent for this review.
   ```

> [!NOTE]
> 作成直後は利用可能なエージェント一覧に表示されない場合があります。エージェントは存在しているため、上のコマンドで有効化できます。

2. QA エージェントに機能の確認を依頼します。

   ```plaintext
   Review the filtering issue and assess whether the implementation and tests meet every requirement. Run quality-checks and use Playwright MCP for browser evidence. Report gaps, verification evidence, and your confidence without changing implementation code or creating commits or pull requests.
   ```

3. QA エージェントの作業を確認します。
4. 完了したレポートを読み、結果を確認します。

## まとめと次のステップ

- カスタムエージェントが instructions、skills、MCP ツールと連携する仕組みを確認しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QA エージェントを選択し、フィルタリング issue に照らして結果を確認しました。

## リソース

- [Copilot CLI 用カスタムエージェントの作成][create-agents]
- [カスタムエージェント設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
