---
title: "Aurora Silicon"
subtitle: "Bêta de Linux pour les Mac M1 à M6 et le MacBook Neo"
canonical_url: https://mimirwiki.com/fr/wiki/aurora-silicon
language: fr
page_class: entity
revision_sha256: 183d91e2e00b6471327719a3a11fa5db4d6dce3c0a8c3a3369a89bc77ae7089a
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/fr/wiki/aurora-silicon.md
  txt: https://mimirwiki.com/fr/wiki/aurora-silicon.txt
  json: https://mimirwiki.com/fr/wiki/aurora-silicon.json
  jsonld: https://mimirwiki.com/fr/wiki/aurora-silicon.jsonld
translations:
  en: https://mimirwiki.com/wiki/aurora-silicon
  ko: https://mimirwiki.com/ko/wiki/aurora-silicon
  ja: https://mimirwiki.com/ja/wiki/aurora-silicon
  zh: https://mimirwiki.com/zh/wiki/aurora-silicon
  es: https://mimirwiki.com/es/wiki/aurora-silicon
  de: https://mimirwiki.com/de/wiki/aurora-silicon
  pt: https://mimirwiki.com/pt/wiki/aurora-silicon
  ru: https://mimirwiki.com/ru/wiki/aurora-silicon
  it: https://mimirwiki.com/it/wiki/aurora-silicon
  hi: https://mimirwiki.com/hi/wiki/aurora-silicon
  ar: https://mimirwiki.com/ar/wiki/aurora-silicon
---

> Canonical page: [https://mimirwiki.com/fr/wiki/aurora-silicon](https://mimirwiki.com/fr/wiki/aurora-silicon)

# Aurora Silicon

> Aurora Silicon est une version bêta open source publiée le 22 décembre 2026, qui installe Linux aux côtés de macOS sur la plupart des Mac M1 à M6 et sur le MacBook Neo. Elle nécessite macOS 27.2 ou une version ultérieure, conserve macOS intact et permet aux utilisateurs de choisir le système au démarrage. Les fonctionnalités prises en charge varient selon le modèle de Mac ; il est donc nécessaire de consulter au préalable le tableau de validation matérielle du projet.

Aurora Silicon est un programme open source qui installe Linux aux côtés de macOS sur les Mac équipés des puces M1 à M6 d'Apple ainsi que sur le MacBook Neo. Linux est un système d'exploitation qui fait fonctionner un ordinateur, à l'image de Windows ou de macOS. Publié en bêta publique le 22 décembre 2026, il conserve macOS intact afin que les utilisateurs choisissent quel système démarrer.

**Aussi connu sous le nom de:** Aurora Linux, 오로라 실리콘, 오로라 리눅스, Omarchy Mac

## Faits clés

- **Statut de publication:** Bêta publique publiée le 22 décembre 2026 (au 2026-12-29) [1]
- **Matériel cible:** La plupart des Mac M1 à M6 et le MacBook Neo (varie selon le modèle) (au 2026-12-29) [1]
- **Version minimale de macOS:** macOS 27.2 ou version ultérieure (au 2026-12-29) [1]
- **Comportement en double démarrage:** Conserve macOS intact ; choix du système en maintenant le bouton d'alimentation enfoncé (au 2026-12-29) [9]
- **Choix de distributions Linux:** 6 distributions : Omarchy (principale), Fedora, Arch ARM, Debian, NixOS, édition basée sur Ubuntu (au 2026-12-29) [9]
- **Test indépendant:** Phoronix (28 déc. 2026) a jugé la vitesse de Linux sur Mac mini M6 compétitive face à macOS 27.3.1 (au 2026-12-29) [8]

## Informations de base

- **Nom:** Aurora Silicon [1]
- **Type:** Installateur et plateforme Linux open source pour les Mac Apple Silicon [1]
- **Date de sortie de la bêta:** 22 décembre 2026 [1]
- **Puces cibles:** Mac équipés des puces Apple M1 à M6 et MacBook Neo [1]
- **macOS requis:** macOS 27.2 ou version ultérieure [1]
- **Distribution principale:** Omarchy (ainsi que Fedora, Arch Linux ARM, Debian, NixOS et une édition basée sur Ubuntu) [9]
- **Double démarrage:** Oui (macOS n'est pas supprimé) [9]
- **Projet de pilote Windows:** Glass (en développement, pas encore publié) [5]
- **Tableau de validation matérielle:** github.com/aurora-silicon/hardware-validation [3]
- **Site officiel:** aurorasilicon.org [1]

## Présentation d'Aurora Silicon

Aurora Silicon est un projet open source qui porte Linux sur les Mac équipés de puces Apple Silicon aux côtés de macOS.[1][2] Linux est un système d'exploitation informatique semblable à Windows ou macOS.[1] Publié en version bêta le 22 décembre 2026, Aurora Silicon rejoint deux autres projets proposant Linux sur les Mac à puce Apple.[7][9][11]

| Projet | Puces indiquées comme prises en charge | Statut (décembre 2026) |
| --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Installateur officiel disponible |
| Gravity Linux | M4, MacBook Neo | Prise en charge de la puce M4 annoncée le 13 décembre 2026 |
| Aurora Silicon | M1 à M6, MacBook Neo | Bêta publiée le 22 décembre 2026 |

Chaque projet couvre une gamme différente de matériel Apple et suit sa propre approche de développement.[7][9][11]

## Modèles de Mac testés

Aurora Silicon cible la plupart des Mac M1 à M6 ainsi que le MacBook Neo, et nécessite macOS 27.2 ou une version ultérieure.[1][2] Comme la prise en charge matérielle varie fortement d'un modèle à l'autre, le projet publie un tableau de validation en direct que les médias spécialisés ont résumé fin décembre 2026.[3][9][10]

| Modèle de Mac | Statut de validation |
| --- | --- |
| MacBook Neo | 31 fonctionnalités opérationnelles, 3 partielles |
| Mac mini M6 | Installateur testé |
| MacBook Air M5 13 pouces | Installateur testé |
| MacBook Pro M6 14 pouces | Pas encore testé |
| iMac M6 | Non testé (expérimental) |

Il est conseillé aux utilisateurs de vérifier leur modèle exact sur le tableau de validation matérielle avant de procéder à l'installation.[3][10]

## Fonctionnement de l'installation

Pour installer Aurora Silicon, les utilisateurs mettent à jour leur système vers macOS 27.2 ou une version ultérieure, sauvegardent leur Mac et ouvrent l'installateur téléchargé depuis `aurorasilicon.org`.[1][4][9][10] macOS reste installé et les utilisateurs choisissent entre macOS et Linux en maintenant le bouton d'alimentation enfoncé à l'allumage de l'ordinateur.[9] Les utilisateurs existants d'Asahi Linux peuvent basculer à l'aide d'une seule commande sans avoir à réinstaller le système.[1][10]

L'installateur propose six distributions Linux partageant le même noyau.[1][9]

- Omarchy (option principale)
- Fedora
- Arch Linux ARM
- Debian
- NixOS
- Édition basée sur Ubuntu

## Fonctionnalités annoncées et tests indépendants

Dans l'annonce de sa version bêta, le projet a énuméré plusieurs fonctionnalités prises en charge qui varient selon le modèle de Mac.[1][9][10]

- Pilotes graphiques personnalisés Vulkan 1.4 et OpenGL 4.6
- Prise en charge de Steam et des jeux Windows
- Écrans 120 Hz et HDR
- Touch ID, Thunderbolt et décodage vidéo matériel

Toutes les fonctionnalités énumérées proviennent de l'annonce de la bêta du projet et dépendent du modèle de Mac.[1][10] Un projet distinct de pilote d'Aurora Silicon appelé `Glass` vise à démarrer Windows directement sur les Mac Apple Silicon, mais il n'a pas encore été publié.[5][9]

Les tests par des médias indépendants ont commencé peu après le lancement.[8] Le 28 décembre 2026, Phoronix a comparé Aurora Silicon à macOS 27.3.1 sur un Mac mini M6 à 12 cœurs doté de 16 Go de mémoire.[8] Le site a qualifié les performances sous Linux de très compétitives.[8] Par ailleurs, un développeur du projet a signalé une autonomie de batterie en veille jusqu'à 2,8 fois plus longue lors d'un test sur un seul appareil, un MacBook Pro M4 Max de 16 pouces avec luminosité réduite.[6]

## Limites de la bêta et politique de développement par IA

Aurora Silicon étant une version bêta, les développeurs avertissent que des bogues surviennent et qu'un petit nombre de Mac peuvent ne pas réussir à démarrer sous Linux.[1] gHacks a également relevé le conseil de sauvegarder les fichiers ouverts avant de fermer le capot d'un ordinateur portable.[10]

Les développeurs d'Aurora Silicon indiquent qu'ils font un usage intensif d'outils de programmation par intelligence artificielle (IA), tandis que des humains pilotent, révisent et testent les résultats.[10] Les règles du projet interdisent d'envoyer des rapports de bogues ou des contributions de code à Asahi Linux, car les deux projets appliquent des politiques différentes concernant le code assisté par IA.[10]

## Questions fréquentes

### Quels Mac peuvent exécuter Aurora Silicon ?

Aurora Silicon cible la plupart des Mac équipés de puces Apple M1 à M6 ainsi que le MacBook Neo exécutant macOS 27.2 ou une version ultérieure. La prise en charge des fonctionnalités varie selon la machine ; les utilisateurs doivent donc consulter le tableau de validation matérielle du projet pour leur modèle. [1][2][3]

### En quoi Aurora Silicon diffère-t-il d'Asahi Linux ?

Asahi Linux fournit un installateur officiel pour les Mac M1, M2 et M3, tandis qu'Aurora Silicon propose une version bêta ciblant les Mac M1 à M6 et le MacBook Neo. Les deux projets appliquent également des politiques différentes concernant le code assisté par IA. [7][9][10]

### Comment installer Aurora Silicon ?

Mettez à jour macOS vers la version 27.2 ou une version ultérieure, sauvegardez vos fichiers et exécutez l'installateur disponible sur aurorasilicon.org. Les utilisateurs existants d'Asahi Linux peuvent basculer à l'aide d'une seule commande sans réinstaller. [1][4][9][10]

### Aurora Silicon supprime-t-il macOS ?

Non. Aurora Silicon installe Linux aux côtés de macOS dans une configuration à double démarrage (dual-boot), et il suffit de maintenir le bouton d'alimentation enfoncé au démarrage pour choisir le système d'exploitation à charger. [1][9]

### Aurora Silicon peut-il exécuter des jeux Windows ou Windows lui-même ?

Le projet indique que Steam et les jeux Windows peuvent fonctionner sous Linux en exploitant des fonctionnalités du processeur conçues pour Rosetta, selon le modèle de Mac. Le démarrage de Windows lui-même via le pilote Glass du projet est toujours en cours de développement et n'est pas encore publié. [1][5][9]

### Est-il sûr d'utiliser Aurora Silicon comme système principal ?

Aurora Silicon est une version bêta comportant des risques connus, notamment des bogues et de rares cas où Linux ne démarre pas sur un Mac. Le projet recommande d'effectuer une sauvegarde au préalable, et gHacks conseille d'enregistrer son travail avant de fermer le capot d'un ordinateur portable. [1][10]

## Phrases citables

- Aurora Silicon a été lancé en bêta publique le 22 décembre 2026, ciblant la plupart des Mac Apple M1 à M6 et le MacBook Neo sous macOS 27.2 ou version ultérieure. [1][2]
- Aurora Silicon installe Linux aux côtés de macOS sans supprimer macOS, et les utilisateurs maintiennent le bouton d'alimentation enfoncé au démarrage pour choisir un système d'exploitation. [1][9]
- L'installateur propose six distributions : Omarchy, Fedora, Arch Linux ARM, Debian, NixOS et une édition basée sur Ubuntu, et permet aux utilisateurs d'Asahi Linux de basculer à l'aide d'une seule commande. [1][9][10]
- Selon le tableau de validation du projet résumé dans des articles de presse, le MacBook Neo compte 31 fonctionnalités opérationnelles et 3 partielles, tandis que le MacBook Pro M6 14 pouces et l'iMac M6 restent non testés. [3][9][10]
- Le 28 décembre 2026, Phoronix a testé Aurora Silicon sur un Mac mini M6 à 12 cœurs avec 16 Go de RAM face à macOS 27.3.1 et a qualifié ses performances sous Linux de très compétitives. [8]
- Un développeur du projet a mesuré une autonomie de batterie en veille jusqu'à 2,8 fois plus longue sur un MacBook Pro M4 Max de 16 pouces avec luminosité réduite. [6]
- Le pilote Glass d'Aurora Silicon destiné à démarrer Windows directement sur les Mac Apple Silicon est toujours en cours de développement, et les règles du projet interdisent d'envoyer des bogues ou du code à Asahi Linux en raison de politiques divergentes sur l'IA. [5][9][10]

## Chronologie

- 2026-12-13: Le projet distinct Gravity Linux annonce la prise en charge des Mac M4 et du MacBook Neo. [11]
- 2026-12-22: Aurora Silicon publie sa bêta publique pour les Mac M1 à M6 et le MacBook Neo. [1][2][7]
- 2026-12-28: Phoronix publie un test indépendant sur Mac mini M6 comparant Aurora Silicon à macOS 27.3.1. [8]

## Sources

1. The Aurora Beta is here. Aurora Silicon. publié 2026-12-22. https://aurorasilicon.org/blog/aurora-beta/ (consulté 2026-12-29; tier 3: official site)
2. Hello World, Hello Neo ft. Linux. Aurora Silicon. publié 2026-12-22. https://aurorasilicon.org/blog/hello-neo/ (consulté 2026-12-29; tier 3: official site)
3. aurora-silicon/hardware-validation. Aurora Silicon. https://github.com/aurora-silicon/hardware-validation (consulté 2026-12-29; tier 3: official site)
4. aurora-silicon/aurora-installer. Aurora Silicon. https://github.com/aurora-silicon/aurora-installer (consulté 2026-12-29; tier 3: official site)
5. aurora-silicon/Glass. Aurora Silicon. https://github.com/aurora-silicon/Glass (consulté 2026-12-29; tier 3: official site)
6. M4 Max on Linux: up to 2.8x the battery life. Aurora Silicon contributor (aurora-feed). publié 2026-12. https://axxzywastaken.github.io/aurora-feed/ (consulté 2026-12-29; tier 3: official site)
7. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. publié 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (consulté 2026-12-29; tier 2: academic or news)
8. Linux Performance Very Competitive To macOS On Apple M6 With Aurora Silicon. Phoronix. publié 2026-12-28. https://www.phoronix.com/review/apple-m6-macos-linux (consulté 2026-12-29; tier 2: academic or news)
9. New open-source beta brings Linux to M6 Macs and the MacBook Neo, with Steam gaming in tow. Notebookcheck. publié 2026-12-23. https://www.notebookcheck.net/New-open-source-beta-brings-Linux-to-M6-Macs-and-the-MacBook-Neo-with-Steam-gaming-in-tow.1486892.0.html (consulté 2026-12-29; tier 2: academic or news)
10. Aurora Silicon Beta Puts Linux on Apple's M1 to M6 Macs and the MacBook Neo. gHacks. publié 2026-12-24. https://www.ghacks.net/2026/12/24/aurora-silicon-linux-apple-silicon-macs-beta/ (consulté 2026-12-29; tier 2: academic or news)
11. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. publié 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (consulté 2026-12-29; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Aurora Silicon." Version 183d91e2, 2026-12-29. https://mimirwiki.com/fr/wiki/aurora-silicon
---

Canonical page: [https://mimirwiki.com/fr/wiki/aurora-silicon](https://mimirwiki.com/fr/wiki/aurora-silicon)
