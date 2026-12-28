---
title: "GitReels"
subtitle: "Service web qui transforme les dépôts GitHub en vidéos animées (reels) de 20 secondes"
canonical_url: https://mimirwiki.com/fr/wiki/gitreels
language: fr
page_class: entity
revision_sha256: 8b1decc4c88547c86357c1a0233e63ed665ad539d8787c7164437fc8ffa04505
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/gitreels.md
  txt: https://mimirwiki.com/fr/wiki/gitreels.txt
  json: https://mimirwiki.com/fr/wiki/gitreels.json
  jsonld: https://mimirwiki.com/fr/wiki/gitreels.jsonld
translations:
  en: https://mimirwiki.com/wiki/gitreels
  ko: https://mimirwiki.com/ko/wiki/gitreels
  ja: https://mimirwiki.com/ja/wiki/gitreels
  zh: https://mimirwiki.com/zh/wiki/gitreels
  es: https://mimirwiki.com/es/wiki/gitreels
  de: https://mimirwiki.com/de/wiki/gitreels
  pt: https://mimirwiki.com/pt/wiki/gitreels
  ru: https://mimirwiki.com/ru/wiki/gitreels
  it: https://mimirwiki.com/it/wiki/gitreels
  hi: https://mimirwiki.com/hi/wiki/gitreels
  ar: https://mimirwiki.com/ar/wiki/gitreels
---

> Canonical page: [https://mimirwiki.com/fr/wiki/gitreels](https://mimirwiki.com/fr/wiki/gitreels)

# GitReels

> GitReels (gitreels.com) transforme un projet GitHub en une vidéo de présentation animée de 20 secondes. Claude lit le fichier README du projet pour la créer. Pour l'utiliser, remplacez « hub » par « reels » dans l'adresse du projet : github.com/owner/repo devient gitreels.com/owner/repo. Si le projet n'a pas encore de reel, connectez-vous avec GitHub pour en générer un. Les reels sont téléchargeables en WebP ou MP4, et chacun peut proposer d'ajouter un reel à un README via une demande de tirage (pull request). Le 28 décembre 2026, la page d'accueil recensait 546 reels récents.

GitReels (gitreels.com) est un service web qui génère une vidéo animée de 20 secondes, appelée reel, présentant un projet logiciel hébergé sur GitHub. [Claude](/wiki/claude) lit le fichier README du projet et montre ce qu'il fait et en quoi il est utile. Le reel peut être intégré en haut du README ou téléchargé sous forme d'image WebP ou de vidéo MP4.

**Aussi connu sous le nom de:** gitreels.com, Générateur de reels README GitReels

## Faits clés

- **Site web et règle d'URL:** gitreels.com/owner/repo (remplacer hub par reels) [1]
- **Durée et formats des reels:** Reel de 20 secondes ; téléchargements en WebP et MP4 [2]
- **Catalogue public (28/12/2026):** 546 reels récents sur la page d'accueil (au 2026-12-28) [1]
- **Tarif des annonces textuelles:** 29 $ par semaine hors taxes (paiement via Polar) (au 2026-12-28) [6]
- **Visiteurs annoncés:** 3 661 depuis le 10/12/2026 (chiffre communiqué par le site) (au 2026-12-28) [6]

## Informations de base

- **Nom:** GitReels [1]
- **Type:** Service web [1]
- **Site web:** https://gitreels.com/ [1]
- **Format d'URL:** gitreels.com/owner/repo [1]
- **Lecteur IA:** Claude (lit le fichier README du dépôt) [1]
- **Formats de sortie:** Reel de 20 secondes, WebP, MP4, badges README [2]
- **Langues de l'interface:** Anglais, coréen, chinois [1]
- **Connexion:** Compte GitHub [3]
- **Annonce textuelle sponsorisée:** 29 $ par semaine hors taxes (jusqu'à 6 annonces en rotation) (au 2026-12-28) [6]
- **Outil associé:** dr-jun/awesome-showreels (licence MIT) [4]

## Présentation de GitReels

GitReels (`gitreels.com`) est un service web qui génère des vidéos de présentation animées de 20 secondes, appelées reels, pour les dépôts GitHub.[1] [Claude](https://mimirwiki.com/fr/wiki/claude) lit le fichier README de chaque dépôt et produit un court résumé en design d'animation (motion graphics) montrant ce que fait le projet et son intérêt.[1]

Le site propose son interface en anglais (`EN`), en coréen (`한`) et en chinois (`中`).[1] D'après son fichier `robots.txt`, GitReels laisse les pages des dépôts ouvertes aux robots d'indexation automatisés et ne bloque que les chemins `/api/`.[7]

## Comment créer et télécharger un reel sur GitReels

GitReels utilise un mécanisme de remplacement d'URL pour créer ou ouvrir la page du reel d'un dépôt.[1][3]

1. Prenez l'adresse d'un dépôt GitHub telle que `github.com/owner/repo` et remplacez `hub` par `reels` pour obtenir `gitreels.com/owner/repo`.[1] 2. Si le dépôt ne dispose pas encore de reel, connectez-vous avec un compte GitHub pour demander sa génération.[3] Les propriétaires d'un dépôt connectés peuvent également téléverser un reel qu'ils ont réalisé eux-mêmes.[2][3] 3. Une fois générée, la page du reel conserve plusieurs versions du reel d'un même dépôt (par exemple, de `v1` à `v4` pour `dr-jun/awesome-showreels`).[2] 4. Téléchargez le reel terminé au format `WebP` (image animée) ou `MP4` (vidéo).[2]

## Ajout de GitReels à un README et envoi de demandes de tirage

GitReels fournit des extraits de code `GitHub HTML` et `Markdown` prêts à copier, conçus pour être placés en haut du fichier `README.md` d'un dépôt, accompagnés de badges tels que « Made with GitReels » et « Reel of the Week ».[2]

Même lorsqu'un visiteur n'est pas propriétaire du dépôt, GitReels propose un bouton en un clic permettant de suggérer l'ajout du reel sous forme de demande de tirage (pull request, une proposition de modification sur GitHub).[2] Cette proposition est transmise au propriétaire du dépôt, qui peut la fusionner ou la fermer.[2]

## Catalogue public, classements et bibliothèque personnelle de GitReels

Au 28 décembre 2026, la page d'accueil de GitReels affichait 546 reels récents, triables de façon aléatoire (Random), par nouveauté (Newest), par nombre d'étoiles (Most stars), par nombre de vues (Most watched) et par nom (Name).[1]

GitReels suit les dépôts qui intègrent un reel dans leur README et les classe selon leurs vues hebdomadaires et leurs vues totales.[3][5] Chaque vendredi, les 10 premiers dépôts du classement reçoivent le badge « Reel of the Week ».[3][5] Les visiteurs peuvent également organiser leurs reels enregistrés ou aimés dans des dossiers sur la page `Library` ; sans connexion, cette bibliothèque reste stockée uniquement dans le navigateur actuel, tandis que la connexion avec GitHub permet de la synchroniser sur plusieurs appareils.[5]

## Publicité sur GitReels et outil awesome-showreels

GitReels vend des annonces textuelles en rotation au tarif de 29 $ par semaine hors taxes, traitées via Polar, réparties sur un maximum de six emplacements de parrainage affichés sur le côté des pages sur grand écran et sous le README sur les pages de reels.[6] Le 28 décembre 2026, la page dédiée à la publicité indiquait 3 661 visiteurs depuis le 10 décembre 2026 (un chiffre avancé par le site lui-même).[6]

Le lien « How reels are made » du site renvoie vers le dépôt GitHub `dr-jun/awesome-showreels`.[1][4] Publié sous licence MIT, `awesome-showreels` est une compétence d'agent (agent skill) destinée à Claude Code, Codex CLI et Gemini CLI qui transforme un dépôt, un article scientifique ou une idée en une bande démo (showreel) au format MP4.[4]

## Questions fréquentes

### Qu'est-ce que GitReels ?

GitReels (gitreels.com) est un service web qui crée des vidéos de présentation animées de 20 secondes (reels) pour les dépôts GitHub en faisant lire le fichier README de chaque dépôt par Claude. Son interface est disponible en anglais, en coréen et en chinois. [1]

### Comment créer un reel pour mon dépôt GitHub ?

Remplacez « hub » par « reels » dans l'URL du dépôt afin que github.com/owner/repo devienne gitreels.com/owner/repo. Si aucun reel n'existe encore, connectez-vous avec GitHub pour en générer un, ou téléversez un reel réalisé par vos soins si vous êtes propriétaire du dépôt. [1][2][3]

### Faut-il se connecter ?

La consultation des reels existants ne nécessite pas de connexion, et les reels enregistrés ou aimés peuvent être conservés localement dans le navigateur. La connexion avec GitHub est requise pour générer un reel pour un dépôt qui n'en possède pas, téléverser votre propre reel, envoyer des suggestions par demande de tirage (pull request) ou synchroniser votre bibliothèque entre différents appareils. [2][3][5]

### Puis-je télécharger le reel sous forme de vidéo ?

Oui. Les pages de reels permettent le téléchargement aux formats WebP (image animée) et MP4 (vidéo), et conservent plusieurs versions du reel d'un dépôt (par exemple de v1 à v4). [2]

### Comment ajouter un reel à un README dont je ne suis pas propriétaire ?

Sur la page du reel, copiez l'extrait de code GitHub HTML ou Markdown, ou utilisez le bouton de suggestion en un clic pour envoyer une demande de tirage (pull request, une modification proposée sur GitHub) au propriétaire du dépôt. Celui-ci peut l'accepter et la fusionner, ou la fermer. [2]

### Qu'est-ce que le badge « Reel of the Week » ?

GitReels classe les dépôts qui intègrent un reel dans leur README en fonction de leurs vues hebdomadaires. Chaque vendredi, les 10 premiers dépôts reçoivent le badge « Reel of the Week ». [2][3][5]

## Phrases citables

- GitReels (gitreels.com) crée des vidéos de présentation animées (reels) de 20 secondes pour les dépôts GitHub en faisant lire le fichier README par Claude. [1]
- Remplacer « hub » par « reels » dans une adresse GitHub (de github.com/owner/repo à gitreels.com/owner/repo) ouvre la page du reel du dépôt, et une connexion via GitHub est requise pour générer un nouveau reel lorsqu'il n'en existe aucun. [1][3]
- GitReels propose des téléchargements aux formats WebP et MP4 et conserve plusieurs versions de reels par dépôt, par exemple de v1 à v4 pour dr-jun/awesome-showreels. [2]
- GitReels fournit des extraits de code GitHub HTML et Markdown à copier pour les fichiers README ainsi qu'une fonction de suggestion par demande de tirage (pull request) en un clic pour les contributeurs qui ne sont pas propriétaires du dépôt. [2]
- Au 28 décembre 2026, la page d'accueil de GitReels affichait 546 reels récents, triables de façon aléatoire (Random), par nouveauté (Newest), par nombre d'étoiles (Most stars), par nombre de vues (Most watched) et par nom (Name). [1]
- GitReels classe les dépôts qui intègrent des reels dans leur README selon leurs vues hebdomadaires et décerne chaque vendredi le badge « Reel of the Week » aux 10 premiers. [3][5]
- GitReels vend des annonces textuelles en rotation à 29 $ par semaine hors taxes via Polar et annonçait 3 661 visiteurs depuis le 10 décembre 2026 sur sa page publicitaire. [6]
- GitReels associe le lien « How reels are made » au dépôt sous licence MIT dr-jun/awesome-showreels, une compétence (skill) pour Claude Code, Codex CLI et Gemini CLI permettant de créer des bandes démo (showreels) au format MP4. [1][4]

## Sources

1. GitReels: any GitHub repo, a 20-second reel. GitReels. https://gitreels.com/ (consulté 2026-12-28; tier 3: official site)
2. dr-jun/awesome-showreels · GitReels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (consulté 2026-12-28; tier 3: official site)
3. expo/expo · GitReels. GitReels. https://gitreels.com/expo/expo (consulté 2026-12-28; tier 3: official site)
4. GitHub - dr-jun/awesome-showreels: Agent skill for Claude Code, Codex & Gemini CLI that turns any repo, paper, or idea into a styled MP4 showreel.. GitHub. https://github.com/dr-jun/awesome-showreels (consulté 2026-12-28; tier 3: official site)
5. Your library · GitReels. GitReels. https://gitreels.com/library (consulté 2026-12-28; tier 3: official site)
6. Advertise on GitReels · GitReels. GitReels. https://gitreels.com/advertise (consulté 2026-12-28; tier 3: official site)
7. GitReels robots.txt. GitReels. https://gitreels.com/robots.txt (consulté 2026-12-28; tier 3: official site)

## Citer cette page

Mimirwiki. "GitReels." Version 8b1decc4, 2026-12-28. https://mimirwiki.com/fr/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/fr/wiki/gitreels](https://mimirwiki.com/fr/wiki/gitreels)
