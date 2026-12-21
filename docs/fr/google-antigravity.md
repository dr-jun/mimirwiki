---
title: "Google Antigravity"
subtitle: "Plateforme de développement logiciel agentique de Google, avec application de bureau, interface web, CLI et Remote Agents hébergés dans le cloud"
canonical_url: https://mimirwiki.com/fr/wiki/google-antigravity
language: fr
page_class: entity
revision_sha256: c62f8cfd435bf56845f5ec113f723f08d9f82d37500bdc23bccbe303b2454a34
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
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

> Présentée pour la première fois le 20 novembre 2025, Google Antigravity réunit une application de bureau orientée agents, un éditeur, une CLI et un navigateur intégré. En décembre 2026, Google a publié la version v2.42.0 (17 décembre), publié le billet sur l'intégration de Gemini Helium (18 décembre) et confirmé la disponibilité de Remote Agents pour tous les forfaits personnels (Free, Google AI Plus, Pro et Ultra), ainsi que pour les organisations Gemini Team et Google Workspace à paiement à l'usage (PAYG) éligibles.

Google Antigravity est une plateforme de développement logiciel agentique de Google qui permet aux développeurs de déléguer des tâches de programmation à des agents d'IA autonomes, via une application de bureau, une interface web, une CLI (agy) et un navigateur intégré. En décembre 2026, la plateforme fonctionne en version v2.42.0, intègre Gemini Helium et ouvre les Remote Agents hébergés dans le cloud à tous les forfaits Google personnels.

**Aussi connu sous le nom de:** Antigravity App, Antigravity Remote Agents, 구글 앤티그래비티

## Faits clés

- **Éditeur:** Google [7]
- **Annonce initiale:** 20 novembre 2025 [7]
- **Dernier journal des modifications:** v2.42.0 (17 décembre 2026) (au 2026-12-21) [3]
- **Accès à Remote Agents:** Tous les forfaits personnels (Free, Plus, Pro, Ultra) [8]
- **Intégration récente de modèle:** Gemini Helium (billet du 18 décembre 2026) [10]

## Informations de base

- **Nom de la plateforme:** Google Antigravity [1]
- **Éditeur:** Google [7]
- **Lancement initial:** 20 novembre 2025 [7]
- **Version du journal des modifications:** v2.42.0 (17 décembre 2026) [3]
- **Remote Agents (comptes personnels):** Free, Google AI Plus, Pro, Ultra [8]
- **Version minimale du client local:** Application 2.40.0+ / CLI 1.5.28+ (web : aucune) [8]
- **Automatisations planifiées:** Pro, Ultra, Gemini Team, Workspace PAYG [8]
- **Outil associé:** Google Antigravity CLI (agy) [2]

## Portée de Google Antigravity et différence entre Remote Agents et Remote Control

Lancé le 20 novembre 2025, **Google Antigravity** est la plateforme de développement logiciel agentique de Google. Elle couvre une application de bureau, une interface web, des flux de travail dans l'éditeur, un navigateur intégré et la [Google Antigravity CLI](https://mimirwiki.com/fr/wiki/google-antigravity-cli) (`agy`) qui l'accompagne.[1][2][5][7]

Google distingue deux flux de travail à distance : **Remote Control** (annoncé dans un billet de blog le 21 août 2026) pilote des sessions locales sur ordinateur ou en CLI depuis n'importe quel navigateur, tandis que **Remote Agents** exécute les sessions d'agent et les outils dans des environnements cloud isolés gérés par Google. Ainsi, les tâches continuent de s'exécuter même lorsque l'ordinateur portable se met en veille ou que le navigateur se ferme.[8][11]

## Disponibilité de Remote Agents et niveaux de forfaits (décembre 2026)

La documentation officielle d'Antigravity indique la disponibilité de **Remote Agents** pour les comptes individuels et professionnels comme suit :[8][9]

| Forfait / Type de compte | Remote Agents | Automatisations planifiées dans le cloud | Limites notables / modèles |
| --- | --- | --- | --- |
| Personnel Free et Google AI Plus | Disponible | Non inclus | Quota renouvelé chaque semaine ; [Gemini Helium](https://mimirwiki.com/fr/wiki/gemini-helium) et Hydrogen [8][9] |
| Google AI Pro et Ultra personnels | Disponible | Inclus | Quota sur 5 heures et hebdomadaire plus élevé ; Gemini de pointe et modèles partenaires [8][9] |
| Gemini Team ou Workspace PAYG éligibles | Activation par l'administrateur (`Hosted remote agents`) | Inclus | Désactivé par défaut dans la console d'administration Gemini ; exclut les essais autonomes et Enterprise [8][12] |

La connexion depuis les clients locaux nécessite **Antigravity App 2.40.0+** ou **Antigravity CLI 1.5.28+** (aucune version minimale sur le web).[8]

## Version 2.42.0 (17 décembre) et intégration de Gemini Helium

Le 17 décembre 2026, le journal des modifications d'Antigravity a publié la **version v2.42.0**. Elle réorganise les paramètres en Préférences, Agent et Système, ajoute **Ajouter au chat** depuis le sélecteur du navigateur intégré, le zoom par pincement sur pavé tactile pour les images, des cartes d'automatisation interactives dans le chat, ainsi que 16 nouveaux plugins partenaires de la Marketplace. Elle renforce aussi la sécurité du navigateur et les politiques d'entreprise (17 améliorations et 21 corrections).[3]

Le 18 décembre 2026, Google a publié le billet *Gemini Helium in Google Antigravity*, qui reflète la disponibilité de [Gemini Helium](https://mimirwiki.com/fr/wiki/gemini-helium) et d'Hydrogen sur la page des forfaits pour les utilisateurs Free et Google AI Plus.[9][10] Par ailleurs, le benchmark officiel d'IA de Ruby on Rails (`rubyonrails.org/ai`) affichait un score moyen de 69,6 % pour l'association Gemini 4 Neon + Antigravity, relevé le 14 décembre 2026.[6]

## Éléments non confirmés concernant Google Antigravity

Au 21 décembre 2026, un benchmark tiers de correction de bogues (`bughuntbench.com`), cité dans des résumés d'actualité en coréen, n'a pas pu être résolu par DNS lors de la vérification. Il est donc exclu des citations ici. Les quotas exacts des niveaux d'essai par rapport à Google AI Pro payant, le calendrier de publication de l'application mobile et les conditions formelles couvrant l'appel croisé d'agents tiers ne sont pas confirmés dans la documentation officielle.[9][6]

## Questions fréquentes

### Qui peut utiliser Remote Agents d'Antigravity ?

Tous les comptes Google personnels (Free, Google AI Plus, Pro et Ultra) peuvent utiliser Remote Agents. Les organisations Gemini Team et Google Workspace à paiement à l'usage éligibles peuvent l'activer depuis la console d'administration Gemini (désactivé par défaut). Les essais gratuits autonomes de Gemini Team et Gemini Enterprise sont exclus. [8]

### En quoi Remote Agents se distingue-t-il de Remote Control ?

Remote Control pilote une session locale sur ordinateur ou en CLI depuis un navigateur, alors que Remote Agents exécute la session dans un environnement cloud isolé géré par Google, qui continue de fonctionner même lorsque votre ordinateur est en veille. [8][11]

### Qu'est-ce qui a changé dans Antigravity v2.42.0 (17 décembre 2026) ?

La version v2.42.0 ajoute des paramètres organisés en sections (Préférences, Agent, Système), l'option Ajouter au chat du sélecteur du navigateur, le zoom par pincement sur pavé tactile pour les images, des cartes d'automatisation interactives, 16 plugins partenaires de la Marketplace, ainsi que des renforcements de sécurité pour le navigateur et l'entreprise (17 améliorations et 21 corrections). [3]

### Quels modèles sont inclus dans les forfaits Free et Google AI Plus ?

La documentation des forfaits de Google indique Gemini Helium et Gemini Hydrogen, avec un quota renouvelé chaque semaine sur les forfaits Free et Google AI Plus. Cela correspond au billet de blog sur Gemini Helium publié le 18 décembre. [9][10]

## Phrases citables

- Google a présenté Google Antigravity le 20 novembre 2025, avec une application de bureau, un éditeur, un terminal et un navigateur intégré. [1][5][7]
- Remote Agents d'Antigravity est disponible pour tous les forfaits personnels (Free, Plus, Pro, Ultra) ainsi que pour les comptes Team et Workspace PAYG éligibles, après activation par l'administrateur. [8]
- Les automatisations planifiées dans le cloud nécessitent un forfait Pro, Ultra, Gemini Team éligible ou Workspace PAYG ; les clients locaux de Remote Agents nécessitent Antigravity App 2.40.0+ ou CLI 1.5.28+. [8][12]
- Antigravity v2.42.0 (17 décembre 2026) a introduit des paramètres organisés en sections, l'option Ajouter au chat du navigateur, 16 plugins partenaires, 17 améliorations et 21 corrections. [3]
- Le 18 décembre 2026, Google a publié le billet Gemini Helium in Google Antigravity, et la documentation des forfaits répertorie Gemini Helium et Hydrogen pour les utilisateurs Free et Plus. [9][10]
- Les automatisations planifiées sur application mobile autonome et les conditions officielles relatives à l'appel croisé d'agents tiers ne sont pas confirmées au 21 décembre 2026. [9]

## Chronologie

- 2025-11-20: Google présente Google Antigravity sur le Google Developers Blog. [7]
- 2026-08-21: Google annonce Remote Control, qui permet de piloter des sessions locales depuis un navigateur. [11]
- 2026-12-11: Le journal des modifications atteint la version v2.40.0 (version minimale de l'application de bureau pour Remote Agents). [3][8]
- 2026-12-14: Le benchmark d'IA de Ruby on Rails affiche un score moyen de 69,6 % pour Gemini 4 Neon + Antigravity. [6]
- 2026-12-17: Antigravity v2.42.0 livre des paramètres organisés en sections, l'option Ajouter au chat du navigateur et 16 plugins partenaires. [3]
- 2026-12-18: Google publie Gemini Helium in Google Antigravity. [10]

## Sources

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (consulté 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (consulté 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0) - Google Antigravity Documentation. Google. publié 2026-12-17. https://antigravity.google/docs/changelog/ (consulté 2026-12-21; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (consulté 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (consulté 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (consulté 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. publié 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (consulté 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (consulté 2026-12-21; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (consulté 2026-12-21; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. publié 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (consulté 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. publié 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (consulté 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (consulté 2026-12-21; tier 3: official site)

## Citer cette page

Mimirwiki. "Google Antigravity." Version c62f8cfd, 2026-12-21. https://mimirwiki.com/fr/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/fr/wiki/google-antigravity](https://mimirwiki.com/fr/wiki/google-antigravity)
