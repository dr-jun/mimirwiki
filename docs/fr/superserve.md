---
title: "Superserve"
subtitle: "Plateforme de bacs à sable microVM Firecracker avec SDK, CLI et serveur MCP open source sous licence Apache-2.0 pour les agents d'IA de longue durée"
canonical_url: https://mimirwiki.com/fr/wiki/superserve
language: fr
page_class: entity
revision_sha256: bfeaaaaf5b049e68cd78e88c507d6b4adad69070c1e0f142ac29f7a7c1e4721e
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/superserve.md
  txt: https://mimirwiki.com/fr/wiki/superserve.txt
  json: https://mimirwiki.com/fr/wiki/superserve.json
  jsonld: https://mimirwiki.com/fr/wiki/superserve.jsonld
translations:
  en: https://mimirwiki.com/wiki/superserve
  ko: https://mimirwiki.com/ko/wiki/superserve
  ja: https://mimirwiki.com/ja/wiki/superserve
  zh: https://mimirwiki.com/zh/wiki/superserve
  es: https://mimirwiki.com/es/wiki/superserve
  de: https://mimirwiki.com/de/wiki/superserve
  pt: https://mimirwiki.com/pt/wiki/superserve
  ru: https://mimirwiki.com/ru/wiki/superserve
  it: https://mimirwiki.com/it/wiki/superserve
  hi: https://mimirwiki.com/hi/wiki/superserve
  ar: https://mimirwiki.com/ar/wiki/superserve
---

> Canonical page: [https://mimirwiki.com/fr/wiki/superserve](https://mimirwiki.com/fr/wiki/superserve)

# Superserve

> Selon le site web et le dépôt GitHub de Superserve, la plateforme cible des environnements d'orchestration d'agents tels que Claude Code, Codex, Cursor, OpenCode, Hermes et OpenClaw au moyen de machines virtuelles isolées facturées en tant que service géré à partir de 20 $/mois (avec un essai gratuit limité). Le dépôt Apache-2.0 couvre les SDK clients, la CLI, le serveur MCP et le code de la console, mais pas l'environnement d'exécution serveur Firecracker hébergé. Les bancs d'essai de performance et les déclarations de conformité proviennent de la documentation du projet et n'ont pas fait l'objet d'un audit indépendant dans les sources examinées.

Superserve est une plateforme de bac à sable dans le cloud construite sur des microVM Firecracker pour des agents d'intelligence artificielle (IA) à exécution longue, offrant des disques persistants, la mise en pause et la reprise avec conservation de l'état de la machine virtuelle, le clonage d'instantanés, des règles de trafic sortant et un courtier de secrets à échange d'identifiants. Son dépôt GitHub public (superserve-ai/superserve) est publié sous licence Apache-2.0 et distribue les SDK TypeScript et Python, l'interface en ligne de commande (CLI), le serveur Model Context Protocol (MCP), la console web et la documentation.

**Aussi connu sous le nom de:** superserve-ai/superserve, @superserve/sdk, @superserve/cli, @superserve/mcp

## Faits clés

- **Périmètre open source / Licence:** Apache-2.0 (SDK, CLI, serveur MCP, console, documentation ; hors environnement d'exécution serveur) [1]
- **Langages de SDK pris en charge:** TypeScript (@superserve/sdk 0.15.0) et Python (superserve 0.15.0, Python >=3.9) [2]
- **Paquets CLI / MCP:** @superserve/cli (2.0.0) et @superserve/mcp (0.8.0) [1]
- **Tarification du service géré (site):** Essai gratuit limité ; forfaits payants à partir de 20 $/mois (20 $ de consommation inclus) (au 2026-12-23) [3]
- **Déploiement VPC:** VPC sur AWS, GCP ou Azure (intégration de partenaires pilotes ; pas d'exécution auto-hébergée publique) [3]
- **Dépôt GitHub:** 533 étoiles, 63 forks (créé le 10 oct. 2025 ; dernier push le 22 déc. 2026) (au 2026-12-23) [1]

## Informations de base

- **Nom du projet:** Superserve [3]
- **Dépôt:** github.com/superserve-ai/superserve [1]
- **Licence du dépôt:** Licence Apache 2.0 (Apache License 2.0) [1]
- **Pile technique du monorepo:** Bun workspaces, Turborepo, uv, console Next.js 16, documentation Mintlify [2]
- **SDK:** TypeScript (@superserve/sdk), Python (superserve) [2]
- **Virtualisation (affirmation du site):** MicroVM Firecracker sur hôtes bare-metal avec stockage NVMe [3]
- **Intégrations d'agents (site):** Claude Code, Codex, Cursor, LangChain, OpenCode, Kilo Code, Hermes, OpenClaw, Agno [3]
- **Statut de conformité (affirmation du site):** Déclare être conforme HIPAA ; SOC 2 Type II en cours d'audit (au 2026-12-23) [3]
- **Site web:** https://www.superserve.ai/ [3]

## Présentation générale et périmètre open source

**Superserve** est une plateforme cloud de bacs à sable (sandboxes) conçue pour les agents d'intelligence artificielle (IA) s'exécutant sur de longues durées et nécessitant des environnements persistants sur plusieurs tours d'interaction, jours ou semaines.[3] Selon le site web du projet et sa fiche dans les annuaires de produits, chaque bac à sable s'exécute sous la forme d'une **microVM Firecracker** (une technologie de virtualisation légère) sur des hôtes bare-metal adossés à un stockage NVMe, ce qui l'isole des autres bacs à sable ainsi que de la machine locale du développeur.[3][7]

L'inspection du dépôt GitHub public (`superserve-ai/superserve`, créé le 10 octobre 2025 ; 533 étoiles et 63 forks au 23 décembre 2026) met en évidence une distinction importante quant à son périmètre :[1][2] - **Ce qui est open source (Apache-2.0)** : le répertoire `packages/` contient `cli` (`@superserve/cli`), `mcp` (`@superserve/mcp`), `python-sdk` (`superserve`, Python >=3.9), `sdk` (`@superserve/sdk`), `ui`, `tailwind-config` et `typescript-config` ; `apps/` contient `console` (tableau de bord Next.js 16), `mcp` et `ui-docs` ; s'y ajoutent `docs/` (Mintlify) et des tests de bout en bout, le tout géré avec Bun workspaces, Turborepo et uv.[1][2] Le site web du projet indique également que « les SDK TypeScript et Python, la CLI et le serveur MCP sont sur GitHub sous licence Apache-2.0 ».[3] - **Ce qui ne figure pas dans le dépôt public** : l'hyperviseur de microVM Firecracker hébergé et l'environnement d'exécution serveur du plan de contrôle (control plane) ne sont pas présents dans le dépôt.[1] Pour les infrastructures privées, le site web mentionne l'option **« Déployer dans votre propre VPC »** (*Deploy in your own VPC*) sur AWS, GCP ou Azure pour un groupe restreint de partenaires pilotes, plutôt qu'une documentation d'auto-hébergement open source.[3]

## Fonctionnalités, serveur MCP et contrôles de sécurité (affirmations du projet)

Selon le site web de Superserve, les annonces de son blog et les synthèses d'annuaires tiers, la plateforme offre les fonctionnalités suivantes :[3][4][6][7] - **Mise en pause, reprise et clonage d'instantanés** : la mise en pause sauvegarde sur disque un point de contrôle (checkpoint) de la mémoire, des processus en cours d'exécution et de l'état du système de fichiers, tout en interrompant la facturation du calcul pendant l'inactivité ; les commandes ultérieures ou les appels `connect()` relancent le bac à sable. Les instantanés (snapshots) permettent de créer des branches indépendantes (forks) à partir d'un état préparé commun afin de mener des exécutions ou des évaluations en parallèle.[3][7] - **Réseau programmable** : prend en charge les listes d'autorisation et de blocage du trafic sortant (egress) par bloc CIDR et par nom de domaine, la journalisation des requêtes HTTP/HTTPS sortantes (autorisées, bloquées ou en échec), ainsi que des URL de prévisualisation publiques ou protégées par jeton.[3][7] - **Courtier de secrets (secrets broker)** : les articles de blog du projet et les descriptions sur les places de marché indiquent que les clés API ne sont pas placées directement à l'intérieur du bac à sable ; les variables d'environnement contiennent à la place des jetons mandataires (proxy tokens), et les véritables identifiants sont substitués à la périphérie du réseau uniquement vers les hôtes sortants approuvés, avec un audit de leur utilisation.[4][7] - **Interfaces et intégrations** : prend en charge TypeScript, Python, une API REST, la CLI (`superserve mcp serve`) et `@superserve/mcp` (documenté dans CorpusIQ pour les configurations MCP via stdio utilisant `SUPERSERVE_API_KEY` ou la connexion CLI via `~/.superserve/config.json`).[3][6] Des billets de blog publiés entre mai et novembre 2026 décrivent des intégrations avec les évaluations Harbor/Terminal-Bench, Cursor Cloud Agents, Phaser, Claude Managed Agents, Hermes et OpenClaw.[4] - **Déclarations sur la tarification et la conformité** : Superserve indique que les utilisateurs peuvent débuter par un essai gratuit limité (sans carte bancaire requise), avec des forfaits payants commençant à **20 $/mois** incluant 20 $ de consommation, ainsi que des offres Pro et Enterprise.[3] Son site web affirme que le service est **« conforme HIPAA »** (*HIPAA compliant*) et que la certification **« SOC 2 Type II est en cours d'audit »** (*SOC 2 Type II in audit*), avec un lien vers un centre de confiance (trust center).[3]

## Versions des paquets et comparaisons non vérifiées

Au 23 décembre 2026, la branche `main` du dépôt GitHub répertorie `@superserve/sdk` en version **0.15.0**, le paquet Python `superserve` en **0.15.0**, `@superserve/cli` en **2.0.0** et `@superserve/mcp` en **0.8.0**.[1] Une publication communautaire antérieure sur daily.dev (14 mai 2026) faisait référence à une version plus ancienne du SDK, la `0.6.0`.[5]

La page d'accueil de Superserve affiche un graphique de latence au démarrage attribué à **« ComputeSDK, Oct 23, 2026 »**, indiquant le temps médian écoulé entre l'appel `create()` et la première commande sur 100 bacs à sable simultanés (`0,41 s` pour Superserve, contre les valeurs affichées de `0,68 s` pour Cloudflare, `0,72 s` pour Vercel, `1,07 s` pour Modal, `1,09 s` pour Daytona, `1,44 s` pour E2B et `3,12 s` pour Google Cloud Run).[3] La méthodologie de test sous-jacente de ComputeSDK, la configuration matérielle et le jeu de données brut n'ayant pas été consultés ni vérifiés de manière indépendante lors de cet examen, ces chiffres sont rapportés uniquement à titre d'**affirmations affichées par le projet**, et non comme un classement de performance établi de façon indépendante.[3]

## Limites et éléments non confirmés

Au 23 décembre 2026, les éléments suivants n'ont pas pu être confirmés dans les sources examinées :[1][3] - Des audits de sécurité indépendants réalisés par des tiers concernant l'isolation des bacs à sable, la résistance aux attaques par canal auxiliaire (side-channel) ou l'obtention définitive de la certification SOC 2 Type II (indiquée sur le site comme « en cours d'audit »).[3] - Les grilles tarifaires complètes des offres Pro et Enterprise, les plafonds exacts de crédits de l'essai gratuit et les conditions des accords de niveau de service (SLA).[3] - Une reproduction indépendante ou la méthodologie brute à l'origine du graphique de latence ComputeSDK affiché sur la page d'accueil de Superserve.[3] - Le code de déploiement public auto-hébergé ou les instructions permettant d'exécuter l'infrastructure dorsal (backend) Firecracker en dehors du service géré ou de l'offre VPC pour partenaires pilotes de Superserve.[1][3]

## Questions fréquentes

### L'intégralité du backend de Superserve est-elle open source ?

Non. Le dépôt GitHub sous licence Apache-2.0 (superserve-ai/superserve) contient les SDK TypeScript et Python, la CLI, le serveur MCP, la console Next.js, les paquets d'interface utilisateur, la documentation et les tests. L'environnement d'exécution des microVM Firecracker hébergé et le plan de contrôle ne sont pas inclus dans ce dépôt ; l'utilisation en cloud privé est proposée par le biais d'une intégration VPC réservée aux partenaires pilotes. [1][2][3]

### Quels langages de SDK et quels outils Superserve fournit-il ?

Le dépôt comprend des SDK pour TypeScript (@superserve/sdk 0.15.0) et Python (superserve 0.15.0, nécessitant Python 3.9 ou une version ultérieure), une CLI (@superserve/cli 2.0.0), un serveur MCP (@superserve/mcp 0.8.0) ainsi qu'une API REST. [1][2][3]

### Comment fonctionne le courtier de secrets de Superserve selon la documentation du projet ?

Selon le blog de Superserve et sa fiche sur les places de marché, les clés API ne sont pas stockées directement dans le bac à sable. Les variables d'environnement contiennent des jetons mandataires (proxy tokens), et la plateforme les remplace par l'identifiant réel à la périphérie du réseau uniquement pour les hôtes sortants approuvés, tout en journalisant leur utilisation. [4][7]

### A-t-il été vérifié de manière indépendante que Superserve est plus rapide qu'E2B, Modal ou Daytona ?

La page d'accueil de Superserve cite un graphique de ComputeSDK daté du 23 octobre 2026 indiquant un temps de démarrage médian de 0,41 s pour 100 bacs à sable simultanés. La méthodologie de test sous-jacente et les données brutes n'ayant pas fait l'objet d'une vérification indépendante dans les sources examinées, il n'est pas confirmé que Superserve soit plus rapide que les plateformes concurrentes. [3]

### Quels détails de tarification et de conformité Superserve annonce-t-il ?

Son site web mentionne un essai gratuit limité sans carte bancaire requise et des forfaits payants à partir de 20 $/mois (incluant 20 $ de consommation), ainsi que des offres Pro et Enterprise pour des bacs à sable de plus grande capacité. Il déclare être conforme à la norme HIPAA et indique que l'audit SOC 2 Type II est actuellement en cours. [3]

## Phrases citables

- Le dépôt GitHub superserve-ai/superserve est publié sous licence Apache-2.0 et distribue les SDK TypeScript (@superserve/sdk 0.15.0) et Python (superserve 0.15.0, >=3.9), @superserve/cli (2.0.0), @superserve/mcp (0.8.0), l'interface de la console et la documentation, mais pas l'environnement d'exécution serveur Firecracker hébergé. [1][2]
- Superserve décrit ses bacs à sable comme des microVM Firecracker prenant en charge la mise en pause et la reprise (avec conservation de la mémoire, des processus et du disque), le clonage d'instantanés, des règles de trafic sortant par CIDR ou domaine, la journalisation des requêtes et la substitution d'identifiants en périphérie réseau. [3][4][7]
- Le site web de Superserve indique que les forfaits payants commencent à 20 $/mois (20 $ de consommation inclus), que le déploiement en cloud privé s'effectue via l'intégration VPC sur AWS/GCP/Azure pour les partenaires pilotes, et revendique la conformité HIPAA avec une certification SOC 2 Type II en cours d'audit. [3]
- La page d'accueil de Superserve affiche un graphique de latence au démarrage attribué à ComputeSDK (23 oct. 2026) créditant Superserve de 0,41 s, mais la méthodologie brute et une vérification indépendante n'ont pas pu être examinées. [3]
- CorpusIQ documente la configuration de @superserve/mcp via SUPERSERVE_API_KEY ou par connexion CLI (~/.superserve/config.json) en utilisant le transport stdio. [6]

## Chronologie

- 2025-10-10: Création du dépôt GitHub public superserve-ai/superserve. [1]
- 2026-05-14: Mise en avant du dépôt sur daily.dev, mentionnant la version antérieure 0.6.0 du SDK. [5]
- 2026-06-19: Publication par Superserve d'un billet de blog présentant la substitution d'identifiants en périphérie Superserve Secrets (à la suite d'un article du 12 juin sur l'intégration avec Claude Managed Agents). [4]
- 2026-10-01: Publication par Superserve d'un billet d'intégration consacré à l'exécution de Cursor Cloud Agents sur des bacs à sable Superserve. [4]
- 2026-11-04: Publication par Superserve d'un guide sur l'exécution d'évaluations Harbor et Terminal-Bench en parallèle dans des bacs à sable cloud. [4]
- 2026-12-22: Push du commit le plus récent sur la branche main de superserve-ai/superserve (observé le 23 déc. 2026). [1]

## Sources

1. superserve-ai/superserve: Sandbox infrastructure for AI Agents. GitHub / Superserve. https://github.com/superserve-ai/superserve (consulté 2026-12-23; tier 3: official site)
2. Superserve README.md. GitHub / Superserve. https://raw.githubusercontent.com/superserve-ai/superserve/main/README.md (consulté 2026-12-23; tier 3: official site)
3. Superserve | Virtual machines for long-running agents. Superserve. https://www.superserve.ai/ (consulté 2026-12-23; tier 3: official site)
4. Blog | Superserve - Virtual machines for long-horizon agents. Superserve. https://www.superserve.ai/blog/ (consulté 2026-12-23; tier 3: official site)
5. GitHub - superserve-ai/superserve: Sandbox infrastructure for AI Agents. daily.dev. publié 2026-05-14. https://daily.dev/posts/yba8xuinv (consulté 2026-12-23; tier 2: academic or news)
6. Superserve MCP - Sandbox Infrastructure for AI Agents. CorpusIQ Docs. https://www.corpusiq.io/docs/hermes/mcp/servers/external/superserve-mcp (consulté 2026-12-23; tier 2: academic or news)
7. Superserve: Firecracker VM Sandboxes for AI Agents, Pricing. The AI Agent Marketplace. https://theaiagentmarketplace.ai/launches/superserve (consulté 2026-12-23; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Superserve." Version bfeaaaaf, 2026-12-23. https://mimirwiki.com/fr/wiki/superserve
---

Canonical page: [https://mimirwiki.com/fr/wiki/superserve](https://mimirwiki.com/fr/wiki/superserve)
