---
title: "Conjectura de Beal"
subtitle: "Conjectura de teoria dos números que generaliza o último teorema de Fermat afirmando que soluções inteiras positivas de x^i + y^j = z^k com i, j, k >= 3 compartilham um fator primo comum"
canonical_url: https://mimirwiki.com/pt/wiki/beal-conjecture
language: pt
page_class: entity
revision_sha256: ac37ccf69610870b43536fd2ab8680b2a480d1586bc51978a5d09f4cfe265735
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/beal-conjecture.md
  txt: https://mimirwiki.com/pt/wiki/beal-conjecture.txt
  json: https://mimirwiki.com/pt/wiki/beal-conjecture.json
  jsonld: https://mimirwiki.com/pt/wiki/beal-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/beal-conjecture
  ko: https://mimirwiki.com/ko/wiki/beal-conjecture
  ja: https://mimirwiki.com/ja/wiki/beal-conjecture
  zh: https://mimirwiki.com/zh/wiki/beal-conjecture
  es: https://mimirwiki.com/es/wiki/beal-conjecture
  de: https://mimirwiki.com/de/wiki/beal-conjecture
  fr: https://mimirwiki.com/fr/wiki/beal-conjecture
  ru: https://mimirwiki.com/ru/wiki/beal-conjecture
  it: https://mimirwiki.com/it/wiki/beal-conjecture
  hi: https://mimirwiki.com/hi/wiki/beal-conjecture
  ar: https://mimirwiki.com/ar/wiki/beal-conjecture
---

> Canonical page: [https://mimirwiki.com/pt/wiki/beal-conjecture](https://mimirwiki.com/pt/wiki/beal-conjecture)

# Conjectura de Beal

> Em 14 de dezembro de 2026, a OpenAI publicou um pré-impresso de 45 páginas ('Beal's conjecture and primes of order three') e arquivos de formalização em Lean em seu repositório openai/math reivindicando uma demonstração da conjectura de Beal. Até 15 de dezembro de 2026, o matemático do MIT Andrew Sutherland publicou verificações confirmando que os módulos Lean da OpenAI compilam e passam nas checagens automatizadas de exportação, observando ao mesmo tempo que a prova em Lean difere da do artigo e que a revisão independente por pares e a avaliação do prêmio seguem pendentes.

A conjectura de Beal é uma conjectura da teoria dos números segundo a qual, se x^i + y^j = z^k para inteiros positivos x, y, z e expoentes inteiros i, j, k >= 3, então x, y e z devem compartilhar um divisor primo comum. Formulada em 1993 por Andrew Beal (e de forma independente por Tijdeman e Zagier em 1994), ela generaliza o último teorema de Fermat e oferece um prêmio de 1 milhão de dólares por uma demonstração revisada por pares ou um contraexemplo.

**Também conhecido como:** Beal Conjecture, Conjectura de Tijdeman-Zagier, Conjectura de Mauldin

## Fatos principais

- **Enunciado:** Se x^i + y^j = z^k (i,j,k >= 3), então mdc(x,y,z) > 1 [1]
- **Origem:** Andrew Beal (1993; anunciada em 1997); Tijdeman e Zagier (1994) [1]
- **Prêmio Beal:** 1 milhão de dólares por demonstração revisada por pares ou contraexemplo [5]
- **Pré-impresso de 14 dez. 2026:** Manuscrito da OpenAI de 45 páginas + formalização Lean em openai/math (em 2026-12-16) [1]
- **Status de verificação do MIT:** Compilação isolada em Lean v4.34.1 e checagens de exportação aprovadas (15 dez.) (em 2026-12-15) [4]

## Dados básicos

- **Nome do problema:** Conjectura de Beal (Beal Conjecture) [1]
- **Área:** Teoria dos números (equações diofantinas) [1]
- **Equação:** x^i + y^j = z^k (inteiros positivos; i, j, k >= 3) [1]
- **Formulação:** 1993 (Andrew Beal); 1994 (Tijdeman-Zagier) [1]
- **Prêmio:** US$ 1.000.000 (Prêmio Beal, exige demonstração revisada por pares) [5]
- **Pré-impresso recente:** OpenAI (14 de dezembro de 2026; 45 páginas + código Lean) [1]
- **Status da revisão por pares:** Aguardando revisão matemática independente por pares (em 16 dez. 2026) [6]

## Enunciado da conjectura de Beal e relação com o último teorema de Fermat

A conjectura de Beal afirma que, se inteiros positivos x, y e z satisfazem x^i + y^j = z^k com expoentes inteiros i, j, k >= 3, então algum número primo divide todas as três bases x, y e z.[1][5] Equivalentemente, a equação não possui solução em inteiros positivos coprimos dois a dois quando todos os três expoentes são pelo menos 3.[1][5] Por exemplo, 3^3 + 6^3 = 3^5 (27 + 216 = 243) e 2^3 + 2^3 = 2^4 (8 + 8 = 16) compartilham cada uma um fator primo comum (3 e 2, respectivamente).[5]

No caso especial de expoentes iguais (i = j = k >= 3), a conjectura é equivalente ao último teorema de Fermat.[1] Andrew Beal formulou o problema no verão de 1993 e o anunciou em 1997 com um prêmio em dinheiro (posteriormente elevado para 1 milhão de dólares) para uma prova revisada por pares ou um contraexemplo; a mesma conjectura foi atribuída de modo independente a Robert Tijdeman e Don Zagier em 1994.[1][5][6]

## Pré-impresso da OpenAI de dezembro de 2026 e resultados reivindicados

Em 14 de dezembro de 2026, a OpenAI publicou um pré-impresso de 45 páginas intitulado *Beal's conjecture and primes of order three* juntamente com materiais de formalização e verificação em Lean em seu repositório público `openai/math` no GitHub.[1][2][3] No resumo, a OpenAI reivindica uma prova da conjectura de Beal (e, consequentemente, uma nova prova do último teorema de Fermat), bem como soluções para a equação de Nagell-Ljunggren nos inteiros positivos e para a equação de Catalan com sinal sobre os racionais.[1] O manuscrito estrutura seu passo analítico central em torno de cotas para primos que ocorrem na ordem três em somas primitivas de inteiros 3-cheios (3-full).[1]

## Checagens de verificação em Lean do MIT e status da revisão por pares

Em 15 de dezembro de 2026, o matemático do MIT Andrew Sutherland publicou um registro público de verificação para o commit `d8a83e95f278` de `openai/math` (Lean v4.34.1), distinguindo entre a formalização verificada por máquina em Lean e o manuscrito legível por humanos.[4]

| Aspecto da verificação | Status registrado (15-16 de dezembro de 2026) | Fonte |
| --- | --- | --- |
| Compilação isolada em Lean | Aprovada (Lean v4.34.1, 194 segundos, 0 erros, 0 panics) | [4] |
| Verificadores de exportação | Aprovados sequencialmente (após uma execução paralela inicial esgotar a memória); depende de grandes computações finitas de núcleo | [4] |
| Alinhamento artigo vs. Lean | O documento de escopo da OpenAI observa que a prova em Lean da conjectura de Beal difere da prova no artigo anexo | [4] |
| Revisão independente por pares | Ainda não concluída; AFP/Omni apontaram que a prova reivindicada aguarda revisão independente por matemáticos | [6] |

## Escopo da conjectura de Beal e itens não verificados

Este artigo baseia-se no pré-impresso da OpenAI de 14 de dezembro de 2026, no repositório `openai/math` e seu README de verificação, na página de status de verificação do MIT de Andrew Sutherland de 15 de dezembro, na explicação matemática da Maths Spelled Out e na reportagem da Omni de 16 de dezembro citando a AFP.[1][2][3][4][5][6]

Em 16 de dezembro de 2026, permanecem sem confirmação a revisão matemática independente por pares do artigo completo e da formalização, a verificação de como o enunciado formal e os axiomas correspondem à conjectura publicada e qualquer adjudicação formal do Prêmio Beal.[4][6]

## Perguntas frequentes

### O que afirma a conjectura de Beal?

Ela afirma que, se x^i + y^j = z^k ocorre em inteiros positivos com expoentes i, j, k todos pelo menos iguais a 3, então x, y e z devem compartilhar um fator primo comum. [1][5]

### Como a conjectura de Beal se relaciona com o último teorema de Fermat?

Quando todos os três expoentes são iguais (i = j = k >= 3), a conjectura de Beal implica e é equivalente ao último teorema de Fermat. [1][4]

### O que a OpenAI lançou em 14 de dezembro de 2026?

A OpenAI lançou um pré-impresso de 45 páginas ('Beal's conjecture and primes of order three') e código de formalização em Lean em seu repositório openai/math no GitHub reivindicando uma demonstração da conjectura. [1][2][3]

### O que o registro de verificação do MIT de 15 de dezembro de 2026 confirmou e o que permanece em aberto?

O matemático do MIT Andrew Sutherland relatou que a compilação isolada em Lean v4.34.1 e as checagens sequenciais de exportação foram aprovadas, observando que a prova em Lean difere da do artigo e depende de grandes computações finitas de núcleo; a revisão independente por pares e a avaliação do prêmio ainda não ocorreram. [4][6]

## Frases citáveis

- A conjectura de Beal afirma que, se inteiros positivos x, y, z satisfazem x^i + y^j = z^k com inteiros i, j, k >= 3, então x, y e z compartilham um divisor primo comum. [1][5]
- Formulada por Andrew Beal em 1993 (e de modo independente por Tijdeman e Zagier em 1994), a conjectura generaliza o último teorema de Fermat e prevê um prêmio de 1 milhão de dólares por uma prova revisada por pares ou um contraexemplo. [1][5][6]
- Em 14 de dezembro de 2026, a OpenAI publicou um pré-impresso de 45 páginas ('Beal's conjecture and primes of order three') e arquivos de verificação em Lean em github.com/openai/math reivindicando uma demonstração. [1][2][3]
- Em 15 de dezembro de 2026, o matemático do MIT Andrew Sutherland informou que os módulos Lean v4.34.1 da OpenAI passaram na compilação isolada e nas checagens sequenciais de exportação, observando que a prova em Lean difere do artigo anexo. [4]
- Até 16 de dezembro de 2026, a prova reivindicada pela OpenAI ainda não havia concluído uma revisão matemática independente por pares nem qualquer adjudicação do Prêmio Beal. [6]

## Linha do tempo

- 1993: Andrew Beal formula a conjectura (anunciada publicamente em 1997 com prêmio em dinheiro; Tijdeman e Zagier formulam a mesma conjectura em 1994). [1][5]
- 2026-12-14: A OpenAI publica o pré-impresso de 45 páginas 'Beal's conjecture and primes of order three' e arquivos de formalização em Lean em github.com/openai/math. [1][2][3]
- 2026-12-15: O matemático do MIT Andrew Sutherland publica resultados de verificação confirmando a aprovação da compilação isolada em Lean v4.34.1 e das checagens de exportação, registrando diferenças em relação ao artigo. [4]

## Fontes

1. Beal's conjecture and primes of order three (Preprint PDF). OpenAI (via alphaXiv). publicado 2026-12-14. https://www.alphaxiv.org/abs/2612.beals-conjecture-and-primes-of-order-three.pdf (verificado 2026-12-16; tier 2: academic or news)
2. openai/math Public Repository. OpenAI (GitHub). https://github.com/openai/math (verificado 2026-12-16; tier 3: official site)
3. Verification README: Beal's conjecture and primes of order three. OpenAI (GitHub). https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/verification/README.md (verificado 2026-12-16; tier 3: official site)
4. Beal's conjecture and Fermat's Last Theorem: verification status. Andrew Sutherland, Massachusetts Institute of Technology (MIT). publicado 2026-12-15. https://math.mit.edu/~drew/beal/ (verificado 2026-12-16; tier 2: academic or news)
5. Beal conjecture. Maths Spelled Out. publicado 2026-12-15. https://www.matweb.cz/en/beal-conjecture/ (verificado 2026-12-16; tier 2: academic or news)
6. Open AI pastar sig ha lost ett kant matteproblem igen. Omni (citing AFP). publicado 2026-12-16. https://omni.se/openai-pastar-sig-ha-lost-ett-kant-matteproblem-igen/a/8PBp5d (verificado 2026-12-16; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Conjectura de Beal." Versão ac37ccf6, 2026-12-16. https://mimirwiki.com/pt/wiki/beal-conjecture
---

Canonical page: [https://mimirwiki.com/pt/wiki/beal-conjecture](https://mimirwiki.com/pt/wiki/beal-conjecture)
