---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** 将 GitHub Copilot 作为智能体式编码助手带入终端。它可以探索代码库、生成代码、运行命令并连接外部工具，无需切换到图形化编辑器即可完成工作。

本系列练习将先安装并验证 Copilot CLI，再通过自定义说明提供项目上下文，并使用计划模式有目标地生成一项功能。之后，连接 Playwright MCP 服务器，在真实浏览器中测试该功能；再通过可复用的智能体技能和自定义智能体扩展 Copilot。最后，探索用于管理上下文、模型和共享的斜杠命令，并回顾学到的内容。还可以学习[使用 GitHub Copilot CLI 和 Foundry 的可选系列课程][foundry]，通过三个模块准备模型、构建并部署托管智能体，再将其集成到网站中。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并验证 Copilot CLI |
| [2. 添加星级评分][ex2] | 快速改进 | 显示游戏评分，并创建第一个拉取请求 |
| [3. 智能体模式：Plan 和 Autopilot][ex3] | 模式 | 从议题规划并构建筛选功能 |
| [4. 使用自定义说明引导 Copilot][ex4] | 上下文 | 添加团队编码标准并应用到功能 |
| [5. 智能体技能][ex5] | 技能 | 自定义并运行可复用的质量检查 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 外部工具 | 在浏览器中检查筛选功能 |
| [7. 创建并使用 QA 智能体][ex7] | 智能体 | 创建 QA 配置文件并检查筛选功能 |
| [8. 创建并合并功能 PR][ex8] | 拉取请求 | 审查功能并使用 Agent Merge |
| [9. GitHub Copilot CLI 斜杠命令][ex9] | CLI 功能 | 管理上下文、模型、共享和可选的云委派 |
| [10. 回顾与后续步骤][ex10] | 总结 | 回顾工作流和后续资源 |
| [可选：集成 Foundry][foundry] | 托管智能体 | 准备模型、构建并部署基于目录的 Backer Concierge，并将其连接到网站 |

## 先决条件

参加本研讨会前，请确保具备以下条件：

- [ ] 拥有 GitHub 账户，并已启用 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 基本了解终端/命令行操作
- [ ] 已安装并配置 Git

> [!TIP]
> 没有付费计划？已验证的学生可以通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI 功能，因此可以完成所有路径。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 如果使用 Copilot Business 或 Copilot Enterprise，请确认管理员已启用 Copilot CLI。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
