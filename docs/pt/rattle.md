---
title: "Rattle"
subtitle: "Linguagem de pesquisa da Anthropic, em versão de prévia, para binários x86-64 Linux com verificação formal"
canonical_url: https://mimirwiki.com/pt/wiki/rattle
language: pt
page_class: entity
revision_sha256: df3f13246cb3cc61083b0a4654d63bcd3eabd42ecbaeb4806f6b550e2103d2de
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/rattle.md
  txt: https://mimirwiki.com/pt/wiki/rattle.txt
  json: https://mimirwiki.com/pt/wiki/rattle.json
  jsonld: https://mimirwiki.com/pt/wiki/rattle.jsonld
translations:
  en: https://mimirwiki.com/wiki/rattle
  ko: https://mimirwiki.com/ko/wiki/rattle
  ja: https://mimirwiki.com/ja/wiki/rattle
  zh: https://mimirwiki.com/zh/wiki/rattle
  es: https://mimirwiki.com/es/wiki/rattle
  de: https://mimirwiki.com/de/wiki/rattle
  fr: https://mimirwiki.com/fr/wiki/rattle
  ru: https://mimirwiki.com/ru/wiki/rattle
  it: https://mimirwiki.com/it/wiki/rattle
  hi: https://mimirwiki.com/hi/wiki/rattle
  ar: https://mimirwiki.com/ar/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/pt/wiki/rattle](https://mimirwiki.com/pt/wiki/rattle)

# Rattle

> Rattle é a linguagem e o conjunto de ferramentas de verificação de pesquisa da Anthropic, licenciados sob Apache 2.0 e publicados no GitHub em 17 de dezembro de 2026. Combina sintaxe semelhante à de Rust com provas matemáticas no AnTT e com modelos formais de x86 e Linux. Seu backend verificado prova a preservação semântica desde a representação intermediária (MIR) até binários x86-64 Linux, mas o frontend, que vai do código-fonte até o MIR, continua confiável e não verificado, e o projeto não foi auditado para uso em produção.

Rattle é uma linguagem de código aberto, de sintaxe semelhante à de Rust e com tipos dependentes, lançada pela Anthropic como prévia de pesquisa em dezembro de 2026 para a verificação de binários x86-64 Linux. Ela reúne o compilador do Rattle, o assistente de provas AnTT e modelos formais de x86 e de processos Linux. A Anthropic alerta que o Rattle não tem manutenção e não passou por auditoria de segurança.

**Também conhecido como:** anthropics/rattle, AnTT

## Fatos principais

- **Repositório publicado:** 2026-12-17 (Apache-2.0) (em 2026-12-19) [1]
- **Situação da versão:** Prévia de pesquisa, sem manutenção, sem auditoria [1]
- **Plataforma suportada:** Apenas x86-64 Linux [2]
- **Assistente de provas:** AnTT (teoria de tipos cúbica cartesiana) [3]
- **Limite verificado:** Do MIR até o binário x86-64 (frontend confiável) [1]

## Dados básicos

- **Desenvolvedor:** Anthropic PBC [1]
- **Repositório:** github.com/anthropics/rattle [1]
- **Publicado no GitHub:** 17 de dezembro de 2026 [8]
- **Licença:** Licença Apache 2.0 [1]
- **Situação:** Prévia de pesquisa (sem manutenção) [1]
- **Plataforma-alvo:** x86-64 Linux (sem glibc) [1]
- **Linhagem sintática:** Semelhante à de Rust, com verificador de empréstimos estilo Polonius [1]
- **Sistema de provas:** AnTT (teoria de tipos cúbica cartesiana) [3]
- **Modelo de máquina:** Processador x86 e processos Linux (em Lean e AnTT) [4]
- **Estrelas no GitHub:** ~20,1 mil estrelas, ~1,4 mil forks (em 19/12/2026) (em 2026-12-19) [1]
- **Auditoria de segurança:** Nenhuma (não destinado à produção) [1]

## Visão geral do Rattle e contexto de pesquisa

O Rattle é uma linguagem experimental de programação de sistemas publicada sob a Licença Apache 2.0 no repositório `anthropics/rattle` do GitHub, em 17 de dezembro de 2026.[1][8] A Anthropic afirma que criou o Rattle porque a verificação formal se torna central para a correção e a segurança do software quando grandes modelos de linguagem escrevem a maior parte do código, permitindo que modelos mais capazes mecanizem provas para programas cada vez mais complexos.[1]

Dois meses antes, em 22 de outubro de 2026, a Frontier Red Team da Anthropic e a Theorem publicaram uma pesquisa mostrando o Claude gerando provas de segurança em nível de assembly RISC-V para mais de 100 bibliotecas de código aberto, e encontrando bugs que não haviam sido detectados antes.[6] Em contraste com esse trabalho anterior sobre bibliotecas RISC-V, o Rattle reúne um conjunto completo de ferramentas de pesquisa explicitamente marcado como sem manutenção, sem aceitação de contribuições e sem auditoria de segurança.[1] O repositório também inclui dois arquivos de habilidades de agentes de IA no formato Agent Skills.[1]

## Arquitetura do Rattle: compilador, AnTT e modelo x86

O repositório `anthropics/rattle` organiza o projeto em três grandes artefatos.[1]

| Pasta | Função | Detalhes principais |
| --- | --- | --- |
| `rattle/` | Linguagem, compilador, biblioteca padrão e exemplos | Sintaxe semelhante à de Rust, contratos `requires`/`ensures`, backend O3 auto-hospedado [1][2] |
| `antt/` | Assistente de provas (AnTT) | Teoria de tipos cúbica cartesiana preditiva, verificação paralela com cache, biblioteca Rust [3] |
| `x86-model/` | Modelo de processador e de processos Linux | Semântica operacional de processos x86 e Linux em Lean e AnTT [4] |

As funções do Rattle anotam pré-condições e pós-condições usando cláusulas `requires` e `ensures` escritas em AnTT.[1] Por exemplo, um acessor `Vec::at` omite verificações de limites em tempo de execução, porque quem chama a função deve provar em tempo de compilação que o índice está dentro dos limites.[1] Até os blocos `unsafe` são verificados junto com o código seguro.[2] Para compilar o compilador Rattle auto-hospedado a partir do código-fonte, o Cargo compila o AnTT (em Rust), o AnTT executa um compilador de referência do Rattle, menor, escrito em AnTT, e o compilador se reconstrói, terminando com duas compilações O3 que devem ser idênticas byte a byte.[2] A Anthropic apresenta como metas de design builds de depuração 10 vezes mais rápidos que os do Rust e recompilações incrementais abaixo de 100 ms.[1][8]

## Demonstrações e artefatos do repositório Rattle

O README do repositório destaca demonstrações dos três componentes.[1]

- **`zlib` verificado:** três implementações satisfazem a mesma especificação de 500 linhas, incluindo assembly AVX-512 escrito à mão e embutido no código.[1] A Anthropic relata que a descompressão de arquivos inteiros fica cerca de 1,5 vez mais rápida que a do `libdeflate` em benchmarks preliminares; a TokenPost observa que isso veio de um autoteste inicial ajustado para um único chip AMD.[1][7]
- **Compilador de expressões e traçador de raios verificados:** inclui um pequeno compilador de uma linguagem de expressões, provado de ponta a ponta em relação a um interpretador, além de um traçador de raios verificado desde a física com números reais até SIMD de ponto flutuante e threads.[1]
- **Provas em grande escala no AnTT:** a Anthropic relata a tradução e a verificação de mais de 230.000 teoremas da Mathlib do Lean, junto com uma tradução para AnTT, de 1,4 GB, de uma prova em Lean da Hipótese de Riemann Generalizada, observando explicitamente que a prova ainda não passou por revisão por pares.[1]
- **Modelo executável de processador x86:** construído em Lean (`x86-run`), o modelo formal inicializa o Linux desde o reset até um shell em quatro processadores virtuais e executa software de espaço do usuário, incluindo GCC, Python, Java com JIT, nginx e Doom.[1][4]

## Limites de verificação, modelo de ameaças e itens não confirmados do Rattle

O Rattle define semântica formal sobre sua representação intermediária de médio nível (MIR), e seus backends verificados provam que a transformação do MIR em um executável x86-64 Linux preserva a semântica do programa.[1][2] No entanto, a linguagem de superfície ainda não tem semântica formal, de modo que a compilação do frontend, do código-fonte do Rattle até o MIR, é **confiável, não verificada**.[1][5] Como destacou a TokenPost, um erro nessa primeira etapa de compilação pode fazer com que as provas se apliquem a um programa diferente do que o desenvolvedor pretendia.[7]

O modelo de ameaças lista componentes confiáveis adicionais e limitações conhecidas: o kernel rápido e o elaborador do AnTT não foram lidos linha a linha por um humano; o bootstrap confia no build Rust não verificado do AnTT e linka estaticamente o AnTT e o musl ao executável `rattle` (embora as provas do backend sejam reverificadas somente pelo AnTT); e os modelos de x86 e de Linux são testados contra hardware, não provados equivalentes a processadores físicos ou kernels.[1][2][5] O Rattle assume que não há depurador, nem arquivos de build ou caches compartilhados hostis, nem modificação da memória própria via `/proc`, e não oferece garantias contra abortos de pilha ou heap, ataques de canal lateral por tempo ou builds executados sem provas.[1][5] Até 19 de dezembro de 2026, permanecem não confirmados: a verificação completa do código-fonte de superfície até os bytes da máquina, auditorias de segurança independentes, alvos que não sejam x86-64 Linux e qualquer roadmap para produção.[1][2][5]

## Perguntas frequentes

### O que é o Rattle?

O Rattle é uma linguagem de programação de sistemas de código aberto, de sintaxe semelhante à de Rust e com tipos dependentes, lançada pela Anthropic como prévia de pesquisa em dezembro de 2026. Ela combina código com contratos matemáticos e provas em AnTT, com o objetivo de verificar binários em relação a modelos formais de x86 e Linux. [1][3][4]

### O Rattle verifica formalmente o código desde o código-fonte até o executável?

Não. O backend verificado do Rattle prova a preservação semântica desde sua representação intermediária (MIR) até binários x86-64 Linux, mas a etapa do frontend que traduz o código-fonte de superfície do Rattle para o MIR é confiável e não verificada. [1][5][7]

### O Rattle pode ser usado em produção hoje?

Não. A Anthropic alerta explicitamente que o Rattle é uma prévia de pesquisa sem manutenção, com falhas conhecidas tanto no Rattle quanto no AnTT, que não passou por auditoria de segurança e que não deve ser usado em implantações de produção nem com código não confiável. [1][5]

### O que é o AnTT dentro do repositório do Rattle?

O AnTT é o assistente de provas da Anthropic, que implementa a teoria de tipos cúbica cartesiana preditiva, inspirada em Cubical Agda e cooltt. Ele verifica os contratos e as provas do Rattle e também foi usado no repositório para verificar mais de 230.000 teoremas traduzidos da Mathlib do Lean. [1][3]

## Frases citáveis

- A Anthropic publicou o repositório anthropics/rattle sob a Licença Apache 2.0 no GitHub, em 17 de dezembro de 2026. [1][8]
- O Rattle reúne três diretórios principais: o compilador e a biblioteca padrão do Rattle, o assistente de provas AnTT e o x86-model, para processos x86 e Linux. [1]
- O backend verificado do Rattle prova a preservação semântica do MIR até executáveis x86-64 Linux, enquanto o frontend, do código-fonte até o MIR, continua confiável e não verificado. [1][2][7]
- A Anthropic classifica o Rattle como uma prévia de pesquisa sem manutenção e sem auditoria, com falhas conhecidas, e recomenda não usá-lo em produção. [1][5]
- As demonstrações do repositório incluem um zlib verificado, cerca de 1,5 vez mais rápido que o libdeflate em um autoteste preliminar, e mais de 230.000 teoremas da Mathlib verificados no AnTT. [1][7]
- O Rattle atualmente tem como alvo apenas x86-64 Linux, sem glibc. [1][2]

## Linha do tempo

- 2026-10-22: A Frontier Red Team da Anthropic publica pesquisa sobre o uso do Claude para verificação formal de RISC-V em nível de assembly em mais de 100 bibliotecas de código aberto. [6]
- 2026-12-17: A Anthropic publica no GitHub o repositório de prévia de pesquisa anthropics/rattle, sob a Licença Apache 2.0. [1][8]

## Fontes

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (verificado 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (verificado 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (verificado 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (verificado 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (verificado 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. publicado 2026-10-22. https://www.anthropic.com/research/formal-verification (verificado 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. publicado 2026-12-19. https://www.tokenpost.com/news/technology/78715 (verificado 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. publicado 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (verificado 2026-12-19; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Rattle." Versão df3f1324, 2026-12-19. https://mimirwiki.com/pt/wiki/rattle
---

Canonical page: [https://mimirwiki.com/pt/wiki/rattle](https://mimirwiki.com/pt/wiki/rattle)
