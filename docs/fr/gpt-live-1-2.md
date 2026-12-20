---
title: "GPT-Live-1.2"
subtitle: "Modèle vocal en temps réel d'OpenAI doté d'une vidéo full-duplex native et du partage d'écran en direct"
canonical_url: https://mimirwiki.com/fr/wiki/gpt-live-1-2
language: fr
page_class: entity
revision_sha256: 5c20824ae34c381a21587c5482ffe3ba9ad771be8ee7cb22ca92a3be13ff45c0
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/gpt-live-1-2.md
  txt: https://mimirwiki.com/fr/wiki/gpt-live-1-2.txt
  json: https://mimirwiki.com/fr/wiki/gpt-live-1-2.json
  jsonld: https://mimirwiki.com/fr/wiki/gpt-live-1-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-live-1-2
  ko: https://mimirwiki.com/ko/wiki/gpt-live-1-2
  ja: https://mimirwiki.com/ja/wiki/gpt-live-1-2
  zh: https://mimirwiki.com/zh/wiki/gpt-live-1-2
  es: https://mimirwiki.com/es/wiki/gpt-live-1-2
  de: https://mimirwiki.com/de/wiki/gpt-live-1-2
  pt: https://mimirwiki.com/pt/wiki/gpt-live-1-2
  ru: https://mimirwiki.com/ru/wiki/gpt-live-1-2
  it: https://mimirwiki.com/it/wiki/gpt-live-1-2
  hi: https://mimirwiki.com/hi/wiki/gpt-live-1-2
  ar: https://mimirwiki.com/ar/wiki/gpt-live-1-2
---

> Canonical page: [https://mimirwiki.com/fr/wiki/gpt-live-1-2](https://mimirwiki.com/fr/wiki/gpt-live-1-2)

# GPT-Live-1.2

> GPT-Live-1.2 est le modèle conversationnel en temps réel d'OpenAI, présenté le 18 décembre 2026, qui combine écoute et parole simultanées ainsi qu'une entrée vidéo en direct par caméra ou partage d'écran. Il alimente la voix de ChatGPT pour les formules payantes, Codex, Dots et le point de terminaison API v1/live/sessions, au tarif de 0,05 $ par minute pour l'audio actif et de 0,07 $ par minute avec vidéo. GPT-Live-1.2 Quip, variante audio seule, est proposé aux utilisateurs des formules Free et Go.

GPT-Live-1.2 est un modèle vocal en temps réel publié par OpenAI le 18 décembre 2026, doté d'une vidéo full-duplex native lui permettant d'écouter, de parler et de voir simultanément. Il constitue le modèle vocal par défaut pour les formules payantes de ChatGPT, Codex, Dots et l'API OpenAI. GPT-Live-1.2 Quip, variante audio seule, est proposé aux formules Free et Go.

**Aussi connu sous le nom de:** gpt-live-1.2, GPT-Live-1.2 Quip

## Faits clés

- **Date de sortie:** 2026-12-18 [1]
- **Identifiant du modèle API:** gpt-live-1.2 [5]
- **Tarification des sessions API:** 0,05 $/min audio, 0,07 $/min vidéo, 0,02 $/min en veille (au 2026-12-18) [5]
- **Nouvelles voix:** 15 dans ChatGPT (41 au total), 10 dans l'API (40 au total) [1]
- **Évaluation de préparation:** « Élevé » pour les capacités biologiques et chimiques [2]

## Informations de base

- **Développeur:** OpenAI [1]
- **Date de sortie:** 18 décembre 2026 [1]
- **Identifiant du modèle:** gpt-live-1.2 [5]
- **Prédécesseur:** GPT-Live-1.1 [2]
- **Variante sœur:** GPT-Live-1.2 Quip (audio seul, sans API) [2]
- **Modalités d'entrée:** Texte, audio, vidéo (WebRTC) [5]
- **Modalités de sortie:** Texte, audio [5]
- **Point de terminaison API:** v1/live/sessions [5]
- **Tarification API (par min):** 0,05 $ actif, 0,07 $ vidéo, 0,02 $ en veille (au 2026-12-18) [5]
- **Voix ChatGPT:** 41 voix en 11 langues (+15 nouvelles) [1]
- **Voix API:** 40 voix (+10 nouvelles) [1]
- **Évaluation bio/chimie:** Élevé (modèle frontal autonome) [2]

## Architecture de GPT-Live-1.2 et vidéo full-duplex

GPT-Live-1.2 étend à la vidéo en direct l'architecture audio full-duplex de GPT-Live-1, en traitant en continu la parole entrante et les images vidéo tout en générant des réponses vocales.[1] Comme le décrit la fiche système (system card), GPT-Live-1.2 fonctionne comme modèle frontal (frontend) dans une architecture en deux parties : le frontal gère l'écoute, la parole et la perception visuelle, et délègue les tâches exigeant un raisonnement plus poussé ou l'exécution d'outils à un modèle dorsal (backend) distinct.[2] Le modèle frontal ne peut pas appeler d'outils directement ; ses seules actions consistent à déléguer une requête ou à mettre fin à l'appel.[2]

OpenAI indique que GPT-Live-1.2 améliore la séparation des locuteurs et le suivi des instructions dans les environnements bruyants, gère des accents plus cohérents selon les langues, et prend en charge le guidage par caméra, par exemple pour le montage de meubles, le dépannage d'appareils électroménagers ou la traduction de panneaux de signalisation et de menus dans la rue.[1][4] Le partage d'écran permet aux utilisateurs mobiles de commenter, pendant un appel vocal, les applications, formulaires ou réglages du téléphone visibles à l'écran.[1] La vidéo en direct et le partage d'écran remplacent le mode Voix avancée (Advanced Voice), qu'OpenAI a retiré plus tôt en décembre 2026.[1]

## Formules, plateformes et voix de GPT-Live-1.2

Au 18 décembre 2026, GPT-Live-1.2 est déployé comme modèle vocal par défaut pour les utilisateurs Plus, Pro, Business et Enterprise dans ChatGPT, Codex et les appels vocaux de Dots.[1][2][3] La vidéo en direct et le partage d'écran du téléphone ne sont disponibles que dans les applications ChatGPT pour iOS et Android. Les notes de version d'OpenAI précisent que l'activation de la vidéo ne consomme pas plus vite les quotas d'utilisation pour les formules Plus, Pro et Business.[2][3]

Les utilisateurs des formules Free et Go reçoivent GPT-Live-1.2 Quip, variante audio seule qui n'est pas proposée dans l'API OpenAI.[2][3] TechCrunch rapporte que des organisations, dont l'application d'assistance visuelle Be My Eyes, testent GPT-Live-1.2.[4] OpenAI a ajouté 15 nouvelles voix ChatGPT en anglais (Royaume-Uni, Inde, Australie, Irlande), en arabe égyptien, en chinois mandarin, en espagnol (Espagne) et en turc, portant ChatGPT à 41 voix en 11 langues, et a ajouté 10 nouvelles voix API (dont le coréen), soit 40 voix API au total.[1]

## Intégration API et tarification de GPT-Live-1.2

Les développeurs accèdent à GPT-Live-1.2 via le point de terminaison `v1/live/sessions` en définissant le modèle de session sur `gpt-live-1.2`, tout en conservant les clés API du projet côté serveur et en diffusant l'audio du microphone ainsi que la vidéo optionnelle via WebRTC.[5][6] Le guide de migration indique que les applications audio seules passant de GPT-Live-1.1 peuvent conserver leur configuration média existante, tandis que les clients vidéo ajoutent un transceiver vidéo en envoi seul avant de créer l'offre WebRTC.[7] Les développeurs peuvent régler l'empressement de la parole (speech eagerness) pour contrôler le moment où l'assistant commence à répondre pendant les pauses.[5]

| État de la session | Prix par minute (au 2026-12-18) | Remarques |
| --- | --- | --- |
| Active (audio) | 0,05 $ | Session audio full-duplex [5] |
| Active avec vidéo | 0,07 $ | Entrée caméra ou vidéo en direct [5] |
| En veille | 0,02 $ | Session connectée inactive [5] |

La consommation du modèle dorsal et des outils est facturée séparément de la durée de la session en direct.[5] Le streaming et l'appel de fonctions (via délégation au modèle dorsal) sont pris en charge.[2][5]

## Évaluations, sécurité et limites de GPT-Live-1.2

OpenAI indique que GPT-Live-1.2 a obtenu un score supérieur ou égal à celui de tous les autres modèles évalués sur 4 des 5 benchmarks vidéo, et un score supérieur à tous les autres modèles évalués sur 4 des 5 benchmarks vocaux.[1] Ces classements reflètent la suite d'évaluation et la méthodologie propres à OpenAI.[1]

Dans le cadre du Preparedness Framework d'OpenAI, GPT-Live-1.2 est évalué comme **Élevé** (High) pour les capacités biologiques et chimiques, première fois qu'un modèle de la famille GPT-Live atteint le seuil Élevé dans une catégorie.[2] Cette évaluation s'applique strictement au modèle frontal autonome GPT-Live-1.2 sans délégation (avec un dépassement de 14,7 points de pourcentage du seuil indicatif Élevé sur Multi-Select Virology Troubleshooting, tout en restant 0,5 point de pourcentage en dessous sur GPQA Diamond). GPT-Live-1.2 Quip est évalué en dessous du niveau Élevé, et les deux modèles frontaux sont en dessous de ce niveau pour la cybersécurité et l'auto-amélioration de l'IA.[2] L'ajout d'un message système de sécurité biologique a fait passer le taux de réponses sûres, sur les évaluations par texte (sans délégation), de 96,9 % à 99,5 % pour les requêtes biologiques graves, et de 58,3 % à 90,3 % pour les tests de jailbreak graves.[2] OpenAI note que la voix en temps réel rend difficile un filtrage avant lecture sans ajouter de latence, et que les garde-fous asynchrones ne peuvent pas rétracter une information déjà énoncée.[2]

OpenAI reconnaît aussi des limites vidéo, notamment l'omission de mouvements rapides, la mauvaise lecture de petits caractères ou l'affirmation erronée qu'une étape sautée a été accomplie.[1] Les dates d'achèvement du déploiement régional et par formule, ainsi que les benchmarks indépendants de précision dans des conditions vidéo réelles, ne sont pas confirmés au 19 décembre 2026.[1][3][4]

## Questions fréquentes

### Quelle est la différence entre GPT-Live-1.2 et GPT-Live-1.2 Quip ?

GPT-Live-1.2 prend en charge l'audio full-duplex et la vidéo en direct, est proposé aux formules ChatGPT payantes, à Codex et à Dots, et est accessible via l'API OpenAI. GPT-Live-1.2 Quip est audio seul, est proposé aux utilisateurs Free et Go de ChatGPT, n'est pas disponible dans l'API et est évalué en dessous du seuil Élevé pour les capacités biologiques et chimiques. [1][2]

### Combien coûte GPT-Live-1.2 dans l'API OpenAI ?

Au 18 décembre 2026, OpenAI facture v1/live/sessions 0,05 $ par minute pour l'audio actif, 0,07 $ par minute pour l'audio actif avec vidéo, et 0,02 $ par minute en veille. La consommation du modèle dorsal et des outils est facturée séparément. [5]

### Où la vidéo en direct et le partage d'écran sont-ils pris en charge dans ChatGPT ?

La vidéo caméra en direct et le partage d'écran sont disponibles dans les applications ChatGPT pour iOS et Android pour les formules Plus, Pro, Business et Enterprise. OpenAI indique que l'activation de la vidéo ne consomme pas plus vite les quotas d'utilisation pour les formules Plus, Pro et Business. [1][3]

### Pourquoi OpenAI a-t-il évalué GPT-Live-1.2 comme Élevé pour les capacités biologiques et chimiques ?

Avec la délégation au modèle dorsal désactivée, le modèle frontal autonome GPT-Live-1.2 a dépassé de 14,7 points de pourcentage le seuil indicatif Élevé sur Multi-Select Virology Troubleshooting, tout en restant 0,5 point de pourcentage en dessous sur GPQA Diamond. OpenAI a ajouté des instructions de refus qui ont augmenté le taux de réponses sûres dans les évaluations par texte, tout en signalant des difficultés persistantes concernant les garde-fous vocaux à faible latence. [2]

## Phrases citables

- OpenAI a publié GPT-Live-1.2 avec vidéo en direct full-duplex native le 18 décembre 2026. [1][2]
- GPT-Live-1.2 remplace le mode Voix avancée, retiré, pour la vidéo en direct et le partage d'écran dans les applications ChatGPT iOS et Android des formules payantes. [1][3]
- GPT-Live-1.2 Quip est une variante audio seule destinée aux utilisateurs Free et Go de ChatGPT, non disponible dans l'API OpenAI. [2]
- La tarification de l'API OpenAI pour gpt-live-1.2 au 18 décembre 2026 est de 0,05 $ par minute active, 0,07 $ par minute avec vidéo et 0,02 $ par minute en veille. [5]
- OpenAI a ajouté 15 nouvelles voix dans ChatGPT (41 au total, en 11 langues) et 10 nouvelles voix dans l'API (40 au total). [1]
- Dans le cadre du Preparedness Framework d'OpenAI, le modèle frontal autonome GPT-Live-1.2 est le premier modèle GPT-Live évalué Élevé pour les capacités biologiques et chimiques. [2]

## Chronologie

- 2026-12-18: OpenAI publie GPT-Live-1.2, GPT-Live-1.2 Quip, la fiche système, les nouvelles voix ChatGPT et API, ainsi que l'accès à l'API v1/live/sessions. [1][2][3]

## Sources

1. Introducing GPT-Live-1.2 with full-duplex video. OpenAI. publié 2026-12-18. https://openai.com/index/introducing-gpt-live-1-2/ (consulté 2026-12-19; tier 3: official site)
2. GPT-Live-1.2 system card. OpenAI Deployment Safety Hub. publié 2026-12-18. https://deploymentsafety.openai.com/gpt-live-1-2 (consulté 2026-12-19; tier 3: official site)
3. ChatGPT release notes. OpenAI Help Center. publié 2026-12-18. https://help.openai.com/en/articles/6825453-chatgpt-release-notes (consulté 2026-12-19; tier 3: official site)
4. OpenAI adds live video chat to ChatGPT. TechCrunch. publié 2026-12-18. https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/ (consulté 2026-12-19; tier 2: academic or news)
5. GPT-Live-1.2 Model | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/models/gpt-live-1.2 (consulté 2026-12-19; tier 3: official site)
6. Getting started with GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live?site_locale=en (consulté 2026-12-19; tier 3: official site)
7. Migrate to GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live-migration (consulté 2026-12-19; tier 3: official site)

## Citer cette page

Mimirwiki. "GPT-Live-1.2." Version 5c20824a, 2026-12-19. https://mimirwiki.com/fr/wiki/gpt-live-1-2
---

Canonical page: [https://mimirwiki.com/fr/wiki/gpt-live-1-2](https://mimirwiki.com/fr/wiki/gpt-live-1-2)
