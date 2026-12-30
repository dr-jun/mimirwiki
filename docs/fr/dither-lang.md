---
title: "Dither (langage de programmation)"
subtitle: "Langage de dessin et de son pour CPU et GPU"
canonical_url: https://mimirwiki.com/fr/wiki/dither-lang
language: fr
page_class: entity
revision_sha256: 214d228f3a6eed9b25f9189c277c3fc3110b700a1c5e6f977eb5e4d9263003c2
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/dither-lang.md
  txt: https://mimirwiki.com/fr/wiki/dither-lang.txt
  json: https://mimirwiki.com/fr/wiki/dither-lang.json
  jsonld: https://mimirwiki.com/fr/wiki/dither-lang.jsonld
translations:
  en: https://mimirwiki.com/wiki/dither-lang
  ko: https://mimirwiki.com/ko/wiki/dither-lang
  ja: https://mimirwiki.com/ja/wiki/dither-lang
  zh: https://mimirwiki.com/zh/wiki/dither-lang
  es: https://mimirwiki.com/es/wiki/dither-lang
  de: https://mimirwiki.com/de/wiki/dither-lang
  pt: https://mimirwiki.com/pt/wiki/dither-lang
  ru: https://mimirwiki.com/ru/wiki/dither-lang
  it: https://mimirwiki.com/it/wiki/dither-lang
  hi: https://mimirwiki.com/hi/wiki/dither-lang
  ar: https://mimirwiki.com/ar/wiki/dither-lang
---

> Canonical page: [https://mimirwiki.com/fr/wiki/dither-lang](https://mimirwiki.com/fr/wiki/dither-lang)

# Dither (langage de programmation)

> Dither est un langage de programmation créé par Lingdong Huang au MIT Media Lab pour réaliser des programmes graphiques et sonores s'exécutant sur CPU et GPU. Les programmeurs peuvent exécuter le même code directement en mode interprété ou le convertir en C ou en JavaScript une fois terminé. Dither compile le code directement en shaders, de petits programmes exécutés sur une carte graphique, et prend en charge Windows, macOS, Linux et les navigateurs web. Chacun peut tester Dither sans installation dans un éditeur en ligne sur navigateur, et son développeur indique que le langage est toujours en développement actif avec des parties incomplètes.

Dither est un langage de programmation conçu pour le code créatif (creative coding), c'est-à-dire l'écriture de programmes qui dessinent des images et génèrent du son. Lingdong Huang, du groupe Future Sketches au MIT Media Lab, développe Dither depuis 2025. Les programmeurs peuvent exécuter le code Dither directement sans le compiler ou le convertir en C, en JavaScript ou en shaders pour carte graphique.

**Aussi connu sous le nom de:** dither-lang, Langage Dither, LingDong Dither

## Faits clés

- **Créateur:** Lingdong Huang (MIT Media Lab, groupe Future Sketches) [7]
- **Première version binaire:** v0.0.1 (11 août 2025) [3]
- **Dernière version:** v0.0.4 (5 octobre 2026) (au 2026-12-30) [3]
- **Plateformes prises en charge:** Windows, macOS, Linux et navigateurs web [2]
- **Cibles d'exécution:** Machine virtuelle Dither, C, JavaScript/HTML et shaders GPU [2]
- **État du développement:** En développement actif ; certains composants ne sont pas encore pleinement fonctionnels (au 2026-12-30) [2]

## Informations de base

- **Nom:** Dither (dither-lang) [2]
- **Développeur:** Lingdong Huang [1]
- **Groupe de recherche:** Groupe Future Sketches, MIT Media Lab [7]
- **Objectif:** Code créatif pour les graphismes visuels et le son [1]
- **Première version binaire:** v0.0.1 (11 août 2025) [3]
- **Dernière version:** v0.0.4 (5 octobre 2026) (au 2026-12-30) [3]
- **Extension de fichier:** .dh [2]
- **Modes d'exécution:** Interprété (Dither VM) et compilé (C, JavaScript) [2]
- **Prise en charge GPU:** Compile le code Dither directement en shaders [2]
- **Plateformes:** Windows, macOS, Linux et navigateurs web [2]
- **Outils sur navigateur:** Éditeur de texte en ligne et éditeur par blocs [1]
- **Licence du dépôt:** Aucune mentionnée sur GitHub (au 2026-12-30) [2]

## Présentation de Dither

Dither est un langage de programmation conçu pour le code créatif (creative coding), qui consiste à créer de l'art visuel, des graphismes interactifs et du son à l'aide de code.[1][2] Lingdong Huang développe Dither en tant qu'étudiant en première année de master au sein du groupe Future Sketches du MIT Media Lab.[1][7] Huang a obtenu un diplôme de premier cycle (bachelor's degree) en informatique et en art à l'université Carnegie-Mellon (Carnegie Mellon University) en 2019.[7]

Le groupe Future Sketches étudie le logiciel en tant que matériau pour l'art et le design et conçoit des outils dédiés au code créatif.[8] Selon le site web de Dither, les programmeurs peuvent exécuter le code Dither immédiatement sans étape de compilation, ou convertir le code finalisé en C ou en JavaScript.[1][2] Les programmeurs peuvent également écrire des shaders, c'est-à-dire de petits programmes exécutés sur une carte graphique (GPU), dans le même langage.[1][2]

Le site officiel de Dither précise que la syntaxe est familière aux personnes habituées aux langages proches du C.[1] Le site présente Dither à l'aide d'un exemple d'affichage en une seule ligne : `io.println("hello world from dither!")`.[1]

## Fonctionnalités de Dither

La documentation de Dither répertorie cinq choix fondamentaux de conception du langage effectués par son créateur.[1][2]

- **Choix entre interprétation et compilation :** Les programmeurs peuvent exécuter le code directement en mode interprété pendant l'édition, puis le traduire en C ou en JavaScript une fois terminé.[2]
- **Inférence de types :** Dither détecte automatiquement le type de données de chaque variable, de sorte que les programmeurs n'ont pas besoin d'indiquer explicitement le type sur chaque variable.[1][2]
- **Calcul vectoriel et matriciel intégré :** Les opérations sur les vecteurs et les matrices (grilles de nombres utilisées pour les positions en 2D et en 3D) sont intégrées directement dans la syntaxe.[1][2]
- **Bibliothèques pour les pixels et le son :** Les bibliothèques standard se concentrent sur l'affichage des pixels à l'écran et l'envoi du signal audio aux haut-parleurs.[1][2]
- **Éditeurs sur navigateur :** Le site officiel propose un éditeur de code en ligne ainsi qu'un éditeur de style Scratch dans lequel les utilisateurs font glisser et connectent des blocs.[1]

En interne, Dither convertit d'abord le code source en une représentation intermédiaire de plus bas niveau.[2] Dither traduit ensuite ce code intermédiaire en C ou en JavaScript, ou l'exécute directement au sein de la machine virtuelle Dither (un programme qui exécute le code étape par étape).[2]

## Comment exécuter Dither

Les utilisateurs peuvent essayer Dither sans installer de logiciel en ouvrant l'éditeur de code en ligne ou l'éditeur par blocs sur le site officiel de Dither.[1][2] Pour une utilisation locale, le créateur distribue des outils en ligne de commande pour macOS, Windows et Linux, ainsi qu'une application de bureau pour macOS appelée `DitherIDE`.[3]

Le tableau ci-dessous présente les quatre principales options en ligne de commande documentées dans le dépôt de Dither.[2]

| Commande | Fonction |
| --- | --- |
| `dither -x file.dh` | S'exécute directement en mode interprété sur la machine virtuelle Dither |
| `dither -xvt c file.dh` | Traduit en C et exécute (nécessite un compilateur C tel que GCC, Clang ou MSVC) |
| `dither -xvt html file.dh` | Traduit en JavaScript et démarre un serveur local pour une exécution dans un navigateur web |
| `dither -i` | Ouvre un interpréteur interactif (shell) permettant de saisir du code ligne par ligne |

La compilation de Dither à partir du code source nécessite un compilateur C/C++ (GCC, Clang ou MSVC) ainsi que Node.js en version 18 ou supérieure, selon le guide de développement du dépôt.[4] L'exécution locale d'applications graphiques compilées depuis les sources requiert également la compilation d'un moteur de fenêtrage propre à la plateforme, tel que Cocoa sous macOS ou X11/GLX sous Linux.[4]

## Graphismes et son dans Dither

Dither associe les fonctionnalités matérielles telles que les graphismes et l'audio aux interfaces de programmation natives de chaque système d'exploitation, tout en conservant une interface Dither unique et cohérente.[2] Le site officiel présente quatre modules créatifs principaux : le dessin 2D (`std/drw`), la sortie audio directe (`std/snd`), le rendu 3D accéléré par GPU (`std/rdr`) et les shaders de fragments GPU (`std/frag`).[1] Le site web souligne que son module de dessin 2D utilise des commandes similaires à celles de Processing, un autre outil conçu pour la programmation visuelle.[1]

Le dépôt Dither comprend des fichiers d'exemple `.dh` dans son dossier `examples`, couvrant le dessin interactif (`mousepaint.dh`), le son (`piano.dh`), l'éclairage (`light2d.dh`) et le tramage (dithering, `odither.dh`).[5] Son créateur Lingdong Huang maintient également un dépôt GitHub distinct nommé `dither-sketches`, qui rassemble des scènes 3D, des jeux et des paysages génératifs écrits en Dither.[2][6]

## État du développement et versions de Dither

Lingdong Huang indique en haut du fichier README de Dither que le langage est en cours de développement actif et que certains composants ne fonctionnent pas encore complètement.[2] La page des versions sur GitHub recense quatre versions binaires publiées entre août 2025 et octobre 2026.[3]

- **v0.0.1 (11 août 2025) :** Première version expérimentale en ligne de commande pour macOS, Windows et Linux.[3]
- **v0.0.2 (13 novembre 2025) :** Ajout de l'interpréteur interactif `-i`, renommage des bibliothèques standard et extension des macros.[3]
- **v0.0.3 (3 avril 2026) :** Introduction d'un ensemble expérimental de 8 Mo réunissant un IDE de bureau pour macOS et des outils en ligne de commande.[3]
- **v0.0.4 (5 octobre 2026) :** Dernière version binaire en date du 30 décembre 2026, fournissant les outils CLI pour macOS, Windows et Linux ainsi que `DitherIDE` pour macOS.[3]

Au 30 décembre 2026, le dépôt GitHub de Dither ne mentionne aucune licence logicielle.[2]

## Questions fréquentes

### Qu'est-ce que Dither ?

Dither est un langage de programmation conçu pour le code créatif, permettant aux utilisateurs d'écrire des programmes qui dessinent des images et produisent du son. Il prend en charge l'exécution directe en mode interprété, la compilation vers C ou JavaScript et la compilation du code en shaders GPU. [1][2]

### Qui a créé Dither ?

Lingdong Huang a créé Dither alors qu'il était étudiant en première année de master au sein du groupe Future Sketches du MIT Media Lab. Huang a obtenu un diplôme en informatique et en art à l'université Carnegie-Mellon (Carnegie Mellon University) en 2019. [1][7][8]

### Comment essayer Dither sans l'installer ?

Tout le monde peut essayer Dither dans un navigateur web à l'aide de l'éditeur en ligne (Online Editor) ou de l'éditeur par blocs de style Scratch (Blocks Editor) sur le site officiel de Dither. Les utilisateurs peuvent modifier des exemples de programmes et les exécuter directement sur la page sans télécharger de fichiers. [1][2]

### Dither peut-il s'exécuter sur un GPU ?

Oui, Dither compile directement le code écrit en Dither en shaders, qui sont de petits programmes exécutés sur une carte graphique (GPU). Le site officiel présente également le rendu 3D accéléré par GPU aux côtés des shaders de fragments. [1][2]

### Quels systèmes Dither prend-il en charge ?

Dither et ses bibliothèques standard fonctionnent sous Windows, macOS, Linux et dans les navigateurs web. La version v0.0.4 du 5 octobre 2026 fournit des binaires en ligne de commande pour Windows, macOS et Linux, ainsi que l'application de bureau DitherIDE pour macOS. [2][3]

### Dither est-il achevé ?

Non, le développeur précise sur la page GitHub du projet que Dither est en développement actif et comporte encore des composants qui ne fonctionnent pas entièrement. Au 30 décembre 2026, la version la plus récente est la v0.0.4 du 5 octobre 2026. [2][3]

## Phrases citables

- Dither est un langage de programmation dédié au code créatif, développé par Lingdong Huang au sein du groupe Future Sketches du MIT Media Lab. [1][7]
- Dither traduit le code source en une représentation intermédiaire pouvant s'exécuter directement sur la machine virtuelle Dither ou être compilée en C ou en JavaScript. [2]
- Dither compile le code Dither directement en shaders pour carte graphique et s'exécute avec ses bibliothèques standard sous Windows, macOS, Linux et dans les navigateurs web. [1][2]
- Dither comprend l'inférence automatique de types, des opérations vectorielles et matricielles intégrées, des bibliothèques de gestion des pixels et de l'audio, ainsi que des éditeurs de texte et par blocs sur navigateur. [1][2]
- La première version binaire de Dither, v0.0.1, est parue le 11 août 2025, et la dernière version, v0.0.4, est sortie le 5 octobre 2026. [3]
- La compilation de Dither à partir du code source nécessite un compilateur C/C++ (GCC, Clang ou MSVC) et Node.js v18 ou une version ultérieure. [4]
- Le développeur de Dither indique que le langage est en développement actif avec des composants incomplets, et le dépôt GitHub ne mentionne aucune licence au 30 décembre 2026. [2]

## Chronologie

- 2025-08-11: Lingdong Huang publie la v0.0.1, première version binaire expérimentale en ligne de commande de Dither. [3]
- 2025-11-13: Dither v0.0.2 ajoute l'interpréteur interactif -i et met à jour les bibliothèques standard. [3]
- 2026-04-03: Dither v0.0.3 introduit un ensemble expérimental comprenant un IDE de bureau pour macOS et des outils CLI. [3]
- 2026-10-05: Dither v0.0.4 fournit des binaires en ligne de commande pour macOS, Windows et Linux ainsi que DitherIDE pour macOS. [3]

## Sources

1. Dither: a programming language for creative coding. Lingdong Huang. https://dither-lang.netlify.app/ (consulté 2026-12-30; tier 3: official site)
2. LingDong-/dither-lang: A New Language for Creative Coding. GitHub. publié 2026-12-29. https://github.com/LingDong-/dither-lang (consulté 2026-12-30; tier 3: official site)
3. Releases · LingDong-/dither-lang. GitHub. publié 2026-10-05. https://github.com/LingDong-/dither-lang/releases (consulté 2026-12-30; tier 3: official site)
4. dither-lang/DEVELOPMENT.md. GitHub. https://github.com/LingDong-/dither-lang/blob/main/DEVELOPMENT.md (consulté 2026-12-30; tier 3: official site)
5. dither-lang/examples. GitHub. https://github.com/LingDong-/dither-lang/tree/main/examples (consulté 2026-12-30; tier 3: official site)
6. LingDong-/dither-sketches: Sketches in the Dither Programming Language. GitHub. https://github.com/LingDong-/dither-sketches (consulté 2026-12-30; tier 3: official site)
7. Overview, Lingdong Huang. MIT Media Lab. https://www.media.mit.edu/people/lingdong/overview/ (consulté 2026-12-30; tier 2: academic or news)
8. Overview, Future Sketches. MIT Media Lab. https://www.media.mit.edu/groups/future-sketches/overview/ (consulté 2026-12-30; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Dither (langage de programmation)." Version 214d228f, 2026-12-30. https://mimirwiki.com/fr/wiki/dither-lang
---

Canonical page: [https://mimirwiki.com/fr/wiki/dither-lang](https://mimirwiki.com/fr/wiki/dither-lang)
