---
title: "Rattle"
subtitle: "Langage de recherche d'Anthropic pour des binaires Linux x86-64 formellement vérifiés"
canonical_url: https://mimirwiki.com/fr/wiki/rattle
language: fr
page_class: entity
revision_sha256: 1102744be57cfca7ba9bb5c10e44440e32a04016f9c6885dc57497aeae8140f5
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/rattle.md
  txt: https://mimirwiki.com/fr/wiki/rattle.txt
  json: https://mimirwiki.com/fr/wiki/rattle.json
  jsonld: https://mimirwiki.com/fr/wiki/rattle.jsonld
translations:
  en: https://mimirwiki.com/wiki/rattle
  ko: https://mimirwiki.com/ko/wiki/rattle
  ja: https://mimirwiki.com/ja/wiki/rattle
  zh: https://mimirwiki.com/zh/wiki/rattle
  es: https://mimirwiki.com/es/wiki/rattle
  de: https://mimirwiki.com/de/wiki/rattle
  pt: https://mimirwiki.com/pt/wiki/rattle
  ru: https://mimirwiki.com/ru/wiki/rattle
  it: https://mimirwiki.com/it/wiki/rattle
  hi: https://mimirwiki.com/hi/wiki/rattle
  ar: https://mimirwiki.com/ar/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/fr/wiki/rattle](https://mimirwiki.com/fr/wiki/rattle)

# Rattle

> Rattle est un langage de recherche et une chaîne d'outils de vérification d'Anthropic, sous licence Apache 2.0, publiés sur GitHub le 17 décembre 2026. Il associe une syntaxe de type Rust à des preuves mathématiques AnTT et à des modèles formels de x86 et Linux. Son backend vérifié prouve la préservation de la sémantique entre la représentation intermédiaire (MIR) et les binaires x86-64 Linux, mais l'étape frontale qui va du code source au MIR reste considérée comme fiable, et le projet n'a fait l'objet d'aucun audit pour un usage en production.

Rattle est un langage open source, de type Rust et à types dépendants, publié par Anthropic en version de préversion de recherche en décembre 2026 pour la vérification de binaires Linux x86-64. Il regroupe le compilateur Rattle, l'assistant de preuve AnTT ainsi que des modèles formels de x86 et des processus Linux. Anthropic avertit que Rattle n'est plus maintenu et n'a fait l'objet d'aucun audit de sécurité.

**Aussi connu sous le nom de:** anthropics/rattle, AnTT

## Faits clés

- **Dépôt publié:** 2026-12-17 (Apache-2.0) (au 2026-12-19) [1]
- **Statut de publication:** Préversion de recherche, non maintenue, non auditée [1]
- **Cible prise en charge:** Linux x86-64 uniquement [2]
- **Assistant de preuve:** AnTT (théorie des types cubique cartésienne) [3]
- **Frontière vérifiée:** MIR vers binaire x86-64 (frontend considéré comme fiable, non vérifié) [1]

## Informations de base

- **Développeur:** Anthropic PBC [1]
- **Dépôt:** github.com/anthropics/rattle [1]
- **Publié sur GitHub:** 17 décembre 2026 [8]
- **Licence:** Licence Apache 2.0 [1]
- **Statut:** Préversion de recherche (non maintenue) [1]
- **Plateforme cible:** Linux x86-64 (sans glibc) [1]
- **Filiation syntaxique:** De type Rust, vérificateur d'emprunts de style Polonius [1]
- **Système de preuve:** AnTT (théorie des types cubique cartésienne) [3]
- **Modèle machine:** x86 et processus Linux (en Lean et AnTT) [4]
- **Étoiles GitHub:** environ 20,1 k étoiles, environ 1,4 k forks (au 2026-12-19) (au 2026-12-19) [1]
- **Audit de sécurité:** Aucun (pas pour la production) [1]

## Présentation de Rattle et contexte de recherche

Rattle est un langage de programmation système expérimental publié sous la licence Apache 2.0 dans le dépôt GitHub `anthropics/rattle` le 17 décembre 2026.[1][8] Anthropic indique avoir conçu Rattle parce que la vérification formelle devient essentielle à la correction et à la sécurité des logiciels lorsque les grands modèles de langage écrivent l'essentiel du code, les modèles plus performants pouvant mécaniser des preuves pour des programmes de plus en plus complexes.[1]

Deux mois plus tôt, le 22 octobre 2026, la Frontier Red Team d'Anthropic et Theorem ont publié des travaux montrant que Claude génère des preuves de sécurité au niveau assembleur pour RISC-V sur plus de 100 bibliothèques open source, et met au jour des bogues jusque-là non détectés.[6] Contrairement à ces travaux antérieurs sur les bibliothèques RISC-V, Rattle constitue un ensemble complet d'outils de recherche, explicitement présenté comme non maintenu, n'acceptant pas de contributions et non audité en matière de sécurité.[1] Le dépôt contient également deux fichiers de compétences pour agents IA au format Agent Skills.[1]

## Architecture de Rattle : compilateur, AnTT et modèle x86

Le dépôt `anthropics/rattle` organise le projet en trois composants principaux.[1]

| Dossier | Rôle | Détails clés |
| --- | --- | --- |
| `rattle/` | Langage, compilateur, bibliothèque standard, exemples | Syntaxe de type Rust, contrats `requires`/`ensures`, backend O3 auto-hébergé [1][2] |
| `antt/` | Assistant de preuve (AnTT) | Théorie des types cubique cartésienne prédicative, vérification parallèle avec cache, bibliothèque Rust [3] |
| `x86-model/` | Modèle de processeur et de processus Linux | Sémantique opérationnelle des processus x86 et Linux en Lean et AnTT [4] |

Les fonctions de Rattle annotent leurs préconditions et postconditions à l'aide de clauses `requires` et `ensures` écrites en AnTT.[1] Par exemple, un accesseur `Vec::at` omet les vérifications de bornes à l'exécution, car les appelants doivent prouver à la compilation que l'indice se trouve dans les bornes.[1] Même les blocs `unsafe` sont vérifiés avec le code sûr.[2] Pour compiler le compilateur Rattle auto-hébergé à partir des sources, Cargo compile AnTT (en Rust), AnTT exécute un compilateur Rattle de référence plus petit écrit en AnTT, puis le compilateur se reconstruit lui-même ; la séquence se termine par deux compilations O3 qui doivent être identiques octet par octet.[2] Anthropic présente comme objectifs de conception des builds de débogage dix fois plus rapides que Rust et des reconstructions incrémentales inférieures à 100 ms.[1][8]

## Démonstrations et artefacts du dépôt

Le README du dépôt met en avant des démonstrations couvrant les trois composants.[1]

- **`zlib` vérifié :** trois implémentations satisfont la même spécification de 500 lignes, dont une version en assembleur AVX-512 écrite à la main en ligne.[1] Anthropic indique une décompression de fichiers entiers environ 1,5 fois plus rapide que `libdeflate` dans des benchmarks préliminaires ; TokenPost précise que ce résultat provient d'un premier autotest optimisé pour une seule puce AMD.[1][7]
- **Compilateur d'expressions et lancer de rayons vérifiés :** comprend un petit compilateur de langage d'expressions prouvé de bout en bout par rapport à un interpréteur, ainsi qu'un lancer de rayons vérifié depuis une physique sur les nombres réels jusqu'au SIMD en virgule flottante et aux threads.[1]
- **Preuves à grande échelle dans AnTT :** Anthropic indique avoir traduit et vérifié plus de 230 000 théorèmes de Mathlib (Lean), ainsi qu'une traduction AnTT de 1,4 Go d'une preuve Lean de l'hypothèse de Riemann généralisée, en précisant explicitement que cette preuve n'a pas encore été évaluée par des pairs.[1]
- **Modèle de processeur x86 exécutable :** construit en Lean (`x86-run`), le modèle formel démarre Linux depuis la réinitialisation jusqu'à un shell sur quatre processeurs virtuels et exécute des logiciels en espace utilisateur, dont GCC, Python, Java avec JIT, nginx et Doom.[1][4]

## Limites de la vérification, modèle de menace et points non confirmés

Rattle définit une sémantique formelle sur sa représentation intermédiaire de niveau intermédiaire (MIR), et ses backends vérifiés prouvent que la transformation du MIR en exécutable x86-64 Linux préserve la sémantique du programme.[1][2] Cependant, le langage de surface ne dispose pas encore d'une sémantique formelle : la compilation frontale du code source Rattle vers le MIR est donc **considérée comme fiable plutôt que vérifiée**.[1][5] Comme l'a souligné TokenPost, un bogue dans cette première étape de compilation peut faire en sorte que les preuves s'appliquent à un programme différent de celui que le développeur voulait.[7]

Le modèle de menace liste des composants de confiance supplémentaires et des limites connues : le noyau de vérification rapide et l'élaborateur d'AnTT n'ont pas été relus ligne par ligne par un humain ; l'amorçage fait confiance au build Rust non vérifié d'AnTT et lie statiquement AnTT et musl à l'exécutable `rattle` (même si les preuves des backends sont revérifiées par AnTT seul) ; et les modèles x86 et Linux sont testés contre le matériel, sans être prouvés équivalents aux processeurs physiques ou aux noyaux réels.[1][2][5] Rattle suppose l'absence de débogueur, de fichiers de build malveillants ou de caches partagés hostiles, ainsi que de modification de la mémoire `/proc/self`, et ne garantit rien contre les interruptions dues à la pile ou au tas, les canaux auxiliaires temporels, ni les builds exécutés sans preuves.[1][5] La vérification de bout en bout, du code source de surface jusqu'aux octets machine, les audits de sécurité indépendants, les cibles autres que Linux ou x86-64, ainsi que toute feuille de route vers la production restent non confirmés au 19 décembre 2026.[1][2][5]

## Questions fréquentes

### Qu'est-ce que Rattle ?

Rattle est un langage de programmation système open source, de type Rust et à types dépendants, publié par Anthropic en version de préversion de recherche en décembre 2026. Il associe le code à des contrats et des preuves mathématiques en AnTT, dans le but de vérifier des binaires par rapport à des modèles formels de x86 et de Linux. [1][3][4]

### Rattle vérifie-t-il formellement le code depuis les sources jusqu'à l'exécutable ?

Non. Le backend vérifié de Rattle prouve la préservation de la sémantique entre sa représentation intermédiaire (MIR) et les binaires x86-64 Linux, mais l'étape frontale qui traduit le code source Rattle en MIR est considérée comme fiable et n'est pas vérifiée. [1][5][7]

### Peut-on utiliser Rattle en production aujourd'hui ?

Non. Anthropic avertit explicitement que Rattle est une préversion de recherche non maintenue, comportant des failles connues dans Rattle comme dans AnTT, qu'elle n'a fait l'objet d'aucun audit de sécurité et qu'elle ne doit pas être utilisée pour des déploiements en production ni pour du code non fiable. [1][5]

### Qu'est-ce qu'AnTT dans le dépôt Rattle ?

AnTT est l'assistant de preuve d'Anthropic, qui implémente une théorie des types cubique cartésienne prédicative inspirée de Cubical Agda et de cooltt. Il vérifie les contrats et preuves de Rattle et a également servi, dans ce dépôt, à vérifier plus de 230 000 théorèmes de Mathlib traduits depuis Lean. [1][3]

## Phrases citables

- Anthropic a publié le dépôt anthropics/rattle sous licence Apache 2.0 sur GitHub le 17 décembre 2026. [1][8]
- Rattle regroupe trois dossiers principaux : le compilateur et la bibliothèque standard de Rattle, l'assistant de preuve AnTT, et le modèle x86-model pour les processus x86 et Linux. [1]
- Le backend vérifié de Rattle prouve la préservation de la sémantique entre le MIR et les exécutables x86-64 Linux, tandis que le passage du code source au MIR reste considéré comme fiable et non vérifié. [1][2][7]
- Anthropic qualifie Rattle de préversion de recherche non maintenue et non auditée, comportant des failles connues, et déconseille son usage en production. [1][5]
- Les démonstrations du dépôt incluent un zlib vérifié, dont la vitesse est d'environ 1,5 fois supérieure à celle de libdeflate dans un autotest préliminaire, ainsi que plus de 230 000 théorèmes de Mathlib vérifiés dans AnTT. [1][7]
- Rattle ne cible actuellement que Linux x86-64, sans glibc. [1][2]

## Chronologie

- 2026-10-22: L'équipe Frontier Red Team d'Anthropic publie des travaux sur l'utilisation de Claude pour la vérification formelle de RISC-V au niveau assembleur sur plus de 100 bibliothèques open source. [6]
- 2026-12-17: Anthropic publie le dépôt anthropics/rattle, en préversion de recherche, sur GitHub sous licence Apache 2.0. [1][8]

## Sources

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (consulté 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (consulté 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (consulté 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (consulté 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (consulté 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. publié 2026-10-22. https://www.anthropic.com/research/formal-verification (consulté 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. publié 2026-12-19. https://www.tokenpost.com/news/technology/78715 (consulté 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. publié 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (consulté 2026-12-19; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Rattle." Version 1102744b, 2026-12-19. https://mimirwiki.com/fr/wiki/rattle
---

Canonical page: [https://mimirwiki.com/fr/wiki/rattle](https://mimirwiki.com/fr/wiki/rattle)
