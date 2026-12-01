---
title: "演習 3 - Playwright で MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

この演習では、Model Context Protocol（MCP）サーバーを使用して Copilot のツールを拡張します。特に Playwright MCP を設定し、ブラウザーでフィルタリング機能をテストします。

この演習で行うこと：

- MCP と MCP サーバーが Copilot に提供するツールを理解します。
- Playwright MCP を設定します。
- Copilot にブラウザー操作を依頼します。
- 検証結果と変更を確認します。

## Model Context Protocol（MCP）とは

MCP は、AI エージェントが外部ツールやデータソースと通信するための標準です。MCP サーバーは、リポジトリ管理、ブラウザー操作、API アクセスなどのツールを提供します。

- GitHub MCP Server はリポジトリ、issue、pull request に関する API を提供します。
- Playwright MCP Server はブラウザー操作機能を提供します。

> [!CAUTION]
> MCP サーバーはプロジェクトの依存関係と同様に扱ってください。使用前にソースコード、公開元、セキュリティ上の影響を確認してください。

## MCP 設定を確認する

1. `.vscode/mcp.json` または Copilot Chat の MCP 設定を開きます。
2. 既存の MCP サーバーを確認します。
3. Playwright MCP が設定されていない場合は追加します。

   ```json
   {
     "servers": {
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest"]
       }
     }
   }
   ```

4. VS Code からサーバー起動の確認を求められたら、設定を確認して信頼します。

## ブラウザーで機能を確認する

1. アプリが `http://localhost:4321` で動作していることを確認します。
2. Copilot Chat に次のプロンプトを送信します。

   ```plaintext
   Use Playwright MCP to test the filtering feature. Apply category and publisher filters, test combinations, reset the filters, and verify the empty-results state. Report the results and any failures.
   ```

3. Copilot がブラウザー操作でテストする様子を確認します。
4. レポートを確認し、動作が issue と計画に一致することを確認します。

## 変更をコミットする

1. 変更されたファイルを確認します。
2. テストと lint を実行します。
3. 必要に応じて Copilot にコミットメッセージを生成させます。
4. Copilot に pull request の作成を依頼する場合は、変更とチェックを確認します。

## まとめと次のステップ

- MCP と MCP サーバーが Copilot に追加するツールを理解しました。
- Playwright MCP を設定しました。
- Copilot にブラウザーでフィルタリング機能をテストさせました。
- 検証結果と変更を確認しました。

## リソース

- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[vscode-mcp-config]: https://code.visualstudio.com/docs/copilot/chat/mcp-servers
