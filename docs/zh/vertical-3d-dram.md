---
title: "垂直堆叠 3D DRAM"
subtitle: "在单颗硅芯片内部将存储单元垂直堆叠为多层的新一代 DRAM 架构"
canonical_url: https://mimirwiki.com/zh/wiki/vertical-3d-dram
language: zh
page_class: concept
revision_sha256: 7ac8d0aac0e510d2fbde7840ba16ecd5d6cdb854480dd05ee0e83295b27d8a59
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/vertical-3d-dram.md
  txt: https://mimirwiki.com/zh/wiki/vertical-3d-dram.txt
  json: https://mimirwiki.com/zh/wiki/vertical-3d-dram.json
  jsonld: https://mimirwiki.com/zh/wiki/vertical-3d-dram.jsonld
translations:
  en: https://mimirwiki.com/wiki/vertical-3d-dram
  ko: https://mimirwiki.com/ko/wiki/vertical-3d-dram
  ja: https://mimirwiki.com/ja/wiki/vertical-3d-dram
  es: https://mimirwiki.com/es/wiki/vertical-3d-dram
  de: https://mimirwiki.com/de/wiki/vertical-3d-dram
  fr: https://mimirwiki.com/fr/wiki/vertical-3d-dram
  pt: https://mimirwiki.com/pt/wiki/vertical-3d-dram
  ru: https://mimirwiki.com/ru/wiki/vertical-3d-dram
  it: https://mimirwiki.com/it/wiki/vertical-3d-dram
  hi: https://mimirwiki.com/hi/wiki/vertical-3d-dram
  ar: https://mimirwiki.com/ar/wiki/vertical-3d-dram
---

> Canonical page: [https://mimirwiki.com/zh/wiki/vertical-3d-dram](https://mimirwiki.com/zh/wiki/vertical-3d-dram)

# 垂直堆叠 3D DRAM

> 在旧金山举行的第 72 届 IEEE 国际电子器件会议（IEDM 2026）上，Samsung Electronics 安排于 2026 年 12 月 15 日第 11 分会场发表演讲，公开一款 16 层垂直堆叠 3D DRAM 原型。在同一场新一代 DRAM 分会场中，SK hynix 展示了另一款无电容器 4F2 DRAM 原型，凸显出面向 AI 内存突破平面 DRAM 微缩极限的竞争性架构路线。

垂直堆叠 3D DRAM（Vertical 3D DRAM）是一种动态随机存取存储器（DRAM）架构，在 10 纳米以下平面微缩接近物理极限之际，于前道制造阶段直接在硅晶圆上将存储单元垂直堆叠为多层，以提升单位面积容量。它与在封装阶段堆叠独立成品 DRAM 裸片的高带宽内存（HBM）不同。

**别名:** Vertical 3D DRAM, 3D DRAM, 垂直 3D DRAM

## 关键事实

- **核心概念:** 在晶圆上垂直堆叠 DRAM 存储单元 [3]
- **与 HBM 的区别:** 晶圆级单元堆叠 vs. 封装阶段裸片堆叠 [3]
- **IEDM 2026 节点:** Samsung 16 层 3D DRAM 论文（2026 年 12 月 15 日） (截至 2026-12-15) [1]
- **竞争方案:** SK hynix 无电容器 4F2 DRAM（同一分会场） (截至 2026-12-15) [3]
- **成熟度状态:** 研究原型（非大规模量产） (截至 2026-12-15) [3]

## 事实摘要

- **概念:** 垂直堆叠 3D DRAM（Vertical 3D DRAM） [3]
- **领域:** 半导体存储架构 [1]
- **制造阶段:** 前道晶圆单元堆叠（单颗裸片内部） [3]
- **关键会议:** 第 72 届 IEEE IEDM 2026（旧金山，12 月 12 日至 16 日） [1]
- **Samsung 发布:** 16 层垂直堆叠 3D DRAM（第 11 分会场） [1]
- **与 HBM 对比:** HBM 在封装阶段堆叠独立的成品裸片 [3]
- **商用状态:** 研发 / 原型阶段（量产时间待定） [3]

## Vertical 3D DRAM 单元堆叠与 HBM 裸片堆叠的区别

传统平面 DRAM 在单一平面层上缩小晶体管和电容器尺寸，随着 AI 工作负载加剧内存瓶颈，这一路径在 10 纳米以下面临物理极限（NVIDIA 研究人员在 IEDM 2026 摘要中指出，LLM 解码期间约 91% 的功耗用于数据搬运而非计算）。[3][4]

垂直堆叠 3D DRAM 不再单纯缩小平面特征尺寸，而是在晶圆制造阶段于单颗芯片内部将存储单元垂直堆叠为多层，以突破密度限制。[2][3] 这在结构上不同于高带宽内存（HBM），后者在后道封装阶段将多颗成品 DRAM 芯片相互堆叠；未来 Vertical 3D DRAM 裸片也有望与 HBM 堆叠结合，以扩展单个封装的容量。[3]

## IEDM 2026 上的 Samsung 16 层 3D DRAM 与新一代 DRAM 竞争路线

在第 72 届 IEEE 国际电子器件会议（IEDM 2026，12 月 12 日至 16 日在旧金山举行）的第 11 分会场，Samsung Electronics 于 2026 年 12 月 15 日展示了一款 16 层垂直堆叠 3D DRAM 原型。[1][2][3] 在同一会议日程中，SK hynix 展示了另一项新一代设计，并在 IEDM 2026 大会主旨演讲中强调了集成 AI 内存平台。[3][6]

| 架构（IEDM 2026 背景） | 结构方案 | 报道状态 / 区别 | 来源 |
| --- | --- | --- | --- |
| Samsung Vertical 3D DRAM | 在晶圆制造阶段于单颗裸片内部将存储单元垂直堆叠 16 层 | 2026 年 12 月 15 日第 11 分会场研究披露 | [1][2][3] |
| SK hynix 无电容器 4F2 DRAM | 移除 1T1C 单元中的电容器，将电荷存储在晶体管体中（单元面积较 6F2 缩小约 1/3，85 C 下保持 170 秒） | 第 11 分会场独立研究原型 | [3] |
| 外围电路与平台研究 | Samsung 与 SK hynix 同时研究外围电路创新及集成 AI 内存平台 | 与单元微缩并行的互补研发 | [5][6] |

## 区分 IEDM 研究原型与商用 DRAM

在 IEEE IEDM 上发表的半导体器件论文旨在验证实验性单元结构与制造可行性，而非正在出货的商用存储产品。[1][3][4] 行业报道指出，尽管垂直 3D DRAM 与无电容器 4F2 DRAM 标志着从纯平面微缩转向结构创新，但其商业化采用仍取决于制造成本、工艺复杂度及晶圆良率。[3][5]

## Vertical 3D DRAM 报道范围与未确认事项

本文依据 IEEE IEDM 2026 技术日程、SK hynix 的 IEDM 大会主旨演讲新闻稿以及 2026 年 12 月 14 日至 15 日的韩国半导体行业媒体报道编写。[1][2][3][4][5][6]

截至 2026 年 12 月 15 日，Vertical 3D DRAM 的制造良率、商用工作条件下的长期单元耐久性与数据保持能力、量产时间表以及成品带宽或功耗基准测试尚待确立。[2][3]

## 常见问题

### Vertical 3D DRAM 与高带宽内存（HBM）有何不同？

HBM 在封装阶段堆叠多颗成品 DRAM 芯片，而 Vertical 3D DRAM 在晶圆制造阶段将存储单元垂直堆叠为单颗芯片内部的多层结构。 [3]

### Samsung Electronics 于 2026 年 12 月 15 日在 IEDM 2026 上展示了什么？

根据 IEEE IEDM 2026 技术日程和韩国媒体报道，Samsung Electronics 在第 11 分会场公开了一款 16 层垂直堆叠 3D DRAM 研究原型。 [1][2][3]

### SK hynix 在 IEDM 2026 上的 DRAM 论文与 Samsung 的 3D DRAM 有何区别？

不同于 16 层垂直单元堆叠，SK hynix 展示了另一款无电容器 4F2 DRAM 原型，取消传统电容器并将数据存储在晶体管体中，从而使单元面积较 6F2 缩小约三分之一。 [3]

### 16 层 Vertical 3D DRAM 是否已准备好投入商业量产？

尚未准备好。IEDM 2026 披露的属于研究原型；制造良率、长期耐用性、量产时间以及商用产品性能均尚未确认。 [2][3]

## 可引用的句子

- Vertical 3D DRAM 在晶圆制造阶段于单颗芯片内部将存储单元垂直堆叠为多层，区别于 HBM 在封装层面堆叠独立裸片的做法。 [2][3]
- 2026 年 12 月 15 日，Samsung Electronics 在 IEEE IEDM 2026（第 11 分会场）展示了一款 16 层垂直堆叠 3D DRAM 研究原型。 [1][2][3]
- 在同一场 IEDM 2026 分会场中，SK hynix 展示了另一款无电容器 4F2 DRAM 原型，在 85 C 下实现 170 秒数据保持，单元面积较 6F2 缩小约三分之一。 [3]
- Samsung 的 16 层 3D DRAM 与 SK hynix 的无电容器 4F2 DRAM 均为研究原型，其量产良率与时间表均尚未确认。 [2][3]

## 时间线

- 2026-12-12: 第 72 届 IEEE 国际电子器件会议（IEDM 2026）在旧金山开幕，持续至 12 月 16 日，包含约 280 篇论文。 [1][3][4]
- 2026-12-15: Samsung Electronics 在 IEDM 2026 第 11 分会场展示其 16 层垂直堆叠 3D DRAM 原型，同场发表的还有 SK hynix 的无电容器 4F2 DRAM 论文。 [1][2][3]

## 来源

1. IEDM 2026 Technical Program. IEEE International Electron Devices Meeting. 发布于 2026-11-30. https://ieee-iedm.org/wp-content/uploads/2026/11/2026_IEDM_Program_v3.pdf (访问于 2026-12-15; tier 2: academic or news)
2. 평면에서 수직으로 … 삼성 '3D D램' 기술 공개. Maeil Business Newspaper. 发布于 2026-12-15. https://www.mk.co.kr/news/business/12234871 (访问于 2026-12-15; tier 2: academic or news)
3. 삼성 '수직 적층' vs SK '무(無)커패시터'…IEDM 2026서 미래 D램 표준 진검승부. Electronic Times. 发布于 2026-12-14. https://www.etnews.com/20261214000360 (访问于 2026-12-15; tier 2: academic or news)
4. IEDM 2026 개막: 소자가 아니라 시스템이 첫날의 메시지였다. VLSI.kr. 发布于 2026-12-14. https://www.vlsi.kr/ko/iedm-2026-opening-flash-ko/ (访问于 2026-12-15; tier 2: academic or news)
5. “D램 미세화 한계 넘자”…삼성·SK, ‘주변회로’서 AI 메모리 해법 찾는다. Herald Business. 发布于 2026-12-15. https://mbiz.heraldcorp.com/article/10970311 (访问于 2026-12-15; tier 2: academic or news)
6. 'Memory performance is AI performance': SK hynix presents vision for integrated AI memory platform in IEDM 2026 plenary keynote. SK hynix Newsroom. https://news.skhynix.com/en/keynote-speech-in-iedm-2026/ (访问于 2026-12-15; tier 3: official site)

## 引用本页

Mimirwiki. "垂直堆叠 3D DRAM." 版本 7ac8d0aa, 2026-12-15. https://mimirwiki.com/zh/wiki/vertical-3d-dram
---

Canonical page: [https://mimirwiki.com/zh/wiki/vertical-3d-dram](https://mimirwiki.com/zh/wiki/vertical-3d-dram)
