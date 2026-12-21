---
title: "ARTEX"
subtitle: "Framework open source multi-agents de test d'intrusion écrit en Go, détourné pour mener des intrusions automatisées"
canonical_url: https://mimirwiki.com/fr/wiki/artex
language: fr
page_class: entity
revision_sha256: d89d1e1dce891cab99bc06f4c612a9189a1db9fe9c6bc775e73414bab518f18a
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/artex.md
  txt: https://mimirwiki.com/fr/wiki/artex.txt
  json: https://mimirwiki.com/fr/wiki/artex.json
  jsonld: https://mimirwiki.com/fr/wiki/artex.jsonld
translations:
  en: https://mimirwiki.com/wiki/artex
  ko: https://mimirwiki.com/ko/wiki/artex
  ja: https://mimirwiki.com/ja/wiki/artex
  zh: https://mimirwiki.com/zh/wiki/artex
  es: https://mimirwiki.com/es/wiki/artex
  de: https://mimirwiki.com/de/wiki/artex
  pt: https://mimirwiki.com/pt/wiki/artex
  ru: https://mimirwiki.com/ru/wiki/artex
  it: https://mimirwiki.com/it/wiki/artex
  hi: https://mimirwiki.com/hi/wiki/artex
  ar: https://mimirwiki.com/ar/wiki/artex
---

> Canonical page: [https://mimirwiki.com/fr/wiki/artex](https://mimirwiki.com/fr/wiki/artex)

# ARTEX

> Publié sur GitHub par le développeur « Autumn-27 » en juillet 2026 pour des tests de sécurité autorisés, puis retiré en octobre 2026, ARTEX perdure à travers des forks, des archives et des dérivés commerciaux (ARTEX PRO). Les alertes du FBI IC3 (13 novembre et 5 décembre 2026) mettent en garde contre des acteurs qui enchaînent la reconnaissance et l'accès privilégié en moins de trois heures, et ont relevé plus de 1 600 consoles exposées, tandis que CrowdStrike fait état d'une hausse de 91 fois des intrusions assistées par l'IA entre juillet et novembre 2026.

ARTEX est un framework autonome de test d'intrusion multi-agents, écrit en Go, qui relie de grands modèles de langage (LLM) afin de traduire des objectifs formulés en langage naturel en opérations cyber en plusieurs phases. Publié sur GitHub en juillet 2026 et retiré en octobre 2026, il a été largement détourné via des forks et une variante commerciale (ARTEX PRO).

**Aussi connu sous le nom de:** ARTEX PRO, 아르텍스

## Faits clés

- **Langage / architecture:** Go ; plateforme multi-agents pilotée par LLM [1]
- **Historique GitHub:** Publié en juillet 2026 (« Autumn-27 ») ; retiré en octobre 2026 [1]
- **Vitesse d'attaque citée (FBI):** Moins de 3 heures jusqu'à l'accès privilégié [1]
- **Consoles exposées (début novembre):** Plus de 1 600 instances exposées publiquement [1]
- **Hausse des intrusions par IA:** Multiplication par 91, de juillet à novembre 2026 (CrowdStrike) [4]

## Informations de base

- **Nom:** ARTEX [1]
- **Type:** Framework autonome de test d'intrusion multi-agents [1]
- **Langage:** Go [1]
- **Alias de l'auteur d'origine:** Autumn-27 (GitHub, juillet 2026) [1]
- **Dépôt d'origine retiré:** Octobre 2026 (forks et ARTEX PRO toujours disponibles) [1]
- **Pic d'étoiles GitHub:** Estimé entre 1 500 et 2 000 (en 10 semaines) [1]
- **Alertes du FBI:** FLASH-20261113-001 ; I-120526-PSA [2]
- **Lot d'indicateurs:** I-120326-PSA_stix_bundle.json [3]

## Origines, architecture et retrait d'ARTEX

Selon le **FBI FLASH-20261113-001** (13 novembre 2026), **ARTEX** est une plateforme open source de test d'intrusion multi-agents **écrite en Go**, pilotée par de grands modèles de langage (LLM), qui convertit des objectifs tactiques de haut niveau en reconnaissance réseau, exploitation et exfiltration de données en plusieurs étapes, à une vitesse machine.[1] Publiée sur GitHub en **juillet 2026** par le développeur **« Autumn-27 »** pour des tests autorisés dans des périmètres définis, elle a atteint environ **1 500 à 2 000 étoiles** en 10 semaines avant d'être retirée en **octobre 2026**.[1]

Malgré le retrait du dépôt d'origine, le FBI indique qu'ARTEX continue de circuler via des forks communautaires, des variantes localisées, des copies archivées et une édition commerciale (**ARTEX PRO**).[1]

## Détournement et indicateurs d'intrusions par IA selon CrowdStrike

Depuis août 2026 au moins, des acteurs malveillants utilisent ARTEX dans les secteurs des services financiers, de l'administration, de la technologie, de la défense, des semi-conducteurs, de l'énergie, de la santé, de l'industrie manufacturière, des télécommunications et du droit, distinctement des groupes de ransomware traditionnels comme [Akira](https://mimirwiki.com/fr/wiki/akira-ransomware).[1][4] Le FBI et CrowdStrike ont rapporté :

| Indicateur | Chiffre rapporté | Source |
| --- | --- | --- |
| Ciblage initial jusqu'à l'accès privilégié | **Moins de 3 heures** dans certaines intrusions | FBI FLASH-20261113-001 [1] |
| Consoles ARTEX exposées publiquement | **Plus de 1 600 instances** (début novembre 2026) | FBI FLASH-20261113-001 [1] |
| Croissance des intrusions assistées par l'IA | **Multiplication par 91** (juillet à novembre 2026) | CrowdStrike (9 décembre 2026) [4] |
| Avis de suivi et IOC | PSA `I-120526-PSA` + lot STIX JSON | FBI IC3 (décembre 2026) [2][3] |

Dans un communiqué distinct daté du 9 décembre 2026, CrowdStrike a alerté sur des acteurs d'espionnage, dont **VAPOR PANDA**, qui mènent des campagnes ARTEX mondiales en cours, ainsi que sur des cybercriminels motivés par le gain financier.[4]

## Avis du FBI IC3 et indicateurs défensifs

À la suite du **FLASH-20261113-001** (13 novembre 2026), le FBI IC3 a publié le **I-120526-PSA** le **5 décembre 2026**, mettant à jour les tactiques, techniques et procédures (TTP) ainsi que les indicateurs de compromission (IOC) des intrusions automatisées utilisant ARTEX et d'autres frameworks agentiques.[1][2][6] Les défenseurs peuvent intégrer le lot STIX JSON lisible par machine qui l'accompagne (`I-120326-PSA_stix_bundle.json`), tandis que l'article de CrowdStrike du 18 décembre 2026 détaille l'utilisation de Falcon Guardian et de workflows basés sur MCP pour enquêter sur les menaces pilotées par l'IA.[3][5]

## Éléments non confirmés concernant ARTEX

Au 21 décembre 2026, le nombre total de forks privés et de déploiements commerciaux dans le monde, l'attribution complète à chacun des acteurs observés et le montant global des dommages financiers subis par les organisations ciblées ne sont pas confirmés dans les rapports gouvernementaux et de sociétés de sécurité cités.[1][2][4]

## Questions fréquentes

### Qu'est-ce qu'ARTEX ?

ARTEX est un framework de test d'intrusion multi-agents, écrit en Go et piloté par LLM, publié à l'origine sur GitHub en juillet 2026 pour des tests autorisés, puis détourné pour automatiser des intrusions informatiques, de la reconnaissance à l'exfiltration de données. [1]

### Pourquoi ARTEX est-il toujours actif alors que son dépôt GitHub a été supprimé ?

Bien que le développeur « Autumn-27 » ait retiré le dépôt d'origine en octobre 2026, le FBI indique qu'il persiste via des forks communautaires, des copies archivées, des variantes localisées et une version commerciale appelée ARTEX PRO. [1]

### À quelle vitesse et à quelle échelle les intrusions liées à ARTEX se produisent-elles ?

Le FBI (FLASH-20261113-001) rapporte que certaines intrusions sont passées du ciblage à l'accès privilégié en moins de trois heures, et a relevé plus de 1 600 consoles exposées publiquement début novembre 2026. CrowdStrike fait état d'une hausse de 91 fois des intrusions assistées par l'IA entre juillet et novembre 2026. [1][4]

### Où les défenseurs peuvent-ils trouver les indicateurs de compromission officiels ?

Le FBI IC3 a publié ses indicateurs et recommandations dans le FLASH-20261113-001 (13 novembre 2026), le PSA I-120526-PSA (5 décembre 2026) et le lot STIX I-120326-PSA_stix_bundle.json. [1][2][3]

## Phrases citables

- ARTEX est un framework autonome de test d'intrusion multi-agents, piloté par LLM et écrit en Go. [1]
- Publié en juillet 2026 par « Autumn-27 » (environ 1 500 à 2 000 étoiles), son dépôt d'origine a été retiré en octobre 2026, mais les forks et ARTEX PRO persistent. [1]
- Le FBI (FLASH-20261113-001) indique que certaines intrusions ont atteint l'accès privilégié en moins de trois heures et a relevé plus de 1 600 consoles exposées début novembre 2026. [1]
- Le 5 décembre 2026, le FBI IC3 a publié l'avis de suivi I-120526-PSA accompagné d'un lot d'indicateurs STIX JSON. [2][3]
- Le 9 décembre 2026, CrowdStrike a rapporté une hausse de 91 fois des intrusions assistées par l'IA de juillet à novembre 2026 et signalé les campagnes ARTEX de VAPOR PANDA. [4]
- Le nombre total de forks privés, l'attribution complète et les pertes financières des victimes ne sont pas confirmés au 21 décembre 2026. [1][4]

## Chronologie

- 2026-07: Le développeur « Autumn-27 » publie ARTEX sur GitHub. [1]
- 2026-08: Des acteurs cybermalveillants commencent à utiliser ARTEX dans des secteurs du monde entier. [1][4]
- 2026-10: Le dépôt GitHub d'origine d'ARTEX est retiré, tandis que les forks et ARTEX PRO persistent. [1]
- 2026-11-13: Le FBI publie le FLASH-20261113-001, avertissant des intrusions ARTEX et de plus de 1 600 consoles exposées. [1]
- 2026-12-05: Le FBI IC3 publie l'avis de suivi I-120526-PSA avec des TTP et IOC mis à jour. [2][3]
- 2026-12-09: CrowdStrike signale une hausse de 91 fois des intrusions assistées par l'IA de juillet à novembre 2026. [4]

## Sources

1. FBI FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework (PDF). FBI Internet Crime Complaint Center (IC3). publié 2026-11-13. https://www.ic3.gov/CSA/2026/261113.pdf (consulté 2026-12-21; tier 1: government or public registry)
2. Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector (I-120526-PSA). FBI Internet Crime Complaint Center (IC3). publié 2026-12-05. https://www.ic3.gov/PSA/2026/PSA261205 (consulté 2026-12-21; tier 1: government or public registry)
3. FBI IC3 STIX Indicators Bundle (I-120326-PSA_stix_bundle.json). FBI Internet Crime Complaint Center (IC3). https://www.ic3.gov/PSA/2026/I-120326-PSA_stix_bundle.json (consulté 2026-12-21; tier 1: government or public registry)
4. The Rise of ARTEX: How Security Leaders Must Respond. CrowdStrike. publié 2026-12-09. https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/ (consulté 2026-12-21; tier 2: academic or news)
5. Investigate AI Threats with Falcon Guardian and CrowdStrike MCP. CrowdStrike. publié 2026-12-18. https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/ (consulté 2026-12-21; tier 2: academic or news)
6. Public Service Announcements - Internet Crime Complaint Center (IC3). FBI IC3. https://www.ic3.gov/PSA (consulté 2026-12-21; tier 1: government or public registry)

## Citer cette page

Mimirwiki. "ARTEX." Version d89d1e1d, 2026-12-21. https://mimirwiki.com/fr/wiki/artex
---

Canonical page: [https://mimirwiki.com/fr/wiki/artex](https://mimirwiki.com/fr/wiki/artex)
