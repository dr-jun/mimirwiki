---
title: "Tinker Serving"
subtitle: "Service d’inférence géré et sans serveur de Thinking Machines Lab pour les modèles personnalisés par ajustement fin sur Tinker"
canonical_url: https://mimirwiki.com/fr/wiki/tinker-serving
language: fr
page_class: entity
revision_sha256: e0014a2142ebda3d2d6fa7213ae7f9b5c9df7148dddd084473d85b5be3dfccd0
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/tinker-serving.md
  txt: https://mimirwiki.com/fr/wiki/tinker-serving.txt
  json: https://mimirwiki.com/fr/wiki/tinker-serving.json
  jsonld: https://mimirwiki.com/fr/wiki/tinker-serving.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinker-serving
  ko: https://mimirwiki.com/ko/wiki/tinker-serving
  ja: https://mimirwiki.com/ja/wiki/tinker-serving
  zh: https://mimirwiki.com/zh/wiki/tinker-serving
  es: https://mimirwiki.com/es/wiki/tinker-serving
  de: https://mimirwiki.com/de/wiki/tinker-serving
  pt: https://mimirwiki.com/pt/wiki/tinker-serving
  ru: https://mimirwiki.com/ru/wiki/tinker-serving
  it: https://mimirwiki.com/it/wiki/tinker-serving
  hi: https://mimirwiki.com/hi/wiki/tinker-serving
  ar: https://mimirwiki.com/ar/wiki/tinker-serving
---

> Canonical page: [https://mimirwiki.com/fr/wiki/tinker-serving](https://mimirwiki.com/fr/wiki/tinker-serving)

# Tinker Serving

> Tinker Serving est le service d’inférence en production de Thinking Machines Lab pour les modèles personnalisés sur Tinker. Lancé en bêta publique le 9 décembre 2026, il utilise des points d’accès aux États-Unis dont la capacité est réservée à l’avance, à l’écart des pics de charge d’entraînement. Il propose des API compatibles avec OpenAI et Anthropic ainsi qu’un SDK d’inférence de bas niveau avec diffusion en continu. Au lancement, il prend en charge sept modèles offrant un contexte de 256 000 jetons et vise une disponibilité d’au moins 99,9 % pendant la bêta.

Tinker Serving est un service d’inférence géré et sans serveur que Thinking Machines Lab a lancé en bêta publique le 9 décembre 2026 pour mettre à disposition des modèles personnalisés par ajustement fin sur la plateforme Tinker. Il permet aux développeurs d’acheminer les requêtes de production vers des points de contrôle LoRA enregistrés via des points d’accès dédiés, sans exporter les poids des modèles ni gérer l’infrastructure de déploiement.

**Aussi connu sous le nom de:** Tinker Serving Public Beta

## Faits clés

- **Développeur:** Thinking Machines Lab [1]
- **Lancement de la bêta publique:** 9 décembre 2026 (sans liste d’attente) [1]
- **Modèles pris en charge en bêta:** 7 modèles (contexte de 256 000 jetons en inférence pour chacun) (au 2026-12-11) [1]
- **Objectif de disponibilité en bêta:** Au moins 99,9 % (objectif sans engagement contractuel de niveau de service) (au 2026-12-11) [1]
- **Région de déploiement:** États-Unis (au 2026-12-11) [2]

## Informations de base

- **Nom du service:** Tinker Serving [1]
- **Fournisseur:** Thinking Machines Lab [1]
- **Statut:** Bêta publique (lancée le 9 décembre 2026) (au 2026-12-11) [1]
- **Plateforme de rattachement:** Tinker (annoncée le 1er octobre 2025) [6]
- **Point d’accès au service:** https://serving.thinkingmachines.dev [3]
- **API compatibles:** OpenAI, Anthropic Messages, SDK d’inférence [1]
- **Modèle tarifaire:** Tarifs par million de jetons pour le préremplissage et l’échantillonnage (au 2026-12-11) [4]
- **Région du service:** États-Unis (au 2026-12-11) [2]
- **Dépôt du SDK:** github.com/thinking-machines-lab/tinker (Apache-2.0) [5]

## Origines de Tinker Serving et lancement de la bêta publique

Le 1er octobre 2025, Thinking Machines Lab a présenté Tinker comme une API gérée permettant l’ajustement fin de modèles de langage à poids ouverts par adaptation de faible rang (LoRA) sur des grappes de calcul partagées. L’API s’accompagnait d’un SDK Python à code source ouvert publié sous licence Apache-2.0.[5][6] Le 9 décembre 2026, Thinking Machines Lab a lancé Tinker Serving en bêta publique, sans liste d’attente pour les utilisateurs disposant déjà d’une clé API Tinker.[1]

Tinker Serving relie directement les étapes de post-entraînement à l’inférence dans les applications. Les équipes peuvent ainsi mettre en service des points de contrôle personnalisés sans exporter les poids ni exploiter de grappes de calcul distinctes pour l’inférence.[1] Des développeurs externes comme BottleCap AI ont également publié des modèles à poids ouverts ayant fait l’objet d’un post-entraînement, dont Qwen4-35B-A3B, l’un des sept modèles de base proposés dans la bêta de Tinker Serving.[1][7]

## Architecture, API et utilisation des points de contrôle dans Tinker Serving

Tinker Serving sépare l’inférence en production des tâches d’entraînement en utilisant des points d’accès dédiés, dotés d’une capacité prioritaire allouée à l’avance et dont l’état de fonctionnement est surveillé en temps réel.[1] Selon Thinking Machines Lab, l’inférence en production est optimisée pour réduire le délai d’obtention du premier jeton (TTFT) et isolée des pics de charge liés à l’entraînement. L’objectif de disponibilité en bêta est d’au moins 99,9 %.[1]

Les développeurs appliquent un ajustement LoRA à un modèle de base compatible avec le service, enregistrent les poids du point de contrôle à l’aide de `save_weights_for_sampler`, puis attendent la fin de la session d’entraînement avant d’appeler `https://serving.thinkingmachines.dev`.[3] Les requêtes transmettent une chaîne dans laquelle un point-virgule sépare l’identifiant du modèle utilisé pour l’inférence du chemin `tinker://` du point de contrôle.[3] Tinker Serving propose des points d’accès compatibles avec OpenAI (`/prod/oai/api/v1` pour `/chat/completions` et `/completions`), des points d’accès compatibles avec Anthropic (`/prod/anthropic/api` pour `/v1/messages` et `/v1/messages/count_tokens`) et un SDK d’inférence de bas niveau qui transmet en continu les jetons bruts et l’ensemble des logarithmes de probabilités (logprobs).[1][3]

## Modèles pris en charge et tarifs de la bêta de Tinker Serving

Pendant la bêta publique, l’inférence sur Tinker Serving est facturée par million de jetons aux mêmes tarifs que l’échantillonnage standard sur Tinker. Les jetons d’entrée déjà en cache bénéficient d’un tarif de préremplissage réduit.[1][4] Au 11 décembre 2026, sept modèles sont disponibles sur Tinker Serving, chacun avec une fenêtre de contexte de 256 000 jetons en inférence. Pour un même modèle de base, les adaptations LoRA restent compatibles quelle que soit la longueur de contexte.[4]

| Modèle | Contexte | Préremplissage ($/million de jetons) | Préremplissage avec cache ($/million de jetons) | Échantillonnage ($/million de jetons) |
| --- | --- | --- | --- | --- |
| Inkling 2 Small | 256 000 | 0,30 $ | 0,03 $ | 1,00 $ |
| Inkling 2 Mini | 256 000 | 0,15 $ | 0,015 $ | 0,50 $ |
| GLM-5.3 | 256 000 | 3,78 $ | 0,756 $ | 12,15 $ |
| GLM-5.3-Flash | 256 000 | 0,60 $ | 0,12 $ | 1,40 $ |
| DeepSeek-V4.1-Flash-1017 | 256 000 | 0,35 $ | 0,035 $ | 1,40 $ |
| Qwen4-35B-A3B | 256 000 | 0,12 $ | 0,012 $ | 0,96 $ |
| Qwen3.8-27B | 256 000 | 0,50 $ | 0,10 $ | 3,50 $ |

Les utilisateurs doivent accepter l’avenant Tinker Serving (Tinker Serving Addendum) et configurer la facturation avant d’envoyer des requêtes d’inférence. Les points de contrôle restent téléchargeables à tout moment.[3][4]

## Traitement des données et limites de la bêta publique de Tinker Serving

Selon la documentation de Tinker Serving, Thinking Machines Lab n’utilise ni les invites, ni les réponses, ni les points de contrôle de ses clients pour entraîner ou ajuster ses modèles. L’entreprise ne conserve pas les invites ni les réponses après le traitement d’une requête, que celle-ci passe par l’API compatible avec OpenAI, l’API compatible avec Anthropic ou le SDK d’inférence.[2] Une exception s’applique aux contrôles de confiance et de sécurité (Trust and Safety). Des classificateurs de sécurité automatisés examinent un échantillon de requêtes pour détecter les manquements aux règles d’utilisation acceptable. Les éléments signalés sont conservés pendant 30 jours, ou plus si la loi l’exige. Les demandes des entreprises souhaitant se soustraire à ces contrôles sont traitées par courriel.[2]

Au 11 décembre 2026, Tinker Serving est exploité aux États-Unis, avec un ensemble limité de fonctionnalités en bêta et des limites par défaut sur le nombre de requêtes simultanées afin de préserver la fiabilité du service.[1][2] Aucune mesure indépendante de la disponibilité, garantie contractuelle de niveau de service, date de fin de la bêta ou information sur une extension à d’autres modèles ou régions géographiques n’a été rendue publique.[1][2]

## Questions fréquentes

### Quelle est la différence entre Tinker Serving et le service d’entraînement de Tinker ?

Le service d’entraînement de Tinker exécute des tâches d’ajustement fin, comme la mise à jour des poids LoRA. Tinker Serving utilise des points d’accès distincts et dédiés à l’inférence, avec une capacité allouée à l’avance, optimisée pour réduire le délai d’obtention du premier jeton et isolée des pics de charge d’entraînement. [1][6]

### Quelles API les applications peuvent-elles utiliser pour appeler Tinker Serving ?

Les applications peuvent appeler Tinker Serving via les routes compatibles avec OpenAI (/chat/completions et /completions), les routes compatibles avec l’API Messages d’Anthropic (/v1/messages et /v1/messages/count_tokens) ou le SDK d’inférence de bas niveau qui transmet en continu les jetons bruts et l’ensemble des logarithmes de probabilités (logprobs). [1][3]

### Quels modèles sont pris en charge dans la bêta publique de Tinker Serving ?

Lors de son lancement le 9 décembre 2026, Tinker Serving prenait en charge sept modèles offrant chacun un contexte de 256 000 jetons : Inkling 2 Small, Inkling 2 Mini, GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash-1017, Qwen3.8-27B et Qwen4-35B-A3B. [1][4]

### Le taux de disponibilité de 99,9 % est-il un résultat mesuré ou un objectif pour la bêta ?

Thinking Machines Lab fixe un objectif de disponibilité d’au moins 99,9 % pour la période de bêta publique. Ce chiffre ne correspond ni à une mesure historique ni à une garantie contractuelle. [1][2]

### Thinking Machines Lab utilise-t-il les invites ou les réponses de Tinker Serving pour entraîner ses modèles ?

Non. Selon la documentation de Tinker Serving, les invites, les réponses et les points de contrôle ne servent ni à l’entraînement ni à l’ajustement fin des modèles et ne sont pas conservés après le traitement de la requête. Une période de conservation de 30 jours s’applique lorsqu’un classificateur de sécurité automatisé signale une requête issue de l’échantillon examiné. [2]

## Phrases citables

- Thinking Machines Lab a lancé Tinker Serving en bêta publique le 9 décembre 2026, sans liste d’attente pour les utilisateurs disposant déjà d’une clé API Tinker. [1]
- Tinker Serving utilise des points d’accès dédiés à l’inférence, dont la capacité est allouée à l’avance et isolée des pics de charge d’entraînement. Le service vise une disponibilité d’au moins 99,9 % pendant la bêta. [1]
- Tinker Serving prend en charge des API compatibles avec OpenAI et avec l’API Messages d’Anthropic, ainsi qu’un SDK d’inférence de bas niveau qui transmet en continu les jetons bruts et l’ensemble des logarithmes de probabilités (logprobs). [1][3]
- Au lancement de la bêta publique, Tinker Serving prenait en charge sept modèles offrant chacun un contexte de 256 000 jetons, aux mêmes tarifs par million de jetons que l’échantillonnage standard sur Tinker. [1][4]
- Tinker Serving est exploité aux États-Unis et n’utilise ni les invites, ni les réponses, ni les points de contrôle des clients pour entraîner les modèles de Thinking Machines Lab. [2]
- Pour mettre en service un modèle ayant fait l’objet d’un ajustement fin sur Tinker Serving, les développeurs enregistrent les poids LoRA avec save_weights_for_sampler. Une fois la session d’entraînement terminée, ils transmettent l’identifiant du modèle utilisé pour l’inférence et le chemin du point de contrôle, séparés par un point-virgule. [3]

## Chronologie

- 2025-10-01: Thinking Machines Lab annonce Tinker en bêta privée, sous la forme d’une API gérée permettant l’ajustement fin de modèles à poids ouverts par LoRA. [6]
- 2026-12-08: Thinking Machines Lab ajoute Qwen4-35B-A3B au catalogue de modèles de Tinker. [1]
- 2026-12-09: Thinking Machines Lab lance Tinker Serving en bêta publique pour sept modèles, avec des API compatibles avec OpenAI et Anthropic et un SDK d’inférence avec diffusion en continu. [1]

## Sources

1. Tinker Serving: Public Beta. Thinking Machines Lab. publié 2026-12-09. https://thinkingmachines.ai/news/tinker-serving/ (consulté 2026-12-11; tier 3: official site)
2. Overview - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/ (consulté 2026-12-11; tier 3: official site)
3. Get Started - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/quickstart/ (consulté 2026-12-11; tier 3: official site)
4. Models & Pricing - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ (consulté 2026-12-11; tier 3: official site)
5. thinking-machines-lab/tinker: Training API and CLI. Thinking Machines Lab. https://github.com/thinking-machines-lab/tinker (consulté 2026-12-11; tier 3: official site)
6. Announcing Tinker. Thinking Machines Lab. publié 2025-10-01. https://thinkingmachines.ai/news/announcing-tinker/ (consulté 2026-12-11; tier 3: official site)
7. ThinkingCap: Qwen4-35B-A3B. BottleCap AI. publié 2026-12-09. https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b/ (consulté 2026-12-11; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Tinker Serving." Version e0014a21, 2026-12-11. https://mimirwiki.com/fr/wiki/tinker-serving
---

Canonical page: [https://mimirwiki.com/fr/wiki/tinker-serving](https://mimirwiki.com/fr/wiki/tinker-serving)
