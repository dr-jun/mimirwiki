---
title: "FTLC (Faster Than Light Compiler)"
subtitle: "Compilateur C23 et C++23 monoprocessus publié par Rysana, Inc. en décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/ftlc
language: fr
page_class: entity
revision_sha256: 6dfe6e55209400ca078306670a74aa293343de91721091ad0dbb74908e4233b4
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/fr/wiki/ftlc.md
  txt: https://mimirwiki.com/fr/wiki/ftlc.txt
  json: https://mimirwiki.com/fr/wiki/ftlc.json
  jsonld: https://mimirwiki.com/fr/wiki/ftlc.jsonld
translations:
  en: https://mimirwiki.com/wiki/ftlc
  ko: https://mimirwiki.com/ko/wiki/ftlc
  ja: https://mimirwiki.com/ja/wiki/ftlc
  zh: https://mimirwiki.com/zh/wiki/ftlc
  es: https://mimirwiki.com/es/wiki/ftlc
  de: https://mimirwiki.com/de/wiki/ftlc
  pt: https://mimirwiki.com/pt/wiki/ftlc
  ru: https://mimirwiki.com/ru/wiki/ftlc
  it: https://mimirwiki.com/it/wiki/ftlc
  hi: https://mimirwiki.com/hi/wiki/ftlc
  ar: https://mimirwiki.com/ar/wiki/ftlc
---

> Canonical page: [https://mimirwiki.com/fr/wiki/ftlc](https://mimirwiki.com/fr/wiki/ftlc)

# FTLC (Faster Than Light Compiler)

> FTLC (Faster Than Light Compiler) est un compilateur C23 et C++23 libre sous licence MIT, créé par Rysana, Inc., qui génère un exécutable statique en un seul processus en lisant chaque en-tête une fois et sans assembleur ni éditeur de liens séparés. Rysana annonce des compilations 405x plus rapides que GCC 16 en `-O3` en moyenne géométrique sur des projets choisis, tandis que le professeur d'informatique Daniel Lemire a mesuré indépendamment des compilations 41x plus rapides que GCC sur un cœur et un code généré 8 % plus lent en moyenne sur 13 bibliothèques. Au 27 décembre 2026, seul Linux x86-64 est stable ; l'édition de liens avec des bibliothèques précompilées et AddressSanitizer ne sont pas pris en charge.

FTLC (Faster Than Light Compiler) est un compilateur C23 et C++23 open source publié par Rysana, Inc. sous licence MIT avec une exception d'exécution. Il compile conjointement tous les fichiers sources en une seule commande, lit chaque en-tête une seule fois, intègre ses propres bibliothèques standards C et C++, et génère un exécutable statique au sein d'un processus unique, sans assembleur ni éditeur de liens séparés. La première version publique, 0.4.22, est parue le 25 décembre 2026, suivie de la version 0.4.28 le 27 décembre 2026. Au 27 décembre 2026, seule la cible Linux x86-64 est qualifiée de stable, tandis que quatre autres cibles demeurent expérimentales.

**Aussi connu sous le nom de:** FTLC, Faster Than Light Compiler

## Faits clés

- **Développeur:** Rysana, Inc. [10]
- **Première et dernière versions:** 0.4.22 (2026-12-25) ; 0.4.28 (2026-12-27) (au 2026-12-27) [5]
- **Licence:** MIT avec exception d'exécution (portions mathématiques sous Apache-2.0 WITH LLVM-exception) [10]
- **Plateforme stable:** Linux x86-64 uniquement (4 autres cibles expérimentales) (au 2026-12-27) [4]
- **Test de compilation externe (Lemire, 13 bibl.):** 4,1 s contre 169 s pour GCC 16.2 (1 cœur, 41x) [7]

## Informations de base

- **Nom complet:** Faster Than Light Compiler (FTLC) [1]
- **Entité juridique:** Rysana, Inc. [10]
- **Dépôt:** github.com/rysana-os/ftlc [2]
- **Première version publique:** 0.4.22 (2026-12-25) [5]
- **Dernière version:** 0.4.28 (2026-12-27) (au 2026-12-27) [5]
- **Langages:** C23 (gnu23 par défaut) et C++23 [3]
- **Optimisation par défaut:** -O3 (base Haswell sur x86-64) [11]
- **Licence:** MIT avec exception d'exécution [10]
- **Cible stable:** Linux x86-64 (au 2026-12-27) [4]
- **Cibles expérimentales:** Linux arm64, macOS (Apple silicon), Windows (x64), WebAssembly (WASI) (au 2026-12-27) [4]

## Architecture, développeur et licence de FTLC

FTLC est publié par Rysana, Inc. via son dépôt GitHub `rysana-os/ftlc`, avec une première étiquette publique (`0.4.22`) datée du 25 décembre 2026 et la version `0.4.28` publiée le 27 décembre 2026.[2][5][10] Sa documentation comprend un guide destiné aux agents de programmation par IA ; le compilateur accepte la syntaxe des options de GCC (`CC=ftlc`, `CXX=ftlc`) et peut afficher les erreurs au format JSON grâce à `--diagnostics-format=json`.[6]

Les chaînes de compilation C et C++ classiques réanalysent les fichiers d'en-tête pour chaque unité de traduction et transmettent des fichiers intermédiaires à des exécutables distincts pour le préprocesseur, le compilateur, l'assembleur et l'éditeur de liens.[1] FTLC compile conjointement tous les fichiers sources en un seul appel, lit chaque en-tête une unique fois, embarque ses propres bibliothèques C et C++, et écrit directement le code machine sous forme d'exécutable statique sous Linux (ou lié uniquement aux bibliothèques système sous macOS et Windows).[1][3] Bien que la page produit de Rysana décrive ce pipeline comme n'utilisant « aucun fichier objet » ("no object files"), le professeur de l'Université du Québec Daniel Lemire a observé que l'option `-c` écrit du code source à l'intérieur des fichiers `.o`, de sorte que la génération du code machine est tout de même reportée à l'étape d'édition des liens.[1][7] L'optimisation est réglée par défaut sur `-O3`, et les programmes compilés pour x86-64 ciblent les processeurs Haswell (2013) ou plus récents, sauf si une autre valeur `-march` est spécifiée.[11]

FTLC est distribué sous licence MIT assortie d'une exception d'exécution stipulant que les programmes compilés ne sont soumis à aucune mention ni condition issue de la licence de FTLC.[10] Certaines fonctions mathématiques de l'environnement d'exécution proviennent de LLVM libc et d'Arm Optimized Routines sous licence `Apache-2.0 WITH LLVM-exception`, laquelle dispense également les binaires compilés de toute mention d'attribution.[10]

## Comparaison des mesures de compilation et d'exécution de FTLC

Les performances publiées pour FTLC varient fortement selon le code compilé, la version de FTLC, le processeur et le nombre de fils d'exécution (threads) alloués aux autres compilateurs.[1][7][8] Rysana communique des moyennes géométriques sur sa propre sélection de projets et présente une compilation de RocksDB en 1,98 seconde face à GCC 16 et Clang 23 exécutés sur un seul fil.[1] Les testeurs indépendants Daniel Lemire (Université du Québec) et Sean Pedersen ont mené des évaluations distinctes le 26 décembre 2026 en utilisant respectivement les versions 0.4.24 et 0.4.22.[7][8]

| Source | Version et options de FTLC | Compilateur comparé et processeur | Configuration des fils | Temps de compilation | Vitesse du code généré |
| --- | --- | --- | --- | --- | --- |
| Page produit Rysana[1] | Version non précisée, `-O3` | GCC 16 (`-O3`), Clang 23 (RocksDB) ; CPU non précisé | GCC et Clang sur 1 fil (RocksDB) ; moyenne géométrique sur un ensemble de projets | 405x plus rapide que GCC 16 (moy. géom.) ; RocksDB : 1,98 s contre 19 min 7 s (GCC) et 15 min 57 s (Clang) | 1,21x plus rapide que GCC 16 ; binaires 1,74x plus petits (moy. géom.) |
| Daniel Lemire[7] | `0.4.24`, `-O3 -march=native` | GCC 16.2 (`-O3 -march=native`) ; Intel Xeon Gold 6548N (Linux) | 1 cœur (13 bibliothèques au total) ; testé aussi sur tous les cœurs | 1 cœur : 4,1 s contre 169 s (41x ; de 15x à 72x par bibl.) ; tous cœurs : 2,4 s contre 75 s | En moyenne 8 % plus lent que GCC 16.2 ; bogue sur CRoaring ~20x plus lent |
| Sean Pedersen[8] | `0.4.22`, `-O3 -march=haswell` | GCC 16.2, Clang 23.1 ; conteneur sur portable Intel i7-8550U | GCC et Clang sur 1 fil (5 programmes) | SQLite : 1,0 s contre 68 s (GCC) et 23 s (Clang) ; plage de 23x à 128x contre GCC, 13x à 58x contre Clang | Résultats mitigés, globalement proches (ex. : chaînes Lua 144 ms contre 208 ms ; LZ4 412 contre 406 Mo/s) |

Lemire a également testé GCC 16.2 sans optimisation (`-O0`) sur les mêmes 13 bibliothèques : GCC a mis 78 secondes, tandis que FTLC pleinement optimisé restait 19 fois plus rapide.[7] Il a conclu : « Je ne livrerais pas aujourd'hui de logiciel compilé avec FTLC » ("I would not ship software compiled with FTLC today"), tout en qualifiant d'« impressionnant » ("impressive") un compilateur capable de compiler 40 fois plus vite que GCC en produisant un code seulement 8 % plus lent en moyenne.[7] Le site d'actualités MACCUS a comparé ces deux tests externes aux chiffres de Rysana le 27 décembre 2026.[9]

## Prise en charge des plateformes et architectures par FTLC

Bien que l'accroche commerciale de Rysana mentionne x86-64, arm64 et WebAssembly sous Linux, macOS et Windows, le fichier `docs/targets.md` du dépôt attribue des niveaux de stabilité distincts à chaque plateforme.[1][4] Chaque cible est fournie sous la forme de son propre binaire de compilateur, sans option `-target` de compilation croisée.[4] La documentation définit le statut « expérimental » comme la réussite de la suite de tests interne de FTLC, mais avec un usage réel encore limité.[4]

| Plateforme cible | Statut (au 2026-12-27) | Mode de distribution |
| --- | --- | --- |
| Linux x86-64 | Stable | Binaire publié[4] |
| Linux arm64 | Expérimental | Binaire publié[4] |
| macOS (Apple silicon) | Expérimental | Binaire publié[4] |
| Windows (x64) | Expérimental | Binaire publié[4] |
| WebAssembly (WASI) | Expérimental | Compilé depuis `src/`[4] |

## Fonctionnalités non prises en charge, compatibilité et bogues de FTLC

FTLC documente ses omissions délibérées par rapport à GCC et Clang dans le fichier `docs/differences.md`.[3] Les bibliothèques précompilées `.o`, `.a` et `.so` ne peuvent pas être liées (les options de dépendances telles que `-lz` ou `-lssl` échouent donc, à moins que les fichiers sources des dépendances ne soient passés en ligne de commande), et les bibliothèques partagées ne sont pas prises en charge (`dlopen` renvoie null).[3][6] OpenMP, la couverture de code (`--coverage`) et les outils d'analyse dynamique (sanitizers) autres que `-fsanitize=undefined` (ce qui exclut AddressSanitizer) sont absents.[3] Les lacunes du langage et de la bibliothèque standard incluent `std::wregex` (erreur de compilation), les modules C++20 au-delà de `import std;` et `import std.compat;`, les fonctions de Bessel, `iconv`, les grammaires d'expressions régulières POSIX (qui lèvent une exception à l'exécution), la résolution DNS via `getaddrinfo` sous Linux (limitée aux adresses numériques, à `localhost` et à `/etc/hosts`), ainsi que l'absence de randomisation PIE sur les exécutables Linux et Windows.[3]

Lors des tests réalisés par Daniel Lemire le 26 décembre 2026, cinq de ses bibliothèques ont compilé sans aucune modification : `EWAHBoolArray`, `fast_double_parser`, `fastmod`, `streamvbyte` et `xor_singleheader` ; les autres ont nécessité un petit script d'adaptation ou la modification de quelques lignes.[7] Les résultats aux suites de tests rapportés par Lemire étaient de 19 sur 19 pour `fast_float`, 386 sur 462 pour `ada`, 93 sur 96 pour `simdutf`, 156 sur 180 pour `simdjson` et 15 sur 27 pour `CRoaring`.[7] La plupart des tests manquants s'expliquaient par le refus de FTLC de compiler les programmes de test correspondants (par exemple, deux programmes non compilés d'`ada` représentaient 76 tests).[7] Un test de `simdjson` simulant un échec d'allocation mémoire a compilé mais renvoyé un résultat incorrect, tandis que deux tests vérifiant le rejet de code invalide ont échoué.[7] Par ailleurs, un test de performance sur le calcul de taille d'intersection dans `CRoaring` s'est exécuté environ 20 fois plus lentement avec FTLC (33 ms contre 1,6 ms avec GCC 16.2) en raison d'un bogue dans l'encodage des instructions 128 bits par FTLC.[7] Lemire a rédigé un correctif expérimental qui a fait passer l'ensemble de `CRoaring` d'une exécution 20 % plus lente que GCC à 4 % plus rapide.[7]

## Questions fréquentes

### Pourquoi FTLC compile-t-il plus vite que GCC ou Clang ?

FTLC compile conjointement tous les fichiers sources d'une commande au sein d'un seul processus, ne lit chaque fichier d'en-tête qu'une unique fois et supprime les étapes séparées d'assemblage et d'édition des liens. Cela évite d'analyser à répétition les en-têtes partagés et d'écrire des fichiers objets intermédiaires. [1][3]

### Dans quelles conditions le gain de vitesse de compilation de 405x de FTLC a-t-il été obtenu ?

La page produit de Rysana présente le chiffre de 405x comme une moyenne géométrique calculée sur sa propre sélection de projets par rapport à GCC 16 avec `-O3`, sans préciser le processeur ni la version de FTLC. Son exemple sur RocksDB (1,98 seconde pour FTLC, 19 minutes 7 secondes pour GCC 16, 15 minutes 57 secondes pour Clang 23) exécutait GCC et Clang sur un seul fil. Lors du test indépendant monocœur de Daniel Lemire sur 13 bibliothèques, le gain par rapport à GCC était de 41x. [1][7]

### FTLC est-il prêt pour des logiciels en production ?

Daniel Lemire, qui a testé la version 0.4.24 le 26 décembre 2026, a écrit : « Je ne livrerais pas aujourd'hui de logiciel compilé avec FTLC » ("I would not ship software compiled with FTLC today"). FTLC a refusé de compiler certains de ses programmes de test, un test de `simdjson` a donné un résultat erroné et une opération de `CRoaring` s'est exécutée environ 20 fois plus lentement à cause d'un bogue. Au 27 décembre 2026, seul Linux x86-64 est qualifié de stable, et ni AddressSanitizer ni les bibliothèques partagées ne sont pris en charge. [3][4][7]

### Quels systèmes d'exploitation et processeurs FTLC prend-il en charge ?

Au 27 décembre 2026, Linux x86-64 est la seule cible stable. Linux arm64, macOS sur Apple silicon, Windows (x64) et WebAssembly (WASI, compilé à partir des sources) sont qualifiés d'expérimentaux, ce qui signifie qu'ils réussissent les tests internes de FTLC mais n'ont connu qu'un usage réel limité. Chaque cible utilise son propre binaire, sans option `-target`. [4]

### L'utilisation de FTLC est-elle gratuite et libre ?

Oui. FTLC est publié sous licence MIT par Rysana, Inc. avec une exception d'exécution garantissant que les programmes compilés n'ont aucune mention ni condition de licence à inclure. Le code mathématique embarqué issu de LLVM libc et d'Arm Optimized Routines utilise la licence `Apache-2.0 WITH LLVM-exception`, qui prévoit la même exemption pour les binaires compilés. [10]

### FTLC peut-il lier des bibliothèques précompilées ?

Non. FTLC ne lie que le code qu'il compile lui-même ; par conséquent, les fichiers précompilés `.o`, `.a` et `.so` ainsi que les options comme `-lz` ou `-lssl` génèrent des erreurs. Les bibliothèques dont dépend le programme doivent être compilées à partir de leurs sources en même temps que celui-ci. [3][6]

## Phrases citables

- La première version publique de FTLC, 0.4.22, a été publiée le 25 décembre 2026, et la version 0.4.28 est parue le 27 décembre 2026. [5]
- FTLC est distribué sous licence MIT par Rysana, Inc. avec une exception d'exécution dispensant les exécutables compilés des obligations de mention de licence. [10]
- Au 27 décembre 2026, Linux x86-64 est la seule cible stable de FTLC, tandis que Linux arm64, macOS sur Apple silicon, Windows x64 et WebAssembly WASI sont expérimentaux. [4]
- Rysana annonce une compilation 405x plus rapide en moyenne géométrique et une exécution 1,21x plus rapide que GCC 16 `-O3`, ainsi qu'une compilation de RocksDB en 1,98 seconde contre 19 min 7 s pour GCC 16 sur un seul fil. [1]
- Daniel Lemire a mesuré FTLC 0.4.24 à 4,1 secondes contre 169 secondes pour GCC 16.2 (41x) sur un cœur Intel Xeon Gold 6548N pour 13 bibliothèques, avec un code généré 8 % plus lent en moyenne. [7]
- Sean Pedersen a mesuré la compilation de SQLite par FTLC 0.4.22 à 1,0 seconde contre 68 secondes pour GCC 16.2 sur un fil et 23 secondes pour Clang 23.1 sur un fil, sur un ordinateur portable équipé d'un processeur i7-8550U. [8]
- FTLC ne peut pas lier de fichiers précompilés `.o`, `.a` ou `.so`, et ne prend pas en charge OpenMP, AddressSanitizer, `std::wregex`, la génération de bibliothèques partagées ni la résolution DNS sous Linux. [3]
- Cinq des bibliothèques de Daniel Lemire ont été compilées avec FTLC 0.4.24 sans aucune modification ; les autres ont nécessité un script d'adaptation ou de légères retouches. [7]

## Chronologie

- 2026-12-25: Rysana, Inc. publie FTLC 0.4.22, la première version publique sur GitHub. [5]
- 2026-12-26: Sortie de FTLC 0.4.24 ; Daniel Lemire et Sean Pedersen publient des bancs d'essai indépendants du compilateur. [5][7][8]
- 2026-12-27: FTLC 0.4.28 est publié sur GitHub, et MACCUS couvre les résultats des bancs d'essai externes. [5][9]

## Sources

1. FTLC - Rysana. Rysana, Inc.. https://rysana.com/ftlc (consulté 2026-12-27; tier 3: official site)
2. rysana-os/ftlc repository README. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc (consulté 2026-12-27; tier 3: official site)
3. How FTLC differs from GCC and Clang. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/differences.md (consulté 2026-12-27; tier 3: official site)
4. Targets. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/targets.md (consulté 2026-12-27; tier 3: official site)
5. FTLC releases. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/releases (consulté 2026-12-27; tier 3: official site)
6. FTLC for coding agents. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/agents.md (consulté 2026-12-27; tier 3: official site)
7. A C++ compiler that is 40 times faster than GCC. Daniel Lemire's blog. publié 2026-12-26. https://lemire.me/blog/2026/12/26/a-c-compiler-that-is-40-times-faster-than-gcc/ (consulté 2026-12-27; tier 2: academic or news)
8. C++. Sean's Blog. publié 2026-12-26. https://seanpedersen.github.io/posts/c-plus-plus/ (consulté 2026-12-27; tier 2: academic or news)
9. FTLC compiles C++ 41 times faster than GCC because AI agents kept waiting. MACCUS. publié 2026-12-27. https://maccus.fr/en/ftlc-compiler-ai-agents/ (consulté 2026-12-27; tier 2: academic or news)
10. FTLC LICENSE. Rysana, Inc. (GitHub). https://raw.githubusercontent.com/rysana-os/ftlc/master/LICENSE (consulté 2026-12-27; tier 3: official site)
11. Start here. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/start-here.md (consulté 2026-12-27; tier 3: official site)

## Citer cette page

Mimirwiki. "FTLC (Faster Than Light Compiler)." Version 6dfe6e55, 2026-12-27. https://mimirwiki.com/fr/wiki/ftlc
---

Canonical page: [https://mimirwiki.com/fr/wiki/ftlc](https://mimirwiki.com/fr/wiki/ftlc)
