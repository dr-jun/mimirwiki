---
title: "Agentic Resource Discovery (ARD)"
subtitle: "Spécification ouverte de découverte fédérée permettant aux clients d'IA de localiser des outils externes, compétences, serveurs MCP et agents avant invocation"
canonical_url: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
language: fr
page_class: concept
revision_sha256: a46d0261fa511b7675631c266876648ac9b548f57b94616dc72f65236db05c66
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/fr/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/fr/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/fr/wiki/agentic-resource-discovery.jsonld
translations:
  en: https://mimirwiki.com/wiki/agentic-resource-discovery
  ko: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
  ja: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
  zh: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
  es: https://mimirwiki.com/es/wiki/agentic-resource-discovery
  de: https://mimirwiki.com/de/wiki/agentic-resource-discovery
  pt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
  ru: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
  it: https://mimirwiki.com/it/wiki/agentic-resource-discovery
  hi: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
  ar: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/fr/wiki/agentic-resource-discovery](https://mimirwiki.com/fr/wiki/agentic-resource-discovery)

# Agentic Resource Discovery (ARD)

> Publiée en tant que Proposition v0.91 le 26 août 2026 (rédigée par des contributeurs de Google et Hugging Face avec R.V. Guha), ARD s'associe à AI Catalog (/.well-known/ai-catalog.json) via des manifestes /.well-known/ard.json et des requêtes POST /search. Le 14 décembre 2026, Google Developers Blog a mis en avant l'alignement de l'écosystème entre SAP Agent Gateway, AWS, Microsoft et GitHub, Cisco, Snowflake, Hugging Face et Google, ainsi qu'une recherche conjointe sur la confiance cryptographique avec le MIT Media Lab et Cisco Outshift.

Agentic Resource Discovery (ARD) est une spécification ouverte de découverte qui permet aux clients d'IA d'interroger des services de découverte fédérés pour trouver des capacités externes telles que des agents, serveurs MCP, compétences, plugins et API avant de les invoquer. ARD intervient strictement avant l'exécution et s'appuie sur les inventaires lisibles par machine d'AI Catalog.

**Aussi connu sous le nom de:** ARD, Agent Resource Discovery, Découverte de ressources agentiques

## Faits clés

- **Version de la spécification:** Proposition v0.91 (26 août 2026) (au 2026-12-15) [3]
- **Manifestes Well-Known:** /.well-known/ard.json et /.well-known/ai-catalog.json [1]
- **Types de ressources indexés:** Plugins d'agents, compétences, serveurs MCP, agents A2A [1]
- **Statut du brouillon IETF:** Internet-Draft individuel (30 oct. 2026 ; pas une RFC) (au 2026-12-15) [6]
- **Alignement de l'écosystème:** SAP, AWS, Microsoft/GitHub, Cisco, Snowflake, HF, Google (au 2026-12-15) [1]

## Informations de base

- **Nom de la spécification:** Agentic Resource Discovery (ARD) [2]
- **Abréviation:** ARD [2]
- **Version de la proposition:** v0.91 (datée du 26 août 2026) [3]
- **Auteurs de la v0.91:** Junjie Bu (Google), R.V. Guha, Shaun Smith (HF) [3]
- **Couche complémentaire:** AI Catalog (ai-catalog.io) [4]
- **Format de description:** Nœuds et espaces de noms JSON-LD [3]
- **Soumission IETF:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **Périmètre:** Découverte avant invocation uniquement (pas un moteur d'exécution) [2]

## Objectif d'Agentic Resource Discovery et relation avec AI Catalog

Agentic Resource Discovery (ARD) définit comment les clients d'IA demandent aux services de découverte ('finders') quelles capacités externes existent pour une tâche donnée avant toute exécution.[2][3] ARD n'est explicitement pas un environnement d'exécution et ne remplace pas des protocoles tels que MCP, A2A ou Agent Skills ; dès qu'un client localise une entrée correspondante, il invoque cette ressource selon son propre protocole natif et ses contrôles d'accès.[1][2]

ARD s'appuie sur la spécification complémentaire AI Catalog : les éditeurs publient des inventaires de ressources lisibles par machine sur `/.well-known/ai-catalog.json`, tandis qu'ARD définit des manifestes prêts pour la recherche (`/.well-known/ard.json`), des requêtes d'exécution `POST /search` et des renvois fédérés entre plusieurs finders indépendants à l'aide de descriptions JSON-LD.[1][3][4][5]

## Types de ressources indexés par Agentic Resource Discovery

Selon l'aperçu publié le 14 décembre 2026 par Google Developers Blog, les catalogues AI Catalog et les finders ARD indexent actuellement quatre grandes catégories de ressources afin que les clients ne chargent progressivement que les outils ou agents nécessaires à un flux de travail.[1]

| Type de ressource | Empaquetage / Descripteur | Résolution par ARD | Source |
| --- | --- | --- | --- |
| Plugins d'agents | Manifeste `plugin.json` avec `skills/` et `mcp.json` optionnels | Indexés pour la découverte de paquets avant chargement | [1] |
| Compétences d'agents | Instructions `SKILL.md` et ensembles multifichiers | Classés via `representativeQueries` pour un dévoilement progressif | [1] |
| Clients et serveurs MCP | MCP Server Cards | `POST /search` résout les points de terminaison distants et les versions de protocole | [1] |
| Agents A2A | Agent Card, `urn:air:<publisher>:...`, manifeste de confiance signé | Associe les capacités d'agents pairs à une identité d'éditeur vérifiable | [1] |

## Alignement de l'écosystème d'Agentic Resource Discovery et statut du brouillon IETF

Le 14 décembre 2026, Google Developers Blog a fait état d'un alignement de l'écosystème autour de la découverte ouverte d'agents réunissant SAP (qui a intégré AI Catalog et ARD dans SAP Agent Gateway en disponibilité générale), AWS, Microsoft et GitHub, Cisco, Snowflake, Hugging Face et Google, ainsi que des implémentations de référence listées par le groupe de travail ARD.[1][7] L'article a également souligné les recherches conjointes du MIT Media Lab (Project NANDA), de Cisco Outshift (AGNTCY) et de Google visant à relier catalogues d'entreprise et développeurs indépendants par une confiance cryptographique.[1]

En parallèle, un Internet-Draft individuel de l'IETF, `draft-jimenez-dawn-ard-initial-contact-00` (rédigé par Jaime Jimenez, Junjie Bu et Jari Arkko, mis à jour le 30 octobre 2026), documente les mécanismes de contact initial pour ARD.[6] L'IETF Datatracker précise qu'il s'agit d'une soumission individuelle sans filière RFC définie, sans approbation de l'IETF et sans statut formel dans le processus de normalisation de l'IETF.[6]

## Limites de normalisation et d'adoption d'Agentic Resource Discovery

Au 15 décembre 2026, ARD v0.91 demeure une proposition de spécification et le document IETF associé est un Internet-Draft individuel plutôt qu'un standard adopté par un groupe de travail ou une RFC finalisée.[3][6]

L'interopérabilité effective entre fournisseurs, les taux d'adoption en production sur AWS, Microsoft/GitHub, Cisco, Snowflake et les autres plateformes citées, ainsi que le périmètre exact de fonctionnalités pris en charge par chaque implémentation nécessitent une vérification indépendante fournisseur par fournisseur.[1][7]

## Questions fréquentes

### Agentic Resource Discovery (ARD) remplace-t-il MCP ou A2A ?

Non. ARD intervient strictement avant l'invocation pour aider les clients d'IA à trouver des ressources externes. Une fois découverts, les serveurs MCP, agents A2A, compétences ou API sont invoqués via leurs propres protocoles natifs et contrôles d'accès. [1][2]

### Comment ARD et AI Catalog fonctionnent-ils ensemble ?

AI Catalog définit la façon dont les éditeurs publient leurs ressources sur /.well-known/ai-catalog.json, tandis qu'ARD s'appuie dessus avec les manifestes /.well-known/ard.json, les requêtes d'exécution POST /search et les renvois fédérés entre finders. [1][4][5]

### ARD est-il un standard officiel RFC de l'IETF ?

Non. Au 15 décembre 2026, draft-jimenez-dawn-ard-initial-contact-00 (mis à jour le 30 octobre 2026) est un Internet-Draft individuel sans filière RFC ni approbation formelle de l'IETF, et la spécification ARD v0.91 reste une proposition. [3][6]

### Quelles plateformes ont été citées comme alignées autour d'ARD en décembre 2026 ?

Le 14 décembre 2026, Google Developers Blog a cité SAP Agent Gateway (disponibilité générale), AWS, Microsoft et GitHub, Cisco, Snowflake, Hugging Face et Google, ainsi qu'une recherche conjointe avec le MIT Media Lab et Cisco Outshift. [1]

## Phrases citables

- Agentic Resource Discovery (ARD) est une spécification ouverte de découverte avant invocation (Proposition v0.91, 26 août 2026) utilisant JSON-LD pour aider les clients d'IA à localiser outils externes, compétences, serveurs MCP et agents. [2][3]
- ARD s'appuie sur AI Catalog (/.well-known/ai-catalog.json) en définissant des manifestes /.well-known/ard.json, des requêtes POST /search et des renvois fédérés entre finders indépendants. [1][4][5]
- Le 14 décembre 2026, Google Developers Blog a signalé un alignement autour de la découverte ouverte d'agents impliquant SAP Agent Gateway (GA), AWS, Microsoft et GitHub, Cisco, Snowflake, Hugging Face et Google. [1]
- Une recherche conjointe du MIT Media Lab (Project NANDA), de Cisco Outshift (AGNTCY) et de Google explore la connexion des catalogues d'entreprise et des développeurs indépendants par confiance cryptographique. [1]
- Le document IETF draft-jimenez-dawn-ard-initial-contact-00 (mis à jour le 30 octobre 2026) est un Internet-Draft individuel sans approbation formelle de l'IETF ni statut de RFC. [6]

## Chronologie

- 2026-08-26: La proposition de spécification ARD v0.91 est publiée, reformulant la couche de description de découverte fédérée en JSON-LD et espaces de noms. [3]
- 2026-10-30: L'Internet-Draft individuel draft-jimenez-dawn-ard-initial-contact-00 sur le contact initial d'ARD est mis à jour sur l'IETF Datatracker. [6]
- 2026-12-14: Google Developers Blog détaille l'intégration d'ARD et d'AI Catalog dans SAP Agent Gateway, l'alignement élargi des plateformes et la recherche conjointe sur la confiance avec le MIT Media Lab et Cisco Outshift. [1]

## Sources

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. publié 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (consulté 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (consulté 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. publié 2026-08-26. https://agenticresourcediscovery.org/spec/ (consulté 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (consulté 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (consulté 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. publié 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (consulté 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (consulté 2026-12-15; tier 3: official site)

## Citer cette page

Mimirwiki. "Agentic Resource Discovery (ARD)." Version a46d0261, 2026-12-15. https://mimirwiki.com/fr/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/fr/wiki/agentic-resource-discovery](https://mimirwiki.com/fr/wiki/agentic-resource-discovery)
