---
title: "実世界の開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完全なアプリケーション、共有されたバックログを使用して、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用します。変更の計画、コードの作成、動作のテスト、pull request のレビュー、エージェントを使用した作業管理を反復的に行います。

## シナリオ

あなたは、ボードゲームのクラウドファンディングを提供する架空の企業 Tailspin Toys の開発者です。チームのバックログは GitHub issue として登録済みで、フィルタリングやページネーションなどの機能開発から、アクセシビリティやコーディング標準などの品質向上まで、さまざまな作業を確認できます。

## 環境を選択する

GitHub Copilot は、作業する場所に応じて利用できます。開発方法に合った環境を選択してください。各ワークショップは専用のセットアップから開始し、共有の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント機能を利用します。Plan モード、Autopilot モード、instructions、skills、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを使います。

### [GitHub Copilot app][app]

エージェントセッションを並列で実行し、セッションモードを切り替え、キャンバスで共同作業し、デスクトップ app で GitHub issue と pull request を管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub issue を非同期エージェントに割り当て、作業をガイドし、進行状況を監視し、作成された pull request を確認します。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れずに Copilot Chat の agent モード、MCP サーバー、カスタムエージェントを使います。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
