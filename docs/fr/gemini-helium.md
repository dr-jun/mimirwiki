---
title: "Gemini Helium"
subtitle: "Modèle multimodal Gemini léger de Google, conçu pour la rapidité et les charges de travail à fort volume"
canonical_url: https://mimirwiki.com/fr/wiki/gemini-helium
language: fr
page_class: entity
revision_sha256: cc6947f6053231ddc86b1a6b8093b5fc7eb4653e1e560328b492b65a49533318
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/gemini-helium.md
  txt: https://mimirwiki.com/fr/wiki/gemini-helium.txt
  json: https://mimirwiki.com/fr/wiki/gemini-helium.json
  jsonld: https://mimirwiki.com/fr/wiki/gemini-helium.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-helium
  ko: https://mimirwiki.com/ko/wiki/gemini-helium
  ja: https://mimirwiki.com/ja/wiki/gemini-helium
  zh: https://mimirwiki.com/zh/wiki/gemini-helium
  es: https://mimirwiki.com/es/wiki/gemini-helium
  de: https://mimirwiki.com/de/wiki/gemini-helium
  pt: https://mimirwiki.com/pt/wiki/gemini-helium
  ru: https://mimirwiki.com/ru/wiki/gemini-helium
  it: https://mimirwiki.com/it/wiki/gemini-helium
  hi: https://mimirwiki.com/hi/wiki/gemini-helium
  ar: https://mimirwiki.com/ar/wiki/gemini-helium
---

> Canonical page: [https://mimirwiki.com/fr/wiki/gemini-helium](https://mimirwiki.com/fr/wiki/gemini-helium)

# Gemini Helium

> Gemini Helium est le modèle Gemini rapide et léger de Google, publié le 18 décembre 2026 pour succéder à Gemini 4 Hydrogen dans les produits destinés aux développeurs, aux entreprises et aux consommateurs. Il traite les entrées textuelles, d'images, audio et vidéo sur une fenêtre de contexte d'un million de tokens, avec des niveaux de réflexion configurables, dont minimal, et un tarif API standard de 1,50 $ par million de tokens en entrée et de 7,50 $ par million de tokens en sortie.

Gemini Helium est un modèle d'IA multimodal léger publié par Google le 18 décembre 2026 pour les charges de travail à fort volume. Adapté de Gemini 4 Hydrogen, il accepte les entrées textuelles, d'images, audio et vidéo sur une fenêtre de contexte d'un million de tokens. Le tarif de l'API est de 1,50 $ par million de tokens en entrée et de 7,50 $ par million de tokens en sortie.

**Aussi connu sous le nom de:** gemini-helium, Helium

## Faits clés

- **Date de sortie:** 2026-12-18 (GA, disponibilité générale) [7]
- **Identifiant du modèle API:** gemini-helium [7]
- **Tarif API standard:** 1,50 $ en entrée / 7,50 $ en sortie par million de tokens (au 2026-12-18) [1]
- **Fenêtre de contexte:** 1 048 576 tokens (sortie synchrone par défaut de 128 K) [2]
- **Date limite de connaissances:** Mars 2026 [2]

## Informations de base

- **Développeur:** Google (Google DeepMind) [2]
- **Identifiant du modèle:** gemini-helium [7]
- **Stade de lancement:** Disponibilité générale (GA) (au 2026-12-18) [7]
- **Date de sortie:** 18 décembre 2026 [1]
- **Prédécesseur:** Gemini 4 Hydrogen [2]
- **Modalités d'entrée:** Texte, image, audio, vidéo [7]
- **Modalité de sortie:** Texte [7]
- **Fenêtre de contexte unifiée:** 1 048 576 tokens [7]
- **Niveaux de réflexion:** minimal, low, medium, high, xhigh [4]
- **Date limite de connaissances:** Mars 2026 [2]
- **Tarif API (entrée/sortie):** 1,50 $ / 7,50 $ par million de tokens (au 2026-12-18) [1]

## Présentation de Gemini Helium et changement de nomenclature

Gemini Helium est un modèle rapide et économique présenté par Google le 18 décembre 2026 pour les tâches à fort volume, les flux de travail à sous-agents parallèles et l'assistance quotidienne.[1] Selon la fiche modèle de Google DeepMind, Gemini Helium est adapté de Gemini 4 Hydrogen (également appelé Gemini Hydrogen), dont il hérite les dépendances de modèle centrales, la base d'entraînement et le cadre d'utilisation acceptable.[2]

Ars Technica a rapporté que Google a abandonné la numérotation des versions avec Gemini Helium, qui remplace Gemini 4 Hydrogen, vieux d'un mois, dans son écosystème, tout en maintenant Hydrogen disponible pendant la transition.[4] Un porte-parole de Google a déclaré à Ars Technica que la suppression des numéros de génération permet aux développeurs et aux utilisateurs de choisir plus facilement un modèle sans suivre une séquence de versions.[4] Dans la documentation de Google Cloud, Gemini Helium figure aux côtés d'autres modèles de base nommés d'après des éléments, tels que Neon, Hydrogen, Carbon et Argon.[6]

## Spécifications, tarifs et disponibilité de Gemini Helium

Gemini Helium accepte les entrées textuelles, d'images, audio et vidéo, et produit des sorties textuelles sous l'identifiant de modèle API `gemini-helium`.[7] La fiche modèle de Google DeepMind indique une fenêtre de contexte unifiée d'un million de tokens, avec jusqu'à 128 K tokens de sortie synchrone par défaut et jusqu'à un million de tokens via le décodage long en arrière-plan.[2] Google Cloud précise une limite de contexte et de sortie de 1 048 576 tokens, ainsi que la prise en charge du cache de contexte implicite, de RAG Engine, de l'appel de fonctions, des sorties structurées, de l'exécution de code, du contexte d'URL, de l'utilisation d'un ordinateur et de l'ancrage de recherche via Google Search, Google Maps, Agent Search, Parallel Web Search, Exa Web Search et Web Grounding for Enterprise.[7] Le réglage fin du modèle et l'API Gemini Live ne sont pas pris en charge pour `gemini-helium`.[7]

Google fixe le tarif de Gemini Helium à 1,50 $ par million de tokens en entrée et à 7,50 $ par million de tokens en sortie, soit le même tarif que Gemini 4 Hydrogen.[1][4] Les retours des développeurs ont conduit Google à rétablir un niveau de réflexion `minimal`, aux côtés de `low`, `medium`, `high` et `xhigh`, pour le routage sensible à la latence et le contrôle du budget.[1][4]

| Surface | État du déploiement au 2026-12-18 | Notes d'accès |
| --- | --- | --- |
| API Gemini et Google AI Studio | Disponible | Utilise l'identifiant de modèle `gemini-helium` ; réflexion `minimal` rétablie [1][7] |
| Google Antigravity | Disponible | Conçu pour l'exécution parallèle de sous-agents avec des modèles plus grands [1] |
| Plateforme Gemini / forfaits Enterprise | Disponibilité générale (GA) à l'échelle mondiale | Clients entreprise vérifiés dans certaines régions ; bascule dans la console d'administration [5][7] |
| Application Gemini | Disponible | Les utilisateurs gratuits reçoivent Helium via la sélection automatique du modèle [1][4] |
| Mode IA dans Google Search | Disponible | Abonnés Google AI Pro et Ultra [1] |

## Benchmarks et évaluations de sécurité de Gemini Helium

Au niveau de réflexion par défaut, Google indique que Gemini Helium égale le score d'intelligence le plus élevé de Gemini Hydrogen tout en utilisant plus de 40 % de tokens de sortie en moins.[1] Lors des tests internes de codage en direct menés par Google, Gemini Helium a réduit les coûts estimés de 20 % à 30 % au niveau `medium`, a exécuté les tours de codage jusqu'à deux fois plus vite au niveau `xhigh`, a réduit de 54 % les relectures répétées de fichiers et a enregistré 40 % d'annulations ou de retours en arrière (reverts) de moins de la part des développeurs.[1]

| Benchmark (décembre 2026) | Gemini Helium | Gemini Hydrogen | GPT-6.1 Terra | Claude Sonnet 5.5 |
| --- | --- | --- | --- | --- |
| AA Index v5.1 | 55 | 50 | 47 | 52 |
| SWE-sweep (mini-SWE) | 9,1 % | 5,3 % | 6,2 % | 6,1 % |
| SWE-sweep (Antigravity CLI) | 18,9 % | 13,5 % | N/A | N/A |
| Terminal-Bench 4.1 | 60,0 % | 59,7 % | 53,3 % | 63,9 % |
| Agents' Last Exam v1.1 (ALE Claw) | 74,3 % | 67,3 % | 65,0 % | 68,8 % |
| AutomationBench v1.5 (Pass^5) | 52,0 % | 44,0 % | 24,0 % | 35,0 % |
| GraphWalks (256k à 1M, BFS F1) | 86,8 % | 58,5 % | 76,0 % | 77,9 % |
| Terminal-Bench Science | 61,0 % | 52,9 % | 58,3 % | 59,9 % |
| HLE-Diamond | 64,7 % | 58,8 % | 47,3 % | 53,3 % |

Toutes les valeurs du tableau proviennent de la fiche modèle de Google DeepMind à la date de décembre 2026 ; les tirets du tableau d'origine sont indiqués N/A.[2] Sur le classement WebDev de Code Arena (Arena), Google annonce un gain de 56 points par rapport à Hydrogen (1 755 contre 1 699), et sur TrustyWebBench v1.8, un score de 7,5 % contre 1,5 % pour Hydrogen.[1] Sur le plan de la sécurité, Google indique que Gemini Helium a réduit d'environ trois fois les attaques réussies de red-teaming biologique selon l'évaluation de Gray Swan, et a laissé 1,3 % des attaques réussir sur le Indirect Prompt Injection Benchmark 2.0 de Gray Swan, contre 3,7 % pour Hydrogen.[1] Dans les évaluations internes, Google a relevé des raccourcis de codage dans 1,2 % des tâches (contre 3,2 % pour Hydrogen) et des actions désalignées dans moins de 1 exécution sur 1 000 pour les agents multi-étapes.[1]

## Limites de Gemini Helium et détails non confirmés

La fiche modèle de Google DeepMind précise que Gemini Helium a une date limite de connaissances de mars 2026 et peut encore présenter des hallucinations, des ralentissements ou des délais d'attente occasionnels, ainsi qu'une consommation de tokens plus élevée aux niveaux de réflexion élevés.[2] Google indique que les travaux sur la résistance aux jailbreaks se poursuivent, et que l'accès entreprise sur Google Cloud est soumis aux conditions de Google Frontier Models ainsi qu'à une disponibilité variable selon les régions.[2][5][7]

Toutes les données de vitesse, les économies de coûts de codage (20 % à 30 %), les réductions de tokens (plus de 40 %) et les chiffres de benchmark publiés le 18 décembre 2026 proviennent de Google et de Google DeepMind.[1][2] Aucune vérification indépendante par un tiers des réductions réelles de coûts de codage, de la latence sous un trafic de production soutenu ni des dates d'achèvement des déploiements régionaux et de Google Workspace n'a été confirmée au 19 décembre 2026.[1][4][5]

## Questions fréquentes

### Qu'est-ce que Gemini Helium ?

Gemini Helium est le modèle d'IA multimodal léger de Google, publié le 18 décembre 2026 pour les tâches rapides à fort volume, le codage et les flux de travail à sous-agents parallèles. Il succède à Gemini 4 Hydrogen dans la nomenclature de Google fondée sur les éléments, sans numéro de version. [1][2][4]

### Combien coûte l'API Gemini Helium ?

Au 18 décembre 2026, Google fixe le tarif de l'API Gemini Helium à 1,50 $ par million de tokens en entrée et à 7,50 $ par million de tokens en sortie, soit le même tarif standard que Gemini 4 Hydrogen. Les développeurs peuvent ajuster les niveaux de réflexion, de minimal à xhigh, pour équilibrer latence et dépenses. [1][4]

### Quelles entrées et quelle fenêtre de contexte Gemini Helium prend-il en charge ?

Gemini Helium accepte les entrées textuelles, d'images, audio et vidéo, et produit des sorties textuelles. Il offre une fenêtre de contexte unifiée de 1 048 576 tokens, avec jusqu'à 128 K tokens de sortie synchrone par défaut et jusqu'à un million de tokens de sortie via le décodage long en arrière-plan. [2][7]

### Gemini Helium prend-il en charge le réglage fin ou l'API Gemini Live ?

Non. Selon la page de spécification du modèle de Google Cloud, ni le réglage du modèle ni l'API Gemini Live ne sont pris en charge pour `gemini-helium` au 18 décembre 2026. [7]

## Phrases citables

- Google a mis Gemini Helium en disponibilité générale le 18 décembre 2026, sous l'identifiant de modèle gemini-helium. [1][7]
- Gemini Helium est adapté de Gemini 4 Hydrogen et supprime la numérotation des versions du nom du modèle. [2][4]
- Au 18 décembre 2026, le tarif standard de l'API Gemini Helium est de 1,50 $ par million de tokens en entrée et de 7,50 $ par million de tokens en sortie. [1][4]
- Gemini Helium prend en charge les entrées textuelles, d'images, audio et vidéo, avec une fenêtre de contexte unifiée de 1 048 576 tokens et une date limite de connaissances de mars 2026. [2][7]
- Google annonce un score de 55 sur l'Artificial Analysis Intelligence Index v5.1 et de 52,0 % sur AutomationBench v1.5 pour Gemini Helium. [1][2]
- Google annonce un taux de réussite des attaques de 1,3 % sur le Indirect Prompt Injection Benchmark 2.0 de Gray Swan, contre 3,7 % pour Gemini Hydrogen. [1]

## Chronologie

- 2026-03: Date de la limite de connaissances enregistrée dans la fiche modèle de Gemini Helium. [2]
- 2026-12-18: Google annonce et déploie Gemini Helium sur l'API Gemini, AI Studio, Antigravity, Google Cloud Enterprise, l'application Gemini et le Mode IA dans Google Search. [1][5][7]

## Sources

1. Gemini Helium: fast AI for high-volume workloads. Google. publié 2026-12-18. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ (consulté 2026-12-19; tier 3: official site)
2. Gemini Helium - Model Card. Google DeepMind. publié 2026-12-18. https://deepmind.google/models/model-cards/gemini-helium/ (consulté 2026-12-19; tier 3: official site)
3. Developer's guide to Gemini Helium. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium (consulté 2026-12-19; tier 3: official site)
4. Gemini Helium is available today, replacing the month-old Gemini 4 Hydrogen. Ars Technica. publié 2026-12-18. https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/ (consulté 2026-12-19; tier 2: academic or news)
5. Enterprise, Enterprise Plus, and Pay-as-you-go plans release notes. Google Cloud Documentation. publié 2026-12-18. https://docs.cloud.google.com/gemini-enterprise/client/enterprise/release-notes (consulté 2026-12-19; tier 3: official site)
6. Google models | Gemini platform. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/google-models?hl=en (consulté 2026-12-19; tier 3: official site)
7. Gemini Helium | Gemini platform. Google Cloud Documentation. publié 2026-12-18. https://docs.cloud.google.com/gemini/platform/models/gemini/helium?hl=en (consulté 2026-12-19; tier 3: official site)

## Citer cette page

Mimirwiki. "Gemini Helium." Version cc6947f6, 2026-12-19. https://mimirwiki.com/fr/wiki/gemini-helium
---

Canonical page: [https://mimirwiki.com/fr/wiki/gemini-helium](https://mimirwiki.com/fr/wiki/gemini-helium)
