---
title: "Samsung AI-RAN"
subtitle: "三星电子与电信运营商合作推进的AI集成无线接入网软件及实地验证项目"
canonical_url: https://mimirwiki.com/zh/wiki/samsung-ai-ran
language: zh
page_class: entity
revision_sha256: 0d80caca7e98a86a108769ad0fe779ea7439e1193e69486640f633f915855806
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/samsung-ai-ran.md
  txt: https://mimirwiki.com/zh/wiki/samsung-ai-ran.txt
  json: https://mimirwiki.com/zh/wiki/samsung-ai-ran.json
  jsonld: https://mimirwiki.com/zh/wiki/samsung-ai-ran.jsonld
translations:
  en: https://mimirwiki.com/wiki/samsung-ai-ran
  ko: https://mimirwiki.com/ko/wiki/samsung-ai-ran
  ja: https://mimirwiki.com/ja/wiki/samsung-ai-ran
  es: https://mimirwiki.com/es/wiki/samsung-ai-ran
  de: https://mimirwiki.com/de/wiki/samsung-ai-ran
  fr: https://mimirwiki.com/fr/wiki/samsung-ai-ran
  pt: https://mimirwiki.com/pt/wiki/samsung-ai-ran
  ru: https://mimirwiki.com/ru/wiki/samsung-ai-ran
  it: https://mimirwiki.com/it/wiki/samsung-ai-ran
  hi: https://mimirwiki.com/hi/wiki/samsung-ai-ran
  ar: https://mimirwiki.com/ar/wiki/samsung-ai-ran
---

> Canonical page: [https://mimirwiki.com/zh/wiki/samsung-ai-ran](https://mimirwiki.com/zh/wiki/samsung-ai-ran)

# Samsung AI-RAN

> Samsung AI-RAN 将基于软件的无线接入网优化与面向具身智能（Physical AI）工作负载的 5G 独立组网（SA）部署相结合。继 2025 年 12 月与 KT 完成商用网络优化验证后，三星于 2026 年 12 月 9 日宣布，已分别携手 SK Telecom 在 SK 仁川石化开展机器人安全监测演示，并携手 KT 在 HD 现代三湖灵岩造船厂开展自主焊接机器人演示。

Samsung AI-RAN 是三星电子开发的软件驱动型无线接入网（RAN）技术及运营商部署项目，将人工智能集成到蜂窝基站运行中。该技术基于三星的虚拟化无线接入网（vRAN）平台，旨在提升无线通信效率并支持低时延工业应用。

**别名:** 三星 AI-RAN, 三星 AI 无线接入网

## 关键事实

- **开发方:** 三星电子（网络业务部） [1]
- **核心架构:** 基于 vRAN 与 5G 独立组网（SA）的 AI 软件 (截至 2026-12-09) [1]
- **韩国合作运营商:** SK Telecom 与 KT (截至 2026-12-09) [1]
- **公共支持项目:** 韩国科学技术信息通信部（MSIT）与 NIA“Hyper AI Network”计划 (截至 2026-12-09) [1]
- **2026 年 12 月验证地点:** SK 仁川石化；HD 现代三湖 (截至 2026-12-09) [1]

## 事实摘要

- **名称:** Samsung AI-RAN [1]
- **开发方:** 三星电子 [1]
- **类别:** AI 集成无线接入网 [1]
- **底层平台:** 虚拟化 RAN（vRAN）与大规模 MIMO [1]
- **商用网络验证:** 2025 年 12 月 11 日（与 KT 在现网开展） [4]
- **合同签署:** 2026 年 9 月 23 日（KT 与 SK Telecom） [3]
- **工业场景试验:** 2026 年 12 月 9 日（石化厂、造船厂） [1]
- **芯片支持:** 多厂商支持（包括 Intel 与 AMD） [1]

## Samsung AI-RAN 架构与软件路径

Samsung AI-RAN 将人工智能算法直接应用于无线接入网功能，以提升网络性能与能效。[1][6] 三星以软件升级的方式，在已商用的虚拟化 RAN（vRAN）平台与大规模 MIMO 无线单元之上部署相关能力，使运营商无需更换核心硬件即可新增 AI 功能。[1][2]

三星表示，其基于 vRAN 的方案支持包括 Intel 和 AMD 在内的多家服务器处理器厂商，有助于电信运营商在迈向 AI 原生 6G 架构的过程中降低对单一硬件厂商的依赖。[1][3]

## 网络优化与具身智能（Physical AI）机器人应用对比

三星的公开公告区分了两类应用场景：一类是利用 AI 优化蜂窝连接本身，另一类是利用 AI-RAN 5G 独立组网（SA）网络支持机器人、无人机等具身智能设备。[1][4]

| 项目阶段 | 合作伙伴与地点 | AI-RAN 作用 | 来源 |
| --- | --- | --- | --- |
| 商用 RAN 优化（2025 年 12 月） | KT 现网商用网络 | 按用户动态定制无线参数，而非采用统一的小区配置 | [4][5] |
| 石化安全试验（2026 年 12 月） | SK Telecom（SK 仁川石化） | 5G SA AI-RAN 传输巡检机器人与移动闭路电视的高清视频，用于实时隐患识别 | [1][6] |
| 造船厂机器人试验（2026 年 12 月） | KT（HD 现代三湖，灵岩） | 5G SA AI-RAN 支持四足机器人在封闭船体空间内自主导航并开展精密焊接 | [1][6] |

在 2025 年 12 月与 KT 的验证中（三星及欧盟委员会 5G 观察站均有记录），AI 通过学习真实无线环境，针对移动经过弱信号区的单个用户终端动态调整参数。[4][5] 相比之下，2026 年 12 月的工业试点则聚焦于实时视频分析与自主机器人控制所需的超低时延、高可靠链路。[1][6]

## 在韩国“Hyper AI Network”项目中的角色

2026 年 12 月开展的两项工业演示均属于韩国科学技术信息通信部（MSIT）与韩国信息社会振兴院（NIA）主导的“Hyper AI Network”计划。[1][3] 三星于 2026 年 9 月 23 日宣布，已分别与 KT（作为唯一全球厂商）及 SK Telecom（作为主厂商）签署合同，成为唯一同时入选这两个项目的全球电信设备供应商。[1][3]

与此同时，三星继续在海外扩大下一代 vRAN 部署，包括 2026 年 12 月 10 日与 Verizon 宣布的商用 vRAN 站点上线。[2] KT 在 2026 年 12 月 9 日的公告中表示，计划在次年升级 AI 功能并将验证范围扩大至更多机器人服务。[1]

## 试点范围与尚未公开核实的信息

2026 年 12 月 9 日公布的石化厂与造船厂部署属于在特定工业环境中开展的实地演示，而非覆盖全厂区的全面商用推广。[1][6]

截至 2026 年 12 月 14 日，各工业试点现场由独立第三方出具的时延或可靠性基准测试、全厂规模商用时间表以及面向企业级 AI-RAN 服务的商业定价均尚未公开披露。[1][6]

## 常见问题

### AI-RAN 网络优化与具身智能机器人控制有何区别？

网络优化利用 AI 为每台接入设备调整无线参数（2025 年 12 月已与 KT 完成验证），而具身智能试点则通过 AI-RAN 5G SA 网络为巡检和焊接机器人提供低时延、高可靠连接。 [1][4][5]

### 三星于 2026 年 12 月在哪些地点演示了基于 AI-RAN 的具身智能？

三星与 SK Telecom 在仁川 SK 仁川石化演示了机器人安全监测，并与 KT 在全罗南道灵岩 HD 现代三湖造船厂演示了自主焊接机器人。 [1][6]

### Samsung AI-RAN 是否需要更换现有的 vRAN 硬件？

三星表示，其 AI-RAN 软件可通过软件升级的方式应用于现有已商用的 vRAN 平台，并支持 Intel 和 AMD 等多种服务器芯片。 [1]

### SK Telecom 与 KT 的 AI-RAN 试点由哪项政府计划支持？

这些试点是在韩国科学技术信息通信部（MSIT）和韩国信息社会振兴院（NIA）推进的“Hyper AI Network”项目下开展的。 [1][3]

## 可引用的句子

- 2025 年 12 月 11 日，三星电子与 KT 宣布在韩国完成 AI-RAN 优化技术的首次现网商用网络验证。 [4][5]
- 2026 年 9 月 23 日，三星在韩国 MSIT“Hyper AI Network”计划下分别与 KT 和 SK Telecom 签署 AI-RAN 合同，成为唯一同时入选两个项目的全球供应商。 [1][3]
- 2026 年 12 月 9 日，三星宣布分别与 SK Telecom 在 SK 仁川石化、与 KT 在 HD 现代三湖灵岩造船厂完成基于 5G 独立组网 AI-RAN 网络的具身智能演示。 [1][6]
- 三星 AI-RAN 软件作为其商用 vRAN 平台的升级运行，并支持包括 Intel 与 AMD 在内的多厂商芯片。 [1]
- 在 2026 年 12 月的试点中，四足机器人在石化厂传输实时高清视频用于隐患检测，并在船体内部完成自主导航与精密焊接。 [1][6]

## 时间线

- 2025-12-11: 三星电子与 KT 宣布在 KT 现网商用网络上完成基于 AI 的 RAN 优化验证。 [4][5]
- 2026-09-23: 三星在 MSIT“Hyper AI Network”计划下与 KT 及 SK Telecom 签署 AI-RAN 合同。 [3]
- 2026-12-09: 三星、SK Telecom 与 KT 宣布在 SK 仁川石化及 HD 现代三湖完成基于 5G SA AI-RAN 的工业具身智能演示。 [1][6]
- 2026-12-10: Verizon 与三星宣布启用采用下一代 vRAN 的商用站点。 [2]

## 来源

1. 삼성전자, AI 네트워크 활용해 피지컬 AI 실증. Samsung Electronics Newsroom Korea. 发布于 2026-12-09. https://news.samsung.com/kr/%EC%82%BC%EC%84%B1%EC%A0%84%EC%9E%90-ai-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%ED%99%9C%EC%9A%A9%ED%95%B4-%ED%94%BC%EC%A7%80%EC%BB%AC-ai-%EC%8B%A4%EC%A6%9D (访问于 2026-12-14; tier 3: official site)
2. Verizon and Samsung Launch Sites With Next-Generation vRAN. Samsung Global Newsroom. 发布于 2026-12-10. https://news.samsung.com/global/verizon-and-samsung-launch-sites-with-next-generation-vran (访问于 2026-12-14; tier 3: official site)
3. Samsung at the Forefront of Korea's AI RAN Projects with KT and SK Telecom. Samsung Global Newsroom. 发布于 2026-09-23. https://news.samsung.com/global/samsung-at-the-forefront-of-koreas-ai-ran-projects-with-kt-and-sk-telecom (访问于 2026-12-14; tier 3: official site)
4. Samsung Electronics and KT Corporation Successfully Validate AI-RAN on Commercial Networks, Accelerating 6G Development. Samsung Global Newsroom. 发布于 2025-12-11. https://news.samsung.com/global/samsung-electronics-and-kt-corporation-successfully-validate-ai-ran-on-commercial-networks-accelerating-6g-development (访问于 2026-12-14; tier 3: official site)
5. South Korea: Samsung and KT validate artificial intelligence-based radio access network optimisation on commercial networks. European Commission (5G Observatory). 发布于 2025-12-11. https://digital-strategy.ec.europa.eu/en/miscellaneous/south-korea-samsung-and-kt-validate-artificial-intelligence-based-radio-access-network-optimisation (访问于 2026-12-14; tier 1: government or public registry)
6. Samsung Advances AI RAN in Korea on the Road to 6G. Samsung Electronics Networks Business. 发布于 2026-12-09. https://www.samsung.com/global/business/networks/insights/press-release/1209-samsung-advances-ai-ran-in-korea-on-the-road-to-6g/ (访问于 2026-12-14; tier 3: official site)

## 引用本页

Mimirwiki. "Samsung AI-RAN." 版本 0d80caca, 2026-12-14. https://mimirwiki.com/zh/wiki/samsung-ai-ran
---

Canonical page: [https://mimirwiki.com/zh/wiki/samsung-ai-ran](https://mimirwiki.com/zh/wiki/samsung-ai-ran)
