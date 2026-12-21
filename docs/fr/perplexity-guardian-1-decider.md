---
title: "Perplexity Guardian 1 Decider"
subtitle: "Modèle de décision en cybersécurité qui évalue les journaux et les sessions d'agents IA au regard de violations de politique"
canonical_url: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
language: fr
page_class: entity
revision_sha256: 13590cdf400cd3d9c7e7bca1892742d023db6ff589d805d0154848f58e2569df
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
  ko: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
  ja: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
  zh: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
  es: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
  de: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
  pt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
  ru: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
  it: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
  hi: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
  ar: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider)

# Perplexity Guardian 1 Decider

> Publié à la mi-décembre 2026 (changelog de l'API : 15 décembre ; couverture de l'annonce publique : 16 décembre), Guardian 1 Decider analyse les journaux, les sessions d'agents, l'activité des terminaux, les messages d'hameçonnage et les risques d'injection de prompt, avec une fenêtre de contexte de 262 144 jetons. Il coûte 0,02 USD par million de jetons d'entrée, les jetons de sortie étant gratuits, et fonctionne via POST /v1/decisions ou l'API Batch asynchrone. Les évaluations auto-déclarées donnent une AUPRC de 0,9229 sur un jeu interne de 5 463 cas et une AUPRC moyenne de 0,8136 sur 48 benchmarks externes, sans qu'aucun testeur externe pré-publication ne soit nommé.

Perplexity Guardian 1 Decider (identifiant de modèle : guardian-1-decider) est un modèle de décision en cybersécurité servi via l'API Decisions de Perplexity. Au lieu de générer du texte, il évalue des journaux, des sessions d'agents IA ou des contenus non fiables au regard de questions de politique formulées en langage courant, et renvoie des probabilités calibrées.

**Aussi connu sous le nom de:** guardian-1-decider, guardian-decider-latest, Perplexity Guardian

## Faits clés

- **Identifiant du modèle et alias:** guardian-1-decider / guardian-decider-latest [1]
- **Dates de publication de l'API:** 15 décembre 2026 (changelog) ; 16 décembre (couverture presse) (au 2026-12-16) [2]
- **Tarification:** 0,02 USD par million de jetons d'entrée (sorties gratuites) [1]
- **Fenêtre de contexte:** 262 144 jetons (256 K) [1]
- **Évaluation basée sur SecDetect:** 0,9229 AUPRC (5 463 cas, auto-déclaré) [8]

## Informations de base

- **Nom:** Guardian 1 Decider [1]
- **Développeur:** Perplexity AI [1]
- **Identifiant du modèle:** guardian-1-decider [1]
- **Alias glissant:** guardian-decider-latest [1]
- **Point d'accès:** POST /v1/decisions (API en direct et Batch) [1]
- **Fenêtre de contexte:** 262 144 jetons (état + 1 question) [1]
- **Types de questions:** noul, choice (≤255), score (≤10) ; pas de locate [1]
- **Prix:** 0,02 USD / million de jetons d'entrée ; sorties gratuites [1]

## Présentation et publication de Perplexity Guardian 1 Decider

Perplexity Guardian 1 Decider est le premier modèle de la famille de cybersécurité Perplexity Guardian et fonctionne sur l'API Decisions de Perplexity (`POST /v1/decisions`).[1][8] Le changelog de l'API de Perplexity indique la prise en charge de `guardian-1-decider` à partir du 15 décembre 2026, tandis que VentureBeat et TMC Insight rapportent l'annonce publique de Perplexity le 16 décembre 2026.[2][7][8] Contrairement aux modèles de chat génératifs, un modèle de décision renvoie des scores numériques typés plutôt que de la prose, ce qui permet aux pipelines logiciels de comparer les probabilités à des seuils fixes.[1][3]

Ses usages principaux documentés couvrent cinq tâches de détection de sécurité : la vérification des injections de prompt dans les pages web ou les sorties d'outils, l'audit des sessions d'agents IA au regard d'énoncés de politique, l'audit des journaux cloud et d'identité, les arbres de processus et les commandes shell des terminaux, et la vérification des messages d'hameçonnage entrants.[1] Perplexity recommande aux équipes qui déploient des filtres à seuil d'épingler `guardian-1-decider` plutôt que l'alias glissant `guardian-decider-latest`, car les distributions de probabilités peuvent varier d'une version à l'autre.[1] VentureBeat note que, parmi six versions de sécurité IA examinées fin 2026, Guardian était la seule proposée via une API en libre-service.[7]

## API, tarification et déploiement de Perplexity Guardian 1 Decider

Guardian 1 Decider accepte des chaînes, des objets JSON ou des tableaux comme `state`, y compris des images, avec une fenêtre de contexte de **262 144 jetons (256 K)** couvrant l'état et une question ; les requêtes qui dépassent cette limite échouent avec une erreur HTTP 400.[1] Les formats de question pris en charge sont `noul` (oui/non, probabilité de 0 à 1), `choice` (jusqu'à 255 options) et `score` (jusqu'à 10 niveaux ordonnés).[1][3] Il ne prend pas en charge les questions d'extraction de segments `locate` : lorsqu'elles sont demandées, il renvoie une erreur HTTP 400 avec le message `"Locate is not enabled for this model"`.[1][2] Les appels en direct acceptent `mode: "web_grounding"`, et les schémas standard du guide de démarrage rapide de l'API Decision s'appliquent.[1][4]

La tarification hébergée est de **0,02 USD par million de jetons d'entrée**, avec des jetons de sortie gratuits et aucun frais par requête, comme pour `pplx-decider-v1.3`.[1][8] Pour les tâches asynchrones, comme la reprise de journaux ou les audits nocturnes de sessions, l'API Batch accepte des fichiers JSONL pouvant contenir jusqu'à 50 000 requêtes `/v1/decisions` (768 000 octets par ligne, hors images intégrées), avec un objectif d'achèvement sous 24 heures ; `mode` n'est pas pris en charge en mode batch, et la limite de débit documentée est de 10 requêtes par seconde.[1][2][5] En revanche, l'outil de barre de menus local de Perplexity, **Decider for Mac**, exécute le modèle généraliste 4B `pplx-decider-flash-v1.2` sur `http://127.0.0.1:8080/v1/decisions` et non Guardian 1 Decider (et `pplx-decider-flash-v1.2` sur l'API hébergée doit être retiré le 28 décembre 2026).[2][6]

## Benchmarks et économie du filtrage avec Perplexity Guardian 1 Decider

Dans l'évaluation auto-déclarée de Perplexity portant sur 5 463 cas contenant 2 342 violations de politique, Guardian 1 Decider a obtenu **0,9229 AUPRC** (aire sous la courbe précision-rappel), devant `pplx-decider-v1.3` (0,8736) et Jev 1.14 (0,8164).[8] L'article de blog de Perplexity désignait l'ensemble des 5 463 cas comme SecDetect, mais un porte-parole de l'entreprise a indiqué à VentureBeat qu'il combine 4 463 cas internes SecDetect et 1 000 cas BrowseSafe++.[7] Avec un taux de faux positifs plafonné à 1 %, Guardian a détecté 806 des 2 342 violations (34,4 %) ; à un taux de faux positifs de 5 %, il en a détecté 1 759 (75,1 %).[7][8] Sur 48 benchmarks externes de sécurité exécutés par Perplexity, les résultats étaient beaucoup plus proches : Guardian affiche une **AUPRC moyenne de 0,8136**, contre 0,8120 pour Claude Haiku 5.5 et 0,8063 pour Decider v1.3.[7][8]

Perplexity a également publié des projections internes du coût de filtrage sur 30 jours, fondées sur près de 11 milliards de jetons d'entrée répartis sur près de 460 000 requêtes hors ligne exécutées entre le 10 novembre et le 3 décembre 2026 : **136 USD** pour Decider Flash v1.3, **272 USD** pour Guardian 1 Decider et Decider v1.3, **572 USD** pour Jev 1.14, **1 362 USD** pour Claude Haiku 5.5 et **27 235 USD** pour Claude Sonnet 5.5 (hors revue humaine et coûts d'enquête en aval).[8] Perplexity indique que le filtrage de plus de 250 000 sessions d'agents coûterait environ 217 USD, et que son triage interne a signalé 14 513 appels ayant conduit à 225 mises à jour fusionnées de règles de détection, réduisant de 90 % le volume d'alertes de sa règle la plus bruyante.[8]

## Limites et éléments non confirmés de Perplexity Guardian 1 Decider

Des évaluateurs indépendants ont souligné des lacunes de transparence concernant les tests et la gouvernance du déploiement. VentureBeat rapporte que, bien qu'un porte-parole de Perplexity ait affirmé que des conseillers, partenaires et collaborateurs externes ont testé Guardian avant son lancement, Perplexity n'a nommé aucun testeur externe pré-publication, et que son benchmark interne SecDetect n'a pas de date de publication annoncée.[7] TMC Insight a également mis en garde contre le fait que le faible prix d'inférence ne tient pas compte des coûts de triage par les analystes, et a conseillé aux responsables de la sécurité d'examiner la gestion des journaux sensibles (jetons, mots de passe et données personnelles, par exemple) avant de transmettre des journaux de production à une API hébergée.[8]

Au 21 décembre 2026, l'architecture du modèle de base sous-jacent, le nombre de paramètres, la composition des données d'entraînement et les reproductions indépendantes par des tiers des scores de benchmark de Perplexity n'ont pas été divulgués dans la documentation et les sources d'actualité examinées ici.[1][7][8]

## Questions fréquentes

### Qu'est-ce que Perplexity Guardian 1 Decider ?

C'est un modèle de décision en cybersécurité proposé via l'API Decisions de Perplexity (POST /v1/decisions). Il évalue des journaux, des sessions d'agents IA ou des contenus non fiables au moyen de questions en langage courant de type oui/non, choix ou notation, et renvoie des probabilités plutôt que du texte généré. [1][3]

### Combien coûte Guardian 1 Decider et quelle est sa limite de contexte ?

Il coûte 0,02 USD par million de jetons d'entrée, les jetons de sortie étant gratuits, sans frais par requête. Sa fenêtre de contexte est de 262 144 jetons (256 K), couvrant l'entrée d'état plus une question. [1]

### Guardian 1 Decider prend-il en charge les questions locate ou fonctionne-t-il dans Decider for Mac ?

Non dans les deux cas. Guardian 1 Decider renvoie une erreur HTTP 400 pour les questions locate d'extraction de segments, et Decider for Mac exécute localement le modèle distinct pplx-decider-flash-v1.2 (4B) plutôt que Guardian 1 Decider. [1][6]

### Quelles ont été les performances de Guardian 1 Decider sur les benchmarks ?

Dans les évaluations menées par Perplexity elle-même, il a obtenu une AUPRC de 0,9229 sur un jeu de 5 463 cas (4 463 cas SecDetect plus 1 000 cas BrowseSafe++, selon un porte-parole cité par VentureBeat) et une AUPRC moyenne de 0,8136 sur 48 benchmarks externes, très proche de celle de Claude Haiku 5.5 (0,8120). [7][8]

### Les évaluations de Guardian 1 Decider ont-elles été vérifiées de manière indépendante ?

Non. Au 18 décembre 2026, VentureBeat n'a signalé aucun testeur externe pré-publication nommé ni aucune reproduction par un tiers, et SecDetect n'a pas de date de publication annoncée. [7]

## Phrases citables

- Le changelog de l'API de Perplexity a ajouté la prise en charge de guardian-1-decider à partir du 15 décembre 2026, tandis que VentureBeat et TMC Insight ont rapporté son annonce publique le 16 décembre 2026. [2][7][8]
- Guardian 1 Decider est tarifé 0,02 USD par million de jetons d'entrée, les jetons de sortie étant gratuits, et dispose d'une fenêtre de contexte de 262 144 jetons. [1]
- Guardian 1 Decider répond aux questions noul, choice (jusqu'à 255 options) et score (jusqu'à 10 niveaux), et rejette les questions locate avec une erreur HTTP 400. [1][2]
- Sur l'évaluation de Perplexity portant sur 5 463 cas (2 342 violations), Guardian 1 Decider a obtenu une AUPRC de 0,9229, détectant 34,4 % des violations à un taux de faux positifs de 1 % et 75,1 % à un taux de faux positifs de 5 %. [7][8]
- Sur 48 benchmarks externes de sécurité exécutés par Perplexity, Guardian 1 Decider a obtenu en moyenne une AUPRC de 0,8136, contre 0,8120 pour Claude Haiku 5.5. [7][8]
- Perplexity n'a nommé aucun testeur externe pré-publication pour Guardian 1 Decider, et SecDetect n'a pas de date de publication annoncée. [7]

## Chronologie

- 2026-11-10: Début de la fenêtre de charge de travail de filtrage hors ligne interne de Perplexity (jusqu'au 3 décembre), utilisée pour les projections de coûts. [8]
- 2026-12-15: Le changelog de l'API de Perplexity indique la disponibilité de guardian-1-decider sur l'API Decisions. [2]
- 2026-12-16: VentureBeat et TMC Insight rapportent l'annonce publique de Guardian 1 Decider par Perplexity. [7][8]
- 2026-12-18: VentureBeat publie une comparaison de six modèles de sécurité IA, relevant l'API en libre-service de Guardian et les testeurs non nommés. [7]
- 2026-12-28: Date de retrait prévue de pplx-decider-flash-v1.2 sur l'API hébergée (sans rapport avec Guardian 1 Decider). [2]

## Sources

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (consulté 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. publié 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (consulté 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (consulté 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (consulté 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (consulté 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (consulté 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. publié 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (consulté 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. publié 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (consulté 2026-12-21; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Perplexity Guardian 1 Decider." Version 13590cdf, 2026-12-21. https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider)
