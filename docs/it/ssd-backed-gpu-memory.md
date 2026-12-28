---
title: "Memoria GPU supportata da SSD"
subtitle: "Come i server di intelligenza artificiale permettono alle GPU di leggere i dati direttamente dagli SSD quando la memoria veloce si esaurisce"
canonical_url: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
language: it
page_class: concept
revision_sha256: 5713d479611999a2914e48f22f1483a1adb7423183affa94d04ff3d31a234a83
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

> Canonical page: [https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory)

# Memoria GPU supportata da SSD

> La memoria GPU supportata da SSD consente alle GPU nei server IA di leggere i dati direttamente dagli SSD quando la memoria veloce (HBM) scarseggia, senza sostituirla. Il software NVIDIA SCADA permette alla GPU di prelevare solo i dati necessari, 512 byte alla volta, senza inviare ogni richiesta attraverso la CPU. Nel novembre 2026, Kioxia e NVIDIA hanno dimostrato questa soluzione con 144 SSD da circa 1,1 petabyte complessivi. L'unità GP1 di Kioxia, un SSD progettato per questo impiego, è in fase di test presso partner selezionati, mentre i campioni di valutazione del più veloce modello GP2 sono previsti entro la fine del 2027. Non è stata annunciata alcuna data di lancio commerciale.

La memoria GPU supportata da SSD (SSD-backed GPU memory) è un metodo che consente ai processori grafici (GPU) nei server di intelligenza artificiale (IA) di leggere i dati direttamente dalle unità a stato solido (SSD) quando la propria memoria veloce scarseggia. Tale memoria veloce, chiamata memoria ad alta larghezza di banda (HBM, High-Bandwidth Memory), è collocata subito accanto alla GPU. Il metodo non elimina la HBM, ma amplia l'insieme di dati raggiungibili da una GPU. Kioxia e NVIDIA lo hanno dimostrato nel novembre 2026 con un rack server dotato di 144 SSD, per una capacità di circa 1,1 petabyte.

**Noto anche come:** Espansione della memoria GPU tramite SSD, SSD-backed GPU memory, SSD-backed GPU Memory Expansion

## Fatti chiave

- **Ruolo nei server IA:** Estende la memoria GPU utilizzabile tramite SSD; non sostituisce la HBM (al 2026-12-28) [4]
- **Software NVIDIA:** SCADA (Scaled Accelerated Data Access), letture granulari da 512 byte (al 2026-12-28) [2]
- **Dimostrazione rack di novembre 2026:** 144 SSD Kioxia XD8 da 7,68 TB (1.105,92 TB calcolati, circa 1,1 PB) su GB200 NVL72 (al 2026-11-25) [2]
- **Partecipanti a Storage-Next:** Oltre 40 aziende di archiviazione, memorie flash e controller (al 2026-08-19) [7]
- **Tabella di marcia degli SSD dedicati:** Kioxia GP1 è in fase di test con partner selezionati; campioni di valutazione GP2 entro fine 2027 (al 2026-11-27) [4]

## Dati essenziali

- **Concetto:** Memoria GPU supportata da SSD (SSD-backed GPU memory) [2]
- **Memoria principale affiancata:** Memoria ad alta larghezza di banda (HBM, High-Bandwidth Memory) [2]
- **Framework software principale:** NVIDIA SCADA (Scaled Accelerated Data Access) [2]
- **Iniziativa di settore:** NVIDIA Storage-Next (oltre 40 partecipanti ad agosto 2026) (al 2026-08-19) [7]
- **Dimensione del blocco di lettura:** 512 byte (rispetto alle tipiche letture NVMe da 4 KB) [6]
- **Capacità dimostrata a novembre 2026:** 144 SSD da 7,68 TB (circa 1,1 PB grezzi; 1.105,92 TB calcolati) (al 2026-11-25) [2]
- **Esempi di SSD dedicati:** Kioxia GP1 (fino a 10M IOPS), GP2 (>18M IOPS) (al 2026-11-27) [4]
- **Stato commerciale:** Prova di concetto e test con i partner; nessuna data di lancio annunciata (al 2026-12-28) [4]

## Che cos'è la memoria GPU supportata da SSD e perché serve ai server IA

Con la memoria GPU supportata da SSD, un server di intelligenza artificiale conserva grandi set di dati su unità a stato solido (SSD) e le sue GPU leggono direttamente da tali unità le piccole porzioni di cui hanno bisogno.[1][2] I moderni acceleratori IA si affidano alla **memoria ad alta larghezza di banda (HBM)**, chip di memoria molto veloci impilati subito accanto alla GPU come quelli di nuova generazione [HBM4E](https://mimirwiki.com/it/wiki/hbm4e), mentre i server più grandi archiviano terabyte di dati in memorie più lente basate su [memorie flash 3D NAND](https://mimirwiki.com/it/wiki/3d-nand-flash).[2][4]

Poiché i modelli di IA elaborano input più lunghi ed eseguono ricerche su enormi basi di conoscenza, i set di dati superano spesso la capacità della sola HBM o della DRAM di sistema.[2][7] Operare unicamente all'interno della HBM costringe il software a suddividere i carichi di lavoro in blocchi più piccoli e a spostare ripetutamente i dati avanti e indietro tra la memoria veloce e l'archiviazione più lenta.[2] Secondo TrendForce, che cita il Nikkei, la memoria GPU supportata da SSD consente agli SSD di farsi carico di parte del fabbisogno di capacità senza eliminare la HBM, poiché quest'ultima rimane molto più veloce delle memorie flash.[4]

## Come funziona NVIDIA SCADA rispetto a GPUDirect Storage

I server tradizionali instradano le richieste di archiviazione provenienti dalla GPU attraverso il processore centrale (CPU), il file system del sistema operativo e la memoria della CPU prima di raggiungere un SSD.[7][8] [NVIDIA](https://mimirwiki.com/it/wiki/nvidia) adotta due approcci software correlati per accorciare questo percorso: **GPUDirect Storage (GDS)** e **SCADA (Scaled Accelerated Data Access)**, presentato ufficialmente alla conferenza Future of Memory and Storage (FMS 2026) nell'agosto 2026 insieme alla pubblicazione open source di `cuFile`.[7][8]

| Caratteristica | GPUDirect Storage (GDS) | NVIDIA SCADA | Fonte |
| --- | --- | --- | --- |
| Percorso dei dati | Percorso di accesso diretto alla memoria tra archiviazione e memoria GPU, evitando un buffer intermedio nella CPU | Consente alla GPU di avviare e gestire direttamente le letture dall'archiviazione senza inviare ogni richiesta attraverso CPU e file system | [7][8] |
| Granularità di lettura | Trasferimenti I/O standard a livello di file e blocchi | Letture granulari da 512 byte affinché le GPU prelevino solo le porzioni necessarie | [2][6][8] |
| Obiettivo principale | Alleviare i colli di bottiglia della larghezza di banda e ridurre il carico sulla CPU durante i trasferimenti dall'archiviazione | Consentire alle GPU di accedere ai dati residenti su SSD con elevate velocità di lettura casuale come memoria estesa | [2][7][8] |

La lettura in unità da **512 byte** è rilevante perché i comuni SSD NVMe per data center leggono solitamente in blocchi da 4 kilobyte, sprecando larghezza di banda del bus quando un'operazione di IA richiede solo una minuscola consultazione.[6] In occasione di FMS 2026, Micron ha mostrato SCADA collegando 44 SSD Micron 9650 PCIe 6.0 (PCIe è il canale dati ad alta velocità interno a un server) a tre GPU NVIDIA H100 tramite tre switch Broadcom, raggiungendo circa 230 milioni di **IOPS** (operazioni di input/output al secondo, misura di quante piccole letture un'unità gestisce al secondo) in lettura casuale da 512 byte su un singolo server.[7]

## Dimostrazione su scala rack di Kioxia e NVIDIA del novembre 2026

Il 25 e 26 novembre 2026, Kioxia e NVIDIA hanno annunciato una dimostrazione di prova di concetto su scala rack che combinava il software NVIDIA SCADA con gli SSD NVMe Kioxia Serie XD8 su un rack **NVIDIA GB200 NVL72** (che collega 36 CPU Grace e 72 GPU Blackwell attraverso 18 nodi server).[1][2][3]

| Elemento | Specifica della dimostrazione | Fonte |
| --- | --- | --- |
| Piattaforma server | Rack NVIDIA GB200 NVL72 (18 nodi server, 72 GPU Blackwell) | [2][3] |
| Hardware SSD | 144 SSD NVMe E1.S Kioxia Serie XD8 da 7,68 TB (8 per nodo) | [2] |
| Capacità grezza SSD (rack) | Circa 1,1 PB annunciati (1.105,92 TB calcolati da 144 x 7,68 TB) | [2] |
| Capacità grezza SSD (per nodo) | Annunciata come quasi 60 TB (61,44 TB calcolati da 8 x 7,68 TB) | [2] |
| Software e unità di accesso | Software NVIDIA SCADA, letture da 512 byte | [2] |
| Scala obiettivo mostrata | Potenziale per supportare 2.000 miliardi di vettori da 512 byte sull'intera architettura | [1][2] |

Entrambe le aziende hanno descritto il lavoro come una dimostrazione di prova di concetto volta a illustrarne il potenziale tecnico, dichiarando di essere ancora impegnate a valutare la fattibilità tecnica e le prestazioni di SCADA e dell'architettura Storage-Next.[1][2] Il dato di 2.000 miliardi di vettori rappresenta una scala di capacità che l'architettura potrebbe supportare e non un benchmark completato sulla velocità di interrogazione; inoltre TrendForce ha osservato che Kioxia non aveva pubblicato la capacità utilizzabile per singola GPU, la latenza di ricerca, le metriche di throughput né un calendario di rilascio commerciale.[2][4]

## Carichi di lavoro IA adatti alla memoria GPU supportata da SSD

La memoria GPU supportata da SSD è rivolta ai carichi di lavoro di inferenza IA ad alta intensità di dati che generano un numero enorme di piccole consultazioni casuali su set di dati troppo grandi per la sola HBM.[2][6][7]

- **Database vettoriali**: i sistemi di ricerca IA memorizzano i significati di testi o immagini sotto forma di **vettori** (elenchi di numeri) e recuperano gli elementi corrispondenti durante la generazione aumentata dal recupero (RAG, retrieval-augmented generation); Kioxia e NVIDIA hanno indicato i database da migliaia di miliardi di vettori come obiettivo primario.[1][2][7]
- **Reti neurali a grafo (GNN)**: i modelli di IA che analizzano relazioni rappresentate come nodi e linee interconnessi richiedono l'attraversamento di grandi set di dati collegati che possono superare la memoria della GPU.[1][2]
- **KV cache per contesti lunghi e IA agentica**: durante una conversazione, un modello di IA conserva valori di calcolo intermedi chiamati **cache chiave-valore (KV cache)** per non dover ricalcolare le parole precedenti; man mano che le finestre di contesto crescono fino a milioni di token e molti agenti IA operano contemporaneamente, la KV cache trabocca dalla HBM e dalla DRAM verso livelli flash ad alta resistenza come Context Memory Storage (CMX) di NVIDIA e gli SSD CM9 di Kioxia.[5][6][7]

## Iniziativa Storage-Next e SSD dedicati all'accesso da GPU

Per realizzare unità ottimizzate per piccole letture avviate dalla GPU anziché per l'archiviazione server convenzionale, NVIDIA guida la collaborazione **Storage-Next**, che ad agosto 2026 contava più di 40 produttori di sistemi di archiviazione, memorie flash e controller, tra cui DDN, Kioxia e Micron.[5][7] Gli sviluppi correlati di Kioxia nel campo degli SSD enterprise sono trattati anche nella voce [Kioxia Leo SSD](https://mimirwiki.com/it/wiki/kioxia-leo-ssd).

- **Annuncio della Serie GP di Kioxia (16 marzo 2026)**: Kioxia ha annunciato la propria Serie GP Super High IOPS basata sulla memoria storage-class XL-FLASH per letture da 512 byte avviate dalla GPU, dichiarando al lancio che i campioni di valutazione avrebbero raggiunto clienti selezionati entro la fine del 2026.[5]
- **GP1 (agosto 2026)**: presentato a FMS 2026 con tecnologia XL-FLASH di seconda generazione e interfaccia PCIe 6.0, il modello GP1 eroga fino a 10 milioni di IOPS in lettura casuale per singolo SSD.[7] Nel novembre 2026 TrendForce ha riferito che Kioxia aveva iniziato a fornire prototipi di GP1 a partner selezionati per test di prova di concetto.[4]
- **GP2 (26 novembre 2026)**: basato su XL-FLASH di terza generazione, il modello GP2 supera i 18 milioni di IOPS in lettura casuale, quasi il doppio rispetto a GP1, con campioni di valutazione previsti per clienti selezionati entro la fine del 2027.[4]
- **Obiettivo per il 2028**: TrendForce ha riferito che Kioxia punta a raggiungere fino a 100 milioni di IOPS in lettura casuale nel 2028 con un SSD Serie GP di prossima generazione che unirà PCIe 7.0, XL-FLASH di terza generazione e un controller migliorato.[4]
- **CM9 per la KV cache**: parallelamente alla Serie GP, Kioxia ha presentato l'SSD PCIe 5.0 CM9 (da 25,6 TB, certificato per 3 scritture complete dell'unità al giorno) destinato all'archiviazione della KV cache, con l'inizio delle consegne dei campioni previsto nel terzo trimestre del 2026.[5][6]

## Domande frequenti

### Che cos'è la memoria GPU supportata da SSD?

È un metodo che permette alle GPU nei server di intelligenza artificiale di leggere i dati direttamente dalle unità a stato solido, in porzioni piccole fino a 512 byte, quando la propria memoria veloce (HBM) è piena. Viene sviluppato per eseguire ricerche in database vettoriali molto grandi, per le reti neurali a grafo e per archiviare la KV cache utilizzata dai modelli di IA durante conversazioni lunghe. [1][2][6]

### La memoria GPU supportata da SSD sostituisce la HBM?

No. La HBM rimane accanto alla GPU e continua a gestire le operazioni più rapide, mentre gli SSD conservano i grandi set di dati che non trovano spazio nella HBM. [2][4]

### Che cos'è NVIDIA SCADA?

NVIDIA SCADA (Scaled Accelerated Data Access) è un framework software introdotto nell'agosto 2026 che consente alle GPU di avviare e gestire direttamente letture granulari da 512 byte dagli SSD NVMe senza instradare ogni richiesta attraverso una CPU e un file system. Pur condividendo lo stesso acronimo, non ha alcun legame con i sistemi di controllo industriale SCADA. [2][7]

### In che cosa differisce NVIDIA SCADA da GPUDirect Storage?

GPUDirect Storage crea un percorso dati diretto tra l'archiviazione e la memoria della GPU affinché i trasferimenti evitino il passaggio temporaneo nella memoria della CPU. SCADA compie un passo ulteriore consentendo alla GPU stessa di avviare e gestire direttamente minuscole letture da 512 byte dall'archiviazione, evitando la gestione di ogni singola richiesta da parte della CPU e del file system. [7][8]

### Che cosa hanno dimostrato Kioxia e NVIDIA con la memoria GPU supportata da SSD?

Nel novembre 2026, Kioxia e NVIDIA hanno mostrato una prova di concetto che abbinava un rack NVIDIA GB200 NVL72 (18 nodi server) a 144 SSD Kioxia XD8 da 7,68 TB (circa 1,1 petabyte grezzi, ovvero 1.105,92 TB calcolati) e al software SCADA. La dimostrazione ha evidenziato il potenziale per supportare 2.000 miliardi di vettori da 512 byte, mentre entrambe le aziende proseguono nella valutazione della fattibilità e delle prestazioni. [1][2][4]

### Quando saranno disponibili gli SSD progettati per la memoria GPU supportata da SSD?

A novembre 2026 Kioxia aveva già iniziato a fornire prototipi del modello GP1 (fino a 10 milioni di IOPS) a partner selezionati per i test, e prevede di consegnare campioni di valutazione del modello GP2 (oltre 18 milioni di IOPS) a clienti selezionati entro la fine del 2027. Per il 2028 è prevista un'unità Serie GP di generazione successiva con obiettivo di 100 milioni di IOPS, mentre non è stata pubblicata alcuna data di commercializzazione su larga scala. [4][5][7]

## Frasi citabili

- La memoria GPU supportata da SSD consente alle GPU dei server IA di leggere i dati direttamente dagli SSD NVMe in incrementi da 512 byte per estendere la capacità effettiva di memoria senza eliminare la HBM. [2][4]
- NVIDIA ha presentato ufficialmente SCADA (Scaled Accelerated Data Access) a FMS 2026 nell'agosto 2026 affinché le GPU possano avviare e gestire direttamente le letture dall'archiviazione senza instradare ogni richiesta attraverso una CPU e un file system. [7]
- In una prova di concetto del novembre 2026, Kioxia e NVIDIA hanno equipaggiato un rack NVIDIA GB200 NVL72 (18 nodi server) con 144 SSD Kioxia XD8 da 7,68 TB, fornendo circa 1,1 PB di capacità grezza (1.105,92 TB calcolati) e mostrando il potenziale per supportare 2.000 miliardi di vettori da 512 byte. [1][2]
- In occasione di FMS 2026, Micron ha eseguito NVIDIA SCADA su 44 SSD Micron 9650 PCIe 6.0 e tre GPU NVIDIA H100 ottenendo circa 230 milioni di IOPS in lettura casuale da 512 byte su un singolo server. [7]
- Ad agosto 2026 l'iniziativa Storage-Next di NVIDIA per gli SSD ad accesso diretto da GPU comprendeva più di 40 aziende di archiviazione, memorie flash e controller. [7]
- Kioxia ha presentato l'SSD PCIe 6.0 GP1 (fino a 10 milioni di IOPS in lettura casuale) nell'agosto 2026 e l'SSD GP2 (oltre 18 milioni di IOPS, con campioni di valutazione previsti entro la fine del 2027) il 26 novembre 2026. [4][7]
- TrendForce ha riferito che Kioxia punta a raggiungere fino a 100 milioni di IOPS in lettura casuale nel 2028 con un SSD Serie GP PCIe 7.0 e che il test su rack di Kioxia e NVIDIA rimane nella fase di validazione tecnica senza metriche di latenza pubblicate né una data di commercializzazione. [4]

## Cronologia

- 2026-03-16: Kioxia annuncia gli SSD Serie GP Super High IOPS per carichi di lavoro IA da 512 byte avviati dalla GPU nell'ambito di NVIDIA Storage-Next, puntando ai primi campioni di valutazione entro la fine del 2026. [5]
- 2026-08: A FMS 2026, NVIDIA presenta SCADA ed espande Storage-Next oltre i 40 partecipanti, Kioxia svela l'SSD GP1 da 10 milioni di IOPS e Micron dimostra circa 230 milioni di IOPS da 512 byte su un singolo server. [7]
- 2026-11-25: Kioxia e NVIDIA annunciano una prova di concetto su rack GB200 NVL72 con 144 SSD XD8 (circa 1,1 PB) che mostra il potenziale per supportare 2.000 miliardi di vettori. [1][2]
- 2026-11-26: Kioxia svela l'SSD GP2 capace di oltre 18 milioni di IOPS in lettura casuale, con campioni di valutazione per clienti selezionati previsti entro la fine del 2027. [4]

## Fonti

1. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA Japan. Kioxia Corporation. pubblicato 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (verificato 2026-12-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA America. Kioxia America. pubblicato 2026-11-25. https://americas.kioxia.com/en-us/business/news/2026/ssd-20261125-1.html (verificato 2026-12-28; tier 3: official site)
3. GB200 NVL72 - NVIDIA. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (verificato 2026-12-28; tier 3: official site)
4. [News] Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. pubblicato 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (verificato 2026-12-28; tier 2: academic or news)
5. KIOXIA Announces New SSD Model Optimized for AI GPU-Initiated Workloads. Kioxia America. pubblicato 2026-03-16. https://americas.kioxia.com/en-us/business/news/2026/ssd-20260316-1.html (verificato 2026-12-28; tier 3: official site)
6. KIOXIA GP Series and CM9 Launched for the Era of Agentic AI Storage - ServeTheHome. ServeTheHome. pubblicato 2026-03-18. https://www.servethehome.com/kioxia-gp-series-and-cm9-launched-for-the-era-of-agentic-ai-storage/ (verificato 2026-12-28; tier 2: academic or news)
7. FMS 2026: AI Moving Boundaries Between Memory & Storage - NAND Research. NAND Research. pubblicato 2026-08-19. https://nand-research.com/fms-2026-ai-moving-boundaries-between-memory-storage/ (verificato 2026-12-28; tier 2: academic or news)
8. Overview Guide - GPUDirect Storage Overview Guide. NVIDIA. pubblicato 2026-11-17. https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html (verificato 2026-12-28; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Memoria GPU supportata da SSD." Versione 5713d479, 2026-12-28. https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
---

Canonical page: [https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory)
