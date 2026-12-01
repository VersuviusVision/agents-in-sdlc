---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを作成するだけではありません。データ、外部サービス、Copilot が利用できる追加の自動化との連携も必要です。ここで Model Context Protocol（MCP）サーバーが役立ちます。MCP サーバーは Copilot が CLI に組み込まれた機能を超えて、ツールやサービスを利用できるようにします。

このレッスンでは、次の操作を行います。

- Model Context Protocol（MCP）と Copilot CLI の利用方法を理解します。
- Playwright MCP サーバーが利用可能でない場合は追加します。
- エージェントにブラウザー操作を依頼し、フィルタリング機能を確認します。

## シナリオ

フィルタリング機能は実装済みです。Playwright MCP を使用してブラウザーの動作を確認します。

## Model Context Protocol（MCP）とは

[Model Context Protocol（MCP）][mcp-blog-post]は、AI エージェントが外部ツールやサービスと通信する方法です。MCP を使用すると、AI エージェントはリソースを使用して最新情報にアクセスし、ツールを使用して操作を実行できます。

MCP サーバーにはさまざまな種類があります。

- **[GitHub MCP Server][github-mcp]:** GitHub リポジトリ、issue、pull request を管理する APIへのアクセスを提供します。
- **[Playwright MCP Server][playwright-mcp-server]:** Playwright を使用したブラウザー自動化機能を提供します。

> [!CAUTION]
> MCP サーバーはプロジェクトのその他の依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティ上の影響を検討してください。

## Playwright MCP サーバーを追加する

> [!NOTE]
> Playwright MCP が Copilot CLI にすでに設定されている場合は、セットアップ手順を省略して次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLI に次のコマンドを入力し、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp
   ```

3. 名前に `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. サーバータイプの **STDIO** が選択されていることを確認し、<kbd>Enter</kbd> を押してから <kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次を貼り付けます。

   ```shell
   npx @playwright/mcp@latest
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）を押してサーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Playwright を使用して Copilot に機能を確認させる

1. Copilot に Playwright MCP サーバーを使用して機能を検証するよう、次のプロンプトを送信します。

   ```plaintext
   Start the app if it is not already running. Use Playwright MCP to verify category filtering, publisher filtering, combinations, reset behavior, and empty results. Report what you observe and any failures.
   ```

> [!NOTE]
> MCP サーバーの使用を明示的に指示する必要はありません。Copilot は通常自動的に判断します。ただし、使用すべきツールがわかっている場合は、明示することでより一貫した結果を得られます。

2. Copilot がブラウザー操作でさまざまな手順を実行し、機能を確認する様子を見ます。
3. レポートを読み、すべての動作が期待通りであることを確認します。

## まとめと次のステップ

- Model Context Protocol（MCP）と Copilot CLI の利用方法を学習しました。
- Playwright MCP サーバーが利用可能でない場合は追加しました。
- エージェントにブラウザー操作を依頼し、フィルタリング機能を確認しました。

## リソース

- [MCP とその役割について][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/generative-ai/what-the-heck-is-mcp/
[github-mcp]: https://github.com/github/github-mcp-server
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
