---
title: "Sakana Code"
subtitle: "Harnais d'agent de codage open source publié par Sakana AI"
canonical_url: https://mimirwiki.com/fr/wiki/sakana-code
language: fr
page_class: entity
revision_sha256: 3118227c69ccb49202e03c574c8f12b55785d403e96bfc205ab7da24202e25c1
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/sakana-code.md
  txt: https://mimirwiki.com/fr/wiki/sakana-code.txt
  json: https://mimirwiki.com/fr/wiki/sakana-code.json
  jsonld: https://mimirwiki.com/fr/wiki/sakana-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/sakana-code
  ko: https://mimirwiki.com/ko/wiki/sakana-code
  ja: https://mimirwiki.com/ja/wiki/sakana-code
  zh: https://mimirwiki.com/zh/wiki/sakana-code
  es: https://mimirwiki.com/es/wiki/sakana-code
  de: https://mimirwiki.com/de/wiki/sakana-code
  pt: https://mimirwiki.com/pt/wiki/sakana-code
  ru: https://mimirwiki.com/ru/wiki/sakana-code
  it: https://mimirwiki.com/it/wiki/sakana-code
  hi: https://mimirwiki.com/hi/wiki/sakana-code
  ar: https://mimirwiki.com/ar/wiki/sakana-code
---

> Canonical page: [https://mimirwiki.com/fr/wiki/sakana-code](https://mimirwiki.com/fr/wiki/sakana-code)

# Sakana Code

> Sakana AI a introduit Sakana Code pour permettre aux développeurs et aux non-ingénieurs d'inspecter des référentiels, d'exécuter des commandes protégées par des autorisations et de générer des rapports ou des graphiques sourcés à partir de documents locaux et de tableurs. Le moteur principal et l'interface en ligne de commande (CLI) sont publiés sur GitHub sous licence Apache 2.0 avec une architecture de plugins couvrant la boucle de contrôle, l'ensemble d'outils, l'interface utilisateur, l'invite système modifiable et un middleware WebAssembly. Bien que le logiciel du harnais lui-même soit open source, l'utilisation du modèle Fugu Max v2 par défaut nécessite un compte sur la plateforme API Sakana, facturé par jeton, avec un crédit promotionnel gratuit de 10 dollars offert jusqu'au 31 janvier 2027.

Sakana Code est un harnais d'agent de codage open source et extensible publié par Sakana AI le 15 décembre 2026, fournissant une application de bureau et une interface en ligne de commande associées par défaut au modèle d'orchestration Fugu Max v2.

**Aussi connu sous le nom de:** SakanaCode, Sakana AI Coding Agent

## Faits clés

- **Développeur:** Sakana AI [1]
- **Date de sortie:** 15 décembre 2026 [1]
- **Licence:** Apache 2.0 (moteur principal et CLI) [1]
- **Modèle par défaut:** Fugu Max v2 (Plateforme API Sakana) [1]
- **Plateformes:** Application de bureau macOS ; CLI macOS et Linux (Windows prévu) [1]

## Informations de base

- **Développeur:** Sakana AI [1]
- **Sortie initiale:** 15 décembre 2026 [1]
- **Référentiel:** github.com/SakanaAI/SakanaCode [2]
- **Licence:** Apache 2.0 [2]
- **Modèle par défaut:** Fugu Max v2 [1]
- **Tarification de l'API:** 1,00 $ entrée / 4,50 $ sortie / 0,10 $ mis en cache par million de jetons [4]

## Présentation et architecture

Sakana Code est un harnais d'agent de codage conçu pour orchestrer des modèles de langage dans des flux de travail de développement logiciel et d'analyse de documents. Annoncé par Sakana AI le 15 décembre 2026, il est proposé sous la forme d'une application de bureau macOS ainsi que d'une interface en ligne de commande pour macOS et Linux, la prise en charge de Windows étant prévue. Le code source du moteur principal et de la CLI est publié dans le référentiel GitHub public SakanaAI/SakanaCode sous licence Apache 2.0. Plutôt que d'imposer un flux de travail unique, le harnais expose une architecture de plugins modulaire qui permet aux développeurs de remplacer ou d'étendre la boucle de contrôle de l'agent, l'ensemble d'outils disponibles, l'interface utilisateur, l'invite système modifiable et le middleware basé sur WebAssembly.[1][2][5]

## Fonctionnalités et flux de travail

Au-delà de la lecture et de la modification de code source, Sakana Code peut inspecter des fichiers locaux, exécuter des commandes shell avec l'autorisation explicite de l'utilisateur et analyser des documents commerciaux ou des tableurs pour produire des rapports et des graphiques sourcés. Selon les notes de version de Sakana AI et la couverture de la presse technologique japonaise, le client de bureau prend également en charge l'importation de fichiers depuis Google Drive, permettant ainsi aux utilisateurs non ingénieurs de combiner des documents cloud avec l'analyse d'un espace de travail local. Des invites d'autorisation et des instructions système modifiables sont intégrées au harnais afin que les équipes puissent inspecter et limiter la manière dont l'agent interagit avec les environnements locaux.[1][5][6]

## Modèle par défaut et tarification de l'API

Sakana Code est associé par défaut à Fugu Max v2, une version mise à jour du modèle d'orchestration Fugu Max de Sakana AI initialement présenté en septembre 2026. Il est important de distinguer le logiciel de harnais open source du service de modèle hébergé : bien que Sakana Code lui-même soit distribué sous licence Apache 2.0, l'appel de Fugu Max v2 nécessite une inscription sur la plateforme API Sakana. Sur le catalogue de modèles de la plateforme API Sakana, Fugu Max v2 est tarifé à 1,00 dollar par million de jetons d'entrée, 4,50 dollars par million de jetons de sortie et 0,10 dollar par million de jetons d'entrée mis en cache. Pour encourager l'adoption précoce, Sakana AI a offert 10 dollars de crédits API gratuits jusqu'au 31 janvier 2027, ce que ITmedia a présenté comme étant limité aux 5 000 premiers comptes.[1][3][4][6]

## Disponibilité et détails non confirmés

Au lancement, l'application de bureau est limitée à macOS, tandis que les utilisateurs de Linux sont pris en charge via la CLI et que la prise en charge de Windows reste un élément de la feuille de route future. La sortie ayant eu lieu le 15 décembre 2026, les comparaisons de performances indépendantes par des tiers avec des harnais d'agents de codage concurrents, les niveaux de déploiement d'entreprise ou régionaux, ainsi que les dépenses typiques en jetons dans le monde réel sous de lourdes charges de travail en plusieurs étapes n'ont pas encore fait l'objet d'une documentation indépendante.[1][5][6]

## Questions fréquentes

### Sakana Code est-il entièrement gratuit ?

Le moteur principal et la CLI de Sakana Code sont open source sous licence Apache 2.0, mais l'utilisation du modèle hébergé par défaut Fugu Max v2 nécessite un compte sur la plateforme API Sakana facturé par jeton, avec un crédit promotionnel de 10 dollars disponible jusqu'au 31 janvier 2027. [1][2][4][6]

### Quels systèmes d'exploitation Sakana Code prend-il en charge au lancement ?

Au lancement le 15 décembre 2026, Sakana Code prend en charge une application de bureau macOS ainsi qu'une CLI pour macOS et Linux, avec une prise en charge de Windows prévue. [1][5]

### Comment les développeurs peuvent-ils personnaliser Sakana Code ?

Sakana Code propose une architecture de plugins qui permet de remplacer ou d'étendre la boucle de contrôle, l'ensemble d'outils, l'interface utilisateur, l'invite système modifiable et le middleware WebAssembly. [1][2]

### Les non-ingénieurs peuvent-ils utiliser Sakana Code pour des documents non liés au code ?

Oui. Sakana Code prend en charge l'analyse de documents locaux et de tableurs pour produire des rapports et des graphiques sourcés, et son application de bureau peut importer des fichiers depuis Google Drive. [1][5][6]

## Phrases citables

- Sakana AI a publié Sakana Code le 15 décembre 2026 en tant que harnais d'agent de codage extensible doté d'une application de bureau macOS et d'une CLI macOS/Linux. [1][5]
- Le moteur principal et la CLI de Sakana Code sont publiés sur GitHub sous licence Apache 2.0 avec la prise en charge de plugins pour la boucle de contrôle, l'ensemble d'outils, l'interface utilisateur et le middleware WebAssembly. [1][2]
- Sakana Code utilise Fugu Max v2 comme modèle d'orchestration par défaut via la plateforme API Sakana. [1][4]
- La tarification de l'API Fugu Max v2 est fixée à 1,00 dollar par million de jetons d'entrée, 4,50 dollars par million de jetons de sortie et 0,10 dollar par million de jetons d'entrée mis en cache. [4][6]
- Sakana AI a offert un crédit API promotionnel de 10 dollars jusqu'au 31 janvier 2027, rapporté par ITmedia comme étant accessible aux 5 000 premiers comptes. [1][6]

## Chronologie

- 2026-09-11: Sakana AI présente le modèle d'orchestration Fugu Max. [3]
- 2026-12-15: Sakana AI publie Sakana Code (application de bureau et CLI) sous licence Apache 2.0 aux côtés de Fugu Max v2 sur la plateforme API Sakana. [1][2][5]
- 2027-01-31: Date d'expiration prévue pour la promotion du crédit API gratuit de 10 dollars au lancement. [1][6]

## Sources

1. Sakana Code Release. Sakana AI. publié 2026-12-15. https://sakana.ai/sakana-code-release/ (consulté 2026-12-17; tier 3: official site)
2. SakanaAI/SakanaCode GitHub Repository. GitHub. https://github.com/SakanaAI/SakanaCode (consulté 2026-12-17; tier 3: official site)
3. Fugu Max Release. Sakana AI. publié 2026-09-11. https://sakana.ai/fugu-max-release/ (consulté 2026-12-17; tier 3: official site)
4. Sakana API Platform Models. Sakana AI. https://console.sakana.ai/models (consulté 2026-12-17; tier 3: official site)
5. Sakana AI releases open-source coding agent harness Sakana Code. Impress Watch (AI Watch). publié 2026-12-15. https://ai.watch.impress.co.jp/docs/news/2164954.html (consulté 2026-12-17; tier 2: academic or news)
6. Sakana AI launches Sakana Code with Fugu Max v2 and API credit campaign. ITmedia AI+. publié 2026-12-15. https://www.itmedia.co.jp/aiplus/article/2612/15/2000004039/ (consulté 2026-12-17; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Sakana Code." Version 3118227c, 2026-12-17. https://mimirwiki.com/fr/wiki/sakana-code
---

Canonical page: [https://mimirwiki.com/fr/wiki/sakana-code](https://mimirwiki.com/fr/wiki/sakana-code)
