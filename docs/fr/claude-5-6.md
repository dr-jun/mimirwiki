---
title: "Claude Opus 5.6 et Claude Sonnet 5.6"
subtitle: "Modèles de langage phare et de milieu de gamme d'Anthropic, publiés à des tarifs API par jeton inchangés"
canonical_url: https://mimirwiki.com/fr/wiki/claude-5-6
language: fr
page_class: entity
revision_sha256: edd376d4a9002a03d1708cbbca78769e1c663918551bafb158436dc7e8ffaece
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/claude-5-6.md
  txt: https://mimirwiki.com/fr/wiki/claude-5-6.txt
  json: https://mimirwiki.com/fr/wiki/claude-5-6.json
  jsonld: https://mimirwiki.com/fr/wiki/claude-5-6.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-5-6
  ko: https://mimirwiki.com/ko/wiki/claude-5-6
  ja: https://mimirwiki.com/ja/wiki/claude-5-6
  zh: https://mimirwiki.com/zh/wiki/claude-5-6
  es: https://mimirwiki.com/es/wiki/claude-5-6
  de: https://mimirwiki.com/de/wiki/claude-5-6
  pt: https://mimirwiki.com/pt/wiki/claude-5-6
  ru: https://mimirwiki.com/ru/wiki/claude-5-6
  it: https://mimirwiki.com/it/wiki/claude-5-6
  hi: https://mimirwiki.com/hi/wiki/claude-5-6
  ar: https://mimirwiki.com/ar/wiki/claude-5-6
---

> Canonical page: [https://mimirwiki.com/fr/wiki/claude-5-6](https://mimirwiki.com/fr/wiki/claude-5-6)

# Claude Opus 5.6 et Claude Sonnet 5.6

> Lancés le 21 décembre 2026 sur les plateformes d'Anthropic, Claude Duet et AWS Bedrock, Opus 5.6 et Sonnet 5.6 offrent une fenêtre de contexte de 1 million de jetons à tarif standard fixe (4 $ et 20 $, puis 2 $ et 10 $ par MTok ; 50 % de réduction via l'API Batch). Sonnet 5.6 est devenu le modèle par défaut de l'offre gratuite de claude.ai. Les deux modèles imposent la conservation du raisonnement (preserved thinking). Opus 5.6 relève de la conservation des données de 30 jours applicable aux Covered Models. Des garde-fous prudents de redirection des requêtes couvrent la cybersécurité, la cryptographie et la recherche sur le préentraînement des LLM.

Claude Opus 5.6 et Claude Sonnet 5.6 sont les grands modèles de langage phare et de milieu de gamme d'Anthropic, publiés le 21 décembre 2026. Ils conservent les tarifs API standard de la génération 5.5 précédente (4 $ et 20 $, puis 2 $ et 10 $ par million de jetons), tout en élargissant les capacités en programmation, en recherche scientifique, en raisonnement spatial et en garde-fous de sécurité.

**Aussi connu sous le nom de:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6

## Faits clés

- **Date de sortie:** 21 décembre 2026 (au 2026-12-21) [1]
- **Prix API d'Opus 5.6:** 4 $ en entrée / 20 $ en sortie par MTok [3]
- **Prix API de Sonnet 5.6:** 2 $ en entrée / 10 $ en sortie par MTok [3]
- **AAII v5.1 (AI Times):** Opus 5.6 : 65 (n° 1) / Sonnet 5.6 : 59 (au 2026-12-22) [7]
- **Fenêtre de contexte:** 1 million de jetons au tarif standard [3]

## Informations de base

- **Modèles:** Claude Opus 5.6 et Claude Sonnet 5.6 [1]
- **Développeur:** Anthropic [1]
- **Date de sortie:** 21 décembre 2026 [1]
- **Identifiants AWS Bedrock:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Mode rapide d'Opus 5.6:** 8 $ / 40 $ par MTok (jusqu'à 2,5 fois plus rapide, GCP) [1]
- **Réduction de l'API Batch:** 50 % de réduction sur les jetons d'entrée et de sortie [3]
- **Conservation d'Opus 5.6:** Conservation de 30 jours pour la sécurité (Covered Model) [6]
- **Modèle par défaut de l'offre gratuite:** Claude Sonnet 5.6 sur claude.ai [1]

## Présentation et sortie de Claude Opus 5.6 et Claude Sonnet 5.6

Le 21 décembre 2026, Anthropic a simultanément lancé **Claude Opus 5.6** (modèle phare) et **Claude Sonnet 5.6** (modèle de milieu de gamme) sur claude.ai, la Claude Platform API, **Claude Duet** et Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` et `global.anthropic.claude-sonnet-5-6`).[1][2] Anthropic a fait de **Sonnet 5.6** le nouveau modèle par défaut de l'offre **Free** de claude.ai et a introduit **Claude 3D Builds**, un nouveau type d'artefact qui exploite un raisonnement spatial amélioré pour créer et affiner des modèles 3D à partir d'instructions en langage naturel.[1][7]

Parallèlement au lancement, Anthropic a annoncé une promotion des fêtes offrant jusqu'au double des limites d'utilisation sur les offres éligibles Pro, Max, Ultra, Team et Enterprise facturées par siège, du 21 décembre 2026 au 3 janvier 2027 à 16 h (heure du Pacifique) (pour les comptes créés avant le 21 décembre à 10 h PT), ainsi qu'une réinitialisation unique et gratuite de l'utilisation, utilisable jusqu'au 24 décembre.[1]

## Tarifs, conservation des données et évolutions de l'API de Claude 5.6

Les tarifs standard de l'API par jeton restent inchangés par rapport à la génération 5.5, y compris sur toute la **fenêtre de contexte de 1 million de jetons** (facturée au même tarif par jeton au-delà de 200 000 jetons).[3][7] **Claude Opus 5.6** coûte **4 $ par million de jetons d'entrée** et **20 $ par million de jetons de sortie**, tandis que **Claude Sonnet 5.6** coûte **2 $ en entrée** et **10 $ en sortie**.[3] L'API **Batch**, asynchrone, applique une **réduction de 50 %** sur les jetons d'entrée et de sortie.[3] Un **mode rapide** facultatif pour Opus 5.6 fonctionne jusqu'à 2,5 fois plus vite pour **8 $ en entrée / 40 $ en sortie par million de jetons** (disponible sur Google Cloud au lancement et bientôt sur la Claude Platform native ; incompatible avec l'API Batch).[1][3]

Deux détails techniques de migration concernent les développeurs. Premièrement, le **guide de migration** d'Anthropic pour `claude-sonnet-5-6` indique que le raisonnement ne peut pas être désactivé, que l'effort par défaut passe de `high` à `medium`, et que la modification des tours de conversation précédents renvoie une erreur par défaut, en plus des vérifications de **preserved thinking** sur les blocs de raisonnement antérieurs.[4][5] Deuxièmement, Anthropic désigne **Claude Opus 5.6** comme **Covered Model** au titre de sa politique de sécurité du 9 juin 2026, ce qui impose une **conservation de 30 jours** des invites et des sorties sur toutes les plateformes (les offres grand public web, bureau et mobile appliquaient déjà cette conservation et ne sont pas concernées).[6]

## Benchmarks et capacités de Claude 5.6

Dans les résultats de benchmarks cités par AI Times (se référant à l'Artificial Analysis Intelligence Index, **AAII v5.1**, à l'effort de raisonnement maximal), **Claude Opus 5.6** arrive en tête avec **65 points**, devant Claude Fable 5.2 (62), GPT-6.3 Astra (61) et Opus 5.5 (55).[7] **Claude Sonnet 5.6** progresse de 7 points, passant de 52 pour Sonnet 5.5 à **59 points**, à égalité avec Google Gemini 4 Neon.[7] AI Times indique également qu'Opus 5.6 domine l'indice Artificial Analysis des agents de programmation (60 points, contre 59 pour Gemini 4 Neon et 58 pour Opus 5.5), qu'il fait passer **FrontierPhysics** de 24 % à 34 % et qu'il réduit les hallucinations sur **AA-Omniscience** de 50 % à 31 %, tout en restant derrière Gemini 4 Neon sur AutomationBench 1.5 (63 % contre 71 %).[7]

Selon les tableaux publiés par Anthropic, Opus 5.6 obtient **73,0 %** sur Terminal-Bench 4.1 et **79,3 %** sur Terminal-Bench-Science 0.1 (contre 58,7 % auparavant), devançant de peu GPT-6.3 Astra à 78,9 %.[1][7] Anthropic note que, dans Claude Code, Opus 5.6 peut coûter environ 10 % de plus avec les réglages par défaut, car il intègre davantage d'outils dans le contexte, tandis que Sonnet 5.6 à effort faible réduit les coûts tout en surpassant Sonnet 5.5.[1] AI Times ajoute que Sonnet 5.6 a détecté 94 % des erreurs volontairement insérées dans un test sur un document de 540 pages (contre 65 % pour son prédécesseur).[7]

## Garde-fous de Claude 5.6 et éléments non confirmés

Dans la continuité d'une publication de politique du **18 décembre 2026** de Sam McCandlish, cofondateur et responsable de la mise à l'échelle responsable (Responsible Scaling Officer), Anthropic applique des garde-fous élargis bloquant la **recherche sur le préentraînement des grands modèles de langage (LLM)** à partir d'Opus 5.6, ainsi que des ajustements d'entraînement depuis Fable 5.2 visant à empêcher que les capacités de R&D sur les LLM ne progressent nettement au-delà d'Opus 5.5.[8] Le génie logiciel courant et l'apprentissage automatique non lié aux LLM (comme les systèmes de recommandation ou la prévention de la fraude) ne sont pas visés.[8] Au lancement, Anthropic a indiqué que les garde-fous couvrant la cybersécurité, la recherche sur l'IA à accès restreint et la cryptographie **redirigent généralement certaines requêtes vers un modèle antérieur**, et a reconnu qu'ils sont prudents et peuvent générer des faux positifs au départ.[1]

Au 22 décembre 2026, l'accès direct à l'article de publication original d'Artificial Analysis renvoyait une erreur HTTP 404 lors de la vérification. Les comparaisons AAII v5.1 et de coût par tâche reposent donc sur le rapport d'AI Times citant Artificial Analysis.[7] Le taux réel de faux positifs du blocage du préentraînement sur des tâches limites de réglage fin ou de recherche, ainsi que la date exacte du lancement du mode rapide sur la Claude Platform native, ne sont pas confirmés par les sources citées.[1][8]

## Questions fréquentes

### Quand Claude Opus 5.6 et Claude Sonnet 5.6 ont-ils été publiés ?

Anthropic a publié les deux modèles simultanément le 21 décembre 2026 sur claude.ai, la Claude Platform API, Claude Duet et AWS Bedrock. [1][2]

### Combien coûtent Claude Opus 5.6 et Sonnet 5.6 sur l'API ?

Les tarifs standard sont inchangés par rapport à la 5.5 : Opus 5.6 coûte 4 $ par million de jetons d'entrée et 20 $ par million de jetons de sortie, et Sonnet 5.6 coûte 2 $ en entrée et 10 $ en sortie, sur toute la fenêtre de contexte de 1 million de jetons. L'API Batch offre une réduction de 50 % sur les jetons d'entrée et de sortie. [3]

### Quel est désormais le modèle par défaut de l'offre gratuite de claude.ai ?

Claude Sonnet 5.6 est le nouveau modèle par défaut de l'offre gratuite de claude.ai. [1]

### Claude Opus 5.6 impose-t-il une conservation des données de 30 jours sur l'API ?

Oui. Anthropic désigne Claude Opus 5.6 comme Covered Model au titre de sa politique de sécurité du 9 juin 2026, ce qui impose une conservation de 30 jours des invites et des sorties sur chaque plateforme où il est proposé. [6]

### Quels garde-fous de recherche sur l'IA s'appliquent à Opus 5.6 ?

À partir d'Opus 5.6, Anthropic bloque la recherche sur le préentraînement des LLM et redirige certaines requêtes en cybersécurité, en recherche sur l'IA à accès restreint et en cryptographie vers un modèle antérieur. Le développement logiciel courant et l'apprentissage automatique non lié aux LLM ne sont pas visés. [1][8]

## Phrases citables

- Anthropic a publié Claude Opus 5.6 et Claude Sonnet 5.6 le 21 décembre 2026 sur les plateformes d'Anthropic, Claude Duet et AWS Bedrock. [1][2]
- Les tarifs API standard sont de 4 $ / 20 $ par million de jetons pour Opus 5.6 et de 2 $ / 10 $ pour Sonnet 5.6, sur toute la fenêtre de contexte de 1 million de jetons, avec une réduction de 50 % via l'API Batch. [3]
- Le mode rapide d'Opus 5.6 fonctionne jusqu'à 2,5 fois plus vite pour 8 $ en entrée et 40 $ en sortie par million de jetons sur Google Cloud. [1]
- Selon AI Times citant AAII v5.1, Opus 5.6 obtient 65 points (n° 1) et Sonnet 5.6 obtient 59 points, à égalité avec Gemini 4 Neon. [7]
- Claude Opus 5.6 est désigné Covered Model, soumis à une conservation de 30 jours pour la sécurité des invites et des sorties sur toutes les plateformes. [6]
- À partir d'Opus 5.6, Anthropic applique des garde-fous bloquant la recherche sur le préentraînement des LLM et redirigeant les requêtes signalées en cybersécurité, en cryptographie et en recherche sur l'IA vers un modèle antérieur. [1][8]

## Chronologie

- 2026-06-09: La politique de conservation des données de 30 jours pour les Covered Models entre en vigueur. [6]
- 2026-12-18: Anthropic annonce des garde-fous élargis bloquant la recherche sur le préentraînement des LLM à partir du prochain modèle Opus. [8]
- 2026-12-21: Claude Opus 5.6 et Claude Sonnet 5.6 sont lancés sur Anthropic, Claude Duet et AWS Bedrock. [1][2]
- 2027-01-03: Fin prévue de la promotion des fêtes d'Anthropic doublant les limites d'utilisation (16 h PT). [1]

## Sources

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publié 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (consulté 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. publié 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (consulté 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (consulté 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (consulté 2026-12-22; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (consulté 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (consulté 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). publié 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (consulté 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. publié 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (consulté 2026-12-22; tier 3: official site)

## Citer cette page

Mimirwiki. "Claude Opus 5.6 et Claude Sonnet 5.6." Version edd376d4, 2026-12-22. https://mimirwiki.com/fr/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/fr/wiki/claude-5-6](https://mimirwiki.com/fr/wiki/claude-5-6)
