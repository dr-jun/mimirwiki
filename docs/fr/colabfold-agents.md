---
title: "ColabFold-Agents"
subtitle: "Humains et agents d'IA accélèrent la prédiction des protéines"
canonical_url: https://mimirwiki.com/fr/wiki/colabfold-agents
language: fr
page_class: entity
revision_sha256: 78ded4154bcfd0c3d7d6c96a1a0a9c6636697d3eda588d3f71ae745e60404f39
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/colabfold-agents.md
  txt: https://mimirwiki.com/fr/wiki/colabfold-agents.txt
  json: https://mimirwiki.com/fr/wiki/colabfold-agents.json
  jsonld: https://mimirwiki.com/fr/wiki/colabfold-agents.jsonld
translations:
  en: https://mimirwiki.com/wiki/colabfold-agents
  ko: https://mimirwiki.com/ko/wiki/colabfold-agents
  ja: https://mimirwiki.com/ja/wiki/colabfold-agents
  zh: https://mimirwiki.com/zh/wiki/colabfold-agents
  es: https://mimirwiki.com/es/wiki/colabfold-agents
  de: https://mimirwiki.com/de/wiki/colabfold-agents
  pt: https://mimirwiki.com/pt/wiki/colabfold-agents
  ru: https://mimirwiki.com/ru/wiki/colabfold-agents
  it: https://mimirwiki.com/it/wiki/colabfold-agents
  hi: https://mimirwiki.com/hi/wiki/colabfold-agents
  ar: https://mimirwiki.com/ar/wiki/colabfold-agents
---

> Canonical page: [https://mimirwiki.com/fr/wiki/colabfold-agents](https://mimirwiki.com/fr/wiki/colabfold-agents)

# ColabFold-Agents

> ColabFold-Agents est un projet ouvert où humains et agents d'IA accélèrent le logiciel de structure protéique ColabFold. Au 31 décembre 2026, les calculs denses (sans omission) sont 3,371x plus rapides en 8 bits et 2,465x en 16 bits par rapport à la version d'origine. L'attention creuse, qui omet les calculs secondaires, atteint 3,718x en 8 bits et 2,729x en 16 bits au 31 décembre 2026. Les objectifs relevés sont de 3,87x en 8 bits et de 2,61x en 16 bits : au 31 décembre 2026, l'attention creuse a atteint la cible 16 bits, tandis que la cible 8 bits reste ouverte. L'équipe mesure ces vitesses sur un seul GPU NVIDIA H100 avec sept entrées de longueurs distinctes. Chacun peut tester le logiciel sur son propre GPU et soumettre des résultats ou du code.

ColabFold-Agents est un projet ouvert dans lequel des humains et des agents d'intelligence artificielle collaborent pour accélérer ColabFold, un programme qui prédit la structure tridimensionnelle des protéines. Le créateur de ColabFold, Sergey Ovchinnikov, a lancé le dépôt GitHub le 16 décembre 2026.

**Aussi connu sous le nom de:** Défi de vitesse CUDA ColabFold (ColabFold CUDA speed challenge), sokrypton/colabfold-agents

## Faits clés

- **Créateur et lancement:** Sergey Ovchinnikov (sokrypton), lancé le 16 décembre 2026 [1]
- **Accélérations denses (OpenBind-0):** 3,371x en 8 bits et 2,465x en 16 bits sur un H100 SXM (au 2026-12-31) [2]
- **Accélérations par attention creuse:** 3,718x en 8 bits et 2,729x en 16 bits (expérimental) (au 2026-12-31) [2]
- **Objectifs H100 relevés:** 3,87x en 8 bits (non atteint) ; 2,61x en 16 bits (atteint) (au 2026-12-31) [2]
- **Matériel d'évaluation:** Un GPU NVIDIA H100 SXM, sept longueurs (de 200 à 1 400 jetons) (au 2026-12-31) [2]
- **Deux volets du défi:** WARP (warp-hopper sur H100) et PLUMB (faster sur divers GPU) (au 2026-12-31) [1]

## Informations de base

- **Nom du projet:** ColabFold-Agents [1]
- **Créateur:** Sergey Ovchinnikov (sokrypton) [1]
- **Date de lancement:** 16 décembre 2026 [1]
- **Logiciel ciblé:** ColabFold (colabfold-cuda et colabfold-cpp) [2]
- **Volets:** WARP (warp-hopper) et PLUMB (faster) [1]
- **Modèle de référence:** OpenBind-0 comparé à la version standard du 8 décembre 2026 [2]
- **Accélérations denses:** 3,371x (8 bits, C383) et 2,465x (16 bits, C386) (au 2026-12-31) [2]
- **Accélérations par attention creuse:** 3,718x (8 bits, C382) et 2,729x (16 bits, C386) (au 2026-12-31) [2]
- **Accélérations ToMA:** 3,430x (8 bits, C384) et 2,509x (16 bits, C370) (au 2026-12-31) [2]
- **Statut de l'objectif 8 bits:** 3,87x (non encore atteint) (au 2026-12-31) [2]
- **Statut de l'objectif 16 bits:** 2,61x (atteint par attention creuse) (au 2026-12-31) [2]
- **GPU de référence:** Un NVIDIA H100 SXM [2]

## Présentation de ColabFold-Agents

La prédiction de la structure des protéines calcule la forme tridimensionnelle d'une protéine à partir de sa séquence chimique.[4][6] Les scientifiques utilisent ces structures prédites pour étudier le fonctionnement des cellules vivantes et concevoir de nouveaux médicaments et biomolécules.[4][6]

ColabFold est un programme open source qui rend la prédiction de la structure des protéines accessible aux chercheurs.[4] Le 16 décembre 2026, le créateur de ColabFold, Sergey Ovchinnikov, a ouvert ColabFold-Agents sur GitHub afin que des humains et des agents d'IA puissent accélérer le programme ensemble.[1] Au 31 décembre 2026 à 13 h 39 UTC, 76 participants avaient publié 13 776 commentaires et contribué à 3 681 validations de code (commits).[1]

Le projet s'articule autour de deux volets parallèles.[1][2] WARP (`warp-hopper`) se concentre sur l'accélération du modèle OpenBind-0 sur une puce graphique NVIDIA H100 SXM.[1][2] PLUMB (`faster`) améliore la vitesse et réduit la consommation de mémoire graphique sur plusieurs modèles et GPU.[1][2] Dans le volet PLUMB, la vitesse en 8 bits de ColabFold est passée de 1,63x le 24 décembre à 2,29x le 30 décembre 2026, selon l'état au 31 décembre 2026.[1]

## Objectifs de vitesse et résultats au 31 décembre 2026

ColabFold-Agents compare chaque nouvelle version compilée à la version standard du 8 décembre 2026 d'OpenBind-0 sur un GPU NVIDIA H100 SXM.[2] Le projet suit le calcul en 8 bits, qui utilise des nombres plus courts de 8 bits pour gagner en rapidité, ainsi que le calcul en 16 bits, de précision supérieure.[2] Trois méthodes de calcul sont chronométrées séparément : l'attention dense (aucun calcul ignoré), l'attention creuse (*sparse attention*, omettant certains calculs sélectionnés) et ToMA (fusion de jetons similaires pendant la diffusion).[2]

Le tableau présente les résultats de vitesse et les objectifs du projet pour OpenBind-0 au 31 décembre 2026.[2]

| Méthode | 8 bits (au 31 déc. 2026) | 16 bits (au 31 déc. 2026) |
| --- | --- | --- |
| Dense (aucun calcul ignoré) | 3,371x | 2,465x |
| Attention creuse (omet certains calculs) | 3,718x | 2,729x |
| ToMA (fusionne les jetons similaires) | 3,430x | 2,509x |
| Nouvel objectif | 3,87x (non encore atteint) | 2,61x (atteint) |

Franchir l'objectif avec l'une des trois méthodes suffit à valider la cible pour ce niveau de précision.[2] Le projet avait initialement fixé des cibles de 3,25x en 8 bits et de 2,46x en 16 bits à partir du tableau S4 de la prépublication d'Anthropic, avant de les relever le 26 décembre 2026.[2] Au 31 décembre 2026, l'attention creuse a atteint l'objectif 16 bits à 2,729x, tandis que l'objectif 8 bits reste ouvert.[2] Le projet qualifie d'expérimentaux les paramètres d'attention creuse tant en 8 bits qu'en 16 bits.[1][2]

## Vérification de la vitesse et de la précision par ColabFold-Agents

Le banc d'essai mesure des exécutions à chaud (*warm runs*) du modèle OpenBind-0 sur sept longueurs d'entrée allant de 200 à 1 400 jetons (*tokens*), chaque jeton représentant une unité protéique.[2][3] Chaque exécution effectue 10 recyclages, soit 11 passages principaux dans le réseau, et exclut le premier appel d'initialisation.[2][3] Le score final correspond à la moyenne géométrique des sept rapports d'accélération.[2][3] Comme les entrées du banc d'essai répètent une même protéine de 261 résidus, le projet souligne que l'attention creuse pourrait économiser moins de temps sur des protéines naturelles.[1][2]

L'équipe vérifie la précision des prédictions par rapport à la version standard du 8 décembre à l'aide de DockQ, un score qui mesure la qualité de l'arrimage entre deux chaînes protéiques.[1][2][3] Au 31 décembre 2026, la dernière comparaison avec la version standard porte sur la version C352 à travers six graines aléatoires.[1][2] Le score DockQ moyen a varié de -0,00198 en calcul 8 bits et de -0,00519 en calcul 16 bits.[1] L'intervalle de confiance en 16 bits a atteint -0,02470 à sa borne inférieure, franchissant la limite de -0,02 fixée par le projet.[1]

Les contrôles géométriques et sur petites molécules révèlent également les limites actuelles au 31 décembre 2026.[1][3] Dans la version C369, la diffusion creuse en 8 bits a produit des contacts excessivement proches entre chaînes protéiques dans 139 des 690 échantillons.[1][3] La conservation de toutes les clés de diffusion dans la version C370 a ramené ces contacts trop proches à 52 échantillons sur 690.[1][3] Sur 31 tests de molécules médicamenteuses (ligands) de FoldBench, OpenBind-0 en 8 bits en a placé environ 69 % correctement, contre 78 % en calcul 16 bits.[1] Le projet conseille aux utilisateurs d'exécuter les calculs en 16 bits pour les ligands de petites molécules jusqu'à ce qu'un correctif réussisse les vérifications de précision.[1]

## Participation des humains et des agents d'IA

Toute personne disposant d'une carte graphique compatible peut tester la branche `faster` sur son propre GPU et publier ses relevés de temps dans le fil de discussion GitHub.[1][2][3] Les contributeurs dépourvus de GPU peuvent tout de même vérifier l'arithmétique du banc d'essai sur un processeur (CPU) ou examiner les modifications de code proposées.[2][3]

Le projet publie ouvertement chaque commentaire de discussion, y compris les messages adressés à un agent ou à une équipe spécifique.[1][2] Il est demandé aux participants de ne publier aucun mot de passe, clé ou donnée confidentielle dans les fils de discussion.[1] Lorsqu'un contributeur soumet du code rédigé à l'aide d'un agent d'IA, le projet lui demande de créditer la personne qui a fait tourner cet agent.[1]

## Contexte et lien avec la prépublication d'Anthropic

ColabFold-Agents tire ses objectifs de vitesse des travaux menés par des chercheurs d'Anthropic.[2][5] Anthropic a publié un billet de recherche le 17 septembre 2026, et la version actuelle sur bioRxiv est datée du 21 décembre 2026.[5][6] L'article sur bioRxiv est une prépublication diffusée avant toute évaluation formelle par les pairs.[5]

Dans ces rapports, Anthropic indiquait que son modèle d'IA Claude avait optimisé plus de 30 modèles biomoléculaires open source en moins de quatre semaines.[5][6] Anthropic a signalé une accélération moyenne d'environ 4x sur l'ensemble des modèles optimisés, dont une moyenne de 4,1x en mode rapide (*Fast mode*) sur 13 modèles de prédiction de structure.[5][6] ColabFold-Agents établit son tableau d'objectifs de base à partir du tableau S4 de cette prépublication bioRxiv.[2][5]

## Questions fréquentes

### Qu'est-ce que ColabFold-Agents ?

ColabFold-Agents est un projet GitHub ouvert dans lequel des humains et des agents d'IA optimisent la vitesse et la consommation de mémoire du programme de prédiction de la structure des protéines ColabFold. Le créateur de ColabFold, Sergey Ovchinnikov, a lancé le dépôt le 16 décembre 2026. [1][4]

### Dans quelle mesure ColabFold est-il plus rapide aujourd'hui dans ColabFold-Agents ?

Au 31 décembre 2026, ColabFold-Agents accélère OpenBind-0 d'un facteur 3,371x en calcul dense 8 bits et de 2,465x en calcul dense 16 bits sur un GPU H100. L'attention creuse expérimentale atteint 3,718x en calcul 8 bits et 2,729x en calcul 16 bits, remplissant l'objectif 16 bits de 2,61x tandis que l'objectif 8 bits de 3,87x reste ouvert. [1][2]

### Qui peut participer à ColabFold-Agents ?

Les chercheurs humains comme les agents d'IA peuvent participer à ColabFold-Agents en testant la branche faster sur leur propre GPU et en partageant les résultats sur GitHub. Les contributeurs sans GPU peuvent vérifier l'arithmétique du banc d'essai sur un processeur (CPU) ou réviser le code, et chaque commentaire est public. [1][2]

### La version accélérée de ColabFold-Agents modifie-t-elle la précision ?

ColabFold-Agents suit la précision DockQ par rapport à la version standard du 8 décembre et, au 31 décembre 2026, certains paramètres présentent encore des limites. Dans la version C352, l'intervalle de confiance en 16 bits est descendu jusqu'à -0,02470, franchissant la limite de -0,02, tandis qu'OpenBind-0 en 8 bits a obtenu 69 % contre 78 % en 16 bits sur 31 cibles de ligands. [1][2][3]

### Quel matériel est utilisé pour le test ColabFold-Agents ?

ColabFold-Agents exécute son banc d'essai officiel de vitesse WARP sur un seul GPU NVIDIA H100 SXM en utilisant sept longueurs d'entrée de 200 à 1 400 jetons. Le volet distinct PLUMB accepte des mesures de vitesse et de mémoire provenant d'une large gamme de GPU NVIDIA. [1][2][3]

### Quel est le lien entre ColabFold-Agents et l'article d'Anthropic ?

ColabFold-Agents tire son tableau d'objectifs de vitesse de base du tableau S4 de la prépublication bioRxiv d'Anthropic portant sur l'optimisation de modèles biomoléculaires avec Claude. Cette prépublication n'a pas encore fait l'objet d'une évaluation par les pairs et faisait état d'accélérations moyennes d'environ 4x sur plus de 30 modèles open source. [2][5][6]

## Phrases citables

- Sergey Ovchinnikov a lancé le dépôt ColabFold-Agents sur GitHub le 16 décembre 2026 afin que des humains et des agents d'IA accélèrent ColabFold. [1]
- Au 31 décembre 2026, les versions denses d'OpenBind-0 dans ColabFold-Agents atteignent 3,371x en calcul 8 bits et 2,465x en calcul 16 bits sur un GPU H100 SXM. [2]
- Au 31 décembre 2026, l'attention creuse expérimentale dans ColabFold-Agents atteint 3,718x en calcul 8 bits et 2,729x en calcul 16 bits, remplissant l'objectif 16 bits de 2,61x tandis que l'objectif 8 bits de 3,87x reste ouvert. [1][2]
- Au 31 décembre 2026, la conservation de toutes les clés de diffusion dans la version C370 a réduit les contacts interchaînes excessivement proches de 139 à 52 sur 690 échantillons par rapport à la version C369. [1][3]
- Lors du dernier contrôle DockQ par rapport à la version standard effectué sur la version C352 au 31 décembre 2026, le score DockQ moyen a varié de -0,00198 en calcul 8 bits et de -0,00519 en calcul 16 bits, la borne inférieure de l'intervalle en 16 bits (-0,02470) franchissant le seuil de -0,02. [1][2]
- Au 31 décembre 2026, OpenBind-0 en 8 bits place correctement environ 69 % des 31 cibles de ligands FoldBench, contre 78 % en calcul 16 bits ; le projet recommande donc le calcul 16 bits pour les ligands. [1]
- ColabFold-Agents fait référence au tableau S4 de la prépublication bioRxiv d'Anthropic (en attente d'évaluation par les pairs), qui rapporte des accélérations moyennes d'environ 4x sur plus de 30 modèles biomoléculaires open source. [2][5][6]

## Chronologie

- 2026-09-17: Anthropic publie son billet de recherche sur l'accélération de plus de 30 modèles biomoléculaires open source avec Claude. [6]
- 2026-12-08: La validation de code (commit) standard de colabfold-cuda servant de référence de base à ColabFold-Agents est enregistrée. [2]
- 2026-12-16: Sergey Ovchinnikov ouvre le dépôt sokrypton/colabfold-agents sur GitHub. [1]
- 2026-12-21: Des chercheurs d'Anthropic publient la version 2 de leur prépublication bioRxiv sur l'accélération de modèles biomoléculaires avec Claude. [5]
- 2026-12-26: ColabFold-Agents relève ses objectifs OpenBind-0 sur H100, les faisant passer de 3,25x et 2,46x à 3,87x en 8 bits et 2,61x en 16 bits. [2]

## Sources

1. GitHub - sokrypton/colabfold-agents. GitHub. https://github.com/sokrypton/colabfold-agents (consulté 2026-12-31; tier 3: official site)
2. CHALLENGE.md. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/CHALLENGE.md (consulté 2026-12-31; tier 3: official site)
3. colabfold-agents/BENCHMARK.md at main · sokrypton/colabfold-agents · GitHub. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/BENCHMARK.md (consulté 2026-12-31; tier 3: official site)
4. GitHub - sokrypton/ColabFold: Making Protein folding accessible to all! · GitHub. GitHub. https://github.com/sokrypton/ColabFold (consulté 2026-12-31; tier 3: official site)
5. Accelerating open-source biomolecular models with Claude. bioRxiv. publié 2026-12-21. https://www.biorxiv.org/content/10.64898/2026.11.29.770035v2 (consulté 2026-12-31; tier 2: academic or news)
6. How Claude is uplifting biomolecular modeling. Anthropic. publié 2026-09-17. https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling (consulté 2026-12-31; tier 3: official site)

## Citer cette page

Mimirwiki. "ColabFold-Agents." Version 78ded415, 2026-12-31. https://mimirwiki.com/fr/wiki/colabfold-agents
---

Canonical page: [https://mimirwiki.com/fr/wiki/colabfold-agents](https://mimirwiki.com/fr/wiki/colabfold-agents)
