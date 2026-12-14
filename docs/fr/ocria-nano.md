---
title: "OCRia-nano"
subtitle: "Famille de modèles ouverts optimisés pour CPU de reconnaissance optique de caractères et d'analyse de mise en page développée par LlamaIndex pour LiteParse"
canonical_url: https://mimirwiki.com/fr/wiki/ocria-nano
language: fr
page_class: entity
revision_sha256: b61a8bd8eb46e33fbf670ef695b9d27b50689b32646ea69659d1e6bb4d9a50c0
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/ocria-nano.md
  txt: https://mimirwiki.com/fr/wiki/ocria-nano.txt
  json: https://mimirwiki.com/fr/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/fr/wiki/ocria-nano.jsonld
translations:
  en: https://mimirwiki.com/wiki/ocria-nano
  ko: https://mimirwiki.com/ko/wiki/ocria-nano
  ja: https://mimirwiki.com/ja/wiki/ocria-nano
  zh: https://mimirwiki.com/zh/wiki/ocria-nano
  es: https://mimirwiki.com/es/wiki/ocria-nano
  de: https://mimirwiki.com/de/wiki/ocria-nano
  pt: https://mimirwiki.com/pt/wiki/ocria-nano
  ru: https://mimirwiki.com/ru/wiki/ocria-nano
  it: https://mimirwiki.com/it/wiki/ocria-nano
  hi: https://mimirwiki.com/hi/wiki/ocria-nano
  ar: https://mimirwiki.com/ar/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/fr/wiki/ocria-nano](https://mimirwiki.com/fr/wiki/ocria-nano)

# OCRia-nano

> À la suite de l'article OCRia-nano-1 de 8,1 millions de paramètres publié le 23 novembre 2026, LlamaIndex a lancé OCRia-nano-1.5 le 10 décembre 2026. Le pipeline 1.5 totalise 32 millions de paramètres avec des modèles reconstruits pour la détection de texte, la reconnaissance et la mise en page, atteignant 26 pages par seconde lors du test de référence CPU à 16 cœurs de LlamaIndex, avec des poids ouverts distribués sur Hugging Face sous une licence OpenRAIL modifiée.

OCRia-nano est une famille de modèles de reconnaissance et d'analyse de documents basée sur CPU, développée par LlamaIndex pour son analyseur local open source LiteParse, extrayant texte, tableaux et ordre de lecture de documents numérisés et natifs sans nécessiter de GPU serveur.

**Aussi connu sous le nom de:** OCRia-nano-1.5, OCRia-nano-1

## Faits clés

- **Développeur:** LlamaIndex [1]
- **Dernière version:** OCRia-nano-1.5 (10 décembre 2026) [1]
- **Taille du pipeline (1.5):** 32 millions de paramètres (contre 8,1M en v1) [1]
- **Vitesse CPU annoncée:** 26 pages/s sur CPU 16 cœurs (test du développeur) [1]
- **Licence:** Licence OpenRAIL modifiée [4]

## Informations de base

- **Famille de modèles:** OCRia-nano [3]
- **Développeur:** LlamaIndex [1]
- **Environnement cible:** CPU local (LiteParse) [5]
- **Date de sortie v1.5:** 10 décembre 2026 [1]
- **Paramètres v1.5:** 32 millions au total [1]
- **Licence des poids:** OpenRAIL modifiée [4]

## Objectif et rôle au sein de LiteParse

OCRia-nano est la famille de modèles légers d'analyse de documents orientée CPU de LlamaIndex, conçue pour fonctionner localement dans LiteParse et distincte des modèles GPU de niveau serveur tels qu'OCRia-1.5.[1][2][5] Plutôt que de faire passer chaque page dans un grand modèle vision-langage sur GPU, LiteParse extrait le texte et la géométrie PDF natifs lorsqu'ils sont disponibles et fait appel aux modèles OCRia-nano pour la reconnaissance optique de caractères (OCR), la structure des tableaux et l'ordre de lecture des documents.[5][7]

Les développeurs peuvent appeler OCRia-nano directement via les guides LiteParse et les options en ligne de commande documentées dans la référence CLI de LiteParse.[2][6]

## Évolution d'OCRia-nano-1 vers OCRia-nano-1.5

Le 23 novembre 2026, les chercheurs de LlamaIndex Logan Markewich et Simon Suo ont publié la prépublication d'OCRia-nano-1 sur arXiv, décrivant un pipeline d'analyse CPU de 8,1 millions de paramètres combinant l'extraction spatiale de LiteParse avec un modèle conjoint de reconstruction de tableaux et de mise en page (LayoutNet), rapportant 27,8 pages par seconde sur 16 vCPU et un score de 59,2 sur ParseBench-2.[7]

Le 10 décembre 2026, LlamaIndex a publié OCRia-nano-1.5, reconstruisant les architectures des modèles, renforçant la détection et la reconnaissance de texte, et élargissant l'entraînement à des types de documents plus variés.[1] Le pipeline de reconnaissance documentaire 1.5 totalise 32 millions de paramètres et gère le texte, les tableaux et la mise en page dans les documents numérisés.[1][2]

## Conditions de test du fournisseur et licence

Dans son billet de lancement du 10 décembre 2026, LlamaIndex a rapporté un débit de 26 pages par seconde pour OCRia-nano-1.5 dans son environnement de test CPU à 16 cœurs.[1] Ce chiffre reflète la configuration de test du développeur sur une machine CPU à 16 cœurs plutôt qu'une vitesse garantie sur tous les processeurs grand public ou serveurs.[1]

Les poids du modèle sont hébergés sur Hugging Face (`llamaindex/OCRia-nano`, mis à jour le 10 décembre 2026) sous une licence OpenRAIL modifiée fournie dans le fichier `LICENSE` du dépôt.[3][4]

## Reproductibilité multilingue et multi-matérielle non confirmée

Au 14 décembre 2026, il n'a pas été vérifié par des tests indépendants de tiers si OCRia-nano-1.5 reproduit le débit de 26 pages par seconde et la précision annoncés par le fournisseur sur des types de documents variés, des langues autres que l'anglais, des numérisations bruitées et différentes architectures CPU.[1][3]

## Questions fréquentes

### Quels éléments de document OCRia-nano-1.5 traite-t-il ?

OCRia-nano-1.5 est un pipeline CPU de 32 millions de paramètres pour LiteParse qui extrait le texte, les tableaux ainsi que la mise en page et l'ordre de lecture de documents numérisés et natifs. [1][2][5]

### Dans quelles conditions la vitesse de 26 pages par seconde a-t-elle été mesurée ?

LlamaIndex a rapporté 26 pages par seconde pour OCRia-nano-1.5 lors de son propre test de référence sur CPU à 16 cœurs annoncé le 10 décembre 2026. [1]

### En quoi OCRia-nano-1.5 diffère-t-il d'OCRia-nano-1 ?

OCRia-nano-1 (article arXiv du 23 novembre 2026) utilisait un pipeline de 8,1 millions de paramètres, tandis qu'OCRia-nano-1.5 (10 décembre 2026) a reconstruit l'architecture à 32 millions de paramètres avec une détection et une reconnaissance de texte renforcées. [1][7]

### Quelle licence s'applique aux poids du modèle OCRia-nano ?

Les poids publics du modèle sur Hugging Face (llamaindex/OCRia-nano) sont distribués sous une licence OpenRAIL modifiée. [3][4]

## Phrases citables

- LlamaIndex a publié OCRia-nano-1.5 le 10 décembre 2026 en tant que pipeline d'OCR et d'analyse de mise en page sur CPU de 32 millions de paramètres pour LiteParse. [1][2][5]
- LlamaIndex a rapporté qu'OCRia-nano-1.5 traite 26 pages par seconde dans son test de référence sur CPU à 16 cœurs. [1]
- L'article arXiv précédent sur OCRia-nano-1 (23 novembre 2026) présentait un pipeline d'analyse sur CPU de 8,1 millions de paramètres combinant LiteParse et LayoutNet. [7]
- Les poids publics d'OCRia-nano hébergés sur Hugging Face (llamaindex/OCRia-nano) sont régis par une licence OpenRAIL modifiée. [3][4]

## Chronologie

- 2026-11-23: Les chercheurs de LlamaIndex publient l'article arXiv sur OCRia-nano-1 détaillant un pipeline d'analyse CPU de 8,1 millions de paramètres pour LiteParse. [7]
- 2026-12-10: LlamaIndex lance OCRia-nano-1.5 (32M paramètres, 26 pages/s sur CPU 16 cœurs) et met à jour le dépôt de modèles sur Hugging Face. [1][3]

## Sources

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. publié 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (consulté 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (consulté 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). publié 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (consulté 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (consulté 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (consulté 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (consulté 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. publié 2026-11-23. https://arxiv.org/abs/2611.38018 (consulté 2026-12-14; tier 2: academic or news)

## Citer cette page

Mimirwiki. "OCRia-nano." Version b61a8bd8, 2026-12-14. https://mimirwiki.com/fr/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/fr/wiki/ocria-nano](https://mimirwiki.com/fr/wiki/ocria-nano)
