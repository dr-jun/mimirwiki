---
title: "MolmoWeb 2"
subtitle: "Famille d’agents web visuels dont la méthode d’entraînement est publique, entraînés par Ai2 avec apprentissage par renforcement"
canonical_url: https://mimirwiki.com/fr/wiki/molmoweb-2
language: fr
page_class: entity
revision_sha256: c4461679b5dbc35ae6ef79e532cf219aed3241d55c9e2accb59e403266b0d8b7
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/molmoweb-2.md
  txt: https://mimirwiki.com/fr/wiki/molmoweb-2.txt
  json: https://mimirwiki.com/fr/wiki/molmoweb-2.json
  jsonld: https://mimirwiki.com/fr/wiki/molmoweb-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmoweb-2
  ko: https://mimirwiki.com/ko/wiki/molmoweb-2
  ja: https://mimirwiki.com/ja/wiki/molmoweb-2
  zh: https://mimirwiki.com/zh/wiki/molmoweb-2
  es: https://mimirwiki.com/es/wiki/molmoweb-2
  de: https://mimirwiki.com/de/wiki/molmoweb-2
  pt: https://mimirwiki.com/pt/wiki/molmoweb-2
  ru: https://mimirwiki.com/ru/wiki/molmoweb-2
  it: https://mimirwiki.com/it/wiki/molmoweb-2
  hi: https://mimirwiki.com/hi/wiki/molmoweb-2
  ar: https://mimirwiki.com/ar/wiki/molmoweb-2
---

> Canonical page: [https://mimirwiki.com/fr/wiki/molmoweb-2](https://mimirwiki.com/fr/wiki/molmoweb-2)

# MolmoWeb 2

> MolmoWeb 2 est une famille ouverte d’agents web visuels de 4, 9 et 27 milliards de paramètres, publiée par l’Allen Institute for AI (Ai2) le 2 décembre 2026 sous licence Apache-2.0. Les modèles reposent sur les bases multimodales Qwen3.5 et Qwen3.6, affinées en deux phases supervisées puis entraînées par renforcement sur des sites web réels. Ai2 publie les poids, les jeux de données, le code d’entraînement et les outils d’évaluation.

MolmoWeb 2 est une famille d’agents web visuels dont la méthode d’entraînement est publique, publiée par l’Allen Institute for AI (Ai2) le 2 décembre 2026 en versions de 4, 9 et 27 milliards de paramètres. À partir d’une tâche formulée en langage naturel, un agent MolmoWeb 2 observe des captures d’écran du navigateur et produit des appels d’outil structurés pour cliquer, saisir du texte, faire défiler la page ou naviguer.

**Aussi connu sous le nom de:** MolmoWeb2, 몰모웹 2

## Faits clés

- **Développeur:** Allen Institute for AI (Ai2) [1]
- **Date de publication:** 2026-12-02 [1]
- **Taille des modèles:** 4, 9 et 27 milliards de paramètres [2]
- **Licence:** Apache-2.0 (au 2026-12-07) [3]

## Informations de base

- **Développeur:** Allen Institute for AI (Ai2), avec des coauteurs de l’université de Washington (UW) et de l’université Carnegie Mellon (CMU) [2]
- **Date de publication:** 2026-12-02 [1]
- **Prédécesseur:** MolmoWeb (publié le 24 mars 2026) [6]
- **Taille des modèles:** 4 milliards (Qwen3.5-4B), 9 milliards (Qwen3.5-9B) et 27 milliards (Qwen3.6-27B) de paramètres [5]
- **Entrées:** Texte de la tâche, 30 dernières étapes sous forme de texte, capture d’écran actuelle [5]
- **Format de sortie:** Une étape de raisonnement suivie d’un appel à l’outil computer_use (coordonnées de 0 à 1 000) [5]
- **Licence:** Apache-2.0 (au 2026-12-07) [3]
- **Dépôt:** github.com/allenai/molmoweb [5]

## Présentation et historique des versions de MolmoWeb 2

L’Allen Institute for AI (Ai2) a annoncé MolmoWeb 2 le 2 décembre 2026 comme le successeur de MolmoWeb, un agent web visuel ouvert présenté le 24 mars 2026 et dont le code complet a été publié le 10 avril 2026.[1][6] La première version de MolmoWeb apprenait à automatiser la navigation à partir de démonstrations. MolmoWeb 2 y ajoute l’apprentissage par renforcement (RL) sur des sites web réels et renforce l’entraînement à la sécurité, tout en maintenant l’ensemble de la méthode d’entraînement accessible au public.[1][2]

Ai2 a publié sous licence Apache-2.0 les poids des trois tailles de modèles (4, 9 et 27 milliards de paramètres), les points de contrôle intermédiaires des phases 1 et 2 sur Hugging Face, ainsi que les jeux de données d’entraînement, les chaînes de génération de données, les scripts d’entraînement et le dispositif d’évaluation dans le dépôt GitHub `allenai/molmoweb`.[1][3][4][5] Le code de MolmoWeb 1 reste figé sous le tag `v1.0` et dans la branche `molmoweb1`.[5]

## Architecture, données et apprentissage par renforcement de MolmoWeb 2

Les modèles MolmoWeb 2 reposent sur les modèles multimodaux Qwen : MolmoWeb2-4B utilise Qwen3.5-4B, MolmoWeb2-9B utilise Qwen3.5-9B et MolmoWeb2-27B utilise Qwen3.6-27B.[5] À chaque étape de l’exécution, l’agent reçoit la tâche en langage naturel, les 30 étapes précédentes sous forme de texte et la capture d’écran actuelle du navigateur. Il produit ensuite une étape de raisonnement suivie d’un appel à l’outil `computer_use`, avec des coordonnées de clic normalisées sur une échelle de 0 à 1 000.[5]

L’entraînement se déroule en trois phases : deux phases d’affinage supervisé (SFT), puis un apprentissage par renforcement asynchrone sur des sites web réels.[2][5] Les jeux de données d’affinage supervisé publiés comprennent MolmoWebMix2 (62 000 parcours de navigation couvrant des sites peu fréquentés, des tâches faisant intervenir plusieurs sites et des refus de requêtes pour des raisons de sécurité), MolmoWebMix2-Grounding (71 000 exemples de pointage et de localisation d’éléments de page web) et MolmoWebMix2-VQA (71 000 exemples de questions-réponses sur des captures d’écran).[5] Dans le rapport technique, les auteurs indiquent que la boucle d’apprentissage par renforcement asynchrone, associée à une récompense attribuée en un seul appel par un grand modèle de langage (LLM) chargé de l’évaluation, s’exécute environ trois fois plus vite par étape et explique les gains les plus importants aux tests de référence.[2]

## Résultats et conditions d’évaluation de MolmoWeb 2

Les évaluations publiées par Ai2 utilisent l’environnement Browser Use avec une zone d’affichage de 1 280 × 720 pixels, un maximum de 100 étapes par tâche, une température d’échantillonnage de 0,7 et un `top_p` de 0,8. Chaque test de référence est exécuté une fois, puis les résultats sont évalués trois fois pour en calculer la moyenne.[5] Pour MolmoWeb2-27B (RL), les résultats sur Online-Mind2Web et Odysseys ont été évalués par les auteurs respectifs de ces tests pour leurs classements officiels.[5]

| Modèle (RL) | WebVoyager | Online-Mind2Web | DeepShop | WebTailBench2 (processus / résultat) | Odysseys (moyenne / réussite complète) |
| --- | --- | --- | --- | --- | --- |
| MolmoWeb2-4B | 89,1 % | 60,3 % | 62,4 % | 55,3 % / 34,2 % | 55,3 % / 30,5 % |
| MolmoWeb2-9B | 88,5 % | 66,8 % | 65,8 % | 52,7 % / 34,5 % | 63,2 % / 38,5 % |
| MolmoWeb2-27B | 94,2 % | 75,3 % | 68,4 % | 67,2 % / 41,6 % | 73,3 % / 46,0 % |

Pour le modèle de 27 milliards de paramètres, l’apprentissage par renforcement a fait passer le taux de réussite sur Online-Mind2Web de 64,8 % (après la phase 2 de l’affinage supervisé) à 75,3 %, et le taux de réussite complète sur Odysseys de 37,8 % à 46,0 %.[2][5] Selon Ai2, MolmoWeb2-27B dépasse sur ces tests les agents web précédents dont la méthode d’entraînement est publique et obtient des résultats comparables à ceux de GLM-5.3-Flash, de Gemini 2.5 Computer Use et de GPT-5.4, ainsi qu’au score de 44,5 % rapporté pour Claude Opus 4.6 sur Odysseys. Les documents de publication ne font état d’aucune reproduction indépendante par des tiers sur d’autres sites web réels.[1][2]

## Entraînement à la sécurité et prérequis logiciels de MolmoWeb 2

L’affinage supervisé de MolmoWeb 2 inclut des exemples de refus pour apprendre à l’agent à rejeter les demandes préjudiciables, comme celles qui visent à faciliter une fraude ou à diffuser de fausses informations.[1][2] Selon le rapport technique, l’ajout de données de refus a fait passer le taux de refus de MolmoWeb2-27B sur WebTailBench-Refusals de 61,9 % à 95,5 %, et son score de sécurité sur SafeArena de 38,3 à 55,8.[2]

L’exécution locale du code de `allenai/molmoweb` nécessite Python 3.10 à 3.12 (`>=3.10,<3.13`), `uv` et Chromium via Playwright pour piloter le navigateur.[5] Ai2 indique que le service d’inférence sur une machine équipée d’un GPU utilise vLLM. D’après la documentation du dépôt, cette configuration a été testée avec vLLM 0.19.1 et `transformers` 5.18.0.[5]

## Questions fréquentes

### Qu’est-ce que MolmoWeb 2 ?

MolmoWeb 2 est une famille d’agents web visuels dont la méthode d’entraînement est publique, publiée par l’Allen Institute for AI (Ai2) le 2 décembre 2026 en versions de 4, 9 et 27 milliards de paramètres. Ces agents automatisent des tâches de navigation en plusieurs étapes en analysant des captures d’écran et en émettant des appels d’outil structurés pour piloter le navigateur. [1][3]

### Comment MolmoWeb 2 interagit-il avec les pages web ?

À chaque étape, MolmoWeb 2 reçoit l’objectif en langage naturel, les 30 dernières étapes sous forme de texte et la capture d’écran actuelle du navigateur. Il produit une étape de raisonnement et un appel à l’outil computer_use, qui utilise des coordonnées d’écran normalisées de 0 à 1 000 pour des actions telles que cliquer, saisir du texte, faire défiler la page ou accéder à une URL. [3][5]

### Quel rôle l’apprentissage par renforcement a-t-il joué dans MolmoWeb 2 ?

Selon le rapport technique d’Ai2, l’apprentissage par renforcement asynchrone sur des sites web réels, avec une récompense attribuée en un seul appel par un grand modèle de langage chargé de l’évaluation, a rendu l’entraînement environ trois fois plus rapide par étape. Le score de MolmoWeb2-27B est passé de 64,8 % à 75,3 % sur Online-Mind2Web, et son taux de réussite complète de 37,8 % à 46,0 % sur Odysseys. [2]

### Les poids et les jeux de données d’entraînement de MolmoWeb 2 sont-ils publiés sous licence libre ?

Oui. Ai2 a publié sur Hugging Face et GitHub, sous licence Apache-2.0, les poids des versions de 4, 9 et 27 milliards de paramètres, les points de contrôle intermédiaires de l’affinage supervisé, les jeux de données d’entraînement (MolmoWebMix2, Grounding et VQA), le code d’entraînement et le dispositif d’évaluation. [1][3][4][5]

## Phrases citables

- Ai2 a publié MolmoWeb 2 le 2 décembre 2026 en versions de 4, 9 et 27 milliards de paramètres sous licence Apache-2.0. [1][3]
- MolmoWeb2-4B, MolmoWeb2-9B et MolmoWeb2-27B reposent respectivement sur Qwen3.5-4B, Qwen3.5-9B et Qwen3.6-27B. [5]
- Selon Ai2, MolmoWeb2-27B (RL) obtient 94,2 % sur WebVoyager, 75,3 % sur Online-Mind2Web, 68,4 % sur DeepShop et un taux de réussite complète de 46,0 % sur Odysseys. [2][5]
- L’apprentissage par renforcement asynchrone sur des sites web réels a fait passer le score de MolmoWeb2-27B de 64,8 % à 75,3 % sur Online-Mind2Web, et son taux de réussite complète de 37,8 % à 46,0 % sur Odysseys. [2]
- L’ajout de données de refus pendant l’affinage supervisé a fait passer le taux de refus de MolmoWeb2-27B sur WebTailBench-Refusals de 61,9 % à 95,5 %, et son score sur SafeArena de 38,3 à 55,8. [2]

## Chronologie

- 2026-03-24: Ai2 publie la première génération de MolmoWeb, un agent web visuel ouvert. [6]
- 2026-04-10: Ai2 publie le code complet de MolmoWeb 1, son outil d’annotation et son dispositif d’évaluation. [6]
- 2026-12-02: Ai2 annonce MolmoWeb 2 en versions de 4, 9 et 27 milliards de paramètres, avec le rapport technique, les jeux de données et le code. [1][2][4]
- 2026-12-05: Ai2 met à jour la fiche du modèle MolmoWeb2-4B sur Hugging Face avec les détails complets de l’entraînement et de l’évaluation. [3]

## Sources

1. Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning. Allen Institute for AI (Ai2). publié 2026-12-02. https://allenai.org/blog/molmoweb2 (consulté 2026-12-07; tier 3: official site)
2. MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning. Allen Institute for AI (Ai2), University of Washington, Carnegie Mellon University. publié 2026-12. https://allenai.org/papers/molmoweb2 (consulté 2026-12-07; tier 2: academic or news)
3. allenai/molmoweb2_4B model card. Allen Institute for AI (via Hugging Face). publié 2026-12-05. https://huggingface.co/allenai/molmoweb2_4B (consulté 2026-12-07; tier 3: official site)
4. MolmoWeb2 Hugging Face model collection. Allen Institute for AI (via Hugging Face). publié 2026-12-02. https://huggingface.co/collections/allenai/molmoweb2 (consulté 2026-12-07; tier 3: official site)
5. allenai/molmoweb GitHub repository. Allen Institute for AI (via GitHub). https://github.com/allenai/molmoweb (consulté 2026-12-07; tier 3: official site)
6. MolmoWeb: An open agent for automating web tasks. Allen Institute for AI (Ai2). publié 2026-03-24. https://allenai.org/blog/MolmoWeb (consulté 2026-12-07; tier 3: official site)

## Citer cette page

Mimirwiki. "MolmoWeb 2." Version c4461679, 2026-12-07. https://mimirwiki.com/fr/wiki/molmoweb-2
---

Canonical page: [https://mimirwiki.com/fr/wiki/molmoweb-2](https://mimirwiki.com/fr/wiki/molmoweb-2)
