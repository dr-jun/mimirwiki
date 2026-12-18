---
title: "Crush (Charm)"
subtitle: "Agent de programmation IA en terminal multiplateforme de Charmbracelet prenant en charge plusieurs LLM, LSP et MCP"
canonical_url: https://mimirwiki.com/fr/wiki/charm-crush
language: fr
page_class: entity
revision_sha256: 9ef78626091a4f826d18d742a1a80262240f921e8d4c9b9db5fc82d62c0f9fbb
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/charm-crush.md
  txt: https://mimirwiki.com/fr/wiki/charm-crush.txt
  json: https://mimirwiki.com/fr/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/fr/wiki/charm-crush.jsonld
translations:
  en: https://mimirwiki.com/wiki/charm-crush
  ko: https://mimirwiki.com/ko/wiki/charm-crush
  ja: https://mimirwiki.com/ja/wiki/charm-crush
  zh: https://mimirwiki.com/zh/wiki/charm-crush
  es: https://mimirwiki.com/es/wiki/charm-crush
  de: https://mimirwiki.com/de/wiki/charm-crush
  pt: https://mimirwiki.com/pt/wiki/charm-crush
  ru: https://mimirwiki.com/ru/wiki/charm-crush
  it: https://mimirwiki.com/it/wiki/charm-crush
  hi: https://mimirwiki.com/hi/wiki/charm-crush
  ar: https://mimirwiki.com/ar/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/fr/wiki/charm-crush](https://mimirwiki.com/fr/wiki/charm-crush)

# Crush (Charm)

> Distribué sous forme de binaire lié statiquement pour macOS, Linux, Windows, Android et les systèmes BSD, Crush s'exécute par défaut dans une interface utilisateur en terminal (TUI) et prend en charge l'automatisation sans interface (headless), le changement de modèle en cours de session et les sessions par projet. Publié en version v1.0.0 le 10 décembre 2026 UTC, Crush a ajouté un panneau de terminal interactif avec passage de contrôle du clavier à l'utilisateur (ctrl+t), un compactage de contexte préservant la fin de session et un site de documentation dédié sous licence FSL-1.1-MIT.

Crush est un agent de programmation IA en terminal développé par Charmbracelet, Inc. qui connecte les grands modèles de langage (LLM), les protocoles de serveur de langage (LSP) et les outils du protocole de contexte de modèle (MCP) choisis par le développeur directement aux bases de code locales et aux flux de travail en shell.

**Aussi connu sous le nom de:** Crush, Charm Crush, charmbracelet/crush

## Faits clés

- **Développeur:** Charmbracelet, Inc. [6]
- **Sortie v1.0.0:** 10 décembre 2026 (15:43 UTC) [1]
- **Licence:** FSL-1.1-MIT (MIT après 2 ans) [6]
- **Extensions:** LSP, MCP (http/stdio/sse), Channels [2]
- **Plateformes:** macOS, Linux, Windows, BSD, Android [2]

## Informations de base

- **Développeur:** Charmbracelet, Inc. [6]
- **Catégorie:** Agent de programmation IA en terminal (TUI / CLI) [1]
- **Version 1.0.0:** 10 décembre 2026 UTC [1]
- **Licence:** FSL-1.1-MIT [6]
- **Prise en charge des modèles:** Multimodèle ; API OpenAI/Anthropic [2]
- **Documentation:** crush.charm.land [1]

## Conception de base et écosystème

Conçu sur l'écosystème terminal Charm, Crush est un agent de programmation lié statiquement fonctionnant par défaut dans une interface utilisateur en terminal complète (TUI) tout en pouvant s'exécuter en mode sans interface (headless).[1][2] Plutôt que de lier les développeurs à un seul fournisseur de modèles, Crush prend en charge plusieurs fournisseurs de LLM ainsi que des API personnalisées compatibles OpenAI ou Anthropic, permettant de changer de modèle en milieu de session tout en conservant le contexte de la conversation et en gérant plusieurs sessions par projet.[2][3]

Crush intègre les protocoles de serveur de langage (LSP) pour l'intelligence de code, étend ses capacités via des serveurs du protocole de contexte de modèle (MCP) sur `http`, `stdio` et `sse`, et prend en charge l'envoi d'événements en temps réel dans les sessions via Claude Channels.[2] La prise en charge native couvre macOS, Linux, Windows (PowerShell et WSL), Android, FreeBSD, OpenBSD et NetBSD, avec des paquets disponibles via Homebrew, npm, Winget, Arch AUR, FreeBSD pkg et `go install`.[2][7]

## Version 1.0.0 : terminaux interactifs et compactage

Publiée le 10 décembre 2026 (15:43 UTC), la version Crush v1.0.0 a introduit un site de documentation dédié (`crush.charm.land`) ainsi qu'un terminal interactif ancré au-dessus de l'éditeur.[1][3] Contrairement aux exécutions de commandes non interactives précédentes qui pouvaient rester bloquées sur des invites, le terminal interactif permet à l'agent de piloter des programmes tels que `git commit`, un REPL Python, `gh auth login` ou des TUI plein écran sous le regard de l'utilisateur, ou de passer la main au clavier à l'utilisateur via `ctrl+t` pour saisir des mots de passe, des codes de double authentification ou des messages de commit avant de rendre le contrôle à l'agent.[1]

La version 1.0.0 a également repensé le compactage de contexte pour les sessions longues : Crush conserve textuellement la partie la plus récente de la conversation (configurable via `compaction tail-tokens`, soit 15 % de la fenêtre de contexte par défaut), résume uniquement les messages antérieurs, raccourcit les anciennes sorties d'outils, affiche une carte récapitulative tout en enregistrant la transcription complète dans un fichier local et propose une mémoire optionnelle inter-compactage (`observe-memory`).[1][4]

## Autorisations d'outils et licence

Par défaut, Crush demande l'approbation de l'utilisateur avant d'exécuter des outils, avec un comportement des permissions ajustable par configuration afin que les équipes et les utilisateurs individuels puissent trouver un équilibre entre automatisation et sécurité.[4][5]

Crush v1.0.0 est distribué sous la Functional Source License, version 1.1, MIT Future License (`FSL-1.1-MIT`), copyright 2025-2026 Charmbracelet, Inc.[6] Selon les termes de FSL-1.1-MIT, chaque version publiée devient également soumise aux conditions de la licence MIT deux ans après sa date de publication.[6]

## Facteurs de performance non confirmés

Les notes de version et la documentation officielles décrivent l'architecture, les options de configuration et les méthodes d'installation multiplateformes de Crush.[1][2][4][7] Au 13 décembre 2026, les benchmarks indépendants de complétion de tâches selon les systèmes d'exploitation et les fournisseurs de LLM connectés, ainsi que l'impact quantitatif du compactage préservant la fin de session sur de vastes bases de code multifichiers, demeurent non confirmés.[1][4]

## Questions fréquentes

### Qu'est-ce que Crush de Charm ?

Crush est un agent de programmation IA en terminal développé par Charmbracelet qui connecte les LLM, LSP et serveurs MCP choisis par le développeur aux bases de code locales sur macOS, Linux, Windows, Android et BSD. [1][2]

### Comment fonctionne le terminal interactif dans Crush v1.0.0 ?

Crush v1.0.0 ajoute un véritable terminal interactif ancré au-dessus de l'éditeur où l'agent peut piloter des programmes interactifs (comme git commit ou gh auth login) et où les utilisateurs peuvent appuyer sur ctrl+t à tout moment pour reprendre ou rendre le contrôle du clavier. [1]

### Comment Crush gère-t-il les longues sessions de programmation ?

Son mécanisme de compactage v1.0.0 conserve textuellement la partie la plus récente de la conversation (par défaut 15 % de la fenêtre de contexte), résume les tours précédents, raccourcit les anciennes sorties d'outils et enregistre la transcription complète dans un fichier. [1][4]

### Sous quelle licence Crush v1.0.0 est-il publié ?

Crush v1.0.0 utilise la licence Functional Source License 1.1 avec MIT Future License (FSL-1.1-MIT), selon laquelle chaque version publiée passe en outre sous licence MIT deux ans après sa sortie. [6]

## Phrases citables

- Charmbracelet a publié Crush v1.0.0 le 10 décembre 2026 (15:43 UTC) en tant qu'agent de programmation IA en terminal multiplateforme lié statiquement. [1][2]
- Crush v1.0.0 a introduit un terminal interactif ancré au-dessus de l'éditeur avec transfert du contrôle clavier par ctrl+t entre l'agent de programmation et l'utilisateur. [1]
- Crush prend en charge le changement de modèle en cours de session entre plusieurs fournisseurs, le contexte LSP, les serveurs MCP (http, stdio, sse) et le compactage de session préservant la fin de conversation. [1][2][4]
- Crush v1.0.0 est publié sous licence FSL-1.1-MIT, qui accorde les conditions de la licence MIT à une version deux ans après sa publication. [6]

## Chronologie

- 2026-12-10: Charmbracelet publie Crush v1.0.0 sur GitHub (15:43 UTC), introduisant les terminaux interactifs, le compactage préservant la fin de session et le site de documentation crush.charm.land. [1][3]

## Sources

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). publié 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (consulté 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). publié 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (consulté 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (consulté 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (consulté 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (consulté 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). publié 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (consulté 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (consulté 2026-12-13; tier 3: official site)

## Citer cette page

Mimirwiki. "Crush (Charm)." Version 9ef78626, 2026-12-13. https://mimirwiki.com/fr/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/fr/wiki/charm-crush](https://mimirwiki.com/fr/wiki/charm-crush)
