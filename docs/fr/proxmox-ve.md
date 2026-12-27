---
title: "Proxmox Virtual Environment (Proxmox VE)"
subtitle: "Plateforme open source de virtualisation de serveurs d'entreprise combinant KVM, LXC, la mise en cluster et le stockage défini par logiciel"
canonical_url: https://mimirwiki.com/fr/wiki/proxmox-ve
language: fr
page_class: entity
revision_sha256: c0a123b09e988dccd607fe9731c9e3e98a9a5cead98c575463d66309f3adab79
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/proxmox-ve.md
  txt: https://mimirwiki.com/fr/wiki/proxmox-ve.txt
  json: https://mimirwiki.com/fr/wiki/proxmox-ve.json
  jsonld: https://mimirwiki.com/fr/wiki/proxmox-ve.jsonld
translations:
  en: https://mimirwiki.com/wiki/proxmox-ve
  ko: https://mimirwiki.com/ko/wiki/proxmox-ve
  ja: https://mimirwiki.com/ja/wiki/proxmox-ve
  zh: https://mimirwiki.com/zh/wiki/proxmox-ve
  es: https://mimirwiki.com/es/wiki/proxmox-ve
  de: https://mimirwiki.com/de/wiki/proxmox-ve
  pt: https://mimirwiki.com/pt/wiki/proxmox-ve
  ru: https://mimirwiki.com/ru/wiki/proxmox-ve
  it: https://mimirwiki.com/it/wiki/proxmox-ve
  hi: https://mimirwiki.com/hi/wiki/proxmox-ve
  ar: https://mimirwiki.com/ar/wiki/proxmox-ve
---

> Canonical page: [https://mimirwiki.com/fr/wiki/proxmox-ve](https://mimirwiki.com/fr/wiki/proxmox-ve)

# Proxmox Virtual Environment (Proxmox VE)

> Proxmox VE est une plateforme open source de virtualisation sous AGPLv3 combinant machines virtuelles KVM, conteneurs LXC, clustering multi-maître et reprise après sinistre. Sa version 9.3 (25 novembre 2026) repose sur Debian Trixie (13.8) avec le noyau 7.0 (7.3 en option), QEMU 11.1, LXC 7.0, ZFS 2.4 et Ceph Tentacle/Umbrella ; les abonnements optionnels coûtent 120 €, 370 €, 550 € ou 1 100 € par socket CPU et par an. Le 22 décembre 2026, Proxmox a publié l'avis PSA-2026-00144-1 corrigeant cinq failles de console, dont CVE-2026-157312 (CVSS 3.1 : 9,9 ; CVSS 4.0 : 9,4), dans spiceterm (<3.4.3) et vncterm (<1.9.3). Les consoles basées sur xterm.js ne sont pas touchées et aucune exploitation active n'était confirmée au 25 décembre 2026.

Proxmox Virtual Environment (Proxmox VE) est une plateforme open source de gestion de la virtualisation de serveurs développée par Proxmox Server Solutions GmbH. Distribuée sous licence GNU Affero General Public License v3 (AGPLv3), elle intègre l'hyperviseur KVM, les conteneurs Linux (LXC), le stockage défini par logiciel, la gestion réseau et le clustering haute disponibilité au sein d'une pile d'administration unique accessible via interface web et en ligne de commande (CLI).

**Aussi connu sous le nom de:** Proxmox VE, PVE, Proxmox Virtual Environment

## Faits clés

- **Développeur:** Proxmox Server Solutions GmbH [2]
- **Licence:** GNU Affero General Public License v3 (AGPLv3) [2]
- **Dernière version:** Proxmox VE 9.3 (25 novembre 2026) (au 2026-11-25) [3]
- **Tarifs d'abonnement:** 120 € / 370 € / 550 € / 1 100 € par socket CPU/an [4]
- **Avis de sécurité PSA-2026-00144-1:** Corrigé dans spiceterm >= 3.4.3, vncterm >= 1.9.3 (au 2026-12-22) [5]

## Informations de base

- **Produit:** Proxmox Virtual Environment (Proxmox VE) [1]
- **Développeur:** Proxmox Server Solutions GmbH [2]
- **Licence:** GNU AGPLv3 [2]
- **Virtualisation principale:** KVM (VM complètes) et LXC (conteneurs) [1]
- **Dernière version:** 9.3 (publiée le 25 nov. 2026) (au 2026-11-25) [3]
- **Système de base (9.3):** Debian Trixie (13.8), noyau 7.0 (7.3 en option) [3]
- **Composants clés (9.3):** QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph 20.2.5 / 21.2.0 [3]
- **Niveaux d'abonnement annuel:** 120 € / 370 € / 550 € / 1 100 € par socket [4]

## Présentation et architecture

**Proxmox Virtual Environment (Proxmox VE)** est une plateforme open source de gestion de la virtualisation de serveurs basée sur Debian, développée et maintenue par **Proxmox Server Solutions GmbH**.[1][2] Publiée sous la licence **GNU Affero General Public License, version 3 (AGPLv3)**, elle combine la **virtualisation complète KVM** (pour les machines virtuelles Linux et Windows) et les **conteneurs Linux (LXC)** légers sur une plateforme logicielle unique.[1][2]

Les administrateurs gèrent les nœuds de calcul, le stockage défini par logiciel, le réseau défini par logiciel, les sauvegardes ainsi que les clusters multi-maîtres à haute disponibilité (HA) via une interface web intégrée ou des outils en ligne de commande.[1][2][4] Proxmox VE peut être installé directement sur du matériel nu (bare metal) à partir d'images ISO ou par-dessus une installation Debian existante.[2]

## Publication et nouveautés de Proxmox VE 9.3

**Proxmox VE 9.3** est sorti le **25 novembre 2026**, basé sur **Debian Trixie (13.8)** avec le **noyau Linux 7.0** comme version stable par défaut (et le noyau **7.3** disponible en option).[3] Les composants intégrés à la pile incluent **QEMU 11.1**, **LXC 7.0**, **ZFS 2.4**, **Ceph Tentacle 20.2.5** et **Ceph Umbrella 21.2.0**.[3]

Parmi les principaux ajouts mis en avant dans les notes de feuille de route de Proxmox VE 9.3 figurent :[3]

- **Configuration guidée du LVM partagé et du multipath :** Une nouvelle vue SAN sous `Datacenter -> SAN` affiche l'état des chemins et de l'utilisation des LUN à travers les nœuds du cluster, et propose une configuration guidée pour les volumes LVM partagés sur iSCSI, Fibre Channel et NVMe over Fabrics.[3]
- **Journaux opérationnels structurés :** Des vues de journal codées par couleur dans le panneau System Log, un nouveau panneau API Access Log sous `Node -> System`, ainsi qu'un panneau APT History sous `Node -> Updates` affichant les transactions de paquets et les journaux de modifications (changelogs).[3]
- **Mises à jour du réseau défini par logiciel (SDN) :** Améliorations des zones et des fabriques SDN, y compris des optimisations pour la fabrique WireGuard.[3]

## Abonnements et niveaux de support

Bien que le code source de Proxmox VE soit libre sous licence AGPLv3, Proxmox propose des abonnements annuels par socket CPU donnant accès au dépôt d'entreprise (Enterprise Repository), à l'intégration avec Proxmox Datacenter Manager et à un support technique échelonné (prix nets, hors TVA) :[2][4]

| Niveau d'abonnement | Prix annuel (par socket CPU) | Conditions clés du support |
| --- | --- | --- |
| **Community** | **120 €** | Support via le forum communautaire ; Enterprise Repository [4] |
| **Basic** | **370 €** | 3 tickets de support/an ; délai de réponse de 1 jour ouvré [4] |
| **Standard** | **550 €** | 10 tickets de support/an ; réponse en 4 heures ; support 24h/24 et 7j/7 prévu d'ici fin 2026 ; support à distance par SSH et mises à jour hors ligne [4] |
| **Premium** | **1 100 €** | Tickets illimités ; réponse en 2 heures ; support 24h/24 et 7j/7 (disponible depuis le 19 octobre 2026) ; support à distance par SSH et mises à jour hors ligne [4] |

## Avis de sécurité des consoles : PSA-2026-00144-1 et CVE-2026-157312

Le **22 décembre 2026**, Proxmox a publié l'avis de sécurité officiel **`PSA-2026-00144-1`** corrigeant plusieurs vulnérabilités dans **`spiceterm`** et **`vncterm`**, les programmes exécutés côté hôte qui fournissent des consoles virtuelles via SPICE et VNC.[5] Proxmox a indiqué que ces failles permettaient à un **attaquant authentifié disposant d'un accès à ces consoles** d'exécuter du **code arbitraire en tant que root sur l'hôte**.[5] Point essentiel, **les consoles basées sur `xterm.js` n'étaient pas affectées**.[5] Ces vulnérabilités ont été découvertes et signalées en privé par **John JEAN (Wargan)**, et Proxmox a regroupé cinq identifiants sous cet avis : **`CVE-2026-157310`**, **`CVE-2026-157311`**, **`CVE-2026-157312`**, **`CVE-2026-157313`** et **`CVE-2026-157866`**.[5]

| Élément | Détail |
| --- | --- |
| **Avis principal** | `PSA-2026-00144-1` (publié le 22 décembre 2026) [5] |
| **Identifiant suivi le plus critique** | **`CVE-2026-157312`** (dépassement de tas/d'entier dans `spiceterm` avant la version 3.4.3 ; CNA : VulnCheck) [7][8] |
| **Scores de sévérité** | **CVSS v3.1 : 9,9 (Critique)** ; **CVSS v4.0 : 9,4 (Critique)** (attribués par VulnCheck ; statut de la page NVD : `Awaiting Enrichment`) [7] |
| **Consoles affectées / sûres** | Affectées : Proxmox VE <= 9.3, consoles SPICE (`spiceterm <= 3.4.2`) et VNC (`vncterm <= 1.9.2`). **Non affectées :** consoles basées sur `xterm.js` [5][9] |
| **Versions corrigées des paquets** | **`spiceterm >= 3.4.3`** et **`vncterm >= 1.9.3`** [5][6] |
| **Statut d'exploitation** | **Aucun signalement confirmé** au **25 décembre 2026** ; absent du catalogue Known Exploited Vulnerabilities (KEV) de la CISA [10] |

Selon le dépôt git officiel de `spiceterm`, la version `3.4.3` a été publiée le 22 décembre 2026 avec des correctifs limitant les tailles de terminal demandées, validant les tailles des blocs et des messages `vdagent`, corrigeant la mémoire tampon du curseur et bornant les requêtes d'authentification.[6] L'avis du découvreur (**John Jean, Wargan**) précise que les installations concernées sont **Proxmox VE 9.3 et les versions antérieures** (`spiceterm <= 3.4.2`, `vncterm <= 1.9.2`) et nécessitent un compte disposant de la permission **`VM.Console`** sur un conteneur (ou, pour la faille liée au `LibVNCServer` embarqué, un accès console sur une machine virtuelle dotée d'un affichage série ou le rôle `PVEVMAdmin`).[9] Une analyse de l'éditeur **StepSecurity** a relevé que **Proxmox VE 8** avait atteint sa fin de support en août 2026, sans paquet corrigé disponible dans le dépôt `pve-no-subscription` au **24 décembre 2026**, et n'a rapporté aucune exploitation active connue au **25 décembre 2026**.[10]

Pour les déploiements concernés, les administrateurs peuvent vérifier les versions installées sur chaque nœud à l'aide de `dpkg-query -W spiceterm vncterm`, mettre à jour les paquets via `apt update && apt install --only-upgrade spiceterm vncterm` (StepSecurity précise que la mise à niveau de ces deux paquets ne nécessite ni redémarrage des hôtes ni arrêt des invités), et restreindre les permissions `VM.Console` lorsqu'un correctif immédiat n'est pas envisageable.[5][10] Par ailleurs, dès le lendemain, le **23 décembre 2026**, Proxmox a publié l'avis **`PSA-2026-00148-1`** (`CVE-2026-137688`) concernant une vulnérabilité distincte d'évasion invité-vers-hôte dans QEMU `vhost-net`, corrigée dans `pve-qemu-kvm >= 11.1.3-5`.[5]

## Questions fréquentes

### Qu'est-ce que Proxmox Virtual Environment (Proxmox VE) ?

Proxmox VE est une plateforme open source de gestion de la virtualisation de serveurs basée sur Debian, développée par Proxmox Server Solutions GmbH sous licence GNU AGPLv3. Elle intègre les machines virtuelles KVM, les conteneurs LXC, le stockage, la gestion réseau et le clustering haute disponibilité au sein d'une interface web unique et d'une interface en ligne de commande (CLI). [1][2]

### Quelle est la dernière version de Proxmox VE et quand est-elle sortie ?

Proxmox VE 9.3 est sorti le 25 novembre 2026, basé sur Debian Trixie (13.8) avec le noyau 7.0 par défaut (noyau 7.3 en option), QEMU 11.1, LXC 7.0, ZFS 2.4 ainsi que Ceph Tentacle 20.2.5 / Umbrella 21.2.0. [3]

### Combien coûtent les abonnements Proxmox VE ?

Les tarifs annuels nets par socket CPU s'élèvent à 120 € (Community), 370 € (Basic), 550 € (Standard) et 1 100 € (Premium). Le support 24h/24 et 7j/7 de l'offre Premium est disponible depuis le 19 octobre 2026, tandis que celui de l'offre Standard est prévu d'ici la fin de l'année 2026. [4]

### Quelles consoles Proxmox VE sont concernées par l'avis PSA-2026-00144-1 et la faille CVE-2026-157312 ?

Les consoles virtuelles SPICE et VNC fournies par spiceterm (avant la version 3.4.3) et vncterm (avant la version 1.9.3) sont affectées, permettant à un utilisateur de console authentifié d'exécuter du code arbitraire en tant que root sur l'hôte. Proxmox indique explicitement que les consoles basées sur xterm.js ne sont pas touchées. [5]

### Comment les administrateurs peuvent-ils vérifier et corriger CVE-2026-157312 sur les nœuds Proxmox VE ?

Exécutez dpkg-query -W spiceterm vncterm pour vérifier si spiceterm >= 3.4.3 et vncterm >= 1.9.3 sont installés, puis appliquez les correctifs avec apt update && apt install --only-upgrade spiceterm vncterm. Si l'application du correctif est différée, restreignez l'accès VM.Console. Aucune exploitation active n'a été confirmée. [5][10]

### La vulnérabilité CVE-2026-157312 a-t-elle été corrigée pour Proxmox VE 8 ?

Aucun paquet corrigé n'avait été trouvé pour Proxmox VE 8 dans le dépôt pve-no-subscription au 24 décembre 2026 selon StepSecurity, qui rappelle que Proxmox VE 8 a atteint sa fin de support en août 2026. [10]

## Phrases citables

- Proxmox VE est une plateforme open source de virtualisation de serveurs sous licence AGPLv3 combinant KVM et LXC, développée par Proxmox Server Solutions GmbH. [1][2]
- Proxmox VE 9.3 a été lancé le 25 novembre 2026 sur Debian Trixie (13.8) avec le noyau 7.0 par défaut (7.3 en option), QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.5 et Ceph Umbrella 21.2.0. [3]
- La tarification annuelle nette des abonnements par socket CPU est de 120 € (Community), 370 € (Basic), 550 € (Standard) et 1 100 € (Premium, avec support 24h/24 et 7j/7 depuis le 19 octobre 2026). [4]
- L'avis officiel PSA-2026-00144-1 (22 décembre 2026) couvre cinq CVE (CVE-2026-157310 à 157313 et CVE-2026-157866) signalées par John JEAN (Wargan) et les corrige dans spiceterm >= 3.4.3 et vncterm >= 1.9.3. [5]
- Proxmox précise que les consoles basées sur xterm.js n'ont pas été affectées par l'avis PSA-2026-00144-1. [5]
- Les entrées NVD et MITRE répertorient CVE-2026-157312 (attribuée par VulnCheck) avec un score CVSS v3.1 de 9,9 (Critique) et CVSS v4.0 de 9,4 (Critique), la NVD affichant le statut Awaiting Enrichment. [7][8]
- Le découvreur John Jean (Wargan) précise que les versions affectées sont Proxmox VE 9.3 et antérieures (spiceterm <= 3.4.2, vncterm <= 1.9.2), nécessitant un accès VM.Console sur un conteneur (ou une VM à affichage série / PVEVMAdmin pour la faille du composant LibVNCServer embarqué). [9]
- StepSecurity n'a relevé aucun paquet corrigé pour Proxmox VE 8 (en fin de support) dans pve-no-subscription au 24 décembre 2026, et n'a signalé aucune exploitation active confirmée (ni inscription au catalogue KEV de la CISA) au 25 décembre 2026. [10]
- Séparément, l'avis PSA-2026-00148-1 (23 décembre 2026) a corrigé la faille CVE-2026-137688 dans pve-qemu-kvm >= 11.1.3-5. [5]

## Chronologie

- 2026-10-19: Le support Proxmox Premium 24h/24 et 7j/7 devient disponible, y compris pour les abonnés Premium existants. [4]
- 2026-11-25: Sortie de Proxmox VE 9.3 sur Debian Trixie (13.8) avec le noyau 7.0, QEMU 11.1, LXC 7.0, ZFS 2.4 et la configuration guidée du LVM partagé et du multipath. [3]
- 2026-12-17: Le chercheur John JEAN (Wargan) signale en privé la vulnérabilité CVE-2026-157312 à Proxmox. [9][10]
- 2026-12-22: Proxmox publie l'avis PSA-2026-00144-1 et déploie spiceterm 3.4.3 ainsi que vncterm 1.9.3 ; VulnCheck publie CVE-2026-157312 (CVSS 3.1 : 9,9 / v4.0 : 9,4). [5][6][7][8]
- 2026-12-23: Proxmox publie un avis distinct, PSA-2026-00148-1 (CVE-2026-137688), corrigé dans pve-qemu-kvm >= 11.1.3-5. [5]
- 2026-12-24: StepSecurity publie une analyse de CVE-2026-157312 indiquant qu'aucun paquet corrigé n'a été trouvé pour Proxmox VE 8 (en fin de vie) dans pve-no-subscription au 24 décembre 2026. [10]
- 2026-12-25: StepSecurity indique qu'aucune exploitation active de CVE-2026-157312 n'est confirmée et note son absence du catalogue Known Exploited Vulnerabilities de la CISA. [10]

## Sources

1. Proxmox Virtual Environment - Overview. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/overview (consulté 2026-12-27; tier 3: official site)
2. Proxmox VE Wiki - Main Page. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Main_Page (consulté 2026-12-27; tier 3: official site)
3. Roadmap - Proxmox VE Wiki. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Roadmap (consulté 2026-12-27; tier 3: official site)
4. Pricing for Subscription Plans - Proxmox Virtual Environment. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing (consulté 2026-12-27; tier 3: official site)
5. Proxmox Virtual Environment - Security Advisories (Page 7: PSA-2026-00144-1, PSA-2026-00148-1). Proxmox Community Forum (Proxmox Staff). publié 2026-12-22. https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7 (consulté 2026-12-27; tier 3: official site)
6. spiceterm.git - summary. Proxmox Git. https://git.proxmox.com/?p=spiceterm.git;a=summary (consulté 2026-12-27; tier 3: official site)
7. NVD - CVE-2026-157312. National Vulnerability Database (NIST). publié 2026-12-22. https://nvd.nist.gov/vuln/detail/CVE-2026-157312 (consulté 2026-12-27; tier 1: government or public registry)
8. MITRE CVE record: CVE-2026-157312. CVE Program / MITRE (CNA: VulnCheck). publié 2026-12-22. https://cveawg.mitre.org/api/cve/CVE-2026-157312 (consulté 2026-12-27; tier 2: academic or news)
9. Proxmox VE <= 9.3: hypervisor takeover from a container or VM console. John Jean (Wargan). publié 2026-12-22. https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ (consulté 2026-12-27; tier 3: official site)
10. Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host. StepSecurity. publié 2026-12-24. https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root (consulté 2026-12-27; tier 3: official site)

## Citer cette page

Mimirwiki. "Proxmox Virtual Environment (Proxmox VE)." Version c0a123b0, 2026-12-27. https://mimirwiki.com/fr/wiki/proxmox-ve
---

Canonical page: [https://mimirwiki.com/fr/wiki/proxmox-ve](https://mimirwiki.com/fr/wiki/proxmox-ve)
