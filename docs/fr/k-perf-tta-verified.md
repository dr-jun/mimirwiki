---
title: "K-Perf TTA Verified"
subtitle: "Service d'évaluation et de certification accrédité par la TTA (Corée du Sud) pour les performances réelles des semi-conducteurs d'IA"
canonical_url: https://mimirwiki.com/fr/wiki/k-perf-tta-verified
language: fr
page_class: entity
revision_sha256: 2d344be3adb214684cf043b8196a0afaae0625e3c5e640bdb373f2c75a217d52
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/k-perf-tta-verified.md
  txt: https://mimirwiki.com/fr/wiki/k-perf-tta-verified.txt
  json: https://mimirwiki.com/fr/wiki/k-perf-tta-verified.json
  jsonld: https://mimirwiki.com/fr/wiki/k-perf-tta-verified.jsonld
translations:
  en: https://mimirwiki.com/wiki/k-perf-tta-verified
  ko: https://mimirwiki.com/ko/wiki/k-perf-tta-verified
  ja: https://mimirwiki.com/ja/wiki/k-perf-tta-verified
  zh: https://mimirwiki.com/zh/wiki/k-perf-tta-verified
  es: https://mimirwiki.com/es/wiki/k-perf-tta-verified
  de: https://mimirwiki.com/de/wiki/k-perf-tta-verified
  pt: https://mimirwiki.com/pt/wiki/k-perf-tta-verified
  ru: https://mimirwiki.com/ru/wiki/k-perf-tta-verified
  it: https://mimirwiki.com/it/wiki/k-perf-tta-verified
  hi: https://mimirwiki.com/hi/wiki/k-perf-tta-verified
  ar: https://mimirwiki.com/ar/wiki/k-perf-tta-verified
---

> Canonical page: [https://mimirwiki.com/fr/wiki/k-perf-tta-verified](https://mimirwiki.com/fr/wiki/k-perf-tta-verified)

# K-Perf TTA Verified

> Présenté lors de la conférence sur les technologies futures des semi-conducteurs d'IA de Séoul le 16 décembre 2026, K-Perf TTA Verified évalue 38 éléments couvrant le débit, l'efficacité énergétique et la précision, sur 12 modèles d'IA et 9 types de charges de travail, avec un seuil minimal de conservation de la précision de 99 % par rapport aux modèles de référence. Les premiers résultats de certification pour serveurs concernent le Rebel Server de Rebellions et un serveur basé sur le RNGD de FuriosaAI, destinés aux marchés publics et à l'adoption par les entreprises. Le texte de l'avis autonome de la TTA, les tableaux de tests complets par produit et les règles détaillées de divulgation restent non confirmés.

K-Perf TTA Verified est un service accrédité d'évaluation des performances et de certification lancé en décembre 2026 par la Telecommunications Technology Association (TTA) de Corée du Sud. Il vise à évaluer les semi-conducteurs d'IA nationaux (unités de traitement neuronal, NPU) dans des charges de travail de service réelles, à l'aide du cadre de référence K-Perf.

**Aussi connu sous le nom de:** K-Perf, K-Perf TTA Verified, 국산 AI 반도체 성능 인증

## Faits clés

- **Operating Body:** Telecommunications Technology Association (TTA), South Korea [2]
- **Official Launch:** December 16-17, 2026 (2026 AI Semiconductor Future Technology Conference, Seoul) [2]
- **Evaluation Scope:** 38 items (performance, power, accuracy); 12 AI models; 9 workload types; >=99% accuracy gate [2]
- **Initial Verified Products:** Rebellions Rebel Server and FuriosaAI RNGD-based server (12 mandatory scenarios passed) [2]
- **Policy Context (Distinct):** Separate from government's KRW 425.6B 2027 AI semiconductor R&D budget [1]

## Informations de base

- **Nom du programme:** K-Perf TTA Verified [2]
- **Organisme de certification:** Telecommunications Technology Association (TTA) [2]
- **Pays:** Corée du Sud [2]
- **Cadre de référence:** K-Perf (créé conjointement en décembre 2025 par le gouvernement et l'industrie des puces d'IA) [2]
- **Indicateurs de test:** 38 éléments couvrant la performance, l'efficacité énergétique et une précision d'au moins 99 % [2]
- **Cible standard des NPU de périphérie:** Premier trimestre 2027 (pilote avec DeepX et Mobilint) [2]

## Contexte du lancement et conception de l'évaluation des NPU en conditions réelles

Annoncé à Séoul le 16 décembre 2026 et relayé par les médias technologiques coréens les 16 et 17 décembre, K-Perf TTA Verified est un service accrédité d'évaluation et de certification exploité par la Telecommunications Technology Association (TTA) sur la base de K-Perf, un cadre d'évaluation des performances créé conjointement en décembre 2025 par le gouvernement sud-coréen et des entreprises de la demande et de l'offre de semi-conducteurs d'IA.[2][3][4] La TTA a relevé que les benchmarks traditionnels, centrés sur les processeurs graphiques (GPU), rendaient difficile une évaluation équitable des unités de traitement neuronal (NPU).[2] Pour refléter les conditions de service en production, la TTA a interrogé plus de 12 opérateurs de télécommunications, de cloud et de modèles d'IA et analysé plus de 70 services en exploitation afin de définir neuf profils de charge de travail. Après un pilote en juin 2026 portant sur 4 modèles d'IA, la couverture a été étendue à 12 modèles, dont des modèles vision-langage (VLM) et l'IA agentique.[2][5] Avec des outils et des conditions de test uniformes, la TTA vérifie 38 éléments couvrant la performance, l'efficacité énergétique et la précision, et exige une conservation d'au moins 99 % de la précision par rapport aux sorties de référence, afin que les gains de vitesse ne se fassent pas au détriment de la qualité.[2]

## Premiers résultats de vérification des serveurs et extension aux NPU de périphérie

Lors du lancement, la TTA a publié les résultats de vérification des serveurs équipés des accélérateurs Rebel Server de Rebellions et RNGD de FuriosaAI.[2][3][5] Selon les comptes rendus de la conférence, les deux systèmes ont réussi les 12 scénarios de test obligatoires sans erreur, quel que soit le niveau de concurrence, tout en améliorant leur rapport performance par watt à mesure que la charge simultanée augmentait. Dans un test simulé de chatbot de service client fondé sur l'IA, avec 128 requêtes simultanées par serveur, les réponses ont commencé en 1,1 seconde, pour un débit d'environ 32 000 requêtes par heure.[2] La TTA prévoit également de finaliser au premier trimestre 2027 une spécification des semi-conducteurs d'IA pour la périphérie, destinée aux charges de travail de vidéosurveillance (CCTV), de robotique et d'automobile. Elle cite un pilote avec DeepX et Mobilint, au cours duquel les NPU nationaux ont consommé en moyenne 5,05 W, contre 21,1 W pour le Jetson Orin Nano de NVIDIA.[2]

## Rôle dans les marchés publics et distinction avec le budget national plus large pour les puces d'IA

La TTA indique que les certificats K-Perf TTA Verified serviront à la désignation de produits innovants dans les marchés publics, à la vérification des performances de R&D gouvernementale dans le cadre des projets de démonstration de l'IITP et de la NIPA, ainsi qu'aux évaluations d'adoption par les entreprises. Elle note que K-Perf a déjà été adopté par KEPCO, le Korea Financial Telecommunications and Clearings Institute (KFTC), Upstage et SK Telecom.[2][4][6] Les résultats de certification individuelle des produits dans le cadre de K-Perf TTA Verified sont distincts du budget d'investissement plus large du gouvernement sud-coréen de 425,6 milliards KRW pour les semi-conducteurs d'IA en 2027, annoncé séparément le 16 décembre 2026.[1]

## Texte d'avis non confirmé et divulgations détaillées des tests

Au 18 décembre 2026, le bulletin officiel autonome de la TTA sur K-Perf TTA Verified n'avait pas été récupéré publiquement ; cet aperçu s'appuie donc sur des comptes rendus concordants de la conférence, publiés par plusieurs médias coréens.[2][3][4] Les paramètres de test détaillés, les fiches de résultats complètes par modèle pour les 38 éléments, ainsi que les politiques de divulgation publique applicables aux futurs produits certifiés restent non confirmés.[2][5]

## Questions fréquentes

### Que certifie K-Perf TTA Verified ?

Il s'agit d'un service accrédité d'évaluation et de certification de la TTA qui teste les semi-conducteurs d'IA (NPU) sur 38 éléments de performance, de consommation et de précision, à l'aide de 12 modèles d'IA et de 9 types de charges de travail réelles, avec une conservation minimale de 99 % de la précision. [2][3]

### Quels produits de semi-conducteurs d'IA nationaux ont été vérifiés au lancement ?

La TTA a publié les résultats de vérification du Rebel Server de Rebellions et du serveur basé sur le RNGD de FuriosaAI, qui ont tous deux réussi les 12 scénarios de test obligatoires sans erreur, quel que soit le niveau de concurrence. [2][5]

### Où les entreprises peuvent-elles utiliser les certificats K-Perf TTA Verified ?

Les résultats sont destinés à la désignation de produits innovants dans les marchés publics, à la validation de la R&D et des projets de démonstration gouvernementaux (IITP et NIPA), ainsi qu'aux examens d'adoption par les entreprises. [2][4]

### Quel est le lien entre K-Perf TTA Verified et le budget de 425,6 milliards KRW pour les puces d'IA en 2027 ?

K-Perf TTA Verified est un service spécifique d'évaluation et de certification des performances exploité par la TTA, distinct du plan national plus large d'investissement dans les semi-conducteurs d'IA de 425,6 milliards KRW pour 2027, annoncé le 16 décembre 2026. [1][2]

## Phrases citables

- La TTA a officiellement lancé K-Perf TTA Verified en décembre 2026 lors de la conférence sur les technologies futures des semi-conducteurs d'IA de Séoul, sur la base du cadre de référence K-Perf de décembre 2025. [2][3][4]
- Le service évalue 38 éléments couvrant la performance, l'efficacité énergétique et la précision, sur 12 modèles d'IA (dont VLM et IA agentique) et 9 types de charges de travail de service, avec une exigence de conservation d'au moins 99 % de la précision. [2][5]
- Les premiers résultats publiés concernent le Rebel Server de Rebellions et le serveur basé sur le RNGD de FuriosaAI, qui ont réussi 12 scénarios obligatoires ; la TTA prévoit de finaliser une spécification des puces d'IA pour la périphérie au premier trimestre 2027. [2][5][6]
- Les certificats K-Perf TTA Verified servent aux marchés publics, à la vérification de la R&D IITP/NIPA et aux évaluations par les entreprises, distincts du budget gouvernemental plus large de 425,6 milliards KRW pour les semi-conducteurs d'IA en 2027. [1][2][4]

## Chronologie

- 2025-12: Le gouvernement sud-coréen et des entreprises de la demande et de l'offre de semi-conducteurs d'IA établissent conjointement la norme de référence K-Perf. [2]
- 2026-06: La TTA mène le premier pilote de vérification K-Perf sur quatre modèles d'IA. [2]
- 2026-12-16: La TTA présente K-Perf TTA Verified et les premiers résultats de vérification des Rebellions et de FuriosaAI à Séoul ; le gouvernement annonce le budget d'investissement de 425,6 milliards KRW pour les puces d'IA en 2027. [1][2][5]

## Sources

1. Government to invest KRW 425.6 billion in AI semiconductors next year. Yonhap News Agency. publié 2026-12-16. https://www.yna.co.kr/view/AKR20261216042400017 (consulté 2026-12-18; tier 2: academic or news)
2. Verifying Rebellions and FuriosaAI performance: Domestic AI chip certification 'K-Perf' launches. Yonhap Infomax. publié 2026-12-16. https://news.einfomax.co.kr/news/articleView.html?idxno=4449881 (consulté 2026-12-18; tier 2: academic or news)
3. TTA launches domestic AI semiconductor performance evaluation certification service. DataNet. publié 2026-12-17. https://www.datanet.co.kr/news/articleView.html?idxno=301405 (consulté 2026-12-18; tier 2: academic or news)
4. TTA begins domestic AI semiconductor performance certification to support public market entry. ETNews. publié 2026-12-17. https://m.etnews.com/20261217000223 (consulté 2026-12-18; tier 2: academic or news)
5. TTA officially initiates domestic AI semiconductor certification 'K-Perf'. DigitalToday. publié 2026-12-17. https://www.digitaltoday.co.kr/news/articleView.html?idxno=723285 (consulté 2026-12-18; tier 2: academic or news)
6. TTA launches domestic AI semiconductor performance certification service. IT Chosun. publié 2026-12-17. https://it.chosun.com/news/articleView.html?idxno=3000000003591 (consulté 2026-12-18; tier 2: academic or news)

## Citer cette page

Mimirwiki. "K-Perf TTA Verified." Version 2d344be3, 2026-12-18. https://mimirwiki.com/fr/wiki/k-perf-tta-verified
---

Canonical page: [https://mimirwiki.com/fr/wiki/k-perf-tta-verified](https://mimirwiki.com/fr/wiki/k-perf-tta-verified)
