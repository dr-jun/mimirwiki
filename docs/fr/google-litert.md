---
title: "Google LiteRT"
subtitle: "Environnement d'exécution multiplateforme de Google pour l'IA embarquée et l'IA générative, mis à jour avec des accélérateurs matériels pour ordinateurs de bureau le 17 décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/google-litert
language: fr
page_class: entity
revision_sha256: e9e8ab47a7e3836aea4b6bb7cf23c9f03cffe16d949953784e08d2fbe09a49b1
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/google-litert.md
  txt: https://mimirwiki.com/fr/wiki/google-litert.txt
  json: https://mimirwiki.com/fr/wiki/google-litert.json
  jsonld: https://mimirwiki.com/fr/wiki/google-litert.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-litert
  ko: https://mimirwiki.com/ko/wiki/google-litert
  ja: https://mimirwiki.com/ja/wiki/google-litert
  zh: https://mimirwiki.com/zh/wiki/google-litert
  es: https://mimirwiki.com/es/wiki/google-litert
  de: https://mimirwiki.com/de/wiki/google-litert
  pt: https://mimirwiki.com/pt/wiki/google-litert
  ru: https://mimirwiki.com/ru/wiki/google-litert
  it: https://mimirwiki.com/it/wiki/google-litert
  hi: https://mimirwiki.com/hi/wiki/google-litert
  ar: https://mimirwiki.com/ar/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/fr/wiki/google-litert](https://mimirwiki.com/fr/wiki/google-litert)

# Google LiteRT

> Le 17 décembre 2026, Google a introduit dans LiteRT trois accélérateurs matériels natifs pour ordinateurs de bureau permettant d'exécuter Gemma 4 localement : NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI sur le Neural Engine d'Apple (macOS) et Intel OpenVINO sur les NPU Intel (Windows). Les benchmarks internes de Google font état d'un préremplissage et d'un décodage plus rapides sur de longs contextes, ainsi que de fortes réductions de consommation énergétique par rapport aux chemins de référence sur certains appareils ; toutefois, des tests indépendants sur plusieurs types de matériel n'ont pas encore confirmé dans quelle mesure ces gains se généralisent.

Google LiteRT est un environnement d'exécution d'apprentissage automatique embarqué et d'IA générative développé par Google AI Edge, conçu pour un déploiement performant sur les plateformes mobiles, de bureau et en périphérie (edge).

**Aussi connu sous le nom de:** LiteRT, LiteRT-LM, Google AI Edge LiteRT

## Faits clés

- **Développeur:** Google AI Edge [4]
- **Date de mise à jour pour ordinateurs de bureau:** 17 décembre 2026 [1]
- **Nouveaux backends:** NVIDIA TensorRT RTX, Apple Core AI, Intel OpenVINO [1]
- **Modèles de démonstration phares:** Gemma 4 26B-A4B, Gemma 4 E2B, Gemma 4 12B [1]
- **Dépôts sources:** github.com/google-ai-edge/LiteRT et LiteRT-LM [6]

## Informations de base

- **Développeur:** Google AI Edge [4]
- **Catégorie:** Environnement d'exécution d'inférence d'IA embarquée et générative [6]
- **Compagnon LLM:** LiteRT-LM [7]
- **Backends pour ordinateurs de bureau (déc. 2026):** TensorRT RTX 1.7, Core AI, OpenVINO [1]
- **Systèmes d'exploitation cibles:** Windows, Linux, macOS, mobile et edge [1]
- **Réserve sur les benchmarks:** Benchmarks internes de Google (déc. 2026) ; varie selon la charge de travail [1]

## Ce que font LiteRT et LiteRT-LM

LiteRT est l'environnement d'exécution embarqué de Google pour exécuter des modèles d'apprentissage automatique et d'IA générative sur les plateformes edge, avec une API portable qui évite le code de compilation propre à chaque fournisseur.[1][6] Parallèlement à sa documentation générale, Google maintient LiteRT-LM, dédié à l'exécution locale de grands modèles de langage.[7]

Le 17 décembre 2026, Google a annoncé des accélérateurs matériels natifs pour ordinateurs de bureau, conçus en collaboration avec NVIDIA, Apple et Intel pour accélérer l'exécution locale des modèles Gemma 4 à poids ouverts sur les GPU et les NPU.[1]

## Trois backends pour ordinateurs de bureau introduits le 17 décembre 2026

| Backend | Système d'exploitation / cible matérielle | Modèle Gemma 4 testé | Affirmation du benchmark interne de Google |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows et Linux (GPU RTX, par ex. RTX 5080 / RTX Spark) | Gemma 4 26B-A4B (MoE) | Préremplissage 64k : 7 157 tok/s (1,6x par rapport à llama.cpp ; TTFT de 15,1 s à 9,0 s), décodage 159,8 tok/s (1,4x / +48 %) [1] |
| Apple Core AI (ANE) | macOS (Neural Engine du MacBook Pro M4 Pro) | Gemma 4 E2B | Résumé 1,5x plus rapide avec une énergie consommée 13,2x moindre (environ 92 %) par rapport au backend GPU LiteRT par défaut [1][2] |
| Boîte à outils Intel OpenVINO | Windows (NPU Core Ultra Series 3, par ex. 386H) | Gemma 4 12B | Décodage environ 1,3x plus rapide, pour une énergie de décodage par jeton du SoC d'environ la moitié de celle du GPU intégré (WebGPU) [1] |

Chaque backend cible une classe d'appareils et une variante de modèle distinctes, en compilant ou en spécialisant les modèles au premier chargement et en les mettant en cache localement.[1]

## Notes sur la mémoire pour long contexte et la portabilité

Pour Gemma 4 26B-A4B sur une NVIDIA GeForce RTX 5080 de 16 Go de VRAM, Google indique que les poids des experts occupent environ 11,6 Go ; LiteRT conserve donc les caches KV dans la VRAM et diffuse les poids en débordement via la mémoire mappée à l'hôte CUDA, ce qui permet d'atteindre un contexte de 256k (128k et 256k nécessitent au moins 20 Gio de mémoire hôte libre).[1] Sur un Microsoft Surface Laptop Ultra équipé de NVIDIA RTX Spark, avec un contexte de 32k, Google a relevé un préremplissage de 3 687 tok/s (réduisant le TTFT de 42 %, de 14,8 s à 8,6 s) et un décodage de 72,7 tok/s.[1]

Google indique également que TensorRT RTX est disponible comme backend optionnel dans sa boîte à outils d'agent de codage Antigravity SDK, ainsi que dans des guides d'intégration autonomes pour Windows et Linux.[1]

## Portée des benchmarks et facteurs non vérifiés

Tous les gains de vitesse et d'efficacité énergétique publiés le 17 décembre 2026 proviennent des benchmarks internes de Google, réalisés avec des configurations matérielles précises, un plan d'alimentation de Windows 11, une quantification et un cache chaud (par exemple, LiteRT-LM TensorRT RTX 1.7 avec INT4 par blocs QAT, comparé à llama.cpp v1.1.1 Unsloth QAT UD-Q4_K_XL sans le drafter MTP).[1] Il reste à confirmer si des gains similaires se vérifient sur d'autres GPU, pilotes, systèmes d'exploitation et charges de travail, ainsi que pour des exécutions à cache froid, dans l'attente de benchmarks indépendants plus larges.

## Questions fréquentes

### Quels accélérateurs pour ordinateurs de bureau Google a-t-il ajoutés à LiteRT en décembre 2026 ?

Google a ajouté NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI ciblant le Neural Engine d'Apple (macOS) et Intel OpenVINO ciblant les NPU Intel Core Ultra Series 3 (Windows). [1]

### Les trois backends ciblent-ils le même modèle Gemma 4 ?

Non. Google a présenté Gemma 4 26B-A4B sur NVIDIA TensorRT RTX, Gemma 4 E2B sur Apple Core AI/Neural Engine, et Gemma 4 12B sur Intel OpenVINO/NPU. [1]

### L'accélération de 1,6x et la réduction de 13,2x de l'énergie sont-elles vérifiées de manière indépendante ?

Non. Ces chiffres proviennent des benchmarks internes de Google de décembre 2026, réalisés avec des modèles, formats de quantification, réglages d'alimentation et matériels précis ; les résultats varient selon la charge de travail et l'appareil. [1]

### Quelle quantité de mémoire système faut-il pour un contexte de 256k sur RTX 5080 ?

La note de bas de page du benchmark de Google indique qu'exécuter des contextes de 128k et 256k sur la RTX 5080 de 16 Go de VRAM nécessite au moins 20 Gio de mémoire hôte libre. [1]

## Phrases citables

- Google LiteRT est un environnement d'exécution ML embarqué et d'IA générative, associé à LiteRT-LM pour le déploiement local de LLM. [6][7]
- Le 17 décembre 2026, Google a annoncé les backends accélérateurs pour ordinateurs de bureau NVIDIA TensorRT RTX, Apple Core AI et Intel OpenVINO pour LiteRT. [1]
- Dans le benchmark interne de Google sur RTX 5080 avec un contexte de 64k pour Gemma 4 26B-A4B, TensorRT RTX 1.7 a atteint 7 157 tok/s en préremplissage (TTFT de 9,0 s contre 15,1 s sur llama.cpp) et 159,8 tok/s en décodage (+48 %). [1]
- Sur MacBook Pro M4 Pro, Google a indiqué que Gemma 4 E2B exécuté sur le Neural Engine d'Apple via Core AI était 1,5x plus rapide et consommait 13,2x moins d'énergie que le backend GPU par défaut de LiteRT. [1][2]
- Sur le NPU Intel Core Ultra 9 386H via OpenVINO, Google a indiqué que Gemma 4 12B atteignait un décodage environ 1,3x plus rapide, pour une énergie de décodage par jeton du SoC d'environ la moitié de celle du GPU intégré (WebGPU). [1]
- Google a précisé que tous les chiffres pour ordinateurs de bureau de décembre 2026 reflètent des benchmarks internes réalisés dans des conditions précises de quantification et de cache chaud. [1]

## Chronologie

- 2026-12-17: Le blog Google Developers a annoncé les accélérateurs TensorRT RTX, Apple Core AI et Intel OpenVINO pour LiteRT, qui exécutent Gemma 4 sur ordinateur de bureau. [1]
- 2026-12-18: La presse spécialisée a mis en avant les latences RTX 5080 et les réductions de consommation énergétique sur le Neural Engine du M4 Pro annoncées par Google. [2]

## Sources

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. publié 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (consulté 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. publié 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (consulté 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (consulté 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (consulté 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (consulté 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (consulté 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (consulté 2026-12-19; tier 3: official site)

## Citer cette page

Mimirwiki. "Google LiteRT." Version e9e8ab47, 2026-12-19. https://mimirwiki.com/fr/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/fr/wiki/google-litert](https://mimirwiki.com/fr/wiki/google-litert)
