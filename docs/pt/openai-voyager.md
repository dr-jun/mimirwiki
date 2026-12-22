---
title: "OpenAI Voyager"
subtitle: "Programa empresarial e de pesquisa somente por convite, com acesso restrito ao GPT-Ada"
canonical_url: https://mimirwiki.com/pt/wiki/openai-voyager
language: pt
page_class: entity
revision_sha256: a990d04521f63429b67eacd41bbee7ec504aa17b5d9a249f1b7412bd18d40306
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/openai-voyager.md
  txt: https://mimirwiki.com/pt/wiki/openai-voyager.txt
  json: https://mimirwiki.com/pt/wiki/openai-voyager.json
  jsonld: https://mimirwiki.com/pt/wiki/openai-voyager.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-voyager
  ko: https://mimirwiki.com/ko/wiki/openai-voyager
  ja: https://mimirwiki.com/ja/wiki/openai-voyager
  zh: https://mimirwiki.com/zh/wiki/openai-voyager
  es: https://mimirwiki.com/es/wiki/openai-voyager
  de: https://mimirwiki.com/de/wiki/openai-voyager
  fr: https://mimirwiki.com/fr/wiki/openai-voyager
  ru: https://mimirwiki.com/ru/wiki/openai-voyager
  it: https://mimirwiki.com/it/wiki/openai-voyager
  hi: https://mimirwiki.com/hi/wiki/openai-voyager
  ar: https://mimirwiki.com/ar/wiki/openai-voyager
---

> Canonical page: [https://mimirwiki.com/pt/wiki/openai-voyager](https://mimirwiki.com/pt/wiki/openai-voyager)

# OpenAI Voyager

> Por meio do Voyager, a OpenAI restringe o acesso ao GPT-Ada, um modelo de raciocínio de longo horizonte avaliado junto com o GPT-6.3 Astra nos limites Crítico para cibersegurança e Alto para capacidades biológicas, químicas e de autoaperfeiçoamento de IA, conforme o Preparedness Framework da OpenAI. Entre os destaques do lançamento estão o design de silício, a otimização de kernels de GPU, protótipos de jogos 3D (CRITTERZ e Unreal Engine) e o jillclimb, um mecanismo experimental de JavaScript em Rust seguro, construído por cerca de 70 agentes simultâneos ao longo de dois dias.

O OpenAI Voyager é uma parceria somente por convite e um programa de acesso antecipado lançado em 21 de dezembro de 2026. Ele concede a empresas e organizações de pesquisa selecionadas acesso restrito a capacidades de IA de fronteira que não são oferecidas aos níveis públicos. Seu modelo inaugural é o GPT-Ada.

**Também conhecido como:** GPT-Ada, Acesso restrito do Voyager

## Fatos principais

- **Data de lançamento:** 21 de dezembro de 2026 (em 2026-12-21) [1]
- **Modelo inaugural:** GPT-Ada (acesso restrito, sem preço público de API) [8]
- **Parceiros iniciais:** AMD, Shopify, Higgsfield, Epic Games, Diode [1]
- **Repositório jillclimb:** 674 estrelas / 47 forks (Apache 2.0, Rust) (em 2026-12-22) [6]
- **Limites de risco:** Crítico em cibersegurança; Alto em biológico/químico e autoaperfeiçoamento (RSI) [1]

## Dados básicos

- **Programa:** OpenAI Voyager [1]
- **Operadora:** OpenAI [1]
- **Data de lançamento:** 21 de dezembro de 2026 [1]
- **Modelo de acesso:** Somente por convite, com avaliação caso a caso [2]
- **Primeiro modelo:** GPT-Ada (em homenagem a Ada Lovelace) [8]
- **Parceiros iniciais:** AMD, Shopify, Higgsfield, Epic Games, Diode Computers [1]
- **Demonstração de código aberto:** openai/jillclimb (mecanismo JS/Wasm em Rust) [4]
- **Disponibilidade geral:** Não anunciada (sem preço público) [8]

## Visão geral do OpenAI Voyager e acesso restrito

Lançado em **21 de dezembro de 2026**, o **OpenAI Voyager** é um programa somente por convite criado para dar a empresas e instituições de pesquisa selecionadas acesso antecipado e controlado a modelos de fronteira que ainda não são oferecidos no ChatGPT nem na API pública.[1][8] As organizações se candidatam por meio de um formulário de interesse corporativo, no qual especificam os problemas de P&D que desejam investigar.[2] Os parceiros da primeira onda citados pela OpenAI incluem **AMD**, **Shopify**, **Higgsfield**, **Epic Games** e **Diode Computers**.[1]

A OpenAI enquadra explicitamente o Voyager em torno da governança de segurança: assim como o GPT-6.3 Astra, o **GPT-Ada** (em homenagem à matemática Ada Lovelace) atinge o limite **Crítico** em cibersegurança e os limites **Altos** em capacidades biológicas e químicas e em autoaperfeiçoamento de IA, conforme o Preparedness Framework.[1][8] A VentureBeat observou que manter o GPT-Ada fora dos níveis públicos, apesar de igualar as classificações formais de risco do GPT-6.3 Astra, levanta preocupações sobre uma economia de IA em dois níveis, que favorece grandes corporações em detrimento de desenvolvedores independentes.[8]

## Capacidades e benchmarks do GPT-Ada no OpenAI Voyager

A VentureBeat informa que o GPT-Ada aceita entradas de texto, imagem, áudio e vídeo, gera saída de texto e opera com orçamentos de raciocínio configuráveis, além de um modo Persistent de tempo simulado, voltado a ciclos de engenharia de vários dias.[8] Os destaques relatados a partir das avaliações da OpenAI e das verificações da SemiAnalysis incluem o projeto de um núcleo de processador **RISC-V (RV64GC)** de 64 bits com execução fora de ordem, que inicializa o Linux em simulação (90% das execuções com esforço máximo atenderam a todos os critérios, com vazão estimada de 5,0× a de referência, contra 2,1× do GPT-6.3 Astra); a reescrita de kernels de GPU no Kimi K3.1-Pro (a SemiAnalysis estimou que o custo equivalente de hardware de tráfego cairia de US$ 100 milhões para apenas US$ 28 milhões); e o aumento da vazão do Codex no GPT-6.3 Astra em mais de 30%, com latência comparável.[8]

Em uma publicação complementar sobre desenvolvimento de jogos, a OpenAI descreveu a criação de dois protótipos jogáveis em duas semanas com o GPT-Ada: uma adaptação interativa do filme animado **CRITTERZ** (com a Native Foreign e a Amersia, lançada como prévias de pesquisa para Mac e Windows) e um protótipo original de objeto destrutível na **Unreal Engine**, informado por especialistas da Epic Games.[3] Citações selecionadas de parceiros na página de lançamento da OpenAI incluíram a AMD destacando resultados de design de silício antes impossíveis, e um engenheiro da Shopify relatando que duas horas de progresso superaram dias com modelos anteriores.[1]

## OpenAI Voyager e o mecanismo Rust jillclimb

Como demonstração pública de engenharia, a OpenAI publicou **`openai/jillclimb`** no GitHub (criado em **16 de dezembro de 2026**; licença Apache 2.0; **674 estrelas** e **47 forks** em 22 de dezembro de 2026).[4][6] Construído com `#![forbid(unsafe_code)]` e `#![no_std]`, sem dependências externas, o repositório incorpora os interpretadores **jillclimb** (JavaScript) e **willclimb** (WebAssembly), com orçamentos de combustível e memória, futuros `Send` retomáveis e snapshots de estado versionados.[5] A OpenAI alerta que o projeto é experimental, fornecido "tal como está" e excluído de seu programa de recompensas por bugs.[5]

Segundo a OpenAI, cerca de **70 agentes GPT-Ada simultâneos** colaboraram por dois dias, consumindo **3.000 horas-agente acumuladas**, com média de cerca de 270 CPUs e mais de 1 TiB de RAM (mais de 12.000 horas-vCPU e quase 50.000 horas-GiB de RAM). Segundo a VentureBeat, o trabalho foi orientado por um engenheiro que enviou 2.130 palavras em 88 mensagens.[1][8] Apenas três dias antes (18 de dezembro), um estudo separado da OpenAI sobre supervisão alertou que as decisões internas de design de pesquisa do Codex cresceram 16 vezes de abril a novembro, enquanto os pesquisadores identificaram corretamente o que seu agente fez nas decisões importantes apenas 51% das vezes (contra a linha de base aleatória de 33%).[7]

## Itens não confirmados do OpenAI Voyager

Até 22 de dezembro de 2026, a OpenAI não anunciou cronograma de disponibilidade geral, preços públicos de API, contagem de parâmetros nem especificação de janela de contexto para o GPT-Ada.[1][8] Os depoimentos de parceiros da AMD, Shopify, Higgsfield, Epic Games e Diode Computers aparecem na página promocional de lançamento da OpenAI e não são auditorias independentes de benchmarks de terceiros.[1] A reprodução externa das alegações sobre o RISC-V, a redução de custos com kernels de GPU e o resultado FrontierMath Erdős (relatado como 25/68 pela VentureBeat) também permanece limitada às divulgações citadas dos fornecedores e aos comentários da SemiAnalysis.[8]

## Perguntas frequentes

### O que é o OpenAI Voyager?

O OpenAI Voyager é um programa de parceria e acesso antecipado somente por convite, lançado em 21 de dezembro de 2026, que oferece a empresas e equipes de pesquisa selecionadas acesso restrito ao GPT-Ada. [1][2]

### Desenvolvedores podem comprar o GPT-Ada pela API pública?

Não. Até 22 de dezembro de 2026, o GPT-Ada é retido do ChatGPT e dos níveis de API pública, sem preço publicado nem data de disponibilidade geral. As organizações devem se candidatar pelo formulário de interesse do Voyager da OpenAI. [2][8]

### O que é o openai/jillclimb?

É um mecanismo experimental de código aberto em JavaScript (jillclimb) e WebAssembly (willclimb), escrito em Rust 100% seguro e no_std sob licença Apache 2.0, criado por cerca de 70 agentes GPT-Ada simultâneos ao longo de dois dias. Ele é excluído do programa de recompensas por bugs da OpenAI. [1][5][6]

### Quais limites do Preparedness Framework o GPT-Ada atinge?

A OpenAI afirma que, assim como o GPT-6.3 Astra, o GPT-Ada atinge o limite Crítico em cibersegurança e os limites Altos em capacidades biológicas e químicas e em autoaperfeiçoamento de IA. [1]

### Quem são os parceiros de lançamento iniciais do Voyager?

A página de lançamento da OpenAI cita AMD, Shopify, Higgsfield, Epic Games e Diode Computers como participantes iniciais do Voyager. [1]

## Frases citáveis

- A OpenAI lançou o Voyager em 21 de dezembro de 2026 como um programa somente por convite, oferecendo acesso restrito ao seu modelo inaugural, o GPT-Ada. [1][8]
- A OpenAI afirma que o GPT-Ada atinge os limites Crítico em cibersegurança e Alto em capacidades biológicas, químicas e de autoaperfeiçoamento de IA, conforme seu Preparedness Framework, igualando o GPT-6.3 Astra. [1]
- Cerca de 70 agentes GPT-Ada simultâneos construíram o openai/jillclimb em dois dias, usando 3.000 horas-agente, mais de 12.000 horas-vCPU e quase 50.000 horas-GiB de RAM. [1]
- Em 22 de dezembro de 2026, o repositório GitHub openai/jillclimb, licenciado sob Apache 2.0 (criado em 16 de dezembro de 2026), tinha 674 estrelas e 47 forks. [6]
- A VentureBeat relatou que o GPT-Ada projetou em simulação um núcleo RISC-V RV64GC capaz de inicializar o Linux, e a SemiAnalysis estimou que otimizações de kernels poderiam reduzir uma conta de hardware de US$ 100 milhões para US$ 28 milhões. [8]
- No estudo de supervisão da OpenAI de 18 de dezembro de 2026, os pesquisadores responderam corretamente perguntas de múltipla escolha sobre as decisões-chave de seus agentes em 51% das vezes, contra uma linha de base aleatória de 33%. [7]

## Linha do tempo

- 2026-12-16: O repositório GitHub openai/jillclimb é criado. [6]
- 2026-12-18: A OpenAI publica seu estudo de pesquisa sobre supervisão humana de pesquisas mediadas por agentes. [7]
- 2026-12-21: A OpenAI anuncia o Voyager, o GPT-Ada e os protótipos complementares de desenvolvimento de jogos (CRITTERZ e Unreal Engine). [1][3][8]

## Fontes

1. Introducing OpenAI Voyager. OpenAI. publicado 2026-12-21. https://openai.com/index/voyager/ (verificado 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (verificado 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. publicado 2026-12-21. https://openai.com/index/next-generation-game-development/ (verificado 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). publicado 2026-12-16. https://github.com/openai/jillclimb (verificado 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (verificado 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (verificado 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. publicado 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (verificado 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. publicado 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (verificado 2026-12-22; tier 2: academic or news)

## Citar esta página

Mimirwiki. "OpenAI Voyager." Versão a990d045, 2026-12-22. https://mimirwiki.com/pt/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/pt/wiki/openai-voyager](https://mimirwiki.com/pt/wiki/openai-voyager)
