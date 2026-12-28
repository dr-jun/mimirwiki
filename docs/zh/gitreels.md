---
title: "GitReels"
subtitle: "将 GitHub 代码库转化为 20 秒动画短片的网络服务"
canonical_url: https://mimirwiki.com/zh/wiki/gitreels
language: zh
page_class: entity
revision_sha256: a58540b68f1cf1685ce241ae592e5d77fa5d285326befa7572a966d06dc4d95c
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/gitreels.md
  txt: https://mimirwiki.com/zh/wiki/gitreels.txt
  json: https://mimirwiki.com/zh/wiki/gitreels.json
  jsonld: https://mimirwiki.com/zh/wiki/gitreels.jsonld
translations:
  en: https://mimirwiki.com/wiki/gitreels
  ko: https://mimirwiki.com/ko/wiki/gitreels
  ja: https://mimirwiki.com/ja/wiki/gitreels
  es: https://mimirwiki.com/es/wiki/gitreels
  de: https://mimirwiki.com/de/wiki/gitreels
  fr: https://mimirwiki.com/fr/wiki/gitreels
  pt: https://mimirwiki.com/pt/wiki/gitreels
  ru: https://mimirwiki.com/ru/wiki/gitreels
  it: https://mimirwiki.com/it/wiki/gitreels
  hi: https://mimirwiki.com/hi/wiki/gitreels
  ar: https://mimirwiki.com/ar/wiki/gitreels
---

> Canonical page: [https://mimirwiki.com/zh/wiki/gitreels](https://mimirwiki.com/zh/wiki/gitreels)

# GitReels

> GitReels（gitreels.com）可将 GitHub 项目转化为 20 秒的动画介绍视频，由 Claude 读取项目的 README 文件生成。使用时只需将项目网址中的“hub”替换为“reels”，即将 github.com/owner/repo 改为 gitreels.com/owner/repo。若该项目尚无短片，可通过 GitHub 账号登录并生成。短片支持下载为 WebP 或 MP4 格式，任何人都可以通过拉取请求（pull request）提议将短片添加至项目的 README 中。2026 年 12 月 28 日，其主页展示了 546 个新短片。

GitReels（gitreels.com）是一项网络服务，可制作时长 20 秒的动画短片（称为 reel），用于介绍 GitHub 软件项目。[Claude](/wiki/claude) 会读取项目的 README 文件，展示该项目的功能及实用价值。生成的短片可置于 README 顶部，也可下载为 WebP 图像或 MP4 视频。

**别名:** gitreels.com, GitReels README 短片生成器

## 关键事实

- **网站与网址规则:** gitreels.com/owner/repo（将 hub 替换为 reels） [1]
- **短片时长与格式:** 20 秒短片；支持 WebP 和 MP4 下载 [2]
- **公开目录（2026-12-28）:** 主页展示 546 个新短片 (截至 2026-12-28) [1]
- **文字广告费率:** 税前每周 29 美元（通过 Polar 支付） (截至 2026-12-28) [6]
- **报告访客数:** 自 2026-12-10 起共 3,661 人次（网站自行公布的数据） (截至 2026-12-28) [6]

## 事实摘要

- **名称:** GitReels [1]
- **类型:** 网络服务 [1]
- **网站:** https://gitreels.com/ [1]
- **网址格式:** gitreels.com/owner/repo [1]
- **AI 读取工具:** Claude（读取代码库 README） [1]
- **输出格式:** 20 秒短片、WebP、MP4、README 徽章 [2]
- **界面语言:** 英语、韩语、中文 [1]
- **登录方式:** GitHub 账号 [3]
- **赞助文字广告:** 税前每周 29 美元（最多 6 条轮播广告） (截至 2026-12-28) [6]
- **相关工具:** dr-jun/awesome-showreels（MIT 许可证） [4]

## GitReels 简介

GitReels（`gitreels.com`）是一项为 GitHub 代码库生成 20 秒动画介绍视频（称为短片，即 reel）的网络服务。[1] [Claude](https://mimirwiki.com/zh/wiki/claude) 会读取每个代码库的 README 文件，并生成一段简短的动态图形摘要，展示该项目的功能及其重要意义。[1]

该网站提供英语（`EN`）、韩语（`한`）和中文（`中`）界面。[1] 根据其 `robots.txt` 文件，GitReels 允许自动爬虫抓取代码库页面，仅屏蔽 `/api/` 路径。[7]

## 如何在 GitReels 上创建和下载短片

GitReels 采用网址替换工作流程来创建或打开代码库的短片页面。[1][3]

1. 打开一个 GitHub 代码库网址（例如 `github.com/owner/repo`），将 `hub` 改为 `reels`，使其变为 `gitreels.com/owner/repo`。[1] 2. 如果该代码库尚无短片，可使用 GitHub 账号登录并请求生成。[3] 登录后，代码库所有者还可以上传自己制作的短片。[2][3] 3. 生成完成后，短片页面会保留同一代码库的多个短片版本（例如在 `dr-jun/awesome-showreels` 上保留了 `v1` 至 `v4` 版本）。[2] 4. 完成的短片可下载为 `WebP`（动态图像）或 `MP4`（视频）格式。[2]

## 将 GitReels 添加至 README 与发送拉取请求

GitReels 提供可直接复制的 `GitHub HTML` 和 `Markdown` 代码片段，用于放置在代码库 `README.md` 文件的顶部，同时还提供“Made with GitReels”和“Reel of the Week”等徽章。[2]

即使访客并非代码库的所有者，GitReels 也提供一键式按钮，支持通过拉取请求（pull request，即 GitHub 上的修改提议）建议添加该短片。[2] 该提议会发送给代码库所有者，由其决定合并或关闭。[2]

## GitReels 公开目录、排行榜与个人收藏库

截至 2026 年 12 月 28 日，GitReels 主页展示了 546 个新短片，支持按随机（Random）、最新（Newest）、最多星标（Most stars）、最多观看（Most watched）和名称（Name）排序。[1]

GitReels 会追踪在 README 中嵌入短片的代码库，并按每周观看量和总观看量对其进行排名。[3][5] 每周五，排名前 10 的代码库会获得“Reel of the Week”（每周精选短片）徽章。[3][5] 访客还可以在 `Library`（收藏库）页面中将保存或点赞的短片整理到文件夹中；未登录时，收藏库仅保存在当前浏览器中，使用 GitHub 登录后则可跨设备同步。[5]

## GitReels 广告服务与 awesome-showreels 工具

GitReels 以税前每周 29 美元的价格出售轮播文字广告（通过 Polar 处理支付），最多设有六个赞助广告位，在宽屏设备上显示于页面侧边，在短片页面上则显示于 README 下方。[6] 2026 年 12 月 28 日，广告页面显示自 2026 年 12 月 10 日以来共有 3,661 名访客（此为该网站自行公布的数据）。[6]

网站上的“How reels are made”（短片制作方式）链接指向 GitHub 代码库 `dr-jun/awesome-showreels`。[1][4] `awesome-showreels` 采用 MIT 许可证发布，是一款适用于 Claude Code、Codex CLI 和 Gemini CLI 的智能体技能（agent skill），可将代码库、论文或创意转化为 MP4 展示短片（showreel）。[4]

## 常见问题

### 什么是 GitReels？

GitReels（gitreels.com）是一项网络服务，通过让 Claude 读取各个 GitHub 代码库的 README 文件，为代码库创建 20 秒的动画介绍视频（短片）。它支持英语、韩语和中文界面。 [1]

### 如何为我的 GitHub 代码库制作短片？

将代码库网址中的“hub”替换为“reels”，使 github.com/owner/repo 变为 gitreels.com/owner/repo。如果尚无短片，可使用 GitHub 登录以生成一个；如果你是该代码库的所有者，也可以上传自己制作的短片。 [1][2][3]

### 我需要登录吗？

浏览现有短片无需登录，保存或点赞的短片也可以保留在本地浏览器中。但如果要为尚无短片的代码库生成短片、上传自己的短片、发送拉取请求建议或跨设备同步收藏库，则需要使用 GitHub 账号登录。 [2][3][5]

### 我可以将短片下载为视频吗？

可以。短片页面提供 WebP（动态图像）和 MP4（视频）两种格式的下载，并会保留代码库短片的多个版本（例如 v1 至 v4）。 [2]

### 如何将短片添加到不属于我的 README 中？

在短片页面上，复制 GitHub HTML 或 Markdown 代码片段，或使用一键建议按钮向代码库所有者发送拉取请求（GitHub 上的修改提议）。所有者可以接受并合并该请求，也可以将其关闭。 [2]

### 什么是 Reel of the Week（每周精选短片）？

GitReels 会根据每周观看量对在 README 中嵌入短片的代码库进行排名。每周五，排名前 10 的代码库将获得“Reel of the Week”徽章。 [2][3][5]

## 可引用的句子

- GitReels（gitreels.com）通过让 Claude 读取 README 文件，为 GitHub 代码库创建 20 秒的动画介绍短片。 [1]
- 将 GitHub 网址中的“hub”改为“reels”（即将 github.com/owner/repo 改为 gitreels.com/owner/repo）即可打开该代码库的短片页面；当短片尚不存在时，需登录 GitHub 才能生成新短片。 [1][3]
- GitReels 提供 WebP 和 MP4 格式下载，并为每个代码库保留多个短片版本，例如 dr-jun/awesome-showreels 上的 v1 至 v4 版本。 [2]
- GitReels 提供可复制的 GitHub HTML 和 Markdown README 代码片段，并为非代码库所有者的贡献者提供一键式拉取请求建议流程。 [2]
- 截至 2026 年 12 月 28 日，GitReels 主页展示了 546 个新短片，可按随机、最新、最多星标、最多观看和名称排序。 [1]
- GitReels 按每周观看量对在 README 中嵌入短片的代码库进行排名，并在每周五向排名前 10 的代码库授予 Reel of the Week 徽章。 [3][5]
- GitReels 通过 Polar 以税前每周 29 美元的价格出售轮播文字广告，并在其广告页面上报告自 2026 年 12 月 10 日以来共有 3,661 名访客。 [6]
- GitReels 将“How reels are made”链接至采用 MIT 许可证的代码库 dr-jun/awesome-showreels，这是一款适用于 Claude Code、Codex CLI 和 Gemini CLI 的技能，用于创建 MP4 展示短片。 [1][4]

## 来源

1. GitReels: any GitHub repo, a 20-second reel. GitReels. https://gitreels.com/ (访问于 2026-12-28; tier 3: official site)
2. dr-jun/awesome-showreels · GitReels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (访问于 2026-12-28; tier 3: official site)
3. expo/expo · GitReels. GitReels. https://gitreels.com/expo/expo (访问于 2026-12-28; tier 3: official site)
4. GitHub - dr-jun/awesome-showreels: Agent skill for Claude Code, Codex & Gemini CLI that turns any repo, paper, or idea into a styled MP4 showreel.. GitHub. https://github.com/dr-jun/awesome-showreels (访问于 2026-12-28; tier 3: official site)
5. Your library · GitReels. GitReels. https://gitreels.com/library (访问于 2026-12-28; tier 3: official site)
6. Advertise on GitReels · GitReels. GitReels. https://gitreels.com/advertise (访问于 2026-12-28; tier 3: official site)
7. GitReels robots.txt. GitReels. https://gitreels.com/robots.txt (访问于 2026-12-28; tier 3: official site)

## 引用本页

Mimirwiki. "GitReels." 版本 a58540b6, 2026-12-28. https://mimirwiki.com/zh/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/zh/wiki/gitreels](https://mimirwiki.com/zh/wiki/gitreels)
