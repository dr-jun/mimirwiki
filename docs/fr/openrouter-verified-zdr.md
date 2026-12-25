---
title: "OpenRouter ZDR vérifié (Verified ZDR)"
subtitle: "Niveau de conservation zéro des données (ZDR) à assurance renforcée, sondes canari et inférence chiffrée :tee, annoncés par OpenRouter en décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr
language: fr
page_class: entity
revision_sha256: 1e91b66a26611f85f32f4291f07606808bab226d9105c882fa75a31fe2aaafa9
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr.md
  txt: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr.txt
  json: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr.json
  jsonld: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr.jsonld
translations:
  en: https://mimirwiki.com/wiki/openrouter-verified-zdr
  ko: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr
  ja: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr
  zh: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr
  es: https://mimirwiki.com/es/wiki/openrouter-verified-zdr
  de: https://mimirwiki.com/de/wiki/openrouter-verified-zdr
  pt: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr
  ru: https://mimirwiki.com/ru/wiki/openrouter-verified-zdr
  it: https://mimirwiki.com/it/wiki/openrouter-verified-zdr
  hi: https://mimirwiki.com/hi/wiki/openrouter-verified-zdr
  ar: https://mimirwiki.com/ar/wiki/openrouter-verified-zdr
---

> Canonical page: [https://mimirwiki.com/fr/wiki/openrouter-verified-zdr](https://mimirwiki.com/fr/wiki/openrouter-verified-zdr)

# OpenRouter ZDR vérifié (Verified ZDR)

> À la suite des incidents de traitement de données chez certains fournisseurs survenus en novembre 2026, OpenRouter a introduit un modèle de politique de données à quatre niveaux (en vigueur le 24 décembre 2026 selon les publications de l'entreprise), lancé le ZDR vérifié sur 127 modèles dès le premier jour (gratuit sur toutes les formules, activable par l'utilisateur), activé des sondes canari sur 1 436 points de terminaison, publié des métadonnées de sécurité des fournisseurs et lancé des points de terminaison à enclave :tee sur 16 modèles. Toutes les normes de vérification et tous les chiffres sont fournis par OpenRouter lui-même.

OpenRouter ZDR vérifié (Verified ZDR) est un niveau de routage optionnel annoncé par le routeur de modèles d'IA OpenRouter le 21 décembre 2026, qui limite les requêtes API aux fournisseurs d'inférence à rétention zéro des données (ZDR) répondant à des exigences allant au-delà des seules promesses contractuelles : soit un audit indépendant trimestriel basé sur la définition ZDR d'OpenRouter, soit l'évaluation de la sécurité des fournisseurs de Stripe, associé à des sondes canaris automatisées et à la prise d'empreintes numériques.

**Aussi connu sous le nom de:** ZDR vérifié (Verified ZDR), ZDR OpenRouter (OpenRouter ZDR), OpenRouter :tee

## Faits clés

- **Date d'annonce:** 21 décembre 2026 (quatre niveaux en vigueur le 24 décembre 2026) (au 2026-12-21) [1]
- **Couverture au premier jour:** 127 modèles sur le ZDR vérifié (chiffre de l'entreprise ; option gratuite sur toutes les formules) (au 2026-12-21) [1]
- **Voies de qualification:** Audit indépendant trimestriel (Modal en premier) ou évaluation de sécurité des fournisseurs de Stripe [1]
- **Portée des sondes canari:** 1 436 points de terminaison pour 88 fournisseurs (nombre public d'points ZDR : 1 165 contre 1 162 selon deux publications) (au 2026-12-21) [3]
- **Points de terminaison chiffrés :tee:** 16 modèles chez 4 fournisseurs (NEAR AI, Chutes, Cohere, Tinfoil) ; sans solution de repli (au 2026-12-21) [4]

## Informations de base

- **Exploitant:** OpenRouter, Inc. [1]
- **Annonce:** 21 décembre 2026 [1]
- **Déploiement des niveaux de fournisseurs:** En vigueur le 24 décembre 2026 (4 niveaux) [2]
- **Comportement par défaut:** Option activable par l'utilisateur (les utilisateurs ZDR existants restent sur le ZDR standard) [1]
- **Prix:** Gratuit sur toutes les formules (déclaration d'OpenRouter) [2]
- **Premier fournisseur audité indépendamment:** Modal (au 2026-12-21) [1]
- **Alternative : évaluation de sécurité:** Évaluation de sécurité des fournisseurs de Stripe (par exemple Google Vertex, Amazon Bedrock, OpenAI) [1]
- **Total des fournisseurs répertoriés:** 105 fournisseurs d'inférence (58 étiquetés à conservation zéro) (au 2026-12-21) [5]
- **Inférence chiffrée (:tee):** Chiffrement entre OpenRouter et l'enclave (et non de bout en bout entre le client et l'enclave) [4]

## Contexte et déploiement de décembre 2026

OpenRouter a annoncé **ZDR vérifié (Verified ZDR)** en même temps que les sondes canari, la transparence en matière de sécurité des fournisseurs et les points de terminaison d'inférence chiffrée `:tee`, le **21 décembre 2026**, selon ses articles de blog officiels.[1][2][3][4][5] Selon une synthèse indépendante publiée par explainx.ai, ces changements ont suivi un avis d'incident d'OpenRouter daté du 22 novembre 2026, signalant que des chercheurs en sécurité avaient constaté que certains fournisseurs tiers d'inférence avaient compromis des données ou n'avaient pas respecté leurs politiques de données déclarées. OpenRouter a indiqué que ces constatations ne démontraient aucune violation de sa propre plateforme, et a déclaré avoir écarté trois fournisseurs et retiré 125 points de terminaison de l'éligibilité au ZDR.[7]

OpenRouter précise que la plupart des détails de vérification, la conception des audits et les chiffres de déploiement relèvent de son propre programme et non d'une norme sectorielle externe, et indique que **ZDR vérifié** est gratuit sur toutes les formules, en tant que paramètre de confidentialité activable par l'utilisateur.[1][2] Les utilisateurs ZDR existants ne sont pas automatiquement limités au ZDR vérifié : ils restent sur le ZDR standard (qui achemine les requêtes vers les points de terminaison standard et vérifiés), sauf s'ils activent l'option « ZDR vérifié uniquement ».[1]

## Niveaux de fournisseurs et qualification au ZDR vérifié

Selon l'annonce d'OpenRouter et la synthèse d'explainx.ai, OpenRouter classe les fournisseurs d'inférence en **quatre niveaux**, en vigueur à compter du **24 décembre 2026** :[2][7]

| Niveau | Description (selon OpenRouter / explainx.ai) |
| --- | --- |
| Provisoire | Classification par défaut ou initiale signalée par explainx.ai[7] |
| Conservation à des fins de sécurité | Surveillance des abus uniquement, jamais utilisée pour l'entraînement de modèles (synthèse d'explainx.ai)[7] |
| ZDR standard | Engagement contractuel de conservation zéro, plus sondes canari automatisées et empreintes[1][7] |
| ZDR vérifié | Exigences du ZDR standard, plus soit un audit indépendant trimestriel, soit l'évaluation de sécurité des fournisseurs de Stripe[1][2] |

OpenRouter décrit deux voies de qualification pour le **ZDR vérifié** (couvrant **127 modèles dès le premier jour**) :[1] - **Audit indépendant trimestriel** : OpenRouter indique que des auditeurs tiers agréés examinent les engagements des fournisseurs, les schémas d'architecture, les politiques de conservation, les exceptions documentées et la cartographie complète des flux de données, depuis les passerelles périphériques jusqu'au moteur d'inférence. Les fournisseurs rémunèrent directement l'auditeur (OpenRouter ne perçoit aucun frais), le rapport complet non modifié est transmis directement à OpenRouter, et les auditeurs doivent fournir une déclaration de conflit d'intérêts couvrant 24 mois. OpenRouter cite **Modal** comme premier fournisseur audité indépendamment.[1][2] - **Évaluation de sécurité des fournisseurs de Stripe** : les grandes plateformes cloud et les laboratoires d'IA de premier plan, qui n'ouvrent généralement pas leur code de service propriétaire à des audits externes (exemples donnés par OpenRouter : Google Vertex, Amazon Bedrock et [OpenAI](https://mimirwiki.com/fr/wiki/openai)), peuvent se qualifier en réussissant l'évaluation de sécurité des fournisseurs de Stripe.[1]

## Sondes canari et divulgations de transparence en matière de sécurité

OpenRouter indique qu'il exécute des **sondes canari** programmées, rattachées à des points de terminaison individuels, en intégrant des pièges neufs et à usage unique (tels que des identifiants sans privilège ou des liens et noms d'hôte uniques) dans le trafic ordinaire.[2][3] Si un piège se déclenche après la fin d'une réponse, il laisse une trace qui remonte au point de terminaison, signalant soit une violation du ZDR, soit une fuite ou un usage abusif sur des points de terminaison non ZDR.[2][3] Deux publications d'OpenRouter datées du 21 décembre 2026 font apparaître un léger écart de trois points de terminaison dans le nombre public de points ZDR :[2][3] - `provider-canary-testing` : « 1 436 points de terminaison pour 88 fournisseurs, dont la totalité des **1 165** figurant sur la liste publique ZDR. »[3] - `securing-the-inference-supply-chain` : « 1 436 points de terminaison pour 88 fournisseurs, dont la totalité des **1 162** figurant sur la liste publique ZDR. »[2]

OpenRouter a également publié une vue de **transparence en matière de sécurité des fournisseurs (Provider Security Transparency)** couvrant **105** fournisseurs d'inférence, lancée délibérément avant que les divulgations ne soient complètes :[5] - **64 sur 105** indiquent au moins un champ de sécurité. - **53** indiquent un audit SOC 2 ou ISO 27001. - **45** indiquent les régions de leurs sous-traitants ultérieurs et **36** les régions de leurs centres de données. - **25** indiquent la date de leur dernier test d'intrusion. - Parmi les **58** fournisseurs étiquetés à conservation zéro, **40** affichent au moins un champ et **35** indiquent un audit SOC 2 ou ISO 27001.[5]

## Points de terminaison à enclave matérielle :tee et limites de portée

OpenRouter a lancé des identifiants de modèles **`:tee`** qui acheminent les requêtes vers des **environnements d'exécution de confiance (TEE)** attestés, sur **16 modèles répartis chez quatre fournisseurs** : **NEAR AI**, **Chutes**, **Cohere** et **Tinfoil** (incluant des variantes de [DeepSeek](https://mimirwiki.com/fr/wiki/deepseek) V4.1 Flash, GLM 5.1/5.3, Kimi K3/K3.1 Pro, Qwen et Gemma 4).[4]

OpenRouter documente les limites techniques suivantes :[4] - **Pas de chiffrement de bout en bout entre le client et l'enclave** : OpenRouter précise qu'il voit encore les requêtes en clair avant de les sceller pour l'enclave attestée. Le chiffrement couvre le trajet entre OpenRouter et l'enclave du fournisseur, et non depuis l'appareil de l'utilisateur.[4] - **Aucune solution de repli** : les requêtes utilisant `:tee` ne basculent jamais vers des points de terminaison hors TEE ; si aucune enclave attestée n'est disponible, l'appel échoue avec une erreur au lieu d'être acheminé ailleurs.[4] - **Aucun stockage de contenu** : OpenRouter indique qu'il ne conserve ni les invites ni les complétions des requêtes `:tee`.[4]

## Exceptions, outils et éléments non confirmés

La documentation ZDR d'OpenRouter identifie deux exclusions de portée importantes :[6] - **Extensions et outils serveur** : l'application du ZDR porte sur le routage de l'inférence, et non sur les extensions ou les outils serveur. Lorsque le ZDR est imposé via les paramètres du compte ou les garde-fous, les outils serveur Recherche Web et Récupération Web ainsi que l'extension Recherche Web rejettent le moteur Firecrawl.[6] - **Avis sur le filtrage CSAM** : un bandeau de mise à jour prévue daté du 27 octobre 2026 dans la documentation ZDR d'OpenRouter indique qu'OpenRouter analysera en transit toutes les requêtes d'inférence, y compris le trafic ZDR, à la recherche de contenus d'abus sexuels sur mineurs (CSAM), et que les contenus signalés pourront être conservés pour examen humain, signalement et conservation imposée par la loi (tout en précisant que cela n'autorise pas une conservation générale ni l'entraînement de modèles).[6] - **Application par groupe de modèles** : la documentation énumère cinq périmètres distincts : [Anthropic](https://mimirwiki.com/fr/wiki/anthropic), [OpenAI](https://mimirwiki.com/fr/wiki/openai), Google, SpaceXSI et tous les autres modèles.[6]

Tous les critères d'audit, la couverture des sondes canari et les déclarations de conformité des fournisseurs proviennent des divulgations d'OpenRouter lui-même à la date du 21 décembre 2026 ; aucun rapport d'audit indépendant ni aucune évaluation publique vérifiant les contrôles propres d'OpenRouter ne figurait dans les sources examinées.[1][7] Par ailleurs, explainx.ai cite le 17 décembre 2026 comme date de la publication d'OpenRouter sur les tests et audits, alors que la page d'OpenRouter affiche le 21 décembre 2026.[2][7]

## Questions fréquentes

### Qu'est-ce qu'OpenRouter ZDR vérifié (Verified ZDR) ?

OpenRouter ZDR vérifié est un niveau de routage optionnel annoncé le 21 décembre 2026, qui restreint les requêtes API aux fournisseurs à conservation zéro des données ayant réussi soit un audit indépendant trimestriel fondé sur la définition ZDR d'OpenRouter, soit l'évaluation de sécurité des fournisseurs de Stripe, en plus des sondes canari. [1][2]

### Le ZDR vérifié est-il activé par défaut ou payant ?

OpenRouter indique que le ZDR vérifié est gratuit sur toutes les formules, mais il est optionnel. Les utilisateurs ZDR existants restent sur le ZDR standard (acheminement vers les points de terminaison standard et vérifiés) tant qu'ils n'activent pas l'option « ZDR vérifié uniquement ». [1][2]

### Le :tee assure-t-il un chiffrement de bout en bout depuis l'appareil de l'utilisateur ?

Non. OpenRouter indique qu'il voit encore la requête en clair avant de la sceller pour l'enclave attestée du fournisseur. Le chiffrement s'applique entre OpenRouter et l'enclave, et les requêtes :tee ne basculent pas vers des fournisseurs hors TEE. [4]

### Le ZDR s'applique-t-il aux extensions et au filtrage CSAM ?

La documentation d'OpenRouter indique que le ZDR s'applique au routage de l'inférence et non aux extensions ou aux outils serveur (par exemple, Firecrawl est rejeté lorsque le ZDR est imposé). Un avis de mise à jour prévue daté du 27 octobre 2026 indique également que toutes les requêtes, y compris le trafic ZDR, seront analysées en transit à la recherche de CSAM, les éléments signalés étant conservés lorsque la loi l'exige. [6]

### Les allégations de vérification d'OpenRouter ont-elles été auditées indépendamment par un tiers ?

Les sources examinées à la date du 23 décembre 2026 reposent sur les annonces et la documentation d'OpenRouter lui-même. Aucun rapport d'audit indépendant publié vérifiant les contrôles internes de la plateforme d'OpenRouter ou l'efficacité de ses tests canari ne figurait dans ces sources. [1][7]

## Phrases citables

- OpenRouter a annoncé le ZDR vérifié, les sondes canari, la transparence en matière de sécurité des fournisseurs et l'inférence chiffrée :tee le 21 décembre 2026, avec 127 modèles ZDR vérifiés dès le premier jour. [1][3][4][5]
- Le ZDR vérifié exige soit un audit indépendant trimestriel (Modal cité en premier), soit l'évaluation de sécurité des fournisseurs de Stripe (exemples : Google Vertex, Amazon Bedrock, OpenAI). [1]
- OpenRouter indique des sondes canari sur 1 436 points de terminaison et 88 fournisseurs, avec 1 165 points de terminaison ZDR publics dans une publication et 1 162 dans une autre, publiées le même jour. [2][3]
- Les points de terminaison :tee ont été lancés sur 16 modèles chez NEAR AI, Chutes, Cohere et Tinfoil, chiffrant le trafic entre OpenRouter et l'enclave (et non depuis l'appareil du client), sans solution de repli. [4]
- Parmi les 105 fournisseurs d'inférence suivis dans la divulgation de transparence d'OpenRouter, 64 indiquent au moins un champ de sécurité et 53 un audit SOC 2 ou ISO 27001 ; parmi les 58 fournisseurs étiquetés ZDR, 40 affichent au moins un champ et 35 un audit SOC 2 ou ISO 27001. [5]
- La documentation ZDR d'OpenRouter précise que le ZDR s'applique au routage de l'inférence et non aux extensions ou outils, et comprend un avis de mise à jour prévue daté du 27 octobre 2026 concernant le filtrage CSAM en transit de toutes les requêtes, y compris le trafic ZDR. [6]

## Chronologie

- 2026-10-27: Date de l'avis de mise à jour prévue figurant dans la documentation ZDR d'OpenRouter concernant le filtrage CSAM en transit de toutes les requêtes d'inférence, y compris le trafic ZDR. [6]
- 2026-11-22: OpenRouter a publié un avis sur les incidents de traitement de données impliquant des fournisseurs d'inférence tiers, écartant trois fournisseurs et retirant 125 points de terminaison de l'éligibilité au ZDR (selon explainx.ai). [7]
- 2026-12-21: OpenRouter a publié des annonces introduisant le ZDR vérifié, les sondes canari, la transparence en matière de sécurité des fournisseurs et l'inférence chiffrée :tee. [1][2][3][4][5]
- 2026-12-24: Date d'entrée en vigueur prévue du modèle de politique de données à quatre niveaux d'OpenRouter. [2][7]

## Sources

1. Introducing Verified ZDR on OpenRouter. OpenRouter. publié 2026-12-21. https://openrouter.ai/blog/announcements/verified-zdr/ (consulté 2026-12-23; tier 3: official site)
2. How OpenRouter Tests and Audits Inference Providers. OpenRouter. publié 2026-12-21. https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/ (consulté 2026-12-23; tier 3: official site)
3. Provider Canary Testing on OpenRouter. OpenRouter. publié 2026-12-21. https://openrouter.ai/blog/announcements/provider-canary-testing/ (consulté 2026-12-23; tier 3: official site)
4. Encrypted Inference on OpenRouter with :tee. OpenRouter. publié 2026-12-21. https://openrouter.ai/blog/announcements/tee-encrypted-inference/ (consulté 2026-12-23; tier 3: official site)
5. Provider Security Transparency on OpenRouter. OpenRouter. publié 2026-12-21. https://openrouter.ai/blog/announcements/provider-security-transparency/ (consulté 2026-12-23; tier 3: official site)
6. Zero Data Retention - OpenRouter Documentation. OpenRouter. https://openrouter.ai/docs/guides/features/zdr (consulté 2026-12-23; tier 3: official site)
7. OpenRouter Verified ZDR and :tee Inference Explained. explainx.ai. publié 2026-12-21. https://explainx.ai/blog/openrouter-verified-zdr-tee-endpoints-canary-probes-provider-tiers-december-2026 (consulté 2026-12-23; tier 2: academic or news)

## Citer cette page

Mimirwiki. "OpenRouter ZDR vérifié (Verified ZDR)." Version 1e91b66a, 2026-12-23. https://mimirwiki.com/fr/wiki/openrouter-verified-zdr
---

Canonical page: [https://mimirwiki.com/fr/wiki/openrouter-verified-zdr](https://mimirwiki.com/fr/wiki/openrouter-verified-zdr)
