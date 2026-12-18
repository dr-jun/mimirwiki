---
title: "Gemini Decision 2"
subtitle: "Modèle de décision multimodal de Google DeepMind produisant des scores de probabilité et de grille d'évaluation en un seul passage pour le texte, les images, l'audio, la vidéo et les PDF"
canonical_url: https://mimirwiki.com/fr/wiki/gemini-decision-2
language: fr
page_class: entity
revision_sha256: f536391352a18ddf395ef98ff9c1ff131515ec89eb4f4f3a493aefa7789ce11e
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/gemini-decision-2.md
  txt: https://mimirwiki.com/fr/wiki/gemini-decision-2.txt
  json: https://mimirwiki.com/fr/wiki/gemini-decision-2.json
  jsonld: https://mimirwiki.com/fr/wiki/gemini-decision-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-decision-2
  ko: https://mimirwiki.com/ko/wiki/gemini-decision-2
  ja: https://mimirwiki.com/ja/wiki/gemini-decision-2
  zh: https://mimirwiki.com/zh/wiki/gemini-decision-2
  es: https://mimirwiki.com/es/wiki/gemini-decision-2
  de: https://mimirwiki.com/de/wiki/gemini-decision-2
  pt: https://mimirwiki.com/pt/wiki/gemini-decision-2
  ru: https://mimirwiki.com/ru/wiki/gemini-decision-2
  it: https://mimirwiki.com/it/wiki/gemini-decision-2
  hi: https://mimirwiki.com/hi/wiki/gemini-decision-2
  ar: https://mimirwiki.com/ar/wiki/gemini-decision-2
---

> Canonical page: [https://mimirwiki.com/fr/wiki/gemini-decision-2](https://mimirwiki.com/fr/wiki/gemini-decision-2)

# Gemini Decision 2

> Annoncé le 15 décembre 2026 en tant que successeur de Gemini Decision 1 (lancé le 11 novembre 2026), Gemini Decision 2 prend en charge trois types de questions (oui/non, choix multiples et notation par grille) au tarif de 0,10 $ par million de jetons d'entrée et 0 $ de frais pour les jetons de sortie. Disponible via l'API Gemini Decisions dans Google AI Studio, Gemini pour les entreprises (en version préliminaire publique) et des passerelles telles que Vercel AI Gateway, il exige des développeurs qu'ils réétalonnent les seuils de probabilité lors d'une mise à niveau.

Gemini Decision 2 est un modèle de décision décisionnel multimodal en IA publié par Google DeepMind qui évalue une entrée partagée (texte, image, audio, vidéo ou PDF) par rapport à des questions de classification ou de grille d'évaluation définies par l'utilisateur, et renvoie des scores de probabilité structurés en un seul passage sans générer de texte libre.

**Aussi connu sous le nom de:** Google Gemini Decision 2, google/gemini-decision-2

## Faits clés

- **Développeur:** Google DeepMind [1]
- **Date de sortie:** 15 décembre 2026 (au 2026-12-17) [1]
- **Entrées prises en charge:** Texte, image, audio, vidéo et PDF natifs [1]
- **Tarification de l'API:** 0,10 $ par million de jetons d'entrée ; 0 $ de frais pour les jetons de sortie (au 2026-12-16) [1]
- **Types de questions:** Oui/non (booléen), choix multiples et notation par grille [6]

## Informations de base

- **Nom du modèle:** Gemini Decision 2 [1]
- **Développeur:** Google DeepMind [1]
- **Date de sortie:** 15 décembre 2026 [1]
- **Prédécesseur:** Gemini Decision 1 (11 novembre 2026) [6]
- **Type de sortie:** Scores de probabilité et de grille en un seul passage (sans prose) [6]
- **Tarification:** 0,10 $ / 1M de jetons d'entrée ; 0 $ de jetons de sortie (niveau gratuit dans AI Studio) [6]
- **Disponibilité:** Google AI Studio, Gemini pour les entreprises (préversion), Vercel AI Gateway [1]

## Notation probabiliste en un seul passage vs. chatbots génératifs

Contrairement aux chatbots conversationnels qui génèrent des réponses jeton par jeton, Gemini Decision 2 lit une entrée partagée (texte, image, audio, vidéo ou PDF) ainsi qu'un ensemble fixe de questions définies par l'utilisateur et produit des scores de probabilité structurés pour chaque option en un seul passage [1][4][6]. L'API Decisions prend en charge trois formats de questions : les jugements binaires oui/non, le routage à choix multiples (`choice`) et la notation numérique par grille (`score`) [4][5][6].

Dans sa publication de lancement du 15 décembre 2026, Google DeepMind a indiqué que Gemini Decision 2 avait gagné 13 points par rapport à Gemini Decision 1 sur l'indice Artificial Analysis Decision Index tout en s'exécutant plus rapidement, et a noté que plus de 30 milliards de décisions avaient été évaluées via l'API Gemini Decisions depuis le lancement de Decision 1 le 11 novembre 2026 [1][6].

## Modèle tarifaire, disponibilité sur les plateformes et réétalonnage des seuils

Gemini Decision 2 conserve la tarification de Gemini Decision 1, soit 0,10 $ par million de jetons d'entrée avec des frais de 0 $ pour les jetons de sortie (plus un niveau gratuit dans Google AI Studio), facturant les jetons d'entrée partagés une seule fois par requête, indépendamment du nombre de questions associées ; le traitement par lots et la mise en cache du contexte ne sont pas pris en charge [1][6].

| Intégration / Aspect | Comportement documenté | Source |
| --- | --- | --- |
| Plateformes Google | Disponible dans Google AI Studio et en préversion publique via Gemini pour les entreprises / Google Cloud | [1][2][3] |
| Passerelles tierces | Pris en charge via Vercel AI Gateway (`google/gemini-decision-2`), OpenRouter, LangChain, LiteLLM, Pydantic AI et d'autres | [5][6] |
| Étalonnage des seuils | Vercel note que les probabilités booléennes couvrent désormais l'ensemble de la plage 0-1 et que la confiance des scores reflète le regroupement des prévisions, de sorte que les équipes procédant à une mise à niveau doivent revérifier les seuils existants | [5] |

## Notes d'évaluation technique indépendante

Un examen technique du 16 décembre 2026 réalisé par les services informatiques de recherche de NYU Shanghai (NYU Shanghai Research IT Services) a souligné que Gemini Decision 2 égalait le score le plus élevé sur l'indice Decision Index avec une latence de 123 ms, tout en notant qu'à 0,10 $ par million de jetons d'entrée, il coûte environ 2,4 fois plus cher qu'un modèle concurrent obtenant le même score de référence [6]. La documentation de Google et les analyses tierces soulignent toutes deux que l'étalonnage des probabilités et les seuils de décision dépendent de la tolérance aux erreurs de chaque déploiement [4][5].

## Portée de Gemini Decision 2 et éléments non vérifiés

Cet article s'appuie sur l'annonce de Google DeepMind du 15 décembre 2026, sur la documentation et les notes de version de Google Cloud Gemini Decision 2 et de l'API Decisions, sur le journal des modifications de Vercel du 15 décembre, ainsi que sur l'analyse technique du RITS de NYU Shanghai du 16 décembre [1][2][3][4][5][6].

Au 17 décembre 2026, les taux d'erreur réels spécifiques à un domaine dans le cadre de déploiements de production à fort enjeu, les audits de référence indépendants à long terme, ainsi que les différences de tarification ou de modalité entre les passerelles API tierces restent non confirmés [5][6].

## Questions fréquentes

### En quoi Gemini Decision 2 diffère-t-il d'un chatbot Gemini standard ?

Plutôt que de générer des réponses textuelles mot par mot, Gemini Decision 2 évalue une entrée partagée par rapport à des questions fixes de type oui/non, à choix multiples ou à grille d'évaluation, et renvoie des scores de probabilité en un seul passage sans frais de jetons de sortie. [1][6]

### Quelles sont les entrées et la tarification applicables à Gemini Decision 2 ?

Il prend en charge nativement les entrées de texte, d'image, d'audio, de vidéo et de PDF au tarif de 0,10 $ par million de jetons d'entrée et 0 $ de frais pour les jetons de sortie (avec un niveau gratuit dans Google AI Studio) ; les jetons d'entrée partagés sont facturés une seule fois par requête. [1][6]

### Que doivent vérifier les développeurs lors de la mise à niveau depuis Gemini Decision 1 ?

Le journal des modifications de Vercel indique que bien que le format des requêtes reste inchangé, les probabilités booléennes couvrent désormais l'ensemble de la plage de 0 à 1 et la confiance des scores reflète le regroupement des prévisions, de sorte que les seuils de probabilité et de confiance existants doivent être revérifiés. [5]

### Où Gemini Decision 2 est-il disponible ?

Il est disponible via l'API Gemini Decisions dans Google AI Studio, en préversion publique sur Gemini pour les entreprises / Google Cloud, ainsi que par le biais d'intégrations tierces incluant Vercel AI Gateway, LangChain et OpenRouter. [1][3][5][6]

## Phrases citables

- Le 15 décembre 2026, Google DeepMind a publié Gemini Decision 2, un modèle de décision multimodal prenant en charge les entrées natives de texte, d'image, d'audio, de vidéo et de PDF. [1][2]
- Gemini Decision 2 évalue les entrées partagées par rapport à des questions fixes de type oui/non, à choix multiples ou à notation par grille en un seul passage au tarif de 0,10 $ par million de jetons d'entrée et 0 $ de frais pour les jetons de sortie. [1][4][6]
- Google DeepMind a fait état d'un gain de 13 points sur l'indice Artificial Analysis Decision Index par rapport à Gemini Decision 1 et a déclaré que plus de 30 milliards de décisions avaient été évaluées depuis le lancement de l'API Decisions le 11 novembre 2026. [1][6]
- Vercel a ajouté google/gemini-decision-2 à AI Gateway le 15 décembre 2026 et a conseillé aux développeurs de revérifier les seuils de probabilité et de confiance existants lors de la migration depuis Decision 1. [5]
- Au 17 décembre 2026, les taux d'erreur en production dans des domaines spécialisés et la vérification indépendante via les passerelles de déploiement tierces restent non confirmés. [5][6]

## Chronologie

- 2026-11-11: Google lance l'API Gemini Decisions avec Gemini Decision 1. [6]
- 2026-12-15: Google DeepMind publie Gemini Decision 2 dans Google AI Studio et Gemini pour les entreprises (en préversion publique), avec une disponibilité simultanée sur Vercel AI Gateway. [1][3][5]

## Sources

1. Gemini Decision 2: A frontier decision model. Google DeepMind (The Keyword). publié 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ (consulté 2026-12-17; tier 3: official site)
2. Gemini Decision 2 Model Documentation. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/gemini/decision (consulté 2026-12-17; tier 3: official site)
3. Gemini Platform Release Notes. Google Cloud. publié 2026-12-15. https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes (consulté 2026-12-17; tier 3: official site)
4. Decisions API Overview. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions (consulté 2026-12-17; tier 3: official site)
5. Gemini Decision 2 now available on AI Gateway. Vercel. publié 2026-12-15. https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway (consulté 2026-12-17; tier 3: official site)
6. Gemini Decision 2 Ties the Top of the Decision Index at 123 ms. NYU Shanghai Research IT Services. publié 2026-12-16. https://rits.shanghai.nyu.edu/ai/gemini-decision-2-ties-the-top-of-the-decision-index-at-123-ms/ (consulté 2026-12-17; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Gemini Decision 2." Version f5363913, 2026-12-17. https://mimirwiki.com/fr/wiki/gemini-decision-2
---

Canonical page: [https://mimirwiki.com/fr/wiki/gemini-decision-2](https://mimirwiki.com/fr/wiki/gemini-decision-2)
