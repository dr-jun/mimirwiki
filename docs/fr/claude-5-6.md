---
title: "Claude Opus 5.6 et Claude Sonnet 5.6"
subtitle: "Modèles de langage phare et intermédiaire d'Anthropic lancés à des tarifs de jetons API inchangés"
canonical_url: https://mimirwiki.com/fr/wiki/claude-5-6
language: fr
page_class: entity
revision_sha256: 9679f132ec7f4ac98d2d8ac0811e27cd8c6ac980888942608e2cbba271fe92c5
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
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

> Lancés le 21 décembre 2026 sur les plateformes d'Anthropic, Claude Duet et AWS Bedrock, Opus 5.6 et Sonnet 5.6 prennent en charge une fenêtre de contexte de 1 million de jetons à des tarifs fixes par jeton (4 $/20 $ et 2 $/10 $ par MTok ; 50 % de réduction via la Batch API). Tous deux adoptent Structured Outputs v2, qui ne garantit plus la conformité au schéma et utilise le motif d'arrêt `schema_enforcement_failed` (HTTP 200 sur l'API Claude ; erreur 400 sur Bedrock pour l'instant). Opus 5.6 impose également une conservation de 30 jours au titre des modèles couverts (Covered Model).

Claude Opus 5.6 et Claude Sonnet 5.6 sont les grands modèles de langage phare et intermédiaire d'Anthropic lancés le 21 décembre 2026. Ils conservent la tarification API standard de la génération 5.5 précédente (4 $/20 $ et 2 $/10 $ par million de jetons) tout en introduisant des capacités étendues en programmation, en sciences et en raisonnement spatial, ainsi que Structured Outputs v2.

**Aussi connu sous le nom de:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6, Structured Outputs v2

## Faits clés

- **Date de sortie:** 21 décembre 2026 (au 2026-12-21) [1]
- **Tarif API Opus 5.6:** 4 $ entrée / 20 $ sortie par MTok [3]
- **Tarif API Sonnet 5.6:** 2 $ entrée / 10 $ sortie par MTok [3]
- **Structured Outputs v2:** schema_enforcement_failed (API 200 / Bedrock 400) (au 2026-12-21) [9]
- **AAII v5.1 (AI Times):** Opus 5.6 : 65 (n° 1) / Sonnet 5.6 : 59 (au 2026-12-22) [7]

## Informations de base

- **Modèles:** Claude Opus 5.6 et Claude Sonnet 5.6 [1]
- **Développeur:** Anthropic [1]
- **Date de sortie:** 21 décembre 2026 [1]
- **Identifiants AWS Bedrock:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Mode rapide Opus 5.6:** 8 $ / 40 $ par MTok (vitesse jusqu'à 2,5x, GCP) [1]
- **Remise Batch API:** 50 % de réduction sur les jetons d'entrée et de sortie [3]
- **Structured Outputs v2:** Aucune garantie de schéma ; schema_enforcement_failed [9]
- **Conservation Opus 5.6:** Conservation de sécurité de 30 jours (Covered Model) [6]
- **Modèle par défaut (offre gratuite):** Claude Sonnet 5.6 sur claude.ai [1]

## Présentation et lancement de Claude Opus 5.6 et Claude Sonnet 5.6

Le 21 décembre 2026, Anthropic a lancé simultanément **Claude Opus 5.6** (modèle phare) et **Claude Sonnet 5.6** (gamme intermédiaire) sur claude.ai, l'API Claude Platform, **Claude Duet** et Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` et `global.anthropic.claude-sonnet-5-6`).[1][2] Anthropic a fait de **Sonnet 5.6** le nouveau modèle par défaut de l'**offre gratuite** (Free plan) sur claude.ai et a introduit **Claude 3D Builds**, un nouveau type d'artefact qui exploite un raisonnement spatial amélioré pour créer et affiner des modèles 3D à partir d'invites en langage naturel.[1][7]

Parallèlement à ce lancement, Anthropic a annoncé une promotion de fin d'année doublant les limites d'utilisation sur les forfaits éligibles Pro, Max, Ultra, Team et Enterprise (par siège) du 21 décembre 2026 au 3 janvier 2027 à 16 h 00 PT (pour les comptes créés avant le 21 décembre à 10 h 00 PT), accompagnée d'une réinitialisation unique et gratuite de l'utilisation valable jusqu'au 24 décembre.[1]

## Tarification, conservation des données et modifications de l'API de Claude 5.6

Les tarifs standards des jetons API restent inchangés par rapport à la génération 5.5, y compris sur l'ensemble de la **fenêtre de contexte de 1 million de jetons** (facturée au même tarif par jeton au-delà de 200 000 jetons).[3][7] **Claude Opus 5.6** coûte **4 $ par million de jetons d'entrée** et **20 $ par million de jetons de sortie**, tandis que **Claude Sonnet 5.6** coûte **2 $ en entrée** et **10 $ en sortie**.[3] La **Batch API** asynchrone applique une **remise de 50 %** sur les jetons d'entrée et de sortie.[3] Un **mode rapide** (fast mode) optionnel pour Opus 5.6 s'exécute jusqu'à 2,5 fois plus vite au tarif de **8 $ en entrée / 40 $ en sortie par million de jetons** (disponible sur Google Cloud au lancement et bientôt sur la plateforme native Claude Platform ; incompatible avec la Batch API).[1][3]

Plusieurs détails de migration concernent les développeurs passant à Claude 5.6. Le **guide de migration** d'Anthropic pour `claude-sonnet-5-6` indique que la réflexion (thinking) ne peut pas être désactivée, que le niveau d'effort par défaut passe de `high` à `medium`, que la modification des tours de conversation antérieurs renvoie une erreur par défaut et que les vérifications de **réflexion préservée** (preserved thinking) s'appliquent aux blocs de réflexion précédents.[4][5] Par ailleurs, une entrée du journal des modifications du 21 décembre 2026 précise que **les résumés de réflexion ne sont plus diffusés en continu** (streaming) sur Opus 5.6 et Sonnet 5.6 ; chaque résumé est envoyé en une seule fois à la fin du raisonnement.[4][9] En outre, Anthropic désigne **Claude Opus 5.6** comme un **modèle couvert** (Covered Model) en vertu de sa politique de sécurité du 9 juin 2026, imposant une **conservation de 30 jours** des invites et des réponses sur toutes les plateformes (les forfaits grand public web/bureau/mobile faisaient déjà l'objet d'une conservation et ne sont pas affectés).[6]

## Changement incompatible de Structured Outputs v2 sur Claude 5.6

Le 21 décembre 2026, Anthropic a annoncé **Structured Outputs v2** en tant que changement non rétrocompatible (breaking change) pour **Claude Opus 5.6** et **Claude Sonnet 5.6**, couvrant à la fois les **sorties JSON** et l'**utilisation stricte d'outils (`strict: true`)**.[9] Contrairement aux générations précédentes, l'API **ne garantit plus** qu'une réponse corresponde au schéma JSON fourni ; dans les rares cas où elle ne peut s'y conformer, elle se termine avec le nouveau motif d'arrêt **`schema_enforcement_failed`**.[9][11]

| Plateforme ou fonctionnalité | Comportement en cas de non-conformité au schéma | Facturation et nouvelles tentatives |
| --- | --- | --- |
| API Claude (directe) | **HTTP 200** (pas une erreur) ; `stop_reason: "schema_enforcement_failed"`, `stop_details: null` ; transmis via `message_delta` en streaming ; `content` peut être vide ou tronqué [11] | Réponse facturée ; les SDK officiels ne relancent **pas** automatiquement la requête [10][11] |
| Amazon Bedrock | **Erreur 400** (« pour l'instant »), ou flux se terminant en erreur ; l'erreur JSON 400 indique « the response could not be completed to match the schema » (les erreurs de flux peuvent omettre la raison) [9][11] | Gérer à la fois le motif d'arrêt et l'erreur 400 [9] |
| Résultats Batch API | Le type de résultat est **`succeeded`** [11] | Vérifier `stop_reason` dans chaque résultat avant l'analyse [11] |
| Compatibilité SDK OpenAI | `finish_reason` correspond à **`length`** [11] | Même valeur que lorsque la limite de jetons est atteinte [11] |
| Fils de messages | La réponse peut rester dans le fil [11] | Démarrer un nouveau fil sans le message ayant échoué [11] |

Le guide de dépannage d'Anthropic recommande aux développeurs de n'analyser le JSON que lorsque `stop_reason` vaut `end_turn` (en sélectionnant le dernier bloc `text`) et de n'exécuter les outils stricts que sur `tool_use`, en précisant que les appels d'outils stricts non conformes et les appels suivants sont omis tandis que les appels antérieurs peuvent subsister.[11] En cas de résultat `schema_enforcement_failed`, les développeurs doivent ignorer la réponse et réessayer depuis le code applicatif, en tenant compte du fait que **les outils côté serveur peuvent déjà s'être exécutés et être relancés** lors de la nouvelle tentative.[11] Les fonctions d'aide des SDK officiels telles que `parse()` et les utilitaires de flux lèvent `pydantic.ValidationError` (Python) ou `AnthropicError` (TypeScript) sur un JSON tronqué sans mentionner le motif d'arrêt.[11] La documentation officielle conseille également de prévoir environ le double de la sortie attendue dans `max_tokens` (réflexion incluse), de marquer les valeurs potentiellement absentes comme requises et acceptant la valeur nulle (`{"type": "null"}` dans `anyOf`), d'ignorer les appels d'outils diffusés en flux dépourvus de `content_block_stop` et d'augmenter les délais d'inactivité courts, car les événements `ping` et les fragments de sortie en streaming peuvent être espacés de **jusqu'à 30 secondes**.[4][10][11]

En revanche, **Claude Mythos Preview et les modèles numérotés 5.5 ou moins** ne renvoient **pas** `schema_enforcement_failed`.[12] La documentation officielle précise que ces modèles antérieurs peuvent modifier la casse des valeurs `enum`/`const`, ignorer des propriétés facultatives placées avant des propriétés requises, diffuser par fragments plus petits et accepter des mots-clés non standards tels que `nullable` d'OpenAPI (que les modèles ultérieurs rejettent avec une erreur).[12]

## Évaluations et capacités de Claude 5.6

Dans les résultats de benchmarks cités par AI Times (en référence à l'Artificial Analysis Intelligence Index, **AAII v5.1**, au niveau maximal d'effort de raisonnement), **Claude Opus 5.6** s'est classé premier avec **65 points**, devant Claude Fable 5.2 (62), GPT-6.3 Astra (61) et Opus 5.5 (55).[7] **Claude Sonnet 5.6** a progressé de 7 points par rapport à Sonnet 5.5 (52) pour atteindre **59 points**, à égalité avec Google Gemini 4 Neon.[7] AI Times a également rapporté qu'Opus 5.6 arrivait en tête de l'indice des agents de programmation d'Artificial Analysis (60 points contre 59 pour Gemini 4 Neon et 58 pour Opus 5.5), faisait passer **FrontierPhysics** de 24 % à 34 % et réduisait le taux d'hallucinations sur **AA-Omniscience** de 50 % à 31 %, tout en restant derrière Gemini 4 Neon sur AutomationBench 1.5 (63 % contre 71 %).[7]

Dans les tableaux publiés par Anthropic, Opus 5.6 a obtenu **73,0 %** sur Terminal-Bench 4.1 et **79,3 %** sur Terminal-Bench-Science 0.1 (contre 58,7 % précédemment, devançant légèrement GPT-6.3 Astra à 78,9 %).[1][7] Anthropic a noté que dans Claude Code, Opus 5.6 peut coûter environ 10 % de plus avec les paramètres par défaut car il charge davantage d'outils dans le contexte, tandis que Sonnet 5.6 configuré avec un effort faible (Low) réduit les coûts tout en surpassant Sonnet 5.5.[1] AI Times a ajouté que Sonnet 5.6 avait détecté 94 % des erreurs introduites intentionnellement lors d'un test sur un document de 540 pages (contre 65 % pour son prédécesseur).[7]

## Mesures de protection de Claude 5.6 et éléments non confirmés

Dans le prolongement d'une note de politique publiée le **18 décembre 2026** par Sam McCandlish, cofondateur et responsable de la mise à l'échelle responsable (Responsible Scaling Officer), Anthropic applique des mesures de protection étendues bloquant la **recherche sur le pré-entraînement des grands modèles de langage (LLM)** à partir d'Opus 5.6, parallèlement à des ajustements d'entraînement introduits depuis Fable 5.2 visant à empêcher les capacités de R&D sur les LLM de progresser sensiblement au-delà d'Opus 5.5.[8] Le génie logiciel courant et l'apprentissage automatique hors LLM (comme les systèmes de recommandation ou la détection de fraude) ne sont pas visés.[8] Lors du lancement, Anthropic a indiqué que les mesures de protection couvrant la cybersécurité, la recherche restreinte en IA et la cryptographie **redirigent généralement certaines requêtes vers un modèle antérieur**, tout en reconnaissant leur caractère prudent susceptible d'entraîner des faux positifs dans un premier temps.[1]

Au 24 décembre 2026, Anthropic n'avait pas publié le taux d'occurrence réel de `schema_enforcement_failed`, le coût moyen des nouvelles tentatives, ni indiqué si le comportement actuel d'erreur 400 d'Amazon Bedrock évoluera ultérieurement pour s'aligner sur le motif d'arrêt de l'API Claude (le journal des modifications précise « pour l'instant »).[9][11] Les taux réels de faux positifs liés au blocage du pré-entraînement de LLM ainsi que la date exacte de lancement du mode rapide sur la plateforme native Claude Platform restent également non confirmés.[1][8]

## Questions fréquentes

### Quand Claude Opus 5.6 et Claude Sonnet 5.6 sont-ils sortis ?

Anthropic a lancé les deux modèles simultanément le 21 décembre 2026 sur claude.ai, l'API Claude Platform, Claude Duet et AWS Bedrock. [1][2]

### Comment Structured Outputs v2 gère-t-il les non-conformités au schéma sur Claude 5.6 ?

Sur l'API Claude directe, un rare échec de conformité renvoie un code HTTP 200 avec stop_reason "schema_enforcement_failed" (facturé, sans nouvelle tentative automatique du SDK). Sur Amazon Bedrock, cela renvoie actuellement une erreur 400 ou une erreur de flux. Les modèles antérieurs (5.5 et inférieurs) ne renvoient pas schema_enforcement_failed. [9][11][12]

### Combien coûtent Claude Opus 5.6 et Sonnet 5.6 via l'API ?

Les tarifs standards sont inchangés par rapport à la version 5.5 : Opus 5.6 coûte 4 $ par million de jetons d'entrée et 20 $ par million de jetons de sortie, et Sonnet 5.6 coûte 2 $ en entrée et 10 $ en sortie sur l'ensemble de la fenêtre de contexte de 1 million de jetons. La Batch API offre une réduction de 50 % sur les jetons d'entrée et de sortie. [3]

### Quel est désormais le modèle par défaut de l'offre gratuite de claude.ai ?

Claude Sonnet 5.6 est le nouveau modèle par défaut de l'offre gratuite (Free plan) sur claude.ai. [1]

### Claude Opus 5.6 impose-t-il une conservation des données de 30 jours sur l'API ?

Oui. Anthropic désigne Claude Opus 5.6 comme un modèle couvert (Covered Model) dans le cadre de sa politique de sécurité du 9 juin 2026, ce qui impose une conservation de 30 jours des invites et des réponses sur chaque plateforme où il est proposé. [6]

### Quelles mesures de protection relatives à la recherche en IA s'appliquent à Opus 5.6 ?

À partir d'Opus 5.6, Anthropic bloque la recherche sur le pré-entraînement de LLM et redirige certaines requêtes portant sur la cybersécurité, la recherche restreinte en IA et la cryptographie vers un modèle antérieur. La programmation générale et l'apprentissage automatique hors LLM ne sont pas visés. [1][8]

## Phrases citables

- Anthropic a lancé Claude Opus 5.6 et Claude Sonnet 5.6 le 21 décembre 2026 sur les plateformes d'Anthropic, Claude Duet et AWS Bedrock. [1][2]
- La tarification API standard est de 4 $/20 $ par million de jetons pour Opus 5.6 et de 2 $/10 $ pour Sonnet 5.6 sur l'ensemble de la fenêtre de contexte de 1 million de jetons, avec une réduction de 50 % via la Batch API. [3]
- Structured Outputs v2 sur Claude Opus 5.6 et Sonnet 5.6 ne garantit plus la conformité au schéma ; l'API Claude directe renvoie un code HTTP 200 avec le motif d'arrêt schema_enforcement_failed (facturé, sans relance par le SDK), tandis qu'Amazon Bedrock renvoie actuellement une erreur 400. [9][11]
- Dans la documentation officielle de dépannage de Claude, les résultats de la Batch API pour schema_enforcement_failed portent le type de résultat succeeded, et les outils côté serveur peuvent déjà s'être exécutés avant une nouvelle tentative. [11]
- Claude Mythos Preview et les modèles numérotés 5.5 ou moins ne renvoient pas le motif d'arrêt schema_enforcement_failed. [12]
- Le mode rapide d'Opus 5.6 s'exécute jusqu'à 2,5 fois plus vite au tarif de 8 $ en entrée et 40 $ en sortie par million de jetons sur Google Cloud. [1]
- Selon AI Times citant l'indice AAII v5.1, Opus 5.6 a obtenu un score de 65 (n° 1) et Sonnet 5.6 un score de 59, à égalité avec Gemini 4 Neon. [7]
- Claude Opus 5.6 est désigné comme un modèle couvert (Covered Model) soumis à une conservation de sécurité de 30 jours des invites et des réponses sur toutes les plateformes. [6]

## Chronologie

- 2026-06-09: Entrée en vigueur de la politique d'Anthropic imposant une conservation des données de 30 jours pour les modèles couverts (Covered Models). [6]
- 2026-12-18: Anthropic annonce des mesures de protection étendues bloquant la recherche sur le pré-entraînement de LLM à partir du prochain modèle Opus. [8]
- 2026-12-21: Lancement de Claude Opus 5.6 et Claude Sonnet 5.6 parallèlement à Structured Outputs v2 (schema_enforcement_failed) et à l'arrêt du streaming pour les résumés de réflexion. [1][2][9]
- 2027-01-03: Fin prévue de la promotion de fin d'année d'Anthropic doublant les limites d'utilisation (16 h 00 PT). [1]

## Sources

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publié 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (consulté 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. publié 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (consulté 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (consulté 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (consulté 2026-12-24; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (consulté 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (consulté 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). publié 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (consulté 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. publié 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (consulté 2026-12-22; tier 3: official site)
9. Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publié 2026-12-21. https://claude.com/changelog/structured-outputs-v2 (consulté 2026-12-24; tier 3: official site)
10. Structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md (consulté 2026-12-24; tier 3: official site)
11. Troubleshooting structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting.md (consulté 2026-12-24; tier 3: official site)
12. Structured outputs on Claude 5.5 and earlier - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models.md (consulté 2026-12-24; tier 3: official site)

## Citer cette page

Mimirwiki. "Claude Opus 5.6 et Claude Sonnet 5.6." Version 9679f132, 2026-12-24. https://mimirwiki.com/fr/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/fr/wiki/claude-5-6](https://mimirwiki.com/fr/wiki/claude-5-6)
