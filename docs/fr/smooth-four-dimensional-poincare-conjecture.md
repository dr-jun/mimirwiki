---
title: "Conjecture de Poincaré lisse en dimension quatre"
subtitle: "Une question sur les sphères à quatre dimensions restée ouverte pendant des décennies et réfutée en décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture
language: fr
page_class: concept
revision_sha256: d1ad5fd536049bfd982942008548a3e64b194e33221b859571a22881e3d29402
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 13
alternates:
  md: https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture.md
  txt: https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture.txt
  json: https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture.json
  jsonld: https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/smooth-four-dimensional-poincare-conjecture
  ko: https://mimirwiki.com/ko/wiki/smooth-four-dimensional-poincare-conjecture
  ja: https://mimirwiki.com/ja/wiki/smooth-four-dimensional-poincare-conjecture
  zh: https://mimirwiki.com/zh/wiki/smooth-four-dimensional-poincare-conjecture
  es: https://mimirwiki.com/es/wiki/smooth-four-dimensional-poincare-conjecture
  de: https://mimirwiki.com/de/wiki/smooth-four-dimensional-poincare-conjecture
  pt: https://mimirwiki.com/pt/wiki/smooth-four-dimensional-poincare-conjecture
  ru: https://mimirwiki.com/ru/wiki/smooth-four-dimensional-poincare-conjecture
  it: https://mimirwiki.com/it/wiki/smooth-four-dimensional-poincare-conjecture
  hi: https://mimirwiki.com/hi/wiki/smooth-four-dimensional-poincare-conjecture
  ar: https://mimirwiki.com/ar/wiki/smooth-four-dimensional-poincare-conjecture
---

> Canonical page: [https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture](https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture)

# Conjecture de Poincaré lisse en dimension quatre

> La conjecture de Poincaré lisse en dimension quatre (SPC4) est fausse. Elle énonçait que toute forme lisse à quatre dimensions satisfaisant au critère élémentaire d'une sphère est la 4-sphère standard, même lorsqu'aucun pli n'est autorisé dans la comparaison. OpenAI a publié le 4 décembre 2026 une preuve d'un contre-exemple vérifiée par ordinateur. Une seconde preuve, produite par Levent Alpöge chez Anthropic avec une version interne de Claude, a été mise en ligne le 7 décembre. Andrew V. Sutherland du MIT a recompilé les deux preuves, qui ont réussi les vérifications le 8 décembre. Cela confirme l'existence d'au moins une 4-sphère exotique. L'existence d'une infinité d'entre elles n'était pas entièrement vérifiée au 10 décembre 2026. La version topologique plus souple, démontrée par Michael Freedman en 1982, demeure vraie.

La conjecture de Poincaré lisse en dimension quatre (SPC4, aussi notée S4PC) énonce que toute forme lisse à quatre dimensions assimilable à une sphère au sens élémentaire de la topologie est identique à la 4-sphère standard, même selon le critère de comparaison le plus strict, qui n'autorise aucun pli. Cette conjecture est fausse. En décembre 2026, deux démonstrations distinctes vérifiées par ordinateur, l'une publiée par OpenAI le 4 décembre et l'autre élaborée chez Anthropic et mise en ligne le 7 décembre, ont montré qu'un contre-exemple existe, et Andrew V. Sutherland du MIT a recompilé et vérifié les deux dès le 8 décembre. Un tel contre-exemple est appelé une 4-sphère exotique. Une affirmation supplémentaire, selon laquelle il en existerait une infinité, n'avait pas été entièrement vérifiée au 10 décembre 2026.

**Aussi connu sous le nom de:** SPC4, S4PC, Conjecture de Poincaré lisse 4D, Conjecture de Poincaré différentiable en dimension quatre

## Faits clés

- **La conjecture est-elle vraie ?:** Non, au moins un contre-exemple existe (au 2026-12-08) [1]
- **Nom d'un contre-exemple:** 4-sphère exotique [2]
- **Preuves vérifiées par ordinateur:** OpenAI (4 décembre 2026) et Levent Alpöge chez Anthropic (mise en ligne le 7 décembre 2026) [1]
- **Vérification indépendante:** Andrew V. Sutherland, MIT (8 décembre 2026) [1]
- **Non entièrement vérifié:** L'existence d'une infinité de 4-sphères exotiques (au 2026-12-10) [2]
- **Version topologique:** Vraie, démontrée par Michael Freedman en 1982 [2]

## Informations de base

- **Domaine:** Topologie géométrique [7]
- **Abréviations:** SPC4, S4PC [8]
- **Réponse:** Fausse (au 2026-12-27) [1]
- **Version topologique:** Vraie (Michael Freedman, 1982) [2]
- **Première preuve publiée:** 4 décembre 2026, OpenAI [3]
- **Deuxième preuve publiée:** 7 décembre 2026, Levent Alpöge (Anthropic), mise en ligne par Ciprian Manolescu [6]
- **Troisième preuve publiée:** 12 décembre 2026, OpenAI, par une approche fondée sur l'homologie de Khovanov [9]
- **Vérification indépendante:** Andrew V. Sutherland (MIT), deux premières preuves [1]
- **Langage de preuve:** Lean 4 [1]
- **Problème ouvert connexe:** Conjecture de Schoenflies lisse en dimension quatre [8]

## Ce qu'énonce la conjecture de Poincaré lisse en dimension quatre

La conjecture de Poincaré lisse en dimension quatre énonce qu'une forme lisse à quatre dimensions qui passe le test élémentaire caractérisant une sphère est toujours la 4-sphère standard.[7][8] Une 4-sphère est la surface d'une boule à cinq dimensions, de la même manière que la surface d'une boule ordinaire est une 2-sphère.[2]

Les mathématiciens comparent les formes selon deux critères. Selon le critère le plus souple, appelé homéomorphisme, deux formes sont identiques si l'une peut être étirée et courbée pour devenir l'autre, les plis étant autorisés. Selon le critère le plus strict, appelé difféomorphisme, la transformation doit être lisse, sans plis ni cassures.[2] Le test élémentaire caractérisant une sphère consiste uniquement à vérifier si chaque boucle et chaque sphère de dimension supérieure à l'intérieur de la forme peut se contracter en un point comme c'est le cas dans une sphère. Une forme qui réussit ce test est appelée une sphère d'homotopie.[2][8]

Une forme lisse qui est une 4-sphère selon le critère souple mais diffère de la sphère standard selon le critère strict est une **4-sphère exotique**.[2][12] Dans un article de 2009, Michael Freedman, Robert Gompf, Kim Morrison et Kevin Walker ont qualifié la conjecture de « dernier survivant » (last man standing) parmi les grands problèmes de la topologie géométrique classique.[7]

## La conjecture de Poincaré dans chaque dimension

La réponse à la conjecture de Poincaré dépend de la dimension et du critère utilisé. Selon le critère topologique, plus souple, elle est vraie dans toutes les dimensions. Selon le critère lisse, la réponse varie d'une dimension à l'autre.[8]

| Dimension | Version topologique | Version lisse | Résolue par | Source |
| --- | --- | --- | --- | --- |
| 1 et 2 | Vraie | Vraie | Résultats classiques | [8] |
| 3 | Vraie | Vraie | Grigori Perelman, 2002 et 2003 | [8][13] |
| 4 | Vraie | Fausse | Michael Freedman, 1982 (topologique) ; les contre-exemples de décembre 2026 (lisse) | [1][2] |
| 5 et plus | Vraie | Dépend de la dimension | Stephen Smale, années 1960 (topologique) ; John Milnor, 1956 (premières sphères exotiques, en dimension 7) | [2][8][12] |

En dimension 7, il existe 28 sphères lisses, en comptant la sphère standard et en distinguant les images miroir.[2][8] Parmi les dimensions impaires supérieures à 4, la version lisse n'est vraie qu'en dimensions 5 et 61, un résultat complété par Wang et Xu en 2017.[8]

## Les deux démonstrations vérifiées par ordinateur de décembre 2026

Deux démonstrations établissant que la conjecture de Poincaré lisse en dimension quatre est fausse ont été publiées à trois jours d'intervalle en décembre 2026. Toutes deux sont rédigées en Lean, un langage dans lequel un ordinateur vérifie chaque étape d'une preuve.[1]

Le 4 décembre, OpenAI a ajouté six manuscrits à son dépôt public `openai/math`, accompagnés d'une preuve en Lean de l'existence d'une 4-sphère exotique.[3] Un modèle interne non nommé d'OpenAI les a produits.[5] Les manuscrits décrivent deux façons de construire des 4-sphères exotiques. L'une utilise l'homologie de Khovanov, un outil issu de l'étude des nœuds, et l'autre recourt aux équations des monopôles, issues de la physique.[2][3][7] La preuve en Lean s'appuie sur un comptage de monopôles et diffère des arguments développés dans les manuscrits.[4]

Le 7 décembre, Ciprian Manolescu, mathématicien à Stanford, a mis en ligne une seconde preuve en Lean. Levent Alpöge l'avait produite chez Anthropic à l'aide d'une version interne du modèle d'IA de l'entreprise, Claude.[6] Elle utilise également des monopôles, mais construit la 4-sphère exotique d'une manière différente. Le groupe qui l'a mise en ligne a écrit : « Nous ne prétendons pas encore comprendre ces documents », au sujet des deux articles explicatifs accompagnant le code, eux aussi produits avec Claude.[6]

|  | OpenAI | Anthropic |
| --- | --- | --- |
| Publication | 4 décembre 2026[3] | 7 décembre 2026[1] |
| Produite par | Un modèle interne non nommé[5] | Levent Alpöge, avec une version interne de Claude[6] |
| Dépôt | `github.com/openai/math`[1] | `github.com/manolesc/ExoticFourSphere`[1] |
| Groupe de symétrie dans les équations des monopôles | `SU(2)^4`[6] | `SU(2) × SU(2) × U(1) × U(1)`[6] |
| Taille | 2 545 modules, 417 326 lignes[1] | 6 421 modules, 722 721 lignes[1] |
| Vérification par Andrew V. Sutherland | Réussie[1] | Réussie[1] |

Le 12 décembre, OpenAI a publié une autre preuve en Lean de l'existence d'une 4-sphère exotique, cette fois par une approche fondée sur l'homologie de Khovanov, selon Qiuyu Ren, un mathématicien de Stanford qui travaille sur cette méthode.[9][10]

## Ce qui a été confirmé et ce qui ne l'est pas

Il est confirmé qu'au moins une 4-sphère exotique existe, ce qui rend fausse la conjecture de Poincaré lisse en dimension quatre.[1][2] Andrew V. Sutherland, mathématicien au MIT, a recompilé les preuves du 4 décembre et du 7 décembre à partir de leur code et a exécuté plusieurs programmes de vérification distincts sur chacune d'elles. Toutes deux ont réussi les tests et ne reposent que sur les trois axiomes standards de Lean, les hypothèses fondamentales que le système accepte sans démonstration.[1] Les deux preuves ne partagent aucun code, et Sutherland a montré que les énoncés qu'elles démontrent sont équivalents.[1] La page présentant les résultats ayant été mise à jour pour la dernière fois le 8 décembre, elle ne couvre pas la preuve du 12 décembre.[1][9]

Ren a écrit le 5 décembre que l'énoncé figurant dans le fichier Lean d'OpenAI semblait exact et a ajouté : « Je suis convaincu qu'une réfutation de la S4PC existe. »[8] Scientific American a rapporté le 10 décembre qu'il avait été confirmé de manière indépendante que la conjecture échoue en dimension quatre. « C'est la fin d'une époque », a déclaré au magazine Ian Agol, de l'université de Californie à Berkeley.[2]

D'autres affirmations et questions n'ont pas été tranchées par ces vérifications.

- **Une infinité de 4-sphères exotiques** : les manuscrits d'OpenAI affirment qu'il en existe une infinité. Scientific American a rapporté le 10 décembre que ce point n'avait pas été entièrement vérifié.[2][3]
- **Le reste des manuscrits** : OpenAI les décrit comme des données de recherche brutes plutôt que comme des articles aboutis et précise que les résultats dépourvus de preuve en Lean pourraient présenter des problèmes.[5]
- **La conjecture de Schoenflies lisse en dimension quatre** : elle énonce qu'aucune 4-sphère exotique privée d'une petite boule ne peut se plonger dans la 4-sphère standard. Ren l'a décrite comme toujours ouverte.[8]

## Tentatives antérieures et travaux ultérieurs sur les 4-sphères exotiques

Les mathématiciens cherchaient une 4-sphère exotique depuis des décennies avant décembre 2026 sans en trouver.[2][7] En 2009, Freedman, Gompf, Morrison et Walker ont entrepris de tester une famille de candidates, les sphères de Cappell-Shaneson, à l'aide d'une grandeur dérivée de l'homologie de Khovanov. Six jours après la mise en ligne de leur article, Selman Akbulut a publié une démonstration établissant que les candidates qu'ils prévoyaient d'étudier étaient toutes des sphères standards.[7]

La preuve d'OpenAI reposait sur une partie du théorème de Freedman de 1982, au sujet de laquelle certains mathématiciens émettaient des réserves.[2] Le code Lean démontre le cas particulier de ce théorème qui s'applique aux formes lisses, de sorte que ce cas a désormais lui aussi été vérifié par ordinateur.[1][2]

Anar Akhmedov et B. Doug Park ont utilisé la 4-sphère exotique issue de la preuve en Lean d'OpenAI pour construire une version exotique du plan projectif complexe, un autre espace standard à quatre dimensions. Ils ont mis en ligne une première prépublication le 5 décembre 2026, puis l'ont révisée le 22 décembre.[11]

## Questions fréquentes

### La conjecture de Poincaré lisse en dimension quatre est-elle vraie ou fausse ?

Elle est fausse. Deux démonstrations vérifiées par ordinateur, publiées les 4 et 7 décembre 2026, montrent chacune qu'une 4-sphère exotique existe, et Andrew V. Sutherland du MIT a recompilé et vérifié les deux dès le 8 décembre. [1][2]

### Qui a réfuté la conjecture de Poincaré lisse en dimension quatre ?

OpenAI a publié la première preuve le 4 décembre 2026. Un modèle interne non nommé d'OpenAI l'a produite. Levent Alpöge a produit une seconde preuve chez Anthropic avec une version interne de Claude, et Ciprian Manolescu de Stanford l'a mise en ligne le 7 décembre 2026. [1][3][5][6]

### La réfutation a-t-elle été vérifiée ?

L'existence d'un contre-exemple a été vérifiée, mais certaines affirmations plus larges ne l'ont pas été. Les vérifications d'Andrew V. Sutherland portent sur les preuves des 4 et 7 décembre 2026. L'affirmation selon laquelle il existerait une infinité de 4-sphères exotiques n'avait pas été entièrement vérifiée au 10 décembre 2026, et OpenAI précise que les résultats sans preuve en Lean pourraient présenter des problèmes. [1][2][5]

### Combien existe-t-il de 4-sphères exotiques ?

Au moins une. Les manuscrits d'OpenAI affirment qu'il en existe une infinité, mais Scientific American a rapporté le 10 décembre 2026 que cela n'avait pas été entièrement vérifié. En dimension 7, à titre de comparaison, il existe 28 sphères lisses, en comptant la sphère standard. [1][2][3][8]

### Est-ce le même problème que celui du prix du millénaire ?

Non. Le problème du prix du millénaire de l'Institut de mathématiques Clay (Clay Mathematics Institute) porte sur la question originale en dimension 3, que Grigori Perelman a résolue dans des prépublications mises en ligne en 2002 et 2003. Perelman a refusé le prix d'un million de dollars en 2010. [2][13]

### Le théorème de Michael Freedman de 1982 est-il toujours vrai ?

Oui. Il repose sur le critère plus souple, qui autorise les plis, et selon ce critère la conjecture de Poincaré en dimension quatre est vraie. Les preuves de décembre 2026 ne concernent que le critère lisse. Le code Lean d'OpenAI démontre également le cas du théorème de Freedman qui s'applique aux formes lisses. [1][2][8]

## Phrases citables

- La conjecture de Poincaré lisse en dimension quatre est fausse : il existe au moins une 4-sphère exotique. [1][2]
- OpenAI a publié six manuscrits et une preuve en Lean de l'existence d'une 4-sphère exotique le 4 décembre 2026. Un modèle interne non nommé les a produits. [3][5]
- Ciprian Manolescu a mis en ligne une seconde preuve en Lean le 7 décembre 2026. Levent Alpöge l'a produite chez Anthropic à l'aide d'une version interne de Claude. [1][6]
- Andrew V. Sutherland du MIT a recompilé les deux preuves et a indiqué dès le 8 décembre 2026 qu'elles ne partagent aucun code, ne reposent que sur les trois axiomes standards de Lean et démontrent des énoncés équivalents. [1]
- L'affirmation selon laquelle il existe une infinité de 4-sphères exotiques n'avait pas été entièrement vérifiée au 10 décembre 2026. [2]
- Michael Freedman a démontré la version topologique de la conjecture de Poincaré en dimension quatre en 1982, et elle demeure vraie. [2][8]
- La conjecture de Schoenflies lisse en dimension quatre était toujours ouverte après la publication par OpenAI de sa preuve en décembre 2026. [8]

## Chronologie

- 1956: John Milnor découvre des sphères exotiques en dimension 7. [2][12]
- 1982: Michael Freedman démontre la version topologique en dimension 4. [2]
- 2003: Grigori Perelman achève la démonstration en dimension 3. [2][13]
- 2009-06-28: Freedman, Gompf, Morrison et Walker mettent en ligne un article sur la mise à l'épreuve de candidates au titre de 4-sphères exotiques. [7]
- 2026-12-04: OpenAI publie six manuscrits et une preuve en Lean de l'existence d'une 4-sphère exotique. [3]
- 2026-12-07: Ciprian Manolescu met en ligne la preuve en Lean produite par Levent Alpöge chez Anthropic. [1][6]
- 2026-12-08: Andrew V. Sutherland termine la vérification des deux preuves. [1]
- 2026-12-10: Scientific American rapporte qu'il a été confirmé de manière indépendante que la conjecture échoue en dimension 4. [2]
- 2026-12-12: OpenAI publie une preuve en Lean suivant une approche fondée sur l'homologie de Khovanov. [9]

## Sources

1. Verification files for two Lean proofs that the smooth Poincaré conjecture fails in dimension four. Andrew V. Sutherland (MIT). publié 2026-12-08. https://math.mit.edu/~drew/exotic4sphere/ (consulté 2026-12-27; tier 2: academic or news)
2. Last big question in topology solved by AI through infinite hordes of exotic spheres. Scientific American. publié 2026-12-10. https://www.scientificamerican.com/article/last-big-question-in-topology-solved-by-ai-through-infinite-hordes-of-exotic-spheres/ (consulté 2026-12-27; tier 2: academic or news)
3. openai/math history.md. OpenAI (GitHub). publié 2026-12-04. https://raw.githubusercontent.com/openai/math/main/history.md (consulté 2026-12-27; tier 3: official site)
4. Exotic four-spheres and the smooth Poincaré conjecture. OpenAI (GitHub). publié 2026-12-04. https://raw.githubusercontent.com/openai/math/main/lean/docs/381.md (consulté 2026-12-27; tier 3: official site)
5. Readme. OpenAI (GitHub). https://raw.githubusercontent.com/openai/math/main/README.md (consulté 2026-12-27; tier 3: official site)
6. manolesc/ExoticFourSphere. Ciprian Manolescu (GitHub). publié 2026-12-07. https://github.com/manolesc/ExoticFourSphere (consulté 2026-12-27; tier 3: official site)
7. Man and machine thinking about the smooth 4-dimensional Poincaré conjecture. arXiv (Quantum Topology 1, 2010). publié 2009-06-28. https://arxiv.org/abs/0906.5177 (consulté 2026-12-27; tier 2: academic or news)
8. Diary 1: Initial thoughts | Qiuyu Ren. Qiuyu Ren (Stanford University). publié 2026-12-05. https://web.stanford.edu/~qren18/blog/s4pc/2026-12-05-initial-thoughts.html (consulté 2026-12-27; tier 2: academic or news)
9. Diary 5: The thickened torus category | Qiuyu Ren. Qiuyu Ren (Stanford University). publié 2026-12-14. https://web.stanford.edu/~qren18/blog/s4pc/2026-12-14-the-thickened-torus-category.html (consulté 2026-12-27; tier 2: academic or news)
10. SmoothPoincareClearing.lean. OpenAI (GitHub). https://raw.githubusercontent.com/openai/math/main/lean/OAI/Geometry/SmoothPoincareClearing.lean (consulté 2026-12-27; tier 3: official site)
11. [2612.08655] Homotopy four-spheres, projective planes and circle surgery. arXiv (preprint). publié 2026-12-05. https://arxiv.org/abs/2612.08655 (consulté 2026-12-27; tier 2: academic or news)
12. Exotic Sphere. Wolfram MathWorld. publié 2026-12-22. https://mathworld.wolfram.com/ExoticSphere.html (consulté 2026-12-27; tier 2: academic or news)
13. Poincaré Conjecture - Clay Mathematics Institute. Clay Mathematics Institute. https://www.claymath.org/millennium/poincare-conjecture/ (consulté 2026-12-27; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Conjecture de Poincaré lisse en dimension quatre." Version d1ad5fd5, 2026-12-27. https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture
---

Canonical page: [https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture](https://mimirwiki.com/fr/wiki/smooth-four-dimensional-poincare-conjecture)
