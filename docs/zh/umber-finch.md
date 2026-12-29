---
title: "Umber Finch"
subtitle: "Anthropic 于 2026 年 12 月从 Claude Desktop 中移除的设备检查模块"
canonical_url: https://mimirwiki.com/zh/wiki/umber-finch
language: zh
page_class: entity
revision_sha256: 5d5943b7c681fba383f1861792fdf9f9f3f0fefe8fc1351d35ac5e3e696d2c58
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> Umber Finch 是 Anthropic 电脑端应用 Claude Desktop 中一项未公开的设备检查功能。2026 年 12 月 15 日至 27 日期间，Anthropic 在使用该应用的 Free、Pro、Max 和 Ultra 账号中抽取了不到 10% 进行测试。Anthropic 表示，该检查未读取聊天记录、文档或用户输入的文本。默认的 Stable 渠道 20.3155.2 版本已不再包含该代码。此次测试旨在查找批量创建或转售的账号。它收集了经哈希处理的设备标识符、硬件详情以及安全、网络和地区设置；Anthropic 表示正在删除这些数据。

Umber Finch 是内置于 Claude Desktop（Anthropic 旗下 AI 助手 Claude 的电脑端应用）中的一项未公开设备检查功能。它通过读取电脑的技术详情，来识别批量注册或转售的账号。2026 年 12 月 15 日至 27 日期间，Anthropic 在部分个人账号上对其进行了测试。外部开发者于 12 月下旬发现该模块后，Anthropic 随即将其关闭并移除了相关代码。

**别名:** Claude Desktop 设备检查, Claude 反欺诈测试, umber-finch.bin

## 关键事实

- **测试周期:** 2026 年 12 月 15 日至 27 日（Anthropic） (截至 2026-12-29) [1]
- **涉及账号:** Claude Desktop 上不到 10% 的 Free、Pro、Max 和 Ultra 账号（Anthropic） (截至 2026-12-29) [1]
- **排除方案:** Team、Enterprise、API 以及终端工具 Claude Code（Anthropic） (截至 2026-12-29) [1]
- **首批移除该代码的版本:** Stable 20.3155.2、Latest 20.9373.0、Staggered 19.39161.8 (截至 2026-12-29) [1]
- **收集的数据:** 经哈希处理的设备标识符，以及硬件、安全、网络和地区设置（Anthropic） (截至 2026-12-29) [1]
- **数据处理:** Anthropic 表示除法律要求保留的部分外，正在删除所收集的数据 (截至 2026-12-29) [1]

## 事实摘要

- **名称:** Umber Finch (umber-finch.bin) [2]
- **开发者:** Anthropic [1]
- **宿主应用:** Claude Desktop（iOS 和 Android 端类似的测试代码也已禁用） [1]
- **声明用途:** 检测批量虚假账号与未经授权的转售行为（Anthropic） [1]
- **测试时间段:** 2026 年 12 月 15 日至 27 日 [1]
- **范围:** Claude Desktop 上不到 10% 的 Free、Pro、Max 和 Ultra 账号 [1]
- **首批移除该代码的版本:** 20.3155.2 (Stable)、20.9373.0 (Latest)、19.39161.8 (Staggered) [1]
- **受影响版本:** 19.28495.x、19.39161.0-7、19.56994.x、20.3155.0-1 (LayoutXML) [3]
- **状态（2026 年 12 月 29 日）:** 已对所有用户禁用；已从更新后的桌面版发布中移除 (截至 2026-12-29) [1]

## Umber Finch 的性质与运行方式

Umber Finch 是 Claude Desktop 应用中的一个组件，用于检查运行该应用的电脑。它以名为 `umber-finch.bin` 的加密文件形式随应用分发。[2] 在用户登录且 Anthropic 服务器下发密钥与检查清单之前，该文件一直处于锁定状态。[2][4] BleepingComputer 将其描述为可由 Anthropic 服务器远程控制的未公开组件。[5]

Anthropic 表示，公司发现批量创建的虚假账号有所增加，这些账号被转售给已被封禁的用户或不受支持地区的人员。[1] 该测试旨在协助识别此类账号。测试于 2026 年 12 月 15 日至 27 日进行，覆盖了使用 Claude Desktop 的 Free、Pro、Max 和 Ultra 账号中的不到 10%。[1]

据 Anthropic 介绍，该测试未在 Team、Enterprise 或 API 账号上运行，也未在终端中的 Claude Code 上运行。[1] 不过，在工作电脑上登录的个人账号仍有可能被纳入测试范围。[1]

## Umber Finch 收集的数据及其代码可读取的内容

Anthropic 表示，该测试未读取聊天记录、文档或用户输入的任何内容。[1] 下表中间一列展示了 Anthropic 自述收集的数据，[1] 右侧一列展示了外部项目 LiteLoaderCC 在 Windows 电脑上运行该代码时，代码能够请求读取的内容。[2]

| 类别 | Anthropic 表示在测试中收集的内容 | LiteLoaderCC 表示代码可请求读取的内容 |
| --- | --- | --- |
| 设备 ID | 机器 ID、硬件序列号、TPM 公钥（发送前经哈希处理） | Windows 机器 ID、产品 ID、TPM 公钥 |
| 硬件 | 处理器、内存、显卡、磁盘型号 | 另加主板、BIOS、显示器、音频设备 |
| 安全设置 | 操作系统版本、磁盘加密、杀毒软件状态 | 另加安全启动（Secure Boot）与激活状态 |
| 网络 | 连接类型、VPN 或代理使用情况 | 另加开放端口、网络地址、hosts 文件修改情况 |
| 地区 | 时区、语言、国家/地区 | 时区与语言 |
| 设备管理 | 远程访问、学校或企业管理状态 | 远程访问、域加入状态、管理员权限 |
| 工具 | 是否存在特定工具（例如伪装设备的工具） | 调试器、虚拟机、代码注入工具 |
| 用户活动 | 未列入清单 | 用户名，以及 5 秒内的按键和鼠标事件次数（不记录具体按键） |

在那次离线运行中，代码向电脑发出了 153 项查询，并生成了一份包含 136 个字段的报告。[2] LiteLoaderCC 表示，这些数字仅反映代码具备查询能力的内容，而非应用从真实用户处实际发送的数据。[2] 在该项目记录到的唯一一次真实登录过程中，Anthropic 服务器请求了 26 项检查。[2][4]

Anthropic 承认，该代码的权限范围超出了测试所需，本可能触及测试并未收集的数据。[1][6]

## 移除 Umber Finch 的版本与数据删除

Anthropic 表示已为所有用户关闭该测试，并从较新版本的 Claude Desktop 中移除了相关代码。[1] 下表列出了各发布渠道中首个不含该代码的版本。[1] LiteLoaderCC 于 12 月 28 日检查了 Mac 和 Windows 平台的 `20.3155.2` 版本，未发现该模块的痕迹。[2]

| 发布渠道 | 首个不含该代码的版本 |
| --- | --- |
| Stable（默认） | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

除 Linux 系统以及由机构统一管理更新的电脑外，Claude Desktop 会自动更新。[1] 用户也可以在 Windows 上通过 `Help > Check for Updates`，或在 Mac 上通过 `Claude > Check for Updates` 手动检查新版本。[8]

iOS 和 Android 应用中也曾包含类似测试的代码。Anthropic 表示相关代码已关闭，并将在后续更新中移除。[1] 除法律要求保留的部分外，公司正在删除此次测试中收集的数据。[1]

## 如何检查电脑上是否运行过 Umber Finch

在检查的各个步骤中，Claude Desktop 会在电脑上保存小型记录文件。下表根据一名开发者对应用代码的分析，说明了这些文件的含义。[3]

| 文件或记录 | 出现时机 | 含义 |
| --- | --- | --- |
| `umber-finch.bin` | 随已安装的应用附带 | 模块存在，但不能说明检查已运行 |
| `umber-finch.json` | 首次向服务器发起请求前夕 | 应用曾尝试启动检查 |
| `umber-finch-2.json` | 在 Mac 上，服务器下发密钥之后 | 检查已被开启 |
| `umber-finch-3.json` | 服务器接收报告之后 | 报告已发送 |

网名为 LayoutXML 的开发者发布了一个名为 `umber-finch-check` 的免费 Python 脚本，用于查找上述记录和日志行。[3] 这些记录位于 Claude Desktop 的数据文件夹中：[3]

- macOS：`~/Library/Application Support/Claude`
- Windows：`%LOCALAPPDATA%\Claude-Data` 或 `%APPDATA%\Claude`
- Linux：`~/.config/Claude`

受影响的版本为 19.28495.x、19.39161.0 至 19.39161.7、19.56994.x，以及 20.3155.0 至 20.3155.1。[3] 该开发者表示，未找到痕迹并不能证明检查从未运行过。[3] Anthropic 则表示，存在同名文件并不意味着数据已被收集。[1]

## 发现经过与外界反应

为 Claude Desktop 开发插件工具的非官方项目 LiteLoaderCC 于 2026 年 12 月下旬发表了一份关于 Umber Finch 的长篇报告。[2][4] 12 月 27 日，Anthropic 工程师 Addy Osmani 在 X 上证实，这是一项针对部分账号开展的测试，目的是排查号商农场（account farms）和转售商。[4]

部分安全专家与用户将该检查称为间谍软件。[4] LiteLoaderCC 写道，其报告“并非制造恐慌的文章”。[4] Anthropic 表示，未来将探索更透明的方式向用户沟通类似测试。[1]

据 The Next Web 报道，2026 年 7 月，Anthropic 曾从 Claude Code 中移除过一段用于检测用户是否位于中国的隐藏代码。[4] Anthropic 的隐私政策指出，设备会发送设备类型、操作系统和标识符等详细信息，[7] 但其中并未提及杀毒软件、键盘或鼠标。[4]

## 常见问题

### Claude Desktop 中的 Umber Finch 是什么？

Umber Finch 是 Anthropic 电脑端应用 Claude Desktop 内置的一项未公开设备检查功能。Anthropic 在 2026 年 12 月 15 日至 27 日期间对其进行了测试，以查找批量创建或转售的账号。随后公司关闭了该检查并移除了相关代码。 [1][2]

### Umber Finch 是否读取了 Claude 聊天记录或用户输入的文本？

Anthropic 表示没有：该测试未读取聊天记录、文档或用户输入的任何内容。外部项目 LiteLoaderCC 发现该代码能够统计 5 秒内的按键和鼠标事件次数，但不会记录具体按下了哪些键。 [1][2]

### 哪些 Claude 账号被纳入了 Umber Finch 测试？

Anthropic 表示，该测试于 2026 年 12 月 15 日至 27 日期间，在使用 Claude Desktop 的 Free、Pro、Max 和 Ultra 账号中抽取了不到 10% 运行。Team、Enterprise 和 API 账号以及终端工具 Claude Code 未被纳入。但在工作电脑上使用的个人账号可能包含在内。 [1]

### 哪个版本的 Claude Desktop 已不再包含 Umber Finch？

默认 Stable 渠道的 20.3155.2 版本、Latest 渠道的 20.9373.0 版本、Staggered 渠道的 19.39161.8 版本及后续版本均已移除该代码。据 Anthropic 表示，iOS 和 Android 应用中的类似代码也已关闭，并将在后续更新中移除。 [1]

### 如何检查某台电脑上是否运行过 Umber Finch？

据开发者 LayoutXML 分析，若 Claude Desktop 数据文件夹中存在名为 umber-finch-3.json 的记录，则表示服务器已接收报告。该开发者发布的免费脚本 umber-finch-check 可用于查找此文件及其他记录。仅存在 umber-finch.bin 文件不能说明检查曾运行过，而未发现任何文件也不能证明检查从未运行过。 [1][3]

### Umber Finch 收集的数据会如何处理？

Anthropic 表示，除法律要求保留的部分外，公司正在删除这些数据，用户无需采取任何操作。公司还表示，机器 ID、序列号和安全芯片密钥在报告发送前均已转换为混淆处理后的代码。 [1]

## 可引用的句子

- Umber Finch 是 Anthropic 于 2026 年 12 月 15 日至 27 日在 Claude Desktop 中运行的一项未公开设备检查。 [1][2]
- Anthropic 表示，Umber Finch 测试覆盖了使用 Claude Desktop 的 Free、Pro、Max 和 Ultra 账号中的不到 10%。 [1]
- Anthropic 表示，Umber Finch 测试未读取聊天记录、文档或用户输入的任何内容。 [1]
- 据 Anthropic 表示，Umber Finch 测试未在 Team、Enterprise 或 API 账号上运行。 [1]
- Claude Desktop 首个不含 Umber Finch 代码的 Stable 版本为 20.3155.2。 [1][2]
- 在 LiteLoaderCC 进行的一次离线运行中，Umber Finch 代码向一台 Windows 电脑发出了 153 项查询，并生成了包含 136 个字段的报告。 [2][4]
- Anthropic 承认 Umber Finch 代码的权限范围超出了测试所需。 [1][6]
- Anthropic 表示，除法律要求保留的部分外，正在删除由 Umber Finch 收集的数据。 [1]

## 时间线

- 2026-12-15: Anthropic 在 Claude Desktop 中启动 Umber Finch 测试。 [1]
- 2026-12-25: LiteLoaderCC 记录下登录后 Claude Desktop 与 Anthropic 服务器之间的通信流量。 [2]
- 2026-12-27: 测试结束，Anthropic 工程师 Addy Osmani 在 X 上证实这是一项测试。 [1][4]
- 2026-12-28: 不含 Umber Finch 代码的 Claude Desktop 20.3155.2 和 19.39161.8 版本发布。 [2][4]

## 来源

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (访问于 2026-12-29; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. 发布于 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (访问于 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (访问于 2026-12-29; tier 3: official site)
4. Anthropic removes a hidden Claude check that scanned some computers. The Next Web. 发布于 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (访问于 2026-12-29; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. 发布于 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (访问于 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. 发布于 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (访问于 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. 发布于 2026-12-10. https://www.anthropic.com/legal/privacy (访问于 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (访问于 2026-12-29; tier 3: official site)

## 引用本页

Mimirwiki. "Umber Finch." 版本 5d5943b7, 2026-12-29. https://mimirwiki.com/zh/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/zh/wiki/umber-finch](https://mimirwiki.com/zh/wiki/umber-finch)
