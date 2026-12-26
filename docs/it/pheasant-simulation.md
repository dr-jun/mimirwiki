---
title: "Simulazione galattica PHEASANT"
subtitle: "Simulazione exascale della Via Lattea stella per stella, accelerata dall'IA e indipendente dall'architettura, fino a 5,4 bilioni di particelle su Frontier, Aurora e JUPITER"
canonical_url: https://mimirwiki.com/it/wiki/pheasant-simulation
language: it
page_class: concept
revision_sha256: 0f0a7fcfa4b7dbfbb3748d8f449c9b667b664edc840015996fd85a146357d026
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/pheasant-simulation.md
  txt: https://mimirwiki.com/it/wiki/pheasant-simulation.txt
  json: https://mimirwiki.com/it/wiki/pheasant-simulation.json
  jsonld: https://mimirwiki.com/it/wiki/pheasant-simulation.jsonld
translations:
  en: https://mimirwiki.com/wiki/pheasant-simulation
  ko: https://mimirwiki.com/ko/wiki/pheasant-simulation
  ja: https://mimirwiki.com/ja/wiki/pheasant-simulation
  zh: https://mimirwiki.com/zh/wiki/pheasant-simulation
  es: https://mimirwiki.com/es/wiki/pheasant-simulation
  de: https://mimirwiki.com/de/wiki/pheasant-simulation
  fr: https://mimirwiki.com/fr/wiki/pheasant-simulation
  pt: https://mimirwiki.com/pt/wiki/pheasant-simulation
  ru: https://mimirwiki.com/ru/wiki/pheasant-simulation
  hi: https://mimirwiki.com/hi/wiki/pheasant-simulation
  ar: https://mimirwiki.com/ar/wiki/pheasant-simulation
---

> Canonical page: [https://mimirwiki.com/it/wiki/pheasant-simulation](https://mimirwiki.com/it/wiki/pheasant-simulation)

# Simulazione galattica PHEASANT

> Secondo il preprint degli autori del 2 dicembre 2026 (arXiv:2612.04351v1, non ancora riprodotto in modo indipendente), PHEASANT ha raggiunto fino a 5,4 bilioni di particelle (risoluzione di 0,22 masse solari), circa 10.000 volte più dei precedenti modelli della Via Lattea allo stato dell'arte. Sui tre sistemi exascale a GPU testati, le esecuzioni maggiori hanno simulato 5,4 bilioni di particelle a 101 miliardi di particelle al secondo (BP/s) su OLCF Frontier (37.908 GPU AMD), 4,8 bilioni a 144 BP/s con kernel gravitazionale FP32 da 976 PFLOP/s su Aurora (60.236 GPU Intel) e 2,3 bilioni a 135 BP/s su JSC JUPITER (20.736 GPU NVIDIA). Rispetto al precedente benchmark sull'intero Fugaku (148.900 nodi, 15 BP/s), il throughput è quasi decuplicato. Basato su ASURA-FDPS-ML, abbina kernel SYCL/CUDA a un modello surrogato IA per il feedback delle supernove.

PHEASANT è un framework di simulazione astrofisica accelerato dall'intelligenza artificiale e una collaborazione internazionale guidata da Keiya Hirashima (RIKEN, Giappone) che modella una galassia di massa paragonabile alla Via Lattea fino alle singole stelle su molteplici scale fisiche e spazio-temporali. Descritto nel preprint arXiv del 2 dicembre 2026 arXiv:2612.04351 (SC26 / finalista all'ACM Gordon Bell Prize 2026), funziona in modo portabile su supercomputer con GPU Intel, AMD e NVIDIA.

**Noto anche come:** PHEASANT, ASURA-FDPS-ML, 페전트 은하 시뮬레이션, Building a Milky Way, Star by Star

## Fatti chiave

- **Numero massimo di particelle:** 5,4 bilioni (Frontier); 4,8 bilioni (Aurora); 2,3 bilioni (JUPITER) [dichiarato dagli autori] [2]
- **Throughput di picco:** 144 BP/s su Aurora (60.236 GPU), kernel gravitazionale FP32 da 976 PFLOP/s [1]
- **Risoluzione di massa:** 0,22 masse solari (scala della Via Lattea stella per stella) [3]
- **Istituzione capofila:** RIKEN (Wako, Giappone) con collaboratori giapponesi, statunitensi ed europei [2]
- **Articolo e stato:** arXiv:2612.04351v1 (preprint del 2 dic 2026; SC26 / finalista al Gordon Bell 2026) [1]

## Dati essenziali

- **Nome del progetto:** PHEASANT [3]
- **Primo autore:** Keiya Hirashima (RIKEN, Giappone) [2]
- **Autori / Rapporto:** 17 autori; RIKEN-iTHEMS-Report-26 [1]
- **Derivazione del codice:** ASURA-FDPS-ML (N-body/SPH + modello surrogato IA) [4]
- **Portabilità GPU:** SYCL (Intel, AMD), CUDA (NVIDIA), ordinamento ad albero HIP, CPU x86 e Arm [2]
- **Sistemi exascale:** Aurora (Argonne, USA), Frontier (OLCF, USA), JUPITER (JSC, DE) [1]
- **Sito del progetto:** pheasant-galaxy.org [3]

## Panoramica del progetto e collaborazione internazionale

PHEASANT, il cui sito ufficiale utilizza lo slogan "Building a Milky Way, Star by Star" (Costruire una Via Lattea, stella per stella), mira a risolvere con continuità le singole stelle all'interno di un modello completo di galassia di massa pari alla Via Lattea, coprendo scale che vanno dall'intero disco (10 kpc × 10 kpc) fino alle regioni di formazione stellare (500 pc × 500 pc) e alle giovani associazioni stellari (100 pc × 100 pc).[3]

Il preprint del 2 dicembre 2026 `arXiv:2612.04351v1` (`RIKEN-iTHEMS-Report-26`, che riporta SC26 come riferimento bibliografico e la dicitura "2026 ACM Gordon Bell Prize Finalist") elenca 17 autori guidati da **Keiya Hirashima** (RIKEN, Wako, Giappone) insieme a collaboratori presso l'**Università di Tokyo** (The University of Tokyo), l'**Università di Kobe** (Kobe University), **Preferred Networks, Inc.**, il **Matsue College**, l'**Università di Tsukuba** (University of Tsukuba), il **Flatiron Institute** (New York, USA) e l'**Università di Barcellona** (Universitat de Barcelona, Spagna), tra gli altri coautori.[1][2] Tutti i dati riportati di seguito sono metriche del preprint dichiarate dagli autori.[1]

## Confronto di scalabilità tra i supercomputer Aurora, Frontier, JUPITER e Fugaku

Anziché legarsi a un unico produttore hardware, il gruppo ha eseguito benchmark a piena scala su tre supercomputer exascale basati su GPU, confrontandoli con il proprio precedente benchmark basato su CPU sul sistema giapponese Fugaku.[2]

| Sistema (Sede / GPU) | Nodi / GPU | Esecuzione massima (Particelle) | Throughput (BP/s) | Rapporto di picco CPU/GPU |
| --- | --- | --- | --- | --- |
| Aurora (USA / Intel PVC) | 10.040 / 60.236 | 4,8 bilioni | 144 BP/s | 6,4% |
| Frontier (USA / AMD MI250X) | 9.477 / 37.908 | 5,4 bilioni | 101 BP/s | 1,9% |
| JUPITER (DE / NVIDIA GH200) | 5.184 / 20.736 | 2,3 bilioni | 135 BP/s | 10,0% |
| Fugaku (JP / CPU Fujitsu A64FX) | 148.900 nodi | ~10 volte inferiore alle nuove esecuzioni | 15 BP/s | Solo CPU |

Su Aurora, il kernel di interazione gravitazionale ha raggiunto **976 PFLOP/s in FP32**; il throughput complessivo di particelle è risultato circa tre volte superiore a una precedente simulazione N-body/SPH allo stato dell'arte e quasi dieci volte superiore al benchmark del team da 1,5 × 10^10 particelle/secondo su Fugaku.[1][2] L'articolo rileva che Frontier ha raggiunto il maggior numero assoluto di particelle (**5,4 bilioni**, ottenendo una risoluzione di 0,22 masse solari) poiché la capacità di memoria dell'host limita le particelle per nodo, e la maggiore memoria host di Frontier insieme al minor numero di processi MPI ha lasciato un margine più ampio rispetto ad Aurora.[2][3]

## Progettazione indipendente dall'architettura e modellazione surrogata tramite IA

PHEASANT estende la precedente base di codice degli autori **`ASURA-FDPS-ML`** (`arXiv:2410.23346`), che suddivide i processi MPI nei gruppi Main e Pool e ha introdotto un modello surrogato basato su IA per il feedback delle supernove su brevi scale temporali, riducendo il costo computazionale di circa il 75% in tale studio del 2024.[2][4]

Per rimanere **indipendente dall'architettura** (architecture-agnostic, ossia portabile tra diversi produttori hardware senza riscrivere il motore fisico), il codice implementa i kernel gravitazionali e di interazione sia in **SYCL** (destinato a GPU Intel e AMD) sia in **CUDA** (destinato a GPU NVIDIA), oltre a percorsi ottimizzati per CPU **x86 e Arm** dedicati alle interazioni idrodinamiche.[2][3] Per la costruzione distribuita dell'albero sui sistemi AMD, il gruppo ha accelerato l'ordinamento di Morton e il riordino delle particelle utilizzando HIP, hipCUB e rocPRIM.[2]

## Contesto astrofisico e visualizzazioni

Il preprint colloca la modellazione della Via Lattea stella per stella accanto alle osservazioni galattiche multifrequenza come la panoramica tridimensionale della Zona Molecolare Centrale (Central Molecular Zone, CMZ; `arXiv:2410.17334`), ai framework astrofisici nativi per GPU come Shamrock (`arXiv:2503.09713`) e alle simulazioni idrodinamiche cosmologiche da migliaia di miliardi di particelle (`arXiv:2510.03557`).[5][6][7] Il sito ufficiale `pheasant-galaxy.org` ospita descrizioni del progetto e filmati di visualizzazione derivati dalle simulazioni di PHEASANT.[3]

## Dettagli non confermati

Sebbene `arXiv:2612.04351v1` riporti l'indicazione `2026 ACM Gordon Bell Prize Finalist` ed elenchi un riferimento a SC26 (`10.1109/SC51908.2026.00007`), le fonti citate non specificano se l'articolo abbia vinto il Gordon Bell Prize, né contengono riproduzioni indipendenti dei benchmark da parte di terzi o calendari di pubblicazione per i dataset grezzi completi delle simulazioni da 5,4 bilioni di particelle.[1][2][3]

## Domande frequenti

### Quante particelle in più simula PHEASANT rispetto ai precedenti modelli della Via Lattea?

La sua esecuzione più estesa ha raggiunto 5,4 bilioni di particelle con una risoluzione di 0,22 masse solari, circa 10.000 volte più particelle rispetto alle precedenti simulazioni della Via Lattea allo stato dell'arte secondo gli autori. [1][2]

### Quale supercomputer ha eseguito 5,4 bilioni di particelle rispetto a 144 miliardi di particelle al secondo?

OLCF Frontier (37.908 GPU AMD) ha gestito il maggior numero di particelle, pari a 5,4 bilioni (101 miliardi di particelle/s). Aurora (60.236 GPU Intel) ha ottenuto il throughput più elevato con 144 miliardi di particelle/s su 4,8 bilioni di particelle, mentre JSC JUPITER (20.736 GPU NVIDIA) ha raggiunto 135 miliardi di particelle/s con 2,3 bilioni di particelle. [2]

### In che modo il modello surrogato IA accelera il feedback delle supernove?

Invece di integrare direttamente a ogni passo costose simulazioni di esplosioni di supernova su brevi scale temporali, PHEASANT si basa su ASURA-FDPS-ML, che impiega un modello surrogato addestrato per approssimare il feedback delle supernove, riducendo il costo computazionale di circa il 75% nello studio del 2024. [3][4]

### Che cosa significa indipendente dall'architettura in PHEASANT?

Significa che il framework di simulazione funziona in modo efficiente su GPU e CPU di diversi produttori senza essere vincolato all'ecosistema di un singolo fornitore, combinando SYCL, CUDA, librerie di ordinamento HIP e kernel ottimizzati per CPU x86 e Arm. [2][3]

### Dove è possibile consultare le visualizzazioni e i dettagli tecnici di PHEASANT?

Le visualizzazioni e le sintesi del progetto sono ospitate sul sito ufficiale pheasant-galaxy.org, mentre la metodologia tecnica completa e le tabelle dei benchmark figurano nel preprint ad accesso aperto su arXiv arXiv:2612.04351v1. [2][3]

## Frasi citabili

- Le simulazioni dichiarate dagli autori in arXiv:2612.04351v1 hanno raggiunto 5,4 bilioni di particelle a 101 BP/s su Frontier (37.908 GPU), 4,8 bilioni di particelle a 144 BP/s su Aurora (60.236 GPU) e 2,3 bilioni di particelle a 135 BP/s su JUPITER (20.736 GPU). [2]
- Su Aurora, il kernel gravitazionale in FP32 ha raggiunto 976 PFLOP/s, segnando un aumento di throughput di quasi 10 volte rispetto al precedente benchmark del gruppo da 15 BP/s su Fugaku. [1][2]
- PHEASANT utilizza SYCL, CUDA, ordinamento ad albero tramite HIP/hipCUB/rocPRIM e idrodinamica su CPU x86/Arm per operare su supercomputer con GPU Intel, AMD e NVIDIA. [2][3]
- Il modello surrogato alla base di ASURA-FDPS-ML ha ridotto il costo computazionale del feedback delle supernove di circa il 75% nel preprint del gruppo del 2024 (arXiv:2410.23346). [4]

## Cronologia

- 2024-10: Hirashima et al. pubblicano arXiv:2410.23346 introducendo la modellazione surrogata ASURA-FDPS-ML per il feedback delle supernove (riduzione dei costi di circa il 75%). [4]
- 2025-03: Viene pubblicato il preprint sul framework SPH per GPU in SYCL Shamrock (arXiv:2503.09713) nel più ampio contesto dell'astrofisica exascale. [6]
- 2025-10: Il preprint sull'idrodinamica cosmologica da migliaia di miliardi di particelle (arXiv:2510.03557) fornisce un benchmark di riferimento. [7]
- 2026-12-02: Il gruppo guidato dal RIKEN pubblica arXiv:2612.04351v1 presentando le simulazioni di PHEASANT fino a 5,4 bilioni di particelle (Frontier) e 144 BP/s (Aurora). [1][2]

## Fonti

1. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (arXiv:2612.04351). arXiv. pubblicato 2026-12-02. https://arxiv.org/abs/2612.04351 (verificato 2026-12-26; tier 2: academic or news)
2. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (HTML v1). arXiv. pubblicato 2026-12-02. https://arxiv.org/html/2612.04351v1 (verificato 2026-12-26; tier 2: academic or news)
3. PHEASANT: Building a Milky Way, Star by Star. PHEASANT Collaboration. https://pheasant-galaxy.org/ (verificato 2026-12-26; tier 3: official site)
4. ASURA-FDPS-ML: Star-by-star Galaxy Simulations Accelerated by Surrogate Modeling for Supernova Feedback (arXiv:2410.23346). arXiv. pubblicato 2024-10. https://arxiv.org/abs/2410.23346 (verificato 2026-12-26; tier 2: academic or news)
5. 3-D CMZ I: Central Molecular Zone Overview (arXiv:2410.17334). arXiv. pubblicato 2024-10. https://arxiv.org/abs/2410.17334 (verificato 2026-12-26; tier 2: academic or news)
6. The Shamrock code: I - Smoothed Particle Hydrodynamics on GPUs (arXiv:2503.09713). arXiv. pubblicato 2025-03. https://arxiv.org/abs/2503.09713 (verificato 2026-12-26; tier 2: academic or news)
7. Cosmological Hydrodynamics at Exascale: A Trillion-Particle Leap in Capability (arXiv:2510.03557). arXiv. pubblicato 2025-10. https://arxiv.org/abs/2510.03557 (verificato 2026-12-26; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Simulazione galattica PHEASANT." Versione 0f0a7fcf, 2026-12-26. https://mimirwiki.com/it/wiki/pheasant-simulation
---

Canonical page: [https://mimirwiki.com/it/wiki/pheasant-simulation](https://mimirwiki.com/it/wiki/pheasant-simulation)
