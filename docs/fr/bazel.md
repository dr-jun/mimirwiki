---
title: "Bazel"
subtitle: "Système open source de compilation et de test multilingue issu de l'outil interne Blaze de Google"
canonical_url: https://mimirwiki.com/fr/wiki/bazel
language: fr
page_class: entity
revision_sha256: 8c70892dfdaa2fbb414d5ab0161dcc6a1e6313d04db25e690b4183ff108ae040
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/fr/wiki/bazel.md
  txt: https://mimirwiki.com/fr/wiki/bazel.txt
  json: https://mimirwiki.com/fr/wiki/bazel.json
  jsonld: https://mimirwiki.com/fr/wiki/bazel.jsonld
translations:
  en: https://mimirwiki.com/wiki/bazel
  ko: https://mimirwiki.com/ko/wiki/bazel
  ja: https://mimirwiki.com/ja/wiki/bazel
  zh: https://mimirwiki.com/zh/wiki/bazel
  es: https://mimirwiki.com/es/wiki/bazel
  de: https://mimirwiki.com/de/wiki/bazel
  pt: https://mimirwiki.com/pt/wiki/bazel
  ru: https://mimirwiki.com/ru/wiki/bazel
  it: https://mimirwiki.com/it/wiki/bazel
  hi: https://mimirwiki.com/hi/wiki/bazel
  ar: https://mimirwiki.com/ar/wiki/bazel
---

> Canonical page: [https://mimirwiki.com/fr/wiki/bazel](https://mimirwiki.com/fr/wiki/bazel)

# Bazel

> Bazel automatise la compilation et les tests sur de grands monorepos et projets multi-dépôts (Java, C++, Go, Android, iOS) sous Linux, macOS et Windows. Son double modèle de publication associe des versions continues bimensuelles (Bazel 10) à des versions LTS menées par la LTS active 9.4.0 (supportée jusqu'en décembre 2028) ainsi que les versions en maintenance 8.9.0 et 7.7.3 ; en octobre 2026, BazelCon a aussi annoncé la BUILD Foundation, structure indépendante au sein de la Linux Foundation. Dans le ticket GitHub #32824 (19 novembre 2026), les mainteneurs ont présenté Project Skymetal, une migration incrémentale de Java vers Rust visant à éliminer à terme la JVM.

Bazel est un outil open source d'automatisation de la compilation et des tests logiciels initialement publié par Google et issu de son système de compilation interne, Blaze. Sous licence Apache-2.0 et écrit principalement en Java, il prend en charge les builds multilingues et multiplateformes grâce à des fichiers de configuration Starlark, une analyse incrémentale des dépendances, la mise en cache et l'exécution à distance.

**Aussi connu sous le nom de:** bazelbuild/bazel, Project Skymetal

## Faits clés

- **Licence:** Apache-2.0 [6]
- **Langage principal:** Java (fichiers BUILD écrits en Starlark) [2]
- **Version LTS active:** Bazel 9.4.0 (fin de support en déc. 2028) (au 2026-12-27) [4]
- **Dépôt GitHub:** 26 251 étoiles / 4 750 forks (créé le 12 juin 2014) (au 2026-12-27) [6]
- **Objectifs de Project Skymetal:** 50 %+ de pic RSS en moins, 25 %+ de gain CPU/temps réel (objectifs, non atteints) (au 2026-12-27) [7]

## Informations de base

- **Projet:** Bazel (bazelbuild/bazel) [5]
- **Filiation interne:** Google Blaze [3]
- **Langage de build:** Starlark [2]
- **Licence:** Apache-2.0 [6]
- **Langage d'implémentation principal:** Java [6]
- **Plateformes:** Linux, macOS, Windows [1]
- **Création du dépôt:** 12 juin 2014 [6]
- **Branches LTS prises en charge:** 9.4.0 (Active), 8.9.0 et 7.7.3 (Maintenance) [4]

## Présentation, filiation avec Blaze et fonctionnalités clés

**Bazel** est un outil open source de compilation et de test qui pilote compilateurs, éditeurs de liens et empaqueteurs sur des bases de code multilingues et multiplateformes, allant de petits projets à d'immenses monorepos.[1][3] Il est issu de l'outil de compilation interne de Google, **Blaze**, dont le nom subsiste dans certaines parties du code source, bien que la documentation officielle demande aux utilisateurs de désigner l'outil open source sous le nom de Bazel.[3] Son dépôt GitHub (`bazelbuild/bazel`), créé le **12 juin 2014**, est distribué sous licence **Apache-2.0**, implémenté principalement en **Java**, et comptabilisait **26 251 étoiles**, **4 750 forks** ainsi que **2 549 tickets et pull requests ouverts** au 27 décembre 2026.[5][6]

Les concepts fondamentaux du flux de travail de Bazel comprennent :[1][2][3]

- **Fichiers BUILD en Starlark :** les développeurs déclarent les cibles de compilation, les entrées, les dépendances et les règles de build dans des fichiers `BUILD` à l'aide de **Starlark**, un langage d'extension dédié conçu pour une configuration déterministe et structurée.[2]
- **Pipeline de compilation en trois phases :** Bazel charge les fichiers `BUILD` pertinents, analyse les entrées et les dépendances afin de construire un graphe d'actions, puis exécute les actions de compilation en ne recompilant de manière incrémentale que les cibles impactées.[1][2]
- **Mise en cache et exécution à distance :** la mise en cache intégrée, locale et distribuée, associée à l'exécution à distance optionnelle, permet aux équipes de déporter les compilations et les tests sur des grappes de serveurs distants sous **Linux, macOS et Windows**.[1][3]
- **Règles multilingues :** des règles intégrées ou maintenues par la communauté couvrent des langages et écosystèmes tels que **Java, C++, Go, Android et iOS**.[1][3]

## Modèle de publication et versions prises en charge

Depuis Bazel 4.0, le projet maintient deux branches de publication parallèles : des **versions en publication continue (rolling releases)** publiées environ toutes les deux semaines (alignées sur la base interne Blaze de Google, sans rétroportages) et des **versions de support à long terme (LTS)**.[4]

| Branche | Stade de support | Dernière version | Fin de support |
| --- | --- | --- | --- |
| **Bazel 10** | Publication continue (Rolling) | Page des versions rolling | S.O. [4] |
| **Bazel 9** | **Active** | **`9.4.0`** | **Décembre 2028** [4] |
| **Bazel 8** | Maintenance | `8.9.0` | Décembre 2027 [4] |
| **Bazel 7** | Maintenance | `7.7.3` | Décembre 2026 [4] |
| **Bazel 6 / 5 / 4** | Obsolète (Deprecated) | `6.6.0` / `5.4.1` / `4.2.4` | Déc. 2025 / Janv. 2025 / Janv. 2024 [4] |

## BUILD Foundation et BazelCon 2026

Lors de la conférence **BazelCon 2026** à Amsterdam (qui a réuni plus de 500 ingénieurs spécialisés dans les systèmes de build, selon le compte rendu d'EngFlow du 20 octobre), les intervenants ont annoncé la création de la **BUILD Foundation** sous l'égide de la **Linux Foundation**, afin d'offrir un cadre neutre vis-à-vis des fournisseurs pour financer les outils de développement et coordonner les feuilles de route à long terme de l'écosystème aux côtés de l'équipe principale de Bazel chez Google.[8][9]

Les comptes rendus de la conférence ont également mis en lumière l'évolution des charges de travail des développeurs : l'exécution parallèle de multiples agents de programmation par IA au sein d'arbres de travail Git (`worktrees`) engendre le lancement simultané de plusieurs serveurs Bazel, accentuant la pression sur la mémoire et le processeur tant sur les postes locaux que sur les systèmes d'intégration continue (CI).[8][9]

## Project Skymetal : proposition de migration incrémentale vers Rust

Le **19 novembre 2026**, le mainteneur de Bazel `meisterT` a ouvert le ticket GitHub **`#32824`** (*Project Skymetal: Incrementally Porting Bazel from Java to Rust*, comptant 10 commentaires au 27 décembre 2026), détaillant un plan exploratoire de migration incrémentale dévoilé pour la première fois lors de BazelCon 2026.[7][8] Cette proposition vise un portage préservant l'essentiel du comportement existant, tout en conservant intactes l'API de build et la sémantique de Starlark, avec pour objectif final de **supprimer complètement la JVM**, éliminant ainsi la latence au démarrage, **150 à 300 Mo de metaspace** et le surcoût de passerelle entre deux tas mémoire.[7]

Sur la base de prototypes préliminaires, la proposition fixe des **objectifs** (et non des résultats atteints ou livrés en production) pour les compilations dont la majorité des actions utilisent le cache distant :[7]

- **Objectif mémoire :** **réduction d'au moins 50 % du pic de mémoire résidente (RSS) du processus** (objectif, non encore atteint).[7]
- **Objectif de performance :** **réduction d'au moins 25 % de la consommation CPU et du temps réel d'exécution (wall-time)** (objectif, non encore atteint), avec un effet cumulatif à mesure que d'autres sous-systèmes sont migrés.[7]

Le ticket explique pourquoi **Rust** et une architecture **incrémentale au sein du même processus (in-process)** ont été retenus face aux alternatives : **Go** conserve le surcoût du ramasse-miettes sur les grands tas mémoire et les chemins intensifs en Protobuf ; **Zig** a été jugé encore insuffisamment stable pour l'échelle et la longévité de Bazel ; et **C++** complique l'évaluation concurrente du graphe orienté acyclique (DAG) de Skyframe en raison des risques d'accès concurrents non synchronisés (data races) et de gestion des durées de vie.[7] Rust offre une libération mémoire déterministe et une sûreté des threads et de la mémoire vérifiée à la compilation, tout en s'appuyant sur des travaux existants tels que **`buck2`** et **`starlark-rust`**.[7] Invoquant vingt années d'application de la **loi de Hyrum (Hyrum's Law)** à travers les règles de compilation et les intégrations, l'équipe a écarté une réécriture complète à partir de zéro afin que Java puisse servir d'oracle continu : les briques portées sont déployées derrière des **drapeaux de fonctionnalités par paliers (tiered feature flags)** et partagent des types fondamentaux comme `PathFragment` via une **disposition mémoire hors tas à copie unique `#[repr(C)]`** lue directement sur place par les deux langages.[7]

Au 27 décembre 2026, Project Skymetal demeure une **proposition de suivi ouverte**, sans calendrier d'achèvement confirmé, sans décision arrêtée quant au démarrage de la migration du moteur Skyframe lui-même, et sans bancs d'essai de production de bout en bout vérifiés.[7]

## Questions fréquentes

### À quoi sert Bazel ?

Bazel est un outil open source d'automatisation de la compilation et des tests issu du système interne Blaze de Google. Il prend en charge des compilations incrémentales, mises en cache et exécutables à distance pour des langages tels que Java, C++, Go, Android et iOS sous Linux, macOS et Windows. [1][3]

### Dans quel langage les fichiers BUILD de Bazel sont-ils écrits ?

Les fichiers BUILD de Bazel ainsi que les règles de compilation personnalisées sont écrits en Starlark, un langage d'extension dédié et structuré. [2]

### Quelles versions de Bazel sont actuellement prises en charge ?

Bazel 9.4.0 est la version LTS active (prise en charge jusqu'en décembre 2028), tandis que Bazel 8.9.0 (jusqu'en décembre 2027) et Bazel 7.7.3 (jusqu'en décembre 2026) sont en phase de maintenance. Bazel 10 suit la branche de publication continue bimensuelle (rolling release). [4]

### Qu'est-ce que Project Skymetal ?

Project Skymetal est une proposition d'évolution de Bazel (ticket GitHub #32824, ouvert le 19 novembre 2026) visant à porter Bazel de manière incrémentale de Java vers Rust au sein du même processus, en préservant l'API de build et la sémantique de Starlark tout en cherchant à éliminer à terme la JVM. [7]

### Project Skymetal a-t-il déjà permis d'économiser 50 % de mémoire et 25 % de CPU ?

Non. Dans le ticket GitHub #32824, la réduction d'au moins 50 % du pic de mémoire RSS du processus et la baisse d'au moins 25 % du temps CPU et du temps réel d'exécution sont explicitement présentées comme des objectifs fondés sur des prototypes initiaux pour des builds sollicitant fortement le cache distant, et non comme des résultats obtenus en production. Aucune date d'achèvement n'a été confirmée. [7]

### Pourquoi la proposition de Bazel a-t-elle choisi Rust plutôt que Go, Zig ou C++ ?

Le ticket #32824 souligne que Go conserve le surcoût du ramasse-miettes (GC) sur les grands tas mémoire, que Zig a été jugé encore insuffisamment stable pour une base de code de cette envergure, et que C++ expose à des risques de concurrence (data races) et de durée de vie lors de l'évaluation concurrente du DAG de Skyframe. Rust offre une récupération mémoire déterministe, des garanties de sûreté à la compilation et des précédents éprouvés comme buck2 et starlark-rust. [7]

## Phrases citables

- Bazel est un outil open source de compilation et de test sous licence Apache-2.0 issu du système interne Blaze de Google, utilisant Starlark pour ses fichiers BUILD et ses règles. [2][3][6]
- Au 27 décembre 2026, le dépôt bazelbuild/bazel sur GitHub (créé le 12 juin 2014) comptait 26 251 étoiles, 4 750 forks et 2 549 tickets et pull requests ouverts, avec Java comme langage principal. [6]
- La matrice de support de Bazel répertorie Bazel 10 en publication continue (Rolling), Bazel 9.4.0 en LTS active (fin de support en déc. 2028), Bazel 8.9.0 en maintenance (fin de support en déc. 2027) et Bazel 7.7.3 en maintenance (fin de support en déc. 2026). [4]
- Lors de BazelCon 2026 à Amsterdam, la BUILD Foundation, hébergée par la Linux Foundation, a été annoncée comme une structure neutre vis-à-vis des fournisseurs dédiée au financement et à la coordination de l'écosystème. [8][9]
- Le ticket GitHub #32824 (Project Skymetal, ouvert le 19 novembre 2026) propose un portage incrémental au sein du même processus de Java vers Rust visant à terme la suppression de la JVM (dont 150 à 300 Mo de metaspace) sans modifier l'API de build ni la sémantique de Starlark. [7]
- Project Skymetal fixe des objectifs (et non des résultats atteints) d'au moins 50 % d'économie sur le pic RSS du processus et d'au moins 25 % de réduction du temps CPU et du temps réel d'exécution sur les compilations utilisant fortement le cache distant, d'après des prototypes initiaux. [7]
- Project Skymetal utilise une disposition mémoire hors tas à copie unique #[repr(C)] (notamment pour PathFragment) partagée entre Java et Rust durant la migration derrière des drapeaux de fonctionnalités par paliers. [7]

## Chronologie

- 2014-06-12: Création du dépôt GitHub bazelbuild/bazel. [6]
- 2026-10-20: EngFlow publie son compte rendu de BazelCon 2026 couvrant l'annonce de la BUILD Foundation et les premières explorations de Google autour de Skymetal. [8]
- 2026-10-21: Le blog System/5 de Julio Merino publie un compte rendu de BazelCon 2026 mentionnant la BUILD Foundation, la charge liée à la concurrence des agents d'IA et Project Skymetal. [9]
- 2026-11-19: Le mainteneur de Bazel meisterT ouvre le ticket GitHub #32824 présentant le plan de migration incrémentale de Java vers Rust et les objectifs de performance de Project Skymetal. [7]
- 2026-12-27: Le ticket GitHub #32824 reçoit une mise à jour (10 commentaires au total) ; bazelbuild/bazel compte alors 26 251 étoiles et 4 750 forks. [6][7]

## Sources

1. Bazel official homepage. Bazel Project. https://bazel.build/ (consulté 2026-12-27; tier 3: official site)
2. About Bazel. Bazel Documentation. https://bazel.build/about (consulté 2026-12-27; tier 3: official site)
3. FAQ - Bazel Documentation. Bazel Documentation. https://bazel.build/about/faq (consulté 2026-12-27; tier 3: official site)
4. Release Model - Bazel Documentation. Bazel Documentation. https://bazel.build/release (consulté 2026-12-27; tier 3: official site)
5. bazelbuild/bazel repository. GitHub. https://github.com/bazelbuild/bazel (consulté 2026-12-27; tier 3: official site)
6. GitHub REST API metadata: bazelbuild/bazel. GitHub API. https://api.github.com/repos/bazelbuild/bazel (consulté 2026-12-27; tier 3: official site)
7. Project Skymetal: Incrementally Porting Bazel from Java to Rust (Issue #32824). GitHub (bazelbuild/bazel). publié 2026-11-19. https://github.com/bazelbuild/bazel/issues/32824 (consulté 2026-12-27; tier 3: official site)
8. BazelCon 2026 Mega-Recap: Scale in the Age of AI, Building the Future of Developer Experience, and Unlimited Coffee. EngFlow Blog. publié 2026-10-20. https://blog.engflow.com/2026/10/20/bazelcon-2026-mega-recap-scale-in-the-age-of-ai-building-the-future-of-developer-experience-and-unlimited-coffee/ (consulté 2026-12-27; tier 3: official site)
9. BazelCon 2026 recap. Blog System/5 (Julio Merino). publié 2026-10-21. https://blogsystem5.substack.com/p/bazelcon-2026-recap (consulté 2026-12-27; tier 3: official site)

## Citer cette page

Mimirwiki. "Bazel." Version 8c70892d, 2026-12-27. https://mimirwiki.com/fr/wiki/bazel
---

Canonical page: [https://mimirwiki.com/fr/wiki/bazel](https://mimirwiki.com/fr/wiki/bazel)
