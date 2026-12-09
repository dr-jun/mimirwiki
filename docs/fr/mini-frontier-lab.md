---
title: "Mini-Frontier-Lab"
subtitle: "Référentiel d’évaluation des agents d’IA pour la recherche et l’entraînement autonomes de modèles de langage"
canonical_url: https://mimirwiki.com/fr/wiki/mini-frontier-lab
language: fr
page_class: entity
revision_sha256: 54de297f3b28bf19a87070ba76326b16af3cc68109c4efcf8bfffc8ba84818ab
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/mini-frontier-lab.md
  txt: https://mimirwiki.com/fr/wiki/mini-frontier-lab.txt
  json: https://mimirwiki.com/fr/wiki/mini-frontier-lab.json
  jsonld: https://mimirwiki.com/fr/wiki/mini-frontier-lab.jsonld
translations:
  en: https://mimirwiki.com/wiki/mini-frontier-lab
  ko: https://mimirwiki.com/ko/wiki/mini-frontier-lab
  ja: https://mimirwiki.com/ja/wiki/mini-frontier-lab
  zh: https://mimirwiki.com/zh/wiki/mini-frontier-lab
  es: https://mimirwiki.com/es/wiki/mini-frontier-lab
  de: https://mimirwiki.com/de/wiki/mini-frontier-lab
  pt: https://mimirwiki.com/pt/wiki/mini-frontier-lab
  ru: https://mimirwiki.com/ru/wiki/mini-frontier-lab
  it: https://mimirwiki.com/it/wiki/mini-frontier-lab
  hi: https://mimirwiki.com/hi/wiki/mini-frontier-lab
  ar: https://mimirwiki.com/ar/wiki/mini-frontier-lab
---

> Canonical page: [https://mimirwiki.com/fr/wiki/mini-frontier-lab](https://mimirwiki.com/fr/wiki/mini-frontier-lab)

# Mini-Frontier-Lab

> Publié en décembre 2026 par Meta et ses partenaires universitaires, Mini-Frontier-Lab évalue les agents d’IA sur 29 tâches ouvertes de recherche sur les LLM, exécutées sur un nœud à 8 GPU, ainsi que sur des suites de tâches. L’une d’elles enchaîne cinq tâches pour passer de poids aléatoires à un modèle conversationnel. Parmi les huit modèles de pointe testés, le meilleur taux d’atteinte en un essai (pass@1) du seuil de performance d’un expert humain, appelé Frontier, était de 3,4 %.

Mini-Frontier-Lab (MFL) est un référentiel de recherche open source publié en décembre 2026 par des chercheurs de Meta FAIR, de Meta TBD, de Stanford, de l’université de Californie à Berkeley, de Princeton et de l’université de Washington. Il vise à déterminer si des agents d’IA peuvent automatiser la recherche sur les grands modèles de langage (LLM) et leur entraînement. Il comprend 29 tâches de longue durée sur un nœud à 8 GPU ainsi que des évaluations qui enchaînent plusieurs tâches.

**Aussi connu sous le nom de:** MFL

## Faits clés

- **Tâches individuelles:** 29 tâches ouvertes de recherche sur les LLM [1]
- **Chaîne couvrant le cycle complet:** 5 tâches enchaînées (54 heures de travail de l’agent, 8 GPU H200) [1]
- **Meilleur taux pass@1:** 3,4 % (Fable 5.2, 2 essais sur 58) (au 2026-12-07) [1]
- **Licence logicielle:** Licence MIT [3]

## Informations de base

- **Nom complet:** Mini-Frontier-Lab (MFL) [1]
- **Date de publication:** Décembre 2026 [1]
- **Affiliations des auteurs:** Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, UW [1]
- **Nombre de tâches:** 29 tâches individuelles et des suites de tâches enchaînées [1]
- **Environnement de calcul:** Un nœud à 8 GPU (H100 ou H200), de 3 à 14 h, hors ligne [1]
- **Version du paquet:** 0.2.0 (Python >=3.12, Harbor) (au 2026-12-07) [6]
- **Licence:** Licence MIT [3]
- **Dépôt:** github.com/facebookresearch/Mini-Frontier-Lab [2]

## Objectif de Mini-Frontier-Lab et périmètre de l’évaluation de l’auto-amélioration récursive

Mini-Frontier-Lab (MFL) a été présenté dans un rapport technique publié en décembre 2026 sous la direction de Jiacheng Zhu, avec des collaborateurs de Meta FAIR, de Meta TBD, de l’université Stanford, de l’université de Californie à Berkeley, de l’université de Princeton et de l’université de Washington.[1] Le référentiel mesure les capacités d’auto-amélioration récursive (recursive self-improvement, RSI) en vérifiant si des agents d’IA autonomes peuvent mener des travaux représentatifs de la recherche sur les modèles de langage de pointe, au-delà de petites expériences simplifiées.[1]

Le code du référentiel et son infrastructure d’évaluation sont distribués sur GitHub sous licence MIT dans le paquet `mini-frontier-lab`, en version 0.2.0. Le paquet requiert Python 3.12 ou une version ultérieure et s’intègre à Harbor pour exécuter les essais et en calculer les scores.[2][3][6]

## Les 29 tâches individuelles de Mini-Frontier-Lab et le seuil Frontier

Mini-Frontier-Lab comprend 29 tâches ouvertes de longue durée, regroupées dans son répertoire public `tasks`. Elles couvrent cinq modalités d’entraînement des LLM (préentraînement, entraînement intermédiaire, ajustement supervisé, apprentissage par renforcement et alignement) et quatre catégories de travail (modèle, données, système et inférence).[1][4] Chaque tâche s’exécute hors ligne sur un seul nœud à 8 GPU (H100 ou H200) pendant 3 à 14 heures. Les agents doivent écrire du code, produire ou traiter des données, lancer des tâches d’entraînement, en suivre l’exécution et évaluer les points de contrôle.[1]

À chaque tâche individuelle correspond un seuil de performance d’un expert humain, appelé seuil Frontier. Une procédure de référence reproductible atteste que l’objectif est atteignable.[1] Deux mesures servent à évaluer les agents : le taux Frontier (pass@1), soit la proportion d’essais individuels qui atteignent le seuil, et le score Frontier moyen, qui mesure la progression du niveau de référence vers ce seuil.[1]

## Évaluations de Mini-Frontier-Lab par enchaînement d’environnements

Pour reproduire un cycle complet de recherche et développement, Mini-Frontier-Lab propose des évaluations par enchaînement d’environnements, publiées dans le répertoire `chains`. Le résultat produit par l’agent à chaque tâche sert d’entrée à la suivante.[1][5] Dans la chaîne couvrant le cycle complet, un agent exécute successivement cinq des 29 tâches (préentraînement, entraînement intermédiaire, ajustement supervisé [SFT], apprentissage par renforcement [RL] et apprentissage par renforcement à partir de retours humains [RLHF]). Il dispose de 54 heures sur un nœud à 8 GPU H200 pour entraîner un modèle de langage à partir de poids initialisés aléatoirement.[1]

Les points de contrôle du cycle complet sont évalués à l’aide de l’indice mini-AA, qui regroupe six mesures réservées à l’évaluation : GSM8K, IFEval en mode strict, HumanEval en pass@1, le taux de victoire en conversation face à SmolLM2-360M-Instruct, les tâches de terminal TB-Lite et le nombre de bits par octet sur du texte réservé à l’évaluation.[1] Une métatâche distincte relie une session de développement de 5 heures sur 8 GPU H100 à quatre domaines de post-entraînement traités en parallèle : activités bancaires, automatisation, terminal et génie logiciel (SWE).[1]

## Premiers résultats d’évaluation et limites de Mini-Frontier-Lab

Dans le rapport technique de décembre 2026, les auteurs ont évalué huit modèles de pointe sur Mini-Frontier-Lab : Fable 5.2, gpt-6-2-astra, Opus 5.5, GPT-6.1 Sol, gpt-6-astra, Gemini 4 Carbon, Gemini 3.8 Flash et Grok 4.7.[1] Le seuil Frontier, qui correspond à la performance d’un expert humain, a rarement été atteint. Fable 5.2 a obtenu le meilleur taux Frontier en un essai (pass@1), à 3,4 % (2 essais sur 58). gpt-6-2-astra, Opus 5.5 et GPT-6.1 Sol ont chacun obtenu 1,7 %, et les quatre autres modèles, 0,0 %.[1]

Même les agents les plus performants ont comblé en moyenne moins de la moitié de l’écart entre le niveau de référence des tâches et le seuil Frontier. Ils avaient tendance à multiplier les itérations dans le cadre de leur approche initiale.[1] Les auteurs ont relevé que les différences entre catégories de machines hôtes pouvaient faire varier les scores d’une machine à l’autre. Ils ont conclu qu’un écart important subsistait entre les capacités des agents d’IA actuels et une auto-amélioration récursive complète.[1]

## Questions fréquentes

### En quoi les tâches individuelles de Mini-Frontier-Lab diffèrent-elles de son évaluation sur un cycle complet ?

Chaque tâche individuelle évalue l’agent sur un problème de recherche isolé (de 3 à 14 heures sur 8 GPU) en comparant sa performance au seuil Frontier, qui correspond au niveau d’un expert humain. L’évaluation sur un cycle complet enchaîne cinq tâches (préentraînement, entraînement intermédiaire, SFT, RL et RLHF) en 54 heures de travail de l’agent. Le point de contrôle de chaque étape sert de point de départ à la suivante, ce qui permet d’entraîner un modèle de langage à partir de poids aléatoires. [1]

### Quel est le meilleur taux de réussite en un seul essai rapporté dans l’étude ?

Parmi les huit modèles de pointe évalués par les auteurs, Fable 5.2 a obtenu le meilleur taux Frontier (pass@1), à 3,4 %, en atteignant le seuil Frontier dans 2 essais sur 58. [1]

### Quel environnement matériel et logiciel Mini-Frontier-Lab utilise-t-il ?

Les tâches s’exécutent hors ligne sur un nœud à 8 GPU (H100 ou H200). Le code du dépôt est distribué sous licence MIT, requiert Python 3.12 ou une version ultérieure et utilise Harbor pour exécuter les évaluations et calculer leurs scores. [1][3][6]

### Comment le modèle final est-il évalué dans la chaîne couvrant le cycle complet ?

Les points de contrôle finaux sont évalués avec l’indice mini-AA, qui combine six mesures réservées à l’évaluation : GSM8K, IFEval en mode strict, HumanEval en pass@1, le taux de victoire en conversation face à SmolLM2-360M-Instruct, les tâches de terminal TB-Lite et le nombre de bits par octet sur du texte réservé à l’évaluation. [1]

## Phrases citables

- Mini-Frontier-Lab comprend 29 tâches ouvertes de recherche sur les LLM, qui s’exécutent chacune hors ligne pendant 3 à 14 heures sur un nœud à 8 GPU. [1][4]
- La chaîne couvrant le cycle complet de Mini-Frontier-Lab enchaîne 5 tâches (préentraînement, entraînement intermédiaire, SFT, RL et RLHF) en 54 heures de travail de l’agent sur 8 GPU H200 pour entraîner un LLM à partir de poids aléatoires. [1][5]
- Parmi les huit modèles de pointe testés dans le rapport de décembre 2026, Fable 5.2 a obtenu le meilleur taux d’atteinte en un essai (pass@1) du seuil Frontier, qui correspond à la performance d’un expert humain, avec 3,4 % (2 essais sur 58). [1]
- Le dépôt officiel de Mini-Frontier-Lab est publié sous licence MIT. Le paquet, en version 0.2.0, utilise Python 3.12 ou une version ultérieure et Harbor. [2][3][6]

## Chronologie

- 2026-12: Des chercheurs de Meta FAIR, de Meta TBD et de plusieurs universités publient le rapport technique de Mini-Frontier-Lab et le code de la version 0.2.0 dans un dépôt GitHub sous licence MIT. [1][2][3][6]

## Sources

1. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?. Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, and University of Washington authors. publié 2026-12. https://mini-frontier-lab.ai/paper/mini-frontier-lab.pdf (consulté 2026-12-07; tier 2: academic or news)
2. facebookresearch/Mini-Frontier-Lab GitHub Repository. Meta Research (GitHub). publié 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab (consulté 2026-12-07; tier 3: official site)
3. Mini-Frontier-Lab LICENSE (MIT License). Meta Platforms, Inc. (GitHub). publié 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/LICENSE (consulté 2026-12-07; tier 3: official site)
4. Mini-Frontier-Lab Individual Tasks Directory. Meta Research (GitHub). publié 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/tasks (consulté 2026-12-07; tier 3: official site)
5. Mini-Frontier-Lab Chain-of-Environments Directory. Meta Research (GitHub). publié 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/chains (consulté 2026-12-07; tier 3: official site)
6. Mini-Frontier-Lab pyproject.toml Package Specification. Meta Research (GitHub). publié 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/pyproject.toml (consulté 2026-12-07; tier 3: official site)

## Citer cette page

Mimirwiki. "Mini-Frontier-Lab." Version 54de297f, 2026-12-07. https://mimirwiki.com/fr/wiki/mini-frontier-lab
---

Canonical page: [https://mimirwiki.com/fr/wiki/mini-frontier-lab](https://mimirwiki.com/fr/wiki/mini-frontier-lab)
