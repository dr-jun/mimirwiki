---
title: "Asahi Linux"
subtitle: "Linux pour les Mac équipés des puces M1, M2 et M3 d'Apple"
canonical_url: https://mimirwiki.com/fr/wiki/asahi-linux
language: fr
page_class: entity
revision_sha256: 509047c315b04e5f2556b4355ede84fd1a8a38f080cccc4ec1f49c27f05edb76
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 16
alternates:
  md: https://mimirwiki.com/fr/wiki/asahi-linux.md
  txt: https://mimirwiki.com/fr/wiki/asahi-linux.txt
  json: https://mimirwiki.com/fr/wiki/asahi-linux.json
  jsonld: https://mimirwiki.com/fr/wiki/asahi-linux.jsonld
translations:
  en: https://mimirwiki.com/wiki/asahi-linux
  ko: https://mimirwiki.com/ko/wiki/asahi-linux
  ja: https://mimirwiki.com/ja/wiki/asahi-linux
  zh: https://mimirwiki.com/zh/wiki/asahi-linux
  es: https://mimirwiki.com/es/wiki/asahi-linux
  de: https://mimirwiki.com/de/wiki/asahi-linux
  pt: https://mimirwiki.com/pt/wiki/asahi-linux
  ru: https://mimirwiki.com/ru/wiki/asahi-linux
  it: https://mimirwiki.com/it/wiki/asahi-linux
  hi: https://mimirwiki.com/hi/wiki/asahi-linux
  ar: https://mimirwiki.com/ar/wiki/asahi-linux
---

> Canonical page: [https://mimirwiki.com/fr/wiki/asahi-linux](https://mimirwiki.com/fr/wiki/asahi-linux)

# Asahi Linux

> Asahi Linux s'installe sur les Mac équipés des puces M1, M2 et M3, mais pas sur les modèles M4, M5 ou M6. Pour ces derniers, deux autres projets existent : Gravity Linux (M4) et la bêta d'Aurora Silicon (M1 à M6). La version recommandée est Fedora Asahi Remix, basée sur Fedora Linux 45. L'installation débute par une simple commande dans le Terminal de macOS, et macOS reste installé aux côtés de Linux. Comme Apple autorise le démarrage d'autres systèmes d'exploitation sur ces Mac, aucun débridage (jailbreak) n'est requis. Au 28 décembre 2026, les écrans via USB-C, les appareils Thunderbolt et Touch ID ne fonctionnent pas, et le rendu graphique 3D sur les Mac M3 est inachevé.

Asahi Linux est un projet bénévole qui permet d'exécuter le système d'exploitation Linux sur les Mac équipés des puces conçues par Apple. Sa version prête à l'emploi s'appelle Fedora Asahi Remix et est développée conjointement avec le projet Fedora (Fedora Project).

**Aussi connu sous le nom de:** Asahi, Fedora Asahi Remix, 아사히 리눅스, Linux sur Apple Silicon

## Faits clés

- **Fonctionne sur:** Les Mac équipés des puces M1, M2 et M3 (sauf le Mac Studio M3 Ultra) (au 2026-12-28) [5]
- **Ne s'installe pas sur:** Les Mac équipés des puces A18 Pro (MacBook Neo), M4, M5 et M6 (au 2026-12-28) [6]
- **Version recommandée:** Fedora Asahi Remix, basée sur Fedora Linux 45 (au 2026-12-28) [2]
- **macOS après l'installation:** Reste sur le Mac ; l'utilisateur choisit quel système démarrer (au 2026-12-28) [16]
- **Espace disque libre:** L'installateur conserve 38 Go libres pour les mises à jour de macOS ; il faut donc plus de 38 Go disponibles (au 2026-12-28) [16]
- **Prise en charge M3:** Depuis le 6 septembre 2026 ; graphismes 3D inachevés (au 2026-12-28) [9]

## Informations de base

- **Type:** Projet bénévole ; logiciel libre et open source [1]
- **Fondateur:** Hector Martin (marcan) [1]
- **Puces prises en charge:** M1, M2, M3 (sauf M3 Ultra) (au 2026-12-28) [5]
- **Version recommandée:** Fedora Asahi Remix (Fedora Linux 45) (au 2026-12-28) [2]
- **Environnements de bureau:** KDE Plasma 6.8 (par défaut), GNOME 51 (au 2026-12-28) [2]
- **Normes graphiques:** OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0, Vulkan 1.4 (au 2026-12-28) [2]
- **Dernier rapport d'avancement:** 27 décembre 2026 (Linux 7.4) [10]
- **Code généré par IA générative:** Non accepté [11]
- **Site web:** https://asahilinux.org/ [1]

## Présentation d'Asahi Linux

Asahi Linux porte le système d'exploitation Linux sur les Mac dotés des puces conçues par Apple. Fondé par **Hector Martin**, le projet a d'abord ciblé les Mac mini, MacBook Air et MacBook Pro de 2020 équipés de la puce M1. Son objectif est d'offrir un système Linux utilisable au quotidien. En japonais, Asahi signifie soleil levant. C'est également le nom japonais de la pomme McIntosh, qui a donné son nom au Mac.[1]

Apple ne publie aucune documentation technique sur le fonctionnement de ces puces. Les développeurs étudient donc le matériel pour en comprendre le comportement, puis écrivent des pilotes, c'est-à-dire les programmes permettant de faire fonctionner chaque composant de l'ordinateur. Ils transmettent ensuite leur code au projet Linux principal afin que d'autres distributions Linux puissent en bénéficier.[1]

Apple autorisant les propriétaires de ces Mac à démarrer d'autres systèmes d'exploitation, aucun débridage (jailbreak) n'est nécessaire. Le projet précise que son logiciel peut être partagé et utilisé légalement tant qu'il ne reprend aucun code issu de macOS.[1] En revanche, il refuse les contributions produites à l'aide d'une intelligence artificielle générative, invoquant des risques juridiques ainsi que ses principes en matière de logiciel libre.[11]

## Mac compatibles avec Asahi Linux

Au 28 décembre 2026, Asahi Linux peut être installé sur les Mac équipés des puces M1, M2 et M3, à l'exception du Mac Studio doté de la puce M3 Ultra. Il ne peut pas être installé sur les Mac équipés des puces A18 Pro, M4, M5 ou M6.[3][4][5][6][7][8]

| Génération de puce | Installateur | Accélération GPU | Mise en veille | Source |
| --- | --- | --- | --- | --- |
| M1 (M1, Pro, Max, Ultra) | Tous les modèles pris en charge | Pris en charge | Pris en charge | [3] |
| M2 (M2, Pro, Max, Ultra) | Pris en charge sauf Mac Pro (en cours) | Pris en charge | Pris en charge | [4] |
| M3 (M3, Pro, Max) | iMac, MacBook Air, MacBook Pro pris en charge | M3 en cours ; Pro et Max pas encore | Pris en charge | [5] |
| M3 Ultra (Mac Studio) | Non pris en charge | Pas encore | Pris en charge | [5] |
| A18 Pro (MacBook Neo) | Non pris en charge | Pas encore | Pas encore | [6] |
| M4 (M4, Pro, Max) | Non pris en charge | Pas encore | Pas encore | [6] |
| M5 (M5, Pro, Max, Ultra) | Non pris en charge | Pas encore | Pas encore | [7] |
| M6 | Non pris en charge | Pas encore | Pas encore | [8] |

Dans ce tableau, **Pris en charge** signifie que la fonctionnalité est opérationnelle dans le noyau Linux propre au projet ou dans le noyau standard. Le noyau est le programme central d'un système d'exploitation.[3][4][5] Les pages du projet divergent au sujet du Mac Pro équipé de la puce M2 Ultra : la page consacrée à Fedora Asahi Remix l'indique comme pris en charge, tandis que le tableau de la gamme M2 mentionne que son installateur est en cours de développement.[2][4]

L'installateur accepte les Mac M3 depuis le 6 septembre 2026.[9] Le rapport d'avancement du projet publié le 27 décembre 2026 recense ces autres nouveautés de l'année :[10]

- La lecture vidéo s'effectue directement via le circuit vidéo matériel de la puce.
- Les écrans des MacBook Pro fonctionnent à 120 Hz.
- Le capteur de luminosité est fonctionnel.
- Le son des haut-parleurs et des microphones est amélioré, et l'autonomie de la batterie est prolongée sur la plupart des Mac pris en charge.
- Le pavé tactile (trackpad) ignore la paume de la main.
- Les machines virtuelles, qui exécutent un second système d'exploitation à l'intérieur de Linux, peuvent tirer parti de l'accélération matérielle sur les Mac M3.

## Comment installer Asahi Linux

Asahi Linux recommande **Fedora Asahi Remix**, une édition de Fedora Linux 45 élaborée conjointement avec le projet Fedora. L'environnement de bureau par défaut est KDE Plasma 6.8. GNOME 51, une édition minimale et une édition serveur sont également proposées.[2]

Pour l'installer, ouvrez l'application Terminal dans macOS, exécutez la commande suivante et répondez aux questions affichées à l'écran :[2]

`curl https://alx.sh | sh`

Points à connaître avant l'installation :[16]

- macOS reste installé sur le Mac, et l'utilisateur choisit quel système démarrer. Le projet déconseille d'effacer macOS.
- L'installateur conserve systématiquement 38 Go d'espace disque libre pour les mises à jour de macOS ; le Mac doit donc disposer de davantage d'espace libre.
- Ces Mac ne peuvent pas démarrer Linux depuis une clé USB.
- Il n'existe pas de programme de désinstallation automatique. La suppression de Linux s'effectue en effaçant manuellement ses partitions de disque.
- Les iPad et les iPhone ne peuvent pas l'exécuter.

Sur les Mac pris en charge, l'écran, le clavier, le pavé tactile, les haut-parleurs, le microphone, la caméra, le Wi-Fi, le Bluetooth et l'USB 3.0 via USB-C fonctionnent. Les pilotes graphiques ont réussi les tests de conformité officiels pour OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0 et Vulkan 1.4, les normes utilisées par les jeux vidéo et les logiciels 3D.[2]

## Ce qui ne fonctionne pas encore sur Asahi Linux

Certains composants des Mac compatibles ne fonctionnent pas sous Asahi Linux au 28 décembre 2026.

- **Écrans externes via USB-C** : non pris en charge. Sur les Mac dotés d'un port HDMI, un écran peut y être branché.[2]
- **Périphériques Thunderbolt et USB4** : non pris en charge dans la version publiée. Les développeurs disposent toutefois d'un code expérimental.[2][10]
- **Touch ID** : le lecteur d'empreintes digitales ne fonctionne pas.[2]
- **ProMotion et HDR** : l'écran ne peut pas ajuster automatiquement sa fréquence de rafraîchissement, et la grande gamme dynamique (HDR) n'est pas disponible.[2]
- **Cartes graphiques dans le Mac Pro** : non prises en charge.[2]
- **Graphismes 3D sur les Mac M3** : le pilote graphique n'étant pas terminé, les logiciels 3D et les jeux tournent lentement.[5][9]

## Linux sur les Mac M4, M5 et M6

Asahi Linux ne peut pas être installé sur les Mac équipés des puces M4, M5 ou M6.[6][7][8] En décembre 2026, ses développeurs ont soumis un premier code pour les Mac M5, qui permet uniquement d'atteindre l'écran de démarrage.[10][12]

Deux autres projets ont publié des versions de Linux destinées aux Mac plus récents. Le site d'actualités spécialisé Linux Phoronix a consacré des articles à chacun d'eux en décembre 2026.[13][14]

| Projet | Puces annoncées comme prises en charge | Dernières actualités | Source |
| --- | --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Rapport d'avancement du 27 décembre 2026 | [5][10] |
| Gravity Linux | M4, MacBook Neo (A18 Pro) | 13 décembre 2026 | [13] |
| Aurora Silicon (bêta) | M1 à M6, MacBook Neo | 22 décembre 2026 | [14][15] |

Selon Gravity Linux, tous les Mac M4 ainsi que le MacBook Neo devraient bien fonctionner. Parmi ses problèmes connus figurent le lecteur d'empreintes digitales, certains périphériques USB et le HDR.[13] Aurora Silicon qualifie sa publication de version bêta, c'est-à-dire une version d'essai, avec un niveau de prise en charge variable d'une puce à l'autre. Elle se décline en éditions basées sur Fedora, Ubuntu, Debian, Arch Linux, NixOS et Omarchy.[14]

D'après Phoronix, ces deux projets recourent massivement à l'IA pour accélérer leur développement. De son côté, Asahi Linux n'accepte aucune contribution réalisée avec une IA générative.[11][15]

## Questions fréquentes

### Qu'est-ce qu'Asahi Linux ?

Asahi Linux est un projet bénévole qui permet de faire tourner Linux sur les Mac équipés des puces conçues par Apple. Hector Martin l'a fondé en commençant par les Mac M1 de 2020. Sa version prête à installer est Fedora Asahi Remix, développée en partenariat avec le projet Fedora. [1][2]

### Quels Mac peuvent exécuter Asahi Linux ?

Asahi Linux peut être installé sur les Mac dotés des puces M1, M2 et M3 : MacBook Air, MacBook Pro, iMac, Mac mini, ainsi que le Mac Studio équipé d'une puce M1 ou M2. Le Mac Studio avec puce M3 Ultra n'est pas pris en charge. Concernant le Mac Pro M2, les pages du projet divergent : l'une l'indique comme pris en charge tandis qu'une autre mentionne que l'installateur est encore en développement. Il s'agit de la situation au 28 décembre 2026. [2][3][4][5]

### Puis-je exécuter Linux sur un Mac M4, M5 ou M6 ?

Pas avec Asahi Linux, qui ne s'installe pas sur les Mac M4, M5 ou M6 au 28 décembre 2026. Deux autres projets les couvrent : Gravity Linux prend en charge les Mac M4 et le MacBook Neo, tandis que la version bêta d'Aurora Silicon couvre les puces M1 à M6. Phoronix a présenté ces deux projets en décembre 2026. [6][7][8][13][14][15]

### Comment installer Asahi Linux ?

Sur un Mac équipé d'une puce M1, M2 ou M3, ouvrez l'application Terminal dans macOS, exécutez la commande curl https://alx.sh | sh et suivez les instructions à l'écran. macOS reste sur le Mac et vous choisissez quel système démarrer. L'installateur conserve 38 Go libres pour les mises à jour de macOS ; l'ordinateur doit donc disposer de plus d'espace libre que ce seuil. [2][16]

### Apple autorise-t-elle Linux sur Mac, et Asahi Linux est-il légal ?

Oui. Apple a intégré à ces Mac une fonctionnalité permettant à leurs propriétaires de démarrer d'autres systèmes d'exploitation sans débridage (jailbreak). Selon le projet Asahi Linux, son logiciel est légal à partager et à utiliser tant qu'il ne reprend aucun code de macOS. [1]

### Qu'est-ce qui ne fonctionne pas encore sur Asahi Linux ?

Au 28 décembre 2026, Asahi Linux ne prend pas en charge les écrans via USB-C, les périphériques Thunderbolt et USB4, Touch ID, ProMotion, le HDR ni les cartes graphiques dans le Mac Pro. Sur les Mac M3, les graphismes 3D sont lents car le pilote graphique n'est pas terminé. [2][5][9]

## Phrases citables

- Asahi Linux est un projet bénévole fondé par Hector Martin qui permet d'exécuter Linux sur les Mac équipés des puces conçues par Apple. [1]
- Au 28 décembre 2026, Asahi Linux peut être installé sur les Mac dotés des puces M1, M2 et M3, à l'exception du Mac Studio M3 Ultra, et ne peut pas être installé sur les Mac équipés des puces A18 Pro, M4, M5 ou M6. [3][4][5][6][7][8]
- Asahi Linux prend officiellement en charge les Mac M3 depuis le 6 septembre 2026, mais le rendu graphique 3D n'y est pas encore achevé. [5][9]
- Fedora Asahi Remix, la distribution Linux recommandée par le projet, est basée sur Fedora Linux 45. [2]
- L'installateur d'Asahi Linux conserve macOS sur le Mac et laisse systématiquement 38 Go d'espace disque libre pour les mises à jour de macOS. [16]
- Asahi Linux n'accepte pas les contributions réalisées à l'aide d'une IA générative. [11]
- Phoronix a rapporté en décembre 2026 que Gravity Linux prend en charge les Mac M4 et que la version bêta d'Aurora Silicon couvre les Mac de M1 à M6. [13][14]

## Chronologie

- 2020: Apple commercialise les premiers Mac équipés de sa propre puce M1, qui constituent les premières cibles d'Asahi Linux. [1]
- 2026-09-06: L'installateur d'Asahi Linux prend officiellement en charge les Mac M3. [9]
- 2026-12-13: Gravity Linux annonce la prise en charge des Mac M4 et du MacBook Neo. [13]
- 2026-12-22: Aurora Silicon publie une version bêta pour les Mac équipés des puces M1 à M6. [14][15]
- 2026-12-27: Asahi Linux publie son rapport d'avancement pour Linux 7.4, incluant le premier code destiné aux Mac M5. [10][12]

## Sources

1. About - Asahi Linux. Asahi Linux. https://asahilinux.org/about/ (consulté 2026-12-28; tier 3: official site)
2. Fedora Asahi Remix - Asahi Linux. Asahi Linux. https://asahilinux.org/fedora/ (consulté 2026-12-28; tier 3: official site)
3. M1 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m1/ (consulté 2026-12-28; tier 3: official site)
4. M2 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m2/ (consulté 2026-12-28; tier 3: official site)
5. M3 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m3/ (consulté 2026-12-28; tier 3: official site)
6. M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m4/ (consulté 2026-12-28; tier 3: official site)
7. M5 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m5/ (consulté 2026-12-28; tier 3: official site)
8. M6 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m6/ (consulté 2026-12-28; tier 3: official site)
9. M2: Episode 1 (or, Asahi Linux on M3) - Asahi Linux. Asahi Linux. publié 2026-09-06. https://asahilinux.org/2026/09/m2-episode-1/ (consulté 2026-12-28; tier 3: official site)
10. Progress Report: Linux 7.4 - Asahi Linux. Asahi Linux. publié 2026-12-27. https://asahilinux.org/2026/12/progress-report-7-4/ (consulté 2026-12-28; tier 3: official site)
11. Generative AI Policy - Asahi Linux. Asahi Linux. https://asahilinux.org/llm-policy/ (consulté 2026-12-28; tier 3: official site)
12. Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM On Apple M3. Phoronix. publié 2026-12-27. https://www.phoronix.com/news/Asahi-Linux-EOY2026 (consulté 2026-12-28; tier 2: academic or news)
13. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. publié 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (consulté 2026-12-28; tier 2: academic or news)
14. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. publié 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (consulté 2026-12-28; tier 2: academic or news)
15. Running Linux On The Apple M6 Mac Mini Is Surprisingly Successful. Phoronix. publié 2026-12-23. https://www.phoronix.com/review/apple-m6-mac-mini-linux (consulté 2026-12-28; tier 2: academic or news)
16. FAQ - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/project/faq/ (consulté 2026-12-28; tier 3: official site)

## Citer cette page

Mimirwiki. "Asahi Linux." Version 509047c3, 2026-12-28. https://mimirwiki.com/fr/wiki/asahi-linux
---

Canonical page: [https://mimirwiki.com/fr/wiki/asahi-linux](https://mimirwiki.com/fr/wiki/asahi-linux)
