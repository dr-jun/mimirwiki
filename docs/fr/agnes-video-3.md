---
title: "Agnes Video 3.0 Preview"
subtitle: "Modèle préliminaire de génération texte-vidéo d'Agnes AI prenant en charge la sortie audio-vidéo 1080p via API"
canonical_url: https://mimirwiki.com/fr/wiki/agnes-video-3
language: fr
page_class: entity
revision_sha256: 39c96361c66e9f3af0c374e09196619babbb11564f891dff8f643c338e58cc20
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/agnes-video-3.md
  txt: https://mimirwiki.com/fr/wiki/agnes-video-3.txt
  json: https://mimirwiki.com/fr/wiki/agnes-video-3.json
  jsonld: https://mimirwiki.com/fr/wiki/agnes-video-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/agnes-video-3
  ko: https://mimirwiki.com/ko/wiki/agnes-video-3
  ja: https://mimirwiki.com/ja/wiki/agnes-video-3
  zh: https://mimirwiki.com/zh/wiki/agnes-video-3
  es: https://mimirwiki.com/es/wiki/agnes-video-3
  de: https://mimirwiki.com/de/wiki/agnes-video-3
  pt: https://mimirwiki.com/pt/wiki/agnes-video-3
  ru: https://mimirwiki.com/ru/wiki/agnes-video-3
  it: https://mimirwiki.com/it/wiki/agnes-video-3
  hi: https://mimirwiki.com/hi/wiki/agnes-video-3
  ar: https://mimirwiki.com/ar/wiki/agnes-video-3
---

> Canonical page: [https://mimirwiki.com/fr/wiki/agnes-video-3](https://mimirwiki.com/fr/wiki/agnes-video-3)

# Agnes Video 3.0 Preview

> En décembre 2026, Agnes AI a annoncé qu'Agnes Video 3.0 Preview s'était classé premier du classement texte-vidéo AA-Video-T2V v2.1 d'Artificial Analysis avec un score Elo de 1 178 sur 6 362 votes comparatifs à l'aveugle. La documentation officielle de l'API indique un tarif public de 0,08 USD par seconde (4,80 USD par minute) pour la génération texte-vidéo en 1080p, tandis que des analyses indépendantes de développeurs relèvent des contraintes opérationnelles telles que l'interrogation asynchrone et les limites de débit.

Agnes Video 3.0 Preview (identifiant de modèle : agnes-video-3.0-preview) est un modèle préliminaire de génération texte-vidéo développé par Agnes AI qui produit des vidéos 1080p avec audio synchronisé à partir de requêtes textuelles via une API asynchrone.

**Aussi connu sous le nom de:** agnes-video-3.0-preview, Agnes Video 3.0

## Faits clés

- **Développeur:** Agnes AI [1]
- **ID de modèle API:** agnes-video-3.0-preview [1]
- **Résolution et tarif public:** 1080p à 0,08 USD par seconde [1]
- **Rang de référence publié:** 1er sur AA-Video-T2V v2.1 (Elo 1 178) [2]
- **Modalité:** Texte-vidéo avec audio [2]

## Informations de base

- **Nom du modèle:** Agnes Video 3.0 Preview [1]
- **ID du modèle:** agnes-video-3.0-preview [1]
- **Développeur:** Agnes AI [1]
- **Format de sortie:** Vidéo 1080p avec son (jusqu'à 15 s) [4]
- **Tarif public:** 0,08 USD/s (4,80 USD/min) [1]
- **Annonce:** Décembre 2026 [2]

## Capacités du modèle et spécification de l'API

Agnes Video 3.0 Preview (identifiant d'API `agnes-video-3.0-preview`) est le modèle texte-vidéo en phase préliminaire d'Agnes AI permettant de générer des vidéos 1080p sonorisées à partir d'invites textuelles.[1][2] La documentation officielle indique un tarif public de 0,08 USD par seconde (soit 0,40 USD pour un extrait de 5 secondes ou 4,80 USD par minute), avec un accès prioritaire assuré via des crédits Agent Plan convertis à partir du tarif public.[1][4][6]

L'API fonctionne de manière asynchrone : les développeurs soumettent une tâche de création texte-vidéo et interrogent régulièrement son état jusqu'à achèvement pour récupérer la vidéo générée.[1] Les documents de lancement d'Agnes AI précisent que le modèle génère jusqu'à 15 secondes de vidéo avec audio, tandis que des évaluations techniques indépendantes soulignent que l'API préliminaire prend uniquement en charge la génération texte-vidéo.[4][5]

## Résultat au classement Artificial Analysis

Dans un communiqué de presse du 11 décembre 2026 diffusé via PR Newswire, Agnes AI a déclaré que le 9 décembre 2026, Agnes Video 3.0 Preview s'était classé premier du classement texte-vidéo AA-Video-T2V v2.1 d'Artificial Analysis avec un score Elo de 1 178 fondé sur 6 362 votes comparatifs par paires à l'aveugle.[2][3] Dans ce banc d'essai, les évaluateurs comparent deux vidéos sonorisées générées à partir de la même invite textuelle sans connaître le nom des modèles.[2]

Agnes AI a indiqué que le modèle devançait de six points Elo Utopai X et Wan 3.0 au moment de l'annonce et occupait la première place en éclairage et matériaux (Lighting & Materials), synchronisation audio (Audio Synchronization) ainsi que dans quatre des dix catégories de cas d'usage évaluées.[2] Le classement d'Artificial Analysis étant mis à jour en continu à mesure que de nouveaux modèles et votes sont ajoutés, les classements publiés constituent un instantané au moment de la mesure.[3]

## Contraintes de production et retours de développeurs

Des analyses indépendantes de développeurs publiées les 10 et 12 décembre 2026 ont examiné les écarts entre les classements de référence et le comportement de l'API en production.[4][6] Ces analyses ont mis en avant les faibles écarts Elo en haut du classement, la variabilité des rangs selon les catégories, les limites de débit de l'API (rapportées entre 2 et 5 requêtes par minute selon le niveau d'offre), les délais d'expiration lors de l'interrogation asynchrone ainsi que la facturation par conversion de crédits selon les conditions d'Agent Plan.[1][4][6]

## Disponibilité générale et conditions à long terme non confirmées

Au 13 décembre 2026, la reproductibilité indépendante sur des suites d'évaluation vidéo externes, la date de fin de la phase préliminaire ainsi que la tarification, les limites de débit et l'ajout de fonctionnalités (comme la prise en charge image-vidéo) après la phase préliminaire n'ont pas été confirmés par Agnes AI.[1][4]

## Questions fréquentes

### Que génère Agnes Video 3.0 Preview et comment est-il tarifé ?

Agnes Video 3.0 Preview génère des vidéos 1080p avec audio synchronisé à partir de requêtes textuelles via l'API agnes-video-3.0-preview, au tarif public de 0,08 USD par seconde (0,40 USD pour 5 secondes). [1][4]

### Qu'a mesuré le classement Artificial Analysis ?

Le classement AA-Video-T2V v2.1 repose sur des comparaisons humaines par paires à l'aveugle de productions texte-vidéo avec audio. Agnes AI a rapporté un score Elo de 1 178 issu de 6 362 votes en décembre 2026. [2][3]

### En quoi les conditions de l'API en production diffèrent-elles du classement ?

Alors que le classement mesure la préférence visuelle et sonore lors de comparaisons par paires à l'aveugle, l'utilisation de l'API en production est soumise à l'interrogation asynchrone des tâches, aux limites de débit, aux règles de crédits Agent Plan et à une saisie limitée au texte-vidéo. [1][4][6]

### Quand Agnes Video 3.0 quittera-t-il la phase préliminaire ?

Au 13 décembre 2026, Agnes AI n'a pas annoncé de date de fin de phase préliminaire ni arrêté les tarifs et modalités de disponibilité ultérieurs. [1][4]

## Phrases citables

- Agnes Video 3.0 Preview (agnes-video-3.0-preview) est le modèle préliminaire texte-vidéo 1080p d'Agnes AI, facturé 0,08 USD par seconde selon la documentation officielle de l'API. [1][4]
- Agnes AI a annoncé qu'Agnes Video 3.0 Preview s'était classé premier du classement AA-Video-T2V v2.1 d'Artificial Analysis avec un score Elo de 1 178 sur 6 362 votes à l'aveugle. [2][3]
- Dans l'instantané rapporté d'AA-Video-T2V v2.1, Agnes Video 3.0 Preview devançait Utopai X et Wan 3.0 de six points Elo et occupait la première place en éclairage et matériaux et en synchronisation audio. [2]
- Des analyses indépendantes de développeurs ont relevé que l'usage en production implique l'interrogation asynchrone, des limites de débit de l'API, la conversion de crédits Agent Plan et une prise en charge limitée au texte-vidéo. [1][4][6]

## Chronologie

- 2026-12-09: Agnes AI annonce qu'Agnes Video 3.0 Preview atteint la 1re place du classement texte-vidéo d'Artificial Analysis (Elo 1 178). [2]
- 2026-12-10: Des médias spécialisés et publications pour développeurs analysent les paramètres d'API, le tarif (0,08 USD/s) et les limites de débit d'Agnes Video 3.0 Preview. [5][6]
- 2026-12-11: Agnes AI diffuse un communiqué sur PR Newswire détaillant les résultats du banc d'essai AA-Video-T2V v2.1 basé sur 6 362 votes. [2]
- 2026-12-12: Nureta publie une analyse indépendante des tarifs, limites et règles de contenu de l'API Agnes Video 3.0 Preview. [4]

## Sources

1. Agnes Video 3.0 Preview - Agnes-Ai Docs. Agnes AI. https://wiki.agnes-ai.com/en/docs/agnes-video-30-preview (consulté 2026-12-13; tier 3: official site)
2. Agnes Video 3.0 Preview Ranks #1 on the Artificial Analysis Text-to-Video Leaderboard. PR Newswire APAC (Agnes AI). publié 2026-12-11. https://en.prnasia.com/releases/apac/agnes-video-3-0-preview-ranks-1-on-the-artificial-analysis-text-to-video-leaderboard-560292.shtml (consulté 2026-12-13; tier 3: official site)
3. Text-to-Video Leaderboard. Artificial Analysis. https://artificialanalysis.ai/video/leaderboard/text-to-video (consulté 2026-12-13; tier 2: academic or news)
4. Agnes Video 3.0 API: Price, Limits and Content Rules. Nureta Developer. publié 2026-12-12. https://developer.nureta.ai/blog/agnes-video-3-api (consulté 2026-12-13; tier 2: academic or news)
5. Agnes Video 3.0 Preview Release Coverage. ITHome. publié 2026-12-10. https://www.ithome.com/1/039/640.htm (consulté 2026-12-13; tier 2: academic or news)
6. Agnes Video 3.0 Takes #1 in Text-to-Video AI, With 5 API Catches. Developers Codex. publié 2026-12-10. https://developerscodex.com/agnes-video-3-0-preview/ (consulté 2026-12-13; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Agnes Video 3.0 Preview." Version 39c96361, 2026-12-13. https://mimirwiki.com/fr/wiki/agnes-video-3
---

Canonical page: [https://mimirwiki.com/fr/wiki/agnes-video-3](https://mimirwiki.com/fr/wiki/agnes-video-3)
