---
title: "SVT-AV2 (Scalable Video Technology for AV2)"
subtitle: "Encodeur logiciel open source sous licence BSD-3-Clause-Clear pour le format vidéo AV2 d'AOMedia, dont la première version officielle v0.1 est parue en décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/svt-av2
language: fr
page_class: entity
revision_sha256: 4a628db8ad3f37035431d00d1620920285b73e60af5a71c9911fd9cc008dbbec
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/fr/wiki/svt-av2.md
  txt: https://mimirwiki.com/fr/wiki/svt-av2.txt
  json: https://mimirwiki.com/fr/wiki/svt-av2.json
  jsonld: https://mimirwiki.com/fr/wiki/svt-av2.jsonld
translations:
  en: https://mimirwiki.com/wiki/svt-av2
  ko: https://mimirwiki.com/ko/wiki/svt-av2
  ja: https://mimirwiki.com/ja/wiki/svt-av2
  zh: https://mimirwiki.com/zh/wiki/svt-av2
  es: https://mimirwiki.com/es/wiki/svt-av2
  de: https://mimirwiki.com/de/wiki/svt-av2
  pt: https://mimirwiki.com/pt/wiki/svt-av2
  ru: https://mimirwiki.com/ru/wiki/svt-av2
  it: https://mimirwiki.com/it/wiki/svt-av2
  hi: https://mimirwiki.com/hi/wiki/svt-av2
  ar: https://mimirwiki.com/ar/wiki/svt-av2
---

> Canonical page: [https://mimirwiki.com/fr/wiki/svt-av2](https://mimirwiki.com/fr/wiki/svt-av2)

# SVT-AV2 (Scalable Video Technology for AV2)

> Après la publication par AOMedia de la spécification AV2 v1.0.0 et du code de référence libavm le 28 mai 2026, le dépôt SVT-AV2 (créé le 26 mars 2026) est devenu testable publiquement en décembre 2026. Sa première version officielle v0.1 (commit 3864e44), étiquetée le 22 décembre 2026, a été publiée sur GitHub le 25 décembre 2026 (01:19 UTC). SVT-AV2 v0.1 prend en charge l'encodage à accès aléatoire (VOD) en YUV/Y4M 8 et 10 bits, les préréglages MRS (-2) à M5 (M5 par défaut) et le codage multivue (2 à 4 vues), avec sortie IVF ou OBU brute vérifiée au bit près face à libavm v1.0.0. Au 26 décembre 2026, le dépôt comptait 250 étoiles GitHub, 18 forks et 27 tickets ouverts ; le grain de film, les métadonnées HDR, le mode temps réel et le mode sans perte manquent encore. Les tests indépendants de débit BD-rate et de vitesse restent non confirmés.

SVT-AV2 (Scalable Video Technology for AV2) est un encodeur vidéo logiciel open source pour la spécification de codage vidéo AV2 de l'Alliance for Open Media (AOMedia), développé au sein du groupe de travail sur l'implémentation logicielle d'AOMedia (Software Implementation Working Group, SIWG). Distribué sous la licence BSD 3-Clause Clear, il s'appuie sur l'architecture SVT-AV1 et fournit à la fois une bibliothèque d'encodage et un outil en ligne de commande nommés svtav2.

**Aussi connu sous le nom de:** Scalable Video Technology for AV2, svtav2, AOMediaCodec/SVT-AV2, encodeur AV2

## Faits clés

- **Groupe de travail:** AOMedia Software Implementation Working Group (SIWG) [5]
- **Licence:** BSD 3-Clause Clear License + AOMedia Patent License 1.0 [6]
- **Première version officielle:** v0.1 (étiquetée le 22 déc. 2026 ; publiée le 25 déc. 2026 à 01:19 UTC ; commit 3864e44) [3]
- **Nom du binaire / de la bibliothèque:** svtav2 (interface en ligne de commande et bibliothèque d'encodage) [1]
- **Métriques GitHub:** 250 étoiles, 18 forks, 27 tickets ouverts (au 26 déc. 2026) (au 2026-12-26) [2]
- **Spécification du codec sous-jacent:** AV2 v1.0.0 (publiée le 28 mai 2026 par AOMedia) [8]

## Informations de base

- **Nom:** SVT-AV2 (svtav2) [5]
- **Organisation:** Alliance for Open Media (SIWG) [5]
- **Langage principal:** C (avec instructions SIMD x86-64 et AArch64) [2]
- **Licence:** BSD 3-Clause Clear License [6]
- **Création du dépôt:** 26 mars 2026 [2]
- **Dernière version:** v0.1 (tag du 2026-12-22 ; publiée le 2026-12-25) [4]
- **Référence du flux binaire:** libavm v1.0.0 (spécification AV2) [5]
- **Plateformes (CI):** Linux, macOS, Windows (64 bits x86-64 et AArch64) [7]

## Relation avec SVT-AV1 et la spécification AV2

SVT-AV2 implémente le format de codage vidéo de nouvelle génération **AV2** d'AOMedia sur l'architecture multithread orientée processus Scalable Video Technology (SVT) héritée de SVT-AV1 (créée par Intel avec Netflix et adoptée par le SIWG d'AOMedia en août 2020).[5] AOMedia a publié la spécification **AV2 Bitstream & Decoding Process Specification v1.0.0** ainsi que son logiciel de référence `avm` le **28 mai 2026**, mettant en avant des objectifs d'efficacité de compression accrue, de streaming, de télédiffusion, de visioconférence, d'AR/VR, de diffusion en écran partagé et de meilleure gestion des contenus d'écran.[8][9]

Destiné à la production VOD, aux communications en temps réel (RTC), à la diffusion en direct et aux images fixes, SVT-AV2 distribue sa bibliothèque d'encodage et son application en ligne de commande sous le nom `svtav2`.[5] Une couverture technologique indépendante par Phoronix a souligné qu'Intel et des organisations partenaires dirigent le développement en tant que projet officiel d'AOMedia, le présentant comme la voie de succession de SVT-AV1.[10][11]

## Version v0.1 de décembre 2026 et périmètre fonctionnel actuel

Après de précédentes versions candidates telles que `v0.1-rc2` signalée le 19 décembre 2026, `AOMediaCodec/SVT-AV2` a publié sa première version officielle, **`v0.1`**, étiquetée le 22 décembre 2026 (commit `3864e44`, vérifié par GPG par Christopher Degawa) et mise en ligne sur GitHub le 25 décembre 2026 à 01:19 UTC.[3][4][11] Le journal des modifications complet de la version `v0.1` répertorie :

- **Encodeur** : le mode VBR en une passe élargit la plage maximale de quantification (`q`) proportionnellement à l'ampleur d'un dépassement important de taille d'image (#609) ; optimisations pour la transformée inter-composantes (Cross-component transform, CCTX) utilisant la corrélation des coefficients U/V et pour la transformée secondaire inter (Inter Secondary Transform, IST) (#612).[4]
- **Arm** : ajout d'une implémentation Neon de l'interpolation bicubique de gradient à haute profondeur de bits pour le raffinement du flux optique (#611).[4]
- **Compilation et CI** : réimportation du fichier `PATENTS` depuis `avm` et renommage de `PATENTS.md` en `PATENTS` (#610) ; les compilations de pull requests issues de forks récupèrent désormais le commit exact en tête de la PR et localisent l'action de compilation en mode cône (#613).[4]

Selon le fichier README du dépôt, la version `v0.1` vérifie la reconstruction exacte au bit près par rapport à `libavm v1.0.0`, prend en charge l'encodage à **accès aléatoire (VOD)** avec les préréglages **MRS (-2), MR (-1), M0 à M5** (M5 par défaut), le contrôle de débit via CRF (par défaut), CQP, CRF plafonné et VBR en 1 ou 2 passes (CBR uniquement en mode faible latence expérimental), les entrées YUV brutes ou Y4M en **8 bits/10 bits** (4:2:0, 4:2:2, 4:4:4), **2 à 4 flux multivues**, ainsi que les sorties IVF ou OBU brutes.[5] Les fonctionnalités **pas encore prises en charge** incluent la synthèse de grain de film, les métadonnées HDR, la signalisation de description colorimétrique, le redimensionnement ou la mise à l'échelle des références, les trames de commutation (switch frames), le codage sans perte, la segmentation (`--aq-mode 1`, cartes ROI) et le mode temps réel (`--rtc`) ; les projets amont FFmpeg, GStreamer, HandBrake et libavif n'intègrent pas encore SVT-AV2 (une série de correctifs existe dans `ffmpeg_plugin/` pour FFmpeg n9.0).[5][11]

## Prérequis de compilation, prise en charge SIMD et licences

SVT-AV2 se compile avec CMake uniquement sur les plateformes 64 bits (les cibles 32 bits ne sont pas prises en charge) ; les compilations x86-64 nécessitent également NASM.[5][7] L'intégration continue couvre **Linux x86-64** (GCC, Clang), **macOS** sur Apple Silicon et x86-64 (Apple Clang), ainsi que **Windows x86-64** (Visual Studio 2019, MinGW-w64 GCC).[7]

La répartition dynamique du processeur à l'exécution sélectionne l'implémentation SIMD la plus rapide prise en charge : **SSE2, SSSE3, SSE4.1, AVX2 et AVX-512** sur x86-64, et **Neon** (y compris RDM, DotProd, I8MM), **SVE** et **SVE2** sur AArch64.[7] La documentation recommande un nombre élevé de cœurs accompagné d'AVX2 ou de Neon, précisant que les préréglages MRS à M0 peuvent consommer plus de 1 Go de mémoire même sur de courtes séquences selon la définition, l'anticipation (lookahead) et le niveau de parallélisme (`--lp`, de 0 à 6).[7]

L'encodeur est distribué sous la licence **BSD 3-Clause Clear License** (copyright 2021, Alliance for Open Media), qui autorise la redistribution commerciale sous réserve du maintien des mentions légales, tout en n'accordant explicitement **aucune licence de brevet expresse ou implicite** dans le fichier BSD lui-même ; le fichier README du dépôt mentionne son association avec la licence **Alliance for Open Media Patent License 1.0**.[5][6]

## Activité du dépôt et éléments non confirmés

Au 26 décembre 2026, l'instantané de l'API GitHub pour `AOMediaCodec/SVT-AV2` enregistrait **250 étoiles**, **18 forks**, **14 observateurs (watchers)** et **27 tickets ouverts** (créé le 26 mars 2026 ; langage principal C).[2] À noter que le fichier `README.md` indique que le projet maintient actuellement au maximum 10 pull requests ouvertes simultanément et accueille favorablement les contributions assistées par IA soigneusement relues conformément à la politique d'AOMedia.[5]

Au 26 décembre 2026, **aucun test indépendant d'efficacité de compression BD-rate ou de vitesse d'encodage** comparant SVT-AV2 `v0.1` à SVT-AV1 ou à `libavm` n'avait été publié (Phoronix indiquait que les tests processeur préliminaires commençaient tout juste le 25 décembre), et les **calendriers de déploiement commercial des décodeurs matériels AV2** restent non confirmés dans les sources citées.[5][10]

## Questions fréquentes

### En quoi SVT-AV2 diffère-t-il de SVT-AV1, et quand la spécification AV2 a-t-elle été publiée ?

SVT-AV2 cible le nouveau codec vidéo AV2 d'AOMedia tout en réutilisant l'architecture multithread SVT introduite par SVT-AV1. AOMedia a publié la spécification AV2 v1.0.0 et son logiciel de référence le 28 mai 2026. [5][8]

### Quels sont les changements apportés par la première version officielle SVT-AV2 v0.1 ?

SVT-AV2 v0.1 (étiquetée le 22 décembre 2026) a élargi la plage maximale de quantification VBR en une passe lors de forts dépassements (#609), optimisé les transformées CCTX et IST (#612), ajouté l'interpolation bicubique de gradient à haute profondeur de bits sous Arm Neon (#611), renommé PATENTS.md en PATENTS à partir d'avm (#610) et corrigé la récupération CI des pull requests issues de forks (#613). [4]

### SVT-AV2 peut-il être intégré dans un logiciel de streaming commercial ?

Oui, selon les termes de la licence BSD 3-Clause Clear License (associée à l'AOMedia Patent License 1.0 mentionnée dans le README), à condition que les mentions de droit d'auteur et clauses de non-responsabilité soient conservées. Il convient de noter que la v0.1 est une version précoce dont les options CLI, la sortie et l'API sont susceptibles d'évoluer d'un commit à l'autre. [5][6]

### Quels sont les noms de la bibliothèque et de l'outil en ligne de commande pour SVT-AV2 ?

La bibliothèque d'encodage et l'exécutable en ligne de commande portent tous deux le nom svtav2. [1][5]

### Quelles plateformes, architectures CPU et fonctionnalités sont prises en charge ou absentes dans la version v0.1 ?

SVT-AV2 se compile sous Linux, macOS et Windows en 64 bits avec prise en charge SIMD pour x86-64 (jusqu'à AVX-512, nécessite NASM) et AArch64 (Neon, SVE, SVE2). L'encodage à accès aléatoire (VOD) en 8/10 bits et les flux multivues (2 à 4 vues) fonctionnent, tandis que la synthèse de grain de film, les métadonnées HDR, le codage sans perte, la segmentation, le mode temps réel et l'intégration amont dans FFmpeg ou HandBrake ne sont pas encore inclus. [5][7]

## Phrases citables

- SVT-AV2 v0.1 (commit 3864e44, étiquetée le 22 décembre 2026 et publiée le 25 décembre 2026) est la première version officielle de l'encodeur logiciel AV2 du SIWG d'AOMedia. [3][4]
- AOMedia a publié la spécification AV2 v1.0.0 ainsi que le code de référence libavm le 28 mai 2026. [8]
- SVT-AV2 est distribué sous la licence BSD 3-Clause Clear License (qui exclut toute concession de brevet) conjointement avec l'AOMedia Patent License 1.0 référencée dans le README. [5][6]
- Au 26 décembre 2026, AOMediaCodec/SVT-AV2 comptait 250 étoiles, 18 forks et 27 tickets ouverts sur GitHub ; les tests indépendants de débit BD-rate et de vitesse restent non confirmés. [2][10]

## Chronologie

- 2020-08: Le prédécesseur SVT-AV1 est adopté par le groupe de travail sur l'implémentation logicielle (SIWG) d'AOMedia. [5]
- 2026-03-26: Le dépôt GitHub AOMediaCodec/SVT-AV2 est créé. [2]
- 2026-05-28: AOMedia publie la spécification AV2 Bitstream & Decoding Process Specification v1.0.0 ainsi que le code de référence AVM. [8]
- 2026-12-19: Phoronix signale une première disponibilité publique de SVT-AV2 avec la version candidate v0.1-rc2. [11]
- 2026-12-22: SVT-AV2 v0.1 (commit 3864e44) est étiquetée comme première version officielle. [3]
- 2026-12-25: SVT-AV2 v0.1 est publiée sur GitHub Releases (01:19 UTC) et fait l'objet d'un article sur Phoronix. [4][10]

## Sources

1. AOMediaCodec/SVT-AV2 GitHub Repository. GitHub / Alliance for Open Media. https://github.com/AOMediaCodec/SVT-AV2 (consulté 2026-12-26; tier 3: official site)
2. AOMediaCodec/SVT-AV2 GitHub REST API Metadata. GitHub. https://api.github.com/repos/AOMediaCodec/SVT-AV2 (consulté 2026-12-26; tier 3: official site)
3. SVT-AV2 Release [v0.1] - 2026-12-22. GitHub / Alliance for Open Media. publié 2026-12-22. https://github.com/AOMediaCodec/SVT-AV2/releases/tag/v0.1 (consulté 2026-12-26; tier 3: official site)
4. SVT-AV2 v0.1 Release JSON (GitHub API). GitHub. publié 2026-12-25. https://api.github.com/repos/AOMediaCodec/SVT-AV2/releases/tags/v0.1 (consulté 2026-12-26; tier 3: official site)
5. SVT-AV2 README.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/README.md (consulté 2026-12-26; tier 3: official site)
6. SVT-AV2 LICENSE.md (BSD 3-Clause Clear License). GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/LICENSE.md (consulté 2026-12-26; tier 3: official site)
7. SVT-AV2 System-Requirements.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/Docs/System-Requirements.md (consulté 2026-12-26; tier 3: official site)
8. AV2 Specification v1.0.0. Alliance for Open Media. publié 2026-05-28. https://av2.aomedia.org/ (consulté 2026-12-26; tier 3: official site)
9. Alliance for Open Media Official Website. Alliance for Open Media. https://aomedia.org/ (consulté 2026-12-26; tier 3: official site)
10. SVT-AV2 v0.1 Tagged As First Official Release. Phoronix. publié 2026-12-25. https://www.phoronix.com/news/SVT-AV2-0.1 (consulté 2026-12-26; tier 2: academic or news)
11. SVT-AV2 Available For Testing As First Open-Source AV2 Encoder. Phoronix. publié 2026-12-19. https://www.phoronix.com/news/SVT-AV2-Available (consulté 2026-12-26; tier 2: academic or news)

## Citer cette page

Mimirwiki. "SVT-AV2 (Scalable Video Technology for AV2)." Version 4a628db8, 2026-12-26. https://mimirwiki.com/fr/wiki/svt-av2
---

Canonical page: [https://mimirwiki.com/fr/wiki/svt-av2](https://mimirwiki.com/fr/wiki/svt-av2)
