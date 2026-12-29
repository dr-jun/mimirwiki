---
title: "TinyASR"
subtitle: "Telegram 推出的免费端侧语音转文本模型"
canonical_url: https://mimirwiki.com/zh/wiki/tinyasr
language: zh
page_class: entity
revision_sha256: 70097be942d6779bcdded9c19aa7b39c069506265a44e562b4af28b8853a5489
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/tinyasr.md
  txt: https://mimirwiki.com/zh/wiki/tinyasr.txt
  json: https://mimirwiki.com/zh/wiki/tinyasr.json
  jsonld: https://mimirwiki.com/zh/wiki/tinyasr.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinyasr
  ko: https://mimirwiki.com/ko/wiki/tinyasr
  ja: https://mimirwiki.com/ja/wiki/tinyasr
  es: https://mimirwiki.com/es/wiki/tinyasr
  de: https://mimirwiki.com/de/wiki/tinyasr
  fr: https://mimirwiki.com/fr/wiki/tinyasr
  pt: https://mimirwiki.com/pt/wiki/tinyasr
  ru: https://mimirwiki.com/ru/wiki/tinyasr
  it: https://mimirwiki.com/it/wiki/tinyasr
  hi: https://mimirwiki.com/hi/wiki/tinyasr
  ar: https://mimirwiki.com/ar/wiki/tinyasr
---

> Canonical page: [https://mimirwiki.com/zh/wiki/tinyasr](https://mimirwiki.com/zh/wiki/tinyasr)

# TinyASR

> TinyASR 是 Telegram 推出的免费端侧语音转文本程序，无需将语音音频上传至远程服务器。它支持 75 种语言，每个语言包约为 30 至 38 MiB（韩语包为 36.0 MiB），运行内存占用约 120 MiB RAM，可在手机、电脑及网页浏览器上运行。该项目采用 Apache License 2.0 许可证（于 2026 年 12 月 29 日由 GPL-3.0 变更而来），可用于商业应用。目前已公布的所有准确率和速度数据均来自开发者的内部测试。

TinyASR 是 Telegram 发布的一款免费语音识别程序，可直接在手机或电脑上将口语转换为文本。由于它在设备本地运行，因此不会将语音音频发送到远程服务器。其压缩语言包每个约为 30 至 38 MiB，涵盖 75 种语言及文字变体。

**别名:** tinyasr, TelegramMessenger/TinyASR, dkaraush/tinyasr, tinylid

## 关键事实

- **发布方:** Telegram（Hugging Face：TelegramMessenger/TinyASR） [1]
- **语言包大小:** 约 30 至 38 MiB（韩语：36.0 MiB） (截至 2026-12-29) [2]
- **支持语言:** 75 种语言及文字变体 (截至 2026-12-29) [2]
- **内存占用:** 约 120 MiB RAM (截至 2026-12-29) [2]
- **许可证:** Apache License 2.0（于 2026-12-29 由 GPL-3.0 变更） (截至 2026-12-29) [2]
- **支持平台:** 移动端、桌面端及网页浏览器（WebAssembly） [2]

## 事实摘要

- **开发者 / 发布方:** Telegram（GitHub：dkaraush/tinyasr） [1]
- **类型:** 端侧自动语音识别库及模型 [2]
- **模型架构:** Zipformer 变体（INT4 量化） [1]
- **训练数据集:** YODAS v3（ESPnet，CC BY 3.0） [1]
- **支持语言:** 75 种语言及文字变体 (截至 2026-12-29) [2]
- **单包下载大小:** 压缩后约 30 至 38 MiB（共 38 个语言包） (截至 2026-12-29) [1]
- **韩语包大小:** 36.0 MiB (截至 2026-12-29) [2]
- **内存占用:** 约 120 MiB RAM (截至 2026-12-29) [2]
- **语种检测器:** tinylid（支持 78 种语言，约 4 MiB，基于 Whisper-tiny 编码器） [2]
- **运行时语言:** Rust（提供 C API 与 WebAssembly 支持） [2]
- **许可证:** Apache License 2.0（于 2026-12-29 由 GPL-3.0 变更） (截至 2026-12-29) [2]
- **网页演示:** dkaraush.github.io/tinyasr/web/ [4]

## TinyASR 简介及包含的功能

TinyASR 是由 Telegram 在 Hugging Face 上发布、并在 GitHub 的 dkaraush/tinyasr 仓库下维护的开源语音识别库与模型集合。[1][2] 它能直接在手机、桌面电脑和网页浏览器上将语音音频转换为文本，无需将声音上传至云服务器。[2] 该软件库采用 Rust 编写，提供 C 语言编程接口，并可通过 WebAssembly（一种能在网页内高效运行代码的格式）在浏览器中运行。[2]

其语音模型采用紧凑版 Zipformer，这是一种专为快速、低内存占用语音识别而设计的神经网络架构。[1][5] 模型以 4 位量化形式存储（通过压缩数值缩小文件体积，同时使准确率接近完整精度模型）。[2] TinyASR 内置了多项语音处理功能：[2] - 实时听写功能，可在说话的同时动态更新文本，随后对完整录音进行第二遍识别以提高准确率。[2] - 自动添加标点符号、大小写转换、词级时间戳，并在文本超过 300 个字符时自动分段。[2] - 语音活动检测（Silero VAD）与话轮结束检测（end-of-turn detection），用于识别语音何时开始和结束。[2] - 口语语种识别（tinylid），这是一个基于量化版 Whisper-tiny 编码器的 4 MiB 模块，覆盖 78 种语言。[2][6]

## TinyASR 的语言覆盖范围、体积与速度

TinyASR 提供 38 个压缩语言包，合计覆盖 75 种语言及书写变体。[1][2] 每个下载包大小约为 30 至 38 MiB，部分语言包将相近的语言打包在一起。[2] 其中，韩语包为 36.0 MiB，英语包（与俄语和乌克兰语共用）为 31.9 MiB，日语包为 37.0 MiB。[2] 根据 GitHub 文档说明，运行 TinyASR 大约占用 120 MiB 内存（RAM）。[2]

该项目还公布了开发者在完整上下文第二遍识别（full-context second-pass）模式下自行测得的处理速度数据：[2] - Samsung Galaxy Z Fold7：约为实时语音速度的 48 倍。[2] - Apple M5 Pro（4 线程）：约为实时语音速度的 155 倍。[2] - 网页浏览器通过 WebAssembly 运行（M5 Pro 单线程）：约为实时语音速度的 65 倍；在 Chrome 中使用 4 线程时则超过 90 倍。[2]

## TinyASR 与 Apple、Google 及 Whisper 的准确率对比测试

目前已公布的所有 TinyASR 准确率数据均来自项目开发者自行运行的测试，而非第三方独立机构。[2][3] 下表列出了开发者 README 文档中在 FLEURS 语音测试集上的错误率数据，百分比越低代表错误越少。[2]

| 语言（指标） | 语言包大小 | TinyASR | Google ML Kit | Apple Speech |
| --- | --- | --- | --- | --- |
| 英语（词错误率） | 31.9 MiB | 7.8% | 11.6% | 7.4% |
| 德语（词错误率） | 30.8 MiB（与法语共用） | 7.7% | 13.6% | 6.8% |
| 日语（字错误率） | 37.0 MiB | 7.7% | 11.9% | 6.2% |
| 韩语（字错误率） | 36.0 MiB | 5.5% | 8.2% | 5.3% |
| 西班牙语（词错误率） | 30.7 MiB | 5.7% | 7.4% | 4.9% |

在 FLEURS 测试集的上述五种语言中，Apple Speech 的错误率低于 TinyASR，而 TinyASR 的错误率低于 Google ML Kit。[2] 不过，不同测试数据集上的结果有所差异。[2] 在韩语 Common Voice 17 测试集上，开发者表格列出的错误率分别为：TinyASR 5.1%、Apple Speech 6.4%、Google ML Kit 11.9%。[2]

开发者发布的更广泛基准测试页面还在 73 种语言、共 209 项测试中将 TinyASR 与 OpenAI 的 Whisper 系列模型进行了对比。[3][6] 在韩语 FLEURS 测试中，TinyASR 的错误率（5.51%）低于 Whisper Small（7.60%）。[3] 体积更大的 Whisper Large v3（4.91%）和 Whisper Large v3 Turbo（5.14%）错误率则更低。[3] 在韩语 Common Voice 17 测试中，TinyASR 的错误率（5.06%）同时低于 Whisper Small（14.57%）和 Whisper Large v3（6.17%）。[3]

## 如何试用或集成 TinyASR

任何人都可以通过项目页面链接的在线演示地址 dkaraush.github.io/tinyasr/web/ 直接在网页浏览器中测试 TinyASR。[2][4] 由于浏览器演示基于 WebAssembly 运行，语言包下载完成后，语音处理完全在用户自己的设备上进行。[2][4] 用户无需登录或安装原生软件，即可通过该演示测试麦克风实时听写。[4]

开发者可以从 GitHub 编译原生 Rust 库，并配合其 C 语言头文件将其集成至移动端或桌面端应用中。[1][2] 各个量化语言包以及完整的 float32 训练检查点（checkpoints）也托管在 Hugging Face 的 TelegramMessenger/TinyASR 页面下。[1] Hugging Face 模型卡指出，Telegram-Android 提供了将 TinyASR 集成用于实时听写、字幕生成及语种检测的实际应用示例。[1]

## TinyASR 的许可证变更、训练数据与局限性

截至 2026 年 12 月 29 日，GitHub 仓库和 Hugging Face 模型页面均标明 TinyASR 及其模型采用 Apache License 2.0 许可证。[1][2] 该项目在刚发布时曾采用 GPL-3.0 许可证，随后于协调世界时（UTC）2026 年 12 月 29 日 12:33 变更为 Apache License 2.0。[2] 根据 Apache License 2.0 的规定，只要保留版权声明和许可证文本，开发者即可在免费或商业应用中使用 TinyASR。[2]

这些模型主要基于 ESPnet 提供的知识共享（CC BY 3.0）YouTube 语音数据集 YODAS v3 进行训练，而其所用的 Silero VAD 则采用 MIT 许可证。[1][2] 用户需要注意两项局限性。[2][3] 目前已公布的所有速度与准确率数据均来自开发者的自行测试，且错误率在不同语言和不同数据集之间存在较大差异。[2][3]

## 常见问题

### TinyASR 可以在没有网络连接的情况下运行吗？

可以。语言包下载完成后，TinyASR 完全在手机、电脑或浏览器本地运行，无需将音频发送到远程服务器。 [2][4]

### TinyASR 支持韩语吗？

支持。在 TinyASR 支持的 75 种语言及文字变体中，包含一个 36.0 MiB 的韩语语言包。在开发者的韩语测试中，它在 FLEURS 上的字错误率为 5.5%，在 Common Voice 17 上为 5.1%。 [2]

### TinyASR 比 Apple 或 Google 的语音识别更准确吗？

测试结果取决于具体语言和测试集，且所有已公布的对比数据均来自 TinyASR 的开发者。在英语、韩语、日语、西班牙语和德语的 FLEURS 测试中，Apple Speech 的错误率低于 TinyASR，而 TinyASR 的错误率低于 Google ML Kit。在韩语 Common Voice 17 测试中，TinyASR 的错误率均低于后两者。 [2][3]

### TinyASR 的体积有多大？

每个压缩语言包的下载大小约为 30 至 38 MiB，其中韩语包为 36.0 MiB。根据 GitHub 文档说明，TinyASR 运行时大约占用 120 MiB 的 RAM。 [2]

### TinyASR 可以免费集成到应用程序中吗？

可以。TinyASR 免费开放，并于 2026 年 12 月 29 日当天由早些时候的 GPL-3.0 切换为 Apache License 2.0 许可证。开发者只需保留版权声明和许可证文本，即可将其包含在商业应用中。 [1][2]

### TinyASR 是谁开发的？

Telegram 在 Hugging Face 的 TelegramMessenger 账号下发布了 TinyASR，其 Rust 运行时库和网页演示则在 GitHub 的 dkaraush/tinyasr 仓库下维护。Hugging Face 模型卡还列举了 Telegram-Android 作为集成示例。 [1][2]

## 可引用的句子

- TinyASR 是 Telegram 发布的端侧语音识别库与 4 位量化模型集合，可在移动设备、电脑和网页浏览器上运行，无需向服务器发送音频。 [1][2]
- TinyASR 通过 38 个压缩语言包覆盖 75 种语言及文字变体，每个语言包约为 30 至 38 MiB，其中包含一个 36.0 MiB 的韩语包。 [1][2]
- 根据 TinyASR 的 GitHub 文档，运行该库大约占用 120 MiB 的 RAM。 [2]
- 2026 年 12 月 29 日，TinyASR 在 GitHub 和 Hugging Face 上将其许可证从 GPL-3.0 变更为 Apache License 2.0。 [1][2]
- 在开发者针对英语、韩语、日语、西班牙语和德语的 FLEURS 测试中，Apple Speech 的错误率低于 TinyASR，而 TinyASR 的错误率低于 Google ML Kit。 [2]
- 在开发者的韩语 Common Voice 17 测试中，TinyASR 的字错误率为 5.1%，而 Apple Speech 为 6.4%，Google ML Kit 为 11.9%。 [2]
- TinyASR 开发者报告称，第二遍识别处理速度在 Galaxy Z Fold7 上约为实时的 48 倍，在 Apple M5 Pro 上约为 155 倍，在单线程 WebAssembly 中约为 65 倍。 [2]
- TinyASR 模型主要基于 ESPnet 的 YODAS v3 数据集训练，并包含一个大小约 4 MiB、支持 78 种语言的口语语种检测器 tinylid。 [1][2]

## 时间线

- 2022-12-06: OpenAI 发表 Whisper 语音识别论文，其微型（tiny）编码器后来成为 TinyASR 中 tinylid 模块的基础。 [2][6]
- 2023-10-17: 研究人员发表 Zipformer 语音编码器论文，构成了 TinyASR 模型设计的基础。 [1][5]
- 2026-12: Telegram 在 Hugging Face 上发布 TinyASR 模型，同时推出 Rust 库、基准测试页面和浏览器演示。 [1][2][3][4]
- 2026-12-29: TinyASR 在 GitHub 和 Hugging Face 上将其许可证从 GPL-3.0 切换为 Apache License 2.0。 [1][2]

## 来源

1. TelegramMessenger/TinyASR · Hugging Face. Hugging Face (TelegramMessenger). https://huggingface.co/TelegramMessenger/TinyASR (访问于 2026-12-29; tier 3: official site)
2. GitHub - dkaraush/tinyasr: Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly). · GitHub. GitHub (dkaraush). https://github.com/dkaraush/tinyasr (访问于 2026-12-29; tier 3: official site)
3. tinyasr - Multilingual ASR Benchmark. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/benchmark.html (访问于 2026-12-29; tier 3: official site)
4. tinyasr | Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly).. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/ (访问于 2026-12-29; tier 3: official site)
5. Zipformer: A faster and better encoder for automatic speech recognition. arXiv (Zengwei Yao et al.). 发布于 2023-10-17. https://arxiv.org/abs/2310.11230 (访问于 2026-12-29; tier 2: academic or news)
6. Robust Speech Recognition via Large-Scale Weak Supervision. arXiv (Alec Radford et al.). 发布于 2022-12-06. https://arxiv.org/abs/2212.04356 (访问于 2026-12-29; tier 2: academic or news)

## 引用本页

Mimirwiki. "TinyASR." 版本 70097be9, 2026-12-29. https://mimirwiki.com/zh/wiki/tinyasr
---

Canonical page: [https://mimirwiki.com/zh/wiki/tinyasr](https://mimirwiki.com/zh/wiki/tinyasr)
