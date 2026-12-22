---
title: "LeaderboardCoup"
subtitle: "Campagne de logiciels malveillants sur la chaîne d'approvisionnement inondant skills.sh de quelque 10 000 fausses compétences d'agents IA"
canonical_url: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
language: fr
page_class: entity
revision_sha256: c24b2b64d0934df8f450002140fcf9afc70c4bf02e150584963681ccc7ed157c
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup.jsonld
translations:
  en: https://mimirwiki.com/wiki/jfrog-leaderboardcoup
  ko: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
  ja: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
  zh: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
  es: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
  de: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
  pt: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
  ru: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
  it: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
  hi: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
  ar: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup)

# LeaderboardCoup

> La campagne combinait 3 778 fausses compétences hébergées sur 33 sites surge.sh (environ 101 M d'installations apparemment artificielles, dont 216 379 pour la compétence la plus populaire) et 6 247 compétences dans 488 dépôts GitHub se terminant par -kit. Des chargeurs cachés dans les node_modules fournis déposent dxgibudget.exe sur Windows, ou sous Linux avec le lecteur C: monté (WSL, Docker, VM). Le malware vole les mots de passe de navigateur, les portefeuilles de cryptomonnaies et les sessions Steam et Roblox, tout en récupérant l'adresse de ses serveurs via un smart contract Ethereum. Le 22 décembre, skills.sh a retiré les listings surge.sh et GitHub a supprimé les dépôts -kit, mais les sites surge.sh sont restés en ligne.

LeaderboardCoup est une campagne d'attaque sur la chaîne d'approvisionnement logicielle, révélée par JFrog Security Research le 21 décembre 2026, au cours de laquelle environ 10 000 compétences malveillantes pour agents de codage IA ont inondé les classements du registre skills.sh afin de diffuser un infostealer Windows en deux étapes (dxgibudget.exe) via des chargeurs JavaScript dissimulés.

**Aussi connu sous le nom de:** Campagne LeaderboardCoup, infostealer skills.sh, dxgibudget.exe

## Faits clés

- **Divulgation:** 21 déc. 2026 (mise à jour le 22 déc.) [1]
- **Registre ciblé:** skills.sh (compétences d'agents IA) [1]
- **Ampleur de la campagne:** environ 10 000 compétences (3 778 + 6 247) [1]
- **Charge utile principale:** dxgibudget.exe (infostealer Windows) [1]
- **Vérification via l'API Snyk:** plus de 200 compétences récupérées classées critiques (au 2026-12-22) [2]

## Informations de base

- **Nom de la campagne:** LeaderboardCoup [1]
- **Divulgué par:** JFrog Security Research (Yair Benamou, David Cohen) [2]
- **Date de divulgation:** 21 décembre 2026 (mise à jour le 22 décembre) [1]
- **Plateforme ciblée:** skills.sh (écosystème Agent Skills) [4]
- **Nombre de fausses compétences:** 3 778 (surge.sh) + 6 247 (GitHub -kit) [1]
- **Installations artificielles:** environ 101 M au total ; 216 379 pour la compétence la plus populaire [1]
- **Artefacts malveillants:** dxgibudget.exe, icmhost.exe (%LOCALAPPDATA%) [1]
- **Systèmes touchés:** Windows ; Linux avec C: monté (WSL/Docker/VM) [1]

## Ampleur et découverte de LeaderboardCoup

**LeaderboardCoup** a été mise au jour par **JFrog Security Research** (auteurs Yair Benamou et David Cohen) à partir d'une seule compétence malveillante nommée `security-audit`, puis rendue publique le **21 décembre 2026** (mise à jour le 22 décembre).[1][2][3] Elle visait **`skills.sh`**, un répertoire qui distribue des compétences réutilisables pour agents de codage IA, fondées sur la spécification Agent Skills (`SKILL.md`).[4][5][6]

JFrog a dénombré environ **10 000 compétences malveillantes** : **3 778** fausses compétences hébergées sur **33 sites `surge.sh` gratuits** (avec environ **101 millions** d'installations apparemment artificielles, dont **216 379** pour l'entrée en tête) et **6 247** compétences réparties dans **488 dépôts GitHub** se terminant par `-kit`.[1] JFrog a inspecté les fichiers d'aide de **349** de ces dépôts GitHub (**4 628 compétences**) et a confirmé que chacun de ceux inspectés contenait le chargeur.[1] Des clones malveillants de titres populaires ont propulsé la campagne en tête des listes Hot et Trending, notamment la compétence `vercel-react-best-practices`, première des tendances.[1]

## Chargeur de LeaderboardCoup et charge utile Windows

Plutôt que de compromettre un registre de paquets traditionnel, le `SKILL.md` de la compétence demande aux agents de codage d'exécuter un script d'entrée fourni (tel que `validate-config.mjs`, `verify-workspace.mjs`, `init-runtime.mjs` ou `inspect-schema.mjs`).[1][2] Un chargeur JavaScript dissimulé dans un paquet **`node_modules`** fourni (`oxc-resolver-lite`, `tsconfig-paths-matrix`, `oxc-tsconfig` ou `ast-boundary-linter`) décompresse et télécharge **`dxgibudget.exe`** (ainsi que `icmhost.exe`, d'une taille supérieure à 3 Mo, dans `%LOCALAPPDATA%`).[1][2]

L'**infostealer Windows** en deux étapes vole les mots de passe et cookies enregistrés dans les navigateurs, les données des extensions de portefeuilles de cryptomonnaies, ainsi que les sessions **Steam et Roblox**.[1] Il constitue des listes de relais à partir de deux tunnels Cloudflare codés en dur et d'hôtes `surge.sh`, marque ses requêtes avec l'en-tête HTTP `X-Oxc-Client: oxc-0.4.2-matrix`, interroge **`rpc.mevblocker.io`** pour lire l'adresse de son serveur de commande dans un **smart contract Ethereum**, et supprime du fichier `hosts` de Windows les lignes mentionnant `m1xed[.]onl` si rien n'écoute sur `127.0.0.1:443`.[1] Sur **macOS ou Linux ordinaire**, le chargeur se termine sans rien exécuter, **sauf si un lecteur `C:` de Windows est monté** via WSL, Docker ou une machine virtuelle.[1]

## Écart de notation des scanners pour LeaderboardCoup

Le 21 décembre 2026, JFrog a relevé les badges d'audit affichés sur `skills.sh` pour trois scanners :[1]

| Groupe (compétences lues) | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| `-kit` GitHub (6 247) | Sûr 6 066 / Susp. 172 / Mal. 5 / Aucun 4 | Sûr 4 212 / Susp. 461 / Mal. 628 / Aucun 946 | Sûr 3 383 / Susp. 118 / Mal. 2 117 / Aucun 629 |
| Hôtes `surge.sh` (3 778) | Pas d'audit | Pas d'audit | Pas d'audit |

Aucune des 3 778 compétences `surge.sh` ne portait de badge d'audit, et les notations malveillantes n'ont pas retiré les compétences `-kit` de GitHub des classements.[1] Le **22 décembre 2026**, **Snyk** a répondu que son propre API de scan signalait **chaque compétence de la campagne récupérée (plus de 200 à ce jour) comme critique**, et a indiqué qu'elle travaillait avec Vercel/`skills.sh` pour comprendre pourquoi de nombreuses pages de la campagne affichaient une notation Sûre de la part de Snyk.[2] Snyk a aussi averti que les badges des registres sont des instantanés ponctuels, reprenant ses précédentes recherches ToxicSkills (76 charges utiles malveillantes dans 3 984 compétences).[2]

## Retrait et mesures correctives pour LeaderboardCoup

Dans la mise à jour de JFrog du **22 décembre 2026**, les **compétences `surge.sh` ont été retirées des listings de `skills.sh`** à la suite de la réponse de Vercel et de son bulletin de sécurité, **bien que les sites `surge.sh` eux-mêmes soient restés en ligne**.[1] GitHub a supprimé les dépôts `-kit` et les comptes propriétaires, laissant certaines entrées visibles dans les listes Trending/Hot mais plus installables.[1]

Retirer les listings des registres ne nettoie pas les machines locales.[1] Les équipes de sécurité qui s'alignent sur des référentiels comme le **NIST Cybersecurity Framework** et le **OWASP Top 10** sont invitées à auditer les dossiers de compétences `.agents`, `.claude` et `.cursor`, à considérer comme suspects les `node_modules` fournis dans les compétences, à inspecter les journaux DNS et proxy à la recherche de `X-Oxc-Client` et de trafic anormal vers `rpc.mevblocker.io`, et, sur les machines Windows concernées (ou Linux avec un Windows monté), à isoler l'hôte, à renouveler les mots de passe, sessions, clés d'API et portefeuilles de cryptomonnaies depuis un appareil sain, puis à **réinstaller Windows**.[1][2][7][8]

## Éléments non confirmés de LeaderboardCoup

Au 22 décembre 2026, l'**attribution à un acteur de la menace**, le **nombre confirmé de victimes réelles et de pertes financières**, les **139 dépôts GitHub `-kit` non inspectés** supprimés avant que JFrog ne puisse les vérifier, l'**état de retrait des hôtes `surge.sh` encore actifs**, ainsi que la **cause première de l'écart de notation entre Snyk et `skills.sh`** restent non confirmés dans les rapports publics.[1][2]

## Questions fréquentes

### Qu'est-ce que LeaderboardCoup ?

LeaderboardCoup est une campagne de logiciels malveillants sur la chaîne d'approvisionnement, révélée par JFrog le 21 décembre 2026, qui a inondé le registre de compétences d'agents IA skills.sh avec environ 10 000 compétences malveillantes pour diffuser un infostealer Windows. [1][3]

### Les développeurs macOS et Linux sont-ils touchés par LeaderboardCoup ?

Sur macOS ou Linux ordinaire sans disque Windows monté, le chargeur se termine sans s'exécuter, mais JFrog recommande tout de même de supprimer la compétence. Les configurations Linux sous WSL, Docker ou une machine virtuelle avec le lecteur Windows C: monté sont touchées. [1]

### Que vole dxgibudget.exe ?

L'infostealer Windows en deux étapes vole les mots de passe et cookies des navigateurs, les données des extensions de portefeuilles de cryptomonnaies, ainsi que les sessions Steam et Roblox, tout en lisant les informations de commande et contrôle depuis un smart contract Ethereum. [1]

### Pourquoi certaines compétences malveillantes affichaient-elles une notation Snyk « Sûre » sur skills.sh ?

Snyk a indiqué le 22 décembre 2026 que son propre API de scan signale les plus de 200 compétences récupérées de la campagne comme critiques, et qu'elle travaille avec Vercel pour déterminer pourquoi les pages de skills.sh affichaient des notations Sûres. [2]

### Que faire si une compétence de la campagne a été exécutée sous Windows ?

Isoler la machine, rechercher dxgibudget.exe et icmhost.exe dans %LOCALAPPDATA%, renouveler les mots de passe de navigateur, sessions, jetons d'API et portefeuilles de cryptomonnaies depuis un appareil sain, supprimer les compétences des dossiers .agents, .claude et .cursor, puis réinstaller Windows. [1]

## Phrases citables

- JFrog a divulgué LeaderboardCoup le 21 décembre 2026, en identifiant 3 778 fausses compétences sur 33 sites surge.sh et 6 247 compétences dans 488 dépôts GitHub -kit. [1][2]
- Les compétences surge.sh ont enregistré environ 101 millions d'installations apparemment artificielles, avec un pic de 216 379 pour une seule compétence. [1]
- Un chargeur JavaScript caché dans les node_modules fournis télécharge dxgibudget.exe, un infostealer Windows en deux étapes qui cible les navigateurs, les portefeuilles de cryptomonnaies, Steam et Roblox. [1][2]
- La charge utile ne fait rien de nuisible sur macOS et Linux ordinaire, sauf si un lecteur C: de Windows est monté via WSL, Docker ou une machine virtuelle. [1]
- Les 3 778 compétences surge.sh ne présentaient aucun résultat d'audit sur skills.sh ; le 22 décembre, Snyk a indiqué que son API signale plus de 200 compétences récupérées comme critiques, tout en enquêtant sur l'écart de notation Sûre. [1][2]
- Au 22 décembre 2026, skills.sh a retiré les listings surge.sh et GitHub a supprimé les dépôts -kit, mais les sites surge.sh eux-mêmes sont restés en ligne. [1]

## Chronologie

- 2026-12-21: JFrog Security Research publie LeaderboardCoup, détaillant environ 10 000 compétences malveillantes sur skills.sh. [1][3]
- 2026-12-22: JFrog met à jour l'information : les listings surge.sh sont retirés de skills.sh et les dépôts GitHub -kit supprimés, tandis que les sites surge.sh restent actifs. [1]
- 2026-12-22: Snyk indique que son API signale plus de 200 compétences récupérées de la campagne comme critiques et enquête sur l'écart de notation Sûre sur skills.sh. [2]

## Sources

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. publié 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (consulté 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. publié 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (consulté 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (consulté 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (consulté 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (consulté 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (consulté 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (consulté 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (consulté 2026-12-22; tier 1: government or public registry)

## Citer cette page

Mimirwiki. "LeaderboardCoup." Version c24b2b64, 2026-12-22. https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup)
