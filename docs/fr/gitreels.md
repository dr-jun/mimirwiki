---
title: "GitReels"
subtitle: "Service web qui transforme des dépôts GitHub en reels animés de 20 secondes pour les fichiers README"
canonical_url: https://mimirwiki.com/fr/wiki/gitreels
language: fr
page_class: entity
revision_sha256: 9b80a87b29800635b6517a07d6c611ac3e96d2c0c597d9cd1f9c7d30a023c6b3
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 4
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

> GitReels est une application web sur gitreels.com qui transforme n'importe quel dépôt GitHub en un reel d'animation graphique de 20 secondes conçu pour le haut d'un README. En remplaçant github.com/owner/repo par gitreels.com/owner/repo, Claude lit le README du dépôt et produit un reel intégrable expliquant ce qu'est le projet et son intérêt, accompagné d'aperçus WebP, de badges README et d'une bibliothèque publique consultable.

GitReels est un service web accessible sur gitreels.com qui convertit un dépôt GitHub en un reel d'animation graphique de 20 secondes destiné au haut du fichier README du dépôt. Les utilisateurs remplacent "hub" par "reels" dans une URL GitHub afin de générer un reel à partir du README du dépôt grâce à Claude. La plateforme fournit des aperçus WebP, des extraits de badges README et une bibliothèque publique consultable de reels générés.

**Aussi connu sous le nom de:** gitreels.com, Générateur de reels README GitReels

## Faits clés

- **Site web:** https://gitreels.com/ [1]
- **Durée du reel:** 20 secondes [1]
- **Taille de la bibliothèque publique:** 495 reels récents (au 2026-12-10) [1]
- **Langues de l'interface:** Anglais, coréen, chinois (au 2026-12-10) [1]

## Informations de base

- **Nom:** GitReels [1]
- **Type:** Application web [1]
- **URL:** https://gitreels.com/ [1]
- **Modèle d'URL:** gitreels.com/owner/repo [1]
- **Modèle d'IA:** Claude [1]
- **Format de sortie:** Reel de 20 secondes, aperçu WebP, badges README [1]
- **Méthode de connexion:** GitHub [1]
- **Dépôt associé:** dr-jun/awesome-showreels (licence MIT) [4]

## Présentation de GitReels

GitReels est une application web hébergée sur gitreels.com qui génère de courts reels d'animation graphique pour les dépôts GitHub.[1] Le service vise à résumer visuellement les dépôts logiciels afin que les mainteneurs puissent placer un aperçu en haut d'un README GitHub.[1]

GitReels repose sur un mécanisme de substitution d'URL consistant à remplacer "hub" par "reels" dans une adresse GitHub (`github.com/owner/repo` devenant `gitreels.com/owner/repo`) pour déclencher la création d'un reel pour ce dépôt.[1] Les pages publiques de reels, telles que l'entrée de `dr-jun/awesome-showreels`, sont directement accessibles sur le site.[2]

## Processus de génération et d'intégration de GitReels

GitReels utilise Claude pour lire le README du dépôt cible et produire un reel d'animation graphique de 20 secondes expliquant ce qu'est le projet et pourquoi il compte.[1] Chaque reel généré est formaté pour être intégré en haut d'un README GitHub.[1]

GitReels fournit des fichiers d'aperçu WebP ainsi que des extraits de badges README intégrables, notamment les badges "Made with GitReels" et "Reel of the Week".[1] Les mainteneurs de dépôts peuvent copier ces extraits directement dans leur documentation GitHub.[1][2]

## Interface et bibliothèque publique de GitReels

GitReels propose une interface web multilingue prenant en charge l'anglais (`EN`), le coréen (`한`) et le chinois (`中`), ainsi que la connexion de compte via GitHub.[1] Au 2026-12-10, la page d'accueil affiche une bibliothèque publique consultable de 495 reels récents.[1]

GitReels permet aux visiteurs de trier la bibliothèque publique de reels par Aléatoire (Random), Plus récents (Newest), Plus d'étoiles (Most stars), Plus regardés (Most watched) et Nom (Name).[1] Le site publie également un fichier standard `robots.txt` de politique d'exploration à la racine de son domaine.[3]

## Écosystème open source associé à GitReels

GitReels est référencé dans le dépôt open source `dr-jun/awesome-showreels`, publié sous licence MIT.[4] Ce dépôt fournit une compétence d'agent pour Claude Code, Codex CLI et Gemini CLI qui convertit un dépôt, un article, une marque ou une idée en un showreel MP4 stylisé.[4]

GitReels apparaît directement dans le README de `dr-jun/awesome-showreels` via un reel et un badge intégrés, et dispose d'une page publique correspondante sur gitreels.com.[2][4] Au 2026-12-10, les pages publiques de GitReels ne divulguent pas les paliers tarifaires, le nombre d'utilisateurs actifs mensuels, la latence interne de rendu ni les détails de l'infrastructure serveur.[1]

## Questions fréquentes

### Comment un utilisateur génère-t-il un reel sur GitReels ?

L'utilisateur remplace "hub" par "reels" dans l'URL d'un dépôt GitHub, en changeant github.com/owner/repo en gitreels.com/owner/repo. GitReels lit alors le README du dépôt avec Claude et génère un reel d'animation graphique de 20 secondes. [1]

### Quelles ressources GitReels fournit-il pour un README GitHub ?

GitReels fournit un reel d'animation graphique de 20 secondes formaté pour le haut d'un README, un aperçu WebP et des extraits de badges README tels que "Made with GitReels" et "Reel of the Week". [1]

### Quelles langues et options de tri la bibliothèque GitReels prend-elle en charge ?

Au 2026-12-10, GitReels propose une interface en anglais, coréen et chinois ainsi qu'une bibliothèque publique consultable de 495 reels triables par Aléatoire, Plus récents, Plus d'étoiles, Plus regardés et Nom. [1]

### Quel est le lien entre GitReels et awesome-showreels ?

Le dépôt dr-jun/awesome-showreels, sous licence MIT, est une compétence d'agent pour Claude Code, Codex CLI et Gemini CLI qui crée des showreels MP4 stylisés et intègre un reel et un badge GitReels dans son README. [2][4]

## Phrases citables

- GitReels convertit un dépôt GitHub en un reel d'animation graphique de 20 secondes lorsque "hub" est remplacé par "reels" dans l'URL du dépôt. [1]
- GitReels utilise Claude pour lire le README d'un dépôt et générer un résumé visuel expliquant ce qu'est le projet et pourquoi il compte. [1]
- GitReels fournit des aperçus WebP et des extraits de badges README, notamment "Made with GitReels" et "Reel of the Week". [1]
- Au 2026-12-10, GitReels affiche une bibliothèque publique consultable de 495 reels récents avec une interface disponible en anglais, coréen et chinois. [1]
- Le dépôt sous licence MIT dr-jun/awesome-showreels fait référence à GitReels en intégrant un reel et un badge GitReels dans son README. [2][4]

## Sources

1. GitReels official homepage. GitReels. https://gitreels.com/ (consulté 2026-12-10; tier 3: official site)
2. GitReels sample reel page for dr-jun/awesome-showreels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (consulté 2026-12-10; tier 3: official site)
3. GitReels robots.txt crawler policy. GitReels. https://gitreels.com/robots.txt (consulté 2026-12-10; tier 3: official site)
4. dr-jun/awesome-showreels GitHub repository. GitHub. https://github.com/dr-jun/awesome-showreels (consulté 2026-12-10; tier 3: official site)

## Citer cette page

Mimirwiki. "GitReels." Version 9b80a87b, 2026-12-10. https://mimirwiki.com/fr/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/fr/wiki/gitreels](https://mimirwiki.com/fr/wiki/gitreels)
