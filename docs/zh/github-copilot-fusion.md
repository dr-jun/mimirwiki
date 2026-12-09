---
title: "GitHub Copilot Fusion"
subtitle: "GitHub Copilot 中的逐轮 AI 模型路由与编排功能"
canonical_url: https://mimirwiki.com/zh/wiki/github-copilot-fusion
language: zh
page_class: entity
revision_sha256: 0279a2eff92d935bc04596cda845db37a1e8855a0ddadc58d536af27731a8c96
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/github-copilot-fusion.md
  txt: https://mimirwiki.com/zh/wiki/github-copilot-fusion.txt
  json: https://mimirwiki.com/zh/wiki/github-copilot-fusion.json
  jsonld: https://mimirwiki.com/zh/wiki/github-copilot-fusion.jsonld
translations:
  en: https://mimirwiki.com/wiki/github-copilot-fusion
  ko: https://mimirwiki.com/ko/wiki/github-copilot-fusion
  ja: https://mimirwiki.com/ja/wiki/github-copilot-fusion
  es: https://mimirwiki.com/es/wiki/github-copilot-fusion
  de: https://mimirwiki.com/de/wiki/github-copilot-fusion
  fr: https://mimirwiki.com/fr/wiki/github-copilot-fusion
  pt: https://mimirwiki.com/pt/wiki/github-copilot-fusion
  ru: https://mimirwiki.com/ru/wiki/github-copilot-fusion
  it: https://mimirwiki.com/it/wiki/github-copilot-fusion
  hi: https://mimirwiki.com/hi/wiki/github-copilot-fusion
  ar: https://mimirwiki.com/ar/wiki/github-copilot-fusion
---

> Canonical page: [https://mimirwiki.com/zh/wiki/github-copilot-fusion](https://mimirwiki.com/zh/wiki/github-copilot-fusion)

# GitHub Copilot Fusion

> Copilot Fusion 由 GitHub 的研究预览项目 Project HydraFusion 演进而来，并于 2026 年 12 月 7 日面向所有 Copilot 套餐全面开放（GA）。它以用户可选的力度级别（Standard、High 或 Max，另加 VS Code 内联聊天中的自动 Fusion Fast 模式）取代了固定的单模型选择。GitHub 报告称，Copilot Fusion Max 在 Artificial Analysis Coding Agent Index 上排名第一，单任务成本约为使用 Opus 5.5 (max) 的 Claude Code 的三分之一，并在 GitHub 公布的评估条件下于 Terminal-Bench 4.1 上达到 71.2% 的解决率。

GitHub Copilot Fusion 是 GitHub Copilot 中的一项多模型路由与编排功能，可根据用户选择的推理力度级别，为代理式编程任务的每一轮自动选择合适的 AI 模型、工作流和推理深度。

**别名:** Copilot Fusion, Project HydraFusion

## 关键事实

- **开发者:** GitHub [1]
- **全面开放日期:** 2026年12月7日（所有 GitHub Copilot 套餐） [1]
- **用户可选级别:** Fusion Standard、Fusion High、Fusion Max [2]
- **早期代号:** Project HydraFusion（2026年10月28日预览） [1]
- **公布的基准测试:** Terminal-Bench 4.1 达 71.2%（GitHub 评估） [1]

## 事实摘要

- **开发者:** GitHub [1]
- **所属产品:** GitHub Copilot [2]
- **正式发布日期:** 2026年12月7日 [1]
- **适用范围:** 所有 GitHub Copilot 套餐 [1]
- **力度级别:** Standard、High、Max（另含内部 Fast） [2]
- **本地预览模型:** MAI Code 1.1 Flash、Qwen3.8 Flash Next [2]

## 逐轮模型路由与固定模型选择的对比

GitHub Copilot Fusion 起源于 Project HydraFusion，于 2026 年 10 月 28 日进入预览阶段，2026 年 11 月 17 日扩大覆盖范围，并于 2026 年 12 月 7 日面向所有 GitHub Copilot 套餐全面开放 [1][3][4]。

与整个会话手动指定单一固定 AI 模型的做法不同，Copilot Fusion 会评估编程任务的每一轮操作（例如读取文件、运行测试、修复导入或解决复杂的架构缺陷），并将该轮动态路由到合适的模型、工作流和推理深度，使常规步骤不产生前沿模型成本，同时为关键步骤提供更强的推理能力 [1][2]。

## 力度级别与本地模型支持

用户在模型选择器中选择的是力度层级，而非单个底层模型 [2][5]：

- **Fusion Standard**：通过为每个任务选择一个模型，在日常任务中平衡成本、质量与延迟 [2]。
- **Fusion High**：针对复杂缺陷修复或多文件修改等边界清晰且体量较大的任务，提供兼顾适度令牌节省的均衡多模型编排 [2]。
- **Fusion Max**：针对需要深度推理的任务，在兼顾令牌效率的同时优先调用前沿能力；其可用性取决于组织策略是否启用了所需的底层模型 [2][6]。
- **Fusion Fast**：一种不可手动选择的内部层级，在需要低延迟的 Visual Studio Code 内联聊天中自动启用 [2]。

在受支持的 Windows 硬件公开预览中，安装了 MAI Code 1.1 Flash 或 Qwen3.8 Flash Next 等本地模型的用户可让 Fusion Standard 将合适的轮次路由至本地执行 [2]。

## GitHub 公布的基准测试与成本对比

在 2026 年 12 月 7 日的发布博客中，GitHub 报告称 Copilot Fusion Max 在 Artificial Analysis Coding Agent Index 上位居第一，单任务成本约为运行 Claude Opus 5.5 (max) 的 Claude Code 的三分之一 [1]。

GitHub 同时报告称，在公开的评估配置下，Copilot Fusion Max 在 Terminal-Bench 4.1 上取得了 71.2% 的解决率，比 Claude Opus 5.5 和 Fable 5.2 高出 5.4 个百分点，同时成本比 Fable 5.2 低 88%，比 Opus 5.5 低 57% [1]。

## 运行限制与实际环境中尚未证实的因素

GitHub Docs 指出，如果企业禁用了 Fusion Max 所需的任意底层模型，该层级可能无法使用 [2][6]。截至 2026 年 12 月 9 日，第三方对 GitHub 基准测试结果的独立复现、特定代码库中的代码质量，以及在不同对话模式和模型策略配置下的真实成本与延迟仍有待验证 [1][2]。

## 常见问题

### GitHub Copilot Fusion 与选择单个模型有何不同？

Copilot Fusion 不会将会话中的每条提示都发送给同一个固定模型，而是让用户选择一个力度级别（Standard、High 或 Max），再将编程任务的每一轮自动路由到合适的模型和工作流。 [1][2]

### 哪些 GitHub Copilot 套餐包含 Copilot Fusion？

GitHub 于 2026 年 12 月 7 日宣布 Copilot Fusion 面向所有 GitHub Copilot 套餐全面开放，但 Fusion Max 等特定层级仍受组织模型访问策略的约束。 [1][2]

### Copilot Fusion 包含哪些力度级别？

用户可以选择 Fusion Standard（日常均衡）、Fusion High（多文件或边界明确的复杂任务）或 Fusion Max（最深度的前沿推理）。Fusion Fast 是用于 VS Code 内联聊天的不可选自动模式。 [2]

### Copilot Fusion 支持本地模型吗？

在受支持的 Windows 电脑公开预览中，当本地安装了 MAI Code 1.1 Flash 或 Qwen3.8 Flash Next 等模型时，Fusion Standard 可在合适的情况下自动选用它们。 [2]

## 可引用的句子

- GitHub Copilot Fusion 由 Project HydraFusion 演进而来，并于 2026 年 12 月 7 日面向所有 GitHub Copilot 套餐全面开放。 [1]
- Copilot Fusion 允许用户选择 Standard、High 或 Max 力度级别（另含 VS Code 内联聊天中的自动 Fusion Fast 模式），同时逐轮动态路由模型与工作流。 [1][2][5]
- GitHub 报告称，Copilot Fusion Max 在 Artificial Analysis Coding Agent Index 上以约为使用 Opus 5.5 (max) 的 Claude Code 三分之一的成本排名第一，并在 Terminal-Bench 4.1 上取得 71.2% 的解决率。 [1]
- 在公开预览阶段，Fusion Standard 可在合适场景下使用 MAI Code 1.1 Flash 或 Qwen3.8 Flash Next 等本地模型，而 Fusion Max 的可用性受企业模型策略控制。 [2][6]

## 时间线

- 2026-10-28: GitHub 通过更新日志预览推出 Copilot Fusion 的初始模型路由与编排功能。 [4]
- 2026-11-17: GitHub 扩大了 Copilot Fusion 预览版的可用范围、支持模型与基准测试更新。 [3]
- 2026-12-07: GitHub 宣布 Copilot Fusion 面向所有 Copilot 套餐全面开放，并同步公布 Terminal-Bench 4.1 与 Artificial Analysis 基准测试结果。 [1][2]

## 来源

1. Copilot Fusion: #1 among coding agents, at one-third the cost. GitHub Blog. 发布于 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ (访问于 2026-12-09; tier 3: official site)
2. About GitHub Copilot Fusion. GitHub Docs. 发布于 2026-12-07. https://docs.github.com/en/copilot/concepts/models/copilot-fusion (访问于 2026-12-09; tier 3: official site)
3. GitHub Copilot Fusion updates: more availability, benchmarks, and models. GitHub Changelog. 发布于 2026-11-17. https://blog.github.com/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/ (访问于 2026-12-09; tier 3: official site)
4. Route and orchestrate models with GitHub Copilot Fusion. GitHub Changelog. 发布于 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/ (访问于 2026-12-09; tier 3: official site)
5. Choosing a model in the GitHub Copilot app. GitHub Docs. 发布于 2026-12-07. https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model (访问于 2026-12-09; tier 3: official site)
6. Supported AI models in GitHub Copilot. GitHub Docs. 发布于 2026-12-07. https://docs.github.com/en/copilot/reference/ai-models/supported-models (访问于 2026-12-09; tier 3: official site)

## 引用本页

Mimirwiki. "GitHub Copilot Fusion." 版本 0279a2ef, 2026-12-09. https://mimirwiki.com/zh/wiki/github-copilot-fusion
---

Canonical page: [https://mimirwiki.com/zh/wiki/github-copilot-fusion](https://mimirwiki.com/zh/wiki/github-copilot-fusion)
