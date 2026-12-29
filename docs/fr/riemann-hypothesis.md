---
title: "Hypothèse de Riemann"
subtitle: "Le problème des nombres premiers démontré avec l'IA en novembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/riemann-hypothesis
language: fr
page_class: concept
revision_sha256: a85b758366663d6f42ee5a4470d7bd901acbc1a3079a7b88a9365de2be6c4d62
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/fr/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/fr/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/fr/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/fr/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
  zh: https://mimirwiki.com/zh/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  de: https://mimirwiki.com/de/wiki/riemann-hypothesis
  pt: https://mimirwiki.com/pt/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  it: https://mimirwiki.com/it/wiki/riemann-hypothesis
  hi: https://mimirwiki.com/hi/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

> Canonical page: [https://mimirwiki.com/fr/wiki/riemann-hypothesis](https://mimirwiki.com/fr/wiki/riemann-hypothesis)

# Hypothèse de Riemann

> L'hypothèse de Riemann prédit la régularité de l'espacement des nombres premiers. Le 20 novembre 2026, Levent Alpöge d'Anthropic a publié une démonstration créée avec Claude. Le 21 novembre, la Lean FRO et Mathlib l'ont confirmée, et Andrew Sutherland du MIT a validé des vérifications indépendantes. Il n'existe encore ni article de revue ni attribution du prix Clay. Une version d'environ 76 000 lignes a suivi le 25 novembre, et en décembre, les mathématiciens ont commencé à expliquer le fonctionnement de la preuve.

L'hypothèse de Riemann est une conjecture formulée en 1859 sur la régularité de la répartition des nombres premiers (comme 2, 3, 5 et 7, divisibles uniquement par 1 et par eux-mêmes). En 2000, l'Institut de mathématiques Clay (Clay Mathematics Institute) l'a désignée comme l'un des sept problèmes du prix du millénaire, assorti d'une récompense d'un million de dollars. En novembre 2026, Levent Alpöge a publié une démonstration vérifiée par ordinateur, élaborée avec Claude, le modèle d'IA d'Anthropic. Les mathématiciens travaillent encore à expliquer l'intégralité de la preuve dans un langage clair.

**Aussi connu sous le nom de:** HR (RH), Hypothèse de Riemann généralisée, HRG (GRH), Huitième problème de Hilbert

## Faits clés

- **Proposée par:** Bernhard Riemann (1859) [1]
- **Prix du millénaire:** 1 000 000 $ (Clay Mathematics Institute, 2000) [3]
- **Preuve assistée par IA publiée:** 20 novembre 2026 (Levent Alpöge avec Claude) [4]
- **Vérification informatique:** Confirmée le 21 novembre 2026 (Lean FRO, Mathlib, MIT) (au 2026-12-29) [4]
- **Taille de la preuve raccourcie:** Environ 76 000 lignes de code Lean (contre 17 millions initialement) (au 2026-12-29) [5]
- **Statut du prix:** Non attribué ; publication en revue et délai de 2 ans requis (au 2026-12-29) [2]

## Informations de base

- **Domaine:** Théorie des nombres (mathématiques) [1]
- **Première formulation:** 1859 par Bernhard Riemann [1]
- **Liste de prix:** Problèmes du prix du millénaire Clay (1 million $, 2000) [3]
- **Auteur de la preuve de 2026:** Levent Alpöge avec Claude (Anthropic) [4]
- **Date de publication de la preuve:** 20 novembre 2026 [6]
- **Taille initiale de la preuve Lean:** 17 374 215 lignes (175 187 fichiers) [6]
- **Preuve Lean raccourcie:** Environ 76 000 lignes (Luke Sernau, 25 novembre 2026) [5]
- **Vérification formelle:** Lean FRO, Mathlib Initiative, Andrew Sutherland (MIT) [4]
- **Vérificateurs indépendants:** Noyau Lean (Lean kernel), nanoda, con-leche, con-ron, lean4lean [6]
- **Publication en revue:** Pas encore publiée (au 2026-12-29) [2]
- **Prix du millénaire attribué:** Non (au 2026-12-29) [3]

## Ce que dit l'hypothèse de Riemann en termes simples

L'hypothèse de Riemann s'intéresse à la façon dont les nombres premiers (des nombres comme 2, 3, 5 et 7, divisibles uniquement par 1 et par eux-mêmes) sont espacés.[1][4] Les nombres premiers se raréfient à mesure que l'on compte vers des valeurs plus élevées et ne suivent aucun motif répétitif simple.[1] Un résultat plus ancien, appelé le théorème des nombres premiers, donne la quantité moyenne de nombres premiers jusqu'à n'importe quel nombre donné.[1] L'hypothèse de Riemann décrit jusqu'où le décompte réel des nombres premiers peut s'écarter de cette moyenne.[1] Scientific American a expliqué l'idée simplement : aussi loin que l'on compte, les nombres premiers ne se regroupent jamais en un amas soudain et anormal.[5]

Le mathématicien allemand Bernhard Riemann a énoncé ce problème en 1859 à l'aide de la fonction zêta de Riemann, une formule reliant les nombres premiers à des points sur un plan numérique.[1][8] En termes mathématiques, la conjecture affirme que chaque point non trivial où cette fonction s'annule se situe sur une même droite verticale dont la partie réelle vaut 1/2.[1] Avant qu'une démonstration complète n'existe, les mathématiciens avaient déjà vérifié par ordinateur les 10 000 premiers milliards de ces zéros, et chacun d'eux se trouvait sur cette droite.[1]

## La démonstration de l'hypothèse de Riemann avec l'IA en novembre 2026

Le 20 novembre 2026, Levent Alpöge, mathématicien chez Anthropic, a publié une démonstration de l'hypothèse de Riemann élaborée conjointement avec Claude, le modèle d'IA d'Anthropic.[4][10] Cette publication couvrait également une version plus vaste appelée l'hypothèse de Riemann généralisée, portant sur une famille élargie de fonctions liées aux nombres premiers.[6][8] Au lieu d'un article traditionnel, Alpöge a publié une note de quatre pages accompagnée de plus de 17 millions de lignes en Lean, un langage informatique qui vérifie la logique mathématique étape par étape.[5][6][8] Alpöge a écrit qu'une version rédigée en anglais par l'IA dépassait les 250 000 pages et s'avérait illisible ; il a donc partagé directement le code vérifié par machine.[8]

Le tableau ci-dessous présente les principaux événements de l'histoire de l'hypothèse de Riemann.[1][3][4][5][6]

| Date | Étape clé |
| --- | --- |
| 1859 | Bernhard Riemann propose la conjecture |
| 2000 | Le Clay Mathematics Institute en fait un problème du prix du millénaire doté de 1 million $ |
| 2026-11-20 | Levent Alpöge publie une démonstration d'environ 17 millions de lignes de code Lean |
| 2026-11-21 | La Lean FRO et la Mathlib Initiative confirment l'exactitude de l'énoncé et de la preuve |
| 2026-11-25 | Luke Sernau d'Anthropic publie une preuve raccourcie d'environ 76 000 lignes |
| 2026-12-23 | Le Clay Mathematics Institute qualifie l'annonce de moment d'une immense portée historique |

Cinq jours après la première publication, un autre employé d'Anthropic, Luke Sernau, a réduit la preuve de 17 millions de lignes à environ 76 000 lignes.[5][11] Sutherland a vérifié séparément cette preuve plus courte, qui a passé le test avec succès.[11] Scientific American a souligné que 76 000 lignes correspond à une taille normale pour une grande démonstration en Lean rédigée par des humains, ce qui la rend beaucoup plus facile à lire pour les experts.[5]

## Ce que les ordinateurs ont vérifié dans la démonstration de l'hypothèse de Riemann

La vérification informatique a confirmé que les étapes logiques du code Lean correspondent bien à la véritable hypothèse de Riemann, sans raccourcis cachés.[4][6] Le 21 novembre 2026, la Lean Focused Research Organization (Lean FRO) et la Mathlib Initiative (les organisations derrière Lean et sa bibliothèque mathématique standard) ont publié une déclaration commune.[4][9] Elles ont certifié que l'énoncé du théorème ainsi que la démonstration de l'hypothèse de Riemann sont tous deux exacts.[4][9]

Le mathématicien du MIT Andrew Sutherland a également recompilé et audité de manière indépendante l'ensemble des 175 187 fichiers au sein d'un environnement informatique isolé sans accès à Internet.[6] Il a déclaré à Scientific American que la probabilité d'une erreur dans la vérification informatique est approximativement nulle.[4] L'audit de Sutherland a confirmé trois points principaux :[6] - Correspondance exacte de l'énoncé : Des outils de comparaison ont confirmé que le code démontre la définition officielle de l'hypothèse de Riemann figurant dans Mathlib, sans altérer le sens des symboles.[4][6] - Règles standard uniquement : Les cinq résultats principaux reposent exclusivement sur les trois règles logiques de départ standard (axiomes) de Lean.[6] - Vérificateurs indépendants : Des programmes de vérification distincts écrits par différentes équipes (notamment nanoda, con-leche, con-ron et lean4lean) ont tous validé la démonstration complète.[6]

## Ce qu'il reste à accomplir aux mathématiciens humains sur l'hypothèse de Riemann

Même après la réussite des vérifications informatiques, les mathématiciens humains doivent encore lire, comprendre et rédiger la démonstration de l'hypothèse de Riemann sous la forme d'un article clair et lisible par l'humain.[3][8] Le mathématicien Daniel Litt a résumé la situation ainsi : la preuve en Lean est très probablement juste, mais aucun être humain ne la comprend encore.[8] Parallèlement, des mathématiciens ont rapidement commencé à décortiquer la preuve raccourcie grâce à une collaboration en ligne.[5]

Dans un article de Scientific American du 8 décembre 2026, des spécialistes ont indiqué avoir déjà cartographié les grandes lignes de la démonstration.[5] Andrew Sutherland a affirmé que cette preuve ne relève pas de mathématiques extraterrestres illisibles et inaccessibles à l'esprit humain.[5] Paul Nelson, mathématicien à l'université d'Aarhus (Aarhus University), a précisé que la preuve rassemble des travaux humains en théorie des nombres développés au cours des 60 dernières années.[5] Une étude publiée sur arXiv le 1er décembre 2026 par Leonidas Askianakis a examiné 58 étapes de la démonstration et constaté que chacune d'elles utilise au moins une technique publiée antérieurement.[7]

Une autre question ouverte concerne la répartition du mérite entre Levent Alpöge et le modèle interne Claude.[5] Will Sawin, mathématicien à l'université de Princeton, a confié à Scientific American qu'il est très difficile de savoir à qui revient le mérite principal, car personne à l'extérieur n'a vu leurs échanges.[5]

## Le prix du millénaire et les problèmes connexes à l'hypothèse de Riemann

En date du 29 décembre 2026, le Clay Mathematics Institute n'a pas attribué le prix du millénaire d'un million de dollars pour l'hypothèse de Riemann.[2][3] Selon le règlement officiel de l'institut, celui-ci n'accepte pas de candidatures directes pour un prix.[2] Avant même qu'un examen puisse débuter, trois conditions doivent être réunies :[2] - Une publication dans une revue ou un support mathématique qualifié.[2] - Un délai d'attente d'au moins deux ans après la publication.[2] - Une large acceptation au sein de la communauté mathématique mondiale.[2]

Dans une mise à jour du 23 décembre 2026, le Clay Mathematics Institute a qualifié l'annonce d'Alpöge de moment d'une immense portée historique.[3] L'institut a souligné que parvenir à une compréhension humaine rigoureuse demandera un travail acharné et que son processus d'évaluation sans précipitation conserve toute son importance.[3] Cette même mise à jour du 23 décembre mentionnait une seconde revendication liée aux prix du millénaire. Le 19 décembre 2026, OpenAI a publié une proposition de démonstration vérifiée formellement de la conjecture de Birch et Swinnerton-Dyer.[3]

## Questions fréquentes

### L'hypothèse de Riemann a-t-elle été démontrée ?

Une démonstration vérifiée par ordinateur de l'hypothèse de Riemann a été publiée le 20 novembre 2026 et a passé avec succès les contrôles indépendants de la Lean FRO, de la Mathlib Initiative et du mathématicien du MIT Andrew Sutherland. Toutefois, en date du 29 décembre 2026, la publication d'un article de revue lisible par l'humain, le délai d'attente de deux ans et la décision d'attribution du prix par le Clay Mathematics Institute n'ont pas encore eu lieu. [2][3][4][6]

### Qui a démontré l'hypothèse de Riemann ?

Le mathématicien d'Anthropic Levent Alpöge a publié la démonstration de novembre 2026 après l'avoir élaborée avec Claude, le modèle d'IA d'Anthropic. Le mathématicien de Princeton Will Sawin a relevé qu'il est difficile de partager le mérite entre Alpöge et l'IA, car leurs conversations ne sont pas publiques. [4][5]

### Que dit l'hypothèse de Riemann en termes simples ?

L'hypothèse de Riemann prédit la régularité avec laquelle les nombres premiers sont répartis parmi l'ensemble des nombres entiers. Comme l'a résumé Scientific American, aussi haut que l'on compte, les nombres premiers ne se regroupent jamais en un amas soudain et anormal. [1][5]

### Qui a vérifié la démonstration de l'hypothèse de Riemann ?

La Lean Focused Research Organization et la Mathlib Initiative ont certifié le 21 novembre 2026 que l'énoncé et la démonstration sont tous deux exacts. Andrew Sutherland, mathématicien au MIT, a recompilé séparément les 175 187 fichiers dans un environnement hors ligne et les a vérifiés à l'aide de plusieurs programmes de contrôle indépendants. [4][6][9]

### Quelqu'un a-t-il remporté le prix d'un million de dollars pour l'hypothèse de Riemann ?

Personne n'a encore remporté le prix. Selon le règlement du Clay Mathematics Institute, une démonstration doit paraître dans une publication qualifiée, respecter un délai de deux ans et recueillir une large adhésion avant que l'examen ne commence. [2][3]

### Les humains comprennent-ils la démonstration de l'hypothèse de Riemann ?

Pas encore entièrement, bien que des experts aient déjà cartographié sa structure principale. La preuve a été raccourcie de 17 millions de lignes à environ 76 000 lignes. Andrew Sutherland et Paul Nelson ont déclaré qu'elle s'appuie sur 60 ans de théorie des nombres humaine et qu'elle peut être comprise par des personnes. [5][7][8]

## Phrases citables

- Bernhard Riemann a proposé l'hypothèse de Riemann en 1859 pour décrire la façon dont les nombres premiers s'écartent de leur distribution moyenne. [1]
- En 2000, le Clay Mathematics Institute a désigné l'hypothèse de Riemann comme l'un des sept problèmes du prix du millénaire assorti d'une récompense d'un million de dollars. [1][3]
- Le 20 novembre 2026, Levent Alpöge, mathématicien chez Anthropic, a publié une démonstration en Lean de l'hypothèse de Riemann développée avec Claude, comptant initialement 17 374 215 lignes. [4][6][10]
- Le 21 novembre 2026, la Lean FRO et la Mathlib Initiative ont certifié que l'énoncé du théorème et la démonstration de l'hypothèse de Riemann sont tous deux exacts. [4][9]
- Le mathématicien du MIT Andrew Sutherland a vérifié la démonstration en Lean en utilisant uniquement trois axiomes standard et des programmes de contrôle indépendants, dont nanoda, con-leche, con-ron et lean4lean. [6]
- Le 25 novembre 2026, Luke Sernau d'Anthropic a publié une démonstration en Lean plus courte d'environ 76 000 lignes, qu'Andrew Sutherland a vérifiée séparément. [5][11]
- Une analyse publiée sur arXiv le 1er décembre 2026 portant sur 58 étapes de la démonstration a révélé que chaque étape examinée utilise au moins une technique mathématique documentée antérieurement. [7]
- En date du 29 décembre 2026, le Clay Mathematics Institute n'a pas attribué le prix d'un million de dollars, car une publication, un délai d'attente de deux ans et une large acceptation par la communauté sont requis. [2][3]

## Chronologie

- 1859: Bernhard Riemann propose l'hypothèse de Riemann dans son mémoire sur les nombres premiers. [1]
- 2000: Le Clay Mathematics Institute désigne l'hypothèse de Riemann comme l'un des problèmes du prix du millénaire doté d'un million de dollars. [3]
- 2026-11-20: Levent Alpöge publie une démonstration de l'hypothèse de Riemann développée avec Claude en environ 17 millions de lignes de code Lean. [4][6][10]
- 2026-11-21: La Lean FRO et la Mathlib Initiative certifient que l'énoncé et la démonstration sont tous deux exacts. [4][9]
- 2026-11-25: Luke Sernau d'Anthropic publie une démonstration en Lean plus courte d'environ 76 000 lignes. [5][11]
- 2026-12-01: Une étude sur arXiv examine 58 étapes de la démonstration et constate que chacune repose sur des techniques documentées antérieurement. [7]
- 2026-12-23: Le Clay Mathematics Institute qualifie l'annonce de la démonstration de moment d'une immense portée historique tout en soulignant que la compréhension humaine prend du temps. [3]

## Sources

1. Riemann Hypothesis. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (consulté 2026-12-29; tier 2: academic or news)
2. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (consulté 2026-12-29; tier 2: academic or news)
3. Millennium Prize Problems Update. Clay Mathematics Institute. publié 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (consulté 2026-12-29; tier 2: academic or news)
4. The AI Riemann hypothesis proof is true, independent mathematicians confirm. Scientific American. publié 2026-11-20. https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/ (consulté 2026-12-29; tier 2: academic or news)
5. No, the Riemann hypothesis proof is not 'alien math'. Scientific American. publié 2026-12-08. https://www.scientificamerican.com/article/no-the-riemann-hypothesis-proof-is-not-alien-math/ (consulté 2026-12-29; tier 2: academic or news)
6. Verification files for the Lean proof of the Riemann Hypothesis. Andrew V. Sutherland (MIT). publié 2026-11-20. https://math.mit.edu/~drew/grh/ (consulté 2026-12-29; tier 2: academic or news)
7. Recombining earlier mathematics in an AI-assisted proof: The Alpöge-Claude Lean proof of the Riemann hypothesis. arXiv (Leonidas Askianakis). publié 2026-12-01. https://arxiv.org/abs/2612.00887 (consulté 2026-12-29; tier 2: academic or news)
8. AI may have solved one of math's greatest mysteries, but no human understands the proof. ScienceDaily (The Conversation). publié 2026-12-26. https://www.sciencedaily.com/releases/2026/12/261220235615.htm (consulté 2026-12-29; tier 2: academic or news)
9. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization and Mathlib Initiative. publié 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (consulté 2026-11-23; tier 3: official site)
10. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpöge. publié 2026-11-20. https://alpo.ge/remark.pdf (consulté 2026-11-23; tier 3: official site)
11. Verification files for the shorter Lean proof of RH and of GRH for Dirichlet L-functions. Andrew V. Sutherland, MIT. publié 2026-12-24. https://math.mit.edu/~drew/shortgrh/ (consulté 2026-12-29; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Hypothèse de Riemann." Version a85b7583, 2026-12-29. https://mimirwiki.com/fr/wiki/riemann-hypothesis
---

Canonical page: [https://mimirwiki.com/fr/wiki/riemann-hypothesis](https://mimirwiki.com/fr/wiki/riemann-hypothesis)
