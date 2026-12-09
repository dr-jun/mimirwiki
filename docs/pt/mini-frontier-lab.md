---
title: "Mini-Frontier-Lab"
subtitle: "Benchmark de pesquisa que avalia agentes de IA em pesquisa e treinamento autônomos de modelos de linguagem"
canonical_url: https://mimirwiki.com/pt/wiki/mini-frontier-lab
language: pt
page_class: entity
revision_sha256: 372b0b4e0619b7db4449daf177353f00a1bd286d6611c930201f68fb463c2ee3
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/mini-frontier-lab.md
  txt: https://mimirwiki.com/pt/wiki/mini-frontier-lab.txt
  json: https://mimirwiki.com/pt/wiki/mini-frontier-lab.json
  jsonld: https://mimirwiki.com/pt/wiki/mini-frontier-lab.jsonld
translations:
  en: https://mimirwiki.com/wiki/mini-frontier-lab
  ko: https://mimirwiki.com/ko/wiki/mini-frontier-lab
  ja: https://mimirwiki.com/ja/wiki/mini-frontier-lab
  zh: https://mimirwiki.com/zh/wiki/mini-frontier-lab
  es: https://mimirwiki.com/es/wiki/mini-frontier-lab
  de: https://mimirwiki.com/de/wiki/mini-frontier-lab
  fr: https://mimirwiki.com/fr/wiki/mini-frontier-lab
  ru: https://mimirwiki.com/ru/wiki/mini-frontier-lab
  it: https://mimirwiki.com/it/wiki/mini-frontier-lab
  hi: https://mimirwiki.com/hi/wiki/mini-frontier-lab
  ar: https://mimirwiki.com/ar/wiki/mini-frontier-lab
---

> Canonical page: [https://mimirwiki.com/pt/wiki/mini-frontier-lab](https://mimirwiki.com/pt/wiki/mini-frontier-lab)

# Mini-Frontier-Lab

> O Mini-Frontier-Lab (MFL) é um benchmark lançado em dezembro de 2026 pela Meta e por colaboradores de universidades. Avalia agentes de IA em 29 tarefas abertas de pesquisa com LLMs em um nó com 8 GPUs e em avaliações encadeadas, entre elas um ciclo completo de cinco tarefas que parte de pesos aleatórios e resulta em um modelo de conversação. Entre os oito modelos de fronteira testados, a maior taxa pass@1 de alcance do limiar Frontier, definido pelo desempenho de especialistas humanos, foi de 3,4%.

Mini-Frontier-Lab (MFL) é um benchmark de pesquisa de código aberto lançado em dezembro de 2026 por pesquisadores da Meta FAIR, da Meta TBD, de Stanford, da UC Berkeley, de Princeton e da Universidade de Washington para avaliar se agentes de IA conseguem automatizar a pesquisa e o treinamento de grandes modelos de linguagem (LLMs). Inclui 29 tarefas de longa duração executadas em um nó com 8 GPUs, além de avaliações com várias tarefas encadeadas.

**Também conhecido como:** MFL

## Fatos principais

- **Tarefas individuais:** 29 tarefas abertas de pesquisa com LLMs [1]
- **Sequência de ciclo completo:** 5 tarefas encadeadas (54 horas de execução do agente, 8 GPUs H200) [1]
- **Maior taxa pass@1:** 3,4% (Fable 5.2, 2 de 58 tentativas) (em 2026-12-07) [1]
- **Licença do software:** Licença MIT [3]

## Dados básicos

- **Nome completo:** Mini-Frontier-Lab (MFL) [1]
- **Data de lançamento:** Dezembro de 2026 [1]
- **Afiliações dos autores:** Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, UW [1]
- **Número de tarefas:** 29 tarefas individuais, além de conjuntos de tarefas encadeadas [1]
- **Ambiente computacional:** Um nó com 8 GPUs (H100 ou H200), 3 a 14 h, sem acesso à rede [1]
- **Versão do pacote:** 0.2.0 (Python >=3.12, Harbor) (em 2026-12-07) [6]
- **Licença:** Licença MIT [3]
- **Repositório:** github.com/facebookresearch/Mini-Frontier-Lab [2]

## Objetivo do Mini-Frontier-Lab e escopo do autoaperfeiçoamento recursivo

O Mini-Frontier-Lab (MFL) foi apresentado em um relatório técnico de dezembro de 2026, liderado por Jiacheng Zhu com colaboradores da Meta FAIR, da Meta TBD, da Universidade Stanford, da UC Berkeley, da Universidade de Princeton e da Universidade de Washington.[1] O benchmark mede capacidades de autoaperfeiçoamento recursivo (RSI, do inglês *recursive self-improvement*) ao testar se agentes autônomos de IA conseguem executar fluxos de trabalho realistas de pesquisa em modelos de linguagem de fronteira, indo além de experimentos simplificados de pequena escala.[1]

O código do benchmark e a infraestrutura de avaliação são distribuídos no GitHub sob a Licença MIT como o pacote `mini-frontier-lab`, na versão 0.2.0. O pacote requer Python 3.12 ou posterior e se integra ao Harbor para executar e pontuar as tentativas.[2][3][6]

## As 29 tarefas individuais do Mini-Frontier-Lab e o limiar Frontier

O Mini-Frontier-Lab inclui 29 tarefas abertas de longa duração, organizadas no diretório público `tasks`. Elas abrangem cinco regimes de treinamento de LLMs (pré-treinamento, treinamento intermediário, ajuste fino supervisionado, aprendizado por reforço e alinhamento) e quatro categorias de trabalho (modelo, dados, sistema e inferência).[1][4] Cada tarefa é executada sem acesso à rede em um único nó com 8 GPUs (H100 ou H200) por 3 a 14 horas. Os agentes precisam escrever código, gerar ou processar dados, iniciar e monitorar execuções de treinamento e avaliar checkpoints.[1]

Cada tarefa individual tem um limiar de desempenho de especialistas humanos, chamado Frontier. Um procedimento de referência reproduzível confirma que o limiar é atingível.[1] Os agentes são avaliados pela taxa Frontier (pass@1, a fração de tentativas individuais que atingem o limiar) e pela pontuação Frontier média, que mede o progresso do desempenho de referência até o limiar.[1]

## Avaliações em ambientes encadeados no Mini-Frontier-Lab

Para reproduzir um ciclo completo de pesquisa e desenvolvimento, o Mini-Frontier-Lab introduz avaliações em ambientes encadeados, publicadas no diretório `chains`. Nessas avaliações, o resultado produzido por um agente em uma tarefa serve de entrada para a seguinte.[1][5] Na sequência de ciclo completo, um agente executa cinco das 29 tarefas em ordem (pré-treinamento, treinamento intermediário, ajuste fino supervisionado, ou SFT, aprendizado por reforço, ou RL, e aprendizado por reforço com feedback humano, ou RLHF). São 54 horas de execução do agente em um nó com 8 GPUs H200 para treinar um modelo de linguagem a partir de pesos aleatórios.[1]

Os checkpoints do ciclo completo são avaliados pelo índice mini-AA em seis medidas de capacidade reservadas para avaliação: GSM8K, IFEval (modo estrito), HumanEval pass@1, taxa de vitórias em conversação contra o SmolLM2-360M-Instruct, tarefas de terminal do TB-Lite e bits por byte em textos reservados para avaliação.[1] Uma metatarefa separada liga uma sessão de construção de 5 horas em 8 GPUs H100 a quatro domínios de pós-treinamento executados em paralelo (serviços bancários, automação, terminal e engenharia de software, ou SWE).[1]

## Resultados iniciais e limitações da avaliação do Mini-Frontier-Lab

No relatório técnico de dezembro de 2026, os autores avaliaram oito modelos de fronteira no Mini-Frontier-Lab: Fable 5.2, gpt-6-2-astra, Opus 5.5, GPT-6.1 Sol, gpt-6-astra, Gemini 4 Carbon, Gemini 3.8 Flash e Grok 4.7.[1] Poucas tentativas atingiram o limiar Frontier, definido pelo desempenho de especialistas humanos. O Fable 5.2 obteve a maior taxa Frontier (pass@1), com 3,4% (2 de 58 tentativas). O gpt-6-2-astra, o Opus 5.5 e o GPT-6.1 Sol atingiram 1,7% cada, e os quatro modelos restantes registraram 0,0%.[1]

Mesmo os agentes com melhor desempenho percorreram, em média, menos da metade da distância entre o desempenho de referência das tarefas e o limiar Frontier, e tenderam a fazer sucessivas iterações dentro da abordagem inicial.[1] Os autores observaram que diferenças entre as classes de hardware das máquinas anfitriãs podem gerar variação nas pontuações e concluíram que ainda há uma distância considerável entre as capacidades dos agentes de IA atuais e o autoaperfeiçoamento recursivo pleno.[1]

## Perguntas frequentes

### Qual é a diferença entre as tarefas individuais do Mini-Frontier-Lab e a avaliação de ciclo completo?

Cada tarefa individual avalia um agente em um problema isolado de pesquisa, com 3 a 14 horas de execução em 8 GPUs, tomando como referência o limiar Frontier de desempenho de especialistas humanos. A avaliação de ciclo completo encadeia cinco tarefas em sequência (pré-treinamento, treinamento intermediário, SFT, RL e RLHF) ao longo de 54 horas de execução do agente. O checkpoint de cada etapa alimenta a seguinte, treinando um modelo de linguagem a partir de pesos aleatórios. [1]

### Qual foi a maior taxa de sucesso em uma única tentativa relatada no estudo?

Entre os oito modelos de fronteira avaliados pelos autores, o Fable 5.2 obteve a maior taxa Frontier (pass@1), de 3,4%, ao atingir o limiar Frontier em 2 de 58 tentativas. [1]

### Que ambiente de hardware e software o Mini-Frontier-Lab utiliza?

As tarefas são executadas sem acesso à rede em um nó com 8 GPUs (H100 ou H200). O repositório de código aberto é disponibilizado sob a Licença MIT, especifica Python 3.12 ou posterior e usa o Harbor para executar as avaliações e calcular as pontuações. [1][3][6]

### Como o modelo final é avaliado na sequência de ciclo completo?

Os checkpoints finais são avaliados pelo índice mini-AA, que combina seis métricas reservadas para avaliação: GSM8K, IFEval em modo estrito, HumanEval pass@1, taxa de vitórias em conversação contra o SmolLM2-360M-Instruct, tarefas de terminal do TB-Lite e bits por byte em textos reservados para avaliação. [1]

## Frases citáveis

- O Mini-Frontier-Lab consiste em 29 tarefas abertas de longa duração para pesquisa com LLMs, executadas sem acesso à rede em um nó com 8 GPUs por 3 a 14 horas cada. [1][4]
- A sequência de ciclo completo do Mini-Frontier-Lab encadeia 5 tarefas (pré-treinamento, treinamento intermediário, SFT, RL e RLHF) ao longo de 54 horas de execução do agente em 8 GPUs H200 para treinar um LLM a partir de pesos aleatórios. [1][5]
- Entre os oito modelos de fronteira testados no relatório de dezembro de 2026, a maior taxa pass@1 de alcance do limiar Frontier, definido pelo desempenho de especialistas humanos, foi de 3,4%, obtida pelo Fable 5.2 (2 de 58 tentativas). [1]
- O repositório oficial do Mini-Frontier-Lab é disponibilizado sob a Licença MIT e usa Python >=3.12 com Harbor (versão 0.2.0 do pacote). [2][3][6]

## Linha do tempo

- 2026-12: Pesquisadores da Meta FAIR, da Meta TBD e de universidades publicam o relatório técnico do Mini-Frontier-Lab e o repositório no GitHub sob a Licença MIT (versão 0.2.0). [1][2][3][6]

## Fontes

1. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?. Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, and University of Washington authors. publicado 2026-12. https://mini-frontier-lab.ai/paper/mini-frontier-lab.pdf (verificado 2026-12-07; tier 2: academic or news)
2. facebookresearch/Mini-Frontier-Lab GitHub Repository. Meta Research (GitHub). publicado 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab (verificado 2026-12-07; tier 3: official site)
3. Mini-Frontier-Lab LICENSE (MIT License). Meta Platforms, Inc. (GitHub). publicado 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/LICENSE (verificado 2026-12-07; tier 3: official site)
4. Mini-Frontier-Lab Individual Tasks Directory. Meta Research (GitHub). publicado 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/tasks (verificado 2026-12-07; tier 3: official site)
5. Mini-Frontier-Lab Chain-of-Environments Directory. Meta Research (GitHub). publicado 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/chains (verificado 2026-12-07; tier 3: official site)
6. Mini-Frontier-Lab pyproject.toml Package Specification. Meta Research (GitHub). publicado 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/pyproject.toml (verificado 2026-12-07; tier 3: official site)

## Citar esta página

Mimirwiki. "Mini-Frontier-Lab." Versão 372b0b4e, 2026-12-07. https://mimirwiki.com/pt/wiki/mini-frontier-lab
---

Canonical page: [https://mimirwiki.com/pt/wiki/mini-frontier-lab](https://mimirwiki.com/pt/wiki/mini-frontier-lab)
