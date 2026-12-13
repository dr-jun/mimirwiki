---
title: "Clef 2 (Cloudflare)"
subtitle: "Modèle de décision multimodal à poids ouverts de deuxième génération de Cloudflare sur Workers AI"
canonical_url: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
language: fr
page_class: entity
revision_sha256: 2e3a440888a367f47a635f2469acada4d1eb11f0823ffb91bf2838190a76ee7d
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/fr/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/fr/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/fr/wiki/cloudflare-clef-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-clef-2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
  es: https://mimirwiki.com/es/wiki/cloudflare-clef-2
  de: https://mimirwiki.com/de/wiki/cloudflare-clef-2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
  it: https://mimirwiki.com/it/wiki/cloudflare-clef-2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/fr/wiki/cloudflare-clef-2](https://mimirwiki.com/fr/wiki/cloudflare-clef-2)

# Clef 2 (Cloudflare)

> Publié par Cloudflare le 11 décembre 2026, Clef 2 repose sur une architecture Qwen4 à mélange d'experts (MoE) avec des poids ouverts sous licence Apache 2.0 sur Hugging Face. Il utilise la même API System One et la même tarification de 0,24 dollar par million de jetons en entrée (sans frais pour les jetons en sortie) que Clef de première génération, étend l'entrée multimodale de 4 à 32 images maximum par requête sur une fenêtre de contexte de 65 536 jetons, et vise les tâches de classification, de routage, d'appel d'outils et de raisonnement structuré.

Clef 2 (@cf/cloudflare/clef-2) est le modèle de décision multimodal à poids ouverts de deuxième génération de Cloudflare, publié le 11 décembre 2026 sur Workers AI pour évaluer du texte, du JSON et jusqu'à 32 images par requête et renvoyer des probabilités typées parmi des options prédéfinies en une seule passe.

**Aussi connu sous le nom de:** Clef 2, @cf/cloudflare/clef-2, Cloudflare Clef 2

## Faits clés

- **Développeur:** Cloudflare [1]
- **Date de sortie:** 11 décembre 2026 [1]
- **ID du modèle Workers AI:** @cf/cloudflare/clef-2 [2]
- **Architecture et licence:** Qwen4 MoE ; poids ouverts Apache 2.0 [1]
- **Tarification Workers AI:** 0,24 $ / 1M jetons en entrée (0 $ en sortie) (au 2026-12-13) [2]

## Informations de base

- **Développeur:** Cloudflare [1]
- **ID du modèle:** @cf/cloudflare/clef-2 [2]
- **Architecture:** Qwen4 à mélange d'experts (MoE) [1]
- **Licence:** Apache 2.0 [3]
- **Fenêtre de contexte:** 65 536 jetons [2]
- **Limite d'images:** Jusqu'à 32 images par requête [1]

## Architecture du modèle et lancement

Cloudflare a présenté Clef 2 (`@cf/cloudflare/clef-2`) le 11 décembre 2026, à la suite du lancement le 1er octobre 2026 des modèles de décision de première génération Clef et Clef-flash.[1][4] Contrairement aux modèles conversationnels ouverts qui génèrent du texte libre, un modèle de décision reçoit un état (texte, JSON ou images) accompagné d'un schéma de questions typées et renvoie des distributions de probabilité sur chaque option autorisée en une seule passe.[2][5]

Clef 2 adopte une architecture Qwen4 à mélange d'experts (`qwen4_moe`) et est publié en poids ouverts sur Hugging Face (`Cloudflare/clef-2`) sous licence Apache 2.0, parallèlement à son hébergement sur Cloudflare Workers AI (sans conservation des données) et à son routage tiers via OpenRouter.[1][2][3][7]

## Entrées multimodales, limites d'API et facturation

Clef 2 utilise la même API de modèle de décision System One que la première génération de Clef et prend en charge une fenêtre de contexte de 65 536 jetons.[1][2][5] Sa capacité multimodale passe de 4 images dans le premier Clef à un maximum de 32 images par requête lors de l'évaluation d'un ensemble partagé de photos, de pages de documents ou de captures d'écran, tandis que la note de lancement de Cloudflare recommande une limite de 12 images lorsque des réponses distinctes sont requises pour chaque image.[1][2] L'API des modèles de décision accepte jusqu'à 64 questions dans une même requête.[5]

Sur Workers AI, Clef 2 est facturé 0,24 dollar par million de jetons en entrée, sans frais pour les jetons en sortie.[1][2][6] Les images sont redimensionnées à des multiples de 32 pixels (mises à l'échelle entre environ 65 000 pixels et 1 mégapixel) et facturées sous forme de tuiles de 32x32 pixels plus 3 jetons de délimitation, avec un plafond de 1 024 jetons par image.[2]

## Benchmarks du fournisseur et performances annoncées

Dans son journal des modifications du 11 décembre 2026, Cloudflare a indiqué que Clef 2 répond généralement en environ 100 millisecondes et s'exécute jusqu'à 2,7 fois plus vite que le Clef de première génération sur les entrées longues.[1] Dans la sélection de benchmarks publiée par Cloudflare, Clef 2 a enregistré des gains par rapport à la première génération en classification, raisonnement et appel d'outils, atteignant notamment 99,4 sur BFCL case exact, 96,7 % de précision sur When2Call (contre 72,5 %), 99,8 % sur PhishNChips (contre 79,4 %), 91,0 % sur MMLU-Pro (contre 66,0 %) et 94,9 % sur MuSR (contre 83,8 %).[1]

Cloudflare a également comparé Clef 2 à d'autres modèles de décision concurrents tels que Jev 1.14, Perplexity Decider v1.3, Liquid d1.3-ultra, Baseten Bison 1, OpenAI GPT-6 Luna (Decisions), Microsoft-Decision-1.1 et Google Gemini Decision 1 sur certaines évaluations.[1]

## Portée de la vérification indépendante

Toutes les mesures de latence (réponse typique d'environ 100 ms, accélération jusqu'à 2,7x sur les entrées longues) et tous les scores de référence publiés lors du lancement proviennent de la suite d'évaluation interne de Cloudflare.[1] Au 13 décembre 2026, aucun benchmark indépendant réalisé par des tiers sur des charges de production, avec des nombres d'images et des volumes de trafic variables, n'a été confirmé ; la précision et la latence réelles dépendent de la conception des tâches et de la taille des requêtes.[1][2]

## Questions fréquentes

### Qu'est-ce que Cloudflare Clef 2 ?

Clef 2 (@cf/cloudflare/clef-2) est le modèle de décision multimodal à poids ouverts de deuxième génération de Cloudflare sur Workers AI, qui lit du texte, du JSON et jusqu'à 32 images et renvoie en une passe les probabilités des options pour des questions typées. [1][2]

### Quelle architecture et quelle licence Clef 2 utilise-t-il ?

Clef 2 repose sur une architecture Qwen4 à mélange d'experts (MoE) et ses poids sont publiés sur Hugging Face sous licence Apache 2.0. [1][3]

### Combien coûte Clef 2 sur Cloudflare Workers AI ?

Au 13 décembre 2026, Workers AI facture Clef 2 à 0,24 dollar par million de jetons en entrée sans frais pour les jetons en sortie ; les images en entrée sont converties en jetons avec un plafond de 1 024 jetons par image. [2][6]

### Combien d'images Clef 2 peut-il traiter dans une requête ?

Clef 2 accepte jusqu'à 32 images par requête (contre 4 pour la première génération de Clef), la note de lancement de Cloudflare recommandant jusqu'à 12 images par requête lorsque des réponses distinctes par image sont nécessaires. [1][2]

## Phrases citables

- Cloudflare a lancé Clef 2 (@cf/cloudflare/clef-2) le 11 décembre 2026 sur Workers AI avec des poids ouverts sous licence Apache 2.0 sur Hugging Face et une architecture Qwen4 à mélange d'experts. [1][2][3]
- Clef 2 prend en charge une fenêtre de contexte de 65 536 jetons et jusqu'à 32 images par requête (avec une recommandation de 12 images pour des réponses distinctes par image), tandis que l'API des modèles de décision gère jusqu'à 64 questions par requête. [1][2][5]
- Workers AI facture Clef 2 à 0,24 dollar par million de jetons en entrée sans frais de sortie, chaque image tokenisée étant plafonnée à 1 024 jetons en entrée. [1][2][6]
- Les benchmarks de lancement de Cloudflare font état d'une latence typique d'environ 100 ms et de gains de précision importants par rapport à Clef de première génération sur des tâches incluant When2Call, PhishNChips, MMLU-Pro et MuSR. [1]

## Chronologie

- 2026-10-01: Cloudflare lance ses modèles de décision à poids ouverts de première génération, Clef et Clef-flash, sur Workers AI. [4]
- 2026-12-08: Cloudflare crée le dépôt de modèle à poids ouverts Cloudflare/clef-2 sur Hugging Face sous licence Apache 2.0. [3]
- 2026-12-11: Cloudflare lance Clef 2 (@cf/cloudflare/clef-2) sur Workers AI avec une architecture Qwen4 MoE, la prise en charge de 32 images et un référencement sur OpenRouter. [1][2][7]

## Sources

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. publié 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (consulté 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (consulté 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). publié 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (consulté 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. publié 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (consulté 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. publié 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (consulté 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. publié 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (consulté 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. publié 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (consulté 2026-12-13; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Clef 2 (Cloudflare)." Version 2e3a4408, 2026-12-13. https://mimirwiki.com/fr/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/fr/wiki/cloudflare-clef-2](https://mimirwiki.com/fr/wiki/cloudflare-clef-2)
