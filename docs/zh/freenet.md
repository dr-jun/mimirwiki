---
title: "Freenet (Freenet 1.0)"
subtitle: "基于 Rust 的去中心化点对点网络平台，于 2026 年 12 月 25 日发布 v1.0.0 版本，独立于旧版基于 Java 的 Hyphanet"
canonical_url: https://mimirwiki.com/zh/wiki/freenet
language: zh
page_class: entity
revision_sha256: 35968aedf1da8f2dd6f9ad8252d4b95fa815f405cdc8dba1efd66bce5595ff10
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/zh/wiki/freenet.md
  txt: https://mimirwiki.com/zh/wiki/freenet.txt
  json: https://mimirwiki.com/zh/wiki/freenet.json
  jsonld: https://mimirwiki.com/zh/wiki/freenet.jsonld
translations:
  en: https://mimirwiki.com/wiki/freenet
  ko: https://mimirwiki.com/ko/wiki/freenet
  ja: https://mimirwiki.com/ja/wiki/freenet
  es: https://mimirwiki.com/es/wiki/freenet
  de: https://mimirwiki.com/de/wiki/freenet
  fr: https://mimirwiki.com/fr/wiki/freenet
  pt: https://mimirwiki.com/pt/wiki/freenet
  ru: https://mimirwiki.com/ru/wiki/freenet
  it: https://mimirwiki.com/it/wiki/freenet
  hi: https://mimirwiki.com/hi/wiki/freenet
  ar: https://mimirwiki.com/ar/wiki/freenet
---

> Canonical page: [https://mimirwiki.com/zh/wiki/freenet](https://mimirwiki.com/zh/wiki/freenet)

# Freenet (Freenet 1.0)

> Freenet 1.0（freenet-core v1.0.0）发布于 2026 年 12 月 25 日，允许用户运行的节点共同共享带宽、存储和算力，无需中心化服务器即可托管可通过浏览器实时访问的应用。首发列出的生态应用包括 River（群聊）、Atlas（收录超 180 款应用与出版物的发现目录）、Delta、freenet-git、Fora、Freebird 和 FreeHole。与 Hyphanet（原版 Freenet）不同，重构后的 Rust 架构不保证强网络层匿名性。river.freenet.org 和 atlas.freenet.org 等网页网关提示托管密钥以加密形式保存在网关服务器上，完整隐私需在本地安装 Freenet 节点。独立安全审计与大规模性能基准测试尚未得到确认。

Freenet（v1.0.0，核心代码库为 freenet/freenet-core）是由伊恩·克拉克（Ian Clarke）于 2026 年 12 月 25 日推出的基于 Rust 且采用 AGPL 许可的去中心化点对点平台，旨在为实时应用提供无需服务器的万维网替代方案。它取代了旧代号 Locutus，且独立于 1999 年最初基于 Java 的匿名数据存储项目，后者现以 Hyphanet 之名独立延续。

**别名:** Freenet 1.0, freenet-core, Locutus

## 关键事实

- **最新发布:** v1.0.0（2026 年 12 月 25 日，结束 Alpha 阶段） [6]
- **语言与许可:** Rust / AGPLv3（基于 Freenet 构建的应用不强制使用 AGPL） [1]
- **GitHub 热度:** 3,229 星标、205 分支、44 关注（截至 2026 年 12 月 26 日） (截至 2026-12-26) [5]
- **核心应用:** River、Atlas（收录超 180 项）、Delta、freenet-git [3]
- **旧版项目分立:** 1999 年原版 Java Freenet 于 2023 年更名为 Hyphanet [10]
- **支持平台:** Windows、macOS、Linux、Docker、Nix（暂无移动端应用） [6]

## 事实摘要

- **创始人:** 伊恩·克拉克（Ian Clarke，Freenet Project Inc.，501(c)(3) 非营利组织） [3]
- **核心代码库:** github.com/freenet/freenet-core [5]
- **曾用代号:** Locutus（截至 2023 年） [1]
- **核心许可证:** GNU Affero 通用公共许可证（AGPLv3） [1]
- **v1.0.0 发布时间:** 2026 年 12 月 25 日（15:58 UTC） [6]
- **旧版对应项目:** Hyphanet（原版基于 Java 的 Freenet） [10]
- **支持客户端:** 网页浏览器或调用 Freenet API 的原生应用 [3]
- **移动端支持:** 暂无（截至 v1.0.0） [6]

## Freenet 1.0 的发布与无服务器点对点架构

**2026 年 12 月 25 日**，创始人伊恩·克拉克（Ian Clarke）宣布发布 **Freenet 1.0**（`freenet/freenet-core` `v1.0.0`，在历经一年的实时网络测试后正式结束 Alpha 阶段）。[3][6] 该项目使用 **Rust** 重构并以 **AGPLv3** 许可证开源（截至 2026 年 12 月 26 日，`freenet-core` 拥有 **3,229 星标**、**205 分支**和 **44 关注**，同时 `freenet/web` 拥有 369 星标），其定位是去中心化计算与应用层，而非静态文件存储系统。[1][2][5][7]

每位运行节点的用户都会贡献一小部分带宽、存储和处理能力，使应用程序分布在对等节点之间，无需任何中心服务器或运营商拥有它们。[3] 用户可通过标准网页浏览器或调用 Freenet API 的原生客户端访问应用，且 `1.0` 版本承诺对已部署的合约（contract）和委托（delegate）接口保持**向后兼容**。[3] `v1.0.0` 版本提供了适用于 **Windows（`freenet.exe`）、macOS（`Freenet.dmg`）和 Linux** 的桌面安装程序以及 Docker 和 Nix 部署指南，并说明目前**暂无移动端应用**。[6]

## 生态应用（River、Atlas、Delta、freenet-git）与网关信任边界

Freenet 官方网站和发布公告重点展示了已在网络上实时运行的点对点应用程序：[3][4]

- **River**：去中心化群聊应用，旨在提供类似 Signal 或 WhatsApp 的体验，且无中心化运营方。[3][4]
- **Atlas**：网络内置的发现目录，收录了**超过 180 个**应用、博客和出版物。[3]
- **Delta 与 freenet-git**：与多款社区应用一同受到重点推荐，社区应用涵盖论坛/贴图版（`Fora`）、游戏（`FreeChess`、`VoxRedux`）、协作画布（`FreePlace`）、加密文件传输（`FreeHole`）、微博客（`Freebird`）以及搜索（`clover-search`）。[3][4]

托管的网页网关允许访客在安装节点前预览应用，但 **`atlas.freenet.org`** 和 **`river.freenet.org`** 均显示明确警告，指出数据和账户访问密钥**“加密存储于本服务器。请安装 Freenet 以获得完整隐私。”**（Atlas 同时注明网关控制者可读取存储在服务器上的访问密钥）。[6][8][9]

## 与旧版 Freenet（Hyphanet）的区别

独立科技媒体报道（OpenNET）及旧版团队的官方网站均强调，**Freenet 1.0** 与 **Hyphanet** 虽有历史渊源，但属于截然不同且相互独立的系统。[1][10]

| 维度 | Hyphanet（1999 年原版 Freenet） | Freenet 1.0（曾用代号 Locutus） |
| --- | --- | --- |
| 编程语言 | Java [1] | Rust（`freenet-core`，AGPLv3） [1][2] |
| 核心定位 | 抗审查匿名数据存储与静态站点（开放网络 / 朋友对朋友网络） [1][10] | 实时去中心化网页应用与计算 [1][3] |
| 名称更迭 | 2023 年更名为 Hyphanet [10] | 2023 年由代号 Locutus 接管 Freenet 名称 [1][10] |
| 匿名模型 | 强隐私与强匿名保护 [10] | **不**保证强网络层匿名性 [1] |

## 实验性质、安全审计与未确认的基准测试

12 月 25 日的博客文章和 `v1.0.0` 发行说明均明确提醒，`1.0` 标志着 Alpha 阶段的结束，而非软件已臻完善：Freenet **“仍存在缺陷”**，在诸多方面仍处于**“实验性阶段”**，需要更广泛的实际使用来暴露路由和同步问题。[3][6] 截至 2026 年 12 月 26 日，该项目是否完成**独立第三方安全审计**以及**大规模网络性能或延迟基准测试**均未得到确认。[3][6]

## 常见问题

### Freenet 1.0 与旧版 Freenet（现名 Hyphanet）有何不同？

两者拥有完全独立的代码库与架构。1999 年最初基于 Java 的匿名数据存储项目于 2023 年更名为 Hyphanet；而 Freenet 1.0（曾用代号 Locutus）是为实时去中心化网页应用从头编写的 Rust 项目，不保证强网络层匿名性。 [1][10]

### River 等应用如何在没有中心服务器的情况下运行？

每位运行 Freenet 节点的用户都会贡献带宽、存储和算力，使应用程序分布在参与的对等节点上，而非托管在企业云服务器上。1.0 版本还承诺对已部署的合约和委托接口保持向后兼容。 [3]

### 使用网页网关与在本地安装 Freenet 节点在隐私上有何区别？

river.freenet.org 和 atlas.freenet.org 等托管网关会将用户的访问密钥加密存储在网关服务器上，因此网关运营方掌握该信任边界。若要获得完整的点对点隐私保护，必须在本地安装 Freenet。 [6][8][9]

### River、Atlas、Delta 和 freenet-git 分别是什么？

它们是 Freenet 生态的核心应用与组件：River 是去中心化群聊工具，Atlas 是收录了超 180 个应用与出版物的网络目录，而 Delta 和 freenet-git 则与 Fora、Freebird、FreeHole 等社区应用一同在首发时列出。 [3][4]

### Freenet 1.0 是否已达到生产级安全强化并支持移动端？

没有。v1.0.0 版本仅结束了面向 Windows、macOS、Linux、Docker 和 Nix 的 Alpha 阶段，目前尚无移动端应用；伊恩·克拉克表示该平台仍处于实验阶段且存在程序缺陷，同时独立安全审计和大规模性能基准测试也未得到确认。 [3][6]

## 可引用的句子

- Freenet 1.0（freenet/freenet-core v1.0.0）于 2026 年 12 月 25 日发布，是一个基于 Rust、采用 AGPLv3 许可的去中心化点对点无服务器实时应用平台。 [1][2][3][6]
- Freenet 1.0（曾用代号 Locutus）独立于 1999 年原版基于 Java 的 Freenet（现作为 Hyphanet 延续）；Freenet 1.0 不保证网络层匿名性。 [1][10]
- 首发列出的生态应用包括 River（群聊）、Atlas（收录超 180 个应用与出版物的目录）、Delta 和 freenet-git，可通过浏览器或原生 API 客户端访问。 [3][4]
- 托管网关 river.freenet.org 和 atlas.freenet.org 提示账户密钥加密存储在网关服务器上，并指引用户在本地安装 Freenet 以获得完整隐私。 [6][8][9]
- 截至 2026 年 12 月 26 日，Freenet 1.0 暂无移动端应用，其创始人仍将其描述为带有缺陷的实验性软件，且缺乏经确认的独立安全审计或大规模性能基准测试。 [3][6]

## 时间线

- 1999: 原版 Freenet 项目启动，定位为去中心化匿名数据存储系统。 [1][10]
- 2023: 原版 Java Freenet 团队将其网络更名为 Hyphanet，而全新的 Rust 重构项目（代号 Locutus）正式启用 Freenet 名称。 [1][10]
- 2026-12-25: 伊恩·克拉克发布 Freenet 1.0（freenet/freenet-core v1.0.0），结束 Alpha 阶段并承诺合约向后兼容。 [3][6]
- 2026-12-26: OpenNET 与 XERJ 报道 Freenet 1.0；freenet-core 在 GitHub 上达到 3,229 星标。 [1][2][5]

## 来源

1. Freenet 1.0 release news. OpenNET. 发布于 2026-12-26. https://opennet.ru/opennews/art.shtml?num=67019 (访问于 2026-12-26; tier 2: academic or news)
2. Freenet 1.0: Rust peer-to-peer web. XERJ. 发布于 2026-12-26. https://xerj.org/rust/freenet-1-0-rust-p2p-web (访问于 2026-12-26; tier 2: academic or news)
3. Freenet 1.0. Freenet Project Inc.. 发布于 2026-12-25. https://freenet.org/about/news/freenet-1-0/ (访问于 2026-12-26; tier 3: official site)
4. Freenet official homepage. Freenet Project Inc.. https://freenet.org/ (访问于 2026-12-26; tier 3: official site)
5. freenet/freenet-core repository. GitHub. https://github.com/freenet/freenet-core (访问于 2026-12-26; tier 3: official site)
6. freenet-core v1.0.0 release. GitHub. 发布于 2026-12-25. https://github.com/freenet/freenet-core/releases/tag/v1.0.0 (访问于 2026-12-26; tier 3: official site)
7. freenet/web repository. GitHub. https://github.com/freenet/web (访问于 2026-12-26; tier 3: official site)
8. Atlas web gateway (Freenet). Freenet Project Inc.. https://atlas.freenet.org/ (访问于 2026-12-26; tier 3: official site)
9. River web gateway (Freenet). Freenet Project Inc.. https://river.freenet.org/ (访问于 2026-12-26; tier 3: official site)
10. Hyphanet (original Freenet). Hyphanet Project. https://www.hyphanet.org/ (访问于 2026-12-26; tier 3: official site)

## 引用本页

Mimirwiki. "Freenet (Freenet 1.0)." 版本 35968aed, 2026-12-26. https://mimirwiki.com/zh/wiki/freenet
---

Canonical page: [https://mimirwiki.com/zh/wiki/freenet](https://mimirwiki.com/zh/wiki/freenet)
