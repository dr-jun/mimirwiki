---
title: "Conjectura de Birch e Swinnerton-Dyer"
subtitle: "Estado da demonstração da OpenAI de dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture
language: pt
page_class: concept
revision_sha256: abb3c2869d571d452ad8787956084cf0058fda99c14e3dd694365cf2314c2229
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture.md
  txt: https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture.txt
  json: https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture.json
  jsonld: https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture
  ko: https://mimirwiki.com/ko/wiki/birch-and-swinnerton-dyer-conjecture
  ja: https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture
  zh: https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture
  es: https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture
  de: https://mimirwiki.com/de/wiki/birch-and-swinnerton-dyer-conjecture
  fr: https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture
  ru: https://mimirwiki.com/ru/wiki/birch-and-swinnerton-dyer-conjecture
  it: https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture
  hi: https://mimirwiki.com/hi/wiki/birch-and-swinnerton-dyer-conjecture
  ar: https://mimirwiki.com/ar/wiki/birch-and-swinnerton-dyer-conjecture
---

> Canonical page: [https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture)

# Conjectura de Birch e Swinnerton-Dyer

> A conjectura de Birch e Swinnerton-Dyer é um famoso problema matemático sobre quantas soluções fracionárias certas equações possuem. Em dezembro de 2026, a OpenAI declarou tê-la demonstrado. Em 29 de dezembro de 2026, o matemático do MIT Andrew Sutherland informou que a demonstração legível por computador passou em todas as suas 88 verificações. Os artigos ainda não foram publicados em um periódico científico, e os matemáticos ainda precisam confirmar se os enunciados verificados correspondem aos artigos. O prêmio Clay de US$ 1 milhão não foi concedido.

A conjectura de Birch e Swinnerton-Dyer é uma proposição matemática sobre curvas elípticas, equações como y² = x³ + ax + b. Ela afirma que uma função associada a cada curva, chamada função L, revela quantas soluções em frações a equação possui. Desde 2000, é um dos sete Problemas do Prêmio do Milênio (Millennium Prize Problems), no valor de US$ 1 milhão cada. Em dezembro de 2026, a OpenAI declarou tê-la demonstrado.

**Também conhecido como:** Conjectura BSD, 버치-스위너턴다이어 추측, BSD 추측

## Fatos principais

- **Estado do prêmio:** Problema do Prêmio do Milênio desde 2000; prêmio de US$ 1 milhão não concedido (em 2026-12-29) [1]
- **Anúncios da OpenAI:** 4 artigos sobre o posto (19 de dez.) e 8 artigos sobre a fórmula completa (datados de 25 de dez., publicados em 27 de dez.) (em 2026-12-29) [10]
- **Verificação computacional:** 88 de 88 verificações em Lean aprovadas em máquinas do MIT até 29 de dezembro de 2026 (em 2026-12-29) [7]
- **Verificações do primeiro lote:** 48 de 48 verificações em Lean aprovadas até 24 de dezembro de 2026 (em 2026-12-29) [8]
- **Estado da revisão humana:** Não publicado em periódico; verificação humana e consenso pendentes (em 2026-12-29) [4]
- **Regra do prêmio Clay:** Exige publicação, espera de 2 anos e aceitação matemática global (em 2026-12-29) [3]

## Dados básicos

- **Nome:** Conjectura de Birch e Swinnerton-Dyer (BSD) [1]
- **Origem:** Década de 1960 (Bryan Birch e Peter Swinnerton-Dyer) [11]
- **Instituição premiadora:** Clay Mathematics Institute (prêmio de US$ 1 milhão) [1]
- **Ano de seleção do prêmio:** 2000 (um dos sete Problemas do Prêmio do Milênio) [4]
- **Autor do enunciado oficial:** Andrew Wiles [2]
- **Lançamento da OpenAI em 19 de dez.:** 4 artigos reivindicando a parte do posto para curvas elípticas [5]
- **Lançamento da OpenAI em 25 de dez.:** 8 artigos (publicados em 27 de dez.) reivindicando a fórmula completa [10]
- **Verificação computacional independente:** Andrew V. Sutherland (MIT): 88/88 aprovadas (29 de dez. de 2026) [7]
- **Publicação em periódico:** Nenhuma até o momento (em 29 de dezembro de 2026) [4]
- **Prêmio concedido:** Não (exige 2 anos após a publicação e consenso) [3]

## O que diz a conjectura em termos simples

Uma curva elíptica é uma equação de aparência simples na forma `y² = x³ + ax + b`.[1][2] Os matemáticos perguntam quantos pares de frações (números racionais) resolvem essa equação.[1][2] Algumas curvas têm apenas algumas soluções fracionárias, enquanto outras têm infinitas.[11] O "posto" (rank) da curva é a contagem de soluções independentes necessárias para construir todas as outras: posto 0 significa uma quantidade finita, e posto 1 ou superior significa uma quantidade infinita.[11]

Na década de 1960, os matemáticos Bryan Birch e Peter Swinnerton-Dyer usaram cálculos computacionais para identificar um padrão oculto.[9][11] Ao contar soluções para cada número primo, os matemáticos formam uma função específica da curva chamada função L.[1][2] A conjectura afirma que o número de vezes que a função L se anula em `s = 1` é igual ao posto da curva. Uma "fórmula completa" mais forte também prevê o primeiro valor não nulo da função.[2][10] Em 2000, o Clay Mathematics Institute tornou-a um Problema do Prêmio do Milênio de US$ 1 milhão, com Andrew Wiles redigindo o enunciado oficial que abrange a questão do posto.[1][2][9]

## Os dois lançamentos da OpenAI em dezembro de 2026

Em dezembro de 2026, a OpenAI publicou dois lotes de preprints e código verificável por máquina em seu repositório público `openai/math`.[5][6][10]

| Característica | Lançamento de 19 de dezembro | Lançamento datado de 25 de dezembro |
| --- | --- | --- |
| Manuscritos | 4 artigos | 8 artigos |
| Escopo reivindicado | Parte do posto para todas as curvas elípticas sobre frações | Fórmula completa para variedades abelianas sobre corpos de números |
| Relação com o prêmio | Cobre o enunciado do Prêmio do Milênio | Mais amplo que o enunciado original do prêmio |
| Verificações computacionais | 48 de 48 aprovadas (24 de dezembro de 2026) | 88 de 88 aprovadas (29 de dezembro de 2026) |

Os oito manuscritos datados de 25 de dezembro foram carregados no repositório público da OpenAI no domingo, 27 de dezembro de 2026.[10] Variedades abelianas são análogos de dimensão superior das curvas elípticas, e corpos de números são sistemas numéricos mais amplos construídos a partir de frações.[6] A documentação da OpenAI de 25 de dezembro também afirma que algumas questões gerais relacionadas permanecem em aberto.[6][10]

## O que as verificações computacionais confirmaram e o que falta

A OpenAI escreveu suas demonstrações em Lean, uma linguagem de programação que permite a um computador verificar cada passo lógico.[7][11] O matemático do MIT Andrew V. Sutherland baixou as demonstrações exportadas e executou verificações independentes em computadores isolados.[7] Os arquivos do lançamento de 19 de dezembro passaram em todas as suas 48 verificações em 24 de dezembro.[8]

Em 29 de dezembro de 2026 (06:46 UTC), todas as 88 verificações distribuídas em 11 enunciados-alvo foram aprovadas, atualizando relatos anteriores de 28 de dezembro que citavam 70 de 88.[7][10] Dois enunciados passaram no código publicado tal como estava, enquanto nove passaram após a aplicação de duas pequenas correções (patches) da OpenAI (31 linhas adicionadas, 12 removidas) sem alterar os enunciados.[7] Na versão original não modificada (commit), o próprio verificador do Lean ficou sem memória antes de concluir essas nove exportações.[7]

Sutherland destacou uma questão crítica que a verificação por máquina não responde: humanos ainda precisam verificar se os enunciados validados por computador correspondem às afirmações matemáticas nos artigos.[7] Em uma atualização de 23 de dezembro de 2026, o Clay Mathematics Institute classificou o lançamento de 19 de dezembro como historicamente importante. Acrescentou que alcançar uma compreensão humana rigorosa será árduo.[4]

## Estado do prêmio Clay de US$ 1 milhão

Até 29 de dezembro de 2026, o Clay Mathematics Institute não havia concedido o prêmio de US$ 1 milhão.[3][4] Pelas regras oficiais do instituto, não são aceitas submissões diretas e a revisão formal só começa após o cumprimento de três condições.[3]

- A demonstração deve ser publicada em um veículo que atenda às regras do instituto.
- Devem transcorrer pelo menos dois anos após a publicação.
- A demonstração deve obter aceitação geral na comunidade matemática global.

O The Verge também relatou que o presidente do Clay Mathematics Institute, Martin Bridson, disse anteriormente não estar claro se uma solução produzida com IA se qualifica para o prêmio.[9]

## Por que o problema importa

As curvas elípticas aparecem em muitas áreas da matemática, incluindo a demonstração do Último Teorema de Fermat.[1] Elas também são usadas para decompor números grandes em fatores primos e na criptografia, a matemática que protege dados.[1]

Em sua atualização de 23 de dezembro de 2026, o Clay Mathematics Institute colocou o anúncio sobre a BSD de 19 de dezembro ao lado de dois eventos anteriores de 2026 envolvendo reivindicações matemáticas assistidas por IA.[4] Foram eles um comunicado de setembro de 2026 sobre alegações relativas ao problema de Navier-Stokes e um anúncio de 20 de novembro de 2026 de uma demonstração formalmente verificada da Hipótese de Riemann.[4]

## Perguntas frequentes

### A conjectura de Birch e Swinnerton-Dyer foi demonstrada?

Não oficialmente, até 29 de dezembro de 2026. A OpenAI afirmou em dezembro de 2026 ter demonstrado a conjectura, e sua demonstração legível por computador passou em todas as 88 verificações executadas por um matemático do MIT. Os artigos ainda não apareceram em um periódico científico, e os matemáticos ainda não chegaram a um consenso geral. [4][7][10]

### O que diz a conjectura de Birch e Swinnerton-Dyer em termos simples?

Ela prevê que uma função auxiliar chamada função L informa se uma equação de curva elíptica tem uma quantidade finita ou infinita de soluções fracionárias. Uma versão mais forte também prevê o primeiro valor não nulo da função. [1][2][11]

### Quem verificou a demonstração da OpenAI para a conjectura de Birch e Swinnerton-Dyer?

O matemático do MIT Andrew V. Sutherland verificou de forma independente os arquivos de demonstração em Lean da OpenAI em máquinas isoladas. Sua página de 24 de dezembro registrou 48 de 48 verificações aprovadas para a demonstração do posto, e sua atualização de 29 de dezembro registrou 88 de 88 aprovadas para o lançamento da fórmula completa. [7][8]

### A OpenAI receberá o prêmio de US$ 1 milhão pela conjectura de Birch e Swinnerton-Dyer?

Nenhum prêmio foi concedido até 29 de dezembro de 2026. As regras do instituto Clay exigem publicação, um período de espera de dois anos e ampla aceitação pelos matemáticos, e o presidente do Clay, Martin Bridson, afirmou que a elegibilidade de soluções por IA ao prêmio é incerta. [3][9]

### Qual é a diferença entre os artigos de 19 de dezembro e de 25 de dezembro da OpenAI sobre a conjectura de Birch e Swinnerton-Dyer?

O lote de 19 de dezembro contém quatro artigos que abordam a parte do posto da conjectura para curvas elípticas sobre frações. O lote datado de 25 de dezembro (publicado em 27 de dezembro) contém oito artigos que reivindicam a fórmula completa mais ampla para variedades abelianas sobre corpos de números. [5][6][10]

### O que ainda precisa acontecer antes que uma demonstração da conjectura de Birch e Swinnerton-Dyer seja aceita?

Os matemáticos devem verificar se os enunciados em Lean validados por computador correspondem fielmente às afirmações nos artigos e examinar os argumentos destinados a leitores humanos. O trabalho também precisa ser publicado em um veículo qualificado e resistir a pelo menos dois anos de escrutínio. [3][4][7]

## Frases citáveis

- O Clay Mathematics Institute selecionou a conjectura de Birch e Swinnerton-Dyer em 2000 como um dos sete Problemas do Prêmio do Milênio de US$ 1 milhão. [1][4]
- A OpenAI lançou quatro artigos em 19 de dezembro de 2026, reivindicando a parte do posto da conjectura, e publicou em 27 de dezembro oito artigos datados de 25 de dezembro reivindicando a fórmula completa. [5][6][10]
- O matemático do MIT Andrew V. Sutherland informou a aprovação de 48 de 48 verificações em Lean em 24 de dezembro de 2026 para o lançamento sobre o posto. [8]
- Em 29 de dezembro de 2026 (06:46 UTC), Sutherland informou a aprovação de 88 de 88 verificações em Lean para o lançamento da fórmula completa, incluindo nove que usaram duas pequenas correções dos autores. [7]
- Sutherland observou que a verificação por máquina, por si só, não confirma que os enunciados formalizados correspondam às afirmações nos artigos. [7]
- Em 23 de dezembro de 2026, o Clay Mathematics Institute afirmou que o caminho entre o anúncio e uma compreensão humana rigorosa será árduo. [4]
- Pelas regras do instituto Clay, a avaliação para o prêmio exige publicação qualificada, espera de dois anos e aceitação geral pela comunidade matemática global. [3]

## Linha do tempo

- 2000: O Clay Mathematics Institute nomeia a conjectura um dos sete Problemas do Prêmio do Milênio de US$ 1 milhão. [1][4]
- 2026-12-19: A OpenAI lança quatro preprints e arquivos em Lean reivindicando uma demonstração da parte do posto da conjectura. [5][9]
- 2026-12-23: O Clay Mathematics Institute publica uma atualização registrando o anúncio e a árdua revisão humana pela frente. [4]
- 2026-12-24: O matemático do MIT Andrew V. Sutherland informa a aprovação de 48 de 48 verificações em Lean para o lançamento de 19 de dezembro. [8]
- 2026-12-27: A OpenAI carrega oito manuscritos datados de 25 de dezembro reivindicando a fórmula completa para variedades abelianas sobre corpos de números. [6][10]
- 2026-12-29: Sutherland atualiza sua página de verificação no MIT mostrando todas as 88 de 88 verificações em Lean aprovadas às 06:46 UTC. [7]

## Fontes

1. Birch and Swinnerton-Dyer Conjecture. Clay Mathematics Institute. https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/ (verificado 2026-12-29; tier 2: academic or news)
2. The Birch and Swinnerton-Dyer Conjecture (Andrew Wiles). Clay Mathematics Institute. https://www.claymath.org/wp-content/uploads/2022/05/birchswin.pdf (verificado 2026-12-29; tier 2: academic or news)
3. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (verificado 2026-12-29; tier 2: academic or news)
4. Millennium Prize Problems Update. Clay Mathematics Institute. publicado 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (verificado 2026-12-29; tier 2: academic or news)
5. History (openai/math). OpenAI. https://github.com/openai/math/blob/main/history.md (verificado 2026-12-29; tier 3: official site)
6. The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields. OpenAI. publicado 2026-12-25. https://github.com/openai/math/blob/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026/README.md (verificado 2026-12-29; tier 3: official site)
7. Verification files for Lean proofs of the Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields and related results. Andrew V. Sutherland, MIT. publicado 2026-12-29. https://math.mit.edu/~drew/full-bsd/ (verificado 2026-12-29; tier 2: academic or news)
8. Verification files for Lean proofs of the weak Birch and Swinnerton-Dyer conjecture and related results. Andrew V. Sutherland, MIT. publicado 2026-12-24. https://math.mit.edu/~drew/openai-bsd/index.html (verificado 2026-12-29; tier 2: academic or news)
9. OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics. The Verge. publicado 2026-12-20. https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem (verificado 2026-12-29; tier 2: academic or news)
10. OpenAI Claims the Full Birch and Swinnerton-Dyer Formula, and Mathematicians Must Now Test It. Latin Times. publicado 2026-12-28. https://www.latintimes.com/openai-claims-full-birch-swinnerton-dyer-proof-603553 (verificado 2026-12-29; tier 2: academic or news)
11. OpenAI says its AI proved the Birch and Swinnerton-Dyer rank conjecture. TNW. publicado 2026-12-20. https://thenextweb.com/news/openai-birch-swinnerton-dyer-rank-conjecture-proof (verificado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Conjectura de Birch e Swinnerton-Dyer." Versão abb3c286, 2026-12-29. https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture
---

Canonical page: [https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture)
