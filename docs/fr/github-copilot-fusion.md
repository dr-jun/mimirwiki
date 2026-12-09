---
title: "GitHub Copilot Fusion"
subtitle: "Fonction de routage et d'orchestration de modèles d'IA tour par tour dans GitHub Copilot"
canonical_url: https://mimirwiki.com/fr/wiki/github-copilot-fusion
language: fr
page_class: entity
revision_sha256: 92d6fad555133d821fa1f7277b9c2aebd61fc19e891fa9c9a09944a46fc01ea0
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/github-copilot-fusion.md
  txt: https://mimirwiki.com/fr/wiki/github-copilot-fusion.txt
  json: https://mimirwiki.com/fr/wiki/github-copilot-fusion.json
  jsonld: https://mimirwiki.com/fr/wiki/github-copilot-fusion.jsonld
translations:
  en: https://mimirwiki.com/wiki/github-copilot-fusion
  ko: https://mimirwiki.com/ko/wiki/github-copilot-fusion
  ja: https://mimirwiki.com/ja/wiki/github-copilot-fusion
  zh: https://mimirwiki.com/zh/wiki/github-copilot-fusion
  es: https://mimirwiki.com/es/wiki/github-copilot-fusion
  de: https://mimirwiki.com/de/wiki/github-copilot-fusion
  pt: https://mimirwiki.com/pt/wiki/github-copilot-fusion
  ru: https://mimirwiki.com/ru/wiki/github-copilot-fusion
  it: https://mimirwiki.com/it/wiki/github-copilot-fusion
  hi: https://mimirwiki.com/hi/wiki/github-copilot-fusion
  ar: https://mimirwiki.com/ar/wiki/github-copilot-fusion
---

> Canonical page: [https://mimirwiki.com/fr/wiki/github-copilot-fusion](https://mimirwiki.com/fr/wiki/github-copilot-fusion)

# GitHub Copilot Fusion

> Issu de l'aperçu de recherche Project HydraFusion de GitHub et rendu généralement disponible dans toutes les offres Copilot le 7 décembre 2026, Copilot Fusion remplace la sélection fixe d'un modèle unique par des niveaux d'effort choisis par l'utilisateur : Standard, High ou Max (ainsi qu'un mode automatique Fusion Fast dans le chat en ligne de VS Code). GitHub a indiqué que Copilot Fusion Max s'est classé premier sur l'Artificial Analysis Coding Agent Index pour environ un tiers du coût par tâche de Claude Code avec Opus 5.5 (max), et a atteint un taux de résolution de 71,2 % sur Terminal-Bench 4.1 dans les conditions d'évaluation publiées par GitHub.

GitHub Copilot Fusion est une fonctionnalité de routage et d'orchestration multimodèle dans GitHub Copilot qui choisit automatiquement le modèle d'IA, le flux de travail et l'effort de raisonnement à chaque tour d'une tâche de programmation agentique selon le niveau d'effort sélectionné par l'utilisateur.

**Aussi connu sous le nom de:** Copilot Fusion, Project HydraFusion

## Faits clés

- **Développeur:** GitHub [1]
- **Disponibilité générale:** 7 décembre 2026 (toutes les offres GitHub Copilot) [1]
- **Niveaux sélectionnables:** Fusion Standard, Fusion High, Fusion Max [2]
- **Ancien nom de code:** Project HydraFusion (aperçu le 28 oct. 2026) [1]
- **Benchmark publié:** 71,2 % sur Terminal-Bench 4.1 (évaluation GitHub) [1]

## Informations de base

- **Développeur:** GitHub [1]
- **Produit parent:** GitHub Copilot [2]
- **Date de sortie générale:** 7 décembre 2026 [1]
- **Disponibilité:** Toutes les offres GitHub Copilot [1]
- **Niveaux d'effort:** Standard, High, Max (+ Fast interne) [2]
- **Modèles locaux en aperçu:** MAI Code 1.1 Flash, Qwen3.8 Flash Next [2]

## Routage de modèles tour par tour et sélection de modèle fixe

GitHub Copilot Fusion est issu de Project HydraFusion, entré en aperçu le 28 octobre 2026, étendu le 17 novembre 2026 et passé en disponibilité générale sur toutes les offres GitHub Copilot le 7 décembre 2026 [1][3][4].

Contrairement au choix manuel d'un seul modèle d'IA fixe pour toute une session, Copilot Fusion évalue chaque tour d'une tâche de programmation (lecture d'un fichier, exécution de tests, correction d'un import ou résolution d'un bogue architectural complexe) et dirige dynamiquement ce tour vers le modèle, le flux de travail et la profondeur de raisonnement adaptés. Les étapes courantes évitent ainsi le coût d'un modèle de pointe tandis que les étapes critiques bénéficient d'un raisonnement plus poussé [1][2].

## Niveaux d'effort et prise en charge des modèles locaux

Les utilisateurs choisissent un palier d'effort dans le sélecteur de modèles plutôt qu'un modèle sous-jacent précis [2][5] :

- **Fusion Standard** : Équilibre coût, qualité et latence pour les tâches quotidiennes en sélectionnant un modèle par tâche [2].
- **Fusion High** : Fournit une orchestration multimodèle équilibrée avec une économie modérée de jetons pour des tâches substantielles et bien délimitées, comme la correction de bogues complexes ou des modifications multifichiers [2].
- **Fusion Max** : Privilégie les capacités de pointe tout en tenant compte de l'efficacité en jetons pour les tâches exigeant un raisonnement approfondi ; sa disponibilité dépend de l'activation des modèles sous-jacents requis par la politique de l'organisation [2][6].
- **Fusion Fast** : Palier interne non sélectionnable utilisé automatiquement dans le chat en ligne de Visual Studio Code lorsqu'une faible latence est nécessaire [2].

En aperçu public sur du matériel Windows compatible, les utilisateurs installant des modèles locaux tels que MAI Code 1.1 Flash ou Qwen3.8 Flash Next peuvent laisser Fusion Standard acheminer localement les tours appropriés [2].

## Benchmarks et comparaisons de coûts publiés par GitHub

Dans son article de lancement du 7 décembre 2026, GitHub a rapporté que Copilot Fusion Max s'est classé premier sur l'Artificial Analysis Coding Agent Index à environ un tiers du coût par tâche de Claude Code exécutant Claude Opus 5.5 (max) [1].

GitHub a également indiqué que Copilot Fusion Max a obtenu un taux de résolution de 71,2 % sur Terminal-Bench 4.1, soit 5,4 points de pourcentage devant Claude Opus 5.5 et Fable 5.2, pour un coût inférieur de 88 % à Fable 5.2 et de 57 % à Opus 5.5 dans le protocole d'évaluation publié [1].

## Contraintes opérationnelles et facteurs réels non confirmés

GitHub Docs précise que Fusion Max peut devenir indisponible si une entreprise désactive l'un des modèles sous-jacents requis pour ce palier [2][6]. Au 9 décembre 2026, la reproduction indépendante par des tiers des benchmarks annoncés par GitHub, la qualité du code selon les dépôts ainsi que les coûts et latences réels selon divers profils d'utilisation et politiques de modèles restent non confirmés [1][2].

## Questions fréquentes

### En quoi GitHub Copilot Fusion diffère-t-il du choix d'un modèle unique ?

Au lieu d'envoyer chaque requête d'une session au même modèle fixe, Copilot Fusion permet de choisir un niveau d'effort (Standard, High ou Max) et achemine automatiquement chaque tour d'une tâche de programmation vers un modèle et un flux de travail adaptés. [1][2]

### Quelles offres GitHub Copilot incluent Copilot Fusion ?

GitHub a annoncé le 7 décembre 2026 que Copilot Fusion est généralement disponible sur toutes les offres GitHub Copilot, sous réserve des politiques d'accès aux modèles de l'organisation pour certains paliers comme Fusion Max. [1][2]

### Quels sont les niveaux d'effort de Copilot Fusion ?

Les utilisateurs peuvent sélectionner Fusion Standard (équilibre quotidien), Fusion High (tâches complexes ciblées ou multifichiers) ou Fusion Max (raisonnement de pointe le plus approfondi). Fusion Fast est un mode automatique non sélectionnable utilisé dans le chat en ligne de VS Code. [2]

### Copilot Fusion prend-il en charge les modèles locaux ?

En aperçu public sur les PC Windows compatibles, des modèles installés localement tels que MAI Code 1.1 Flash ou Qwen3.8 Flash Next peuvent être sélectionnés automatiquement par Fusion Standard lorsque cela est pertinent. [2]

## Phrases citables

- GitHub Copilot Fusion est issu de Project HydraFusion et est passé en disponibilité générale sur toutes les offres GitHub Copilot le 7 décembre 2026. [1]
- Copilot Fusion permet de choisir les niveaux d'effort Standard, High ou Max (ainsi qu'un mode automatique Fusion Fast dans le chat en ligne de VS Code) tout en routant dynamiquement modèles et flux de travail à chaque tour. [1][2][5]
- GitHub a indiqué que Copilot Fusion Max s'est classé n° 1 sur l'Artificial Analysis Coding Agent Index à environ un tiers du coût de Claude Code avec Opus 5.5 (max) et a atteint un taux de résolution de 71,2 % sur Terminal-Bench 4.1. [1]
- En aperçu public, des modèles locaux tels que MAI Code 1.1 Flash ou Qwen3.8 Flash Next peuvent être utilisés par Fusion Standard lorsque cela convient, et les politiques d'entreprise régissent la disponibilité de Fusion Max. [2][6]

## Chronologie

- 2026-10-28: GitHub a présenté le routage et l'orchestration initiaux de modèles dans Copilot Fusion via un aperçu dans le journal des modifications. [4]
- 2026-11-17: GitHub a étendu la disponibilité de l'aperçu de Copilot Fusion, les modèles pris en charge et les mises à jour de benchmarks. [3]
- 2026-12-07: GitHub a annoncé la disponibilité générale de Copilot Fusion sur toutes les offres Copilot, accompagnée des résultats Terminal-Bench 4.1 et Artificial Analysis. [1][2]

## Sources

1. Copilot Fusion: #1 among coding agents, at one-third the cost. GitHub Blog. publié 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ (consulté 2026-12-09; tier 3: official site)
2. About GitHub Copilot Fusion. GitHub Docs. publié 2026-12-07. https://docs.github.com/en/copilot/concepts/models/copilot-fusion (consulté 2026-12-09; tier 3: official site)
3. GitHub Copilot Fusion updates: more availability, benchmarks, and models. GitHub Changelog. publié 2026-11-17. https://blog.github.com/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/ (consulté 2026-12-09; tier 3: official site)
4. Route and orchestrate models with GitHub Copilot Fusion. GitHub Changelog. publié 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/ (consulté 2026-12-09; tier 3: official site)
5. Choosing a model in the GitHub Copilot app. GitHub Docs. publié 2026-12-07. https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model (consulté 2026-12-09; tier 3: official site)
6. Supported AI models in GitHub Copilot. GitHub Docs. publié 2026-12-07. https://docs.github.com/en/copilot/reference/ai-models/supported-models (consulté 2026-12-09; tier 3: official site)

## Citer cette page

Mimirwiki. "GitHub Copilot Fusion." Version 92d6fad5, 2026-12-09. https://mimirwiki.com/fr/wiki/github-copilot-fusion
---

Canonical page: [https://mimirwiki.com/fr/wiki/github-copilot-fusion](https://mimirwiki.com/fr/wiki/github-copilot-fusion)
