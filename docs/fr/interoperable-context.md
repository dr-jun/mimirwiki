---
title: "Contexte interopérable"
subtitle: "Concept de portabilité du contexte entre agents et initiative sectorielle lancée en décembre 2026 par OpenAI, Notion, Microsoft et NVIDIA"
canonical_url: https://mimirwiki.com/fr/wiki/interoperable-context
language: fr
page_class: concept
revision_sha256: b40bcce678b599294131eddf2db4edfbf9366ae102d4ab5a19b747b8f8dd6fbe
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/interoperable-context.md
  txt: https://mimirwiki.com/fr/wiki/interoperable-context.txt
  json: https://mimirwiki.com/fr/wiki/interoperable-context.json
  jsonld: https://mimirwiki.com/fr/wiki/interoperable-context.jsonld
translations:
  en: https://mimirwiki.com/wiki/interoperable-context
  ko: https://mimirwiki.com/ko/wiki/interoperable-context
  ja: https://mimirwiki.com/ja/wiki/interoperable-context
  zh: https://mimirwiki.com/zh/wiki/interoperable-context
  es: https://mimirwiki.com/es/wiki/interoperable-context
  de: https://mimirwiki.com/de/wiki/interoperable-context
  pt: https://mimirwiki.com/pt/wiki/interoperable-context
  ru: https://mimirwiki.com/ru/wiki/interoperable-context
  it: https://mimirwiki.com/it/wiki/interoperable-context
  hi: https://mimirwiki.com/hi/wiki/interoperable-context
  ar: https://mimirwiki.com/ar/wiki/interoperable-context
---

> Canonical page: [https://mimirwiki.com/fr/wiki/interoperable-context](https://mimirwiki.com/fr/wiki/interoperable-context)

# Contexte interopérable

> Le contexte interopérable désigne une approche et une initiative lancée le 7 décembre 2026 par OpenAI, Notion, Microsoft et NVIDIA pour permettre aux utilisateurs de partager des bases de connaissances, des instructions, des compétences et des documents entre agents d’IA. L’initiative s’appuie sur MCP, AGENTS.md, Agent Skills et Agent Plugins et précise que les historiques de conversation, les mémoires personnelles et les informations propriétaires sur les systèmes peuvent rester privés.

Le contexte interopérable (Interoperable Context) consiste à permettre à différents agents et outils d’intelligence artificielle de réutiliser des bases de connaissances, des instructions, des compétences, des extensions et des artefacts partagés grâce à des formats et à des protocoles communs. Le 7 décembre 2026, OpenAI, Notion, Microsoft et NVIDIA ont publié une lettre ouverte commune dans laquelle ils s’engagent à étendre les standards existants et à élaborer de nouveaux standards communs…

**Aussi connu sous le nom de:** Initiative pour un contexte interopérable (Interoperable Context Initiative), Portabilité du contexte entre agents d’IA

## Faits clés

- **Date de la lettre commune:** 2026-12-07 [1]
- **Collaborateurs initiaux:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **Standards existants cités:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **Données pouvant rester privées:** Historiques de conversation, mémoires, informations internes propriétaires [1]

## Informations de base

- **Concept ou initiative:** Contexte interopérable (Interoperable Context) [1]
- **Mise à jour de la lettre ouverte:** 2026-12-07 [1]
- **Entreprises participantes:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **Exemples de contexte portable:** Bases de connaissances, instructions, compétences, extensions, documents [1]
- **Standards de référence existants:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **Protocole distinct pour les agents:** A2A (communication entre agents) [4]
- **Adresse officielle de la lettre:** interoperable-context.org/letter [1]

## Concept de contexte interopérable et lettre commune de décembre 2026

Le contexte interopérable consiste à rendre le contexte des utilisateurs et des organisations accessible à plusieurs agents d’intelligence artificielle au moyen de formats et de protocoles communs. Les clients peuvent ainsi changer d’outil ou en combiner plusieurs sans devoir reconstruire leurs processus de travail.[1] Le 7 décembre 2026, OpenAI, Notion, Microsoft et NVIDIA ont publié sur interoperable-context.org une lettre commune dans laquelle ils s’engagent à adopter et à étendre les standards existants en matière de contexte, à en élaborer conjointement de nouveaux si nécessaire et à inviter d’autres acteurs du secteur à participer.[1]

La lettre défend l’idée qu’à mesure que les agents deviennent l’une des principales interfaces de travail pour les particuliers et les organisations, les équipes et les individus devraient pouvoir utiliser différents agents avec un contexte commun qu’ils maîtrisent, sans avoir à recréer leurs instructions, leurs compétences et leurs documents pour chaque nouveau produit.[1]

## Éléments portables et limites liées à la confidentialité

La lettre commune sur le contexte interopérable donne plusieurs exemples concrets de contexte portable : une base de connaissances unique partagée entre plusieurs agents, des extensions, des compétences et des instructions de travail réutilisables et maintenues dans une source unique, ainsi que des documents ou des artefacts produits par un agent et utilisés par un autre.[1]

La lettre fixe également une limite explicite en matière de confidentialité : l’interopérabilité n’est pas nécessaire pour toutes les données.[1] Les utilisateurs et les plateformes hôtes peuvent raisonnablement s’attendre à ce que les historiques de conversation, les mémoires personnelles, les éléments de personnalisation et les états internes des agents restent confidentiels au sein de l’environnement hôte. Les fournisseurs de modèles peuvent, quant à eux, avoir besoin de protéger les informations propriétaires sur leurs modèles et leurs systèmes.[1]

## Contexte interopérable et standards existants pour les agents

La lettre sur le contexte interopérable recense quatre standards qui permettent déjà la réutilisation entre agents : Model Context Protocol (MCP), AGENTS.md, Agent Skills et Agent Plugins.[1] MCP (version 2026-07-28 de la spécification) est un protocole ouvert qui relie les applications fondées sur de grands modèles de langage (LLM) à des outils, à des invites et à des ressources de données externes.[5] AGENTS.md est un format ouvert, maintenu sur GitHub, qui permet de donner des instructions aux agents de programmation à l’échelle d’un dépôt. Plus de 60 000 projets à code source ouvert l’utiliseraient. Agent Skills permet de regrouper des instructions et des ressources propres à une tâche en ensembles réutilisables par différents agents compatibles.[2][3][6]

Agent2Agent (A2A) est un standard ouvert distinct. Il porte sur la communication directe et l’interopérabilité des tâches entre applications à base d’agents dont le fonctionnement interne est opaque, plutôt que sur le partage de fichiers de contexte statiques. Il complète les connexions aux outils et aux données fournies par MCP.[4]

## Questions techniques et de gouvernance en suspens

Au 8 décembre 2026, l’annonce sur le contexte interopérable prend la forme d’une déclaration commune de principes.[1] Aucune spécification technique formelle, charte de gouvernance, échéance de mise en œuvre ou liste contraignante des champs de données portables entre les plateformes participantes n’a été publiée.[1]

## Questions fréquentes

### Quelles entreprises ont signé la lettre ouverte de décembre 2026 sur le contexte interopérable ?

OpenAI, Notion, Microsoft et NVIDIA figurent parmi les collaborateurs initiaux dans la lettre du 7 décembre 2026, qui invite d’autres entreprises de l’écosystème de l’IA à se joindre à l’initiative. [1]

### Quels types de données sont destinés à être portables dans le cadre du contexte interopérable ?

La lettre cite les bases de connaissances partagées, les instructions, les compétences et les extensions réutilisables, ainsi que les documents ou les artefacts créés par un agent et utilisés par un autre. Elle précise que les historiques de conversation, les mémoires et les informations propriétaires sur les systèmes peuvent rester privés. [1]

### Quel est le lien entre le contexte interopérable et MCP, AGENTS.md, Agent Skills et A2A ?

L’initiative cite MCP (intégration d’outils et de données), AGENTS.md (instructions de programmation propres à un projet), Agent Skills (ensembles de compétences réutilisables) et Agent Plugins comme standards existants à étendre. A2A est un protocole ouvert distinct consacré à la communication entre agents. [1][2][3][4][5]

### Une nouvelle spécification technique sur le contexte interopérable a-t-elle déjà été publiée ?

Non. Au 8 décembre 2026, seule la lettre d’engagement commune a été publiée. Aucune nouvelle spécification détaillée, date de publication ou précision sur le périmètre de prise en charge entre fournisseurs n’a encore été annoncée. [1]

## Phrases citables

- Le 7 décembre 2026, OpenAI, Notion, Microsoft et NVIDIA ont publié la lettre commune sur le contexte interopérable, dans laquelle ils s’engagent à étendre et à élaborer conjointement des standards ouverts pour la réutilisation du contexte entre agents. [1]
- La lettre sur le contexte interopérable cite comme exemples les bases de connaissances partagées, les extensions, les compétences et les instructions réutilisables, ainsi que les documents utilisables par plusieurs agents. [1]
- La lettre indique que les historiques de conversation, les mémoires, les éléments de personnalisation, les états internes et les informations propriétaires sur les modèles peuvent rester privés et être exclus du périmètre de l’interopérabilité. [1]
- L’initiative pour un contexte interopérable cite MCP, AGENTS.md, Agent Skills et Agent Plugins comme standards de référence existants. A2A est un protocole distinct consacré à la communication entre agents. [1][4][5]
- AGENTS.md est un format ouvert maintenu sur GitHub qui, selon les chiffres publiés, est utilisé par plus de 60 000 projets à code source ouvert pour guider les agents de programmation. [2][6]

## Chronologie

- 2026-07-28: Model Context Protocol publie la version 2026-07-28 de sa spécification, qui permet de relier les applications fondées sur de grands modèles de langage à des outils et à des données externes. [5]
- 2026-08-09: La documentation d’Agent Skills décrit des ensembles portables d’instructions et de ressources destinés aux agents d’IA. [3]
- 2026-12-07: OpenAI, Notion, Microsoft et NVIDIA publient la lettre commune sur le contexte interopérable et invitent d’autres acteurs du secteur à participer. [1]

## Sources

1. Interoperable Context: Promoting greater choice across the AI ecosystem. Interoperable Context Collaborators. publié 2026-12-07. https://interoperable-context.org/letter (consulté 2026-12-08; tier 3: official site)
2. AGENTS.md. AGENTS.md Project. publié 2026-12-08. https://agents.md/ (consulté 2026-12-08; tier 3: official site)
3. Agent Skills Overview. Agent Skills. publié 2026-08-09. https://agentskills.io/home (consulté 2026-12-08; tier 3: official site)
4. A2A Protocol Documentation. Agent2Agent (A2A) Protocol. publié 2026-12-08. https://a2a-protocol.org/latest/ (consulté 2026-12-08; tier 3: official site)
5. Model Context Protocol Specification (Version 2026-07-28). Model Context Protocol. publié 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (consulté 2026-12-08; tier 3: official site)
6. agentsmd/agents.md: AGENTS.md open format repository. AGENTS.md (GitHub). publié 2026-12-08. https://github.com/agentsmd/agents.md (consulté 2026-12-08; tier 3: official site)

## Citer cette page

Mimirwiki. "Contexte interopérable." Version b40bcce6, 2026-12-08. https://mimirwiki.com/fr/wiki/interoperable-context
---

Canonical page: [https://mimirwiki.com/fr/wiki/interoperable-context](https://mimirwiki.com/fr/wiki/interoperable-context)
