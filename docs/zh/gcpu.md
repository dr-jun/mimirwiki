---
title: "GCPU"
subtitle: "开源运行时，在 NVIDIA GPU 显存（VRAM）中执行 AI 智能体调度、虚拟文件系统与工具"
canonical_url: https://mimirwiki.com/zh/wiki/gcpu
language: zh
page_class: entity
revision_sha256: ac2d1c92a11177bbcdb1acc7ce6fd7a48d60127a46bd1880c3ebf3f48685b83d
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/gcpu.md
  txt: https://mimirwiki.com/zh/wiki/gcpu.txt
  json: https://mimirwiki.com/zh/wiki/gcpu.json
  jsonld: https://mimirwiki.com/zh/wiki/gcpu.jsonld
translations:
  en: https://mimirwiki.com/wiki/gcpu
  ko: https://mimirwiki.com/ko/wiki/gcpu
  ja: https://mimirwiki.com/ja/wiki/gcpu
  es: https://mimirwiki.com/es/wiki/gcpu
  de: https://mimirwiki.com/de/wiki/gcpu
  fr: https://mimirwiki.com/fr/wiki/gcpu
  pt: https://mimirwiki.com/pt/wiki/gcpu
  ru: https://mimirwiki.com/ru/wiki/gcpu
  it: https://mimirwiki.com/it/wiki/gcpu
  hi: https://mimirwiki.com/hi/wiki/gcpu
  ar: https://mimirwiki.com/ar/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/zh/wiki/gcpu](https://mimirwiki.com/zh/wiki/gcpu)

# GCPU

> 2026 年 12 月中旬，科技媒体广泛报道了 GCPU。它将智能体工作区和工具保留在显存中，以避免与主机 CPU 之间的往返开销。其在 A100 上的基准测试显示：16 名用户时首 token 延迟（TTFT）为 80 毫秒（vLLM 为 193 毫秒）；1,000 个串行工具回合耗时 0.72 秒（vLLM 为 94.0 秒）。独立分析指出，“快 130 倍”的说法是将持久化显存沙箱与每回合启动一个全新 Linux bwrap 沙箱进行比较，在 Python 任务上该优势缩小至约 3.5 倍，且 A100 GPU 缺乏硬件内存加密。开发者所在地及整体加速效果仍未得到证实。

GCPU 是 Generated Computers 推出的 Apache 2.0 开源实验性运行时，旨在于 NVIDIA GPU 上的单个持久 CUDA 图中运行 AI 模型、智能体调度器、虚拟文件系统以及开发者工具（bash、git、python3、sqlite3），并在启动后冻结 CPU 启动进程。

**别名:** Generated Computers GCPU, GCPU GPU 智能体操作系统

## 关键事实

- **项目 / 许可证:** Generated Computers / Apache 2.0（Python、CUDA、C++） [1]
- **核心机制:** 持久 CUDA 图，包含模型、调度器、显存虚拟文件系统（VFS）及工具（bash/git/python3/sqlite3） [1]
- **测试硬件:** NVIDIA A100-SXM4-80GB（CUDA 12.8；CPU 启动进程通过 SIGSTOP 暂停） [2]
- **报告的 A100 基准测试:** 16 名用户时 TTFT 为 80 毫秒 vs. 193 毫秒；1,000 次工具回合耗时 0.72 秒 vs. 94.0 秒 [1]
- **安全注意事项:** 主机 root 用户可读取 A100 上的工作区；硬件 MIG 与机密计算（CC）未经测试 [3]

## 事实摘要

- **名称:** GCPU [1]
- **开发者:** Generated Computers [1]
- **许可证:** Apache 2.0 [1]
- **主要编程语言:** Python、CUDA、C++ [6]
- **目标平台:** NVIDIA GPU（主要在 A100-SXM4-80GB 上测试） [1]
- **内存开销:** 每个智能体约 160 MiB（另加模型权重） [2]

## GPU 驻留架构与执行循环

传统 AI 智能体技术栈在 GPU 上调用模型，然后经由主机内存返回 CPU，以运行 shell 命令、检查文件或执行测试，之后再将输出传回 GPU。[1][4] GCPU 将调度器、每个智能体的内存、虚拟文件系统（sbx_vfs.h）以及 GPU 驻留版本的 bash、git、python3 和 sqlite3 置于 NVIDIA GPU 上的单个持久 CUDA 图中。[1][2][6] 系统启动并加载模型权重后（基于 vLLM 0.32 工作流构建，默认每个智能体约需 160 MiB），主机启动进程通过 SIGSTOP 暂停，而 GPU 在内部执行智能体调度、解码和工具回合。[1][2]

## 官方报告的基准测试与独立审视

在 NVIDIA A100-SXM4-80GB 上，GCPU 的 README 报告：16 个并发用户时首 token 延迟（TTFT）为 80 毫秒，vLLM 为 193 毫秒；多轮恢复为 37.5 毫秒，vLLM 为 58.0 毫秒；服务期间以 2,471 tokens/s 运行时 CPU 使用率为 0.00 核；1,000 个串行工具回合耗时 0.72 秒，vLLM 为 94.0 秒（约快 130 倍）。[1] Tokenstrom 与 TechMeasured 于 2026 年 12 月 16 日至 17 日发布的独立分析指出，“快 130 倍”这一标题数字衡量的是沙箱启动开销：GCPU 复用已打开的显存沙箱，而基线方案为每条命令启动一个全新的 Linux bwrap 沙箱。[5][6] Tokenstrom 指出，在较重的 Python 工作负载上，优势在 8 个 CPU 核心下缩小至 3.5 倍；纯解码性能与 vLLM 相差约 1% 以内；在 H100 上对 Qwen4-35B-A3B 的测试显示，批大小为 1 时 GCPU 比 vLLM 慢 14.9%，批大小为 64 时快 27.1%。[5]

## 隔离边界与硬件限制

GCPU 自身的安全文档指出，启用外部执行时，软件检查会在显存文件系统内以词法方式隔离智能体工作区，并使用 bwrap/seccomp 主机沙箱；而 NVIDIA A100 GPU 不支持硬件机密计算（CC）模式，且测试时 MIG 处于禁用状态。[3] 因此，即使在加密的软件模式下，主机 root 用户仍可读取每个智能体的工作区。[3][5][6] 运行非 A100 GPU 需要覆盖 ARCH 设置，消费级 GPU 未经官方测试；此外，GCPU 基于 token-id 的工具调用与 Qwen3.5 和 Qwen4 分词器格式耦合，才能实现完整的 GPU 内智能体模式。[2][5]

## 未经证实的组织细节与普适性

截至 2026 年 12 月 18 日，Generated Computers 的地理位置与公司结构、在受控脚本之外的通用编程及企业工作负载上的生产规模性能，以及使用 NVIDIA MIG 或机密计算实现的硬件强制隔离，仍未得到证实。[3][5][6]

## 常见问题

### GCPU 与标准 AI 智能体方案有何不同？

GCPU 将模型、调度器、虚拟文件系统以及 bash、git、python3 和 sqlite3 的版本置于 NVIDIA GPU 显存中的持久 CUDA 图内，并在启动后冻结 CPU 启动进程，以避免工具回合期间的主机往返开销。 [1][2]

### GCPU 的“快 130 倍”基准测试究竟衡量什么？

独立事实核查指出，该数字比较的是：复用已打开显存沙箱的 1,000 个串行工具回合（0.72 秒），与每个回合启动全新 Linux bwrap 沙箱（94.0 秒）。在实际 Python 任务上，加速比降至 8 个 CPU 核心下约 3.5 倍。 [1][5][6]

### GCPU 官方测试了哪些 GPU 和模型？

NVIDIA A100-SXM4-80GB 是主要的完整测试型号（消费级 GPU 未经官方测试）。完整的 GPU 驻留工具模式依赖 Qwen3.5 和 Qwen4 的分词器与工具调用格式，其他模型仅以聊天 API 模式运行。 [1][2][5]

### GCPU 能否在硬件层面隔离受入侵的主机？

不能。GCPU 的安全文档指出，在经过测试的 A100 GPU 上，由于缺乏硬件机密计算，主机 root 用户可以读取每个智能体的工作区；MIG 与 CC 硬件模式仍未经测试。 [3][5][6]

## 可引用的句子

- GCPU 是 Generated Computers 推出的 Apache 2.0 开源项目，在 NVIDIA GPU 上的单个持久 CUDA 图中运行模型解码、调度、虚拟文件系统以及 bash/git/python3/sqlite3 工具。 [1][2][6]
- 在 A100-SXM4-80GB 上，GCPU 报告：16 名用户时 TTFT 为 80 毫秒 vs. 193 毫秒；1,000 个串行工具回合耗时 0.72 秒 vs. 94.0 秒。 [1][4]
- 独立分析指出，130 倍的数字反映的是持久沙箱复用与每次启动全新 bwrap 的对比；在 Python 任务上缩小至约 3.5 倍；在 H100 上对 Qwen4-35B-A3B 的结果为：批大小为 1 时比 vLLM 慢 14.9%，批大小为 64 时快 27.1%。 [5][6]
- GCPU 的安全文档指出，硬件 MIG 与机密计算仍未经测试，且在 A100 GPU 上主机 root 用户可读取智能体工作区。 [3][5][6]

## 时间线

- 2026-12-14: 技术文章重点介绍了 GCPU 面向编程智能体的 GPU 驻留工具回合架构。 [7]
- 2026-12-16: Tom's Hardware 与 Tokenstrom 发布报道及基准测试事实核查，审视 GCPU 的 130 倍沙箱声明。 [4][5]
- 2026-12-18: TechMeasured 审查了 GCPU 的 A100 基准测试方法及主机 root 安全限制。 [6]

## 来源

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (访问于 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (访问于 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (访问于 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. 发布于 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (访问于 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. 发布于 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (访问于 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. 发布于 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (访问于 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. 发布于 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (访问于 2026-12-18; tier 2: academic or news)

## 引用本页

Mimirwiki. "GCPU." 版本 ac2d1c92, 2026-12-18. https://mimirwiki.com/zh/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/zh/wiki/gcpu](https://mimirwiki.com/zh/wiki/gcpu)
