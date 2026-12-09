---
title: "PaddleOCR-VL-1.8"
subtitle: "飞桨团队开发的两阶段轻量级视觉语言文档解析模型"
canonical_url: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
language: zh
page_class: entity
revision_sha256: ac3ab4d8e54a8d1ea1808cae3ed1edf9026a3da35ca67a5882270d5258ba7ad2
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8.md
  txt: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8.txt
  json: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8.json
  jsonld: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8.jsonld
translations:
  en: https://mimirwiki.com/wiki/paddleocr-vl-1-8
  ko: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
  ja: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
  es: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
  de: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
  fr: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
  pt: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
  ru: https://mimirwiki.com/ru/wiki/paddleocr-vl-1-8
  it: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
  hi: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
  ar: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
---

> Canonical page: [https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8](https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8)

# PaddleOCR-VL-1.8

> PaddleOCR-VL-1.8 是飞桨团队于 2026 年 12 月以 Apache-2.0 许可证发布的开源文档解析模型，也是 PaddleOCR 3.8.0 的默认解析流程。它采用两阶段架构，将 PP-DocLayoutV4 版面分析模型与 9 亿参数的视觉语言识别模型相结合，重点处理拍摄或变形的页面、生僻字和中国少数民族文字。

PaddleOCR-VL-1.8 是飞桨（PaddlePaddle）团队于 2026 年 12 月发布的轻量级视觉语言文档解析系统，可从图像和 PDF 中提取结构化文本、表格和公式，并确定阅读顺序。它将新版版面分析模型 PP-DocLayoutV4 与一个拥有 9 亿参数的视觉语言区域识别模型相结合，是 PaddleOCR 3.8.0 的默认文档解析流程。

**别名:** PaddleOCR-VL 1.8, 패들OCR-VL 1.8

## 关键事实

- **开发团队:** 飞桨团队 [1]
- **发布日期:** 2026-12-03（v3.8.0） [6]
- **识别模型规模:** 9 亿参数 [1]
- **许可证:** Apache-2.0 (截至 2026-12-07) [3]

## 事实摘要

- **开发团队:** 飞桨团队（Cheng Cui 等） [2]
- **技术报告:** arXiv:2612.04209（2026-12-02） [2]
- **软件版本:** PaddleOCR v3.8.0（2026-12-03） [6]
- **版面分析模型:** PP-DocLayoutV4 [2]
- **识别模型:** 9 亿参数的视觉语言模型 [1]
- **吞吐量（A100）:** 4.34 页/秒（开发团队报告） (截至 2026-12-07) [3]
- **Python 及依赖要求:** Python 3.9 或更高版本，以及 PaddleX 3.8.x (截至 2026-12-04) [1]
- **Python requirement:** Python 3.9+ and PaddleX 3.8.x (截至 2026-12-03) [6]

## PaddleOCR-VL-1.8 的两阶段架构与 PP-DocLayoutV4

PaddleOCR-VL-1.8 沿用 PaddleOCR-VL 系列的两阶段架构，将版面分析与区域级识别分开。[1][2] 这一流程无需将内容密集的整页输入大型端到端多模态模型。第一阶段先定位各个区域并确定阅读顺序，再由拥有 9 亿参数的视觉语言识别模型逐一识别裁剪出的版面元素。[1]

在第一阶段，PaddleOCR-VL-1.8 引入 PP-DocLayoutV4。该模型可预测四边形边界框、估计页面几何形态以按需进行变形校正，并在一次前向传播中联合建模直接后继关系与先后关系，为版面元素排序。[2][6] 对于多页文档，该流程支持合并跨页表格、重建标题层级和拼接被分页截断的段落。[6]

## PaddleOCR-VL-1.8 的长尾识别与文字覆盖范围

PaddleOCR-VL-1.8 针对实际扫描件和照片中仍然存在的识别难题，包括汉字生僻字、少数民族文字、古籍、复杂表格和数学公式。[1][2] 根据技术报告（arXiv:2612.04209），开发团队通过数据挖掘并排除污染样本、共识标注、定向合成以及基于识别错误的迭代，重建了识别模型的训练数据。[2]

飞桨团队在 PaddleOCR v3.8.0 的发布说明中报告，汉字生僻字识别准确率从 47.92% 提高至 98.91%。[6] 在涵盖八种中国少数民族文字的 CMLOCRBench 上，PaddleOCR-VL-1.8 的 1-CER（1 减去字符错误率）为 0.868，即平均准确率为 86.8%，并新增了对传统蒙古文和凉山规范彝文的原生支持。[2][6]

## PaddleOCR-VL-1.8 的开发团队基准评测与推理吞吐量

飞桨团队在四项公开文档解析基准上评估了 PaddleOCR-VL-1.8，四项平均得分为 93.58，在作者测试的专用光学字符识别（OCR）模型和通用多模态模型中综合得分最高。[1][2]

| 基准 | 开发团队报告的得分 |
| --- | --- |
| OmniDocBench v1.6 | 97.44 |
| Real5-OmniDocBench | 94.67 |
| Wild-OmniDocBench | 91.18 |
| MDPBench（17 种语言） | 91.02 |

在服务端推理速度方面，飞桨团队报告，在高并发条件下使用单张 NVIDIA A100 GPU，解析吞吐量为每秒 4.34 页。[1] 所有基准得分和速度测量结果均由开发团队报告。发布文档未涵盖独立第三方的复现结果，也未说明模型在不同扫描质量、语言和硬件配置下的表现。[1][2]

## PaddleOCR-VL-1.8 的部署及其在 PaddleOCR 3.8.0 中的集成

PaddleOCR v3.8.0 于 2026 年 12 月 3 日以 Apache-2.0 许可证发布，PaddleOCR-VL-1.8 成为该版本的默认文档解析流程。[3][5][6] 运行该流程需要 Python 3.9 或更高版本以及 PaddleX 3.8.x。[6]

根据发布说明和文档，部署方式包括本地推理、使用 Transformers 进行区域识别、使用面向标准 NVIDIA GPU 和 SM120 GPU 的在线及离线 Docker 镜像，以及使用配套的 PaddleX 3.8 镜像和 SDK 部署高稳定性服务（HPS）。上述 Docker 镜像共用 vLLM 0.19.0 服务端镜像。[4][5][6]

## 常见问题

### 什么是 PaddleOCR-VL-1.8？

PaddleOCR-VL-1.8 是飞桨团队于 2026 年 12 月发布的两阶段视觉语言文档解析系统。它结合了 PP-DocLayoutV4 版面分析模型和一个拥有 9 亿参数的视觉语言识别模型，是 PaddleOCR 3.8.0 的默认文档解析流程。 [1][2][6]

### PaddleOCR-VL-1.8 为什么将版面分析与文本识别分开？

将版面分析与识别分开后，PP-DocLayoutV4 可以在一次前向传播中完成四边形区域定位、阅读顺序判断，并按需进行页面几何校正。轻量级的 9 亿参数视觉语言识别模型则每次只处理一个裁剪出的区域。 [1][2][6]

### 开发团队报告了 PaddleOCR-VL-1.8 的哪些基准得分？

飞桨团队报告的得分分别为 OmniDocBench v1.6 上的 97.44、Real5-OmniDocBench 上的 94.67、Wild-OmniDocBench 上的 91.18，以及涵盖 17 种语言的 MDPBench 上的 91.02，平均得分为 93.58。团队同时报告，单张 A100 GPU 的解析吞吐量为每秒 4.34 页。 [1][2]

### PaddleOCR-VL-1.8 新增了对哪些文字的支持，长尾识别有哪些改进？

开发团队报告，汉字生僻字识别准确率从 47.92% 提高至 98.91%，在 CMLOCRBench 涵盖的八种中国少数民族文字上的平均准确率为 86.8%（1-CER 为 0.868），并新增了对传统蒙古文和凉山规范彝文的原生支持。 [2][6]

## 可引用的句子

- PaddleOCR-VL-1.8 采用两阶段文档解析流程，将 PP-DocLayoutV4 版面分析模型与一个拥有 9 亿参数的视觉语言识别模型相结合。 [1][2]
- PaddleOCR-VL-1.8 成为 2026 年 12 月 3 日发布的 PaddleOCR v3.8.0 的默认文档解析流程。 [5][6]
- 在开发团队的评测中，PaddleOCR-VL-1.8 在 OmniDocBench v1.6、Real5-OmniDocBench、Wild-OmniDocBench 和 MDPBench 上的得分分别为 97.44、94.67、91.18 和 91.02。 [1][2]
- 飞桨团队报告，PaddleOCR-VL-1.8 在单张 NVIDIA A100 GPU 上的解析吞吐量为每秒 4.34 页。 [1]
- PaddleOCR-VL-1.8 在涵盖八种中国少数民族文字的 CMLOCRBench 上的 1-CER 为 0.868，并原生支持传统蒙古文和凉山规范彝文。 [2][6]

## 时间线

- 2026-12-02: 飞桨团队在 arXiv 发布 PaddleOCR-VL-1.8 技术报告（arXiv:2612.04209）。 [2]
- 2026-12-03: PaddleOCR v3.8.0 在 GitHub 发布，采用集成 PP-DocLayoutV4 的 PaddleOCR-VL-1.8 作为默认文档解析流程。 [6][5]
- 2026-12-04: 飞桨团队在 Hugging Face 发布 PaddleOCR-VL-1.8 的发布文章。 [1]
- 2026-12-06: PaddlePaddle/PaddleOCR-VL-1.8 的模型卡在 Hugging Face 更新，采用 Apache-2.0 许可证。 [3]

## 来源

1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference & Broader Language Coverage for Document Parsing. PaddlePaddle (via Hugging Face Blog). 发布于 2026-12-04. https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b (访问于 2026-12-07; tier 3: official site)
2. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing. arXiv (Cheng Cui et al.). 发布于 2026-12-02. https://arxiv.org/abs/2612.04209 (访问于 2026-12-07; tier 2: academic or news)
3. PaddlePaddle/PaddleOCR-VL-1.8 model card. PaddlePaddle (via Hugging Face). 发布于 2026-12-06. https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 (访问于 2026-12-07; tier 3: official site)
4. PaddleOCR-VL-1.8 Introduction. PaddleOCR Documentation. https://www.paddleocr.ai/main/en/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.html (访问于 2026-12-07; tier 3: official site)
5. PaddleOCR release update log. PaddlePaddle (via GitHub). https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/update/update.en.md (访问于 2026-12-07; tier 3: official site)
6. PaddleOCR Releases (v3.8.0). PaddlePaddle (via GitHub). 发布于 2026-12-03. https://github.com/PaddlePaddle/PaddleOCR/releases (访问于 2026-12-07; tier 3: official site)

## 引用本页

Mimirwiki. "PaddleOCR-VL-1.8." 版本 ac3ab4d8, 2026-12-07. https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
---

Canonical page: [https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8](https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8)
