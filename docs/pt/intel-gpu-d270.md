---
title: "Intel GPU D270 (Crescent Island)"
subtitle: "GPU de data center Xe3P da Intel construída como uma placa PCIe de 350 W refrigerada a ar para inferência de IA"
canonical_url: https://mimirwiki.com/pt/wiki/intel-gpu-d270
language: pt
page_class: entity
revision_sha256: 1830ed82630f272892043dfe85dc1cef99408701e73c5e9f392b833d152c0b1f
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/intel-gpu-d270.md
  txt: https://mimirwiki.com/pt/wiki/intel-gpu-d270.txt
  json: https://mimirwiki.com/pt/wiki/intel-gpu-d270.json
  jsonld: https://mimirwiki.com/pt/wiki/intel-gpu-d270.jsonld
translations:
  en: https://mimirwiki.com/wiki/intel-gpu-d270
  ko: https://mimirwiki.com/ko/wiki/intel-gpu-d270
  ja: https://mimirwiki.com/ja/wiki/intel-gpu-d270
  zh: https://mimirwiki.com/zh/wiki/intel-gpu-d270
  es: https://mimirwiki.com/es/wiki/intel-gpu-d270
  de: https://mimirwiki.com/de/wiki/intel-gpu-d270
  fr: https://mimirwiki.com/fr/wiki/intel-gpu-d270
  ru: https://mimirwiki.com/ru/wiki/intel-gpu-d270
  it: https://mimirwiki.com/it/wiki/intel-gpu-d270
  hi: https://mimirwiki.com/hi/wiki/intel-gpu-d270
  ar: https://mimirwiki.com/ar/wiki/intel-gpu-d270
---

> Canonical page: [https://mimirwiki.com/pt/wiki/intel-gpu-d270](https://mimirwiki.com/pt/wiki/intel-gpu-d270)

# Intel GPU D270 (Crescent Island)

> A Intel GPU D270 lidera a família de inferência GPU D-Series da Intel, revelada como Crescent Island em 14 de outubro de 2025 e nomeada oficialmente no OCP Global Summit em 12 de outubro de 2026. Conta com 32 núcleos Xe3P (256 motores vetoriais e 256 XMX), até 1,3 PFLOPS de pico em FP8 e formato PCIe 5.0 x16 de 350 W refrigerado a ar. A placa da Intel traz 160 GB de memória LPDDR5X, e parceiros ODM podem criar versões de até 480 GB. A amostragem para clientes começou em outubro de 2026 (meta do 2º semestre de 2026), com disponibilidade ampla prevista para 2027 e preços não divulgados. Em medições preliminares da Intel em placa de pré-produção em 12 de dezembro de 2026 (Qwen4-35B-A3B, MXFP4, TP1), vLLM e SGLang atingiram quase 1.000 tokens de saída/s abaixo de 8 ms de TPOT médio e mais de 2.000 tokens/s abaixo de 30 ms.

A Intel GPU D270 (anteriormente conhecida pelo codinome Crescent Island) é uma unidade de processamento gráfico de data center desenvolvida pela Intel para inferência de inteligência artificial, em vez de gráficos 3D. Construída na microarquitetura Xe3P como uma placa PCIe 5.0 x16 de 350 W refrigerada a ar, ela é fornecida com 160 GB de memória LPDDR5X na própria placa da Intel e até 480 GB em configurações de parceiros/ODMs.

**Também conhecido como:** Crescent Island, Intel GPU D-Series, D270

## Fatos principais

- **Arquitetura:** Intel Xe3P (32 núcleos: 256 motores vetoriais, 256 motores XMX) [4]
- **Configuração de memória:** 160 GB LPDDR5X (placa Intel); até 480 GB (parceiros ODM) [4]
- **Formato / TDP:** Placa PCIe 5.0 x16 de 350 W refrigerada a ar [4]
- **Amostragem / Disponibilidade:** Amostragem iniciada em out. de 2026 (2º sem. de 2026); disponibilidade ampla prevista para 2027 [4]
- **Preços / Testes de terceiros:** Preços e benchmarks independentes não divulgados até dez. de 2026 [4]

## Dados básicos

- **Nome do produto:** Intel GPU D270 (GPU D-Series) [4]
- **Codinome:** Crescent Island [2]
- **Fabricante:** Intel Corporation [2]
- **Microarquitetura:** Xe3P (focada em inferência, sem blocos 3D/RT/exibição) [4]
- **Especificações de computação (Intel):** 32 núcleos Xe3P, 32 MB L2, 1,3 PFLOPS de pico em FP8, FP4-FP64 [4]
- **Memória:** 160 GB LPDDR5X (placa Intel); até 480 GB (placas de parceiros/ODM) [4]
- **Largura de banda informada (Intel):** 1,5 TB/s [4]
- **Térmica / Barramento:** 350 W refrigerada a ar, PCIe 5.0 x16 [4]
- **Bloco de mídia:** 4 codificadores e 4 decodificadores [4]
- **Amostragem para clientes:** Iniciada em outubro de 2026 (meta para o 2º semestre de 2026) [4]

## Histórico de anúncios e posicionamento exclusivo para inferência

A Intel revelou a GPU de data center com o codinome Crescent Island em 14 de outubro de 2025 no OCP Global Summit, posicionando-a como um acelerador de inferência otimizado em energia e custo para servidores corporativos padrão refrigerados a ar.[2][5] Na Computex 2026, em junho, a cobertura destacou o projeto PCIe de 350 W refrigerado a ar da Intel e as configurações de parceiros com até 480 GB de LPDDR5X.[6] Em agosto de 2026, no Hot Chips 2026, arquitetos da Intel detalharam o foco da Crescent Island em tokens por watt, grande capacidade de memória e software aberto para inferência de IA agêntica.[3]

Em 12 de outubro de 2026, no OCP Global Summit, a Intel nomeou formalmente a família como Intel GPU D-Series, liderada pela D270, e confirmou que a amostragem para clientes havia começado.[4] A Intel projeta disponibilidade ampla em 2027, embora datas exatas de lançamento e preços permaneçam não divulgados.[4][6]

## Arquitetura e especificações de hardware divulgadas

De acordo com divulgações da Intel relatadas pela Jon Peddie Research, a D270 é o primeiro chip construído na Xe3P, uma derivada da Xe3 ajustada para inferência.[4] A Intel removeu o hardware de ray tracing, unidades gráficas 3D e pipelines de exibição para dedicar a área do die à computação matricial e vetorial.[4]

| Especificação | Valor divulgado | Notas |
| --- | --- | --- |
| Núcleos | 32 núcleos Xe3P | 8 motores vetoriais + 8 motores matriciais XMX por núcleo (256 de cada)[4] |
| Profundidade sistólica XMX | 16 níveis | Acima dos 4 níveis na Xe3[4] |
| Cache | 32 MB L2 unificado | Arquivo de registradores de 1 MB e 512 KB L1 por núcleo[4] |
| Computação FP8 de pico | 1,3 PFLOPS | Suporta tipos de dados de FP4 até FP64[4][6] |
| Memória (placa Intel) | 160 GB LPDDR5X | Até 480 GB em versões de parceiros/ODM[4] |
| Largura de banda de memória (Intel) | 1,5 TB/s | Especificação divulgada pela empresa[4] |
| Bloco de mídia | 4 codificadores / 4 decodificadores | Suporte de vídeo para pipelines multimodais[4] |
| Energia / Formato | 350 W, refrigerada a ar | Placa PCIe 5.0 x16[4] |

A Intel afirma que uma única placa pode servir modelos de até 300 bilhões de parâmetros e que um servidor com oito GPUs pode lidar com modelos acima de 1 trilhão de parâmetros, dependendo da quantização e da carga de trabalho.[4]

## Pilha de software aberto e medições preliminares da Intel de dezembro de 2026

Em 23 de dezembro de 2026, a Intel publicou resultados de prontidão de software demonstrando suporte para os frameworks de código aberto de inferência vLLM e SGLang na D270.[1] Os números relatados são medições preliminares de engenharia da própria Intel realizadas em 12 de dezembro de 2026 usando 1 placa de pré-produção (TP1, de 4 instaladas) em um servidor com um processador Intel Xeon 6741P (48 núcleos, 768 GB DDR5) e Ubuntu 26.04.1.[1] A placa de GPU testada contava com 160 GiB de LPDDR5X (163.828 MiB), GT0 travado a 2.500 MHz e limite de potência de 350 W.[1]

Usando o modelo Qwen4-35B-A3B com quantização MXFP4, uma carga de trabalho de 8.192 tokens de entrada e 1.024 tokens de saída (conjunto de dados de texto neutro AIPerf) e predição de múltiplos tokens (MTP) ativada, a Intel relatou taxa de transferência agregada de saída tanto no SGLang quanto no vLLM de:[1]

- **Cenário interativo:** Quase 1.000 tokens de saída por segundo, mantendo o tempo médio por token de saída (TPOT) abaixo de 8 milissegundos.[1]
- **Cenário de alta taxa de transferência:** Mais de 2.000 tokens de saída por segundo, mantendo o TPOT médio abaixo de 30 milissegundos.[1]
- **Aceitação de MTP:** O SGLang alcançou um comprimento de aceitação de 2,82 (~60,5% de taxa de aceitação de tokens propostos); o vLLM alcançou 2,60 (~53,3%).[1]

A Intel alertou que o desempenho da decodificação especulativa varia conforme a carga de trabalho e o comprimento de aceitação, e classificou todos os números como medições preliminares de engenharia em hardware de pré-produção.[1]

## Detalhes não confirmados e limites de implantação

Até 27 de dezembro de 2026, a Intel não havia anunciado preços de tabela, datas exatas de disponibilidade geral em 2027, especificações finais de produção para placas de parceiros de 480 GB ou resultados independentes de benchmarks de terceiros.[1][4] Como os números de dezembro de 2026 provêm exclusivamente dos testes de pré-produção da Intel com uma única placa em um modelo quantizado, o desempenho amplo de serviço em cenários reais em diversos modelos e clusters com múltiplas placas permanece não confirmado.[1]

## Perguntas frequentes

### Qual é a relação entre a Intel GPU D270 e a Crescent Island?

Crescent Island foi o codinome original da Intel revelado em 14 de outubro de 2025. No OCP Global Summit em 12 de outubro de 2026, a Intel nomeou formalmente a família de produtos como Intel GPU D-Series, liderada pela D270. [2][4]

### Quanta memória tem a Intel GPU D270?

A própria placa D270 da Intel é fornecida com 160 GB de memória LPDDR5X. Parceiros do ecossistema e ODMs podem desenvolver configurações com até 480 GB de LPDDR5X. [4][6]

### Quais são as principais especificações de hardware e a potência nominal da D270?

Segundo divulgações da Intel, a D270 utiliza 32 núcleos Xe3P (256 motores vetoriais e 256 motores XMX), 32 MB de cache L2, 1,3 PFLOPS de computação FP8 de pico, 1,5 TB/s de largura de banda de memória e suporte de FP4 a FP64 em uma placa PCIe 5.0 x16 de 350 W refrigerada a ar, sem blocos de gráficos 3D, ray tracing ou exibição. [4][6]

### Quando a Intel GPU D270 estará disponível e quanto custa?

A amostragem para clientes começou em outubro de 2026 (dentro da meta da Intel para o 2º semestre de 2026), e a disponibilidade ampla é esperada em 2027. Os preços e as datas exatas de envio não foram anunciados. [4][6]

### O que mediu a publicação de benchmark da Intel de dezembro de 2026?

Em 12 de dezembro de 2026, a Intel realizou medições preliminares de engenharia em 1 placa D270 de pré-produção (160 GiB LPDDR5X, 350 W, host Xeon 6741P) executando o Qwen4-35B-A3B (MXFP4, 8.192 entrada / 1.024 saída, MTP ativado, texto neutro AIPerf, TP1). Tanto o SGLang quanto o vLLM atingiram quase 1.000 tokens de saída/s abaixo de 8 ms de TPOT médio e mais de 2.000 tokens de saída/s abaixo de 30 ms de TPOT médio. [1]

## Frases citáveis

- A Intel revelou a Crescent Island em 14 de outubro de 2025 e a nomeou formalmente como Intel GPU D270 (GPU D-Series) no OCP Global Summit em 12 de outubro de 2026. [2][4]
- A própria placa D270 da Intel conta com 160 GB de memória LPDDR5X, enquanto parceiros ODM podem produzir placas com até 480 GB. [4]
- A D270 utiliza 32 núcleos Xe3P (256 motores vetoriais e 256 motores XMX) em uma placa PCIe 5.0 x16 de 350 W refrigerada a ar, especificada pela Intel em 1,3 PFLOPS de pico em FP8 e 1,5 TB/s de largura de banda. [4]
- A amostragem para clientes da Intel GPU D270 começou em outubro de 2026, com preços e benchmarks independentes de terceiros ainda não divulgados. [4]
- Nos testes preliminares de engenharia da Intel de 12 de dezembro de 2026 em uma placa de pré-produção (Qwen4-35B-A3B, MXFP4, 8K entrada / 1K saída, MTP ativado, TP1), tanto o SGLang quanto o vLLM atingiram quase 1.000 tokens de saída/s abaixo de 8 ms de TPOT médio e mais de 2.000 tokens de saída/s abaixo de 30 ms de TPOT médio. [1]

## Linha do tempo

- 2025-10-14: A Intel anuncia sua futura GPU de data center focada em inferência, com o codinome Crescent Island (Xe3P, 160 GB LPDDR5X), no OCP Global Summit de 2025. [2][5]
- 2026-06: A cobertura da Computex 2026 detalha o projeto PCIe de 350 W refrigerado a ar e as versões de parceiros com até 480 GB de LPDDR5X. [6]
- 2026-08-24: A Intel apresenta a arquitetura de inferência de IA agêntica da Crescent Island no Hot Chips 2026. [3]
- 2026-10-12: No OCP Global Summit, a Intel nomeia o produto como Intel GPU D270 (D-Series), publica as especificações principais e inicia a amostragem para clientes. [4]
- 2026-12-12: A Intel realiza medições preliminares de engenharia de inferência em uma placa D270 de pré-produção executando o Qwen4-35B-A3B com SGLang e vLLM. [1]
- 2026-12-23: A Intel publica seu anúncio de prontidão de software da D270 detalhando as medições preliminares de 12 de dezembro. [1]

## Fontes

1. Intel GPU D270: Software Ready for Evolving AI Models. Intel Newsroom. publicado 2026-12-23. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html (verificado 2026-12-27; tier 3: official site)
2. Intel to Expand AI Accelerator Portfolio with New GPU (Crescent Island). Intel Newsroom. publicado 2025-10-14. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/intel-to-expand-ai-accelerator-portfolio-with-new-gpu.html (verificado 2026-12-27; tier 3: official site)
3. Intel Crescent Island 160GB to 480GB LPDDR5X AI GPU at Hot Chips 2026. ServeTheHome. publicado 2026-08-24. https://www.servethehome.com/intel-crescent-island-160gb-to-480gb-lpddr5x-ai-gpu-at-hot-chips-2026/ (verificado 2026-12-27; tier 2: academic or news)
4. Intel's D270 puts inference in ordinary racks. Jon Peddie Research. publicado 2026-10-14. https://www.jonpeddie.com/news/intels-d270-puts-inference-in-ordinary-racks/ (verificado 2026-12-27; tier 2: academic or news)
5. Intel unveils Crescent Island, an inference-only GPU with Xe3P architecture and 160GB of memory. Tom's Hardware. publicado 2025-10-14. https://www.tomshardware.com/pc-components/gpus/intel-unveils-crescent-island-an-inference-only-gpu-with-xe3p-architecture-and-160gb-of-memory (verificado 2026-12-27; tier 2: academic or news)
6. Intel Crescent Island data center GPU supports up to 480GB LPDDR5X with 350W air-cooled TDP. TechSpot. publicado 2026-06-01. https://www.techspot.com/news/112608-intel-crescent-island-gpu-support-up-480gb-lpddr5x.html (verificado 2026-12-27; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Intel GPU D270 (Crescent Island)." Versão 1830ed82, 2026-12-27. https://mimirwiki.com/pt/wiki/intel-gpu-d270
---

Canonical page: [https://mimirwiki.com/pt/wiki/intel-gpu-d270](https://mimirwiki.com/pt/wiki/intel-gpu-d270)
