---
title: "Hydra 1 Flash (Perplexity)"
subtitle: "Modelo de pesquisa multiagente MoE de 321B de pesos abertos pós-treinado a partir do GLM-5.3-Flash"
canonical_url: https://mimirwiki.com/pt/wiki/hydra-1-flash
language: pt
page_class: entity
revision_sha256: 3e98742a671c519b17ad02e141eeb79366d2bc7bd71101b2c00d7ce4cc8e5fc9
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/pt/wiki/hydra-1-flash.md
  txt: https://mimirwiki.com/pt/wiki/hydra-1-flash.txt
  json: https://mimirwiki.com/pt/wiki/hydra-1-flash.json
  jsonld: https://mimirwiki.com/pt/wiki/hydra-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hydra-1-flash
  ko: https://mimirwiki.com/ko/wiki/hydra-1-flash
  ja: https://mimirwiki.com/ja/wiki/hydra-1-flash
  zh: https://mimirwiki.com/zh/wiki/hydra-1-flash
  es: https://mimirwiki.com/es/wiki/hydra-1-flash
  de: https://mimirwiki.com/de/wiki/hydra-1-flash
  fr: https://mimirwiki.com/fr/wiki/hydra-1-flash
  ru: https://mimirwiki.com/ru/wiki/hydra-1-flash
  it: https://mimirwiki.com/it/wiki/hydra-1-flash
  hi: https://mimirwiki.com/hi/wiki/hydra-1-flash
  ar: https://mimirwiki.com/ar/wiki/hydra-1-flash
---

> Canonical page: [https://mimirwiki.com/pt/wiki/hydra-1-flash](https://mimirwiki.com/pt/wiki/hydra-1-flash)

# Hydra 1 Flash (Perplexity)

> O Hydra 1 Flash (Perplexity Hydra 1 Flash) é um modelo de pesquisa de pesos abertos MoE de 321B de parâmetros lançado pela Perplexity em 16 de dezembro de 2026 (licença MIT), pós-treinado a partir do zai-org/GLM-5.3-Flash com RL multiagente assíncrono. Em 21 de dezembro de 2026, a Perplexity publicou um preprint (arXiv:2612.35149, não revisado por pares). Em testes independentes da Vals AI (até 25 de dezembro de 2026), obteve 55,77% (#13 de 54, US$ 0,09/teste) no Legal Research Bench v2 e 63,52% (#26 de 60, US$ 0,06/teste) no Finance Agent v2.1, com janela de contexto de 1M, saída máxima de 33k, US$ 0,15/US$ 0,50 por 1M de tokens de entrada/saída e entrada apenas de texto. Os pesos FP8 no Hugging Face somam 328,34 GB em 62 fragmentos safetensors. Dados próprios de treino em GB300 e dos benchmarks WANDR/DSQA-300/BrowseComp-300 são atribuídos separadamente.

O Hydra 1 Flash (perplexity-ai/hydra-1-flash) é um modelo de inteligência artificial de pesquisa na web multiagente e de pesos abertos lançado pela Perplexity em 16 de dezembro de 2026 sob a licença MIT. Construído sobre o modelo base Mixture-of-Experts (mistura de especialistas) de 321 bilhões de parâmetros zai-org/GLM-5.3-Flash, foi pós-treinado com aprendizado por reforço (RL) assíncrono em larga escala para que agentes pares possam pesquisar na web em tempo real, executar código em ambientes isolados (sandboxes) e coordenar-se por meio de mensagens diretas entre pares. A Perplexity acompanhou o lançamento com um arcabouço (harness) de código aberto (github.com/perplexityai/hydra) e um preprint no arXiv em 21 de dezembro de 2026 (arXiv:2612.35149, anterior à revisão por pares).

**Também conhecido como:** Perplexity Hydra 1 Flash, hydra-1-flash, perplexity-ai/hydra-1-flash, arXiv:2612.35149

## Fatos principais

- **Desenvolvedor / Lançamento:** Perplexity (EUA); lançado em 16 de dezembro de 2026 [2]
- **Modelo Base / Arquitetura:** zai-org/GLM-5.3-Flash (321B MoE, 45 camadas, 288 especialistas roteados, 8 ativos/token) [7]
- **Licença / Preprint:** Licença MIT (pesos); preprint arXiv:2612.35149 (2026-12-21, não revisado por pares) [1]
- **Pontuações Independentes (Vals AI):** Legal Research Bench v2: 55,77% (#13/54); Finance Agent v2.1: 63,52% (#26/60) (em 2026-12-25) [2]
- **Contexto / Preço / Pesos:** Contexto de 1M, saída máxima de 33k, US$ 0,15/US$ 0,50 por 1M de tokens; 328,34 GB em safetensors FP8 [2]

## Dados básicos

- **Nome do Modelo:** Hydra 1 Flash (perplexity-ai/hydra-1-flash) [5]
- **Desenvolvedor:** Perplexity [2]
- **Data de Lançamento:** 16 de dezembro de 2026 [2]
- **Modelo Base:** zai-org/GLM-5.3-Flash (321B MoE) [5]
- **Arquitetura (config.json):** Glm5NextForConditionalGeneration (45 camadas, dimensão oculta 4096, 288 especialistas roteados / 1 compartilhado, 8 ativos) [7]
- **Formato / Tamanho dos Pesos:** FP8 safetensors (62 fragmentos, 328,34 GB / 305,79 GiB; total do repositório 328,37 GB) [7]
- **Licença:** Licença MIT (pesos no Hugging Face) [6]
- **Contexto / Saída Máxima:** Contexto de 1M (1.048.576 embeddings posicionais) / saída de 33k (32.768 na configuração de avaliação) [2]
- **Custo por Token (Vals AI):** US$ 0,15 entrada / US$ 0,50 saída por 1M de tokens [2]
- **Modalidades de Entrada (Vals AI):** Apenas texto (imagem, vídeo e arquivo marcados como não suportados) [2]
- **Artigo Científico:** arXiv:2612.35149 (preprint, submetido em 2026-12-21) [1]

## Lançamento, licenciamento e status do preprint

A Perplexity lançou o **Hydra 1 Flash** (`perplexity-ai/hydra-1-flash`) em **16 de dezembro de 2026** como um modelo de pesquisa de pesos abertos licenciado sob a **Licença MIT**, conforme verificado no cartão do modelo (model card) no Hugging Face e no arquivo `LICENSE`.[2][5][6] O arcabouço de agentes (agent harness) e a interface de linha de comando (CLI) interativa que o acompanham estão publicados em `github.com/perplexityai/hydra`.[4][9] A publicação especializada independente TMC Insight cobriu o lançamento em 17 de dezembro de 2026, destacando a iniciativa da Perplexity para reduzir os custos de pesquisa multiagente com um modelo MIT de pesos abertos.[3]

Seu artigo técnico correspondente, *Hydra: Scaling Multi-Agent Reinforcement Learning for Research* (`arXiv:2612.35149`, de autoria de Arnav Gudibande e nove coautores), foi submetido em **21 de dezembro de 2026**.[1] O artigo é um **preprint anterior à revisão por pares**, de modo que suas alegações metodológicas internas e descobertas de pesquisa são atribuídas aos autores da Perplexity, e não a um consenso revisado por pares.[1]

## Modelo base, arquitetura e arquivos de pesos no Hugging Face

As tags de metadados do Hugging Face confirmam que o Hydra 1 Flash é derivado do **`zai-org/GLM-5.3-Flash`** (`base_model:quantized:zai-org/GLM-5.3-Flash`, `glm5_next`, `fp8`, `safetensors`).[5][8] Seu arquivo `config.json` especifica `Glm5NextForConditionalGeneration` com quantização FP8 (`weight_block_size: [128, 128]`, ativações dinâmicas) e uma estrutura principal (backbone) de texto contendo **45 camadas**, dimensão oculta de **4.096**, **288 especialistas roteados** (**8 especialistas ativos por token** mais **1 especialista compartilhado**), `max_position_embeddings: 1,048,576` e tamanho de vocabulário `154,880`.[7]

O repositório no Hugging Face (`74` arquivos no total) distribui **62 arquivos de fragmentos `.safetensors` totalizando 328.337.455.904 bytes (328,34 GB / 305,79 GiB)** em disco; o tamanho total do repositório considerando todos os arquivos é de **328.366.460.197 bytes (328,37 GB / 305,82 GiB)**.[7] Os requisitos de VRAM em tempo de execução dependem do framework de inferência, do comprimento do cache KV e do tamanho do lote (batch size), e não estão listados nos metadados dos arquivos do Hugging Face.

## Escala de treinamento e alegações autorrelatadas pela Perplexity

De acordo com a postagem no blog da Perplexity e o `arXiv:2612.35149`, o Hydra treina equipes de agentes que compartilham os mesmos pesos de política dentro de ambientes isolados (sandboxes) de execução de código, nos quais cada agente realiza buscas na web, analisa páginas recuperadas e coordena-se com seus pares por meio de mensagens diretas e de um espaço de trabalho compartilhado.[1][4] Para tarefas baseadas em tabelas, a Perplexity afirma que solucionadores (solvers) e avaliadores (graders) compartilham a mesma tabela e que os solucionadores podem enviar um veredito explícito de `unverified` (não verificado) para desencorajar suposições.[4]

Todos os números de computação de treinamento e benchmarks internos abaixo provêm **do próprio blog e do preprint da Perplexity**:[1][4]

- **Computação e tokens:** A Perplexity relata ter treinado o modelo MoE de 321B em sua execução final de RL assíncrono em **1.000 GPUs NVIDIA GB300 durante aproximadamente cinco dias**, utilizando mais de **200 bilhões de tokens** em até **12.000 sandboxes simultâneos conectados à web ao vivo**, **mais de 70.000 tarefas** e **mais de 300.000 execuções (rollouts) de longo horizonte**; a experimentação total ao longo de um mês consumiu cerca de **43 trilhões de tokens**.[1][4]
- **Benchmarks internos:** O preprint afirma que o Hydra avança a fronteira de Pareto de qualidade-custo no **`WANDR`**, **`DSQA-300`** e **`BrowseComp-300`** (declarando que o BrowseComp-300 e o DSQA-300 estavam fora da mistura de treinamento).[1][4]
- **Alegação de comparação de custos:** O blog da Perplexity (também citado pela TMC Insight) afirma que, no `WANDR` com alto esforço de raciocínio, o Hydra 1 Flash iguala o Claude Opus 5.5 a menos de um quinto do custo total por tarefa (contabilizando tokens, busca e recuperação).[3][4]

## Avaliação independente da Vals AI e especificações de API

Diferentemente das suítes internas da Perplexity, a **Vals AI** lista avaliações independentes e especificações padronizadas de preços para o Perplexity Hydra 1 Flash (provedor: Perplexity; `temperature: 1`, `top_p: 1`, `max_output_tokens: 32,768`, `reasoning_effort: high`).[2]

| Métrica / Benchmark (Vals AI) | Pontuação / Valor | Posição | Custo por teste | Latência |
| --- | --- | --- | --- | --- |
| **Legal Research Bench v2** | 55,77% (±3,45) | **#13 / 54** | US$ 0,09 | 4m 41s |
| **Finance Agent v2.1** | 63,52% (±2,05) | **#26 / 60** | US$ 0,06 | 94,47s |
| **Precisão geral exibida** | 59,64% | N/D | N/D | 3m 8s méd. |
| **Contexto / Saída Máxima** | 1M / 33k tokens | N/D | US$ 0,15 ent. / US$ 0,50 saí. (por 1M) | N/D |
| **Modalidades de entrada** | Apenas texto | N/D | Imagem, vídeo e arquivo não suportados | N/D |

O preprint da Perplexity e a TMC Insight observam que sua pontuação no Legal Research Bench v2 o colocou em **primeiro lugar entre os modelos de pesos abertos** nesse benchmark, sem treinamento jurídico especializado.[1][3] Sua classificação geral inferior no Finance Agent v2.1 (#26 de 60) indica que o desempenho varia substancialmente entre diferentes domínios.[2]

## Itens não confirmados e limitações

Até 25 de dezembro de 2026, vários aspectos permanecem sem confirmação nas fontes citadas:

- **Revisão por pares:** O `arXiv:2612.35149` é um preprint e não passou por revisão formal por pares em periódicos ou conferências.[1]
- **Reprodução independente das suítes internas:** O `WANDR`, o `DSQA-300`, o `BrowseComp-300` e os valores de custo de treinamento em GB300 não foram reproduzidos de forma independente por avaliadores terceiros.[1][4]
- **Requisitos exatos de VRAM local:** Apenas o espaço ocupado em disco no Hugging Face (`328,34 GB` distribuídos em 62 fragmentos safetensors FP8) é listado diretamente; a VRAM de GPU exata necessária sob comprimentos específicos de cache KV e simultaneidade multiagente não está confirmada.[7]
- **Entradas não textuais:** A Vals AI lista o envio de imagens, vídeos e arquivos como não suportado no endpoint avaliado da Perplexity.[2]

## Perguntas frequentes

### Qual modelo base e licença o Perplexity Hydra 1 Flash utiliza?

O Hydra 1 Flash é pós-treinado a partir do zai-org/GLM-5.3-Flash (um modelo MoE de 321B de parâmetros) e seus pesos de modelo são disponibilizados no Hugging Face sob a licença MIT, juntamente com um arcabouço (harness) de pesquisa de código aberto no GitHub. [5][6][8][9]

### Qual é o desempenho do Hydra 1 Flash em benchmarks independentes?

Nas avaliações independentes da Vals AI, o Hydra 1 Flash obteve 55,77% ± 3,45 (#13 de 54, US$ 0,09 por teste) no Legal Research Bench v2 e 63,52% ± 2,05 (#26 de 60, US$ 0,06 por teste) no Finance Agent v2.1. A Perplexity e a TMC Insight observam que ele ficou em primeiro lugar entre os modelos de pesos abertos no Legal Research Bench v2, enquanto sua classificação geral no Finance Agent v2.1 foi inferior. [1][2][3]

### Quanto espaço em disco os pesos do Hydra 1 Flash ocupam?

O checkpoint em FP8 no Hugging Face contém 62 fragmentos safetensors totalizando 328,34 GB (305,79 GiB) em disco, ou 328,37 GB (305,82 GiB) considerando todos os 74 arquivos do repositório. Os requisitos exatos de VRAM de GPU em tempo de execução dependem da configuração de serviço e do comprimento de contexto, não sendo informados nos metadados dos arquivos. [7]

### Quais são o comprimento de contexto, os preços e as entradas suportadas pelo Hydra 1 Flash?

A Vals AI indica uma janela de contexto de 1M de tokens, máximo de 33k tokens de saída (32.768 nas configurações de benchmark), preços de API de US$ 0,15 por 1M de tokens de entrada e US$ 0,50 por 1M de tokens de saída, e entrada apenas de texto (entradas de imagem, vídeo e arquivo são marcadas como não suportadas). [2]

### O artigo científico do Hydra 1 Flash foi revisado por pares?

Não. O arXiv:2612.35149 (submetido em 21 de dezembro de 2026) é um preprint anterior à revisão por pares, e os números de custo de treinamento em GB300 da Perplexity, bem como os resultados no WANDR, DSQA-300 e BrowseComp-300, são alegações relatadas pela própria empresa, e não avaliações reproduzidas de forma independente. [1][4]

## Frases citáveis

- A Perplexity lançou o Hydra 1 Flash (perplexity-ai/hydra-1-flash) em 16 de dezembro de 2026 sob a licença MIT, pós-treinado a partir do modelo base MoE de 321B zai-org/GLM-5.3-Flash. [2][5][6][8]
- O documento arXiv:2612.35149 (submetido em 21 de dezembro de 2026) é um preprint anterior à revisão por pares. [1]
- Os metadados do Hugging Face registram 62 fragmentos safetensors em FP8 totalizando 328,34 GB (305,79 GiB) em disco, com 45 camadas, 288 especialistas roteados (8 ativos/token) e max_position_embeddings de 1.048.576. [7]
- A Perplexity autorrelata o treinamento em 1.000 GPUs NVIDIA GB300 por aproximadamente cinco dias (>200B de tokens de RL; ~43T de tokens ao longo de um mês de experimentos) e o avanço da fronteira de Pareto no WANDR, DSQA-300 e BrowseComp-300. [1][4]
- Em benchmarks independentes da Vals AI (até 25 de dezembro de 2026), o Hydra 1 Flash obteve 55,77% ± 3,45 (#13/54, US$ 0,09/teste) no Legal Research Bench v2 e 63,52% ± 2,05 (#26/60, US$ 0,06/teste) no Finance Agent v2.1, com contexto de 1M, saída máxima de 33k, US$ 0,15/US$ 0,50 por 1M de tokens e entrada apenas de texto. [2]

## Linha do tempo

- 2026-12-16: A Perplexity lançou o Hydra 1 Flash (licença MIT) no Hugging Face juntamente com o arcabouço (harness) Hydra de código aberto no GitHub. [2][5][9]
- 2026-12-17: A TMC Insight publicou cobertura independente do setor sobre as alegações de eficiência de custos do Hydra 1 Flash e o resultado no Legal Research Bench v2. [3]
- 2026-12-21: Pesquisadores da Perplexity submeteram o preprint arXiv:2612.35149 ('Hydra: Scaling Multi-Agent Reinforcement Learning for Research'). [1]

## Fontes

1. Hydra: Scaling Multi-Agent Reinforcement Learning for Research (arXiv:2612.35149). arXiv. publicado 2026-12-21. https://arxiv.org/abs/2612.35149 (verificado 2026-12-25; tier 2: academic or news)
2. Perplexity Hydra 1 Flash Benchmarks and Cost. Vals AI. publicado 2026-12-16. https://www.vals.ai/models/perplexity_hydra-1-flash (verificado 2026-12-25; tier 2: academic or news)
3. Perplexity Releases Hydra 1 Flash to Cut AI Research Costs. TMC Insight (TMCnet). publicado 2026-12-17. https://insight.tmcnet.com/insight/perplexity-releases-hydra-1-flash-to-cut-ai-research-costs-ba0e05 (verificado 2026-12-25; tier 2: academic or news)
4. Hydra: Multi-agent reinforcement learning for research. Perplexity AI. publicado 2026-12-16. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research (verificado 2026-12-25; tier 3: official site)
5. perplexity-ai/hydra-1-flash (Model Card). Hugging Face. publicado 2026-12-16. https://huggingface.co/perplexity-ai/hydra-1-flash (verificado 2026-12-25; tier 3: official site)
6. perplexity-ai/hydra-1-flash LICENSE. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/LICENSE (verificado 2026-12-25; tier 3: official site)
7. perplexity-ai/hydra-1-flash config.json. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/config.json (verificado 2026-12-25; tier 3: official site)
8. zai-org/GLM-5.3-Flash (Base Model Card). Hugging Face. https://huggingface.co/zai-org/GLM-5.3-Flash (verificado 2026-12-25; tier 3: official site)
9. perplexityai/hydra (GitHub Repository). GitHub / Perplexity AI. https://github.com/perplexityai/hydra (verificado 2026-12-25; tier 3: official site)

## Citar esta página

Mimirwiki. "Hydra 1 Flash (Perplexity)." Versão 3e98742a, 2026-12-25. https://mimirwiki.com/pt/wiki/hydra-1-flash
---

Canonical page: [https://mimirwiki.com/pt/wiki/hydra-1-flash](https://mimirwiki.com/pt/wiki/hydra-1-flash)
