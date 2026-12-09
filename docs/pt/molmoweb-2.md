---
title: "MolmoWeb 2"
subtitle: "Família de agentes visuais para a web com método de treinamento aberto, treinada pela Ai2 com aprendizado por reforço"
canonical_url: https://mimirwiki.com/pt/wiki/molmoweb-2
language: pt
page_class: entity
revision_sha256: cf9a3bb07d11fa0b6ce598e03ccfc0e00db8ee59ebe4e29767c289f16daca98b
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/molmoweb-2.md
  txt: https://mimirwiki.com/pt/wiki/molmoweb-2.txt
  json: https://mimirwiki.com/pt/wiki/molmoweb-2.json
  jsonld: https://mimirwiki.com/pt/wiki/molmoweb-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmoweb-2
  ko: https://mimirwiki.com/ko/wiki/molmoweb-2
  ja: https://mimirwiki.com/ja/wiki/molmoweb-2
  zh: https://mimirwiki.com/zh/wiki/molmoweb-2
  es: https://mimirwiki.com/es/wiki/molmoweb-2
  de: https://mimirwiki.com/de/wiki/molmoweb-2
  fr: https://mimirwiki.com/fr/wiki/molmoweb-2
  ru: https://mimirwiki.com/ru/wiki/molmoweb-2
  it: https://mimirwiki.com/it/wiki/molmoweb-2
  hi: https://mimirwiki.com/hi/wiki/molmoweb-2
  ar: https://mimirwiki.com/ar/wiki/molmoweb-2
---

> Canonical page: [https://mimirwiki.com/pt/wiki/molmoweb-2](https://mimirwiki.com/pt/wiki/molmoweb-2)

# MolmoWeb 2

> MolmoWeb 2 é uma família aberta de agentes visuais para a web com 4, 9 e 27 bilhões de parâmetros, lançada pelo Allen Institute for AI (Ai2) em 2 de dezembro de 2026 sob a licença Apache-2.0. Baseada nos modelos multimodais Qwen3.5 e Qwen3.6, foi treinada com ajuste fino supervisionado em duas etapas e aprendizado por reforço em sites reais. A Ai2 publicou os pesos, os conjuntos de dados, o código de treinamento e as ferramentas de avaliação.

MolmoWeb 2 é uma família de agentes visuais para a web com método de treinamento aberto, lançada pelo Allen Institute for AI (Ai2) em 2 de dezembro de 2026 em versões com 4, 9 e 27 bilhões de parâmetros. Ao receber uma tarefa em linguagem natural, o agente observa capturas de tela do navegador e emite chamadas estruturadas de ferramenta para executar ações como clicar, digitar, rolar a página e navegar.

**Também conhecido como:** MolmoWeb2, 몰모웹 2

## Fatos principais

- **Desenvolvedor:** Allen Institute for AI (Ai2) [1]
- **Data de lançamento:** 2026-12-02 [1]
- **Tamanhos dos modelos:** 4, 9 e 27 bilhões de parâmetros [2]
- **Licença:** Apache-2.0 (em 2026-12-07) [3]

## Dados básicos

- **Desenvolvedor:** Allen Institute for AI (Ai2), com coautores da UW e da CMU [2]
- **Data de lançamento:** 2026-12-02 [1]
- **Predecessor:** MolmoWeb (lançado em 2026-03-24) [6]
- **Tamanhos dos modelos:** 4 bilhões (Qwen3.5-4B), 9 bilhões (Qwen3.5-9B) e 27 bilhões (Qwen3.6-27B) de parâmetros [5]
- **Entradas:** Texto da tarefa, últimos 30 passos em formato de texto e captura de tela atual [5]
- **Formato de saída:** Um raciocínio seguido de uma chamada à ferramenta computer_use (coordenadas de 0 a 1000) [5]
- **Licença:** Apache-2.0 (em 2026-12-07) [3]
- **Repositório:** github.com/allenai/molmoweb [5]

## Visão geral e histórico de versões do MolmoWeb 2

O Allen Institute for AI (Ai2) anunciou o MolmoWeb 2 em 2 de dezembro de 2026 como sucessor do MolmoWeb, agente visual aberto para a web apresentado em 24 de março de 2026, cujo código completo foi publicado em 10 de abril de 2026.[1][6] A primeira versão do MolmoWeb se concentrou em aprender a automatizar o navegador a partir de demonstrações. O MolmoWeb 2 acrescenta aprendizado por reforço (RL) em sites reais e amplia o treinamento de segurança, mantendo aberto todo o método de treinamento.[1][2]

Sob a licença Apache-2.0, a Ai2 publicou os pesos dos três tamanhos de modelo (4, 9 e 27 bilhões de parâmetros) e os checkpoints intermediários das etapas 1 e 2 no Hugging Face. Também publicou, no repositório `allenai/molmoweb` do GitHub, os conjuntos de dados de treinamento, os fluxos de geração de dados, os scripts de treinamento e a infraestrutura de avaliação.[1][3][4][5] O código do MolmoWeb 1 permanece congelado na tag `v1.0` e na ramificação `molmoweb1`.[5]

## Arquitetura, dados e aprendizado por reforço do MolmoWeb 2

Os modelos MolmoWeb 2 usam modelos-base multimodais da família Qwen: o MolmoWeb2-4B usa o Qwen3.5-4B, o MolmoWeb2-9B usa o Qwen3.5-9B e o MolmoWeb2-27B usa o Qwen3.6-27B.[5] A cada passo da execução, o agente recebe a tarefa em linguagem natural, os 30 passos anteriores em formato de texto e a captura de tela atual do navegador. Em seguida, emite um raciocínio e uma chamada à ferramenta `computer_use`, com coordenadas de clique normalizadas em uma escala de 0 a 1000.[5]

O treinamento ocorre em três etapas: duas de ajuste fino supervisionado (SFT), denominadas etapa 1 e etapa 2, e uma de aprendizado por reforço assíncrono em sites reais.[2][5] Os conjuntos de dados de SFT publicados são o MolmoWebMix2 (62 mil sequências de ações na web que abrangem sites de nicho, tarefas em vários sites e recusas por motivos de segurança), o MolmoWebMix2-Grounding (71 mil exemplos de indicação de pontos e localização de elementos da página) e o MolmoWebMix2-VQA (71 mil exemplos de perguntas e respostas sobre capturas de tela).[5] No relatório técnico, os autores afirmam que o ciclo assíncrono de RL, combinado com uma recompensa calculada em uma única chamada a um modelo de linguagem de grande porte (LLM) que atua como avaliador, é cerca de três vezes mais rápido por passo e responde pelos maiores ganhos nos testes de referência.[2]

## Resultados e condições dos testes de referência do MolmoWeb 2

As avaliações divulgadas pela Ai2 usam o ambiente Browser Use com uma área de visualização de 1280 × 720, até 100 passos por tarefa, temperatura de amostragem de 0,7 e `top_p` de 0,8. Cada teste é executado uma vez e avaliado três vezes para calcular a média divulgada.[5] No caso do MolmoWeb2-27B (RL), os resultados no Online-Mind2Web e no Odysseys foram avaliados pelos autores dos respectivos testes para as classificações oficiais.[5]

| Modelo (RL) | WebVoyager | Online-Mind2Web | DeepShop | WebTailBench2 (processo / resultado) | Odysseys (média / conclusão perfeita) |
| --- | --- | --- | --- | --- | --- |
| MolmoWeb2-4B | 89,1% | 60,3% | 62,4% | 55,3% / 34,2% | 55,3% / 30,5% |
| MolmoWeb2-9B | 88,5% | 66,8% | 65,8% | 52,7% / 34,5% | 63,2% / 38,5% |
| MolmoWeb2-27B | 94,2% | 75,3% | 68,4% | 67,2% / 41,6% | 73,3% / 46,0% |

No modelo de 27 bilhões de parâmetros, o RL elevou a taxa de sucesso no Online-Mind2Web de 64,8% (etapa 2 do SFT) para 75,3% e a taxa de conclusão perfeita de tarefas no Odysseys de 37,8% para 46,0%.[2][5] Segundo a Ai2, o MolmoWeb2-27B supera agentes anteriores com métodos de treinamento abertos nesses testes e é competitivo com o GLM-5.3-Flash, o Gemini 2.5 Computer Use, o GPT-5.4 e o resultado de 44,5% divulgado para o Claude Opus 4.6 no Odysseys. A documentação de lançamento não inclui reprodução independente por terceiros em outros sites reais.[1][2]

## Treinamento de segurança e requisitos de software do MolmoWeb 2

O MolmoWeb 2 inclui exemplos de recusa durante o SFT para que o agente rejeite solicitações prejudiciais, como facilitar fraudes ou disseminar desinformação.[1][2] Segundo o relatório técnico, a inclusão de dados de recusa elevou a taxa de recusa do MolmoWeb2-27B no WebTailBench-Refusals de 61,9% para 95,5% e sua pontuação de segurança no SafeArena de 38,3 para 55,8.[2]

A execução local do código do repositório `allenai/molmoweb` exige Python 3.10 a 3.12 (`>=3.10,<3.13`), `uv` e Chromium via Playwright para controlar o navegador.[5] A Ai2 informa que usa o vLLM para disponibilizar o modelo para inferência em uma máquina com GPU. A documentação do repositório registra testes com o vLLM 0.19.1 e o `transformers` 5.18.0.[5]

## Perguntas frequentes

### O que é o MolmoWeb 2?

MolmoWeb 2 é uma família de agentes visuais para a web com método de treinamento aberto, lançada pelo Allen Institute for AI (Ai2) em 2 de dezembro de 2026 em versões com 4, 9 e 27 bilhões de parâmetros. A família automatiza tarefas de navegação em várias etapas interpretando capturas de tela e emitindo chamadas estruturadas de ferramenta para operar o navegador. [1][3]

### Como o MolmoWeb 2 interage com páginas da web?

A cada passo, o MolmoWeb 2 recebe o objetivo em linguagem natural, os 30 passos anteriores em formato de texto e a captura de tela atual do navegador. Em seguida, emite um raciocínio e uma chamada à ferramenta computer_use, com coordenadas de tela normalizadas de 0 a 1000, para ações como clicar, digitar, rolar a página ou acessar URLs. [3][5]

### Qual foi o papel do aprendizado por reforço no MolmoWeb 2?

Segundo o relatório técnico da Ai2, o aprendizado por reforço assíncrono em sites reais, com uma recompensa calculada em uma única chamada a um LLM avaliador, tornou o treinamento cerca de três vezes mais rápido por passo. No MolmoWeb2-27B, a taxa de sucesso no Online-Mind2Web subiu de 64,8% para 75,3%, e a taxa de conclusão perfeita no Odysseys passou de 37,8% para 46,0%. [2]

### Os pesos e os conjuntos de dados de treinamento do MolmoWeb 2 são abertos?

Sim. A Ai2 publicou no Hugging Face e no GitHub, sob a licença Apache-2.0, os pesos dos modelos de 4, 9 e 27 bilhões de parâmetros, os checkpoints intermediários de SFT, os conjuntos de dados de treinamento (MolmoWebMix2, Grounding e VQA), o código de treinamento e a infraestrutura de avaliação. [1][3][4][5]

## Frases citáveis

- A Ai2 lançou o MolmoWeb 2 em 2 de dezembro de 2026 em versões com 4, 9 e 27 bilhões de parâmetros, sob a licença Apache-2.0. [1][3]
- O MolmoWeb2-4B, o MolmoWeb2-9B e o MolmoWeb2-27B se baseiam, respectivamente, no Qwen3.5-4B, no Qwen3.5-9B e no Qwen3.6-27B. [5]
- Segundo a Ai2, o MolmoWeb2-27B (RL) alcança 94,2% no WebVoyager, 75,3% no Online-Mind2Web, 68,4% no DeepShop e 46,0% de conclusão perfeita de tarefas no Odysseys. [2][5]
- O aprendizado por reforço assíncrono em sites reais elevou a taxa de sucesso do MolmoWeb2-27B no Online-Mind2Web de 64,8% para 75,3% e a taxa de conclusão perfeita no Odysseys de 37,8% para 46,0%. [2]
- A inclusão de dados de recusa durante o SFT elevou a taxa de recusa do MolmoWeb2-27B no WebTailBench-Refusals de 61,9% para 95,5% e sua pontuação no SafeArena de 38,3 para 55,8. [2]

## Linha do tempo

- 2026-03-24: A Ai2 lança a primeira geração do MolmoWeb, um agente visual aberto para a web. [6]
- 2026-04-10: A Ai2 publica o código completo do MolmoWeb 1, a ferramenta de anotação e a infraestrutura de avaliação. [6]
- 2026-12-02: A Ai2 anuncia o MolmoWeb 2 em versões com 4, 9 e 27 bilhões de parâmetros, juntamente com o relatório técnico, os conjuntos de dados e o código. [1][2][4]
- 2026-12-05: A Ai2 atualiza a ficha do modelo MolmoWeb2-4B no Hugging Face com todos os detalhes de treinamento e avaliação. [3]

## Fontes

1. Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning. Allen Institute for AI (Ai2). publicado 2026-12-02. https://allenai.org/blog/molmoweb2 (verificado 2026-12-07; tier 3: official site)
2. MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning. Allen Institute for AI (Ai2), University of Washington, Carnegie Mellon University. publicado 2026-12. https://allenai.org/papers/molmoweb2 (verificado 2026-12-07; tier 2: academic or news)
3. allenai/molmoweb2_4B model card. Allen Institute for AI (via Hugging Face). publicado 2026-12-05. https://huggingface.co/allenai/molmoweb2_4B (verificado 2026-12-07; tier 3: official site)
4. MolmoWeb2 Hugging Face model collection. Allen Institute for AI (via Hugging Face). publicado 2026-12-02. https://huggingface.co/collections/allenai/molmoweb2 (verificado 2026-12-07; tier 3: official site)
5. allenai/molmoweb GitHub repository. Allen Institute for AI (via GitHub). https://github.com/allenai/molmoweb (verificado 2026-12-07; tier 3: official site)
6. MolmoWeb: An open agent for automating web tasks. Allen Institute for AI (Ai2). publicado 2026-03-24. https://allenai.org/blog/MolmoWeb (verificado 2026-12-07; tier 3: official site)

## Citar esta página

Mimirwiki. "MolmoWeb 2." Versão cf9a3bb0, 2026-12-07. https://mimirwiki.com/pt/wiki/molmoweb-2
---

Canonical page: [https://mimirwiki.com/pt/wiki/molmoweb-2](https://mimirwiki.com/pt/wiki/molmoweb-2)
