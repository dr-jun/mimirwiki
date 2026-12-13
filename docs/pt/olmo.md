---
title: "Olmo (Open Language Model, OLMo)"
subtitle: "Família de modelos de linguagem abertos do Allen Institute for AI com divulgação de pesos, dados de treinamento e código"
canonical_url: https://mimirwiki.com/pt/wiki/olmo
language: pt
page_class: entity
revision_sha256: 33b9ce28109f00fbde31551da66848be8f1fd708f0f19941a347b966f14e91d0
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/olmo.md
  txt: https://mimirwiki.com/pt/wiki/olmo.txt
  json: https://mimirwiki.com/pt/wiki/olmo.json
  jsonld: https://mimirwiki.com/pt/wiki/olmo.jsonld
translations:
  en: https://mimirwiki.com/wiki/olmo
  ko: https://mimirwiki.com/ko/wiki/olmo
  ja: https://mimirwiki.com/ja/wiki/olmo
  zh: https://mimirwiki.com/zh/wiki/olmo
  es: https://mimirwiki.com/es/wiki/olmo
  de: https://mimirwiki.com/de/wiki/olmo
  fr: https://mimirwiki.com/fr/wiki/olmo
  ru: https://mimirwiki.com/ru/wiki/olmo
  it: https://mimirwiki.com/it/wiki/olmo
  hi: https://mimirwiki.com/hi/wiki/olmo
  ar: https://mimirwiki.com/ar/wiki/olmo
---

> Canonical page: [https://mimirwiki.com/pt/wiki/olmo](https://mimirwiki.com/pt/wiki/olmo)

# Olmo (Open Language Model, OLMo)

> Apresentada originalmente em um artigo científico de fevereiro de 2024, a família Olmo é desenvolvida pela Ai2 com pesos abertos, dados de treinamento Dolma e código de treinamento. Em 10 de dezembro de 2026, na NeurIPS, a Ai2 e o Google Cloud divulgaram uma prévia da próxima geração do Olmo, um modelo de mistura de especialistas com 72,6 bilhões de parâmetros totais e 4,1 bilhões de parâmetros ativos, pré-treinado com 14 trilhões de tokens em 17,8 dias usando 3.072 chips Google Cloud TPU v4, com pós-treinamento em andamento e lançamento previsto para o início de 2027.

Olmo (Open Language Model, originalmente grafado como OLMo) é uma família de modelos de linguagem abertos desenvolvida pelo Allen Institute for AI (Ai2) que disponibiliza os pesos dos modelos juntamente com dados de treinamento, código de treinamento e protocolos de avaliação para apoiar a pesquisa científica reproduzível em modelos de linguagem.

**Também conhecido como:** Olmo, OLMo, Open Language Model

## Fatos principais

- **Desenvolvedor:** Allen Institute for AI (Ai2) [1]
- **Primeiro artigo:** 1 de fevereiro de 2024 (arXiv:2402.00838) [4]
- **Nova arquitetura:** MoE de 72,6B totais / 4,1B ativos (em 2026-12-10) [1]
- **Pré-treino em TPU:** 14T de tokens em 17,8 dias (3.072 TPU v4) [1]
- **Lançamento previsto:** Início de 2027 (pós-treino em curso) (em 2026-12-13) [1]

## Dados básicos

- **Desenvolvedor:** Allen Institute for AI (Ai2) [1]
- **Lançamento inicial:** Fevereiro de 2024 (artigo OLMo) [4]
- **Artefatos abertos:** Pesos, dados Dolma, código de treino [1]
- **Parâmetros (próximo):** 72,6B totais / 4,1B ativos por token [1]
- **Hardware de treino:** 3.072 chips Google Cloud TPU v4 [1]
- **Estágio atual:** Pós-treinamento (meta início de 2027) (em 2026-12-13) [1]

## Missão de ciência aberta e linhagem do modelo

O Allen Institute for AI (Ai2) apresentou o OLMo (Open Language Model) em um artigo de 1 de fevereiro de 2024 (`arXiv:2402.00838`) para fazer frente ao fechamento crescente dos modelos de linguagem comerciais, publicando os pesos em conjunto com os dados de treinamento (Dolma), o código de treinamento e os conjuntos de avaliação.[1][3][4] Cada lançamento do Olmo desde fevereiro de 2024 incluiu esses artefatos para que pesquisadores externos possam auditar os dados, reproduzir os treinamentos e estudar diretamente o comportamento do modelo.[1][3]

Antes de treinar uma nova geração em TPUs, o Google Cloud demonstrou em setembro de 2026 que conseguia reproduzir o pré-treinamento e o treinamento intermediário do Olmo 3 7B em Cloud TPUs utilizando MaxText, igualando os resultados originais da Ai2 em PyTorch e validando a portabilidade da receita do Olmo.[1][7]

## Arquitetura MoE de próxima geração de dezembro de 2026

Em 10 de dezembro de 2026, na NeurIPS em Atlanta, a Ai2 e o Google Cloud compartilharam detalhes preliminares da próxima versão do Olmo.[1][2][6] O modelo adota uma arquitetura de mistura de especialistas (MoE) com 72,6 bilhões de parâmetros totais e 4,1 bilhões de parâmetros ativos por token: cada camada MoE direciona cada token para 8 de 256 especialistas roteados, além de um especialista compartilhado que processa todos os tokens.[1]

Com base no Olmo Hybrid, a arquitetura combina dois mecanismos de atenção em uma proporção de atenção híbrida de 7:1, na qual cada oitava camada aplica atenção completa sobre os tokens anteriores.[1] Em avaliações preliminares da Ai2, o modelo pré-treinado alcançou desempenho equivalente ou superior ao do Olmo 3 32B usando cerca de 70% menos computação de treinamento.[1]

## Execução de pré-treinamento em Google Cloud TPU v4

A Ai2 projetou a arquitetura do modelo, os dados de treinamento Dolma, a receita e as avaliações, enquanto o Google Cloud forneceu o hardware TPU v4 e colaborou no codesign orientado ao hardware entre JAX, MaxText, Cloud Pathways (controlador único em 768 hosts), kernels personalizados Pallas e Google Kubernetes Engine (GKE).[1][5]

Utilizando uma única fatia de 3.072 chips Google Cloud TPU v4, a equipe pré-treinou o modelo em 14 trilhões de tokens durante 17,8 dias (422 horas de relógio).[1] Dessas 422 horas, 406,5 horas (96,3%) foram dedicadas às etapas de treinamento, 7,0 horas (1,7%) ao salvamento de checkpoints e avaliação, e 8,4 horas (2,0%) à recuperação de reinicializações não planejadas, com utilização máxima de FLOPs do modelo (MFU) próxima de 30%.[1]

## Cronograma de lançamento e detalhes não confirmados

A Ai2 concluiu o pré-treinamento em novembro de 2026 e informou em 10 de dezembro de 2026 que o pós-treinamento seguia em andamento, com previsão de lançamento para o início de 2027.[1][6]

Em 13 de dezembro de 2026, o nome definitivo do modelo de próxima geração, a data exata de lançamento e o desempenho completo em benchmarks após o pós-treinamento ainda não haviam sido confirmados, e a redução aproximada de 70% na computação de treinamento reflete uma comparação interna preliminar da Ai2 em relação ao Olmo 3 32B.[1][6]

## Perguntas frequentes

### O que diferencia o Olmo de modelos que liberam apenas pesos abertos?

Desde seu lançamento inicial em fevereiro de 2024, a família Olmo da Ai2 disponibiliza não apenas os pesos do modelo, mas também os dados de treinamento (Dolma), o código de treinamento e os protocolos de avaliação para que pesquisadores possam reproduzir e auditar todo o processo. [1][3][4]

### Quais são as contagens de parâmetros do Olmo de próxima geração anunciado em dezembro de 2026?

Trata-se de um modelo de mistura de especialistas com 72,6 bilhões de parâmetros totais e 4,1 bilhões de parâmetros ativos por token, direcionando cada token para 8 de 256 especialistas roteados mais um especialista compartilhado. [1]

### Como o Olmo de próxima geração foi pré-treinado?

A Ai2 e o Google Cloud o pré-treinaram em 14 trilhões de tokens durante 17,8 dias (422 horas) utilizando uma única fatia de 3.072 chips Google Cloud TPU v4 executando JAX, MaxText, Cloud Pathways, Pallas e GKE. [1][5]

### O modelo Olmo de próxima geração já foi lançado?

Não. Em 13 de dezembro de 2026, o pós-treinamento ainda está em andamento; o início de 2027 é a janela de lançamento prevista pela Ai2, e o nome final do modelo bem como as pontuações completas de avaliação ainda não foram confirmados. [1][6]

## Frases citáveis

- A Ai2 apresentou o OLMo pela primeira vez em um artigo de 1 de fevereiro de 2024 (arXiv:2402.00838) e disponibilizou pesos, dados de treinamento Dolma e código de treinamento em toda a família Olmo. [1][3][4]
- Em 10 de dezembro de 2026, a Ai2 revelou resultados preliminares de pré-treinamento do seu modelo de mistura de especialistas Olmo de próxima geração, com 72,6 bilhões de parâmetros totais e 4,1 bilhões de parâmetros ativos por token. [1][2][6]
- O Olmo de próxima geração foi pré-treinado em 14 trilhões de tokens durante 17,8 dias utilizando 3.072 chips Google Cloud TPU v4 com JAX, MaxText e Cloud Pathways. [1][5]
- Em avaliações preliminares, a Ai2 relatou desempenho equivalente ou superior ao do Olmo 3 32B com cerca de 70% menos computação de treinamento, enquanto o pós-treinamento continua rumo à meta do início de 2027. [1][6]

## Linha do tempo

- 2024-02-01: A Ai2 publica o artigo original do OLMo (arXiv:2402.00838), inaugurando sua família de modelos de linguagem abertos com pesos, dados e código. [4]
- 2026-09-24: O Google Cloud publica um estudo de caso reproduzindo o pré-treinamento e o treinamento intermediário do Olmo 3 7B em TPUs com MaxText. [7]
- 2026-12-10: A Ai2 e o Google Cloud apresentam na NeurIPS os primeiros resultados do Olmo MoE de próxima geração (72,6B/4,1B) pré-treinado em 14 trilhões de tokens em 3.072 chips TPU v4. [1][2][6]

## Fontes

1. Training the next Olmo with Google Cloud TPUs. Allen Institute for AI (Ai2). publicado 2026-12-10. https://allenai.org/blog/google-cloud-neurips (verificado 2026-12-13; tier 2: academic or news)
2. Google at NeurIPS 2026 Atlanta. Google Research. https://research.google/conferences-and-events/google-at-neurips-2026-atlanta/ (verificado 2026-12-13; tier 3: official site)
3. Olmo Open Language Models. Allen Institute for AI (Ai2). https://allenai.org/olmo (verificado 2026-12-13; tier 2: academic or news)
4. OLMo: Accelerating the Science of Language Models (arXiv:2402.00838). arXiv (Allen Institute for AI et al.). publicado 2024-02-01. https://arxiv.org/abs/2402.00838 (verificado 2026-12-13; tier 2: academic or news)
5. TPU v4 Architecture Documentation. Google Cloud Documentation. publicado 2026-12-03. https://docs.cloud.google.com/tpu/docs/v4 (verificado 2026-12-13; tier 3: official site)
6. Ai2 discloses next-generation Olmo training on Google Cloud TPUs. Data Phoenix. publicado 2026-12-10. https://dataphoenix.info/news/ai2-olmo-google-cloud-tpu-training-disclosure (verificado 2026-12-13; tier 2: academic or news)
7. Reproducing Olmo 3 7B pre-training in MaxText: Case study of large-scale training on TPUs. Google Developers Blog. publicado 2026-09-24. https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/ (verificado 2026-12-13; tier 3: official site)

## Citar esta página

Mimirwiki. "Olmo (Open Language Model, OLMo)." Versão 33b9ce28, 2026-12-13. https://mimirwiki.com/pt/wiki/olmo
---

Canonical page: [https://mimirwiki.com/pt/wiki/olmo](https://mimirwiki.com/pt/wiki/olmo)
