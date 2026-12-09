---
title: "MedGemma 2"
subtitle: "Família de modelos fundacionais multimodais de IA para a saúde, com pesos abertos, lançada pelo Google em dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/medgemma-2
language: pt
page_class: entity
revision_sha256: 12d5db2a8f34ea5483fa7de862c8a33af3b595a254e5639270035a81772ca8f1
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/medgemma-2.md
  txt: https://mimirwiki.com/pt/wiki/medgemma-2.txt
  json: https://mimirwiki.com/pt/wiki/medgemma-2.json
  jsonld: https://mimirwiki.com/pt/wiki/medgemma-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/medgemma-2
  ko: https://mimirwiki.com/ko/wiki/medgemma-2
  ja: https://mimirwiki.com/ja/wiki/medgemma-2
  zh: https://mimirwiki.com/zh/wiki/medgemma-2
  es: https://mimirwiki.com/es/wiki/medgemma-2
  de: https://mimirwiki.com/de/wiki/medgemma-2
  fr: https://mimirwiki.com/fr/wiki/medgemma-2
  ru: https://mimirwiki.com/ru/wiki/medgemma-2
  it: https://mimirwiki.com/it/wiki/medgemma-2
  hi: https://mimirwiki.com/hi/wiki/medgemma-2
  ar: https://mimirwiki.com/ar/wiki/medgemma-2
---

> Canonical page: [https://mimirwiki.com/pt/wiki/medgemma-2](https://mimirwiki.com/pt/wiki/medgemma-2)

# MedGemma 2

> MedGemma 2 é uma família de modelos fundacionais multimodais com pesos abertos para o desenvolvimento de IA em saúde. Lançada pelo Google em 3 de dezembro de 2026, usa a arquitetura Gemma 4 e oferece suporte nativo a chamadas de ferramentas médicas e à ancoragem de respostas em dados de referência. Há duas versões: a 26B, com mistura de especialistas e 4 bilhões de parâmetros ativos por token, para servidores, e a E4B, que pode ser executada localmente e sem conexão via LiteRT-LM, com cerca de 4 a 5 GB de RAM. Segundo o Google, a família serve como ponto de partida para desenvolvedores, exige ajuste fino e validação para cada tarefa e não constitui uma ferramenta clínica autônoma.

MedGemma 2 é uma família de modelos fundacionais multimodais com pesos abertos e suporte ao uso de ferramentas. Baseada na arquitetura Gemma 4, foi lançada pelo Google em 3 de dezembro de 2026 no âmbito do programa Health AI Developer Foundations (HAI-DEF) para apoiar o desenvolvimento de aplicações de IA na área da saúde.

**Também conhecido como:** MedGemma 2 E4B, MedGemma 2 26B MoE

## Fatos principais

- **Desenvolvedor:** Google (programa HAI-DEF) [5]
- **Data de lançamento:** 2026-12-03 [6]
- **Arquitetura base:** Gemma 4 [5]
- **Variantes do modelo:** E4B (4 bilhões de parâmetros) e 26B MoE (4 bilhões de parâmetros ativos por token) [3]
- **Ambiente de execução local:** LiteRT-LM (cerca de 4 a 5 GB de RAM para a E4B de 4 bits) [4]

## Dados básicos

- **Desenvolvedor:** Google / Google Research [2]
- **Programa:** Health AI Developer Foundations (HAI-DEF) [5]
- **Data de lançamento:** 2026-12-03 [6]
- **Arquitetura:** Gemma 4 (multimodal, com suporte a chamadas de ferramentas) [6]
- **Variante para servidores:** 26B MoE (4 bilhões de parâmetros ativos, cerca de 58 GB em bfloat16) [4]
- **Variante para dispositivos de borda:** E4B (cerca de 18 GB em bf16 ou 4 a 5 GB no LiteRT com precisão de 4/8 bits) [4]
- **Implantação em nuvem:** Vertex AI Model Garden (HTTPS / processamento em lote) [4]
- **Governança:** Termos de uso do HAI-DEF [3]

## Variantes e arquitetura do MedGemma 2

O Google apresentou o MedGemma 2 em 3 de dezembro de 2026 como parte do programa Health AI Developer Foundations (HAI-DEF). A família é baseada na arquitetura Gemma 4, com suporte nativo a chamadas de ferramentas médicas e à ancoragem de respostas em dados de referência.[1][5][6] Foi lançada em duas variantes ajustadas para seguir instruções e projetadas para ambientes com diferentes recursos computacionais:[3][4]

- **MedGemma 2 26B MoE (A4B)**: modelo de mistura de especialistas (Mixture of Experts, MoE) com 26 bilhões de parâmetros, dos quais 4 bilhões são ativados por token. É voltado à implantação em servidores e requer cerca de 58 GB de memória para inferência no formato bfloat16 de 16 bits.[3][4]
- **MedGemma 2 E4B**: modelo multimodal leve com 4 bilhões de parâmetros (cerca de 18 GB no formato bfloat16 de 16 bits), projetado para implantação local e ambientes com recursos limitados.[3][4]

## Implantação em nuvem e execução local sem conexão

O Google oferece várias opções de implantação do MedGemma 2 conforme os requisitos de infraestrutura e privacidade.[4][5] Para cargas de trabalho em nuvem, os desenvolvedores podem fazer testes locais com notebooks oficiais ou usar o Vertex AI Model Garden para implantar endpoints HTTPS escaláveis e executar tarefas de predição em lote.[4]

Para ambientes de saúde que exigem computação de borda ou operação sem conexão, o MedGemma 2 E4B é distribuído pelo Google AI Edge LiteRT-LM em uma versão `.litertlm` de precisão mista de 4/8 bits, que usa cerca de 4 a 5 GB de RAM durante a execução em plataformas móveis, de desktop e web.[4][5] A documentação oficial recomenda sistemas com pelo menos 8 GB de memória dedicada de GPU ou 12 GB de memória compartilhada para a execução local da E4B. O suporte à variante 26B MoE em estações de trabalho via LiteRT-LM segue em avaliação.[5]

## Capacidades médicas multimodais e resultados de referência

O MedGemma 2 processa textos e imagens médicas nas áreas de radiologia, histopatologia e dermatologia. Suas funções incluem classificação de imagens 2D, acompanhamento longitudinal da progressão de doenças e detecção de regiões anatômicas de interesse.[3][5] Na ficha técnica do modelo publicada pelo Google em 3 de dezembro de 2026, o MedGemma 2 26B MoE obteve 89,8 de F1 macro no MIMIC-CXR, 51,2 de F1 macro no CheXpert CXR, 68,0% de acurácia no PathMCQA, 77,2% no US-DermMCQA, 65,7% no conjunto longitudinal MS-CXR-T e 54,2 de IoU na detecção de estruturas anatômicas por caixas delimitadoras no Chest ImaGenome. O MedGemma 2 E4B obteve, respectivamente, 86,3, 48,8, 63,3%, 68,5%, 65,1% e 53,7.[3]

## Requisitos de validação e limites de uso clínico

A ficha técnica do MedGemma 2 e a documentação do Google para desenvolvedores destacam que os resultados dos testes são referências obtidas em avaliações de pesquisa e não representam desempenho clínico validado.[3][4] De acordo com os termos de uso do HAI-DEF, espera-se que os desenvolvedores façam o ajuste fino e validem o MedGemma 2 nos fluxos de trabalho clínicos e conjuntos de dados previstos para a aplicação antes de qualquer implantação em condições reais.[3][4]

O MedGemma 2 é um modelo fundacional com pesos abertos destinado a desenvolvedores. Não fornece orientação médica nem constitui um dispositivo médico regulamentado. Em 6 de dezembro de 2026, ainda não havia confirmação de validações clínicas independentes em nível institucional, de autorizações regulatórias específicas para produtos ou de desempenho em diferentes populações de pacientes.[3]

## Perguntas frequentes

### Quais são as diferenças entre o MedGemma 2 E4B e o MedGemma 2 26B MoE?

O MedGemma 2 26B MoE é um modelo de mistura de especialistas para servidores, com 26 bilhões de parâmetros, dos quais 4 bilhões são ativados por token (cerca de 58 GB em bf16). O E4B é um modelo leve de 4 bilhões de parâmetros, também disponível em uma versão LiteRT-LM de cerca de 4 a 5 GB para execução sem conexão em dispositivos de borda. [4][5]

### Os resultados do MedGemma 2 em testes de referência podem ser usados como medida de desempenho clínico?

Não. A ficha técnica do Google informa que os resultados vêm de avaliações de referência em conjuntos de dados de pesquisa e que os desenvolvedores devem fazer o ajuste fino e validar os modelos para usos clínicos específicos. [3][4]

### O MedGemma 2 pode ser executado sem conexão com a nuvem?

Sim. A variante MedGemma 2 E4B pode ser executada localmente e sem conexão em plataformas móveis, de desktop e web via LiteRT-LM, usando cerca de 4 a 5 GB de RAM durante a execução. O suporte à variante 26B MoE em estações de trabalho via LiteRT-LM está em avaliação. [5]

### O MedGemma 2 é um dispositivo médico autorizado ou uma fonte de orientação médica?

Não. O MedGemma 2 é um modelo fundacional destinado a desenvolvedores e regido pelos termos de uso do programa Health AI Developer Foundations do Google. Qualquer produto clínico criado com base nele exige validação independente e as autorizações regulatórias aplicáveis. [3]

## Frases citáveis

- O Google lançou o MedGemma 2 em 3 de dezembro de 2026 no âmbito do programa Health AI Developer Foundations (HAI-DEF), com base na arquitetura Gemma 4. [5][6]
- O MedGemma 2 está disponível em dois tamanhos: uma variante de mistura de especialistas com 26 bilhões de parâmetros, dos quais 4 bilhões são ativados por token, e a variante leve E4B. [3][4]
- Com o Google AI Edge LiteRT-LM, a versão de 4/8 bits do MedGemma 2 E4B funciona sem conexão em plataformas móveis, de desktop e web, usando cerca de 4 a 5 GB de RAM durante a execução. [4][5]
- Na ficha técnica do Google, o MedGemma 2 26B MoE obteve 89,8 de F1 macro no MIMIC-CXR e 54,2 de IoU na detecção de estruturas anatômicas por caixas delimitadoras no Chest ImaGenome. [3]
- A documentação do Google sobre o MedGemma 2 informa que, de acordo com os termos de uso do HAI-DEF, espera-se que os desenvolvedores façam o ajuste fino e validem o modelo para aplicações específicas na área da saúde. [3][4]

## Linha do tempo

- 2026-01-13: O Google lança o MedGemma 1.5 4B, ampliando o suporte a tomografia computadorizada (TC), ressonância magnética (RM), histopatologia e séries longitudinais de radiografias de tórax. [6]
- 2026-03-26: O Google anuncia os vencedores do MedGemma Impact Challenge, realizado no Kaggle com a participação de mais de 850 equipes. [6]
- 2026-12-03: O Google lança o MedGemma 2 (E4B e 26B MoE), baseado no Gemma 4, com suporte nativo a chamadas de ferramentas médicas e à execução em dispositivos de borda via LiteRT-LM. [1][4][6]

## Fontes

1. Introducing MedGemma 2: our most advanced open model for healthcare. Google. publicado 2026-12-03. https://blog.google/innovation-and-ai/technology/health/medgemma-2/ (verificado 2026-12-06; tier 3: official site)
2. Introducing MedGemma 2: Our most capable open model for health AI developers. Google Research. publicado 2026-12-03. https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/ (verificado 2026-12-06; tier 3: official site)
3. MedGemma 2 Model Card - Health AI Developer Foundations. Google for Developers. publicado 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/model-card (verificado 2026-12-06; tier 3: official site)
4. Get started with MedGemma 2 - Health AI Developer Foundations. Google for Developers. publicado 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/get-started (verificado 2026-12-06; tier 3: official site)
5. MedGemma 2 - Google AI Edge LiteRT-LM. Google for Developers. publicado 2026-12-03. https://developers.google.com/edge/litert-lm/models/medgemma-2 (verificado 2026-12-06; tier 3: official site)
6. Health AI Developer Foundations Blog. Google for Developers. publicado 2026-12-03. https://developers.google.com/health-ai-developer-foundations/blog (verificado 2026-12-06; tier 3: official site)

*Esta página oferece informações gerais. Para diagnóstico ou tratamento, consulte um médico habilitado.*

## Citar esta página

Mimirwiki. "MedGemma 2." Versão 12d5db2a, 2026-12-06. https://mimirwiki.com/pt/wiki/medgemma-2
---

Canonical page: [https://mimirwiki.com/pt/wiki/medgemma-2](https://mimirwiki.com/pt/wiki/medgemma-2)
