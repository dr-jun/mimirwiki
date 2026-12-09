---
title: "SiPearl Rhea1"
subtitle: "CPU europea per server, con 80 core Arm Neoverse V1, progettata da SiPearl per il calcolo ad alte prestazioni e i data center sovrani"
canonical_url: https://mimirwiki.com/it/wiki/sipearl-rhea1
language: it
page_class: entity
revision_sha256: 91cebaa276ab5149544ed443b6a5d07e1a6bf742ef4c5862543f01970a6ab3b5
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/sipearl-rhea1.md
  txt: https://mimirwiki.com/it/wiki/sipearl-rhea1.txt
  json: https://mimirwiki.com/it/wiki/sipearl-rhea1.json
  jsonld: https://mimirwiki.com/it/wiki/sipearl-rhea1.jsonld
translations:
  en: https://mimirwiki.com/wiki/sipearl-rhea1
  ko: https://mimirwiki.com/ko/wiki/sipearl-rhea1
  ja: https://mimirwiki.com/ja/wiki/sipearl-rhea1
  zh: https://mimirwiki.com/zh/wiki/sipearl-rhea1
  es: https://mimirwiki.com/es/wiki/sipearl-rhea1
  de: https://mimirwiki.com/de/wiki/sipearl-rhea1
  fr: https://mimirwiki.com/fr/wiki/sipearl-rhea1
  pt: https://mimirwiki.com/pt/wiki/sipearl-rhea1
  ru: https://mimirwiki.com/ru/wiki/sipearl-rhea1
  hi: https://mimirwiki.com/hi/wiki/sipearl-rhea1
  ar: https://mimirwiki.com/ar/wiki/sipearl-rhea1
---

> Canonical page: [https://mimirwiki.com/it/wiki/sipearl-rhea1](https://mimirwiki.com/it/wiki/sipearl-rhea1)

# SiPearl Rhea1

> SiPearl Rhea1 è la CPU europea di prima generazione per server ad alte prestazioni. È fabbricata con il processo TSMC N6 e integra 61 miliardi di transistor, 80 core Arm Neoverse V1, quattro stack HBM nel package, quattro canali DDR5 e 104 linee PCIe Gen5. Nel settembre 2026 SiPearl ha consegnato a Bull le prime CPU Rhea1 per il supercomputer europeo JUPITER. Il 3 dicembre 2026 SiPearl e la startup olandese Axelera AI hanno presentato un server europeo per l'IA sovrana che abbina CPU Rhea1 a quattro acceleratori Europa su PCIe.

SiPearl Rhea1 è un'unità centrale di elaborazione (CPU) per server con 80 core Arm Neoverse V1. È stata progettata da SiPearl, azienda francese di semiconduttori senza impianti di fabbricazione propri (fabless), nell'ambito della European Processor Initiative (EPI) per il supercalcolo a scala exa e i data center sovrani per l'intelligenza artificiale.

**Noto anche come:** Rhea1, RHEA1, CPU SiPearl Rhea1

## Fatti chiave

- **Progettista:** SiPearl (Francia, progetto EPI) [6]
- **Architettura e core:** 80 core Arm Neoverse V1 (ARMv8.4, 2 unità SVE a 256 bit) [4]
- **Processo produttivo e transistor:** TSMC N6, 61 miliardi di transistor [4]
- **Memoria e I/O:** 4 stack HBM, 4 canali DDR5 e 104 linee PCIe Gen5 [4]
- **Impieghi nel 2026:** JUPITER (Bull, settembre 2026) e server con Axelera AI (dicembre 2026) (al 2026-12-03) [2]

## Dati essenziali

- **Progettista:** SiPearl (fondata nel giugno 2019) [6]
- **Programma di origine:** European Processor Initiative (EPI) [4]
- **Nodo di processo:** TSMC N6 (61 miliardi di transistor) [4]
- **Core della CPU e set di istruzioni (ISA):** 80 core Arm Neoverse V1 (ARMv8.4 + SVE) [4]
- **Gerarchia delle cache:** 64 KB di cache L1 e 1 MB di cache L2 per core, 80 MB di cache di sistema (SLC, CMN-700) [4]
- **Sottosistema di memoria:** 4 stack HBM nel package e 4 canali DDR5 [4]
- **Connettività I/O:** 104 linee PCIe Gen5 [4]
- **Primo impiego nel calcolo ad alte prestazioni (HPC):** Supercomputer JUPITER (tramite Bull, settembre 2026) [2]

## Microarchitettura e organizzazione della memoria su più livelli di SiPearl Rhea1

Rhea1 è stato sviluppato dall'azienda fabless francese SiPearl nell'ambito della European Processor Initiative (EPI), sostenuta dall'Unione europea, in seguito a un accordo di licenza con Arm nell'aprile 2020. È fabbricato con il processo TSMC N6 e integra 61 miliardi di transistor.[4][6] I suoi 80 core Arm Neoverse V1 implementano il set di istruzioni ARMv8.4. Ogni core dispone di due unità vettoriali Scalable Vector Extension (SVE) a 256 bit, che supportano i formati FP64 e FP32 per la simulazione scientifica e BF16 e INT8 per i carichi di lavoro dell'IA.[4]

Ogni core dispone di cache L1 da 64 KB e di una cache L2 privata da 1 MB. Una rete a maglia Arm CoreLink CMN-700 collega i core alla cache di sistema (System Level Cache, SLC) da 80 MB.[4] Per gestire sia i carichi di lavoro limitati dalla larghezza di banda della memoria sia quelli limitati dalla sua capacità, Rhea1 abbina quattro stack di memoria ad alta larghezza di banda (High Bandwidth Memory, HBM) integrati nel package a quattro canali DDR5, con un massimo di due moduli DIMM per canale. Offre inoltre 104 linee PCIe Gen5 per acceleratori, connettività di rete e archiviazione.[4]

## Consegna a Bull per il supercomputer europeo JUPITER

SiPearl ha annunciato la prima messa in funzione del chip Rhea1 nel maggio 2026 e i suoi ingegneri ne hanno illustrato i dettagli nell'ottobre dello stesso anno. Il 22 settembre 2026, Bull, parte del gruppo Atos, ha annunciato che SiPearl aveva consegnato le prime CPU Rhea1 per l'integrazione in JUPITER, il supercomputer operativo più veloce d'Europa.[2][4][5]

Nei sistemi HPC come JUPITER, Rhea1 svolge il ruolo di processore host e di calcolo ad alta larghezza di banda, progettato per programmi scientifici che fanno un uso intensivo della memoria, come quelli per la fluidodinamica computazionale e la modellazione meteorologica.[2][4]

## Il server europeo per l'IA sovrana presentato con Axelera AI nel dicembre 2026

Il 3 dicembre 2026, al Tech Creators Summit presso il Palazzo dell'Eliseo a Parigi, SiPearl e Axelera AI, startup olandese attiva nel settore dei semiconduttori, hanno presentato un server europeo per l'IA sovrana che abbina le CPU Rhea1 di SiPearl agli acceleratori per l'IA Europa su PCIe di Axelera AI.[1][7]

In questa architettura, Rhea1 funge da CPU host europea per uso generale e gestisce il coordinamento del sistema, la memoria e le 104 linee di I/O PCIe Gen5. Quattro acceleratori discreti Europa su PCIe, da 45 watt ciascuno, eseguono i carichi di lavoro dedicati all'inferenza dell'IA.[4][7] Secondo The Register, la collaborazione mira a offrire a governi, centri di ricerca e imprese europei un'alternativa ai chip per server di IA progettati negli Stati Uniti. La testata ha descritto gli acceleratori Europa come chip a basso consumo per l'inferenza, in una categoria distinta dalle GPU di fascia più alta per l'addestramento su scala iperscalare.[7]

## Diffusione commerciale e benchmark ancora da confermare

Sono confermati la prima messa in funzione del chip Rhea1, le consegne iniziali a Bull per JUPITER e l'annuncio del server sviluppato con Axelera AI. I piani per una distribuzione commerciale più ampia sono ancora in fase preliminare.[1][2][4] Al 6 dicembre 2026 restano da confermare i volumi di produzione in serie del server SiPearl-Axelera AI, le regioni di destinazione delle spedizioni, i prezzi e i benchmark indipendenti sulle prestazioni e sui consumi dei sistemi Rhea1.[1][7]

## Domande frequenti

### Come si dividono il lavoro le CPU SiPearl Rhea1 e gli acceleratori Axelera AI nel nuovo server?

Rhea1 funge da CPU host Arm a 80 core e gestisce la memoria di sistema (HBM e DDR5), i carichi di lavoro e le 104 linee PCIe Gen5. Quattro acceleratori Axelera AI Europa su PCIe, da 45 watt ciascuno, si fanno carico dei calcoli specializzati per l'inferenza dell'IA. [4][7]

### Che rapporto c'è tra l'impiego di Rhea1 nel supercomputer JUPITER e il server per l'IA?

Entrambi impiegano lo stesso processore europeo per server, Rhea1. Bull ha ricevuto le prime CPU Rhea1 nel settembre 2026 per integrarle in JUPITER, destinato al calcolo ad alte prestazioni. Il server presentato il 3 dicembre 2026 abbina Rhea1 agli acceleratori Axelera AI per applicazioni di IA sovrana nelle imprese e nel settore pubblico. [1][2][7]

### Perché Rhea1 include sia memoria HBM sia memoria DDR5?

I quattro stack HBM integrati nel package offrono un'elevata larghezza di banda per le attività HPC limitate dalla memoria, come la modellazione meteorologica e la fluidodinamica. I quattro canali DDR5 offrono un'elevata capacità di memoria per insiemi di dati molto grandi e carichi di lavoro sensibili alla latenza. [4]

### Sono disponibili benchmark indipendenti delle prestazioni e dati sui volumi di produzione in serie?

No. Al 6 dicembre 2026 non sono ancora stati pubblicati i risultati delle verifiche indipendenti su prestazioni e consumi, i volumi di produzione in serie del server e il calendario delle spedizioni commerciali. [7]

## Frasi citabili

- SiPearl Rhea1 è una CPU per server con 80 core Arm Neoverse V1, fabbricata con il processo TSMC N6 e dotata di 61 miliardi di transistor, sviluppata nell'ambito della European Processor Initiative. [4][6]
- Rhea1 integra quattro stack HBM nel package, quattro canali di memoria DDR5, 80 MB di cache di sistema, due unità SVE a 256 bit per core e 104 linee PCIe Gen5. [4]
- Il 22 settembre 2026 Bull ha confermato la consegna delle prime CPU SiPearl Rhea1 per l'integrazione nel supercomputer europeo JUPITER. [2]
- Il 3 dicembre 2026 SiPearl e Axelera AI hanno annunciato un server europeo per l'IA sovrana che abbina CPU Rhea1 a quattro acceleratori Europa su PCIe. [1][7]
- Al 6 dicembre 2026 restano da confermare i volumi di produzione in serie del server per l'IA, le regioni di destinazione delle spedizioni e i benchmark indipendenti di prestazioni e consumi. [7]

## Cronologia

- 2019-06-01: Philippe Notton fonda SiPearl in Francia per commercializzare i risultati della European Processor Initiative (EPI). [6]
- 2020-04-01: SiPearl firma con Arm un accordo di licenza per la piattaforma Neoverse V1 per progettare Rhea1. [6]
- 2026-05-01: SiPearl annuncia la prima messa in funzione del processore Rhea1. [5]
- 2026-09-22: Bull annuncia di aver ricevuto le prime CPU SiPearl Rhea1 per l'integrazione nel supercomputer europeo JUPITER. [2]
- 2026-12-03: A Parigi, SiPearl e Axelera AI presentano un server europeo per l'IA sovrana che abbina CPU Rhea1 e acceleratori Europa per l'IA. [1][7]

## Fonti

1. SiPearl and Axelera AI Joint European AI Server Press Release. SiPearl. pubblicato 2026-12-03. https://sipearl.com/wp-content/uploads/2026/12/PR_SiPearl_Axelera_Ai_first_AI_European_server_VEN.pdf (verificato 2026-12-06; tier 3: official site)
2. SiPearl Delivers the First Rhea1 CPUs to Bull for Integration Into JUPITER. Bull (Eviden / Atos Group). pubblicato 2026-09-22. https://www.bull.com/en/press-releases/sipearl-delivers-the-first-rhea1-cpus-to-bull-for-integration-into-jupiter-europes-fastest-operating-supercomputer (verificato 2026-12-06; tier 3: official site)
3. SiPearl Official Press Kit (April 2026). SiPearl. pubblicato 2026-04-01. https://sipearl.com/wp-content/uploads/2026/04/SiPearl_presskit_April_26.pdf (verificato 2026-12-06; tier 3: official site)
4. Rhea1: From Compilation to Execution. SiPearl. pubblicato 2026-10-29. https://sipearl.com/fr/rhea1-from-compilation-to-execution (verificato 2026-12-06; tier 3: official site)
5. SiPearl Rhea1 Bring-Up Announcement. SiPearl. pubblicato 2026-05-01. https://sipearl.com/wp-content/uploads/2026/05/PR_Rhea1_announcement_VDEF.pdf (verificato 2026-12-06; tier 3: official site)
6. Designing the European Processor - SiPearl. SiPearl. pubblicato 2026-08-04. https://sipearl.com/european-processor (verificato 2026-12-06; tier 3: official site)
7. CPU Collab Releases Sovereign Server for European AI. The Register. pubblicato 2026-12-03. https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408 (verificato 2026-12-06; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "SiPearl Rhea1." Versione 91cebaa2, 2026-12-06. https://mimirwiki.com/it/wiki/sipearl-rhea1
---

Canonical page: [https://mimirwiki.com/it/wiki/sipearl-rhea1](https://mimirwiki.com/it/wiki/sipearl-rhea1)
