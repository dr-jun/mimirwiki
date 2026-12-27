---
title: "Proxmox Virtual Environment (Proxmox VE)"
subtitle: "Piattaforma open source di virtualizzazione server enterprise che combina KVM, LXC, clustering e software-defined storage"
canonical_url: https://mimirwiki.com/it/wiki/proxmox-ve
language: it
page_class: entity
revision_sha256: 98667bdeba0f3a0f215e10f0bedd76b93c2804ce6e689b0b2768c81da2cd7b18
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/proxmox-ve.md
  txt: https://mimirwiki.com/it/wiki/proxmox-ve.txt
  json: https://mimirwiki.com/it/wiki/proxmox-ve.json
  jsonld: https://mimirwiki.com/it/wiki/proxmox-ve.jsonld
translations:
  en: https://mimirwiki.com/wiki/proxmox-ve
  ko: https://mimirwiki.com/ko/wiki/proxmox-ve
  ja: https://mimirwiki.com/ja/wiki/proxmox-ve
  zh: https://mimirwiki.com/zh/wiki/proxmox-ve
  es: https://mimirwiki.com/es/wiki/proxmox-ve
  de: https://mimirwiki.com/de/wiki/proxmox-ve
  fr: https://mimirwiki.com/fr/wiki/proxmox-ve
  pt: https://mimirwiki.com/pt/wiki/proxmox-ve
  ru: https://mimirwiki.com/ru/wiki/proxmox-ve
  hi: https://mimirwiki.com/hi/wiki/proxmox-ve
  ar: https://mimirwiki.com/ar/wiki/proxmox-ve
---

> Canonical page: [https://mimirwiki.com/it/wiki/proxmox-ve](https://mimirwiki.com/it/wiki/proxmox-ve)

# Proxmox Virtual Environment (Proxmox VE)

> Proxmox VE è una piattaforma di virtualizzazione open source con licenza AGPLv3 che unisce macchine virtuali KVM, container LXC, clustering multi-master e disaster recovery integrato. La versione più recente, Proxmox VE 9.3 (25 novembre 2026), si basa su Debian Trixie (13.8) con Kernel 7.0 (7.3 opzionale), QEMU 11.1, LXC 7.0, ZFS 2.4 e Ceph Tentacle/Umbrella; gli abbonamenti enterprise opzionali costano 120 €, 370 €, 550 € o 1.100 € per socket CPU all'anno. Il 22 dicembre 2026 Proxmox ha emesso il bollettino PSA-2026-00144-1 per correggere cinque vulnerabilità della console, inclusa CVE-2026-157312 (CVSS 3.1: 9.9, CVSS 4.0: 9.4), in spiceterm (<3.4.3) e vncterm (<1.9.3); le console basate su xterm.js non erano interessate e al 25 dicembre 2026 non risultavano sfruttamenti attivi confermati.

Proxmox Virtual Environment (Proxmox VE) è una piattaforma open source per la gestione della virtualizzazione server sviluppata da Proxmox Server Solutions GmbH. Rilasciata con licenza GNU Affero General Public License v3 (AGPLv3), integra l'hypervisor KVM, i Linux Containers (LXC), lo storage software-defined, il networking e il clustering ad alta affidabilità in un unico stack di gestione basato su interfaccia web e riga di comando (CLI).

**Noto anche come:** Proxmox VE, PVE, Proxmox Virtual Environment

## Fatti chiave

- **Sviluppatore:** Proxmox Server Solutions GmbH [2]
- **Licenza:** GNU Affero General Public License v3 (AGPLv3) [2]
- **Ultima versione:** Proxmox VE 9.3 (25 novembre 2026) (al 2026-11-25) [3]
- **Prezzi abbonamento:** 120 € / 370 € / 550 € / 1.100 € per socket CPU/anno [4]
- **Bollettino di sicurezza PSA-2026-00144-1:** Risolto in spiceterm >= 3.4.3, vncterm >= 1.9.3 (al 2026-12-22) [5]

## Dati essenziali

- **Prodotto:** Proxmox Virtual Environment (Proxmox VE) [1]
- **Sviluppatore:** Proxmox Server Solutions GmbH [2]
- **Licenza:** GNU AGPLv3 [2]
- **Virtualizzazione di base:** KVM (VM complete) e LXC (container) [1]
- **Ultima versione:** 9.3 (rilasciata il 25 nov. 2026) (al 2026-11-25) [3]
- **Sistema operativo di base (9.3):** Debian Trixie (13.8), Kernel 7.0 (7.3 opzionale) [3]
- **Componenti principali (9.3):** QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph 20.2.5 / 21.2.0 [3]
- **Piani di abbonamento annuali:** 120 € / 370 € / 550 € / 1.100 € per socket [4]

## Panoramica e architettura

**Proxmox Virtual Environment (Proxmox VE)** è una piattaforma open source basata su Debian per la gestione della virtualizzazione server, sviluppata e mantenuta da **Proxmox Server Solutions GmbH**.[1][2] Rilasciata con licenza **GNU Affero General Public License, versione 3 (AGPLv3)**, combina la **virtualizzazione completa tramite KVM** (per macchine virtuali Linux e Windows) con i leggeri **Linux Containers (LXC)** all'interno di un'unica piattaforma software-defined.[1][2]

Gli amministratori gestiscono nodi di calcolo, storage software-defined, networking software-defined, backup e cluster multi-master ad alta affidabilità (HA) tramite un'interfaccia web integrata o strumenti a riga di comando.[1][2][4] Proxmox VE può essere installato direttamente su hardware fisico (bare metal) da immagini ISO oppure sopra un'installazione Debian esistente.[2]

## Rilascio e novità principali di Proxmox VE 9.3

**Proxmox VE 9.3** è stato rilasciato il **25 novembre 2026**, costruito su **Debian Trixie (13.8)** con il **kernel Linux 7.0** come versione stabile predefinita (e il Kernel **7.3** disponibile come opzione).[3] I componenti inclusi nello stack comprendono **QEMU 11.1**, **LXC 7.0**, **ZFS 2.4**, **Ceph Tentacle 20.2.5** e **Ceph Umbrella 21.2.0**.[3]

Tra le principali novità evidenziate nelle note della roadmap di Proxmox VE 9.3 figurano:[3]

- **Configurazione guidata di LVM condiviso e multipath:** una nuova vista SAN in `Datacenter -> SAN` mostra lo stato dei percorsi e dell'utilizzo delle LUN sui vari nodi del cluster e offre una configurazione guidata per LVM condivisi su iSCSI, Fibre Channel e NVMe over Fabrics.[3]
- **Log operativi strutturati:** viste del journal codificate a colori nel pannello System Log, un nuovo pannello API Access Log in `Node -> System` e un pannello APT History in `Node -> Updates` che visualizza le transazioni dei pacchetti e i changelog.[3]
- **Aggiornamenti al software-defined networking:** miglioramenti alle zone e alle fabric SDN, inclusi perfezionamenti per la fabric WireGuard.[3]

## Abbonamenti e livelli di supporto

Sebbene il codice sorgente di Proxmox VE sia libero con licenza AGPLv3, Proxmox offre abbonamenti annuali per socket CPU che garantiscono l'accesso all'Enterprise Repository, l'integrazione con Proxmox Datacenter Manager e supporto tecnico articolato su più livelli (prezzi netti, IVA esclusa):[2][4]

| Livello di abbonamento | Prezzo annuo (per socket CPU) | Condizioni principali di supporto |
| --- | --- | --- |
| **Community** | **120 €** | Supporto tramite il forum della community; Enterprise Repository [4] |
| **Basic** | **370 €** | 3 ticket di supporto/anno; risposta entro 1 giorno lavorativo [4] |
| **Standard** | **550 €** | 10 ticket di supporto/anno; risposta entro 4 ore; supporto 24/7 previsto entro la fine del 2026; supporto remoto via SSH e aggiornamenti offline [4] |
| **Premium** | **1.100 €** | Ticket illimitati; risposta entro 2 ore; supporto 24/7 (disponibile dal 19 ottobre 2026); supporto remoto via SSH e aggiornamenti offline [4] |

## Bollettino di sicurezza della console: PSA-2026-00144-1 e CVE-2026-157312

Il **22 dicembre 2026**, Proxmox ha pubblicato il bollettino di sicurezza ufficiale **`PSA-2026-00144-1`** relativo a molteplici vulnerabilità in **`spiceterm`** e **`vncterm`**, i programmi lato host che forniscono console virtuali tramite SPICE e VNC.[5] Proxmox ha dichiarato che tali difetti consentivano a un **attaccante autenticato con accesso a tali console** di eseguire **codice arbitrario come root sull'host**.[5] Aspetto cruciale, **le console basate su `xterm.js` non erano interessate**.[5] I problemi sono stati scoperti e segnalati privatamente da **John JEAN (Wargan)** e Proxmox ha raggruppato cinque identificativi sotto il bollettino: **`CVE-2026-157310`**, **`CVE-2026-157311`**, **`CVE-2026-157312`**, **`CVE-2026-157313`** e **`CVE-2026-157866`**.[5]

| Elemento | Dettaglio |
| --- | --- |
| **Bollettino principale** | `PSA-2026-00144-1` (pubblicato il 22 dicembre 2026) [5] |
| **ID tracciato più grave** | **`CVE-2026-157312`** (heap/integer overflow in `spiceterm` precedente alla 3.4.3; CNA: VulnCheck) [7][8] |
| **Valutazioni di gravità** | **CVSS v3.1: 9.9 (Critical)**; **CVSS v4.0: 9.4 (Critical)** (assegnati da VulnCheck; stato pagina NVD: `Awaiting Enrichment`) [7] |
| **Console interessate / sicure** | Interessate: Proxmox VE <= 9.3, console SPICE (`spiceterm <= 3.4.2`) e VNC (`vncterm <= 1.9.2`). **Non interessate:** console basate su `xterm.js` [5][9] |
| **Versioni dei pacchetti corrette** | **`spiceterm >= 3.4.3`** e **`vncterm >= 1.9.3`** [5][6] |
| **Stato di sfruttamento** | **Nessuna segnalazione confermata** al **25 dicembre 2026**; non presente nel catalogo Known Exploited Vulnerabilities (KEV) della CISA [10] |

Secondo il repository git ufficiale di `spiceterm`, la versione `3.4.3` è stata rilasciata il 22 dicembre 2026 con correzioni che limitano le dimensioni richieste per il terminale, convalidano le dimensioni dei chunk e dei messaggi `vdagent`, correggono la memoria di supporto del cursore e delimitano le richieste di autenticazione.[6] L'avviso dello scopritore (**John Jean, Wargan**) specifica che le installazioni interessate sono **Proxmox VE 9.3 e precedenti** (`spiceterm <= 3.4.2`, `vncterm <= 1.9.2`) e richiedono un account in possesso del permesso **`VM.Console`** su un container (oppure, per il problema relativo al componente incorporato `LibVNCServer`, l'accesso alla console su una VM con display seriale o il ruolo `PVEVMAdmin`).[9] Un'analisi del fornitore **StepSecurity** ha rilevato che **Proxmox VE 8** ha raggiunto la fine del supporto nell'agosto 2026, senza alcun pacchetto aggiornato rilevato nel repository `pve-no-subscription` al **24 dicembre 2026**, e non ha riportato alcuno sfruttamento attivo noto (in the wild) al **25 dicembre 2026**.[10]

Per le installazioni interessate, gli amministratori possono verificare le versioni installate su ciascun nodo con `dpkg-query -W spiceterm vncterm`, aggiornare i pacchetti tramite `apt update && apt install --only-upgrade spiceterm vncterm` (StepSecurity precisa che l'aggiornamento di questi due pacchetti non richiede il riavvio degli host né l'arresto dei guest) e limitare i permessi `VM.Console` laddove non sia possibile applicare immediatamente la patch.[5][10] Separatamente, il giorno successivo, **23 dicembre 2026**, Proxmox ha emesso il bollettino **`PSA-2026-00148-1`** (`CVE-2026-137688`) per una distinta vulnerabilità di evasione guest-to-host in QEMU `vhost-net`, corretta in `pve-qemu-kvm >= 11.1.3-5`.[5]

## Domande frequenti

### Che cos'è Proxmox Virtual Environment (Proxmox VE)?

Proxmox VE è una piattaforma open source basata su Debian per la gestione della virtualizzazione server, sviluppata da Proxmox Server Solutions GmbH con licenza GNU AGPLv3. Integra macchine virtuali KVM, container LXC, storage, networking e clustering ad alta affidabilità in un'unica interfaccia web e riga di comando (CLI). [1][2]

### Qual è l'ultima versione di Proxmox VE e quando è stata rilasciata?

Proxmox VE 9.3 è stato rilasciato il 25 novembre 2026, basato su Debian Trixie (13.8) con Kernel 7.0 come versione stabile predefinita (Kernel 7.3 opzionale), QEMU 11.1, LXC 7.0, ZFS 2.4 e Ceph Tentacle 20.2.5 / Umbrella 21.2.0. [3]

### Quanto costano gli abbonamenti a Proxmox VE?

I prezzi netti annuali per socket CPU sono 120 € (Community), 370 € (Basic), 550 € (Standard) e 1.100 € (Premium). Il supporto 24/7 per il piano Premium è diventato disponibile il 19 ottobre 2026, mentre il supporto 24/7 per il piano Standard è previsto entro la fine del 2026. [4]

### Quali console di Proxmox VE sono interessate da PSA-2026-00144-1 e CVE-2026-157312?

Sono interessate le console virtuali SPICE e VNC fornite da spiceterm (versioni precedenti alla 3.4.3) e vncterm (versioni precedenti alla 1.9.3), che consentono a un utente autenticato della console di eseguire codice arbitrario come root sull'host. Proxmox dichiara esplicitamente che le console basate su xterm.js non sono interessate. [5]

### Come possono gli amministratori verificare e correggere CVE-2026-157312 sui nodi Proxmox VE?

Eseguire dpkg-query -W spiceterm vncterm per verificare che siano installati spiceterm >= 3.4.3 e vncterm >= 1.9.3, quindi applicare le correzioni con apt update && apt install --only-upgrade spiceterm vncterm. Qualora l'applicazione della patch subisca ritardi, limitare l'accesso tramite il permesso VM.Console. Non è stato confermato alcuno sfruttamento attivo in the wild. [5][10]

### La vulnerabilità CVE-2026-157312 è stata corretta per Proxmox VE 8?

Al 24 dicembre 2026 non è stato rilevato alcun pacchetto aggiornato per Proxmox VE 8 nel repository pve-no-subscription secondo StepSecurity, che ha ricordato come Proxmox VE 8 abbia raggiunto la fine del supporto nell'agosto 2026. [10]

## Frasi citabili

- Proxmox VE è una piattaforma open source di virtualizzazione server con licenza AGPLv3 che combina KVM e LXC, sviluppata da Proxmox Server Solutions GmbH. [1][2]
- Proxmox VE 9.3 è stato lanciato il 25 novembre 2026 su Debian Trixie (13.8) con Kernel 7.0 predefinito (7.3 opzionale), QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.5 e Ceph Umbrella 21.2.0. [3]
- I prezzi netti annuali degli abbonamenti per socket CPU sono 120 € (Community), 370 € (Basic), 550 € (Standard) e 1.100 € (Premium, con supporto 24/7 dal 19 ottobre 2026). [4]
- Il bollettino ufficiale PSA-2026-00144-1 (22 dicembre 2026) copre cinque CVE (da CVE-2026-157310 a 157313 e CVE-2026-157866) segnalate da John JEAN (Wargan) e le corregge in spiceterm >= 3.4.3 e vncterm >= 1.9.3. [5]
- Proxmox dichiara che le console basate su xterm.js non sono state interessate da PSA-2026-00144-1. [5]
- I registri NVD e MITRE classificano CVE-2026-157312 (assegnata da VulnCheck) con punteggio CVSS v3.1 9.9 (Critical) e CVSS v4.0 9.4 (Critical), mentre NVD mostra lo stato Awaiting Enrichment. [7][8]
- Lo scopritore John Jean (Wargan) indica come versioni interessate Proxmox VE 9.3 e precedenti (spiceterm <= 3.4.2, vncterm <= 1.9.2), specificando che è necessario l'accesso VM.Console su un container (o su una VM con display seriale / PVEVMAdmin per il problema relativo al componente incorporato LibVNCServer). [9]
- StepSecurity non ha riscontrato alcun pacchetto aggiornato per la versione fuori supporto Proxmox VE 8 in pve-no-subscription al 24 dicembre 2026 e non ha segnalato sfruttamenti attivi confermati (né l'inserimento nel catalogo KEV della CISA) al 25 dicembre 2026. [10]
- Separatamente, il bollettino PSA-2026-00148-1 (23 dicembre 2026) ha risolto CVE-2026-137688 in pve-qemu-kvm >= 11.1.3-5. [5]

## Cronologia

- 2026-10-19: Il supporto Proxmox Premium 24/7 diventa disponibile, anche per gli abbonati Premium già attivi. [4]
- 2026-11-25: Viene rilasciato Proxmox VE 9.3 su Debian Trixie (13.8) con Kernel 7.0, QEMU 11.1, LXC 7.0, ZFS 2.4 e configurazione guidata per LVM condiviso e multipath. [3]
- 2026-12-17: Il ricercatore John JEAN (Wargan) segnala privatamente CVE-2026-157312 a Proxmox. [9][10]
- 2026-12-22: Proxmox pubblica PSA-2026-00144-1 e rilascia spiceterm 3.4.3 e vncterm 1.9.3; VulnCheck pubblica CVE-2026-157312 (CVSS 3.1 9.9 / v4.0 9.4). [5][6][7][8]
- 2026-12-23: Proxmox pubblica il bollettino separato PSA-2026-00148-1 (CVE-2026-137688), corretto in pve-qemu-kvm >= 11.1.3-5. [5]
- 2026-12-24: StepSecurity pubblica un'analisi di CVE-2026-157312 rilevando l'assenza di pacchetti aggiornati per Proxmox VE 8 (giunto a fine ciclo di vita, EOL) in pve-no-subscription al 24 dicembre 2026. [10]
- 2026-12-25: StepSecurity riferisce l'assenza di sfruttamenti attivi confermati di CVE-2026-157312 e rileva che non è presente nel catalogo Known Exploited Vulnerabilities della CISA. [10]

## Fonti

1. Proxmox Virtual Environment - Overview. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/overview (verificato 2026-12-27; tier 3: official site)
2. Proxmox VE Wiki - Main Page. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Main_Page (verificato 2026-12-27; tier 3: official site)
3. Roadmap - Proxmox VE Wiki. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Roadmap (verificato 2026-12-27; tier 3: official site)
4. Pricing for Subscription Plans - Proxmox Virtual Environment. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing (verificato 2026-12-27; tier 3: official site)
5. Proxmox Virtual Environment - Security Advisories (Page 7: PSA-2026-00144-1, PSA-2026-00148-1). Proxmox Community Forum (Proxmox Staff). pubblicato 2026-12-22. https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7 (verificato 2026-12-27; tier 3: official site)
6. spiceterm.git - summary. Proxmox Git. https://git.proxmox.com/?p=spiceterm.git;a=summary (verificato 2026-12-27; tier 3: official site)
7. NVD - CVE-2026-157312. National Vulnerability Database (NIST). pubblicato 2026-12-22. https://nvd.nist.gov/vuln/detail/CVE-2026-157312 (verificato 2026-12-27; tier 1: government or public registry)
8. MITRE CVE record: CVE-2026-157312. CVE Program / MITRE (CNA: VulnCheck). pubblicato 2026-12-22. https://cveawg.mitre.org/api/cve/CVE-2026-157312 (verificato 2026-12-27; tier 2: academic or news)
9. Proxmox VE <= 9.3: hypervisor takeover from a container or VM console. John Jean (Wargan). pubblicato 2026-12-22. https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ (verificato 2026-12-27; tier 3: official site)
10. Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host. StepSecurity. pubblicato 2026-12-24. https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root (verificato 2026-12-27; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Proxmox Virtual Environment (Proxmox VE)." Versione 98667bde, 2026-12-27. https://mimirwiki.com/it/wiki/proxmox-ve
---

Canonical page: [https://mimirwiki.com/it/wiki/proxmox-ve](https://mimirwiki.com/it/wiki/proxmox-ve)
