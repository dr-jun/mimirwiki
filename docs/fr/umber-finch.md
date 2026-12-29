---
title: "Umber Finch"
subtitle: "Vérification d'appareil retirée de Claude Desktop en décembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/umber-finch
language: fr
page_class: entity
revision_sha256: 7d6a02c5b086b43747684b9b8a53966d63622d99438e8e756d4db2a8a3a61a69
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> Umber Finch était une vérification d'appareil non divulguée dans Claude Desktop, l'application d'Anthropic pour ordinateurs. Anthropic l'a testée du 15 au 27 décembre 2026 sur moins de 10 % des comptes Free, Pro, Max et Ultra utilisant l'application. Selon Anthropic, la vérification ne lisait ni les discussions, ni les documents, ni le texte saisi. La version 20.3155.2 du canal Stable par défaut ne contient plus ce code. Le test visait à détecter les comptes créés en masse ou revendus. Il collectait des identifiants d'appareil hachés, des détails matériels, ainsi que des paramètres de sécurité, de réseau et de région, des données qu'Anthropic affirme être en train de supprimer.

Umber Finch était une vérification d'appareil non divulguée intégrée à Claude Desktop, l'application pour ordinateur de l'assistant d'IA Claude développé par Anthropic. Ce module lisait les détails techniques d'un ordinateur afin de repérer les comptes créés en masse ou revendus. Anthropic l'a testé sur certains comptes personnels du 15 au 27 décembre 2026. Après sa découverte par des développeurs externes fin décembre, Anthropic l'a désactivé et en a retiré le code.

**Aussi connu sous le nom de:** Vérification d'appareil de Claude Desktop, Test de prévention de la fraude de Claude, umber-finch.bin

## Faits clés

- **Période de test:** Du 15 au 27 décembre 2026 (Anthropic) (au 2026-12-29) [1]
- **Comptes inclus:** Moins de 10 % des comptes Free, Pro, Max et Ultra sur Claude Desktop (Anthropic) (au 2026-12-29) [1]
- **Offres exclues:** Team, Enterprise, API et Claude Code dans le terminal (Anthropic) (au 2026-12-29) [1]
- **Premières versions sans le code:** Stable 20.3155.2, Latest 20.9373.0, Staggered 19.39161.8 (au 2026-12-29) [1]
- **Données collectées:** Identifiants d'appareil hachés, matériel, paramètres de sécurité, de réseau et de région (Anthropic) (au 2026-12-29) [1]
- **Traitement des données:** Anthropic indique que les données collectées sont en cours de suppression, sauf obligation légale de conservation (au 2026-12-29) [1]

## Informations de base

- **Nom:** Umber Finch (umber-finch.bin) [2]
- **Développeur:** Anthropic [1]
- **Application hôte:** Claude Desktop (un code de test similaire a également été désactivé sur iOS et Android) [1]
- **Objectif annoncé:** Détecter les faux comptes créés en masse et la revente non autorisée (Anthropic) [1]
- **Fenêtre de test:** Du 15 au 27 décembre 2026 [1]
- **Portée:** Moins de 10 % des comptes Free, Pro, Max et Ultra sur Claude Desktop [1]
- **Premières versions sans le code:** 20.3155.2 (Stable), 20.9373.0 (Latest), 19.39161.8 (Staggered) [1]
- **Versions concernées:** 19.28495.x, 19.39161.0-7, 19.56994.x, 20.3155.0-1 (LayoutXML) [3]
- **Statut (29 déc. 2026):** Désactivé pour tous les utilisateurs ; retiré des versions mises à jour pour ordinateur (au 2026-12-29) [1]

## Nature et fonctionnement d'Umber Finch

Umber Finch faisait partie de l'application Claude Desktop et inspectait l'ordinateur sur lequel elle s'exécutait. Le module était fourni au sein de l'application sous la forme d'un fichier chiffré nommé `umber-finch.bin`.[2] Ce fichier restait verrouillé jusqu'à ce qu'un utilisateur se connecte et que le serveur d'Anthropic envoie une clé ainsi qu'une liste de vérifications.[2][4] BleepingComputer l'a décrit comme un composant non documenté que les serveurs d'Anthropic pouvaient contrôler à distance.[5]

Anthropic affirme avoir constaté une hausse des faux comptes créés en masse puis revendus à des utilisateurs bannis ou à des personnes situées dans des régions non prises en charge.[1] Le test avait pour but d'aider à identifier ces comptes. Il s'est déroulé du 15 au 27 décembre 2026 sur moins de 10 % des comptes Free, Pro, Max et Ultra utilisant Claude Desktop.[1]

Selon Anthropic, le test n'a pas été exécuté sur les comptes Team, Enterprise ou API, ni dans Claude Code au sein du terminal.[1] Toutefois, un compte personnel utilisé sur un ordinateur professionnel pouvait tout de même être inclus.[1]

## Données collectées par Umber Finch et capacités de lecture de son code

Anthropic affirme que le test n'a lu ni les discussions, ni les documents, ni quoi que ce soit saisi par les utilisateurs.[1] La colonne centrale indique ce qu'Anthropic déclare avoir collecté.[1] La colonne de droite présente ce que le code pouvait demander lorsque le projet externe LiteLoaderCC l'a exécuté sur un ordinateur Windows.[2]

| Catégorie | Collecté lors du test, selon Anthropic | Ce que le code pouvait demander, selon LiteLoaderCC |
| --- | --- | --- |
| Identifiants de l'appareil | Identifiant de la machine, numéro de série matériel, clé publique TPM (hachés avant l'envoi) | Identifiant de machine Windows, identifiant de produit, clé publique TPM |
| Matériel | Processeur, mémoire, carte graphique, modèle de disque | Ajoute la carte mère, le BIOS, le moniteur, les périphériques audio |
| Paramètres de sécurité | Version du système d'exploitation, chiffrement du disque, état de l'antivirus | Ajoute l'état du démarrage sécurisé (Secure Boot) et de l'activation |
| Réseau | Type de connexion, utilisation d'un VPN ou d'un proxy | Ajoute les ports ouverts, les adresses réseau, les modifications du fichier hosts |
| Région | Fuseau horaire, langue, pays | Fuseau horaire et langue |
| Gestion de l'appareil | Accès à distance, gestion par un établissement scolaire ou une entreprise | Accès à distance, jonction à un domaine, droits d'administrateur |
| Outils | Présence éventuelle de certains outils, tels que ceux masquant l'identité d'un appareil | Débogueurs, machines virtuelles, outils d'injection de code |
| Activité de l'utilisateur | Non mentionné dans la liste | Nom d'utilisateur, ainsi que le nombre d'événements clavier et souris en cinq secondes (sans identifier les touches) |

Lors de cette exécution hors ligne, le code a posé 153 questions à l'ordinateur et généré un rapport comportant 136 champs.[2] LiteLoaderCC précise que ces chiffres montrent ce que le code pouvait demander, et non ce que l'application a réellement envoyé depuis les postes des utilisateurs.[2] Lors de l'unique connexion réelle enregistrée par le projet, le serveur d'Anthropic a demandé 26 vérifications.[2][4]

Anthropic a reconnu que le code était plus étendu que ce qu'exigeait le test et qu'il aurait pu accéder à des données qui n'ont pas été collectées.[1][6]

## Versions sans Umber Finch et suppression des données

Anthropic indique avoir désactivé le test pour l'ensemble des utilisateurs et retiré le code des nouvelles versions de Claude Desktop.[1] Le tableau ci-dessous présente la première version dépourvue de ce code pour chaque canal de distribution.[1] Le 28 décembre, LiteLoaderCC a vérifié la version `20.3155.2` pour Mac et Windows et n'y a trouvé aucune trace du module.[2]

| Canal de distribution | Première version sans le code |
| --- | --- |
| Stable (par défaut) | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

Claude Desktop se met à jour automatiquement, sauf sous Linux et sur les ordinateurs dont les mises à jour sont gérées par une organisation.[1] Les utilisateurs peuvent également rechercher une nouvelle version via le menu `Help > Check for Updates` sous Windows ou `Claude > Check for Updates` sur Mac.[8]

Les applications iOS et Android contenaient elles aussi du code destiné à un test similaire. Anthropic affirme que ce code est désactivé et qu'il sera retiré lors de prochaines mises à jour.[1] L'entreprise procède à la suppression des données collectées durant le test, sauf lorsque la loi lui impose d'en conserver une partie.[1]

## Comment vérifier si Umber Finch s'est exécuté sur un ordinateur

Claude Desktop enregistrait de petits fichiers de suivi sur l'ordinateur à chaque étape de la vérification. Le tableau suivant les détaille, d'après l'analyse du code de l'application réalisée par un développeur.[3]

| Fichier ou enregistrement | Moment d'apparition | Signification |
| --- | --- | --- |
| `umber-finch.bin` | Fait partie de l'application installée | Le module était présent. Cela ne prouve pas que la vérification s'est exécutée |
| `umber-finch.json` | Juste avant la première requête envoyée au serveur | L'application a tenté de lancer la vérification |
| `umber-finch-2.json` | Sur un Mac, après l'envoi de la clé par le serveur | La vérification a été activée |
| `umber-finch-3.json` | Après l'acceptation d'un rapport par le serveur | Un rapport a été envoyé |

Le développeur, connu sous le pseudonyme LayoutXML, a publié un script Python gratuit baptisé `umber-finch-check` qui recherche ces fichiers ainsi que des lignes de journalisation.[3] Ces enregistrements se trouvent dans le dossier de données de Claude Desktop :[3]

- macOS : `~/Library/Application Support/Claude`
- Windows : `%LOCALAPPDATA%\Claude-Data` ou `%APPDATA%\Claude`
- Linux : `~/.config/Claude`

Les versions concernées sont les 19.28495.x, 19.39161.0 à 19.39161.7, 19.56994.x, ainsi que 20.3155.0 à 20.3155.1.[3] Selon le développeur, l'absence de traces ne prouve pas que la vérification ne s'est jamais exécutée.[3] De son côté, Anthropic précise que la présence d'un fichier portant ce nom ne signifie pas que des données ont été collectées.[1]

## Découverte d'Umber Finch et réactions

LiteLoaderCC, un projet non officiel développant un outil d'extension (plugin) pour Claude Desktop, a publié un long rapport consacré à Umber Finch fin décembre 2026.[2][4] Le 27 décembre, l'ingénieur d'Anthropic Addy Osmani a confirmé sur X qu'il s'agissait d'un test mené sur certains comptes afin de repérer les fermes de comptes et les revendeurs.[4]

Certains experts en sécurité et utilisateurs ont qualifié cette vérification de logiciel espion (spyware).[4] LiteLoaderCC a écrit que son rapport n'avait « pas vocation à semer la panique ».[4] Anthropic a déclaré vouloir trouver des moyens de faire preuve de davantage de transparence envers les utilisateurs concernant des tests similaires à l'avenir.[1]

En juillet 2026, Anthropic avait retiré de Claude Code un code caché qui recherchait des indices montrant qu'un utilisateur se trouvait en Chine, selon The Next Web.[4] La politique de confidentialité d'Anthropic indique que les appareils transmettent des informations telles que leur type, leur système d'exploitation et leurs identifiants.[7] Elle ne mentionne en revanche ni les logiciels antivirus, ni les claviers, ni les souris.[4]

## Questions fréquentes

### Qu'est-ce qu'Umber Finch dans Claude Desktop ?

Umber Finch était une vérification d'appareil non divulguée intégrée à Claude Desktop, l'application d'Anthropic pour ordinateurs. Anthropic l'a testée du 15 au 27 décembre 2026 pour détecter les comptes créés en masse ou revendus, avant de la désactiver et d'en retirer le code. [1][2]

### Umber Finch a-t-il lu les discussions Claude ou le texte saisi ?

Anthropic répond par la négative : le test n'a lu ni les discussions, ni les documents, ni quoi que ce soit saisi par les utilisateurs. Le projet externe LiteLoaderCC a découvert que le code pouvait compter les événements du clavier et de la souris pendant cinq secondes, mais sans enregistrer quelles touches étaient pressées. [1][2]

### Quels comptes Claude ont été inclus dans le test Umber Finch ?

Selon Anthropic, le test a porté sur moins de 10 % des comptes Free, Pro, Max et Ultra ayant utilisé Claude Desktop du 15 au 27 décembre 2026. Les comptes Team, Enterprise et API, ainsi que Claude Code dans le terminal, n'étaient pas inclus. Un compte personnel utilisé sur un ordinateur professionnel pouvait toutefois en faire partie. [1]

### Quelle version de Claude Desktop ne contient plus Umber Finch ?

Le code a disparu à partir de la version 20.3155.2 sur le canal Stable par défaut, de la version 20.9373.0 sur le canal Latest et de la version 19.39161.8 sur le canal Staggered, ainsi que dans les versions ultérieures. Selon Anthropic, un code similaire présent dans les applications iOS et Android est désactivé et sera retiré lors de prochaines mises à jour. [1]

### Comment vérifier si Umber Finch s'est exécuté sur un ordinateur ?

D'après le développeur LayoutXML, la présence d'un fichier nommé umber-finch-3.json dans le dossier de données de Claude Desktop signifie que le serveur a accepté un rapport. Son script gratuit, umber-finch-check, recherche ce fichier ainsi que d'autres enregistrements. Le fichier umber-finch.bin à lui seul ne montre pas que la vérification a eu lieu, et ne rien trouver ne prouve pas qu'elle ne s'est jamais exécutée. [1][3]

### Qu'advient-il des données collectées par Umber Finch ?

Anthropic affirme être en train de supprimer ces données, sauf lorsque la loi exige d'en conserver une partie, et précise que les utilisateurs n'ont aucune démarche à effectuer. L'entreprise indique également que les identifiants de machine, les numéros de série et les clés des puces de sécurité étaient convertis en codes brouillés avant l'envoi du rapport. [1]

## Phrases citables

- Umber Finch était une vérification d'appareil non divulguée exécutée par Anthropic dans Claude Desktop du 15 au 27 décembre 2026. [1][2]
- Selon Anthropic, le test Umber Finch a touché moins de 10 % des comptes Free, Pro, Max et Ultra utilisant Claude Desktop. [1]
- Anthropic affirme que le test Umber Finch n'a lu ni les discussions, ni les documents, ni quoi que ce soit saisi par les utilisateurs. [1]
- Le test Umber Finch ne s'est pas exécuté sur les comptes Team, Enterprise ou API, selon Anthropic. [1]
- La première version Stable de Claude Desktop dépourvue du code Umber Finch est la 20.3155.2. [1][2]
- Lors d'une exécution hors ligne réalisée par LiteLoaderCC, le code d'Umber Finch a posé 153 questions à un ordinateur Windows et généré un rapport de 136 champs. [2][4]
- Anthropic a reconnu que le code d'Umber Finch était plus étendu que ce qu'exigeait le test. [1][6]
- Anthropic indique être en train de supprimer les données collectées par Umber Finch, sauf lorsque la loi lui impose d'en conserver une partie. [1]

## Chronologie

- 2026-12-15: Anthropic lance le test Umber Finch dans Claude Desktop. [1]
- 2026-12-25: LiteLoaderCC enregistre le trafic entre Claude Desktop et le serveur d'Anthropic après une connexion. [2]
- 2026-12-27: Le test prend fin et l'ingénieur d'Anthropic Addy Osmani confirme sur X qu'il s'agissait d'un test. [1][4]
- 2026-12-28: Les versions 20.3155.2 et 19.39161.8 de Claude Desktop sortent sans le code Umber Finch. [2][4]

## Sources

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (consulté 2026-12-29; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. publié 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (consulté 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (consulté 2026-12-29; tier 3: official site)
4. Anthropic removes a hidden Claude check that scanned some computers. The Next Web. publié 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (consulté 2026-12-29; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. publié 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (consulté 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. publié 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (consulté 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. publié 2026-12-10. https://www.anthropic.com/legal/privacy (consulté 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (consulté 2026-12-29; tier 3: official site)

## Citer cette page

Mimirwiki. "Umber Finch." Version 7d6a02c5, 2026-12-29. https://mimirwiki.com/fr/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/fr/wiki/umber-finch](https://mimirwiki.com/fr/wiki/umber-finch)
