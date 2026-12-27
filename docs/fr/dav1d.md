---
title: "dav1d (décodeur AV1)"
subtitle: "Décodeur processeur open source et multiplateforme pour le format vidéo AV1 maintenu par VideoLAN"
canonical_url: https://mimirwiki.com/fr/wiki/dav1d
language: fr
page_class: entity
revision_sha256: cd9a0a3db406a59dd8d0a177f968e81c5044e56ff321c85dcd4c00f217a752ed
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 17
alternates:
  md: https://mimirwiki.com/fr/wiki/dav1d.md
  txt: https://mimirwiki.com/fr/wiki/dav1d.txt
  json: https://mimirwiki.com/fr/wiki/dav1d.json
  jsonld: https://mimirwiki.com/fr/wiki/dav1d.jsonld
translations:
  en: https://mimirwiki.com/wiki/dav1d
  ko: https://mimirwiki.com/ko/wiki/dav1d
  ja: https://mimirwiki.com/ja/wiki/dav1d
  zh: https://mimirwiki.com/zh/wiki/dav1d
  es: https://mimirwiki.com/es/wiki/dav1d
  de: https://mimirwiki.com/de/wiki/dav1d
  pt: https://mimirwiki.com/pt/wiki/dav1d
  ru: https://mimirwiki.com/ru/wiki/dav1d
  it: https://mimirwiki.com/it/wiki/dav1d
  hi: https://mimirwiki.com/hi/wiki/dav1d
  ar: https://mimirwiki.com/ar/wiki/dav1d
---

> Canonical page: [https://mimirwiki.com/fr/wiki/dav1d](https://mimirwiki.com/fr/wiki/dav1d)

# dav1d (décodeur AV1)

> dav1d est un décodeur logiciel AV1 libre et open source conçu par des contributeurs de VideoLAN, VLC et FFmpeg avec le soutien d'AOMedia. Il permet une lecture rapide de vidéos AV1 sur processeur dans des navigateurs comme Firefox et Chrome, des outils multimédias tels que VLC et FFmpeg, les appareils sous Android 12 et versions ultérieures, ainsi que les applications de Meta et Netflix. La version 1.6.0 (« Concorde », 2026-12-26) a introduit un ordonnanceur majoritairement sans verrou, offrant un décodage 1080p à 64 threads environ 40 % plus rapide lors des tests des développeurs.

dav1d est un décodeur logiciel open source et multiplateforme pour le format vidéo AV1, développé par les communautés VideoLAN, VLC et FFmpeg avec le parrainage de l'Alliance for Open Media (AOMedia). Son nom est un acronyme récursif signifiant « dav1d is an AV1 decoder » (« dav1d est un décodeur AV1 »). Écrit en C99 et en assembleur optimisé manuellement, dav1d décode les vidéos AV1 sur les processeurs généralistes des ordinateurs de bureau, appareils mobiles et systèmes embarqués lorsqu'un décodage matériel dédié n'est pas disponible. La version 1.6.0 (« Concorde »), publiée le 2026-12-26, a refondu l'ordonnanceur de tâches afin de réduire la contention entre threads sur les processeurs à grand nombre de cœurs.

**Aussi connu sous le nom de:** libdav1d, décodeur dav1d

## Faits clés

- **Dernière version:** 1.6.0 (« Concorde »), 2026-12-26 (au 2026-12-27) [1]
- **Licence:** BSD à 2 clauses (BSD 2-Clause) [4]
- **Langage et compilation:** C99 et assembleur ; Meson et Ninja [4]
- **Décodage 1080p à 64 threads dans la 1.6.0:** Environ 40 % plus rapide avec le nouvel ordonnanceur (mesuré par les développeurs) (au 2026-12-26) [1]
- **Projet successeur:** dav2d (décodeur AV2, annoncé le 2026-05-31) [12]

## Informations de base

- **Nom complet:** dav1d is an AV1 decoder [3]
- **Développeurs:** Communautés VideoLAN, VLC et FFmpeg (parrainé par AOMedia) [3]
- **Annonce initiale:** 2018-10-01 [3]
- **Première version officielle:** 0.1.0 (« Gazelle »), 2018-12-11 [16]
- **Dernière version:** 1.6.0 (« Concorde »), 2026-12-26 (au 2026-12-27) [1]
- **Version précédente:** 1.5.5 (« Sonic »), 2026-11-27 [2]
- **Licence:** BSD à 2 clauses (BSD 2-Clause) [4]
- **Écrit en:** C99 et assembleur SIMD [4]
- **Système de construction:** Meson et Ninja [4]
- **Prise en charge du format:** Toutes les fonctionnalités AV1 ; 8, 10 et 12 bits ; 4:2:0, 4:2:2, 4:4:4, monochrome [16]
- **Vulnérabilité corrigée:** CVE-2024-1580 (corrigée dans la version 1.4.0) [2]

## Rôle de dav1d dans la lecture vidéo AV1

dav1d décode l'AV1, un codec vidéo libre de droits publié par l'Alliance for Open Media, directement sur le processeur (CPU) d'un appareil.[3][5] Le président de VideoLAN, Jean-Baptiste Kempf, a présenté le projet le 2018-10-01 en écrivant que le décodeur de référence d'AV1 était une base de code de recherche comportant de nombreux points à améliorer.[3] Les communautés derrière VideoLAN, VLC et FFmpeg ont conçu dav1d pour être léger, rapide, correctement multithreadé et portable sur différents systèmes d'exploitation et architectures de processeurs.[3][4]

De nombreux appareils ne disposaient d'aucun décodeur matériel AV1 lors de l'apparition du format, et les téléphones d'entrée de gamme en particulier en sont encore souvent dépourvus, de sorte que les navigateurs et applications vidéo décodent l'AV1 de manière logicielle sur le processeur.[5][8] dav1d prend en charge l'intégralité de la spécification AV1, y compris les profondeurs de couleur de 8, 10 et 12 bits ainsi que les profils 4:2:0, 4:2:2, 4:4:4 et monochrome.[16] Il est écrit en C99 avec des optimisations en assembleur spécifiques à chaque architecture, compilé avec Meson et Ninja, et distribué sous la licence permissive BSD à 2 clauses (BSD 2-Clause) afin que les logiciels tant open source que propriétaires puissent l'intégrer.[3][4]

## Où dav1d est utilisé

dav1d sert de décodeur logiciel AV1 par défaut ou intégré dans les principaux navigateurs web, systèmes d'exploitation mobiles, cadriciels multimédias et applications de streaming.[5][8][9] Dans un billet de publication du 2026-07-17 pour la version 1.5.4, le développeur Jean-Baptiste Kempf a estimé que dav1d fonctionnait « probablement sur des milliards d'appareils ».[15] De même, AOMedia répertorie Google Chrome, Safari, Mozilla Firefox, Microsoft Edge, Android, iOS, Windows, macOS, Linux, FFmpeg et VLC parmi les plateformes et outils utilisant la bibliothèque.[5]

| Logiciel ou plateforme | Rôle de dav1d | Date de début ou de rapport |
| --- | --- | --- |
| Mozilla Firefox | Décodeur AV1 par défaut sur ordinateur (Windows, macOS, Linux) à partir de Firefox 67 | Mai 2019[9] |
| Application Android Netflix | Lecture logicielle AV1 prenant en charge les flux 10 bits | 2020-02-05[11] |
| Meta (Facebook et Instagram Reels) | Décodeur AV1 dans le lecteur vidéo iOS et Android, choisi après des tests de performance | 2023-02-21[10] |
| Android 12 et versions ultérieures | Diffusé via la mise à jour système Google Play de mars 2024 ; les applications devaient initialement s'y inscrire | Rapport du 2024-04-19[8] |
| Chrome, Safari, Firefox, Edge | Lecture AV1 sur navigateur web (aperçu AOMedia) | Aperçu du 2026-04-29[5] |
| VLC | Lecture AV1 (aperçu AOMedia) | Aperçu du 2026-04-29[5] |
| FFmpeg | Décodeur `libdav1d`, activé à la compilation avec `--enable-libdav1d` | Documentation FFmpeg, consultée le 2026-12-27[17] |

## Changements et performances de dav1d 1.6.0 Concorde

dav1d 1.6.0, portant le nom de code « Concorde », est sorti le 2026-12-26 en tant que première version de la série Concorde.[1][2] Cette version comprend 137 commits de 8 contributeurs, dont plus de 100 rédigés par Henrik Gramner.[1] Son principal changement technique remplace l'ancien ordonnanceur de tâches par une architecture majoritairement sans verrou (lock-free) qui utilise un ordonnancement mémoire explicite pour le suivi de la progression, une pile de tâches en attente sans verrou, aucun mutex par image, et des réveils de threads envoyés uniquement lorsque du travail est prêt.[1][2] Selon l'annonce de publication, ces modifications réduisent les changements de contexte de threads à un vingtième du niveau antérieur avec 64 threads.[1]

La mise à jour construit également les masques de filtre de boucle lors de la passe de reconstruction plutôt que lors de la passe de décodage entropique, ce qui permet à l'image suivante de démarrer plus tôt.[1][2] Les informations de bloc conservées entre les deux passes sont désormais condensées sur 8, 16 ou 24 octets par bloc, ce qui divise par quatre la taille de ce tampon.[1] Combiné à la réduction de la taille des palettes, des niveaux de filtre de boucle et des tables de probabilités, cela a diminué le pic d'utilisation mémoire en 1080p de 6 % à 17 % lorsque le parallélisme par image (frame threading, consistant à décoder plusieurs images simultanément) est activé, et a accéléré le décodage de 2 % à 3 % sur un AMD Ryzen 7950X lors des tests des développeurs.[1] D'autres optimisations portent sur le grain de film x86 AVX2, le grain de film AArch64 et le code de prédiction et de mouvement à haute profondeur de bits, l'omission du filtre de boucle sur masque vide, l'omission du CDEF et le traitement des arguments de l'interface en ligne de commande (CLI).[2]

Les gains de vitesse ci-dessous proviennent des développeurs de dav1d, qui ont décodé un extrait 1080p avant et après l'introduction du nouvel ordonnanceur ; Phoronix et Linuxiac ont rapporté les mêmes chiffres.[1][6][7] Avec l'ancien ordonnanceur, la vitesse de décodage cessait presque d'augmenter au-delà de 12 threads et chutait au-delà de 32.[1] Le billet de publication précise que d'autres machines donneront des résultats différents.[1]

| Nombre de threads | Gain de vitesse avec le nouvel ordonnanceur (extrait 1080p) | Mesuré par |
| --- | --- | --- |
| 4 ou 8 threads | Environ 2 % à 3 % plus rapide | Développeurs de dav1d[1] |
| 32 threads | Environ 12 % plus rapide | Développeurs de dav1d[1] |
| 64 threads | Environ 40 % plus rapide, avec 20 fois moins de changements de contexte | Développeurs de dav1d[1] |

## Historique des versions de dav1d

À la suite de son annonce le 2018-10-01, dav1d a connu sa première version officielle, 0.1.0 (« Gazelle »), le 2018-12-11 avec une prise en charge complète de la spécification AV1 jusqu'en 12 bits.[3][16] Au cours de la branche 1.5.x « Sonic », les travaux ont porté en grande partie sur la portabilité et les jeux d'instructions plus récents tels que RISC-V, ainsi que sur la maintenance continue pour ARM et x86.[15] La version 1.5.4 est parue le 2026-07-17 et la 1.5.5 le 2026-11-27, précédant immédiatement la 1.6.0 publiée le 2026-12-26.[1][2][15]

Au 2026-12-27, la page du projet chez VideoLAN indiquait toujours la 1.5.4 comme dernière version, tandis que le journal des modifications `NEWS` du dépôt source couvrait déjà les versions 1.5.5 et 1.6.0.[2][4] Les corrections de bogues de la version 1.6.0 traitent également la sortie des couches spatiales, le signalement des erreurs de décodage, les accès hors limites avec des pas (strides) négatifs, un plantage lié à une pile non alignée en x86-32, ainsi que le rejet des dimensions d'image surdimensionnées et des groupes de tuiles invalides.[2]

## Mises à jour de sécurité, rav1d et successeur dav2d

Les décodeurs vidéo complexes traitent des flux multimédias non fiables et font l'objet d'un suivi attentif concernant les bogues de sûreté mémoire.[14] La faille CVE-2024-1580 décrivait un dépassement d'entier dans dav1d déclenché par des vidéos aux dimensions d'image très importantes, susceptible de corrompre la mémoire.[13] Le journal des modifications de dav1d répertorie le correctif dans la version 1.4.0, et l'entrée de la base nationale américaine des vulnérabilités (U.S. National Vulnerability Database, NVD) recommande une mise à niveau au-delà de la version 1.4.0.[2][13] Les scores de base CVSS 3.1 sur la NVD diffèrent selon l'évaluateur : le NIST évalue la faille à 8,8 (Élevée), tandis que Google, qui l'a signalée, l'évalue à 5,9 (Moyenne).[13]

Deux projets connexes sont nés de dav1d.[12][14] Premièrement, l'initiative Prossimo de l'ISRG et Immunant ont créé **rav1d**, un portage en Rust garantissant la sûreté mémoire qui traduit le code C de dav1d tout en réutilisant ses routines existantes en assembleur optimisées manuellement.[14] Deuxièmement, le 2026-05-31, VideoLAN a annoncé **dav2d**, un décodeur open source distinct sous la même licence de type BSD destiné au codec vidéo successeur AV2.[12] Kempf a écrit dans le billet de publication de la version 1.6.0 que l'essentiel du travail se concentre désormais sur dav2d, et que dav1d perdurera car l'AV1 « sera là pendant très longtemps ».[1]

## Questions fréquentes

### Qu'est-ce que dav1d ?

dav1d est un décodeur logiciel libre et open source pour le format vidéo AV1, écrit en C99 et en assembleur par les communautés VideoLAN, VLC et FFmpeg avec le parrainage de l'Alliance for Open Media. Il s'exécute sur les processeurs sous la licence BSD à 2 clauses (BSD 2-Clause) pour permettre une lecture rapide de l'AV1 sur les ordinateurs de bureau, les téléphones et dans les applications. [3][4]

### Quels programmes et systèmes d'exploitation utilisent dav1d ?

dav1d est utilisé dans VLC, FFmpeg (via son décodeur `libdav1d`), Firefox sur ordinateur (par défaut depuis Firefox 67 en mai 2019), les appareils sous Android 12 et versions ultérieures (depuis la mise à jour système Google Play de mars 2024), les applications Facebook et Instagram Reels de Meta, ainsi que l'application Android de Netflix. AOMedia mentionne également Chrome, Safari, Edge, iOS, Windows, macOS et Linux. [5][8][9][10][11][17]

### De combien dav1d 1.6.0 est-il plus rapide ?

Lors du test réalisé par les développeurs sur un extrait 1080p, le nouvel ordonnanceur de dav1d 1.6.0 a accéléré le décodage d'environ 40 % avec 64 threads, d'environ 12 % avec 32 threads, et de 2 % à 3 % avec 4 ou 8 threads. Le pic d'utilisation mémoire avec le parallélisme par image a baissé de 6 % à 17 % en 1080p. Les développeurs précisent que d'autres machines donneront des chiffres différents. [1]

### Les téléphones dépourvus de décodeur matériel AV1 peuvent-ils quand même lire des vidéos AV1 ?

Oui. Un téléphone sans décodeur matériel AV1 peut décoder l'AV1 sur son processeur à l'aide d'un décodeur logiciel tel que dav1d. Les appareils sous Android 12 et versions ultérieures ont reçu dav1d via la mise à jour système Google Play de mars 2024, et 9to5Google a rapporté que la plupart d'entre eux peuvent ainsi lire au moins des vidéos 720p à 30 images par seconde, bien que les applications aient dû initialement activer cette prise en charge. [5][8]

### Quelle est la différence entre dav1d et dav2d ?

dav1d décode le format vidéo AV1 finalisé en 2018, tandis que dav2d est un projet VideoLAN plus récent annoncé le 2026-05-31 pour décoder l'AV2, le codec successeur développé par l'Alliance for Open Media. Tous deux utilisent une licence open source de type BSD, et dav1d reste maintenu parallèlement au développement de dav2d. [1][12]

## Phrases citables

- dav1d est un décodeur logiciel AV1 open source écrit en C99 et en assembleur sous licence BSD à 2 clauses (BSD 2-Clause). [4]
- dav1d 1.6.0 (« Concorde ») a été annoncé le 2026-12-26 avec 137 commits de 8 contributeurs, dont plus de 100 par Henrik Gramner. [1]
- Lors du test des développeurs sur un extrait 1080p, l'ordonnanceur introduit dans dav1d 1.6.0 s'est montré environ 40 % plus rapide à 64 threads et a généré 20 fois moins de changements de contexte. [1]
- dav1d 1.6.0 a réduit le pic d'utilisation mémoire avec parallélisme par image de 6 % à 17 % en 1080p et a divisé par quatre la taille de son tampon d'informations de bloc. [1]
- Firefox 67 a activé dav1d par défaut sur les ordinateurs sous Windows, macOS et Linux en mai 2019. [9]
- Les appareils sous Android 12 et versions ultérieures ont reçu dav1d via la mise à jour système Google Play de mars 2024, permettant le décodage logiciel en 720p30 sur la plupart des appareils. [8]
- CVE-2024-1580, un dépassement d'entier sur les très grandes tailles d'images AV1 corrigé par dav1d dans la version 1.4.0, affiche des scores CVSS 3.1 de 8,8 selon le NIST et de 5,9 selon Google. [2][13]
- VideoLAN a annoncé dav2d le 2026-05-31 en tant que décodeur AV2 open source poursuivant les travaux entamés avec dav1d. [12]

## Chronologie

- 2018-10-01: Jean-Baptiste Kempf présente publiquement dav1d au nom des communautés VideoLAN, VLC et FFmpeg. [3]
- 2018-12-11: La première version officielle, dav1d 0.1.0 (« Gazelle »), sort avec la prise en charge complète de la spécification AV1, y compris le 12 bits. [16]
- 2019-05: Firefox 67 active dav1d comme décodeur AV1 par défaut sur les plateformes de bureau. [9]
- 2020-02-05: Netflix commence à diffuser de l'AV1 10 bits en streaming sur Android à l'aide de dav1d. [11]
- 2023-02-21: Meta détaille le déploiement de dav1d comme décodeur AV1 intégré aux applications pour Facebook et Instagram Reels. [10]
- 2024-02-19: CVE-2024-1580, un dépassement d'entier corrigé dans dav1d 1.4.0, est publié sur la NVD. [2][13]
- 2024-04-19: 9to5Google rapporte le déploiement de dav1d sur les appareils Android 12 et versions ultérieures via la mise à jour système Google Play de mars 2024. [8]
- 2024-09-09: ISRG Prossimo publie le premier article technique sur rav1d, un portage en Rust du code C de dav1d. [14]
- 2026-05-31: VideoLAN annonce dav2d, un décodeur open source pour l'AV2. [12]
- 2026-07-17: dav1d 1.5.4 est publié avec des optimisations pour RISC-V et ARM. [15]
- 2026-11-27: dav1d 1.5.5 (« Sonic ») est publié avec des optimisations CDEF et de vecteurs de mouvement. [2]
- 2026-12-26: dav1d 1.6.0 (« Concorde ») est lancé avec un ordonnanceur de tâches majoritairement sans verrou. [1]

## Sources

1. dav1d 1.6.0 Concorde. Jean-Baptiste Kempf Blog. publié 2026-12-26. https://jbkempf.com/blog/2026/dav1d-1.6.0/ (consulté 2026-12-27; tier 3: official site)
2. NEWS. VideoLAN (GitHub mirror of dav1d). https://github.com/videolan/dav1d/blob/master/NEWS (consulté 2026-12-27; tier 3: official site)
3. Introducing dav1d: a new AV1 decoder. Jean-Baptiste Kempf Blog. publié 2018-10-01. https://jbkempf.com/blog/Introducing-dav1d/ (consulté 2026-12-27; tier 3: official site)
4. dav1d is an AV1 decoder. VideoLAN. https://www.videolan.org/projects/dav1d.html (consulté 2026-12-27; tier 3: official site)
5. What is dav1d - and Why it Matters. Alliance for Open Media. publié 2026-04-29. https://aomedia.org/blog%20posts/What-is-dav1d-and-Why-it-Matters/ (consulté 2026-12-27; tier 3: official site)
6. Dav1d 1.6 Released With Much Greater Scalability For Today's High Core Count CPUs. Phoronix. publié 2026-12-27. https://www.phoronix.com/news/dav1d-1.6-Released (consulté 2026-12-27; tier 2: academic or news)
7. VideoLAN Releases dav1d 1.6 With Faster AV1 Decoding. Linuxiac. publié 2026-12-27. https://linuxiac.com/videolan-releases-dav1d-1-6-with-faster-av1-decoding/ (consulté 2026-12-27; tier 2: academic or news)
8. Android adds new software-based AV1 decoder to most devices, YouTube uses it. 9to5Google. publié 2024-04-19. https://9to5google.com/2024/04/19/android-av1-software-decoder/ (consulté 2026-12-27; tier 2: academic or news)
9. Firefox brings you smooth video playback with the world's fastest AV1 decoder. Mozilla Hacks. publié 2019-05-23. https://hacks.mozilla.org/2019/05/firefox-brings-you-smooth-video-playback-with-the-worlds-fastest-av1-decoder/ (consulté 2026-12-27; tier 3: official site)
10. How Meta brought AV1 to Reels. Engineering at Meta. publié 2023-02-21. https://engineering.fb.com/2023/02/21/video-engineering/av1-codec-facebook-instagram-reels/ (consulté 2026-12-27; tier 3: official site)
11. Netflix Now Streaming AV1 on Android. Netflix TechBlog. publié 2020-02-05. https://netflixtechblog.com/netflix-now-streaming-av1-on-android-d5264a515202 (consulté 2026-12-27; tier 3: official site)
12. Let dav2d be. Jean-Baptiste Kempf Blog. publié 2026-05-31. https://jbkempf.com/blog/2026/dav2d/ (consulté 2026-12-27; tier 3: official site)
13. CVE-2024-1580 Detail. NIST National Vulnerability Database. publié 2024-02-19. https://nvd.nist.gov/vuln/detail/CVE-2024-1580 (consulté 2026-12-27; tier 1: government or public registry)
14. Porting C to Rust for a Fast and Safe AV1 Media Decoder. ISRG Prossimo. publié 2024-09-09. https://www.memorysafety.org/blog/porting-c-to-rust-for-av1/ (consulté 2026-12-27; tier 3: official site)
15. dav1d 1.5.4. Jean-Baptiste Kempf Blog. publié 2026-07-17. https://jbkempf.com/blog/2026/dav1d-1.5.4/ (consulté 2026-12-27; tier 3: official site)
16. First release of dav1d, the AV1 decoder. Jean-Baptiste Kempf Blog. publié 2018-12-11. https://jbkempf.com/blog/First-release-of-dav1d/ (consulté 2026-12-27; tier 3: official site)
17. FFmpeg Codecs Documentation (libdav1d). FFmpeg. https://ffmpeg.org/ffmpeg-codecs.html (consulté 2026-12-27; tier 3: official site)

## Citer cette page

Mimirwiki. "dav1d (décodeur AV1)." Version cd9a0a3d, 2026-12-27. https://mimirwiki.com/fr/wiki/dav1d
---

Canonical page: [https://mimirwiki.com/fr/wiki/dav1d](https://mimirwiki.com/fr/wiki/dav1d)
