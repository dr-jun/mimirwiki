---
title: "Hipótese de Riemann"
subtitle: "O problema dos números primos demonstrado com IA em novembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/riemann-hypothesis
language: pt
page_class: concept
revision_sha256: cc8766fd4c7b79070d00bf98e7058423b72c7617d766ca82acda0cff9132453a
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/pt/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/pt/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/pt/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/pt/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
  zh: https://mimirwiki.com/zh/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  de: https://mimirwiki.com/de/wiki/riemann-hypothesis
  fr: https://mimirwiki.com/fr/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  it: https://mimirwiki.com/it/wiki/riemann-hypothesis
  hi: https://mimirwiki.com/hi/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

> Canonical page: [https://mimirwiki.com/pt/wiki/riemann-hypothesis](https://mimirwiki.com/pt/wiki/riemann-hypothesis)

# Hipótese de Riemann

> A hipótese de Riemann prevê a regularidade do espaçamento entre os números primos. Em 20 de novembro de 2026, Levent Alpöge, da Anthropic, divulgou uma demonstração criada com o Claude. Em 21 de novembro, a Lean FRO e a Mathlib confirmaram o resultado, e Andrew Sutherland, do MIT, realizou verificações independentes com sucesso. Ainda não há artigo em periódico científico nem concessão do prêmio do Clay Mathematics Institute. Uma versão de cerca de 76.000 linhas seguiu-se em 25 de novembro e, em dezembro, os matemáticos começaram a explicar como a demonstração funciona.

A hipótese de Riemann é uma conjectura de 1859 sobre a regularidade com que os números primos (como 2, 3, 5 e 7, divisíveis apenas por 1 e por si mesmos) estão distribuídos. Em 2000, o Clay Mathematics Institute classificou-a como um dos sete Problemas do Prêmio do Milênio, com uma recompensa de 1 milhão de dólares. Em novembro de 2026, Levent Alpöge divulgou uma demonstração verificada por computador, criada com o modelo de IA Claude, da Anthropic. Matemáticos humanos ainda trabalham para explicar a demonstração completa em texto corrente.

**Também conhecido como:** RH, Hipótese de Riemann Generalizada, GRH, Oitavo Problema de Hilbert

## Fatos principais

- **Proposta por:** Bernhard Riemann (1859) [1]
- **Prêmio do Milênio:** US$ 1.000.000 (Clay Mathematics Institute, 2000) [3]
- **Demonstração assistida por IA divulgada:** 20 de novembro de 2026 (Levent Alpöge com Claude) [4]
- **Verificação computacional:** Confirmada em 21 de novembro de 2026 (Lean FRO, Mathlib, MIT) (em 2026-12-29) [4]
- **Tamanho da demonstração reduzida:** Cerca de 76.000 linhas de código Lean (reduzidas de 17 milhões) (em 2026-12-29) [5]
- **Situação do prêmio:** Não concedido; exige publicação em periódico e espera de 2 anos (em 2026-12-29) [2]

## Dados básicos

- **Área:** Teoria dos números (matemática) [1]
- **Primeira proposição:** 1859 por Bernhard Riemann [1]
- **Lista de prêmios:** Problemas do Prêmio do Milênio do Clay (US$ 1 milhão, 2000) [3]
- **Autor da demonstração de 2026:** Levent Alpöge com Claude (Anthropic) [4]
- **Data de divulgação da demonstração:** 20 de novembro de 2026 [6]
- **Tamanho inicial da demonstração em Lean:** 17.374.215 linhas (175.187 arquivos) [6]
- **Demonstração reduzida em Lean:** Cerca de 76.000 linhas (Luke Sernau, 25 de novembro de 2026) [5]
- **Verificação formal:** Lean FRO, Mathlib Initiative, Andrew Sutherland (MIT) [4]
- **Verificadores independentes:** Kernel do Lean, nanoda, con-leche, con-ron, lean4lean [6]
- **Publicação em periódico:** Ainda não publicada (em 2026-12-29) [2]
- **Prêmio do Milênio concedido:** Não (em 2026-12-29) [3]

## O que diz a hipótese de Riemann em termos simples

A hipótese de Riemann investiga como os números primos (números como 2, 3, 5 e 7, divisíveis apenas por 1 e por si mesmos) estão espaçados.[1][4] Os números primos tornam-se mais raros à medida que se avança na contagem e não seguem um padrão repetitivo simples.[1] Um resultado mais antigo, chamado teorema dos números primos, fornece a quantidade média de primos até qualquer número.[1] A hipótese de Riemann descreve o quanto a contagem real de primos pode se afastar dessa média.[1] A revista Scientific American explicou a ideia de forma simples: não importa quão alto se conte, os primos nunca se acumulam em um agrupamento súbito e anormal.[5]

O matemático alemão Bernhard Riemann formulou o problema em 1859 usando a função zeta de Riemann, uma fórmula que relaciona números primos a pontos em um plano numérico.[1][8] Em termos matemáticos, a conjectura afirma que todo ponto não óbvio (não trivial) onde essa função é igual a zero situa-se sobre uma mesma linha vertical com parte real igual a 1/2.[1] Antes de existir qualquer demonstração completa, os matemáticos já haviam verificado por computador os primeiros 10 trilhões desses zeros, e todos caíram sobre essa linha.[1]

## A demonstração da hipótese de Riemann com IA em novembro de 2026

Em 20 de novembro de 2026, o matemático da Anthropic Levent Alpöge publicou uma demonstração da hipótese de Riemann construída em conjunto com o modelo de IA Claude, da própria Anthropic.[4][10] A divulgação também abrangeu uma versão mais ampla, chamada hipótese de Riemann generalizada, voltada a uma família maior de funções ligadas aos números primos.[6][8] Em vez de um artigo tradicional, Alpöge divulgou uma nota de quatro páginas e mais de 17 milhões de linhas em Lean, uma linguagem computacional que verifica a lógica matemática passo a passo.[5][6][8] Alpöge escreveu que uma versão em inglês redigida por IA ultrapassou 250.000 páginas e era ilegível, razão pela qual compartilhou diretamente o código verificado por máquina.[8]

A tabela abaixo lista os principais eventos na história da hipótese de Riemann.[1][3][4][5][6]

| Data | Marco |
| --- | --- |
| 1859 | Bernhard Riemann propõe a conjectura |
| 2000 | O Clay Mathematics Institute a inclui como Problema do Prêmio do Milênio de US$ 1 milhão |
| 2026-11-20 | Levent Alpöge divulga uma demonstração em cerca de 17 milhões de linhas de código Lean |
| 2026-11-21 | A Lean FRO e a Mathlib Initiative confirmam que o enunciado e a demonstração estão corretos |
| 2026-11-25 | Luke Sernau, da Anthropic, divulga uma demonstração mais curta, com cerca de 76.000 linhas |
| 2026-12-23 | O Clay Mathematics Institute classifica o anúncio como um momento de enorme importância histórica |

Cinco dias após a primeira divulgação, outro funcionário da Anthropic, Luke Sernau, reduziu a demonstração de 17 milhões de linhas para cerca de 76.000 linhas.[5][11] Sutherland verificou essa demonstração mais curta separadamente, e ela foi aprovada.[11] A Scientific American observou que 76.000 linhas é um tamanho normal para uma grande demonstração em Lean escrita por humanos, sendo muito mais fácil de ler para os especialistas.[5]

## O que os computadores verificaram na demonstração da hipótese de Riemann

A verificação computacional confirmou que os passos lógicos no código Lean correspondem à verdadeira hipótese de Riemann, sem atalhos ocultos.[4][6] Em 21 de novembro de 2026, a Lean Focused Research Organization (Lean FRO) e a Mathlib Initiative (os grupos responsáveis pelo Lean e por sua biblioteca matemática padrão) emitiram uma declaração conjunta.[4][9] Eles certificaram que tanto o enunciado do teorema quanto a demonstração da hipótese de Riemann estão corretos.[4][9]

O matemático do MIT Andrew Sutherland também reconstruiu e auditou todos os 175.187 arquivos de forma independente em um ambiente computacional isolado e sem acesso à internet.[6] Ele declarou à Scientific American que a chance de haver algo errado na verificação computacional é aproximadamente zero.[4] A auditoria de Sutherland confirmou três pontos principais:[6] - Correspondência exata do enunciado: Ferramentas de comparação confirmaram que o código demonstra a definição oficial da hipótese de Riemann na Mathlib, sem alterar o significado dos símbolos.[4][6] - Apenas regras padrão: Todos os cinco resultados principais baseiam-se exclusivamente nas três regras lógicas iniciais padrão (axiomas) do Lean.[6] - Verificadores independentes: Programas de verificação separados, escritos por equipes diferentes (incluindo nanoda, con-leche, con-ron e lean4lean), aceitaram a demonstração completa.[6]

## O que os matemáticos humanos ainda precisam fazer sobre a hipótese de Riemann

Mesmo após a aprovação nas verificações computacionais, os matemáticos humanos ainda precisam ler, compreender e redigir a demonstração da hipótese de Riemann em um artigo claro e legível por pessoas.[3][8] O matemático Daniel Litt resumiu a questão da seguinte forma: a demonstração em Lean tem grande probabilidade de estar correta, mas nenhum ser humano a compreende ainda.[8] Ao mesmo tempo, os matemáticos começaram rapidamente a dissecar a demonstração reduzida por meio de colaboração online.[5]

Em uma reportagem da Scientific American de 8 de dezembro de 2026, especialistas afirmaram já ter mapeado a estrutura geral da demonstração.[5] Andrew Sutherland disse que a demonstração não é uma matemática alienígena ilegível que os humanos não possam assimilar.[5] O matemático Paul Nelson, da Universidade de Aarhus (Aarhus University), afirmou que a demonstração reúne a teoria dos números desenvolvida por humanos ao longo dos últimos 60 anos.[5] Um estudo publicado no arXiv em 1º de dezembro de 2026 por Leonidas Askianakis examinou 58 etapas da demonstração e constatou que cada etapa utiliza pelo menos uma técnica publicada anteriormente.[7]

Outra questão em aberto é como o crédito deve ser dividido entre Levent Alpöge e o modelo interno do Claude.[5] O matemático de Princeton Will Sawin disse à Scientific American que é muito difícil saber quem merece o crédito principal, pois ninguém de fora viu as conversas entre eles.[5]

## O Prêmio do Milênio e problemas relacionados à hipótese de Riemann

Até 29 de dezembro de 2026, o Clay Mathematics Institute não havia concedido o Prêmio do Milênio de 1 milhão de dólares pela hipótese de Riemann.[2][3] Pelas regras oficiais da instituição, o instituto não aceita submissões diretas para um prêmio.[2] Antes que uma avaliação possa sequer começar, três condições precisam ser atendidas:[2] - Publicação em um veículo matemático qualificado.[2] - Um período de espera de pelo menos dois anos após a publicação.[2] - Ampla aceitação em toda a comunidade matemática global.[2]

Em uma atualização de 23 de dezembro de 2026, o Clay Mathematics Institute classificou o anúncio de Alpöge como um momento de enorme importância histórica.[3] O instituto ressaltou que alcançar uma compreensão humana rigorosa exigirá trabalho árduo e que seu processo de avaliação sem pressa continua sendo importante.[3] A mesma atualização de 23 de dezembro registrou uma segunda reivindicação ao Prêmio do Milênio. Em 19 de dezembro de 2026, a OpenAI divulgou uma proposta de demonstração formalmente verificada da conjectura de Birch e Swinnerton-Dyer.[3]

## Perguntas frequentes

### A hipótese de Riemann foi demonstrada?

Uma demonstração verificada por computador da hipótese de Riemann foi divulgada em 20 de novembro de 2026 e passou por verificações independentes da Lean FRO, da Mathlib Initiative e do matemático do MIT Andrew Sutherland. Contudo, até 29 de dezembro de 2026, ainda não haviam ocorrido a publicação de um artigo em periódico legível por humanos, o período de espera de dois anos nem a decisão sobre o prêmio do Clay Mathematics Institute. [2][3][4][6]

### Quem demonstrou a hipótese de Riemann?

O matemático da Anthropic Levent Alpöge divulgou a demonstração de novembro de 2026 após criá-la em conjunto com o modelo de IA Claude, da Anthropic. O matemático de Princeton Will Sawin observou que é difícil dividir o crédito entre Alpöge e a IA porque as conversas entre eles não são públicas. [4][5]

### O que diz a hipótese de Riemann em termos simples?

A hipótese de Riemann prevê quão uniformemente os números primos estão distribuídos entre todos os números inteiros. Conforme resumiu a Scientific American, não importa quão alto se conte, os números primos nunca se aglomeram em um agrupamento súbito e anormal. [1][5]

### Quem verificou a demonstração da hipótese de Riemann?

A Lean Focused Research Organization e a Mathlib Initiative certificaram em 21 de novembro de 2026 que tanto o enunciado quanto a demonstração estão corretos. O matemático do MIT Andrew Sutherland reconstruiu separadamente todos os 175.187 arquivos em um ambiente offline e os verificou com múltiplos programas de verificação independentes. [4][6][9]

### Alguém já ganhou o prêmio de 1 milhão de dólares pela hipótese de Riemann?

Ninguém ganhou o prêmio ainda. Segundo as regras do Clay Mathematics Institute, uma demonstração precisa ser publicada em um veículo qualificado, aguardar dois anos e conquistar ampla aceitação antes do início da análise. [2][3]

### Os humanos entendem a demonstração da hipótese de Riemann?

Ainda não por completo, embora especialistas já tenham mapeado sua estrutura principal. A demonstração foi reduzida de 17 milhões de linhas para cerca de 76.000 linhas. Andrew Sutherland e Paul Nelson afirmaram que ela se baseia em 60 anos de teoria dos números desenvolvida por humanos e pode ser compreendida por pessoas. [5][7][8]

## Frases citáveis

- Bernhard Riemann propôs a hipótese de Riemann em 1859 para descrever como os números primos se desviam de sua distribuição média. [1]
- Em 2000, o Clay Mathematics Institute classificou a hipótese de Riemann como um dos sete Problemas do Prêmio do Milênio, com uma recompensa de 1 milhão de dólares. [1][3]
- Em 20 de novembro de 2026, o matemático da Anthropic Levent Alpöge divulgou uma demonstração em Lean da hipótese de Riemann desenvolvida com o Claude, abrangendo originalmente 17.374.215 linhas. [4][6][10]
- Em 21 de novembro de 2026, a Lean FRO e a Mathlib Initiative certificaram que tanto o enunciado do teorema quanto a demonstração da hipótese de Riemann estão corretos. [4][9]
- O matemático do MIT Andrew Sutherland verificou a demonstração em Lean utilizando apenas três axiomas padrão e programas de verificação independentes, incluindo nanoda, con-leche, con-ron e lean4lean. [6]
- Em 25 de novembro de 2026, Luke Sernau, da Anthropic, divulgou uma demonstração mais curta em Lean, com cerca de 76.000 linhas, e Andrew Sutherland a verificou separadamente. [5][11]
- Uma análise publicada no arXiv em 1º de dezembro de 2026 sobre 58 etapas da demonstração constatou que cada etapa examinada utiliza pelo menos uma técnica matemática previamente documentada. [7]
- Até 29 de dezembro de 2026, o Clay Mathematics Institute não havia concedido o prêmio de 1 milhão de dólares porque são exigidos publicação, espera de dois anos e ampla aceitação da comunidade. [2][3]

## Linha do tempo

- 1859: Bernhard Riemann propõe a hipótese de Riemann em seu artigo sobre números primos. [1]
- 2000: O Clay Mathematics Institute classifica a hipótese de Riemann como um Problema do Prêmio do Milênio de 1 milhão de dólares. [3]
- 2026-11-20: Levent Alpöge divulga uma demonstração da hipótese de Riemann desenvolvida com o Claude em cerca de 17 milhões de linhas de código Lean. [4][6][10]
- 2026-11-21: A Lean FRO e a Mathlib Initiative certificam que tanto o enunciado quanto a demonstração estão corretos. [4][9]
- 2026-11-25: Luke Sernau, da Anthropic, divulga uma demonstração mais curta em Lean, com cerca de 76.000 linhas. [5][11]
- 2026-12-01: Um estudo no arXiv examina 58 etapas da demonstração e constata que cada uma se apoia em técnicas documentadas anteriormente. [7]
- 2026-12-23: O Clay Mathematics Institute classifica o anúncio da demonstração como um momento de enorme importância histórica, observando que a compreensão humana leva tempo. [3]

## Fontes

1. Riemann Hypothesis. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (verificado 2026-12-29; tier 2: academic or news)
2. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (verificado 2026-12-29; tier 2: academic or news)
3. Millennium Prize Problems Update. Clay Mathematics Institute. publicado 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (verificado 2026-12-29; tier 2: academic or news)
4. The AI Riemann hypothesis proof is true, independent mathematicians confirm. Scientific American. publicado 2026-11-20. https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/ (verificado 2026-12-29; tier 2: academic or news)
5. No, the Riemann hypothesis proof is not 'alien math'. Scientific American. publicado 2026-12-08. https://www.scientificamerican.com/article/no-the-riemann-hypothesis-proof-is-not-alien-math/ (verificado 2026-12-29; tier 2: academic or news)
6. Verification files for the Lean proof of the Riemann Hypothesis. Andrew V. Sutherland (MIT). publicado 2026-11-20. https://math.mit.edu/~drew/grh/ (verificado 2026-12-29; tier 2: academic or news)
7. Recombining earlier mathematics in an AI-assisted proof: The Alpöge-Claude Lean proof of the Riemann hypothesis. arXiv (Leonidas Askianakis). publicado 2026-12-01. https://arxiv.org/abs/2612.00887 (verificado 2026-12-29; tier 2: academic or news)
8. AI may have solved one of math's greatest mysteries, but no human understands the proof. ScienceDaily (The Conversation). publicado 2026-12-26. https://www.sciencedaily.com/releases/2026/12/261220235615.htm (verificado 2026-12-29; tier 2: academic or news)
9. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization and Mathlib Initiative. publicado 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (verificado 2026-11-23; tier 3: official site)
10. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpöge. publicado 2026-11-20. https://alpo.ge/remark.pdf (verificado 2026-11-23; tier 3: official site)
11. Verification files for the shorter Lean proof of RH and of GRH for Dirichlet L-functions. Andrew V. Sutherland, MIT. publicado 2026-12-24. https://math.mit.edu/~drew/shortgrh/ (verificado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Hipótese de Riemann." Versão cc8766fd, 2026-12-29. https://mimirwiki.com/pt/wiki/riemann-hypothesis
---

Canonical page: [https://mimirwiki.com/pt/wiki/riemann-hypothesis](https://mimirwiki.com/pt/wiki/riemann-hypothesis)
