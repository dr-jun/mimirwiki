---
title: "Conjectura de Poincaré diferenciável em dimensão quatro"
subtitle: "Uma questão sobre esferas quadridimensionais que permaneceu em aberto por décadas e foi demonstrada falsa em dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture
language: pt
page_class: concept
revision_sha256: b4f6785aa274a95a952cbdfe7a8a666ca3f5ada52845a451f4af891025c18bd9
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 13
alternates:
  md: https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture.md
  txt: https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture.txt
  json: https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture.json
  jsonld: https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/smooth-four-dimensional-poincare-conjecture
  ko: https://mimirwiki.com/ko/wiki/smooth-four-dimensional-poincare-conjecture
  ja: https://mimirwiki.com/ja/wiki/smooth-four-dimensional-poincare-conjecture
  zh: https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture
  es: https://mimirwiki.com/es/wiki/smooth-four-dimensional-poincare-conjecture
  de: https://mimirwiki.com/de/wiki/smooth-four-dimensional-poincare-conjecture
  fr: https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture
  ru: https://mimirwiki.com/ru/wiki/smooth-four-dimensional-poincare-conjecture
  it: https://mimirwiki.com/it/wiki/smooth-four-dimensional-poincare-conjecture
  hi: https://mimirwiki.com/hi/wiki/smooth-four-dimensional-poincare-conjecture
  ar: https://mimirwiki.com/ar/wiki/smooth-four-dimensional-poincare-conjecture
---

> Canonical page: [https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture](https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture)

# Conjectura de Poincaré diferenciável em dimensão quatro

> A conjectura de Poincaré diferenciável em dimensão quatro (SPC4) é falsa. Ela afirmava que toda forma quadridimensional diferenciável que passa no teste básico de ser uma esfera é a 4-esfera padrão, mesmo sem permitir vincos na comparação. A OpenAI divulgou uma demonstração verificada por computador de um contraexemplo em 4 de dezembro de 2026. Uma segunda, produzida por Levent Alpöge na Anthropic com uma versão interna do Claude, foi publicada em 7 de dezembro. Andrew V. Sutherland, do MIT, reconstruiu ambas as demonstrações, que passaram nas verificações até 8 de dezembro, confirmando que existe pelo menos uma 4-esfera exótica. A existência de infinitas delas não havia sido totalmente verificada até 10 de dezembro de 2026. A versão topológica mais flexível, provada por Michael Freedman em 1982, continua verdadeira.

A conjectura de Poincaré diferenciável em dimensão quatro (SPC4, também escrita S4PC) afirma que toda forma quadridimensional diferenciável (suave) que conta como uma esfera no sentido básico da topologia é idêntica à 4-esfera padrão mesmo sob a comparação mais estrita, que não permite vincos. A conjectura é falsa. Em dezembro de 2026, duas demonstrações independentes verificadas por computador, uma divulgada pela OpenAI em 4 de dezembro e outra elaborada na Anthropic e publicada em 7 de dezembro, mostraram que existe um contraexemplo, e Andrew V. Sutherland, do MIT, reconstruiu e verificou ambas até 8 de dezembro. Tal contraexemplo é chamado de 4-esfera exótica. Uma afirmação adicional, de que existem infinitas delas, ainda não havia sido totalmente verificada até 10 de dezembro de 2026.

**Também conhecido como:** SPC4, S4PC, Conjectura de Poincaré 4D diferenciável, Conjectura de Poincaré suave em dimensão quatro

## Fatos principais

- **A conjectura é verdadeira?:** Não, existe pelo menos um contraexemplo (em 2026-12-08) [1]
- **Nome de um contraexemplo:** 4-esfera exótica [2]
- **Demonstrações verificadas por computador:** OpenAI (4 de dezembro de 2026) e Levent Alpöge na Anthropic (publicada em 7 de dezembro de 2026) [1]
- **Verificação independente:** Andrew V. Sutherland, MIT (8 de dezembro de 2026) [1]
- **Ainda não totalmente verificado:** Que existem infinitas 4-esferas exóticas (em 2026-12-10) [2]
- **Versão topológica:** Verdadeira, demonstrada por Michael Freedman em 1982 [2]

## Dados básicos

- **Área:** Topologia geométrica [7]
- **Abreviações:** SPC4, S4PC [8]
- **Resposta:** Falsa (em 2026-12-27) [1]
- **Versão topológica:** Verdadeira (Michael Freedman, 1982) [2]
- **Primeira demonstração divulgada:** 4 de dezembro de 2026, OpenAI [3]
- **Segunda demonstração divulgada:** 7 de dezembro de 2026, Levent Alpöge (Anthropic), publicada por Ciprian Manolescu [6]
- **Terceira demonstração divulgada:** 12 de dezembro de 2026, OpenAI, por um caminho baseado na homologia de Khovanov [9]
- **Verificação independente:** Andrew V. Sutherland (MIT), duas primeiras demonstrações [1]
- **Linguagem de demonstração:** Lean 4 [1]
- **Problema em aberto relacionado:** Conjectura de Schoenflies diferenciável em dimensão quatro [8]

## O que diz a conjectura de Poincaré diferenciável em dimensão quatro

A conjectura de Poincaré diferenciável em dimensão quatro afirma que uma forma quadridimensional diferenciável (suave) que passa no teste básico para ser uma esfera é sempre a 4-esfera padrão.[7][8] Uma 4-esfera é a superfície de uma bola pentadimensional, da mesma maneira que a superfície de uma bola comum é uma 2-esfera.[2]

Os matemáticos comparam formas por dois critérios. Pelo critério mais flexível, chamado de homeomorfismo, duas formas são iguais se uma puder ser esticada e dobrada até assumir o formato da outra, sendo permitidos vincos. Pelo critério mais estrito, chamado de difeomorfismo, a transformação precisa ser suave, sem vincos nem dobras bruscas.[2] O teste básico para uma esfera pergunta apenas se todo laço e toda esfera de dimensão superior dentro da forma podem encolher até um ponto do mesmo modo que ocorre em uma esfera. Uma forma que passa nesse teste é chamada de esfera de homotopia.[2][8]

Uma forma diferenciável que é uma 4-esfera pelo critério mais flexível, mas difere da esfera padrão pelo critério mais estrito, é uma **4-esfera exótica**.[2][12] Em um artigo de 2009, Michael Freedman, Robert Gompf, Kim Morrison e Kevin Walker chamaram a conjectura de "o último sobrevivente" ("last man standing") entre os grandes problemas da topologia geométrica clássica.[7]

## A conjectura de Poincaré em cada dimensão

A resposta para a conjectura de Poincaré depende da dimensão e do critério utilizado. Pelo critério topológico, mais flexível, ela é verdadeira em todas as dimensões. Pelo critério diferenciável (suave), a resposta muda de uma dimensão para outra.[8]

| Dimensão | Versão topológica | Versão diferenciável | Resolvida por | Fonte |
| --- | --- | --- | --- | --- |
| 1 e 2 | Verdadeira | Verdadeira | Resultados clássicos | [8] |
| 3 | Verdadeira | Verdadeira | Grigori Perelman, 2002 e 2003 | [8][13] |
| 4 | Verdadeira | Falsa | Michael Freedman, 1982 (topológica); contraexemplos de dezembro de 2026 (diferenciável) | [1][2] |
| 5 e superiores | Verdadeira | Depende da dimensão | Stephen Smale, década de 1960 (topológica); John Milnor, 1956 (primeiras esferas exóticas, em dimensão 7) | [2][8][12] |

Na dimensão 7 existem 28 esferas diferenciáveis, contando a padrão e contando imagens especulares separadamente.[2][8] Entre as dimensões ímpares acima de 4, a versão diferenciável é verdadeira apenas nas dimensões 5 e 61, um resultado concluído por Wang e Xu em 2017.[8]

## As duas demonstrações verificadas por computador de dezembro de 2026

Duas demonstrações de que a conjectura de Poincaré diferenciável em dimensão quatro é falsa foram divulgadas com três dias de diferença em dezembro de 2026. Ambas foram escritas em Lean, uma linguagem na qual um computador verifica cada passo de uma demonstração.[1]

Em 4 de dezembro, a OpenAI adicionou seis manuscritos ao seu repositório público `openai/math`, juntamente com uma demonstração em Lean de que existe uma 4-esfera exótica.[3] Um modelo interno não nomeado da OpenAI os produziu.[5] Os manuscritos descrevem duas maneiras de construir 4-esferas exóticas. Uma utiliza a homologia de Khovanov, uma ferramenta do estudo de nós, e a outra utiliza equações de monopolos, provenientes da física.[2][3][7] A demonstração em Lean utiliza uma contagem de monopolos e difere dos argumentos presentes nos manuscritos.[4]

Em 7 de dezembro, Ciprian Manolescu, matemático de Stanford, publicou uma segunda demonstração em Lean. Levent Alpöge a havia produzido na Anthropic com uma versão interna do modelo de IA da empresa, o Claude.[6] Ela também utiliza monopolos, mas constrói a 4-esfera exótica de uma maneira diferente. O grupo que a publicou escreveu: "Ainda não afirmamos compreender estes documentos", referindo-se aos dois artigos explicativos que acompanhavam o código, os quais também foram produzidos com o Claude.[6]

|  | OpenAI | Anthropic |
| --- | --- | --- |
| Divulgação | 4 de dezembro de 2026[3] | 7 de dezembro de 2026[1] |
| Produzida por | Um modelo interno não nomeado[5] | Levent Alpöge, com uma versão interna do Claude[6] |
| Repositório | `github.com/openai/math`[1] | `github.com/manolesc/ExoticFourSphere`[1] |
| Grupo de simetria nas equações de monopolos | `SU(2)^4`[6] | `SU(2) × SU(2) × U(1) × U(1)`[6] |
| Tamanho | 2.545 módulos, 417.326 linhas[1] | 6.421 módulos, 722.721 linhas[1] |
| Verificação por Andrew V. Sutherland | Aprovada[1] | Aprovada[1] |

Em 12 de dezembro, a OpenAI divulgou outra demonstração em Lean de que existe uma 4-esfera exótica, desta vez por um caminho baseado na homologia de Khovanov, segundo Qiuyu Ren, matemático de Stanford que trabalha com esse método.[9][10]

## O que foi confirmado e o que não foi

Está confirmado que existe pelo menos uma 4-esfera exótica, o que torna falsa a conjectura de Poincaré diferenciável em dimensão quatro.[1][2] Andrew V. Sutherland, matemático do MIT, reconstruiu as demonstrações de 4 e 7 de dezembro a partir de seus códigos e executou vários programas verificadores independentes em cada uma. Ambas foram aprovadas e ambas dependem apenas dos três axiomas padrão do Lean, as premissas básicas que o sistema aceita sem demonstração.[1] As duas demonstrações não compartilham código, e Sutherland mostrou que as proposições que elas demonstram são equivalentes.[1] A página com os resultados foi atualizada pela última vez em 8 de dezembro, portanto não abrange a demonstração de 12 de dezembro.[1][9]

Ren escreveu em 5 de dezembro que o enunciado no arquivo Lean da OpenAI parecia correto e declarou: "Estou convencido de que existe uma refutação da S4PC".[8] A Scientific American noticiou em 10 de dezembro que havia sido confirmado de forma independente que a conjectura falha em quatro dimensões. "É o fim de uma era", disse Ian Agol, da Universidade da Califórnia em Berkeley, à revista.[2]

Outras afirmações e questões não foram resolvidas por essas verificações.

- **Infinitas 4-esferas exóticas**: Os manuscritos da OpenAI afirmam que existem infinitas delas. A Scientific American informou em 10 de dezembro que isso ainda não havia sido totalmente verificado.[2][3]
- **O restante dos manuscritos**: A OpenAI os descreve como dados brutos de pesquisa, e não como artigos finalizados, e afirma que resultados sem uma demonstração em Lean podem conter problemas.[5]
- **A conjectura de Schoenflies diferenciável em dimensão quatro**: Ela afirma que nenhuma 4-esfera exótica da qual se removeu uma pequena bola cabe dentro da 4-esfera padrão. Ren a descreveu como ainda em aberto.[8]

## Tentativas anteriores e trabalhos posteriores sobre 4-esferas exóticas

Os matemáticos procuraram uma 4-esfera exótica por décadas antes de dezembro de 2026 sem encontrar nenhuma.[2][7] Em 2009, Freedman, Gompf, Morrison e Walker propuseram testar uma família de candidatas, as esferas de Cappell-Shaneson, usando uma grandeza derivada da homologia de Khovanov. Seis dias após a publicação do artigo, Selman Akbulut publicou uma demonstração de que todas as candidatas que eles planejavam estudar eram esferas padrão.[7]

A demonstração da OpenAI dependia de parte do teorema de Freedman de 1982, sobre o qual alguns matemáticos tinham ressalvas.[2] O código em Lean demonstra o caso desse teorema aplicável a formas diferenciáveis, de modo que esse caso agora também foi verificado por computador.[1][2]

Anar Akhmedov e B. Doug Park usaram a 4-esfera exótica da demonstração em Lean da OpenAI para construir uma versão exótica do plano projetivo complexo, outro espaço quadridimensional padrão. Eles publicaram a pré-publicação (preprint) pela primeira vez em 5 de dezembro de 2026 e a revisaram em 22 de dezembro.[11]

## Perguntas frequentes

### A conjectura de Poincaré diferenciável em dimensão quatro é verdadeira ou falsa?

É falsa. Duas demonstrações verificadas por computador, divulgadas em 4 e 7 de dezembro de 2026, mostram cada uma que existe uma 4-esfera exótica, e Andrew V. Sutherland, do MIT, reconstruiu e verificou ambas até 8 de dezembro. [1][2]

### Quem refutou a conjectura de Poincaré diferenciável em dimensão quatro?

A OpenAI divulgou a primeira demonstração em 4 de dezembro de 2026. Um modelo interno não nomeado da OpenAI a produziu. Levent Alpöge produziu uma segunda demonstração na Anthropic com uma versão interna do Claude, e Ciprian Manolescu, de Stanford, a publicou em 7 de dezembro de 2026. [1][3][5][6]

### A refutação foi verificada?

A existência de um contraexemplo foi verificada, mas algumas afirmações mais amplas não foram. As verificações de Andrew V. Sutherland abrangem as demonstrações de 4 e 7 de dezembro de 2026. A afirmação sobre a existência de infinitas 4-esferas exóticas não havia sido totalmente verificada até 10 de dezembro de 2026, e a OpenAI afirma que resultados sem uma demonstração em Lean podem conter problemas. [1][2][5]

### Quantas 4-esferas exóticas existem?

Pelo menos uma. Os manuscritos da OpenAI afirmam que existem infinitas, mas a Scientific American noticiou em 10 de dezembro de 2026 que isso ainda não havia sido totalmente verificado. Na dimensão 7, em comparação, existem 28 esferas diferenciáveis, contando a padrão. [1][2][3][8]

### Este é o mesmo problema dos Problemas do Prêmio do Milênio?

Não. O Problema do Prêmio do Milênio (Millennium Prize) do Clay Mathematics Institute é a questão original na dimensão 3, que Grigori Perelman resolveu em pré-publicações divulgadas em 2002 e 2003. Perelman recusou o prêmio de 1 milhão de dólares em 2010. [2][13]

### O teorema de Michael Freedman de 1982 continua verdadeiro?

Sim. Ele utiliza o critério mais flexível, que permite vincos, e por esse critério a conjectura de Poincaré em dimensão quatro é verdadeira. As demonstrações de dezembro de 2026 dizem respeito apenas ao critério diferenciável (suave). O código em Lean da OpenAI também demonstra o caso do teorema de Freedman que se aplica a formas diferenciáveis. [1][2][8]

## Frases citáveis

- A conjectura de Poincaré diferenciável em dimensão quatro é falsa: existe pelo menos uma 4-esfera exótica. [1][2]
- A OpenAI divulgou seis manuscritos e uma demonstração em Lean de que existe uma 4-esfera exótica em 4 de dezembro de 2026. Um modelo interno não nomeado os produziu. [3][5]
- Ciprian Manolescu publicou uma segunda demonstração em Lean em 7 de dezembro de 2026. Levent Alpöge a produziu na Anthropic com uma versão interna do Claude. [1][6]
- Andrew V. Sutherland, do MIT, reconstruiu ambas as demonstrações e informou até 8 de dezembro de 2026 que elas não compartilham código, dependem apenas dos três axiomas padrão do Lean e demonstram proposições equivalentes. [1]
- A afirmação de que existem infinitas 4-esferas exóticas não havia sido totalmente verificada até 10 de dezembro de 2026. [2]
- Michael Freedman demonstrou a versão topológica da conjectura de Poincaré em dimensão quatro em 1982, e ela continua verdadeira. [2][8]
- A conjectura de Schoenflies diferenciável em dimensão quatro continuava em aberto após a OpenAI divulgar sua demonstração em dezembro de 2026. [8]

## Linha do tempo

- 1956: John Milnor encontra esferas exóticas na dimensão 7. [2][12]
- 1982: Michael Freedman demonstra a versão topológica na dimensão 4. [2]
- 2003: Grigori Perelman conclui a demonstração na dimensão 3. [2][13]
- 2009-06-28: Freedman, Gompf, Morrison e Walker publicam um artigo sobre o teste de candidatas a 4-esferas exóticas. [7]
- 2026-12-04: A OpenAI divulga seis manuscritos e uma demonstração em Lean de que existe uma 4-esfera exótica. [3]
- 2026-12-07: Ciprian Manolescu publica a demonstração em Lean que Levent Alpöge produziu na Anthropic. [1][6]
- 2026-12-08: Andrew V. Sutherland conclui a verificação de ambas as demonstrações. [1]
- 2026-12-10: A Scientific American informa que foi confirmado de modo independente que a conjectura falha na dimensão 4. [2]
- 2026-12-12: A OpenAI divulga uma demonstração em Lean por um caminho baseado na homologia de Khovanov. [9]

## Fontes

1. Verification files for two Lean proofs that the smooth Poincaré conjecture fails in dimension four. Andrew V. Sutherland (MIT). publicado 2026-12-08. https://math.mit.edu/~drew/exotic4sphere/ (verificado 2026-12-27; tier 2: academic or news)
2. Last big question in topology solved by AI through infinite hordes of exotic spheres. Scientific American. publicado 2026-12-10. https://www.scientificamerican.com/article/last-big-question-in-topology-solved-by-ai-through-infinite-hordes-of-exotic-spheres/ (verificado 2026-12-27; tier 2: academic or news)
3. openai/math history.md. OpenAI (GitHub). publicado 2026-12-04. https://raw.githubusercontent.com/openai/math/main/history.md (verificado 2026-12-27; tier 3: official site)
4. Exotic four-spheres and the smooth Poincaré conjecture. OpenAI (GitHub). publicado 2026-12-04. https://raw.githubusercontent.com/openai/math/main/lean/docs/381.md (verificado 2026-12-27; tier 3: official site)
5. Readme. OpenAI (GitHub). https://raw.githubusercontent.com/openai/math/main/README.md (verificado 2026-12-27; tier 3: official site)
6. manolesc/ExoticFourSphere. Ciprian Manolescu (GitHub). publicado 2026-12-07. https://github.com/manolesc/ExoticFourSphere (verificado 2026-12-27; tier 3: official site)
7. Man and machine thinking about the smooth 4-dimensional Poincaré conjecture. arXiv (Quantum Topology 1, 2010). publicado 2009-06-28. https://arxiv.org/abs/0906.5177 (verificado 2026-12-27; tier 2: academic or news)
8. Diary 1: Initial thoughts | Qiuyu Ren. Qiuyu Ren (Stanford University). publicado 2026-12-05. https://web.stanford.edu/~qren18/blog/s4pc/2026-12-05-initial-thoughts.html (verificado 2026-12-27; tier 2: academic or news)
9. Diary 5: The thickened torus category | Qiuyu Ren. Qiuyu Ren (Stanford University). publicado 2026-12-14. https://web.stanford.edu/~qren18/blog/s4pc/2026-12-14-the-thickened-torus-category.html (verificado 2026-12-27; tier 2: academic or news)
10. SmoothPoincareClearing.lean. OpenAI (GitHub). https://raw.githubusercontent.com/openai/math/main/lean/OAI/Geometry/SmoothPoincareClearing.lean (verificado 2026-12-27; tier 3: official site)
11. [2612.08655] Homotopy four-spheres, projective planes and circle surgery. arXiv (preprint). publicado 2026-12-05. https://arxiv.org/abs/2612.08655 (verificado 2026-12-27; tier 2: academic or news)
12. Exotic Sphere. Wolfram MathWorld. publicado 2026-12-22. https://mathworld.wolfram.com/ExoticSphere.html (verificado 2026-12-27; tier 2: academic or news)
13. Poincaré Conjecture - Clay Mathematics Institute. Clay Mathematics Institute. https://www.claymath.org/millennium/poincare-conjecture/ (verificado 2026-12-27; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Conjectura de Poincaré diferenciável em dimensão quatro." Versão b4f6785a, 2026-12-27. https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture
---

Canonical page: [https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture](https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture)
