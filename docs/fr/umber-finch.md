---
title: "Umber Finch"
subtitle: "Vérification d'appareil retirée de Claude Desktop en décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/umber-finch
language: fr
page_class: entity
revision_sha256: d86a2c632cbb70583b874f852c2ca9d759c55713b12aea1c90cd44c170f18489
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/fr/wiki/umber-finch.md
  txt: https://mimirwiki.com/fr/wiki/umber-finch.txt
  json: https://mimirwiki.com/fr/wiki/umber-finch.json
  jsonld: https://mimirwiki.com/fr/wiki/umber-finch.jsonld
translations:
  en: https://mimirwiki.com/wiki/umber-finch
  ko: https://mimirwiki.com/ko/wiki/umber-finch
  ja: https://mimirwiki.com/ja/wiki/umber-finch
  zh: https://mimirwiki.com/zh/wiki/umber-finch
  es: https://mimirwiki.com/es/wiki/umber-finch
  de: https://mimirwiki.com/de/wiki/umber-finch
  pt: https://mimirwiki.com/pt/wiki/umber-finch
  ru: https://mimirwiki.com/ru/wiki/umber-finch
  it: https://mimirwiki.com/it/wiki/umber-finch
  hi: https://mimirwiki.com/hi/wiki/umber-finch
  ar: https://mimirwiki.com/ar/wiki/umber-finch
---

> Canonical page: [https://mimirwiki.com/fr/wiki/umber-finch](https://mimirwiki.com/fr/wiki/umber-finch)

# Umber Finch

> Umber Finch était un contrôle d'appareil non divulgué dans Claude Desktop, l'application pour ordinateur d'Anthropic. Anthropic l'a testé du 15 au 27 décembre 2026 sur moins de 10 % des comptes Free, Pro, Max et Ultra utilisant l'application. Selon Anthropic, ce contrôle ne lisait ni les discussions, ni les documents, ni le texte saisi. La version 20.3155.2 du canal Stable par défaut ne contient plus ce code. Ce test visait à détecter les comptes créés en masse ou revendus. Il collectait des identifiants d'appareil hachés, des détails matériels et des paramètres de sécurité, de réseau et de région, données qu'Anthropic affirme être en train de supprimer. Anthropic indique aussi que ses applications iOS et Android contenaient le code d'un test similaire, désormais désactivé.

Umber Finch était un contrôle d'appareil non divulgué intégré à Claude Desktop, l'application pour ordinateur de l'assistant IA Claude d'Anthropic. Il lisait les informations techniques d'un ordinateur afin de repérer les comptes créés en masse ou revendus. Anthropic l'a testé sur certains comptes personnels du 15 au 27 décembre 2026. Des développeurs externes l'ont découvert fin décembre, après quoi Anthropic l'a désactivé et a supprimé le code.

**Aussi connu sous le nom de:** Contrôle d'appareil de Claude Desktop, Test de prévention de la fraude de Claude, umber-finch.bin

## Faits clés

- **Période de test:** Du 15 au 27 décembre 2026 (Anthropic) (au 2026-12-29) [1]
- **Comptes inclus:** Moins de 10 % des comptes Free, Pro, Max et Ultra sur Claude Desktop (Anthropic) (au 2026-12-29) [1]
- **Offres exclues:** Team, Enterprise, API et Claude Code dans le terminal (Anthropic) (au 2026-12-29) [1]
- **Premières versions sans le code:** Stable 20.3155.2, Latest 20.9373.0, Staggered 19.39161.8 (au 2026-12-29) [1]
- **Données collectées:** Identifiants d'appareil hachés, paramètres matériels, de sécurité, de réseau et de région (Anthropic) (au 2026-12-29) [1]
- **Traitement des données:** Anthropic indique que les données collectées sont en cours de suppression, sauf obligation légale de conservation (au 2026-12-29) [1]

## Informations de base

- **Nom:** Umber Finch (umber-finch.bin) [2]
- **Développeur:** Anthropic [1]
- **Application hôte:** Claude Desktop (un code de test similaire a aussi été désactivé sur iOS et Android) [1]
- **Objectif déclaré:** Détection de faux comptes créés en masse et de reventes non autorisées (Anthropic) [1]
- **Fenêtre de test:** Du 15 au 27 décembre 2026 [1]
- **Périmètre:** Moins de 10 % des comptes Free, Pro, Max et Ultra sur Claude Desktop [1]
- **Premières versions sans le code:** 20.3155.2 (Stable), 20.9373.0 (Latest), 19.39161.8 (Staggered) [1]
- **Versions concernées:** 19.28495.x, 19.39161.0-7, 19.56994.x, 20.3155.0-1 (LayoutXML) [3]
- **Statut (30 déc. 2026):** Désactivé pour tous les utilisateurs ; supprimé des versions de bureau mises à jour (au 2026-12-30) [1]

## Ce qu'était Umber Finch et comment il fonctionnait

Umber Finch était un composant de l'application Claude Desktop qui inspectait l'ordinateur sur lequel il s'exécutait. Il était fourni au sein de l'application sous la forme d'un fichier chiffré nommé `umber-finch.bin`.[2] Ce fichier restait verrouillé jusqu'à ce qu'un utilisateur se connecte et que le serveur d'Anthropic envoie une clé ainsi qu'une liste de vérifications.[2] BleepingComputer l'a décrit comme un composant non documenté que les serveurs d'Anthropic pouvaient contrôler à distance.[5]

Anthropic affirme avoir constaté une hausse des faux comptes créés en masse et revendus à des utilisateurs bannis ou à des personnes situées dans des régions non prises en charge.[1] Le test visait à aider à identifier ces comptes. Il s'est déroulé du 15 au 27 décembre 2026 sur moins de 10 % des comptes Free, Pro, Max et Ultra qui utilisaient Claude Desktop.[1]

Selon Anthropic, le test n'a pas été exécuté sur les comptes Team, Enterprise ou API, ni dans Claude Code dans le terminal.[1] Un compte personnel utilisé sur un ordinateur professionnel pouvait toutefois être inclus.[1]

## Ce qu'Umber Finch collectait et ce que son code pouvait lire

Anthropic affirme que le test ne lisait ni les discussions, ni les documents, ni quoi que ce soit saisi par les utilisateurs.[1] La colonne du milieu indique ce qu'Anthropic dit avoir collecté.[1] La colonne de droite montre ce que le code pouvait demander lorsque le projet externe LiteLoaderCC l'a exécuté sur un ordinateur Windows.[2]

| Catégorie | Collecté lors du test, selon Anthropic | Ce que le code pouvait demander, selon LiteLoaderCC |
| --- | --- | --- |
| Identifiants d'appareil | Identifiant machine, numéro de série matériel, clé publique TPM (hachés avant envoi) | Identifiant machine Windows, identifiant de produit, clé publique TPM |
| Matériel | Processeur, mémoire, carte graphique, modèle de disque | Ajoute la carte mère, le BIOS, l'écran, les périphériques audio |
| Paramètres de sécurité | Version du système d'exploitation, chiffrement du disque, état de l'antivirus | Ajoute l'état du Secure Boot et de l'activation |
| Réseau | Type de connexion, utilisation d'un VPN ou d'un proxy | Ajoute les ports ouverts, les adresses réseau, les modifications du fichier hosts |
| Région | Fuseau horaire, langue, pays | Fuseau horaire et langue |
| Gestion de l'appareil | Accès à distance, gestion par un établissement scolaire ou une entreprise | Accès à distance, appartenance à un domaine, droits d'administrateur |
| Outils | Présence éventuelle de certains outils, tels que ceux permettant de masquer l'identité d'un appareil | Débogueurs, machines virtuelles, outils d'injection de code |
| Activité de l'utilisateur | Non mentionné dans la liste | Nom d'utilisateur, et nombre d'événements clavier et souris en cinq secondes (sans identifier les touches) |

Lors de cette exécution hors ligne, le code a posé 153 questions à l'ordinateur et généré un rapport comportant 136 champs.[2] LiteLoaderCC précise que ces chiffres montrent ce que le code pouvait demander, et non ce que l'application a réellement envoyé depuis les postes des utilisateurs.[2] Lors de l'unique connexion réelle enregistrée par le projet, le serveur d'Anthropic a demandé 26 vérifications.[2]

Anthropic a reconnu que le code avait une portée plus large que ce qu'exigeait le test et qu'il aurait pu accéder à des données qu'elle n'a pas collectées.[1][6]

Le chercheur en sécurité Patrick Wardle a examiné séparément la version macOS et a constaté que la charge utile sur Mac collectait 37 éléments de données.[9] Ces champs comprenaient la version de macOS, le processeur, la mémoire, la langue du système, le fuseau horaire et la durée de fonctionnement du système (uptime).[9]

## Versions sans Umber Finch et suppression des données

Anthropic indique avoir désactivé le test pour tous les utilisateurs et supprimé le code des versions plus récentes de Claude Desktop.[1] Le tableau présente la première version dépourvue de ce code dans chaque canal de diffusion.[1] LiteLoaderCC a vérifié la version `20.3155.2` pour Mac et Windows le 28 décembre et n'a trouvé aucune trace du module.[2]

| Canal de diffusion | Première version sans le code |
| --- | --- |
| Stable (par défaut) | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

Claude Desktop se met à jour automatiquement, sauf sous Linux et sur les ordinateurs dont les mises à jour sont gérées par une organisation.[1] Les utilisateurs peuvent également rechercher une nouvelle version via `Help > Check for Updates` sous Windows ou `Claude > Check for Updates` sur Mac.[8]

Les applications iOS et Android contenaient également le code d'un test similaire. Anthropic affirme que ce code est désactivé et qu'il sera retiré lors de prochaines mises à jour.[1] L'entreprise procède à la suppression des données collectées durant le test, sauf lorsque la loi l'oblige à en conserver certaines.[1]

## Comment vérifier si Umber Finch s'est exécuté sur un ordinateur

Claude Desktop enregistrait de petits fichiers sur l'ordinateur à chaque étape du contrôle. Le tableau ci-dessous les explique, d'après l'analyse du code de l'application réalisée par un développeur.[3]

| Fichier ou trace | Moment d'apparition | Signification |
| --- | --- | --- |
| `umber-finch.bin` | Fait partie de l'application installée | Le module était présent. Cela ne montre pas que le contrôle s'est exécuté |
| `umber-finch.json` | Juste avant la première requête au serveur | L'application a tenté de démarrer le contrôle |
| `umber-finch-2.json` | Sur Mac, après l'envoi de la clé par le serveur | Le contrôle a été activé |
| `umber-finch-3.json` | Après l'acceptation d'un rapport par le serveur | Un rapport a été envoyé |

Ce développeur, connu sous le pseudonyme LayoutXML, a publié un script Python gratuit baptisé `umber-finch-check` qui recherche ces fichiers ainsi que certaines lignes de journaux.[3] Ces traces se trouvent dans le dossier de données de Claude Desktop :[3]

- macOS : `~/Library/Application Support/Claude`
- Windows : `%LOCALAPPDATA%\Claude-Data` ou `%APPDATA%\Claude`
- Linux : `~/.config/Claude`

Les versions concernées sont les 19.28495.x, 19.39161.0 à 19.39161.7, 19.56994.x, et 20.3155.0 à 20.3155.1.[3] L'absence de trace ne prouve pas que le contrôle ne s'est jamais exécuté, précise le développeur.[3] De son côté, Anthropic indique que la présence d'un fichier portant ce nom ne signifie pas que des données ont été collectées.[1]

## Découverte d'Umber Finch et réactions suscitées

L'existence d'Umber Finch a été rendue publique le 27 décembre 2026, après qu'un développeur chinois utilisant le pseudonyme WildVariable a publié une analyse sur X.[9][11] LiteLoaderCC, un projet non officiel qui développe un outil d'extensions pour Claude Desktop, a publié un long rapport sur Umber Finch fin décembre 2026.[2][4] Le 27 décembre, l'ingénieur d'Anthropic Addy Osmani a confirmé sur X qu'il s'agissait d'un test mené sur certains comptes afin de repérer les fermes de comptes et les revendeurs.[11] Osmani a par la suite présenté des excuses.[4][11] Il a écrit : « Les gens ont tout à fait le droit d'être mécontents au vu du code qu'ils ont trouvé et de notre manque de communication ».[11]

Les réactions des spécialistes en sécurité et des utilisateurs ont été partagées. Certains experts et utilisateurs ont qualifié ce contrôle de logiciel espion (spyware), et d'autres ont soulevé la crainte qu'il ait pu enfreindre la législation de l'Union européenne sur la vie privée.[4][9] Le directeur général de CrowdStrike, George Kurtz, a écrit sur X : « La confiance. Gagnée goutte à goutte. Perdue par seaux entiers ».[4][10] Citant Axios, The Next Web a rapporté que certains développeurs et responsables de la sécurité résiliaient leurs abonnements à Claude.[4]

Patrick Wardle a déclaré que, sur la base de ce qu'il avait pu vérifier sur macOS, il ne classerait pas Umber Finch comme un logiciel espion au sens traditionnel du terme.[9] Wardle a également estimé que l'explication d'Anthropic concernant les fermes de comptes semblait plausible.[9] LiteLoaderCC a écrit que son rapport n'avait « pas vocation à semer la panique ».[4] Anthropic a déclaré qu'elle chercherait des moyens de faire preuve de plus de transparence envers les utilisateurs concernant des tests similaires à l'avenir.[1]

En juillet 2026, Anthropic avait retiré de Claude Code un code caché qui recherchait des indices montrant qu'un utilisateur se trouvait en Chine, selon The Next Web.[4] La politique de confidentialité d'Anthropic stipule que les appareils envoient des informations telles que leur type, leur système d'exploitation et leurs identifiants.[7] Elle ne fait aucune mention des logiciels antivirus, des claviers ou des souris.[7]

## Questions fréquentes

### Qu'est-ce qu'Umber Finch dans Claude Desktop ?

Umber Finch était un contrôle d'appareil non divulgué intégré à Claude Desktop, l'application pour ordinateur d'Anthropic. Anthropic l'a testé du 15 au 27 décembre 2026 afin de détecter les comptes créés en masse ou revendus. L'entreprise a ensuite désactivé ce contrôle et supprimé le code. [1][2]

### Umber Finch lisait-il les discussions Claude ou le texte saisi ?

Anthropic répond par la négative : le test ne lisait ni les discussions, ni les documents, ni quoi que ce soit saisi par les utilisateurs. Le projet externe LiteLoaderCC a découvert que le code pouvait compter les événements du clavier et de la souris pendant cinq secondes, mais qu'il n'enregistrait pas quelles touches étaient enfoncées. [1][2]

### Quels comptes Claude étaient inclus dans le test Umber Finch ?

Anthropic indique que le test a porté sur moins de 10 % des comptes Free, Pro, Max et Ultra ayant utilisé Claude Desktop du 15 au 27 décembre 2026. Les comptes Team, Enterprise et API ainsi que Claude Code dans le terminal n'étaient pas inclus. Un compte personnel utilisé sur un ordinateur professionnel pouvait l'être. Le code était présent dans les applications de bureau pour macOS et Windows. [1][9]

### Quelle version de Claude Desktop ne contient plus Umber Finch ?

Le code a disparu à partir de la version 20.3155.2 dans le canal Stable par défaut, de la version 20.9373.0 dans le canal Latest et de la version 19.39161.8 dans le canal Staggered, ainsi que des versions ultérieures. Un code similaire présent dans les applications iOS et Android est désactivé et sera supprimé lors de prochaines mises à jour, selon Anthropic. [1]

### Comment vérifier si Umber Finch s'est exécuté sur un ordinateur ?

La présence d'un fichier nommé umber-finch-3.json dans le dossier de données de Claude Desktop signifie que le serveur a accepté un rapport, selon le développeur LayoutXML. Le script gratuit de ce développeur, umber-finch-check, recherche cette trace ainsi que d'autres fichiers. Le fichier umber-finch.bin ne montre pas à lui seul que le contrôle s'est exécuté, et ne rien trouver ne prouve pas qu'il ne s'est jamais exécuté. [1][3]

### Qu'advient-il des données collectées par Umber Finch ?

Anthropic affirme qu'elle supprime ces données, sauf lorsque la loi l'oblige à en conserver certaines, et que les utilisateurs n'ont aucune démarche à effectuer. L'entreprise précise également que les identifiants machine, les numéros de série et les clés des puces de sécurité ont été convertis en codes brouillés avant l'envoi du rapport. [1]

## Phrases citables

- Umber Finch était un contrôle d'appareil non divulgué qu'Anthropic a exécuté dans Claude Desktop du 15 au 27 décembre 2026. [1][2]
- Selon Anthropic, le test Umber Finch a touché moins de 10 % des comptes Free, Pro, Max et Ultra qui utilisaient Claude Desktop. [1]
- Anthropic affirme que le test Umber Finch ne lisait ni les discussions, ni les documents, ni quoi que ce soit saisi par les utilisateurs. [1]
- La première version Stable de Claude Desktop dépourvue du code Umber Finch est la 20.3155.2. [1][2]
- Lors d'une exécution hors ligne réalisée par LiteLoaderCC, le code d'Umber Finch a posé 153 questions à un ordinateur Windows et généré un rapport comportant 136 champs. [2][4]
- Le chercheur en sécurité Patrick Wardle a constaté que la version macOS d'Umber Finch collectait 37 éléments de données. [9]
- Anthropic a reconnu que le code d'Umber Finch avait une portée plus large que ce qu'exigeait le test. [1][6]
- Anthropic affirme qu'elle supprime les données collectées par Umber Finch, sauf lorsque la loi l'oblige à en conserver certaines. [1]

## Chronologie

- 2026-12-15: Anthropic lance le test Umber Finch dans Claude Desktop. [1]
- 2026-12-25: LiteLoaderCC enregistre le trafic entre Claude Desktop et le serveur d'Anthropic après une connexion. [2]
- 2026-12-27: Le test prend fin et l'ingénieur d'Anthropic Addy Osmani confirme sur X qu'il s'agissait d'un test. [1][11]
- 2026-12-28: Les versions 20.3155.2 et 19.39161.8 de Claude Desktop sortent sans le code d'Umber Finch. [2][4]
- 2026-12-29: Anthropic dresse la liste des données collectées par le test et indique que ses applications iOS et Android contenaient le code d'un test similaire. [1][9]

## Sources

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (consulté 2026-12-30; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. publié 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (consulté 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (consulté 2026-12-29; tier 3: official site)
4. Anthropic's Osmani apologises for hidden check on Claude users' devices. The Next Web. publié 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (consulté 2026-12-30; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. publié 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (consulté 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. publié 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (consulté 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. publié 2026-12-10. https://www.anthropic.com/legal/privacy (consulté 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (consulté 2026-12-29; tier 3: official site)
9. Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code. The Hacker News. publié 2026-12-29. https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html (consulté 2026-12-30; tier 2: academic or news)
10. Anthropic ends Claude Desktop fraud test after privacy backlash. CNBC. publié 2026-12-29. https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html (consulté 2026-12-30; tier 2: academic or news)
11. Anthropic Removes Device Fingerprinting Code From Claude Apps Following Public Backlash. Engadget. publié 2026-12-29. https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/ (consulté 2026-12-30; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Umber Finch." Version d86a2c63, 2026-12-30. https://mimirwiki.com/fr/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/fr/wiki/umber-finch](https://mimirwiki.com/fr/wiki/umber-finch)
