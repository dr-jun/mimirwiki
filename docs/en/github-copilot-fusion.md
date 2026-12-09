---
title: "GitHub Copilot Fusion"
subtitle: "Turn-by-turn AI model routing and orchestration feature in GitHub Copilot"
canonical_url: https://mimirwiki.com/wiki/github-copilot-fusion
language: en
page_class: entity
revision_sha256: b93d616359eb061b05360103bd70107f332b13aab2830e8556f7663485ac7ee8
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/github-copilot-fusion.md
  txt: https://mimirwiki.com/wiki/github-copilot-fusion.txt
  json: https://mimirwiki.com/wiki/github-copilot-fusion.json
  jsonld: https://mimirwiki.com/wiki/github-copilot-fusion.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/github-copilot-fusion
  ja: https://mimirwiki.com/ja/wiki/github-copilot-fusion
  zh: https://mimirwiki.com/zh/wiki/github-copilot-fusion
  es: https://mimirwiki.com/es/wiki/github-copilot-fusion
  de: https://mimirwiki.com/de/wiki/github-copilot-fusion
  fr: https://mimirwiki.com/fr/wiki/github-copilot-fusion
  pt: https://mimirwiki.com/pt/wiki/github-copilot-fusion
  ru: https://mimirwiki.com/ru/wiki/github-copilot-fusion
  it: https://mimirwiki.com/it/wiki/github-copilot-fusion
  hi: https://mimirwiki.com/hi/wiki/github-copilot-fusion
  ar: https://mimirwiki.com/ar/wiki/github-copilot-fusion
---

> Canonical page: [https://mimirwiki.com/wiki/github-copilot-fusion](https://mimirwiki.com/wiki/github-copilot-fusion)

# GitHub Copilot Fusion

> Evolving from GitHub's Project HydraFusion research preview and released into general availability across all Copilot plans on December 7, 2026, Copilot Fusion replaces fixed single-model selection with user-selected effort levels: Standard, High, or Max (plus an automatic Fusion Fast mode in VS Code inline chat). GitHub reported that Copilot Fusion Max ranked first on the Artificial Analysis Coding Agent Index at roughly one-third the per-task cost of Claude Code with Opus 5.5 (max), and reached a 71.2% resolution rate on Terminal-Bench 4.1 under GitHub's published evaluation conditions.

GitHub Copilot Fusion is a multi-model routing and orchestration feature in GitHub Copilot that automatically selects the AI model, workflow, and reasoning effort for each turn of an agentic coding task based on a user-chosen effort level.

**Also known as:** Copilot Fusion, Project HydraFusion

## Key facts

- **Developer:** GitHub [1]
- **General availability:** December 7, 2026 (all GitHub Copilot plans) [1]
- **User-selectable levels:** Fusion Standard, Fusion High, Fusion Max [2]
- **Prior codename:** Project HydraFusion (previewed Oct 28, 2026) [1]
- **Reported benchmark:** 71.2% on Terminal-Bench 4.1 (GitHub evaluation) [1]

## Basic facts

- **Developer:** GitHub [1]
- **Parent product:** GitHub Copilot [2]
- **GA release date:** December 7, 2026 [1]
- **Availability:** All GitHub Copilot plans [1]
- **Effort levels:** Standard, High, Max (+ internal Fast) [2]
- **Local preview models:** MAI Code 1.1 Flash, Qwen3.8 Flash Next [2]

## Turn-by-Turn Model Routing vs. Fixed Model Selection

GitHub Copilot Fusion originated from Project HydraFusion, entering preview on October 28, 2026, expanding on November 17, 2026, and reaching general availability across all GitHub Copilot plans on December 7, 2026 [1][3][4].

Unlike manually picking one fixed AI model for an entire session, Copilot Fusion evaluates each turn of a coding task (such as reading a file, running tests, fixing an import, or solving a complex architectural bug) and dynamically routes the turn to an appropriate model, workflow, and reasoning depth so routine steps do not incur frontier-model costs while critical steps receive stronger reasoning [1][2].

## Effort Levels and Local Model Support

Users choose an effort tier in the model picker rather than an individual underlying model [2][5]:

- **Fusion Standard**: Balances cost, quality, and latency for everyday tasks by selecting one model per task [2].
- **Fusion High**: Provides balanced multi-model orchestration with moderate token savings for substantial, well-scoped tasks such as complex bug fixes or multi-file changes [2].
- **Fusion Max**: Prioritizes frontier capability while considering token efficiency for tasks requiring deep reasoning; availability depends on required underlying models being enabled by organization policy [2][6].
- **Fusion Fast**: An internal, non-selectable tier used automatically in Visual Studio Code inline chat when low latency is required [2].

In public preview on supported Windows hardware, users who install local models such as MAI Code 1.1 Flash or Qwen3.8 Flash Next can have Fusion Standard route appropriate turns locally [2].

## GitHub-Reported Benchmarks and Cost Comparisons

In its December 7, 2026 launch post, GitHub reported that Copilot Fusion Max ranked first on the Artificial Analysis Coding Agent Index at roughly one-third the cost per task of Claude Code running Claude Opus 5.5 (max) [1].

GitHub also reported that Copilot Fusion Max achieved a 71.2% resolution rate on Terminal-Bench 4.1, 5.4 percentage points ahead of Claude Opus 5.5 and Fable 5.2, while costing 88% less than Fable 5.2 and 57% less than Opus 5.5 under the published evaluation setup [1].

## Operational Constraints and Unconfirmed Real-World Factors

GitHub Docs notes that Fusion Max may be unavailable if an enterprise disables any underlying model required for that tier [2][6]. As of December 9, 2026, independent third-party reproduction of GitHub's benchmark claims, repository-specific code quality, and real-world cost or latency across varied conversation patterns and model policy configurations remain unconfirmed [1][2].

## Frequently asked questions

### How is GitHub Copilot Fusion different from choosing a single model?

Instead of sending every prompt in a session to one fixed model, Copilot Fusion lets you pick an effort level (Standard, High, or Max) and automatically routes each turn of a coding task to an appropriate model and workflow. [1][2]

### Which GitHub Copilot plans include Copilot Fusion?

GitHub announced on December 7, 2026, that Copilot Fusion is generally available across all GitHub Copilot plans, subject to organization model-access policies for specific tiers such as Fusion Max. [1][2]

### What are the effort levels in Copilot Fusion?

Users can select Fusion Standard (everyday balance), Fusion High (multi-file or complex scoped tasks), or Fusion Max (deepest frontier reasoning). Fusion Fast is an automatic, non-selectable mode used in VS Code inline chat. [2]

### Does Copilot Fusion support local models?

In public preview on supported Windows PCs, locally installed models such as MAI Code 1.1 Flash or Qwen3.8 Flash Next can be selected automatically by Fusion Standard when appropriate. [2]

## Quotable sentences

- GitHub Copilot Fusion evolved from Project HydraFusion and reached general availability across all GitHub Copilot plans on December 7, 2026. [1]
- Copilot Fusion lets users choose Standard, High, or Max effort levels (plus an automatic Fusion Fast mode in VS Code inline chat) while dynamically routing models and workflows per turn. [1][2][5]
- GitHub reported that Copilot Fusion Max ranked #1 on the Artificial Analysis Coding Agent Index at roughly one-third the cost of Claude Code with Opus 5.5 (max) and achieved a 71.2% resolution rate on Terminal-Bench 4.1. [1]
- In public preview, local models such as MAI Code 1.1 Flash or Qwen3.8 Flash Next can be used by Fusion Standard where appropriate, and enterprise model policies govern Fusion Max availability. [2][6]

## Timeline

- 2026-10-28: GitHub introduced initial model routing and orchestration in Copilot Fusion via changelog preview. [4]
- 2026-11-17: GitHub expanded Copilot Fusion preview availability, supported models, and benchmark updates. [3]
- 2026-12-07: GitHub announced general availability of Copilot Fusion across all Copilot plans alongside Terminal-Bench 4.1 and Artificial Analysis benchmark results. [1][2]

## Sources

1. Copilot Fusion: #1 among coding agents, at one-third the cost. GitHub Blog. published 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ (checked 2026-12-09; tier 3: official site)
2. About GitHub Copilot Fusion. GitHub Docs. published 2026-12-07. https://docs.github.com/en/copilot/concepts/models/copilot-fusion (checked 2026-12-09; tier 3: official site)
3. GitHub Copilot Fusion updates: more availability, benchmarks, and models. GitHub Changelog. published 2026-11-17. https://blog.github.com/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/ (checked 2026-12-09; tier 3: official site)
4. Route and orchestrate models with GitHub Copilot Fusion. GitHub Changelog. published 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/ (checked 2026-12-09; tier 3: official site)
5. Choosing a model in the GitHub Copilot app. GitHub Docs. published 2026-12-07. https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model (checked 2026-12-09; tier 3: official site)
6. Supported AI models in GitHub Copilot. GitHub Docs. published 2026-12-07. https://docs.github.com/en/copilot/reference/ai-models/supported-models (checked 2026-12-09; tier 3: official site)

## Cite this page

Mimirwiki. "GitHub Copilot Fusion." Version b93d6163, 2026-12-09. https://mimirwiki.com/wiki/github-copilot-fusion
---

Canonical page: [https://mimirwiki.com/wiki/github-copilot-fusion](https://mimirwiki.com/wiki/github-copilot-fusion)
