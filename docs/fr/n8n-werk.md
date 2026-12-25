---
title: "n8n Werk"
subtitle: "Espace de travail de bureau open source (Apache-2.0) pour le codage par agents (aperçu de recherche) de n8n Labs"
canonical_url: https://mimirwiki.com/fr/wiki/n8n-werk
language: fr
page_class: entity
revision_sha256: 4126223536efd8b98dfbf813609d960ac0d1df76db2fab64be6b940e5f1239ff
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/n8n-werk.md
  txt: https://mimirwiki.com/fr/wiki/n8n-werk.txt
  json: https://mimirwiki.com/fr/wiki/n8n-werk.json
  jsonld: https://mimirwiki.com/fr/wiki/n8n-werk.jsonld
translations:
  en: https://mimirwiki.com/wiki/n8n-werk
  ko: https://mimirwiki.com/ko/wiki/n8n-werk
  ja: https://mimirwiki.com/ja/wiki/n8n-werk
  zh: https://mimirwiki.com/zh/wiki/n8n-werk
  es: https://mimirwiki.com/es/wiki/n8n-werk
  de: https://mimirwiki.com/de/wiki/n8n-werk
  pt: https://mimirwiki.com/pt/wiki/n8n-werk
  ru: https://mimirwiki.com/ru/wiki/n8n-werk
  it: https://mimirwiki.com/it/wiki/n8n-werk
  hi: https://mimirwiki.com/hi/wiki/n8n-werk
  ar: https://mimirwiki.com/ar/wiki/n8n-werk
---

> Canonical page: [https://mimirwiki.com/fr/wiki/n8n-werk](https://mimirwiki.com/fr/wiki/n8n-werk)

# n8n Werk

> n8n Werk (n8n-io/werk) est un espace de travail de bureau gratuit et open source (Apache-2.0) pour agents en aperçu de recherche de n8n Labs, distinct de la plateforme principale d'automatisation n8n et de n8n Assistant. Créé le 10 décembre 2026, le dépôt TypeScript comptait 750 étoiles, 65 forks et 1 785 commits au 25 décembre 2026, avec pour dernière version la v0.1.103 (2026-12-25). Il propose des fils parallèles via Git worktrees, une révision humaine avant fusion, des diagrammes visuels et prototypes cliquables, des bots autonomes en arrière-plan et l'utilisation de ses propres modèles. La PR #246 ajoutant la base Windows x64 et la prise en charge de WSL 2 a été fusionnée le 24 décembre 2026, et la v0.1.103 fournit des installateurs macOS, Linux AppImage et Windows setup.exe. Les conditions officielles précisent ne pas restreindre les droits Apache-2.0.

n8n Werk (github.com/n8n-io/werk) est un espace de travail de bureau open source pour agents de codage développé par n8n Labs (n8n GmbH, Berlin) et publié en décembre 2026 sous licence Apache 2.0 sous forme d'aperçu de recherche préliminaire (research preview). Distinct de la plateforme principale d'automatisation de flux de travail à base de nœuds de n8n, Werk exécute son propre harnais d'agent personnalisable, des fils de codage parallèles basés sur des arbres de travail Git (worktrees), des sorties visuelles de diagrammes et de prototypes, ainsi que des bots autonomes récurrents en utilisant les propres clés ou abonnements de fournisseurs de modèles de l'utilisateur.

**Aussi connu sous le nom de:** Werk, n8n-io/werk, 엔에이트엔 워크

## Faits clés

- **Développeur / Statut:** n8n Labs (n8n GmbH, Berlin) ; aperçu de recherche préliminaire [5]
- **Licence / Conditions:** Licence Apache 2.0 ; les conditions de Werk ne restreignent pas les droits Apache-2.0 [5]
- **Dernière version (2026-12-25):** v0.1.103 (2026-12-25T13:24Z ; macOS, Linux AppImage, Windows setup.exe) (au 2026-12-25) [2]
- **Indicateurs GitHub (2026-12-25):** 750 étoiles, 65 forks, 1 785 commits, 30 tickets ouverts (TypeScript) (au 2026-12-25) [1]
- **Windows x64 (PR #246):** Fusionnée le 2026-12-24T22:15Z (incluse à partir de la v0.1.102) (au 2026-12-25) [6]

## Informations de base

- **Nom du produit:** n8n Werk (dépôt : n8n-io/werk) [1]
- **Développeur:** n8n Labs / n8n GmbH (Novalisstr. 10, Berlin, Allemagne) [5]
- **Stade de développement:** Aperçu de recherche (research preview) [5]
- **Création du dépôt:** 10 décembre 2026 [1]
- **Langage principal:** TypeScript [1]
- **Licence du code source:** Licence Apache 2.0 [1]
- **Dernière version:** v0.1.103 (25 décembre 2026) (au 2026-12-25) [2]
- **Aperçu GitHub (2026-12-25):** 750 étoiles, 65 forks, 1 785 commits (au 2026-12-25) [1]
- **Artefacts de version (v0.1.103):** macOS (.dmg/.zip), Linux x86_64 (.AppImage), Windows x64 (-setup.exe), CLI (.tgz) [2]

## Distinction par rapport à la plateforme d'automatisation principale n8n

n8n Werk est un **produit distinct** de la plateforme établie d'automatisation de flux de travail à base de nœuds de n8n ainsi que de `n8n Assistant` (qui construit, exécute et corrige des flux de travail n8n à partir d'instructions en langage courant pour les équipes Enterprise auto-hébergées).[8] Développé par **n8n Labs** en tant qu'**aperçu de recherche** préliminaire (research preview), Werk est un espace de travail de bureau autonome centré sur le génie logiciel et le codage par agents plutôt que sur des nœuds de flux de travail par glisser-déposer.[5][7][8]

Le dépôt GitHub `n8n-io/werk` le décrit comme « un espace de travail open source pour agents doté de son propre harnais SoTA et de bots autonomes ».[1] (« SoTA » correspond à la propre description du projet plutôt qu'à une affirmation évaluée par un banc d'essai indépendant.)

## Capacités principales et approche « apportez votre propre modèle »

Selon le dépôt du projet et les analyses indépendantes de Create With (`2026-12-21`) et d'AIAgentsList, Werk réunit plusieurs fonctionnalités au sein d'une même application de bureau :[1][7][8]

- **Fils parallèles basés sur les arbres de travail Git (Git worktrees) :** les utilisateurs peuvent exécuter plusieurs tâches de codage côte à côte dans des arbres de travail Git isolés et examiner les modifications proposées avant de les intégrer à la base de code.[7][8]
- **Harnais d'agent personnalisable :** contrairement aux enveloppes (wrappers) strictement liées à des agents CLI externes, Werk exécute son propre harnais d'agent que les développeurs peuvent modifier.[1][7][8]
- **Artefacts visuels et bots autonomes :** les fils d'exécution peuvent générer des diagrammes et des prototypes cliquables en complément du code, et les tâches récurrentes peuvent être confiées à des bots autonomes opérant en arrière-plan.[1][7][8]
- **Apportez votre propre modèle (Bring your own model) :** les utilisateurs connectent leurs propres clés API ou abonnements auprès de fournisseurs de modèles (tels qu'un accès à Claude ou ChatGPT).[7][8]

## Licence Apache-2.0 et conditions d'utilisation de Werk

Le code source de `n8n-io/werk` est distribué sous **licence Apache 2.0** (Apache License 2.0).[1] Parallèlement, n8n GmbH maintient les **conditions d'utilisation de Werk** (Werk Terms of Use, mises à jour pour la dernière fois le **21 décembre 2026**), qui régissent l'utilisation de Werk tel que distribué par n8n ainsi que les éventuels services exploités par n8n pour celui-ci.[5] Ces conditions stipulent explicitement que **« rien dans les présentes conditions ne restreint les droits accordés par cette licence »** ("nothing in these Terms restricts the rights that licence grants"), confirmant que les droits relatifs au code source sous licence Apache-2.0 demeurent sans restriction.[5]

## Versions de décembre 2026, indicateurs du dépôt et PR #246

Au **25 décembre 2026** (`23:00 UTC`), le dépôt `n8n-io/werk` (créé le 10 décembre 2026) recense **750 étoiles**, **65 forks**, **30 tickets ouverts** et **1 785 commits**, avec un rythme soutenu de publications quotidiennes :[1][2]

| Jalon / Version | Horodatage (UTC) | Détails notables |
| --- | --- | --- |
| **v0.1.100** | 2026-12-23 09:52 | Correctif du menu contextuel des diagrammes, profil AppArmor pour Linux AppImage sur Ubuntu 24.04+, télémétrie `worktree_created` [4] |
| **v0.1.101** | 2026-12-24 12:49 | Mises à jour continues de l'application de bureau et du noyau avant la fusion Windows [3] |
| **Fusion de la PR #246** | 2026-12-24 22:15 | Fusion de la **base Windows x64**, des adaptateurs de plateforme, du test de fumée CI, du bac à sable restreint Windows et du noyau WSL 2 [6] |
| **v0.1.102** | 2026-12-24 22:39 | Première version intégrant les ressources d'installation Windows x64 issues de la PR #246 [2] |
| **v0.1.103 (dernière)** | 2026-12-25 13:24 | Expérience développeur (DX) pour la création de mods et accès MCP en lecture seule, optimisations de performances multiplateformes, déclencheur de révision de tableau ; inclut `mac.dmg`, `linux-x86_64.AppImage` et `setup.exe` [2] |

À noter que certains répertoires tiers antérieurs (tels qu'AIAgentsList) décrivent encore Werk comme limité aux Mac Apple Silicon et à Linux sans prise en charge de Windows, ce qui reflète l'état antérieur à la fusion de la PR #246 du 24 décembre 2026 et aux versions ultérieures dotées d'un installateur Windows.[2][6][7]

## Éléments non confirmés et limites de l'aperçu de recherche

Au 25 décembre 2026, les éléments suivants restent non confirmés dans les sources citées :

- **Feuille de route hébergée / entreprise :** aucun calendrier de sortie ni aucune tarification ne sont confirmés pour une édition hébergée, cloud ou entreprise gérée de n8n Werk.[7]
- **Audits de sécurité et bancs d'essai indépendants :** aucun audit de sécurité par un tiers ni aucun banc d'essai de codage indépendant comparant le harnais de Werk à des agents de codage concurrents n'a été confirmé.[7]
- **Stabilité en production :** les conditions officielles et les répertoires indépendants qualifient Werk d'**aperçu de recherche** préliminaire (research preview), et non de version stable prise en charge pour la production.[5][7][8]

## Questions fréquentes

### En quoi n8n Werk diffère-t-il de la plateforme d'automatisation principale n8n ?

n8n Werk est un espace de travail de bureau distinct conçu pour le codage parallèle avec des agents d'IA, des harnais personnalisés, des prototypes visuels et des bots autonomes, contrairement à l'outil d'automatisation de flux de travail à base de nœuds de n8n ou à n8n Assistant. [1][8]

### Quelle licence n8n Werk utilise-t-il, et les conditions d'utilisation la restreignent-elles ?

Le code source est publié sous licence Apache 2.0. Les conditions d'utilisation de Werk (Werk Terms of Use) de n8n GmbH (mises à jour le 21 décembre 2026) indiquent explicitement qu'aucune disposition des conditions ne restreint les droits accordés par la licence Apache-2.0. [1][5]

### n8n Werk prend-il en charge Windows ?

Oui. La PR #246 ajoutant la base Windows x64, les adaptateurs de plateforme, un bac à sable restreint et la prise en charge du noyau WSL 2 a été fusionnée le 24 décembre 2026, et la version v0.1.103 (25 décembre 2026) distribue un installateur Windows setup.exe aux côtés des versions macOS et Linux AppImage. [2][6]

### Quelles sont la dernière version et l'activité GitHub de n8n Werk au 25 décembre 2026 ?

Au 25 décembre 2026 (23:00 UTC), la dernière version est la v0.1.103 (publiée à 13:24 UTC), et le dépôt enregistre 750 étoiles, 65 forks, 30 tickets ouverts et 1 785 commits. [1][2]

### n8n Werk est-il prêt pour une utilisation en production en entreprise ?

Non ; tant les conditions officielles de n8n que les évaluations indépendantes décrivent Werk comme un aperçu de recherche préliminaire (research preview). Aucun calendrier de lancement commercial pour équipes hébergées ni aucun audit de sécurité tiers n'est encore confirmé. [5][7][8]

## Phrases citables

- n8n Werk (github.com/n8n-io/werk) est un espace de travail de bureau open source sous licence Apache-2.0 pour agents de codage (aperçu de recherche) développé par n8n Labs, distinct de la plateforme principale d'automatisation de flux de travail n8n. [1][5][8]
- Les conditions d'utilisation de Werk (Werk Terms of Use) de n8n (mises à jour le 21 décembre 2026) stipulent explicitement que rien dans les conditions ne restreint les droits accordés par la licence Apache 2.0. [5]
- Au 25 décembre 2026, n8n-io/werk compte 750 étoiles, 65 forks, 1 785 commits, et sa dernière version est la v0.1.103 (publiée le 2026-12-25T13:24Z). [1][2]
- La PR #246 (base Windows x64, adaptateurs de plateforme, test de fumée CI et noyau WSL 2) a été fusionnée le 24 décembre 2026, et la v0.1.103 fournit des installateurs macOS, Linux x86_64 AppImage et Windows setup.exe. [2][6]
- Aucun audit de sécurité tiers indépendant, banc d'essai de codage ou calendrier de lancement d'une version commerciale hébergée pour n8n Werk n'est confirmé au 25 décembre 2026. [7]

## Chronologie

- 2026-12-10: Le dépôt TypeScript n8n-io/werk a été créé sur GitHub sous licence Apache-2.0. [1]
- 2026-12-21: Create With a couvert la sortie open source de n8n Werk, et n8n a mis à jour les conditions d'utilisation de Werk (Werk Terms of Use). [5][8]
- 2026-12-23: La version v0.1.100 a été publiée avec la prise en charge d'AppArmor pour Linux AppImage et des correctifs d'interface ; la PR #246 pour Windows x64 a été ouverte. [4][6]
- 2026-12-24: La version v0.1.101 est sortie (12:49 UTC), la PR #246 (base Windows x64 et WSL 2) a été fusionnée (22:15 UTC) et la v0.1.102 a été publiée (22:39 UTC). [2][3][6]
- 2026-12-25: La version v0.1.103 a été publiée (13:24 UTC) avec des améliorations pour la création de mods, un accès MCP en lecture seule et des installateurs multiplateformes. [2]

## Sources

1. n8n-io/werk Repository. GitHub (n8n Labs). publié 2026-12-10. https://github.com/n8n-io/werk (consulté 2026-12-25; tier 3: official site)
2. Releases (latest v0.1.103) · n8n-io/werk. GitHub (n8n Labs). publié 2026-12-25. https://github.com/n8n-io/werk/releases (consulté 2026-12-25; tier 3: official site)
3. Release n8n Werk 0.1.101. GitHub (n8n Labs). publié 2026-12-24. https://github.com/n8n-io/werk/releases/tag/v0.1.101 (consulté 2026-12-25; tier 3: official site)
4. Release n8n Werk 0.1.100. GitHub (n8n Labs). publié 2026-12-23. https://github.com/n8n-io/werk/releases/tag/v0.1.100 (consulté 2026-12-25; tier 3: official site)
5. n8n Werk Terms of Use. n8n GmbH. publié 2026-12-21. https://n8n.io/legal/werk-terms-of-use/ (consulté 2026-12-25; tier 3: official site)
6. PR #246: Windows x64 foundation, platform adapters, CI smoke test, and WSL 2 core. GitHub (n8n Labs). publié 2026-12-24. https://github.com/n8n-io/werk/pull/246 (consulté 2026-12-25; tier 3: official site)
7. n8n Werk: Open-Source Agent Workspace (Research Preview). AIAgentsList. https://www.aiagentslist.io/agents/n8n-werk (consulté 2026-12-25; tier 2: academic or news)
8. n8n Open-Sources n8n Werk for Parallel Agent Coding. Create With. publié 2026-12-21. https://createwith.com/tool/n8n/updates/n8n-open-sources-n8n-werk-for-parallel-agent-coding (consulté 2026-12-25; tier 2: academic or news)

## Citer cette page

Mimirwiki. "n8n Werk." Version 41262235, 2026-12-25. https://mimirwiki.com/fr/wiki/n8n-werk
---

Canonical page: [https://mimirwiki.com/fr/wiki/n8n-werk](https://mimirwiki.com/fr/wiki/n8n-werk)
