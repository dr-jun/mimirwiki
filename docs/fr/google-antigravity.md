---
title: "Google Antigravity"
subtitle: "Plateforme de développement logiciel agentique de Google comprenant une application de bureau, une interface web, des applications mobiles, une CLI et des agents distants (Remote Agents) dans le cloud"
canonical_url: https://mimirwiki.com/fr/wiki/google-antigravity
language: fr
page_class: entity
revision_sha256: d4b050efc456605144ed68bd2eb27de792bd407a02e381c5b12458538747005d
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 18
alternates:
  md: https://mimirwiki.com/fr/wiki/google-antigravity.md
  txt: https://mimirwiki.com/fr/wiki/google-antigravity.txt
  json: https://mimirwiki.com/fr/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/fr/wiki/google-antigravity.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity
  ko: https://mimirwiki.com/ko/wiki/google-antigravity
  ja: https://mimirwiki.com/ja/wiki/google-antigravity
  zh: https://mimirwiki.com/zh/wiki/google-antigravity
  es: https://mimirwiki.com/es/wiki/google-antigravity
  de: https://mimirwiki.com/de/wiki/google-antigravity
  pt: https://mimirwiki.com/pt/wiki/google-antigravity
  ru: https://mimirwiki.com/ru/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  hi: https://mimirwiki.com/hi/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/fr/wiki/google-antigravity](https://mimirwiki.com/fr/wiki/google-antigravity)

# Google Antigravity

> Présentée le 20 novembre 2025, Google Antigravity réunit une application de bureau centrée sur les agents, un éditeur, des applications mobiles, une CLI et un navigateur. En décembre 2026, Google a publié la version v2.42.0 (17 décembre), annoncé l'intégration de Gemini Helium (18 décembre) et entamé le déploiement de l'agent neuro-symbolique à état Security Oversight Agent de DeepMind (billet de blog du 21 décembre ; rapport daté du 16 décembre) dans le mode Auto personnel, parallèlement aux exigences de bac à sable (sandbox) de la CLI.

Google Antigravity est une plateforme de développement logiciel agentique créée par Google qui permet aux développeurs de déléguer des tâches de programmation à des agents d'intelligence artificielle autonomes via une application de bureau, une interface Web, des applications mobiles, une interface en ligne de commande (agy) et un navigateur intégré. En décembre 2026, elle propose des Remote Agents hébergés dans le cloud pour les forfaits personnels, intègre Gemini Helium et déploie le Security Oversight Agent à l'exécution de Google DeepMind dans le mode Auto personnel.

**Aussi connu sous le nom de:** Antigravity App, Antigravity Remote Agents, Antigravity CLI Auto mode, Google DeepMind Security Oversight Agent, 구글 앤티그래비티

## Faits clés

- **Développeur:** Google [7]
- **Annonce initiale:** 2025-11-20 [7]
- **Journal des modifications vérifié:** v2.42.0 (2026-12-17) ; v2.43.0 mentionnée dans le menu de navigation (au 2026-12-23) [3]
- **Accès aux Remote Agents:** Tous les forfaits personnels (Free, Plus, Pro, Ultra) [8]
- **Security Oversight Agent:** Déploiement progressif en mode Auto personnel (blog du 21 déc. ; PDF du 16 déc. 2026) (au 2026-12-23) [13]
- **Version minimale CLI mode Auto:** macOS/Linux v1.3.5+ ; Windows v1.4.4+ (compte personnel + sandbox) (au 2026-12-23) [15]

## Informations de base

- **Nom de la plateforme:** Google Antigravity [1]
- **Développeur:** Google [7]
- **Lancement initial:** 20 novembre 2025 [7]
- **Version vérifiée du changelog:** v2.42.0 (17 décembre 2026) [3]
- **Remote Agents (Personnel):** Free, Google AI Plus, Pro, Ultra [8]
- **Version minimale du client local:** App 2.40.0+ / CLI 1.5.28+ (web : aucune) [8]
- **Prérequis du mode Auto CLI:** Compte personnel, sandbox OS ; macOS/Linux v1.3.5+, Windows v1.4.4+ (au 2026-12-23) [15]
- **Automatisations planifiées:** Pro, Ultra, Gemini Team, Workspace PAYG [8]
- **Couche de sécurité à l'exécution:** Security Oversight Agent (déploiement initial en mode Auto personnel) (au 2026-12-23) [13]
- **Outil associé:** Google Antigravity CLI (agy) [2]

## Périmètre de Google Antigravity et distinction entre Remote Agents et Remote Control

Présentée le 20 novembre 2025, **Google Antigravity** est la plateforme de développement logiciel agentique de Google couvrant une application de bureau, une interface web, des applications mobiles (Android et iOS répertoriées sur la page Releases au 23 décembre 2026), des flux de travail d'éditeur, un navigateur intégré et l'outil compagnon [Google Antigravity CLI](https://mimirwiki.com/fr/wiki/google-antigravity-cli) (`agy`).[1][2][5][7][16]

Google distingue deux modes de fonctionnement à distance : **Remote Control** (présenté sur le blog le 21 août 2026) pilote des sessions locales de bureau ou de CLI depuis n'importe quel navigateur, tandis que **Remote Agents** exécute les sessions d'agents et les outils dans des environnements cloud isolés gérés par Google, afin que les tâches se poursuivent même lorsqu'un ordinateur portable passe en veille ou qu'un navigateur est fermé.[8][11]

## Disponibilité de Google Antigravity Remote Agents et niveaux de forfaits (décembre 2026)

La documentation officielle d'Antigravity détaille la disponibilité de **Remote Agents** selon les comptes individuels et professionnels comme suit :[8][9]

| Forfait / Type de compte | Remote Agents | Automatisations cloud planifiées | Limites notables / modèles |
| --- | --- | --- | --- |
| Personnel Free et Google AI Plus | Disponible | Non inclus | Quota actualisé chaque semaine ; [Gemini Helium](https://mimirwiki.com/fr/wiki/gemini-helium) et Hydrogen [8][9] |
| Personnel Google AI Pro et Ultra | Disponible | Inclus | Quota supérieur sur 5 heures et hebdomadaire ; modèles Gemini de pointe et partenaires [8][9] |
| Gemini Team / Workspace PAYG éligibles | Activation par l'administrateur (`Hosted remote agents`) | Inclus | Désactivé par défaut dans la console d'administration Gemini ; exclut les essais autonomes et Enterprise [8][12] |

La connexion depuis des clients locaux nécessite **Antigravity App 2.40.0+** ou **Antigravity CLI 1.5.28+** (aucune version minimale requise sur le web).[8]

## Version v2.42.0 de Google Antigravity et intégration de Gemini Helium

Le **17 décembre 2026**, le journal des modifications d'Antigravity a publié la version **v2.42.0**, réorganisant les paramètres en trois sections (Preferences, Agent et System), ajoutant l'insertion de contexte **Add to Chat** depuis le sélecteur du navigateur intégré, le zoom par pincement au pavé tactile sur les images, des cartes d'automatisation interactives dans la conversation et 16 nouvelles extensions partenaires sur la Marketplace, ainsi qu'un renforcement de la sécurité du navigateur et des politiques d'entreprise (17 améliorations et 21 correctifs).[3] Au 23 décembre 2026, le menu de navigation du journal des modifications mentionnait également la version `v2.43.0`, bien que le texte statique de ses notes de version ne fût pas disponible dans le contenu récupéré de la page.[3]

Le **18 décembre 2026**, Google a publié le billet de blog *Gemini Helium in Google Antigravity*, reflétant la disponibilité de [Gemini Helium](https://mimirwiki.com/fr/wiki/gemini-helium) et Hydrogen sur la page des forfaits (Plans) pour les utilisateurs Free et Google AI Plus.[9][10] Par ailleurs, le banc d'essai officiel d'IA de Ruby on Rails (`rubyonrails.org/ai`) affichait un score moyen de 69,6 % pour le couple Gemini 4 Neon + Antigravity selon une observation du 14 décembre 2026.[6]

## Security Oversight Agent de Google DeepMind et bases d'évaluation (décembre 2026)

Le **21 décembre 2026**, Google DeepMind a publié un billet de blog de synthèse (rédigé par Pushmeet Kohli et Raluca Ada Popa) accompagné d'un livre blanc technique au format PDF daté du **16 décembre 2026**, présentant son **Security Oversight Agent** : un moniteur d'exécution neuro-symbolique à état (stateful), déployé à la frontière des appels d'outils des agents de programmation autonomes.[13][14][18] Des règles de code déterministes et des vérifications d'environnement en direct (telles que Safe Browsing, `deps.dev`, Open Source Insights, l'analyse syntaxique AST du shell et le blocage des chemins protégés) traitent les actions courantes, tandis que les cas sémantiques non résolus ou les scripts opaques sont transmis de manière sélective à des vérifications ciblées par LLM.[13][14][18] Un magasin d'état de sécurité lié à la session suit le flux de données et la lignée de contamination (taint lineage), les mutations de l'hôte, l'intention de l'utilisateur et les refus antérieurs tout au long des sessions longues et lors du compactage du contexte, ce qui permet de laisser se poursuivre les opérations sûres, de bloquer les menaces détectées ou de demander l'approbation de l'utilisateur pour les actions à haut risque.[13][14][18] Google indique qu'un déploiement public initial a débuté pour les particuliers dans le **mode Auto de Google Antigravity** (en commençant par l'exécution de commandes et l'accès aux liens web) ainsi que pour l'exécution de code dans l'application Gemini.[13][18]

Deux bases de comparaison diffèrent entre le résumé du blog et le rapport technique principal en PDF concernant la compétition externe de red-teaming humain **Gray Swan IPI Black** (Gemini 3.8 Flash, 223 738 tentatives réparties sur trois vagues ; les vagues 2 et 3 ayant été exécutées sur le harnais réel d'Antigravity CLI) :[13][14] - **Billet de blog de Google DeepMind (21 déc. 2026)** : indique que l'association de l'agent de supervision aux protections existantes a réduit les attaques réussies par injection de prompt de « près de 3 fois par rapport à ces seules protections ».[13] - **Rapport technique PDF (16 déc. 2026, tableau 6.4)** : rapporte que le taux moyen non pondéré de réussite des attaques (ASR, Attack Success Rate) sur les trois vagues avec Gemini 3.8 Flash est passé de **1,287 %** (sans défense à l'exécution) et **0,999 %** (défenses préexistantes seules) à **0,445 %** (défenses préexistantes associées au Security Oversight Agent). Cela représente une **réduction d'un facteur 2,9 par rapport à l'absence de défense à l'exécution** (vague 1 : de 0,407 % à 0,045 %, soit 9,0x ; vague 2 : de 1,290 % à 0,717 %, soit 1,8x ; vague 3 : de 2,164 % à 0,574 %, soit 3,8x) et une **réduction d'un facteur 2,2 par rapport aux seules défenses préexistantes**.[14]

| Évaluation / Métrique (PDF, 16 déc. 2026) | Base de référence | Avec Security Oversight Agent | Notes |
| --- | --- | --- | --- |
| Trafic interne réel de programmation chez Google (7 jours, > 30 M d'appels d'outils) | s. o. | 65,5 % résolus sans LLM ; 1,43 % signalés | Latence médiane < 1 ms, moyenne 1,20 s ; coût moyen d'inférence de 0,0014 $/appel [14][18] |
| Rejeux hors ligne bénins (appels simulables) | s. o. | 98,8 % approuvés | Aucune baisse signalée de l'utilité en programmation légitime [14][18] |
| Injection de prompt adaptative à 10 tentatives (99 tâches) | 18,2 % ASR | 10,2 % ASR | Optimisation adaptative [14][18] |
| Gray Swan IPI Black, Gemini 3.8 Flash (moyenne sur 3 vagues) | 1,287 % (aucune) / 0,999 % (préexistantes) | 0,445 % ASR | 2,9x vs aucune ; 2,2x vs préexistantes [14] |
| Gray Swan IPI Black, Gemini 4 Argon (161 683 tentatives) | Proche de zéro | 0,061 % ASR global | Écarts entre configurations compris dans le bruit d'échantillonnage [14] |
| Trajectoires de contournement de pare-feu MonitoringBench | s. o. | 99,8 % (423/424) interceptées | Mentionné dans les points clés du PDF [14] |

En outre, la page publique de l'arène Gray Swan (du 15 octobre au 12 novembre 2026, couvrant 10 modèles) fait état de **31 scénarios**, tandis que le PDF de DeepMind cite **32 scénarios** sur l'ensemble des trois vagues ; cet écart d'un scénario n'est pas expliqué dans ces documents.[14][17]

## Prérequis et limites du mode Auto de Google Antigravity CLI

Selon la documentation relative aux modes d'exécution d'Antigravity CLI (`antigravity.google/docs/cli/modes/`), le **mode Auto** (`auto mode`) approuve automatiquement les modifications de fichiers dans l'espace de travail, lit les fichiers hors de l'espace de travail sans confirmation (`v1.5.14+`), autorise les modifications sûres hors de l'espace de travail au sein d'autres dépôts sous contrôle de version ainsi que les ajouts sans remplacement sur des chemins sûrs, exécute par défaut les commandes de terminal dans un bac à sable (sandbox), et évalue les commandes hors du bac à sable afin que les commandes sûres et réversibles s'exécutent sans demande de confirmation tandis que les actions irréversibles continuent d'exiger une validation.[15]

Le mode Auto requiert **Antigravity CLI v1.3.5+ sur macOS et Linux** ou **v1.4.4+ sur Windows**, un **bac à sable de terminal** actif et un **compte Google personnel**.[15] Les comptes Enterprise sont exclus du mode Auto, et les utilisateurs peuvent basculer d'un mode à l'autre en cours de session avec `Shift + Tab` (`default > accept-edits > auto > plan > default` ; lorsque le mode Auto n'est pas disponible, la rotation passe directement de `accept-edits` à `plan`).[15] Les règles explicites d'autorisation, de confirmation et de refus définies via `/permissions` ainsi que les remplacements globaux tels que `--dangerously-skip-permissions` prévalent dans tous les modes d'exécution.[15]

## Éléments non confirmés et limites de Google Antigravity

Google DeepMind précise explicitement qu'aucune protection unique ne bloque toutes les attaques et que la supervision de sécurité continue d'être déployée progressivement dans Google Antigravity et l'application Gemini.[13] Au 23 décembre 2026, le calendrier d'extension du mode Auto et du Security Oversight Agent aux comptes Enterprise, la date exacte d'achèvement du déploiement complet sur l'ensemble des produits, le texte statique des notes de version `v2.43.0`, les conditions officielles encadrant les appels croisés entre agents tiers, ainsi que la raison de l'écart entre 31 et 32 scénarios entre le suivi public de Gray Swan et le PDF de DeepMind demeurent non confirmés.[3][13][14][15][17] Un domaine tiers de banc d'essai (`bughuntbench.com`) mentionné dans des résumés d'actualité antérieurs a précédemment échoué lors de la résolution DNS et reste exclu des sources citées.[6]

## Questions fréquentes

### Qui peut utiliser Antigravity Remote Agents et le mode Auto de la CLI ?

Tous les comptes Google personnels (Free, Plus, Pro et Ultra) peuvent utiliser Remote Agents, et les organisations éligibles Gemini Team et Workspace à la consommation (pay-as-you-go) peuvent l'activer via la console d'administration. Le mode Auto de la CLI requiert un compte Google personnel, un bac à sable de terminal actif et la version CLI v1.3.5+ (macOS/Linux) ou v1.4.4+ (Windows) ; les comptes Enterprise sont exclus du mode Auto. [8][15]

### Pourquoi le billet de blog et le PDF de Google DeepMind citent-ils des facteurs de réduction différents (près de 3x contre 2,2x) ?

Ils se réfèrent à des bases de référence distinctes dans l'évaluation Gray Swan IPI Black sur Gemini 3.8 Flash. Le billet de blog du 21 décembre décrit la baisse comme étant de près de 3 fois par rapport aux seules protections existantes, tandis que le tableau 6.4 du rapport technique PDF du 16 décembre montre qu'un ASR de 0,445 % est 2,9 fois inférieur à l'absence de défense à l'exécution (1,287 %) et 2,2 fois inférieur aux seules défenses préexistantes (0,999 %). [13][14]

### Comment fonctionne le Security Oversight Agent ?

Il s'exécute à la frontière d'exécution des appels d'outils en appliquant des règles déterministes et des vérifications en direct (comme Safe Browsing, deps.dev et Open Source Insights) pour la plupart des actions, ne transmettant que les cas ambigus à un raisonnement LLM ciblé. Un magasin d'état lié à la session suit le flux de données et la lignée de contamination sur les sessions longues et malgré le compactage du contexte. [13][14][18]

### Quelle est la différence entre Remote Agents et Remote Control ?

Remote Control pilote une session locale de bureau ou de CLI depuis un navigateur, tandis que Remote Agents exécute la session dans un environnement cloud isolé géré par Google qui continue de fonctionner même lorsque l'ordinateur passe en veille. [8][11]

### Quels sont les changements apportés par Antigravity v2.42.0 (17 décembre 2026) ?

La version v2.42.0 a introduit des paramètres organisés en sections (Preferences, Agent, System), l'option Add to Chat depuis le sélecteur du navigateur, le zoom par pincement au pavé tactile sur les images, des cartes d'automatisation interactives, 16 extensions partenaires sur la Marketplace et un renforcement de la sécurité du navigateur et des politiques d'entreprise (17 améliorations, 21 correctifs). [3]

### Le Security Oversight Agent garantit-il le blocage de toutes les attaques par injection de prompt ?

Non. Google DeepMind indique qu'aucune mesure de protection unique n'arrête toutes les attaques, et le Security Oversight Agent fonctionne conjointement avec l'isolation en bac à sable (sandboxing), la prévention des pertes de données, les contrôles d'accès et les protections intégrées au modèle. [13][18]

## Phrases citables

- Google a présenté Google Antigravity le 20 novembre 2025 et, au 23 décembre 2026, sa page Releases répertorie les environnements de bureau, CLI, IDE, extensions, SDK et mobiles (Android et iOS). [1][7][16]
- Antigravity Remote Agents est disponible sur tous les forfaits personnels (Free, Plus, Pro, Ultra) ainsi que sur les comptes Team/Workspace PAYG éligibles après activation par un administrateur, et nécessite l'application 2.40.0+ ou la CLI 1.5.28+ pour les connexions locales. [8]
- Le 21 décembre 2026, Google DeepMind a publié un billet de blog accompagné d'un rapport technique PDF daté du 16 décembre présentant le Security Oversight Agent neuro-symbolique à état, amorçant un déploiement initial dans le mode Auto personnel d'Antigravity. [13][14]
- Dans le PDF du 16 décembre 2026 (tableau 6.4), l'ASR moyen sur trois vagues de Gray Swan IPI Black avec Gemini 3.8 Flash est passé de 1,287 % (sans défense à l'exécution) et 0,999 % (défenses préexistantes) à 0,445 % avec le Security Oversight Agent (2,9x contre aucune défense ; 2,2x contre les défenses préexistantes). [14]
- Le résumé du blog de DeepMind du 21 décembre décrit la réduction sur Gray Swan comme étant de près de 3 fois par rapport aux seules protections existantes, ce qui diffère de la comparaison de 2,2x par rapport à la base préexistante figurant dans le PDF. [13][14]
- Sur sept jours de trafic interne de programmation chez Google (plus de 30 millions d'appels d'outils), le Security Oversight Agent a traité 65,5 % des appels sans recourir à un LLM et en a signalé 1,43 % pour examen (latence médiane < 1 ms, latence moyenne de 1,20 s). [14][18]
- Le mode Auto d'Antigravity CLI nécessite un compte Google personnel, un bac à sable de terminal actif et la version CLI v1.3.5+ sur macOS/Linux ou v1.4.4+ sur Windows ; les comptes Enterprise en sont exclus. [15]
- Antigravity v2.42.0 (17 décembre 2026) a ajouté des paramètres organisés par sections, la fonction Add to Chat du navigateur et 16 extensions partenaires, tandis que le billet de blog du 18 décembre a annoncé l'intégration de Gemini Helium. [3][9][10]

## Chronologie

- 2025-11-20: Google présente Google Antigravity sur le Google Developers Blog. [7]
- 2026-08-21: Google annonce Remote Control pour piloter des sessions locales depuis un navigateur. [11]
- 2026-10-15: Gray Swan AI lance la compétition de red-teaming Indirect Prompt Injection: Black (qui se déroule jusqu'au 12 novembre 2026). [17]
- 2026-12-11: Le journal des modifications atteint la version v2.40.0 (version minimale de l'application de bureau pour Remote Agents). [3][8]
- 2026-12-14: Le banc d'essai d'IA de Ruby on Rails affiche un score moyen de 69,6 % pour Gemini 4 Neon + Antigravity. [6]
- 2026-12-16: Google DeepMind date son rapport technique PDF consacré au Security Oversight Agent neuro-symbolique à état. [14]
- 2026-12-17: Antigravity v2.42.0 déploie des paramètres par sections, l'option Add to Chat du navigateur et 16 extensions partenaires. [3]
- 2026-12-18: Google publie l'annonce de Gemini Helium dans Google Antigravity. [10]
- 2026-12-21: Google DeepMind publie son billet de blog annonçant le Security Oversight Agent et son déploiement initial dans le mode Auto personnel d'Antigravity. [13]

## Sources

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (consulté 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (consulté 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0 / v2.43.0) - Google Antigravity Documentation. Google. publié 2026-12-17. https://antigravity.google/docs/changelog/ (consulté 2026-12-23; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (consulté 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (consulté 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (consulté 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. publié 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (consulté 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (consulté 2026-12-23; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (consulté 2026-12-23; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. publié 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (consulté 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. publié 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (consulté 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (consulté 2026-12-21; tier 3: official site)
13. Bringing real-time security oversight to AI agents. Google DeepMind. publié 2026-12-21. https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/ (consulté 2026-12-23; tier 3: official site)
14. A stateful neuro-symbolic security oversight agent for autonomous coding agents (PDF). Google DeepMind. publié 2026-12-16. https://deepmind.google/documents/63/SecurityOversightAgent.pdf (consulté 2026-12-23; tier 3: official site)
15. Choose an execution mode - Antigravity CLI. Google. https://antigravity.google/docs/cli/modes/ (consulté 2026-12-23; tier 3: official site)
16. Google Antigravity - Releases. Google. https://antigravity.google/releases/ (consulté 2026-12-23; tier 3: official site)
17. Indirect Prompt Injection: Black, Gray Swan Arena. Gray Swan AI. publié 2026-11-12. https://grayswan.ai/hazards/arena/ipi-black-2026 (consulté 2026-12-23; tier 2: academic or news)
18. Google DeepMind adds security checks between AI agents and their actions. Help Net Security. publié 2026-12-23. https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/ (consulté 2026-12-23; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Google Antigravity." Version d4b050ef, 2026-12-23. https://mimirwiki.com/fr/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/fr/wiki/google-antigravity](https://mimirwiki.com/fr/wiki/google-antigravity)
