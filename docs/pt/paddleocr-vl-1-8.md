---
title: "PaddleOCR-VL-1.8"
subtitle: "Modelo compacto de visão e linguagem da PaddlePaddle para análise de documentos em duas etapas"
canonical_url: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
language: pt
page_class: entity
revision_sha256: 94b619823756b54b76cd2574e52cfed6ceea5f58ac975faf7a35936d69ae84ac
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8.md
  txt: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8.txt
  json: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8.json
  jsonld: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8.jsonld
translations:
  en: https://mimirwiki.com/wiki/paddleocr-vl-1-8
  ko: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
  ja: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
  zh: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
  es: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
  de: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
  fr: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
  ru: https://mimirwiki.com/ru/wiki/paddleocr-vl-1-8
  it: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
  hi: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
  ar: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
---

> Canonical page: [https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8](https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8)

# PaddleOCR-VL-1.8

> O PaddleOCR-VL-1.8 é um modelo de código aberto sob a licença Apache-2.0, lançado pela equipe da PaddlePaddle em dezembro de 2026 como fluxo padrão de análise de documentos do PaddleOCR 3.8.0. Sua arquitetura em duas etapas combina a análise de layout pelo PP-DocLayoutV4 com um modelo de reconhecimento de visão e linguagem de 900 milhões de parâmetros. O modelo foi desenvolvido para lidar com páginas fotografadas ou deformadas, caracteres raros e sistemas de escrita de minorias étnicas da China.

O PaddleOCR-VL-1.8 é um sistema compacto de visão e linguagem para análise de documentos, lançado pela equipe da PaddlePaddle em dezembro de 2026. Ele extrai texto estruturado, tabelas, fórmulas e a ordem de leitura de imagens e arquivos PDF. O sistema combina o PP-DocLayoutV4, um novo modelo de análise de layout, com um modelo de visão e linguagem de 900 milhões de parâmetros para reconhecimento por região e constitui o fluxo padrão de análise de documentos do PaddleOCR 3.8.0.

**Também conhecido como:** PaddleOCR-VL 1.8, 패들OCR-VL 1.8

## Fatos principais

- **Desenvolvedor:** Equipe da PaddlePaddle [1]
- **Data de lançamento:** 2026-12-03 (v3.8.0) [6]
- **Tamanho do modelo de reconhecimento:** 900 milhões de parâmetros [1]
- **Licença:** Apache-2.0 (em 2026-12-07) [3]

## Dados básicos

- **Desenvolvedor:** Equipe da PaddlePaddle (Cheng Cui et al.) [2]
- **Relatório técnico:** arXiv:2612.04209 (2026-12-02) [2]
- **Lançamento do software:** PaddleOCR v3.8.0 (2026-12-03) [6]
- **Modelo de análise de layout:** PP-DocLayoutV4 [2]
- **Modelo de reconhecimento:** Modelo de visão e linguagem de 900 milhões de parâmetros [1]
- **Licença:** Apache-2.0 (em 2026-12-07) [3]
- **Taxa de processamento (A100):** 4,34 páginas/s (dados do desenvolvedor) (em 2026-12-04) [1]
- **Requisitos de software:** Python 3.9 ou posterior e PaddleX 3.8.x (em 2026-12-03) [6]

## Arquitetura em duas etapas do PaddleOCR-VL-1.8 e PP-DocLayoutV4

O PaddleOCR-VL-1.8 mantém a arquitetura em duas etapas da série PaddleOCR-VL, que separa a análise de layout do reconhecimento por região.[1][2] Em vez de enviar uma página inteira com conteúdo denso a um grande modelo multimodal de ponta a ponta, a primeira etapa localiza as regiões e determina a ordem de leitura. Assim, o modelo de reconhecimento de visão e linguagem de 900 milhões de parâmetros lê um elemento recortado por vez.[1]

Na primeira etapa, o PaddleOCR-VL-1.8 introduz o PP-DocLayoutV4, que prevê caixas delimitadoras quadrilaterais, estima a geometria da página para permitir a correção opcional de deformações e ordena os elementos do layout ao modelar conjuntamente as relações de sucessão e de precedência em uma única passagem pelo modelo.[2][6] Em documentos com várias páginas, o fluxo permite unir tabelas que se estendem por mais de uma página, reconstruir a hierarquia de títulos e reunir trechos de parágrafos separados por quebras de página.[6]

## Reconhecimento de casos raros e cobertura de sistemas de escrita no PaddleOCR-VL-1.8

O PaddleOCR-VL-1.8 foi desenvolvido para lidar com falhas que persistem em digitalizações e fotografias de documentos reais, incluindo dificuldades com caracteres chineses raros, sistemas de escrita de minorias étnicas, livros antigos, tabelas complexas e fórmulas matemáticas.[1][2] Segundo o relatório técnico (arXiv:2612.04209), a equipe de desenvolvimento reconstruiu o conjunto de dados para treinamento do modelo de reconhecimento por meio de mineração de dados com descontaminação, rotulagem por consenso, síntese direcionada de dados e refinamento iterativo com base nos erros.[2]

Nas notas de lançamento do PaddleOCR v3.8.0, a equipe informa que a taxa de acerto no reconhecimento de caracteres chineses raros subiu de 47,92% para 98,91%.[6] No CMLOCRBench, que abrange oito sistemas de escrita de minorias étnicas da China, o PaddleOCR-VL-1.8 alcança 0,868 (1-CER, ou 86,8% de acerto em média) e passa a oferecer suporte nativo à escrita mongol tradicional e à escrita yi padronizada de Liangshan.[2][6]

## Avaliações do desenvolvedor e taxa de processamento na inferência do PaddleOCR-VL-1.8

A equipe da PaddlePaddle avaliou o PaddleOCR-VL-1.8 em quatro benchmarks públicos de análise de documentos. O sistema obteve uma pontuação média de 93,58 nas quatro avaliações, o melhor resultado geral entre os modelos especializados em reconhecimento óptico de caracteres (OCR) e os modelos multimodais de uso geral testados pelos autores.[1][2]

| Benchmark | Pontuação informada pelo desenvolvedor |
| --- | --- |
| OmniDocBench v1.6 | 97,44 |
| Real5-OmniDocBench | 94,67 |
| Wild-OmniDocBench | 91,18 |
| MDPBench (17 idiomas) | 91,02 |

Em condições de alta concorrência, a equipe da PaddlePaddle informa uma taxa de processamento de 4,34 páginas por segundo com uma única GPU NVIDIA A100.[1] Todas as pontuações e medições de velocidade foram informadas pelo desenvolvedor. A documentação de lançamento não inclui a reprodução dos resultados por terceiros independentes nem abrange o desempenho em digitalizações de diferentes qualidades, em diferentes idiomas e em diferentes configurações de hardware.[1][2]

## Implantação do PaddleOCR-VL-1.8 e integração com o PaddleOCR 3.8.0

O PaddleOCR-VL-1.8 tornou-se o fluxo padrão de análise de documentos do PaddleOCR v3.8.0, lançado em 3 de dezembro de 2026 sob a licença Apache-2.0.[3][5][6] Para executar o fluxo, são necessários o Python 3.9 ou posterior e o PaddleX 3.8.x.[6]

Segundo as notas de lançamento e a documentação, as opções de implantação incluem inferência local, reconhecimento por região com a biblioteca Transformers, imagens Docker para uso online e offline em GPUs NVIDIA padrão e SM120 que compartilham as imagens de servidor do vLLM 0.19.0, e serviço de inferência de alta estabilidade (HPS) com imagens e SDK correspondentes do PaddleX 3.8.[4][5][6]

## Perguntas frequentes

### O que é o PaddleOCR-VL-1.8?

O PaddleOCR-VL-1.8 é um sistema de visão e linguagem para análise de documentos em duas etapas, lançado pela equipe da PaddlePaddle em dezembro de 2026. Ele combina o PP-DocLayoutV4, responsável pela análise de layout, com um modelo de reconhecimento de visão e linguagem de 900 milhões de parâmetros. É o fluxo padrão de análise de documentos do PaddleOCR 3.8.0. [1][2][6]

### Por que o PaddleOCR-VL-1.8 separa a análise de layout do reconhecimento de texto?

A separação permite que o PP-DocLayoutV4 localize as regiões quadrilaterais, determine a ordem de leitura e, opcionalmente, corrija a geometria da página em uma única passagem. O modelo compacto de reconhecimento de visão e linguagem, com 900 milhões de parâmetros, processa uma região recortada por vez. [1][2][6]

### Quais pontuações os desenvolvedores informaram para o PaddleOCR-VL-1.8 nos benchmarks?

A equipe da PaddlePaddle informou pontuações de 97,44 no OmniDocBench v1.6, 94,67 no Real5-OmniDocBench, 91,18 no Wild-OmniDocBench e 91,02 no MDPBench, que abrange 17 idiomas. A média foi de 93,58 e a taxa de processamento informada foi de 4,34 páginas por segundo com uma única GPU A100. [1][2]

### Quais sistemas de escrita passaram a ser compatíveis e quais melhorias no reconhecimento de casos raros foram introduzidas no PaddleOCR-VL-1.8?

Os desenvolvedores informam que a taxa de acerto no reconhecimento de caracteres chineses raros subiu de 47,92% para 98,91%. Também relatam uma taxa média de acerto de 86,8% (0,868 na métrica 1-CER) nos oito sistemas de escrita de minorias étnicas da China avaliados no CMLOCRBench, além de suporte nativo à escrita mongol tradicional e à escrita yi padronizada de Liangshan. [2][6]

## Frases citáveis

- O PaddleOCR-VL-1.8 combina o PP-DocLayoutV4, modelo de análise de layout, com um modelo de reconhecimento de visão e linguagem de 900 milhões de parâmetros em um fluxo de análise de documentos em duas etapas. [1][2]
- O PaddleOCR-VL-1.8 tornou-se o fluxo padrão de análise de documentos do PaddleOCR v3.8.0, lançado em 3 de dezembro de 2026. [5][6]
- Nas avaliações do desenvolvedor, o PaddleOCR-VL-1.8 obteve 97,44 no OmniDocBench v1.6, 94,67 no Real5-OmniDocBench, 91,18 no Wild-OmniDocBench e 91,02 no MDPBench. [1][2]
- A equipe da PaddlePaddle informa que o PaddleOCR-VL-1.8 processa 4,34 páginas por segundo com uma única GPU NVIDIA A100. [1]
- O PaddleOCR-VL-1.8 alcança 0,868 (1-CER) nos oito sistemas de escrita de minorias étnicas da China avaliados no CMLOCRBench e oferece suporte nativo à escrita mongol tradicional e à escrita yi padronizada de Liangshan. [2][6]

## Linha do tempo

- 2026-12-02: A equipe da PaddlePaddle publica o relatório técnico do PaddleOCR-VL-1.8 no arXiv (arXiv:2612.04209). [2]
- 2026-12-03: O PaddleOCR v3.8.0 é lançado no GitHub com o PaddleOCR-VL-1.8 e o PP-DocLayoutV4 compondo o fluxo padrão de análise de documentos. [6][5]
- 2026-12-04: A equipe da PaddlePaddle publica o artigo de lançamento do PaddleOCR-VL-1.8 no Hugging Face. [1]
- 2026-12-06: A ficha do modelo PaddlePaddle/PaddleOCR-VL-1.8 é atualizada no Hugging Face sob a licença Apache-2.0. [3]

## Fontes

1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference & Broader Language Coverage for Document Parsing. PaddlePaddle (via Hugging Face Blog). publicado 2026-12-04. https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b (verificado 2026-12-07; tier 3: official site)
2. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing. arXiv (Cheng Cui et al.). publicado 2026-12-02. https://arxiv.org/abs/2612.04209 (verificado 2026-12-07; tier 2: academic or news)
3. PaddlePaddle/PaddleOCR-VL-1.8 model card. PaddlePaddle (via Hugging Face). publicado 2026-12-06. https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 (verificado 2026-12-07; tier 3: official site)
4. PaddleOCR-VL-1.8 Introduction. PaddleOCR Documentation. https://www.paddleocr.ai/main/en/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.html (verificado 2026-12-07; tier 3: official site)
5. PaddleOCR release update log. PaddlePaddle (via GitHub). https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/update/update.en.md (verificado 2026-12-07; tier 3: official site)
6. PaddleOCR Releases (v3.8.0). PaddlePaddle (via GitHub). publicado 2026-12-03. https://github.com/PaddlePaddle/PaddleOCR/releases (verificado 2026-12-07; tier 3: official site)

## Citar esta página

Mimirwiki. "PaddleOCR-VL-1.8." Versão 94b61982, 2026-12-07. https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
---

Canonical page: [https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8](https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8)
