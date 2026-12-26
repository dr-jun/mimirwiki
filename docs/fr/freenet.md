---
title: "Freenet (Freenet 1.0)"
subtitle: "Plateforme web pair-à-pair décentralisée écrite en Rust, publiée en version v1.0.0 le 25 décembre 2026 et distincte du projet historique Hyphanet en Java"
canonical_url: https://mimirwiki.com/fr/wiki/freenet
language: fr
page_class: entity
revision_sha256: 16808e19533dea775773ae2e0c2712ff91a5d1e9685dc22e080eb1407b9ca07a
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/freenet.md
  txt: https://mimirwiki.com/fr/wiki/freenet.txt
  json: https://mimirwiki.com/fr/wiki/freenet.json
  jsonld: https://mimirwiki.com/fr/wiki/freenet.jsonld
translations:
  en: https://mimirwiki.com/wiki/freenet
  ko: https://mimirwiki.com/ko/wiki/freenet
  ja: https://mimirwiki.com/ja/wiki/freenet
  zh: https://mimirwiki.com/zh/wiki/freenet
  es: https://mimirwiki.com/es/wiki/freenet
  de: https://mimirwiki.com/de/wiki/freenet
  pt: https://mimirwiki.com/pt/wiki/freenet
  ru: https://mimirwiki.com/ru/wiki/freenet
  it: https://mimirwiki.com/it/wiki/freenet
  hi: https://mimirwiki.com/hi/wiki/freenet
  ar: https://mimirwiki.com/ar/wiki/freenet
---

> Canonical page: [https://mimirwiki.com/fr/wiki/freenet](https://mimirwiki.com/fr/wiki/freenet)

# Freenet (Freenet 1.0)

> Publié le 25 décembre 2026 (freenet-core v1.0.0), Freenet 1.0 permet aux nœuds opérés par les utilisateurs de mutualiser bande passante, stockage et calcul pour héberger des applications accessibles par navigateur sans serveurs centralisés. Les applications de l'écosystème au lancement incluent River (messagerie de groupe), Atlas (annuaire de découverte comptant plus de 180 applications et publications), Delta, freenet-git, Fora, Freebird et FreeHole. Contrairement à Hyphanet (le Freenet original), cette nouvelle architecture en Rust ne garantit pas un anonymat fort au niveau réseau. Les passerelles web river.freenet.org et atlas.freenet.org préviennent que les clés hébergées sont chiffrées sur le serveur, une confidentialité totale exigeant un nœud local. Audits de sécurité et benchmarks à grande échelle restent non confirmés.

Freenet (v1.0.0, dépôt principal freenet/freenet-core) est une plateforme pair-à-pair décentralisée écrite en Rust sous licence AGPL, lancée le 25 décembre 2026 par Ian Clarke comme alternative sans serveur au World Wide Web pour les applications en temps réel. Elle succède à l'ancien nom de code Locutus et est distincte du système anonyme de stockage de données original en Java de 1999, qui se poursuit indépendamment sous le nom de Hyphanet.

**Aussi connu sous le nom de:** Freenet 1.0, freenet-core, Locutus

## Faits clés

- **Dernière version:** v1.0.0 (25 décembre 2026, fin de la phase alpha) [6]
- **Langage et licence:** Rust / AGPLv3 (les applications sur Freenet ne sont pas tenues d'être sous AGPL) [1]
- **Popularité sur GitHub:** 3 229 étoiles, 205 forks, 44 abonnés (au 26 décembre 2026) (au 2026-12-26) [5]
- **Applications phares:** River, Atlas (>180 répertoriées), Delta, freenet-git [3]
- **Scission du projet historique:** Le Freenet original en Java de 1999 a été renommé Hyphanet en 2023 [10]
- **Plateformes:** Windows, macOS, Linux, Docker, Nix (pas encore d'application mobile) [6]

## Informations de base

- **Fondateur:** Ian Clarke (Freenet Project Inc., organisation à but non lucratif 501(c)(3)) [3]
- **Dépôt principal:** github.com/freenet/freenet-core [5]
- **Ancien nom de code:** Locutus (jusqu'en 2023) [1]
- **Licence principale:** GNU Affero General Public License (AGPLv3) [1]
- **Sortie de la v1.0.0:** 25 décembre 2026 (15 h 58 UTC) [6]
- **Homologue historique:** Hyphanet (Freenet original en Java) [10]
- **Clients pris en charge:** Navigateur web ou applications natives via l'API Freenet [3]
- **Prise en charge mobile:** Aucune pour l'instant (en version v1.0.0) [6]

## Lancement de Freenet 1.0 et architecture pair-à-pair sans serveur

Le **25 décembre 2026**, le fondateur Ian Clarke a annoncé la sortie de **Freenet 1.0** (`freenet/freenet-core` `v1.0.0`, mettant fin à la phase alpha après une année de tests en conditions réelles sur le réseau).[3][6] Reconstruit en **Rust** sous licence **AGPLv3** (`freenet-core` comptait **3 229 étoiles**, **205 forks** et **44 abonnés** le 26 décembre 2026, aux côtés de `freenet/web` avec 369 étoiles), Freenet agit comme une couche décentralisée de calcul et d'application plutôt que comme un simple système de stockage de fichiers statiques.[1][2][5][7]

Chaque utilisateur exécutant un nœud fournit une petite part de bande passante, d'espace de stockage et de puissance de calcul afin que les applications restent distribuées entre les pairs, sans serveur central ni opérateur propriétaire.[3] Les utilisateurs accèdent aux applications via des navigateurs web standards ou des clients natifs appelant l'API de Freenet, et la version `1.0` s'engage à maintenir la **rétrocompatibilité** pour les interfaces de contrats et de délégués déjà déployées.[3] La publication `v1.0.0` fournit des installateurs de bureau pour **Windows (`freenet.exe`), macOS (`Freenet.dmg`) et Linux** ainsi que des guides pour Docker et Nix, tout en précisant qu'il n'existe **pas encore d'application mobile**.[6]

## Applications (River, Atlas, Delta, freenet-git) et périmètre de confiance des passerelles

Le site officiel de Freenet et l'annonce de lancement mettent en avant des applications pair-à-pair actives fonctionnant déjà sur le réseau :[3][4]

- **River** : messagerie de groupe décentralisée conçue pour offrir une expérience proche de Signal ou WhatsApp, sans opérateur central.[3][4]
- **Atlas** : annuaire de découverte intégré au réseau répertoriant **plus de 180** applications, blogs et publications.[3]
- **Delta et freenet-git** : mis en avant aux côtés d'applications communautaires incluant des forums et imageboards (`Fora`), des jeux (`FreeChess`, `VoxRedux`), un canevas collaboratif (`FreePlace`), le transfert de fichiers chiffrés (`FreeHole`), le microblogging (`Freebird`) et la recherche (`clover-search`).[3][4]

Des passerelles web hébergées permettent aux visiteurs d'essayer les applications avant d'installer un nœud, mais **`atlas.freenet.org`** et **`river.freenet.org`** affichent toutes deux des avertissements explicites indiquant que les données et les clés d'accès aux comptes sont **« stockées de manière chiffrée sur ce serveur. Installez Freenet pour une confidentialité totale. »** (*"Stored encrypted on this server. Install Freenet for full privacy."*, Atlas précisant que quiconque contrôle la passerelle peut lire la clé d'accès stockée sur le serveur).[6][8][9]

## Distinction avec le Freenet historique (Hyphanet)

La presse technologique indépendante (OpenNET) et le site web de l'équipe historique soulignent que **Freenet 1.0** et **Hyphanet** sont des systèmes distincts et séparés partageant une lignée historique commune.[1][10]

| Dimension | Hyphanet (Freenet original, 1999) | Freenet 1.0 (ancien nom de code Locutus) |
| --- | --- | --- |
| Langage | Java [1] | Rust (`freenet-core`, AGPLv3) [1][2] |
| Objectif principal | Stockage de données anonyme résistant à la censure et sites statiques (Opennet / ami-à-ami) [1][10] | Applications web décentralisées en temps réel et calcul distribué [1][3] |
| Changement de nom | Renommé Hyphanet en 2023 [10] | A repris le nom Freenet en remplacement de Locutus en 2023 [1][10] |
| Modèle d'anonymat | Fortes protections de la vie privée et de l'anonymat [10] | Ne garantit **pas** un anonymat fort au niveau du réseau [1] |

## Statut expérimental, audits de sécurité et benchmarks non confirmés

Le billet de blog du 25 décembre comme les notes de publication de la version `v1.0.0` avertissent explicitement que la `1.0` marque la fin de la phase alpha plutôt qu'un logiciel achevé : Freenet **« comporte encore des bogues »** (*"still has bugs"*), demeure **« expérimental »** (*"experimental"*) à bien des égards et nécessite une utilisation réelle plus large pour révéler les problèmes de routage et de synchronisation.[3][6] Au 26 décembre 2026, la réalisation d'un **audit de sécurité indépendant par un tiers** ainsi que des **benchmarks de performance réseau ou de latence à grande échelle** restent non confirmés.[3][6]

## Questions fréquentes

### En quoi Freenet 1.0 diffère-t-il de l'ancien Freenet (désormais Hyphanet) ?

Il s'agit de bases de code et d'architectures distinctes. Le système anonyme de stockage de données original en Java de 1999 a été renommé Hyphanet en 2023, tandis que Freenet 1.0 (anciennement connu sous le nom de code Locutus) est une réécriture en Rust conçue pour des applications web décentralisées en temps réel qui ne garantit pas un anonymat fort au niveau du réseau. [1][10]

### Comment des applications comme River fonctionnent-elles sans serveurs centraux ?

Chaque utilisateur exécutant un nœud Freenet fournit de la bande passante, de l'espace de stockage et de la puissance de calcul, de sorte que les applications fonctionnent sur l'ensemble des pairs participants plutôt que sur les serveurs infonuagiques d'une entreprise. La version 1.0 s'engage à assurer la rétrocompatibilité pour les interfaces de contrats et de délégués déployées. [3]

### Quelle est la différence de confidentialité entre les passerelles web et l'installation d'un nœud Freenet local ?

Les passerelles hébergées comme river.freenet.org et atlas.freenet.org stockent votre clé d'accès de manière chiffrée sur le serveur de la passerelle, ce qui place ce périmètre sous le contrôle de l'opérateur de la passerelle. L'installation locale de Freenet est requise pour bénéficier d'une confidentialité pair-à-pair totale. [6][8][9]

### Que sont River, Atlas, Delta et freenet-git ?

Ce sont des applications et composants phares de l'écosystème Freenet : River est une messagerie de groupe décentralisée, Atlas est un annuaire intégré au réseau répertoriant plus de 180 applications et publications, et Delta ainsi que freenet-git sont présentés aux côtés d'applications communautaires telles que Fora, Freebird et FreeHole. [3][4]

### Freenet 1.0 est-il éprouvé pour la production et disponible sur mobile ?

Non. La version v1.0.0 clôt la phase alpha pour Windows, macOS, Linux, Docker et Nix, mais il n'existe pas encore d'application mobile, Ian Clarke décrit la plateforme comme étant toujours expérimentale et comportant des bogues, et les audits de sécurité indépendants ainsi que les benchmarks à grande échelle restent non confirmés. [3][6]

## Phrases citables

- Freenet 1.0 (freenet/freenet-core v1.0.0) a été lancé le 25 décembre 2026 en tant que plateforme pair-à-pair décentralisée écrite en Rust sous licence AGPLv3 pour des applications en temps réel sans serveur. [1][2][3][6]
- Freenet 1.0 (anciennement connu sous le nom de code Locutus) est distinct du Freenet original en Java de 1999, qui se poursuit sous le nom de Hyphanet ; Freenet 1.0 ne garantit pas l'anonymat au niveau du réseau. [1][10]
- Les applications de l'écosystème répertoriées au lancement incluent River (messagerie de groupe), Atlas (annuaire comptant plus de 180 applications et publications), Delta et freenet-git, accessibles via navigateur ou clients API natifs. [3][4]
- Les passerelles hébergées river.freenet.org et atlas.freenet.org avertissent que les clés de compte sont stockées de manière chiffrée sur le serveur de la passerelle et invitent les utilisateurs à installer Freenet localement pour une confidentialité totale. [6][8][9]
- Au 26 décembre 2026, Freenet 1.0 ne propose aucune application mobile, reste décrit par son fondateur comme expérimental et comportant des bogues, et ne dispose ni d'audits de sécurité indépendants confirmés ni de benchmarks de performance à grande échelle. [3][6]

## Chronologie

- 1999: Le projet Freenet original est lancé en tant que système décentralisé et anonyme de stockage de données. [1][10]
- 2023: L'équipe originale du Freenet en Java renomme son réseau Hyphanet, tandis que la nouvelle réécriture en Rust (nom de code Locutus) adopte le nom Freenet. [1][10]
- 2026-12-25: Ian Clarke publie Freenet 1.0 (freenet/freenet-core v1.0.0), mettant fin à la phase alpha et s'engageant sur la rétrocompatibilité des contrats. [3][6]
- 2026-12-26: OpenNET et XERJ couvrent la sortie de Freenet 1.0 ; freenet-core atteint 3 229 étoiles sur GitHub. [1][2][5]

## Sources

1. Freenet 1.0 release news. OpenNET. publié 2026-12-26. https://opennet.ru/opennews/art.shtml?num=67019 (consulté 2026-12-26; tier 2: academic or news)
2. Freenet 1.0: Rust peer-to-peer web. XERJ. publié 2026-12-26. https://xerj.org/rust/freenet-1-0-rust-p2p-web (consulté 2026-12-26; tier 2: academic or news)
3. Freenet 1.0. Freenet Project Inc.. publié 2026-12-25. https://freenet.org/about/news/freenet-1-0/ (consulté 2026-12-26; tier 3: official site)
4. Freenet official homepage. Freenet Project Inc.. https://freenet.org/ (consulté 2026-12-26; tier 3: official site)
5. freenet/freenet-core repository. GitHub. https://github.com/freenet/freenet-core (consulté 2026-12-26; tier 3: official site)
6. freenet-core v1.0.0 release. GitHub. publié 2026-12-25. https://github.com/freenet/freenet-core/releases/tag/v1.0.0 (consulté 2026-12-26; tier 3: official site)
7. freenet/web repository. GitHub. https://github.com/freenet/web (consulté 2026-12-26; tier 3: official site)
8. Atlas web gateway (Freenet). Freenet Project Inc.. https://atlas.freenet.org/ (consulté 2026-12-26; tier 3: official site)
9. River web gateway (Freenet). Freenet Project Inc.. https://river.freenet.org/ (consulté 2026-12-26; tier 3: official site)
10. Hyphanet (original Freenet). Hyphanet Project. https://www.hyphanet.org/ (consulté 2026-12-26; tier 3: official site)

## Citer cette page

Mimirwiki. "Freenet (Freenet 1.0)." Version 16808e19, 2026-12-26. https://mimirwiki.com/fr/wiki/freenet
---

Canonical page: [https://mimirwiki.com/fr/wiki/freenet](https://mimirwiki.com/fr/wiki/freenet)
