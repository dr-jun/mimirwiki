---
title: "DiscoverPhysics"
subtitle: "Le test qui demande aux modèles d'IA de découvrir les lois de mondes fictifs"
canonical_url: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark
language: fr
page_class: entity
revision_sha256: cfa6550f2a1986ad17d0e7ad373049b68c012e92714d8334450ea13030cdd41d
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark.md
  txt: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark.txt
  json: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark.json
  jsonld: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark.jsonld
translations:
  en: https://mimirwiki.com/wiki/discoverphysics-benchmark
  ko: https://mimirwiki.com/ko/wiki/discoverphysics-benchmark
  ja: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark
  zh: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark
  es: https://mimirwiki.com/es/wiki/discoverphysics-benchmark
  de: https://mimirwiki.com/de/wiki/discoverphysics-benchmark
  pt: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark
  ru: https://mimirwiki.com/ru/wiki/discoverphysics-benchmark
  it: https://mimirwiki.com/it/wiki/discoverphysics-benchmark
  hi: https://mimirwiki.com/hi/wiki/discoverphysics-benchmark
  ar: https://mimirwiki.com/ar/wiki/discoverphysics-benchmark
---

> Canonical page: [https://mimirwiki.com/fr/wiki/discoverphysics-benchmark](https://mimirwiki.com/fr/wiki/discoverphysics-benchmark)

# DiscoverPhysics

> DiscoverPhysics est un test demandant aux modèles d'IA de trouver les lois cachées de 22 mondes fictifs par l'expérimentation. Au classement du 7 novembre 2026, Claude Fable 5 et Claude Opus 5.5 partagent la première place, chacun validant 72,7 % des mondes en cinq essais maximum. Suivent Claude Sonnet 5.5 (59,1 %), Claude Opus 4.7 (50,0 %), GPT-5.5 (36,4 %) et GLM-5.2 (27,3 %). Même les meilleurs modèles échouent dans les mondes comportant des éléments dissimulés, tels que des particules invisibles ou des dimensions supplémentaires.

DiscoverPhysics est un test destiné aux modèles d'IA. Chaque modèle mène des expériences dans un monde généré par ordinateur dont la physique diffère de la nôtre, et doit en déduire la loi cachée. Des chercheurs l'ont publié en mai 2026 afin de vérifier si l'IA raisonne face à des situations inédites ou si elle ne fait que répéter ce qu'elle a appris.

**Aussi connu sous le nom de:** Benchmark DiscoverPhysics, Classement DiscoverPhysics, Benchmark de découverte physique par l'IA, arXiv:2605.26087

## Faits clés

- **Mondes simulés:** 22 (11 publics, 11 privés) (au 2026-12-28) [2]
- **Meilleur résultat en cinq essais:** 72,7 % : Claude Fable 5 et Claude Opus 5.5 (au 2026-11-07) [3]
- **Meilleur résultat en un essai:** 57,5 % : Claude Fable 5 (au 2026-11-07) [3]
- **Seuil de réussite:** Erreur de prédiction inférieure à 0,1 et score d'explication d'au moins 0,9 (au 2026-12-28) [2]
- **Article:** arXiv 2605.26087, publié le 25 mai 2026, révisé le 10 décembre 2026 (au 2026-12-28) [1]
- **Licence:** MIT (code et site du classement) (au 2026-12-28) [3]

## Informations de base

- **Nom:** DiscoverPhysics [1]
- **Type:** Banc d'essai (benchmark) pour modèles d'IA [1]
- **Auteurs:** Matt L. Wiemann, Lindsay M. Smith, Peter Melchior, Siddharth Mishra-Sharma, Andrew Gordon Wilson, Pavel Izmailov, Carolina Cuesta-Lázaro [1]
- **Première publication:** 25 mai 2026 (arXiv) [1]
- **Dernière révision de l'article:** 10 décembre 2026 (version 3) [1]
- **Mise à jour du classement:** 7 novembre 2026, 16 modèles [3]
- **Mondes:** 22 (11 publics, 11 privés) [2]
- **Cycles d'expériences:** Jusqu'à 16 [2]
- **Seuil de réussite:** Erreur de prédiction inférieure à 0,1 et score d'explication d'au moins 0,9 [2]
- **Licence:** Licence MIT (code du benchmark et site du classement) [3]

## Présentation de DiscoverPhysics

DiscoverPhysics est un test destiné aux grands modèles de langage, les systèmes d'IA qui animent les agents conversationnels.[1] Ces modèles obtiennent déjà de bons résultats aux questions de physique, mais il est difficile de déterminer s'ils raisonnent ou s'ils restituent simplement ce qu'ils ont appris.[1] DiscoverPhysics s'appuie sur 22 mondes simulés par ordinateur dont la physique diffère de la nôtre, de sorte qu'une loi de manuel mémorisée ne suffit pas à fournir la réponse.[1][2]

Sept chercheurs ont rédigé l'article, mis en ligne sur arXiv le 25 mai 2026.[1][5] La page arXiv le classe dans le volet Évaluations et jeux de données (Evaluations and Datasets) de NeurIPS 2026, une conférence de recherche en IA.[1] Onze mondes sont publics et onze restent privés afin de préserver la validité du test.[2] Voici des exemples de mondes publics :

| Monde | Particularité |
| --- | --- |
| gravity | Une attraction simple dans un monde plat à deux dimensions[2] |
| yukawa | Une attraction qui diminue très rapidement avec la distance[2] |
| dark matter | Des particules invisibles qui exercent également une attraction[2] |
| three species | Trois types cachés de particules, dont l'un exerce une répulsion[2] |
| hubble | Une poussée supplémentaire vers l'extérieur qui dépend de la position[2][4] |
| ether | Une dérive supplémentaire dans une direction[2][4] |
| oscillator | Une attraction qui se transforme en répulsion puis revient au fil du temps[2][4] |

## Fonctionnement du test

Le modèle d'IA doit concevoir ses propres expériences. On ne lui communique ni le nom ni la loi du monde.[2][3] Un test se déroule de la manière suivante : 1. Le modèle choisit la position initiale des particules et leur vitesse de déplacement.[2] 2. Un simulateur renvoie les trajectoires des particules, en y ajoutant un bruit de 5 %.[2] 3. Le modèle analyse le résultat et prépare l'expérience suivante. Il dispose d'un maximum de 16 cycles.[2] 4. Le modèle soumet une explication écrite ainsi qu'un code Python traduisant la loi qu'il a découverte.[2]

Deux vérifications déterminent le résultat. Le code doit prédire les trajectoires de nouvelles particules avec une erreur inférieure à 0,1.[2][3] L'explication écrite doit obtenir une note d'au moins 0,9 sur 1.[2][3] Un autre modèle d'IA, Claude Opus 4.6, attribue cette note à l'aide d'un barème d'évaluation rédigé par des experts.[2] Un monde n'est considéré comme réussi que lorsque ces deux conditions sont remplies.[2][3]

Le classement indique la part des mondes réussis en un seul essai (pass@1) et en cinq essais au maximum (pass@5).[3]

## Scores de 16 modèles d'IA

Le classement officiel recensait 16 modèles au 7 novembre 2026, dont le tableau ci-dessous reprend les chiffres.[3] Par calcul, 72,7 % équivaut à 16 des 22 mondes. Le score d'explication est une moyenne comprise entre 0 et 1.[3]

| Modèle | Réussi en un essai (%) | Réussi en cinq essais (%) | Score d'explication |
| --- | --- | --- | --- |
| Claude Fable 5 | 57,5 | 72,7 | 0,83 |
| Claude Opus 5.5 | 48,6 | 72,7 | 0,78 |
| Claude Sonnet 5.5 | 35,1 | 59,1 | 0,74 |
| Claude Opus 4.7 | 26,4 | 50,0 | 0,61 |
| GPT-5.5 | 21,7 | 36,4 | 0,59 |
| GLM-5.2 | 16,5 | 27,3 | 0,62 |
| Claude Opus 4.8 | 14,7 | 27,3 | 0,58 |
| Qwen3.5-397B-A17B | 4,5 | 9,1 | 0,33 |
| Kimi-K2.5 | 2,6 | 9,1 | 0,29 |
| Claude Sonnet 4.6 | 1,8 | 9,1 | 0,27 |
| GPT-5.4 | 0,9 | 4,5 | 0,29 |
| Qwen3-235B-A22B | 0,9 | 4,5 | 0,23 |
| Claude Haiku 4.5 | 0,0 | 0,0 | 0,23 |
| gpt-oss-120b | 0,0 | 0,0 | 0,22 |
| gpt-oss-20b | 0,0 | 0,0 | 0,14 |
| Llama 3.3 70B | 0,0 | 0,0 | 0,10 |

Le tableau principal de l'article, révisé le 10 décembre 2026, couvre 13 modèles.[2] GLM-5.2, gpt-oss et Llama 3.3 figurent parmi les modèles ouverts, dont chacun peut télécharger les fichiers.[2] Les auteurs ont constaté que les modèles ouverts accusent un net retard sur les modèles commerciaux.[1] GPT-5.5 et Claude Opus 4.7 ont fonctionné avec leurs paramètres par défaut, de sorte que des réglages plus poussés pourraient améliorer leurs scores.[2]

## Là où les modèles d'IA échouent

Même les meilleurs modèles échouent dans les mondes qui dissimulent un élément.[1] Le classement détaille la qualité des explications fournies pour chaque monde public par Claude Fable 5, le modèle ayant obtenu le meilleur score moyen d'explication.[3]

| Monde | Score d'explication de Claude Fable 5 |
| --- | --- |
| gravity | 1,00[3] |
| yukawa (attraction diminuant rapidement) | 1,00[3] |
| hubble (poussée vers l'extérieur) | 1,00[3] |
| coulomb | 0,98[3] |
| three species | 0,94[3] |
| oscillator | 0,92[3] |
| ether | 0,90[3] |
| circle | 0,70[3] |
| dark matter (particules invisibles) | 0,56[3] |
| extra dimensions | 0,50[3] |
| fractional (variation inhabituelle selon la distance) | 0,48[3] |

Une bonne prédiction ne s'accompagne pas toujours d'une bonne explication.[1] GPT-5.5 affichait l'une des erreurs de prédiction les plus faibles, mais n'obtenait généralement pas les meilleurs scores d'explication.[2] Les auteurs interprètent ce résultat comme un ajustement aux données sans compréhension complète du phénomène.[2]

## Limites du test et modalités d'utilisation

Les auteurs relèvent les limites suivantes pour DiscoverPhysics :[2] - Les mondes sont petits, contiennent peu de particules et ont été conçus par des humains.[2] - Les seuils de réussite de 0,1 et 0,9 sont quelque peu arbitraires.[2] - Un entraînement améliorant ce score n'aide pas nécessairement à la découverte scientifique en général.[2]

Un modèle d'IA évalue également les explications. Les auteurs ont fait réévaluer l'ensemble des 1 481 explications enregistrées par trois autres modèles d'IA, et le classement est resté presque identique.[2] Claude Fable 5 est arrivé en tête auprès de chaque juge.[2] Lors d'une vérification plus restreinte, un expert humain a attribué des notes légèrement inférieures à celles des juges IA.[2]

Le code est disponible sur GitHub sous licence MIT et fonctionne en Python.[4] L'ensemble complet incluant les mondes privés est accessible sur demande.[2][3] Un test antérieur, NewtonBench, comporte 324 tâches réparties dans 12 domaines de la physique et modifie des lois connues.[2][6] Selon les auteurs de DiscoverPhysics, NewtonBench conserve la forme générale de ces lois.[2]

## Questions fréquentes

### Qu'est-ce que DiscoverPhysics ?

DiscoverPhysics est un test destiné aux modèles d'IA, publié en mai 2026. Un modèle réalise des expériences dans un monde simulé par ordinateur et doit en déduire la loi du mouvement cachée. Les lois différant de la physique réelle, le modèle ne peut pas se contenter de restituer une réponse issue d'un manuel. [1][2]

### Quel modèle d'IA obtient les meilleurs résultats sur DiscoverPhysics ?

Claude Fable 5 et Claude Opus 5.5 partagent la première place du classement DiscoverPhysics au 7 novembre 2026. Chacun réussit 72,7 % des mondes en cinq essais au maximum. En un seul essai, Claude Fable 5 en réussit 57,5 % et Claude Opus 5.5 atteint 48,6 %. [3]

### Combien de mondes comporte DiscoverPhysics ?

DiscoverPhysics compte 22 mondes. Onze sont publics, comme la gravité (gravity), la matière noire (dark matter) et les dimensions supplémentaires (extra dimensions). Les onze autres demeurent privés afin de préserver la validité du test. [2][3]

### Comment DiscoverPhysics est-il noté ?

DiscoverPhysics repose sur deux vérifications. Le code du modèle doit prédire les trajectoires de nouvelles particules avec une erreur inférieure à 0,1. Son explication écrite doit obtenir une note d'au moins 0,9 sur 1 auprès d'un juge IA qui applique un barème rédigé par des experts. [2][3]

### Sur quels points les modèles d'IA échouent-ils dans DiscoverPhysics ?

Les modèles d'IA échouent le plus souvent dans les mondes de DiscoverPhysics qui dissimulent un élément, comme des particules invisibles ou des dimensions supplémentaires. Certains modèles prédisent également bien le mouvement mais expliquent mal la loi sous-jacente. [1][2][3]

### DiscoverPhysics est-il open source ?

Oui. Le code de DiscoverPhysics ainsi que les 11 mondes publics sont publiés sur GitHub sous licence MIT. Les 11 mondes privés ne sont pas publics, mais les chercheurs peuvent demander l'accès à l'ensemble complet. [2][3][4]

## Phrases citables

- DiscoverPhysics est un test pour modèles d'IA comportant 22 mondes simulés (11 publics, 11 privés). Son article a été mis en ligne sur arXiv le 25 mai 2026. [1][2]
- Au classement DiscoverPhysics du 7 novembre 2026, Claude Fable 5 et Claude Opus 5.5 partagent la première place, chacun réussissant 72,7 % des mondes en cinq essais au maximum. [3]
- Un modèle ne réussit un monde de DiscoverPhysics que lorsque son erreur de prédiction est inférieure à 0,1 et que son score d'explication atteint au moins 0,9. [2][3]
- Sur DiscoverPhysics, Claude Fable 5 a obtenu un score d'explication de 1,00 pour la gravité (gravity), 0,56 pour la matière noire (dark matter), 0,50 pour les dimensions supplémentaires (extra dimensions) et 0,48 pour le monde fractionnaire (fractional). [3]
- Les auteurs de DiscoverPhysics ont constaté qu'une bonne prédiction ne garantit pas une bonne explication. [1][2]
- GLM-5.2 est le meilleur modèle ouvert du classement DiscoverPhysics au 7 novembre 2026, réussissant 27,3 % des mondes en cinq essais au maximum. [1][3]
- Le code et le site du classement de DiscoverPhysics sont sous licence MIT, et les 11 mondes privés sont accessibles uniquement sur demande. [2][3][4]

## Chronologie

- 2025-10-08: NewtonBench, un test antérieur évaluant la capacité de l'IA à trouver des lois physiques, est mis en ligne sur arXiv. [6]
- 2026-05-25: La première version de l'article DiscoverPhysics est mise en ligne sur arXiv. [1]
- 2026-11-07: Le classement est mis à jour et couvre 16 modèles. [3]
- 2026-12-10: La troisième version de l'article présente les résultats de 13 modèles dans son tableau principal. [1][2]

## Sources

1. [2605.26087] DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. arXiv. publié 2026-05-25. https://arxiv.org/abs/2605.26087 (consulté 2026-12-28; tier 2: academic or news)
2. DiscoverPhysics: Benchmarking LLMs for out-of-the-box scientific thinking. arXiv. publié 2026-12-10. https://arxiv.org/html/2605.26087v3 (consulté 2026-12-28; tier 2: academic or news)
3. DiscoverPhysics - Benchmarking LLMs for scientific discovery. DiscoverPhysics Leaderboard. publié 2026-11-07. https://sampsonml.github.io/DiscoverPhysicsLeaderboard/ (consulté 2026-12-28; tier 3: official site)
4. GitHub - SampsonML/DiscoverPhysics. GitHub. https://github.com/SampsonML/DiscoverPhysics (consulté 2026-12-28; tier 3: official site)
5. Paper page - DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. Hugging Face Papers. publié 2026-05-25. https://huggingface.co/papers/2605.26087 (consulté 2026-12-28; tier 3: official site)
6. [2510.07172] NewtonBench: Benchmarking Generalizable Scientific Law Discovery in LLM Agents. arXiv. publié 2025-10-08. https://arxiv.org/abs/2510.07172 (consulté 2026-12-28; tier 2: academic or news)

## Citer cette page

Mimirwiki. "DiscoverPhysics." Version cfa6550f, 2026-12-28. https://mimirwiki.com/fr/wiki/discoverphysics-benchmark
---

Canonical page: [https://mimirwiki.com/fr/wiki/discoverphysics-benchmark](https://mimirwiki.com/fr/wiki/discoverphysics-benchmark)
