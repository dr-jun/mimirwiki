---
title: "AMD Project MOAT"
subtitle: "AMD推出的开源项目，利用编程代理将CUDA GPU代码库移植到HIP和ROCm"
canonical_url: https://mimirwiki.com/zh/wiki/amd-project-moat
language: zh
page_class: entity
revision_sha256: 2d8b3c231145acc4520cf32f1a91cfabcbe4e3e7ac49a03990caf10aadb0927a
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/zh/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/zh/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/zh/wiki/amd-project-moat.jsonld
translations:
  en: https://mimirwiki.com/wiki/amd-project-moat
  ko: https://mimirwiki.com/ko/wiki/amd-project-moat
  ja: https://mimirwiki.com/ja/wiki/amd-project-moat
  es: https://mimirwiki.com/es/wiki/amd-project-moat
  de: https://mimirwiki.com/de/wiki/amd-project-moat
  fr: https://mimirwiki.com/fr/wiki/amd-project-moat
  pt: https://mimirwiki.com/pt/wiki/amd-project-moat
  ru: https://mimirwiki.com/ru/wiki/amd-project-moat
  it: https://mimirwiki.com/it/wiki/amd-project-moat
  hi: https://mimirwiki.com/hi/wiki/amd-project-moat
  ar: https://mimirwiki.com/ar/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/zh/wiki/amd-project-moat](https://mimirwiki.com/zh/wiki/amd-project-moat)

# AMD Project MOAT

> 在2026年12月11日发布的官方技术博客（统计截至2026年11月30日）中，AMD表示Project MOAT共筛选了587个候选代码库，将179个纳入AMD-Ecosystem GitHub组织，其中127个移植项目在AMD GPU上完成编译并通过测试套件，共提交了119个上游拉取请求，其中38个已在上游合并或合入（包括Meta的FAISS以及NVIDIA的barney和cuBQL）。

AMD Project MOAT是由AMD创建的开源软件移植计划和工具框架（`AMD-Ecosystem/moat`），用于编排编程代理，将开源CUDA GPU软件代码库移植到AMD的HIP和ROCm软件栈。

**别名:** Project MOAT, AMD-Ecosystem/moat

## 关键事实

- **开发者:** AMD (ROCm / AMD-Ecosystem) [1]
- **发布日期:** 2026年12月11日（数据截至11月30日） [1]
- **采纳与移植规模:** 179个已采纳，127个通过GPU测试 [1]
- **上游拉取请求:** 119个已提交，38个已合并或合入 [1]
- **目标软件栈:** HIP与AMD ROCm [2]

## 事实摘要

- **项目名称:** AMD Project MOAT [1]
- **所属组织:** AMD (AMD-Ecosystem) [1]
- **目标技术栈:** HIP / ROCm [2]
- **使用的代理:** 通用编程代理（Claude Code、Codex） [1]
- **通过GPU测试的移植:** 179个已采纳代码库中的127个（截至2026年11月30日） [1]
- **上游已合并PR:** 119个已提交PR中的38个（截至2026年11月30日） [1]

## Project MOAT如何使用HIP、HIPIFY与编程代理

AMD Project MOAT（`AMD-Ecosystem/moat`）是一套开源编排工具，旨在驱动Claude Code或Codex等通用编程代理，同时追踪每个代码库的移植状态，从而支持跨设备恢复工作。[1] 它基于AMD的异构计算可移植接口（HIP）、HIPIFY转换工具以及ROCm编程栈构建，使为CUDA编写的C++ GPU代码能够在NVIDIA硬件之外同样面向AMD GPU运行。[2][3][4][5][6]

除了代码翻译外，AMD还报告称将超过330条记录中的93种运行时故障模式整理为一项公开的AMD AI技能，用于指导未来的人类开发者与代理移植人员。[1]

## 区分移植完成、硬件测试与上游合并

AMD于2026年12月11日发布的报告（反映截至2026年11月30日的统计数据）将GPU软件移植的各个里程碑明确区分，而未将其混为一谈。[1] 在筛选的587个候选代码库中，AMD采纳并将179个复刻到AMD-Ecosystem GitHub组织中。[1]

在这179个项目中，有127个移植版本在AMD GPU上成功编译并通过了各自的测试套件（其中105个同时通过了两种AMD波前宽度和Windows环境测试）。[1] 随后，AMD向上游维护者提交了119个拉取请求，截至报告发布日已有38个获得合并或合入，包括Meta的FAISS以及NVIDIA的barney和cuBQL。[1]

## 令牌消耗与上游漏洞发现

AMD披露，此次移植行动在自动化迭代过程中共消耗约1.11亿个代理令牌，并经历了1,992次构建失败。[1] 测试过程在被移植的开源项目中发现了至少70个潜在缺陷，针对ROCm和AMD GPU库提交了45个问题报告，并在LLVM中发现了8个编译器缺陷。[1]

## 尚未验证的长期维护与负载性能

截至2026年12月14日，外部代码库所有者对已合并移植版本的长期上游维护情况、其余未合并拉取请求的最终接纳结果，以及所有已移植代码库在具体工作负载下的独立性能与兼容性基准测试，均尚未得到验证。[1]

## 常见问题

### 在Project MOAT中，采纳移植、通过GPU测试与上游合并有何区别？

采纳是指将代码库复刻到AMD-Ecosystem（179个）；硬件测试是指在AMD GPU上编译并通过其测试套件（127个）；上游合并是指原项目的维护者接受了拉取请求（119个已提交中合并了38个）。 [1]

### Project MOAT将CUDA代码移植到什么软件栈？

Project MOAT将CUDA代码库移植到AMD的HIP（异构计算可移植接口）和ROCm软件栈，并与HIPIFY等工具配合使用。 [2][3][4][5]

### AMD在Project MOAT中使用了哪些编程代理？

AMD表示，MOAT是位于AMD-Ecosystem/moat的开源工具，可驱动Claude Code或Codex等通用编程代理并记录项目状态。 [1]

### AMD在Project MOAT移植过程中发现了哪些问题？

AMD报告称，在被移植项目中发现了至少70个潜在缺陷，针对ROCm和AMD GPU库提交了45个问题，并定位了8个LLVM编译器缺陷。 [1]

## 可引用的句子

- 2026年12月11日，AMD报告称Project MOAT共筛选了587个CUDA代码库，将179个采纳进AMD-Ecosystem，并在2026年11月30日时实现127个移植项目在AMD GPU上通过自身测试套件。 [1]
- AMD通过Project MOAT提交了119个上游拉取请求，截至2026年11月30日已有38个合并或合入，其中包括Meta的FAISS和NVIDIA的barney与cuBQL。 [1]
- Project MOAT使用开源编排工具（AMD-Ecosystem/moat）驱动Claude Code或Codex等编程代理，将CUDA代码移植到AMD HIP和ROCm。 [1][2][5]
- AMD报告称，Project MOAT消耗了约1.11亿个代理令牌，经历了1,992次构建失败，并发现了至少70个潜在项目缺陷、45个ROCm和库问题以及8个LLVM编译器缺陷。 [1]

## 时间线

- 2026-11-21: AMD发布新版ROCm编程指南文档，面向HIP/ROCm GPU开发。 [6]
- 2026-11-30: Project MOAT指标统计截止日期：179个代码库获采纳，127个通过AMD GPU测试，119个上游PR已提交，38个已合并。 [1]
- 2026-12-11: AMD在官方ROCm博客公开宣布Project MOAT成果。 [1]

## 来源

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. 发布于 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (访问于 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (访问于 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (访问于 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (访问于 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (访问于 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. 发布于 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (访问于 2026-12-14; tier 3: official site)

## 引用本页

Mimirwiki. "AMD Project MOAT." 版本 2d8b3c23, 2026-12-14. https://mimirwiki.com/zh/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/zh/wiki/amd-project-moat](https://mimirwiki.com/zh/wiki/amd-project-moat)
