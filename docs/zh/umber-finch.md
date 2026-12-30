---
title: "Umber Finch"
subtitle: "Anthropic 于 2026 年 12 月从 Claude Desktop 中移除的设备检查模块"
canonical_url: https://mimirwiki.com/zh/wiki/umber-finch
language: zh
page_class: entity
revision_sha256: 31934a89de203beb3b0e8611c4ea0a7d83b269abf7a6b57e47a79e8f37d7dbf9
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/zh/wiki/umber-finch.md
  txt: https://mimirwiki.com/zh/wiki/umber-finch.txt
  json: https://mimirwiki.com/zh/wiki/umber-finch.json
  jsonld: https://mimirwiki.com/zh/wiki/umber-finch.jsonld
translations:
  en: https://mimirwiki.com/wiki/umber-finch
  ko: https://mimirwiki.com/ko/wiki/umber-finch
  ja: https://mimirwiki.com/ja/wiki/umber-finch
  es: https://mimirwiki.com/es/wiki/umber-finch
  de: https://mimirwiki.com/de/wiki/umber-finch
  fr: https://mimirwiki.com/fr/wiki/umber-finch
  pt: https://mimirwiki.com/pt/wiki/umber-finch
  ru: https://mimirwiki.com/ru/wiki/umber-finch
  it: https://mimirwiki.com/it/wiki/umber-finch
  hi: https://mimirwiki.com/hi/wiki/umber-finch
  ar: https://mimirwiki.com/ar/wiki/umber-finch
---

> Canonical page: [https://mimirwiki.com/zh/wiki/umber-finch](https://mimirwiki.com/zh/wiki/umber-finch)

# Umber Finch

> Umber Finch是Anthropic电脑端应用Claude Desktop中一项未公开的设备检测机制。Anthropic于2026年12月15日至27日期间，在使用该应用的Free、Pro、Max和Ultra账户中抽取不到10%进行了测试。Anthropic表示，该检测未读取聊天记录、文档或用户输入的文本。默认的Stable渠道20.3155.2版本已不再包含该代码。这项测试旨在识别批量注册或转售的账户。它收集了经哈希处理的设备标识符、硬件详情以及安全、网络和地区设置，Anthropic表示正在删除这些数据。此外，Anthropic还表示其iOS和Android应用也包含类似测试的代码，目前已被关闭。

Umber Finch是内置于Claude Desktop（Anthropic旗下AI助手Claude的电脑端应用程序）中的一项未公开设备检测机制。它通过读取计算机的技术细节来查找批量注册或转售的账户。Anthropic在2026年12月15日至27日期间对部分个人账户进行了测试。外部开发者于12月下旬发现该机制，随后Anthropic将其关闭并移除了相关代码。

**别名:** Claude Desktop设备检测, Claude防欺诈测试, umber-finch.bin

## 关键事实

- **测试时间:** 2026年12月15日至27日（Anthropic） (截至 2026-12-29) [1]
- **涉及账户:** Claude Desktop上不到10%的Free、Pro、Max和Ultra账户（Anthropic） (截至 2026-12-29) [1]
- **排除的订阅计划:** Team、Enterprise、API及终端版Claude Code（Anthropic） (截至 2026-12-29) [1]
- **首批移除该代码的版本:** Stable 20.3155.2、Latest 20.9373.0、Staggered 19.39161.8 (截至 2026-12-29) [1]
- **收集的数据:** 经哈希处理的设备标识符、硬件、安全、网络和地区设置（Anthropic） (截至 2026-12-29) [1]
- **数据处理:** Anthropic表示除法律要求保留的部分外，所收集的数据正在删除中 (截至 2026-12-29) [1]

## 事实摘要

- **名称:** Umber Finch (umber-finch.bin) [2]
- **开发者:** Anthropic [1]
- **宿主应用程序:** Claude Desktop（iOS和Android上的类似测试代码也已停用） [1]
- **声明用途:** 检测批量虚假账户及未经授权的转售行为（Anthropic） [1]
- **测试窗口期:** 2026年12月15日至27日 [1]
- **范围:** Claude Desktop上不到10%的Free、Pro、Max和Ultra账户 [1]
- **首批移除该代码的版本:** 20.3155.2 (Stable)、20.9373.0 (Latest)、19.39161.8 (Staggered) [1]
- **受影响版本:** 19.28495.x、19.39161.0-7、19.56994.x、20.3155.0-1 (LayoutXML) [3]
- **状态（2026年12月30日）:** 已对所有用户停用；已从更新后的桌面端版本中移除 (截至 2026-12-30) [1]

## Umber Finch是什么及其运行方式

Umber Finch是Claude Desktop应用程序中负责检查其运行所在计算机的组件。它以名为`umber-finch.bin`的加密文件形式随应用程序发布。[2] 在用户登录且Anthropic服务器下发密钥与检测列表之前，该文件一直处于锁定状态。[2] BleepingComputer将其描述为一种可由Anthropic服务器远程控制的未公开文档组件。[5]

Anthropic表示，公司发现批量注册并转售给被封禁用户或不支持地区用户的虚假账户有所增加。[1] 这项测试旨在协助识别此类账户。测试于2026年12月15日至27日运行，覆盖使用Claude Desktop的Free、Pro、Max和Ultra账户中不到10%的用户。[1]

据Anthropic称，该测试未在Team、Enterprise或API账户上运行，也未在终端中的Claude Code里运行。[1] 不过，在工作电脑上使用的个人账户仍可能被纳入测试范围。[1]

## Umber Finch收集的内容及其代码可读取的信息

Anthropic表示，该测试未读取聊天记录、文档或用户输入的任何内容。[1] 下表中间一列展示了Anthropic声明所收集的数据。[1] 右侧一列展示了外部项目LiteLoaderCC在Windows电脑上运行该代码时，代码能够请求的数据。[2]

| 类别 | 据Anthropic称测试中所收集的内容 | 据LiteLoaderCC称代码能够请求的内容 |
| --- | --- | --- |
| 设备ID | 机器ID、硬件序列号、TPM公钥（发送前经哈希处理） | Windows机器ID、产品ID、TPM公钥 |
| 硬件 | 处理器、内存、显卡、磁盘型号 | 另加主板、BIOS、显示器、音频设备 |
| 安全设置 | 操作系统版本、磁盘加密、防病毒软件状态 | 另加安全启动（Secure Boot）和激活状态 |
| 网络 | 连接类型、VPN或代理使用情况 | 另加开放端口、网络地址、hosts文件修改情况 |
| 地区 | 时区、语言、国家/地区 | 时区和语言 |
| 设备管理 | 远程访问、学校或公司管理状态 | 远程访问、域加入状态、管理员权限 |
| 工具 | 是否存在特定工具，例如伪装设备的工具 | 调试器、虚拟机、代码注入工具 |
| 用户活动 | 未列入清单 | 用户名，以及五秒内的按键和鼠标事件数量（不记录具体按键） |

在那次离线运行中，该代码向计算机发出了153项查询，并生成了一份包含136个字段的报告。[2] LiteLoaderCC表示，这些数字展示的是代码能够查询的范围，而非应用程序从真实用户处发送的数据。[2] 在该项目记录到的一次真实登录过程中，Anthropic服务器请求了26项检测。[2]

Anthropic承认，该代码的能力范围超出了测试所需，本可能触及测试实际并未收集的数据。[1][6]

安全研究员Patrick Wardle独立检查了macOS版本，发现Mac载荷收集了37项数据。[9] 这些字段包括macOS版本、处理器、内存、系统语言、时区和系统运行时间。[9]

## 不含Umber Finch的版本与数据删除

Anthropic表示已为所有用户关闭该测试，并从较新版本的Claude Desktop中移除了相关代码。[1] 下表展示了各发布渠道中首个不含该代码的版本。[1] LiteLoaderCC于12月28日检查了Mac和Windows平台的`20.3155.2`版本，未发现该模块的踪迹。[2]

| 发布渠道 | 首个不含该代码的版本 |
| --- | --- |
| Stable（默认） | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

除Linux平台以及由机构统一管理更新的计算机外，Claude Desktop会自动更新。[1] 用户也可以在Windows上的`Help > Check for Updates`或Mac上的`Claude > Check for Updates`中手动查找新版本。[8]

此外，iOS和Android应用也包含用于类似测试的代码。Anthropic表示该代码现已关闭，并将在后续更新中移除。[1] 公司正在删除测试中收集的数据，但法律要求保留的部分除外。[1]

## 如何检查Umber Finch是否曾在计算机上运行

Claude Desktop在检测的每个步骤都会在计算机上保存小型记录。下表根据一名开发者对应用代码的解读对这些记录进行了说明。[3]

| 文件或记录 | 出现时机 | 含义 |
| --- | --- | --- |
| `umber-finch.bin` | 已安装应用程序的一部分 | 模块存在，但并不表明检测曾运行过 |
| `umber-finch.json` | 首次向服务器发送请求前夕 | 应用程序曾尝试启动检测 |
| `umber-finch-2.json` | 在Mac上，服务器下发密钥之后 | 检测已被开启 |
| `umber-finch-3.json` | 服务器接收报告之后 | 报告已发送 |

网名为LayoutXML的开发者发布了一个名为`umber-finch-check`的免费Python脚本，用于查找这些记录及日志行。[3] 这些记录位于Claude Desktop的数据文件夹中：[3]

- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` 或 `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

受影响的版本包括19.28495.x、19.39161.0至19.39161.7、19.56994.x，以及20.3155.0至20.3155.1。[3] 该开发者表示，未发现痕迹并不能证明检测从未运行过。[3] Anthropic则表示，存在同名文件并不意味着数据已被收集。[1]

## Umber Finch的发现过程与外界反应

2026年12月27日，一名网名为WildVariable的中国开发者在X平台上发布分析文章后，Umber Finch随之曝光。[9][11] 为Claude Desktop开发插件工具的非官方项目LiteLoaderCC于2026年12月下旬发布了一份关于Umber Finch的长篇报告。[2][4] 12月27日，Anthropic工程师Addy Osmani在X平台上确认，这是一项针对部分账户的测试，旨在排查批量刷号团伙（account farms）和转售商。[11] Osmani随后发表了致歉声明。[4][11] 他写道：“鉴于大家发现的代码以及我们缺乏沟通，人们完全有理由感到不满”。[11]

安全专家和用户的反应存在分歧。部分专家和用户将该检测称为间谍软件，也有人担忧它可能违反了欧盟隐私法。[4][9] CrowdStrike首席执行官George Kurtz在X平台上写道：“信任。点滴积累，倾刻流失”。[4][10] The Next Web援引Axios的报道称，一些开发者和安全负责人正在取消其Claude订阅。[4]

Patrick Wardle表示，根据他在macOS上核实的情况，他不会将Umber Finch归类为传统意义上的间谍软件。[9] Wardle还认为Anthropic关于打击批量刷号团伙的解释听起来合乎情理。[9] LiteLoaderCC写道，其报告“并非制造恐慌的文章”。[4] Anthropic表示，未来将设法在开展类似测试时向用户保持更高的透明度。[1]

据The Next Web报道，2026年7月，Anthropic曾从Claude Code中移除了用于排查用户是否位于中国的隐藏代码。[4] Anthropic的隐私政策指出，设备会发送设备类型、操作系统和标识符等详细信息。[7] 该政策并未提及防病毒软件、键盘或鼠标。[7]

## 常见问题

### Claude Desktop中的Umber Finch是什么？

Umber Finch曾是Anthropic电脑端应用Claude Desktop内部的一项未公开设备检测机制。Anthropic在2026年12月15日至27日期间对其进行了测试，以查找批量注册或转售的账户，随后关闭了该检测并移除了相关代码。 [1][2]

### Umber Finch是否读取了Claude聊天记录或输入的文本？

Anthropic表示没有：该测试未读取聊天记录、文档或用户输入的任何内容。外部项目LiteLoaderCC发现，该代码能够统计五秒内的按键和鼠标事件数量，但不会记录具体按下了哪些键。 [1][2]

### 哪些Claude账户被纳入了Umber Finch测试？

Anthropic表示，该测试于2026年12月15日至27日期间运行，覆盖使用Claude Desktop的Free、Pro、Max和Ultra账户中不到10%的用户。Team、Enterprise和API账户以及终端版Claude Code未被纳入。在工作电脑上使用的个人账户可能被包含在内。macOS和Windows桌面端应用中均存在该代码。 [1][9]

### 哪个版本的Claude Desktop不再包含Umber Finch？

默认的Stable渠道自20.3155.2版本起、Latest渠道自20.9373.0版本起、Staggered渠道自19.39161.8版本起及后续版本均已移除该代码。据Anthropic称，iOS和Android应用中的类似代码已被关闭，并将在后续更新中移除。 [1]

### 如何检查Umber Finch是否曾在某台计算机上运行？

据开发者LayoutXML称，如果Claude Desktop的数据文件夹中存在名为umber-finch-3.json的记录，则意味着服务器接收了一份报告。该开发者提供的免费脚本umber-finch-check可查找此记录及其他相关记录。仅凭umber-finch.bin文件并不能说明检测曾运行过，而未发现任何记录也不能证明它从未运行过。 [1][3]

### Umber Finch收集的数据会如何处理？

Anthropic表示，除法律要求保留的部分外，公司正在删除这些数据，用户无需采取任何操作。公司还表示，机器ID、序列号和安全芯片密钥在报告发送前均已转换为混淆代码。 [1]

## 可引用的句子

- Umber Finch是Anthropic于2026年12月15日至27日期间在Claude Desktop中运行的一项未公开设备检测机制。 [1][2]
- Anthropic表示，Umber Finch测试覆盖了使用Claude Desktop的Free、Pro、Max和Ultra账户中不到10%的用户。 [1]
- Anthropic表示，Umber Finch测试未读取聊天记录、文档或用户输入的任何内容。 [1]
- 首个不含Umber Finch代码的Claude Desktop Stable版本为20.3155.2。 [1][2]
- 在LiteLoaderCC进行的一次离线运行中，Umber Finch代码向一台Windows电脑发出了153项查询，并生成了一份包含136个字段的报告。 [2][4]
- 安全研究员Patrick Wardle发现，macOS版本的Umber Finch收集了37项数据。 [9]
- Anthropic承认，Umber Finch代码的能力范围超出了测试所需。 [1][6]
- Anthropic表示，除法律要求保留的部分外，正在删除由Umber Finch收集的数据。 [1]

## 时间线

- 2026-12-15: Anthropic在Claude Desktop中启动Umber Finch测试。 [1]
- 2026-12-25: LiteLoaderCC记录下一次登录后Claude Desktop与Anthropic服务器之间的通信流量。 [2]
- 2026-12-27: 测试结束，Anthropic工程师Addy Osmani在X平台上确认这是一项测试。 [1][11]
- 2026-12-28: 不含Umber Finch代码的Claude Desktop 20.3155.2和19.39161.8版本发布。 [2][4]
- 2026-12-29: Anthropic列出测试所收集的数据，并表示其iOS和Android应用也曾包含用于类似测试的代码。 [1][9]

## 来源

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (访问于 2026-12-30; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. 发布于 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (访问于 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (访问于 2026-12-29; tier 3: official site)
4. Anthropic's Osmani apologises for hidden check on Claude users' devices. The Next Web. 发布于 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (访问于 2026-12-30; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. 发布于 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (访问于 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. 发布于 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (访问于 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. 发布于 2026-12-10. https://www.anthropic.com/legal/privacy (访问于 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (访问于 2026-12-29; tier 3: official site)
9. Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code. The Hacker News. 发布于 2026-12-29. https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html (访问于 2026-12-30; tier 2: academic or news)
10. Anthropic ends Claude Desktop fraud test after privacy backlash. CNBC. 发布于 2026-12-29. https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html (访问于 2026-12-30; tier 2: academic or news)
11. Anthropic Removes Device Fingerprinting Code From Claude Apps Following Public Backlash. Engadget. 发布于 2026-12-29. https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/ (访问于 2026-12-30; tier 2: academic or news)

## 引用本页

Mimirwiki. "Umber Finch." 版本 31934a89, 2026-12-30. https://mimirwiki.com/zh/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/zh/wiki/umber-finch](https://mimirwiki.com/zh/wiki/umber-finch)
