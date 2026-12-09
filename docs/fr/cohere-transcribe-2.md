---
title: "Cohere Transcribe 2"
subtitle: "Famille de modèles de reconnaissance automatique de la parole de Cohere, à poids ouverts sous licence Apache 2.0 et avec horodatage au niveau du mot"
canonical_url: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
language: fr
page_class: entity
revision_sha256: 085938e4b33d61e807bc64da8ac4df5ec5d48450bfa4bde65f7e43b0f7692e99
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/fr/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/fr/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/fr/wiki/cohere-transcribe-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cohere-transcribe-2
  ko: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
  ja: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
  zh: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
  es: https://mimirwiki.com/es/wiki/cohere-transcribe-2
  de: https://mimirwiki.com/de/wiki/cohere-transcribe-2
  pt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
  ru: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
  it: https://mimirwiki.com/it/wiki/cohere-transcribe-2
  hi: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
  ar: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/fr/wiki/cohere-transcribe-2](https://mimirwiki.com/fr/wiki/cohere-transcribe-2)

# Cohere Transcribe 2

> Publiée le 7 décembre 2026 sous licence Apache 2.0, la famille de modèles de reconnaissance de la parole Cohere Transcribe 2 comprend cohere-transcribe-2.0 (2 milliards de paramètres) et cohere-transcribe-2.0-nano (450 millions). Les deux modèles transcrivent 14 langues, dont le coréen, produisent des horodatages par mot à une résolution de 10 ms lors du même passage dans l’encodeur et proposent des modes de transcription mot à mot ou épurée. Cohere indique un taux d’erreur sur les mots (WER) en anglais de 4,39 % pour le modèle de base et de 5,22 % pour Nano.

Cohere Transcribe 2 est une famille de modèles de reconnaissance automatique de la parole (ASR) à poids ouverts, publiée par Cohere le 7 décembre 2026 sous licence Apache 2.0. Elle comprend un modèle de base à 2 milliards de paramètres (cohere-transcribe-2.0) et un modèle compact à 450 millions de paramètres (cohere-transcribe-2.0-nano). Les deux modèles prennent en charge 14 langues, dont le coréen, et proposent la détection automatique de la langue et l’horodatage au niveau du mot.

**Aussi connu sous le nom de:** cohere-transcribe-2.0, Cohere Transcribe 2 Nano, cohere-transcribe-2.0-nano

## Faits clés

- **Date de publication:** 2026-12-07 [1]
- **Taille des modèles:** 2 milliards de paramètres (base) et 450 millions (Nano) [3]
- **Licence:** Apache 2.0 [3]
- **Langues prises en charge:** 14 langues (dont le coréen) [3]
- **WER en anglais annoncé:** 4,39 % (2 milliards) / 5,22 % (Nano) [1]

## Informations de base

- **Développeur:** Cohere / Cohere Labs [5]
- **Date de publication:** 2026-12-07 [1]
- **Identifiants des modèles:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **Nombre de paramètres:** 2 milliards (base) et 450 millions (Nano, environ 0,5 milliard dans le résumé de l’article) [3]
- **Licence:** Apache 2.0 (poids ouverts et accès par API) [3]
- **Langues:** 14 langues (EN, KO, JA, ZH, AR, ainsi que 9 langues européennes et vietnamien au total) [3]
- **Résolution de l’horodatage:** 10 ms au niveau du mot (sans module d’alignement distinct) [7]
- **Taille maximale des fichiers pour l’API:** 25 Mo (FLAC, MP3, MPEG, MPGA, OGG, WAV) [3]

## Modèles et licence de Cohere Transcribe 2

Cohere a publié Cohere Transcribe 2 le 7 décembre 2026. Les poids sont disponibles sur Hugging Face sous licence Apache 2.0. Cohere propose également un accès hébergé via le point de terminaison Audio Transcriptions de son API et des déploiements dédiés dans Model Vault.[1][3][4][5][6] Les deux modèles de la famille reçoivent de l’audio en entrée, produisent du texte en sortie et utilisent le même schéma d’API. `cohere-transcribe-2.0` (2 milliards de paramètres) est conçu pour transcrire avec une grande précision les réunions et les contenus multimédias, ainsi que les enregistrements réalisés en milieu bruyant ou avec un microphone éloigné. `cohere-transcribe-2.0-nano` (450 millions de paramètres, arrondis à 0,5 milliard dans le résumé de l’article technique) vise les ordinateurs portables, les téléphones, les appareils en périphérie du réseau et les traitements à haut débit.[2][3][7]

## Fonctionnalités, langues et limites de Cohere Transcribe 2

Cohere Transcribe 2 et Transcribe 2 Nano prennent en charge 14 langues : l’anglais, le français, l’allemand, l’italien, l’espagnol, le portugais, le grec, le néerlandais, le polonais, le chinois mandarin, le japonais, le coréen, le vietnamien et l’arabe.[3] L’API accepte les fichiers audio FLAC, MP3, MPEG, MPGA, OGG et WAV jusqu’à 25 Mo.[3]

Par rapport à `cohere-transcribe-03-2026`, le modèle de première génération, les nouveautés comprennent l’horodatage du début et de la fin de chaque mot à une résolution de 10 ms, produit directement lors du même passage dans l’encodeur sans module d’alignement distinct, ainsi que la détection automatique de la langue (`language=auto`). Deux modes de transcription sont proposés : `verbatim`, qui conserve les hésitations et autres disfluences, et `clean`, qui supprime les mots de remplissage.[2][7] Les têtes d’horodatage de l’encodeur permettent également d’effectuer un alignement forcé de manière autonome.[7] La documentation officielle de Cohere précise que les modèles Cohere Transcribe sont consacrés à la transcription de la parole en texte et ne proposent ni diarisation des locuteurs ni traduction de la parole.[3]

## Résultats d’évaluation et débit annoncés pour Cohere Transcribe 2

D’après le billet d’annonce du 7 décembre 2026 et le rapport technique de Cohere, `cohere-transcribe-2.0` a obtenu un taux d’erreur sur les mots (WER) moyen de 4,39 % sur sept jeux de données publics en anglais du classement Open ASR Leaderboard de Hugging Face. Cela représente une baisse de 1,87 point de pourcentage, soit 30 % d’erreurs en moins, par rapport à `cohere-transcribe-03-2026` (6,26 % de WER).[1][2] Pour `cohere-transcribe-2.0-nano`, Cohere indique un WER de 5,22 % en anglais, avec environ un quart du nombre de paramètres du modèle de base.[1][2]

Sur six langues européennes du classement Open ASR Leaderboard, Cohere indique un WER moyen de 2,55 % pour le modèle à 2 milliards de paramètres et de 3,77 % pour Nano. Sur les 14 langues évaluées dans FLEURS, le modèle à 2 milliards de paramètres affiche un WER moyen de 2,99 %.[1] Selon l’article technique de Cohere, le traitement de trames regroupées par l’encodeur dans vLLM permet d’atteindre un débit 4 à 7 fois supérieur à celui de modèles ASR ouverts concurrents qui prennent en charge l’horodatage au niveau du mot.[7] Les mesures d’évaluation variant d’une langue à l’autre, les taux d’erreur obtenus en anglais ne permettent pas d’estimer directement la précision de la transcription en coréen.[1][3]

## Aspects de Cohere Transcribe 2 restant à vérifier en décembre 2026

Au 8 décembre 2026, toutes les mesures publiées sur la précision, l’alignement forcé (FA-Bench) et le débit dans vLLM proviennent des documents de lancement et du rapport technique de Cohere.[1][7] Restent à confirmer la reproductibilité des résultats par des tiers indépendants, la précision de la transcription en coréen en conditions réelles de production avec différents microphones et dans différents domaines, ainsi que la latence de Transcribe 2 Nano mesurée directement sur des appareils grand public précis.[1][7]

## Questions fréquentes

### Quelle est la différence entre Cohere Transcribe 2 et Transcribe 2 Nano ?

Cohere Transcribe 2 (cohere-transcribe-2.0) compte 2 milliards de paramètres et vise une précision maximale (WER annoncé de 4,39 % en anglais). Transcribe 2 Nano (cohere-transcribe-2.0-nano) compte 450 millions de paramètres (WER annoncé de 5,22 % en anglais) et vise les ordinateurs portables, les téléphones, les appareils en périphérie du réseau et les traitements à gros volume. Les deux modèles prennent en charge les mêmes 14 langues et offrent les mêmes fonctions d’horodatage. [1][2][3]

### Cohere Transcribe 2 prend-il en charge le coréen et l’horodatage au niveau du mot ?

Oui. Le modèle à 2 milliards de paramètres et Nano prennent en charge 14 langues, dont le coréen, ainsi que la détection automatique de la langue. Ils produisent les horodatages de début et de fin de chaque mot à une résolution de 10 ms lors du même passage dans l’encodeur. [2][3][7]

### Cohere Transcribe 2 prend-il en charge la diarisation des locuteurs ou la traduction de la parole ?

Non. La documentation officielle de Cohere indique que ses modèles Transcribe sont dédiés à la reconnaissance automatique de la parole et ne proposent ni diarisation des locuteurs ni traduction de la parole. [3]

### Peut-on héberger soi-même Cohere Transcribe 2 sous une licence ouverte ?

Oui. Les poids de cohere-transcribe-2.0 et de cohere-transcribe-2.0-nano sont disponibles sur Hugging Face sous licence Apache 2.0. Les deux modèles peuvent être déployés avec vLLM et sont également accessibles via l’API hébergée de Cohere. [3][5][6][7]

## Phrases citables

- Le 7 décembre 2026, Cohere a publié cohere-transcribe-2.0 (2 milliards de paramètres) et cohere-transcribe-2.0-nano (450 millions de paramètres) sous licence Apache 2.0. [1][3][5][6]
- Les deux modèles Cohere Transcribe 2 prennent en charge 14 langues, dont le coréen, et proposent la détection automatique de la langue, des modes de transcription mot à mot et épurée, ainsi que l’horodatage au niveau du mot à une résolution de 10 ms. [2][3][7]
- Cohere annonce un WER moyen sur sept jeux de données en anglais de 4,39 % pour Transcribe 2 et de 5,22 % pour Transcribe 2 Nano, contre 6,26 % pour cohere-transcribe-03-2026. [1][2]
- L’article technique de Cohere fait état d’un débit dans vLLM 4 à 7 fois supérieur à celui de modèles ASR ouverts concurrents prenant en charge l’horodatage au niveau du mot. Il décrit également la possibilité d’effectuer un alignement forcé de manière autonome. [7]
- L’API Audio Transcriptions de Cohere accepte les fichiers FLAC, MP3, MPEG, MPGA, OGG et WAV jusqu’à 25 Mo. [3]

## Chronologie

- 2026-03-01: Cohere publie cohere-transcribe-03-2026, son modèle de reconnaissance de la parole de première génération à 2 milliards de paramètres. [3]
- 2026-07-01: Cohere publie cohere-transcribe-arabic-07-2026, une version du modèle de première génération adaptée à l’arabe par affinage (fine-tuning). [3]
- 2026-12-07: Cohere publie Cohere Transcribe 2 (2 milliards de paramètres) et Transcribe 2 Nano (450 millions) sous licence Apache 2.0. Les deux modèles proposent l’horodatage au niveau du mot et la détection automatique de la langue. Un rapport technique accompagne leur publication. [1][2][7]

## Sources

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. publié 2026-12-07. https://cohere.com/blog/transcribe-2 (consulté 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. publié 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (consulté 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. publié 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (consulté 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. publié 2026-12-07. https://docs.cohere.com/v2/docs/models (consulté 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). publié 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (consulté 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). publié 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (consulté 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. publié 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (consulté 2026-12-08; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Cohere Transcribe 2." Version 085938e4, 2026-12-08. https://mimirwiki.com/fr/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/fr/wiki/cohere-transcribe-2](https://mimirwiki.com/fr/wiki/cohere-transcribe-2)
