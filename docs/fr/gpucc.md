---
title: "gpucc"
subtitle: "Un compilateur C expérimental s'exécutant sur un GPU NVIDIA"
canonical_url: https://mimirwiki.com/fr/wiki/gpucc
language: fr
page_class: entity
revision_sha256: 0fe8680d77bec7d6a0497dc6f184fc78c9fadf28873eca9c1dedfc18f0e464e7
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/gpucc.md
  txt: https://mimirwiki.com/fr/wiki/gpucc.txt
  json: https://mimirwiki.com/fr/wiki/gpucc.json
  jsonld: https://mimirwiki.com/fr/wiki/gpucc.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpucc
  ko: https://mimirwiki.com/ko/wiki/gpucc
  ja: https://mimirwiki.com/ja/wiki/gpucc
  zh: https://mimirwiki.com/zh/wiki/gpucc
  es: https://mimirwiki.com/es/wiki/gpucc
  de: https://mimirwiki.com/de/wiki/gpucc
  pt: https://mimirwiki.com/pt/wiki/gpucc
  ru: https://mimirwiki.com/ru/wiki/gpucc
  it: https://mimirwiki.com/it/wiki/gpucc
  hi: https://mimirwiki.com/hi/wiki/gpucc
  ar: https://mimirwiki.com/ar/wiki/gpucc
---

> Canonical page: [https://mimirwiki.com/fr/wiki/gpucc](https://mimirwiki.com/fr/wiki/gpucc)

# gpucc

> gpucc est un compilateur C expérimental open source sur GPU NVIDIA qui a compilé le noyau Linux 6.12.6 (1,46 million de lignes) en 0,57 seconde lors des tests du développeur sur une RTX 3090 à chaud (1,10 seconde à froid), contre 27,60 secondes avec gcc -O2. Comme gpucc effectue une optimisation minimale (niveau -O0 à -O1), les programmes compilés s'exécutent 2 à 7 fois plus lentement qu'avec gcc -O2 sur les boucles intensives en calcul. Le développeur déconseille d'utiliser gpucc pour des compilations en production.

gpucc est un compilateur C open source qui transforme le code source C en code machine exécutable sur un processeur graphique (GPU) NVIDIA. L'utilisateur GitHub kklemon l'a publié le 25 décembre 2026 sous licence MIT.

**Aussi connu sous le nom de:** compilateur gpucc, kklemon/gpucc

## Faits clés

- **Développeur et publication:** Utilisateur GitHub kklemon (créé le 25 décembre 2026 ; licence MIT) (au 2026-12-27) [3]
- **Compilation de Linux 6.12.6 SMP:** 567 ms avec démon à chaud / 1,10 s au démarrage à froid (RTX 3090) [2]
- **Comparaison de référence:** 27,60 s avec gcc 13.3.0 -O2 -j32 (EPYC 7H12 à 31 vCPU) [2]
- **Vitesse des binaires compilés:** 2x à 7x plus lent que gcc -O2 sur les boucles intensives en calcul [1]
- **Prérequis:** Linux (x86_64), GPU NVIDIA, CUDA Toolkit (nvcc), cc/gcc [1]
- **Niveau de maturité:** Preuve de concept expérimentale précoce ; non destiné à la production [1]

## Informations de base

- **Nom du projet:** gpucc (kklemon/gpucc) [1]
- **Type:** Compilateur C expérimental hébergé sur GPU [1]
- **Première publication:** 2026-12-25 (dernière mise à jour le 2026-12-27) [3]
- **Licence:** Licence MIT [3]
- **Implémentation:** CUDA (cible les fichiers objets ELF64 x86-64) [1]
- **Système d'exploitation requis:** Linux (x86_64) [1]
- **Matériel requis:** GPU NVIDIA avec CUDA Toolkit (nvcc) [1]
- **Linux 6.12.6 SMP (1,46 M de lignes):** 567 ms à chaud / 1,10 s à froid (test du développeur) [2]
- **Aptitude à la production:** Expérimental ; le développeur déconseille une utilisation en production [1]

## Ce qu'est gpucc

Un compilateur traduit le code source écrit par les développeurs en instructions machine qu'un ordinateur peut exécuter. gpucc est un compilateur C open source écrit en CUDA qui exécute la quasi-totalité de la chaîne de compilation sur un GPU NVIDIA.[1][4]

L'utilisateur GitHub kklemon a publié le dépôt le 25 décembre 2026 sous licence MIT, avec des validations (commits) jusqu'au 27 décembre 2026.[1][3][5] Lors des tests publiés par le développeur, les sorties pour zlib, Lua 5.4, zstd, mbedTLS et SQLite correspondaient à celles de gcc -O2, et les noyaux Linux 6.12.6 compilés ont démarré dans la machine virtuelle QEMU.[1][2]

Il s'agit d'un projet distinct du GPUCC de Google sorti en 2016, un compilateur open source qui génère des programmes destinés à s'exécuter sur des GPU.[7]

## Bancs d'essai des temps de compilation du développeur

Tous les bancs d'essai ci-dessous proviennent du dépôt du développeur sur une carte NVIDIA RTX 3090, comparée à gcc 13.3.0 (-j32) sur 31 processeurs virtuels (vCPU) d'un AMD EPYC 7H12.[1][2][4]

| Base de code | Lignes de code | Démarrage à froid gpucc | Démon à chaud gpucc | gcc (-j32) |
| --- | --- | --- | --- | --- |
| SQLite 3.47 | 294 000 | 212 ms | 62,8 ms | 3 839 ms (-O0) |
| FFmpeg 7.1 (C pur) | 905 000 | 426 ms | 215 ms | 7,49 s (-O0) |
| Linux 6.12.6 (monoprocesseur) | 614 000 | 544 ms | 246 ms | 11,55 s (-O2) |
| Linux 6.12.6 (multiprocesseur) | 1 460 000 | 1,10 s | 567 ms | 27,60 s (-O2) |

Linux 6.12.6 ne se compile pas avec gcc -O0 ; les lignes relatives au noyau comparent donc gpucc à gcc -O2.[2] Comme les deux compilateurs fonctionnent à des niveaux d'optimisation différents, les rapports d'accélération bruts ne peuvent pas être comparés directement.[2]

## Vitesse des programmes compilés

gpucc effectue actuellement une optimisation minimale du code (environ du niveau -O0 à -O1), de sorte que les programmes qu'il compile s'exécutent plus lentement que ceux optimisés avec gcc -O2.[1][2] Sur les boucles intensives en calcul, les bancs d'essai du développeur montrent que les binaires issus de gpucc s'exécutent environ 2 à 7 fois plus lentement qu'avec gcc -O2.[1]

| Charge de travail | gpucc | gcc -O0 | gcc -O2 |
| --- | --- | --- | --- |
| Compression zlib 4 Mo | 0,093 s | 0,112 s | 0,036 s |
| Lua 5.4 fib(32) | 0,908 s | 0,497 s | 0,198 s |
| Compression zstd 4 Mo | 0,059 s | 0,033 s | 0,019 s |
| mbedTLS SHA-256 sur 16 Mo | 0,674 s | 0,176 s | 0,093 s |
| SQLite 10 000 lignes SQL | 0,095 s | 0,061 s | 0,038 s |

Chaque binaire de ce tableau a produit un résultat identique à celui de gcc -O2 lors des tests de vérification du développeur.[2]

## Configuration requise et limites actuelles

La compilation et l'exécution de gpucc nécessitent Linux sur architecture x86_64, un GPU NVIDIA et le CUDA Toolkit (nvcc).[1] Un compilateur hôte tel que cc ou gcc est également requis pour l'édition de liens finale.[1]

Le développeur avertit que gpucc est une preuve de concept précoce et ne doit pas être utilisé pour des compilations en production.[1]

- **Couverture du langage** : la prise en charge de C99 et de GNU C est incomplète.[1]
- **Messages d'erreur** : les diagnostics d'erreurs de syntaxe sont rudimentaires.[1]
- **Assembleur en ligne** : environ 8 % des fonctions du noyau Linux contenant de l'assembleur en ligne complexe (inline assembly) basculent sur le processeur hôte.[1]
- **Fonctionnalités manquantes** : les symboles de débogage (-g) et l'édition de liens native sur GPU restent prévus sur la feuille de route.[1]

## Comment gpucc compile le C sur un GPU

Tout d'abord, le processeur hôte copie une seule fois les fichiers sources dédupliqués dans la mémoire du GPU.[1][6] Ensuite, des noyaux CUDA sur le GPU assurent le prétraitement, le découpage du texte en jetons lexicaux (tokens), l'appariement des accolades, l'analyse syntaxique et la génération du code machine x86-64.[1][6]

Les fichiers d'en-tête communs sont traités une seule fois et partagés entre les fichiers sources au sein de la mémoire du GPU.[1] Enfin, le GPU produit des fichiers objets ELF64 (.o), que le processeur hôte enregistre sur le disque et lie à l'aide de cc ou de gcc.[1] En mode démon, gpucc reste actif en arrière-plan et économise les quelque 150 ms nécessaires au démarrage de CUDA.[1]

## Questions fréquentes

### Qu'est-ce que gpucc ?

gpucc est un compilateur C expérimental open source qui exécute sa chaîne de compilation sur un GPU NVIDIA à l'aide de CUDA. L'utilisateur GitHub kklemon l'a publié le 25 décembre 2026 sous licence MIT. [1][3]

### À quelle vitesse gpucc compile-t-il le noyau Linux ?

Lors des tests du développeur sur une RTX 3090, gpucc a compilé les 1,46 million de lignes du noyau Linux 6.12.6 SMP en 567 ms (démon à chaud) ou 1,10 seconde (démarrage à froid). gcc 13.3.0 -O2 -j32 a mis 27,60 secondes sur 31 processeurs virtuels, bien que Linux nécessite l'option -O2 sous gcc, ce qui implique des niveaux d'optimisation différents. [2][4]

### Les programmes compilés avec gpucc sont-ils aussi rapides qu'avec GCC ?

Non. gpucc effectue actuellement une optimisation minimale, de sorte que les binaires compilés s'exécutent environ 2 à 7 fois plus lentement qu'avec gcc -O2 sur les boucles intensives en calcul. Par exemple, le calcul SHA-256 sur 16 Mo avec mbedTLS s'est exécuté en 0,674 seconde avec gpucc contre 0,093 seconde avec gcc -O2. [1][2]

### De quel matériel gpucc a-t-il besoin ?

gpucc nécessite un système Linux x86_64, un GPU NVIDIA, le CUDA Toolkit (nvcc) ainsi qu'un compilateur C hôte tel que cc ou gcc pour l'édition de liens. [1]

### Puis-je utiliser gpucc en production ?

Non, il n'est pas conçu pour des compilations en production. Le développeur qualifie gpucc de preuve de concept précoce, avec une prise en charge incomplète de C99 et de GNU C ainsi que des messages d'erreur rudimentaires. [1]

### Est-ce que gpucc est identique au GPUCC de Google ?

Non, il s'agit de projets différents. Le gpucc de kklemon s'exécute sur un GPU NVIDIA et compile des programmes C pour les processeurs x86-64. Le GPUCC de Google, sorti en 2016, est un compilateur qui génère des programmes CUDA destinés à s'exécuter sur des GPU. [1][7]

## Phrases citables

- L'utilisateur GitHub kklemon a publié gpucc le 25 décembre 2026 sous licence MIT en tant que compilateur C expérimental basé sur CUDA s'exécutant sur des GPU NVIDIA. [1][3]
- Lors des tests du développeur sur une NVIDIA RTX 3090, gpucc a compilé les 1,46 million de lignes du noyau Linux 6.12.6 SMP en 567 ms (démon à chaud) ou 1,10 s (démarrage à froid), contre 27,60 s pour gcc 13.3.0 -O2 -j32. [2][4]
- Linux 6.12.6 ne se compile pas avec gcc -O0, de sorte que les temps de compilation du noyau comparent l'optimisation minimale de gpucc à celle de gcc -O2. [2]
- Les programmes compilés par gpucc s'exécutent environ 2 à 7 fois plus lentement qu'avec gcc -O2 sur les boucles intensives en calcul, avec notamment 0,674 s contre 0,093 s sur mbedTLS SHA-256 (16 Mo). [1][2]
- Les tests du développeur ont vérifié des sorties identiques à celles de gcc -O2 sur zlib, Lua 5.4, zstd, mbedTLS et SQLite, et ont démarré des noyaux Linux 6.12.6 compilés dans QEMU. [1][2]
- gpucc nécessite Linux (x86_64), un GPU NVIDIA, le CUDA Toolkit (nvcc) et cc/gcc pour l'édition de liens, tandis qu'environ 8 % des fonctions du noyau contenant de l'assembleur en ligne complexe basculent sur le processeur hôte. [1]
- Le développeur déconseille l'utilisation de gpucc pour des compilations en production. Il s'agit d'un projet distinct du GPUCC de Google sorti en 2016, un compilateur qui génère des programmes destinés aux GPU. [1][7]

## Chronologie

- 2026-12-25: L'utilisateur GitHub kklemon publie le dépôt gpucc sous licence MIT. [3]
- 2026-12-27: Les dernières mises à jour des bancs d'essai et de la documentation sont envoyées sur kklemon/gpucc. [1][3]
- 2026-12-29: MyDrivers, un site d'actualités technologiques chinois, rapporte le test de compilation de Linux 6.12.6 en 0,57 seconde sur une RTX 3090. [4]

## Sources

1. GitHub - kklemon/gpucc. GitHub (kklemon). publié 2026-12-27. https://github.com/kklemon/gpucc (consulté 2026-12-29; tier 3: official site)
2. gpucc benchmarks. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/benchmarks.md (consulté 2026-12-29; tier 3: official site)
3. GitHub API: kklemon/gpucc. GitHub API. https://api.github.com/repos/kklemon/gpucc (consulté 2026-12-29; tier 3: official site)
4. 显卡抢了CPU的活！RTX 3090又被玩出新花样：146万行代码0.5秒编译完. MyDrivers (快科技). publié 2026-12-29. https://news.mydrivers.com/1/1176/1176712.htm (consulté 2026-12-29; tier 2: academic or news)
5. gpucc/LICENSE (MIT License). GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/LICENSE (consulté 2026-12-29; tier 3: official site)
6. gpucc architecture documentation. GitHub (kklemon). https://github.com/kklemon/gpucc/blob/HEAD/docs/architecture.md (consulté 2026-12-29; tier 3: official site)
7. GPUCC - An Open-Source GPGPU Compiler. Google Research. publié 2016. https://research.google/pubs/gpucc-an-open-source-gpgpu-compiler/ (consulté 2026-12-29; tier 2: academic or news)

## Citer cette page

Mimirwiki. "gpucc." Version 0fe8680d, 2026-12-29. https://mimirwiki.com/fr/wiki/gpucc
---

Canonical page: [https://mimirwiki.com/fr/wiki/gpucc](https://mimirwiki.com/fr/wiki/gpucc)
