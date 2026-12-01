---
title: "第 12课 - 使用 GitHub Pages 部署站点"
description: "使用 GitHub Copilot 应用配置 Pages 工作流、审阅拉取请求，并验证已上线的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 部署，让 Space Quiz 面向公众开放。Copilot 可以准备工作流并指导部署，但审阅更改并确认站点已上线仍由你负责。

在本课中，你将：

- 请 Copilot 配置 GitHub Pages 部署。
- 合并前审阅工作流和拉取请求。
- 跟踪部署并验证已发布的站点。

## 场景

Space Quiz 已经位于 GitHub 存储库中，但用户仍需要一种简单的方式来体验它。使用 GitHub Pages 发布这个单文件站点，无需添加服务器或运行时依赖，即可通过公共 URL 访问。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。在发送此提示前，请审阅批准设置和目标存储库。如果选择了**全部批准**，则不要预期会出现另一次确认提示。

在 `space-quiz` 的 Copilot 应用会话中，发送以下提示：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审阅工作流和拉取请求

1. 确认只有在存储库尚未包含 README 时才会新增 README。
2. 审阅拉取请求中的更改，包括工作流的构建、部署步骤、触发条件和权限。
3. 确认工作流从默认分支部署，而不是从未合并的拉取请求部署。
4. 请求所需的修正并审阅更新后的差异。授权合并前，请等待所需的拉取请求检查通过。

## 授权合并与部署

> [!WARNING]
> 以下提示授权智能体合并已审阅的拉取请求、更改存储库的 Pages 设置并发布站点。只有完成审阅并确认存储库和拉取请求无误后才可发送。审批设置可能允许智能体执行这些操作，而无需再次确认。

将 `<PR_NUMBER>` 替换为你审阅过的拉取请求编号，然后发送以下单独的提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的 space-quiz 拉取请求；成功运行的 GitHub Actions Deploy website，其中包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的上线版 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions 部署运行，直到成功。
2. 打开报告中的 URL，并确认 Space Quiz 已正常加载。

如果智能体无法启用 Pages 或合并拉取请求，请按照它提供的具体说明操作。在部署成功且上线站点已加载前，不要将任务视为完成。

## 总结与后续步骤

你的 Space Quiz 现在已作为在线站点提供，你也已亲自验证部署，而不只是依赖智能体的报告。继续学习[第 13课：回顾与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
