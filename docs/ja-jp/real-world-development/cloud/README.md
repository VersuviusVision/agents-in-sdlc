---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使用すると、GitHub Copilot がクラウドで非同期に作業します。GitHub 上で作業を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を加えて pull request を作成します。ユーザーはその間、別の作業を進められます。

この演習では、cloud agent が従うカスタム instruction を追加し、GitHub issue を割り当てて作業を実装します。その後、カスタムエージェントを確認してアプローチを調整し、エージェントダッシュボードでセッションを監視・操作し、最後に pull request を確認して結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|-----|----------|------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム instructions][ex1] | コンテキスト | cloud agent が従うカスタム instructions を追加します |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agent に issue を割り当てます |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用します |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視して操作します |
| [5. 繰り返し改善][ex5] | 確認 | PR を確認し、Copilot の作業を反復改善して次の手順を選択します |

## 前提条件

ワークショップに参加する前に、次の条件を確認してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** プランが有効な GitHub アカウント
- [ ] アカウントまたは organization で Copilot cloud agent が有効になっていること

> [!TIP]
> 有料プランをお持ちでない場合は、認証済みの学生が [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI 機能が含まれます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agent は Copilot Free を除く **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Business または Enterprise では、管理者が organization に対して有効化する必要があります。

> [!NOTE]
> このハーネスでは MCP を扱いません。Copilot で MCP サーバーを使用する方法は、[CLI ハーネス](../cli/) または [VS Code ハーネス](../vscode/) を参照してください。

## はじめに

**[演習 0: 前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
