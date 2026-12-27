---
title: "Intel GPU D270 (Crescent Island)"
subtitle: "GPU per data center Xe3P di Intel realizzata come scheda PCIe da 350 W raffreddata ad aria per l'inferenza IA"
canonical_url: https://mimirwiki.com/it/wiki/intel-gpu-d270
language: it
page_class: entity
revision_sha256: a61194db9296bd65a6a2b56e660b58c391dfb4e594d63d662d7ebd4264c7ac01
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/intel-gpu-d270.md
  txt: https://mimirwiki.com/it/wiki/intel-gpu-d270.txt
  json: https://mimirwiki.com/it/wiki/intel-gpu-d270.json
  jsonld: https://mimirwiki.com/it/wiki/intel-gpu-d270.jsonld
translations:
  en: https://mimirwiki.com/wiki/intel-gpu-d270
  ko: https://mimirwiki.com/ko/wiki/intel-gpu-d270
  ja: https://mimirwiki.com/ja/wiki/intel-gpu-d270
  zh: https://mimirwiki.com/zh/wiki/intel-gpu-d270
  es: https://mimirwiki.com/es/wiki/intel-gpu-d270
  de: https://mimirwiki.com/de/wiki/intel-gpu-d270
  fr: https://mimirwiki.com/fr/wiki/intel-gpu-d270
  pt: https://mimirwiki.com/pt/wiki/intel-gpu-d270
  ru: https://mimirwiki.com/ru/wiki/intel-gpu-d270
  hi: https://mimirwiki.com/hi/wiki/intel-gpu-d270
  ar: https://mimirwiki.com/ar/wiki/intel-gpu-d270
---

> Canonical page: [https://mimirwiki.com/it/wiki/intel-gpu-d270](https://mimirwiki.com/it/wiki/intel-gpu-d270)

# Intel GPU D270 (Crescent Island)

> L'Intel GPU D270 guida la famiglia per l'inferenza GPU D-Series di Intel, presentata originariamente come Crescent Island il 14 ottobre 2025 e denominata ufficialmente all'OCP Global Summit il 12 ottobre 2026. Integra 32 core Xe3P (256 motori vettoriali e 256 XMX), fino a 1,3 PFLOPS di calcolo FP8 di picco e un profilo termico da 350 W raffreddato ad aria su PCIe 5.0 x16. La scheda Intel offre 160 GB di memoria LPDDR5X, mentre i partner ODM arrivano fino a 480 GB. Il campionamento per i clienti è iniziato nell'ottobre 2026 (obiettivo seconda metà 2026), con disponibilità su larga scala prevista nel 2027 e prezzi non divulgati. Nelle prime misurazioni ingegneristiche interne su una scheda di pre-produzione il 12 dicembre 2026 (Qwen4-35B-A3B, MXFP4, TP1), sia vLLM che SGLang hanno sfiorato i 1.000 token/s in output sotto gli 8 ms di TPOT medio e superato i 2.000 token/s sotto i 30 ms.

L'Intel GPU D270 (precedentemente nota con il nome in codice Crescent Island) è un'unità di elaborazione grafica per data center sviluppata da Intel per l'inferenza dell'intelligenza artificiale piuttosto che per la grafica 3D. Basata sulla microarchitettura Xe3P come scheda PCIe 5.0 x16 da 350 W raffreddata ad aria, è dotata di 160 GB di memoria LPDDR5X nella versione prodotta da Intel e fino a 480 GB nelle configurazioni dei partner/ODM.

**Noto anche come:** Crescent Island, Intel GPU D-Series, D270

## Fatti chiave

- **Architettura:** Intel Xe3P (32 core: 256 motori vettoriali, 256 XMX) [4]
- **Configurazione di memoria:** 160 GB LPDDR5X (scheda Intel); fino a 480 GB (partner ODM) [4]
- **Fattore di forma / TDP:** Scheda PCIe 5.0 x16 da 350 W raffreddata ad aria [4]
- **Campionamento / Disponibilità:** Campionamento avviato a ott. 2026 (H2 2026); disponibilità estesa prevista nel 2027 [4]
- **Prezzi / Test di terze parti:** Prezzi e benchmark indipendenti non divulgati a dic. 2026 [4]

## Dati essenziali

- **Nome prodotto:** Intel GPU D270 (GPU D-Series) [4]
- **Nome in codice:** Crescent Island [2]
- **Produttore:** Intel Corporation [2]
- **Microarchitettura:** Xe3P (incentrata sull'inferenza, senza blocchi 3D/RT/display) [4]
- **Specifiche di calcolo (Intel):** 32 core Xe3P, 32 MB L2, 1,3 PFLOPS FP8 di picco, FP4-FP64 [4]
- **Memoria:** 160 GB LPDDR5X (scheda Intel); fino a 480 GB (schede ODM/partner) [4]
- **Larghezza di banda dichiarata (Intel):** 1,5 TB/s [4]
- **Profilo termico / Bus:** 350 W raffreddata ad aria, PCIe 5.0 x16 [4]
- **Blocco multimediale:** 4 encoder e 4 decoder [4]
- **Campionamento clienti:** Avviato a ottobre 2026 (obiettivo H2 2026) [4]

## Cronologia degli annunci e posizionamento esclusivo per l'inferenza

Intel ha svelato la GPU per data center con nome in codice Crescent Island il 14 ottobre 2025 in occasione dell'OCP Global Summit, posizionandola come un acceleratore di inferenza ottimizzato per consumi e costi destinato a server aziendali standard raffreddati ad aria.[2][5] Al Computex 2026 di giugno, la stampa di settore ha messo in risalto il design PCIe da 350 W raffreddato ad aria di Intel e le configurazioni dei partner fino a 480 GB di memoria LPDDR5X.[6] Nell'agosto 2026, durante la conferenza Hot Chips 2026, gli architetti di Intel hanno illustrato nel dettaglio l'orientamento di Crescent Island verso l'efficienza espressa in token per watt, l'elevata capacità di memoria e il software aperto per l'inferenza di IA agentica (agentic AI).[3]

Il 12 ottobre 2026, all'OCP Global Summit, Intel ha assegnato ufficialmente alla famiglia il nome commerciale Intel GPU D-Series, guidata dal modello D270, confermando l'avvio della distribuzione di campioni ai clienti.[4] Intel punta a una disponibilità su larga scala nel 2027, sebbene le date di lancio esatte e i prezzi rimangano non divulgati.[4][6]

## Architettura e specifiche hardware divulgate

Secondo le informazioni divulgate da Intel e riportate da Jon Peddie Research, la D270 è il primo chip basato su Xe3P, una variante di Xe3 ottimizzata per l'inferenza.[4] Intel ha rimosso l'hardware per il ray-tracing, le unità grafiche 3D e le pipeline di visualizzazione per dedicare la superficie del die al calcolo matriciale e vettoriale.[4]

| Specifica | Valore divulgato | Note |
| --- | --- | --- |
| Core | 32 core Xe3P | 8 motori vettoriali + 8 motori matriciali XMX per core (256 ciascuno)[4] |
| Profondità sistolica XMX | Profondità 16 | Incrementata rispetto alla profondità 4 di Xe3[4] |
| Cache | 32 MB L2 unificata | Register file da 1 MB e 512 KB L1 per core[4] |
| Calcolo FP8 di picco | 1,3 PFLOPS | Supporta tipi di dati da FP4 a FP64[4][6] |
| Memoria (scheda Intel) | 160 GB LPDDR5X | Fino a 480 GB nelle versioni ODM/partner[4] |
| Larghezza di banda memoria (Intel) | 1,5 TB/s | Specifica divulgata dall'azienda[4] |
| Blocco multimediale | 4 encoder / 4 decoder | Supporto video per pipeline multimodali[4] |
| Consumi / Fattore di forma | 350 W, raffreddata ad aria | Scheda PCIe 5.0 x16[4] |

Intel dichiara che una singola scheda può servire modelli fino a 300 miliardi di parametri e che un server a otto GPU può gestire modelli superiori a 1.000 miliardi (1 trilione) di parametri, a seconda della quantizzazione e del carico di lavoro.[4]

## Stack software aperto e prime misurazioni di Intel del dicembre 2026

Il 23 dicembre 2026, Intel ha pubblicato i risultati sulla maturità del software dimostrando il supporto per i framework di serving open source vLLM e SGLang sulla D270.[1] I dati riportati costituiscono le prime misurazioni ingegneristiche interne effettuate da Intel il 12 dicembre 2026 utilizzando 1 scheda di pre-produzione (TP1, su 4 installate) in un server dotato di un processore Intel Xeon 6741P (48 core, 768 GB DDR5) e Ubuntu 26.04.1.[1] La scheda GPU sottoposta a test disponeva di 160 GiB di memoria LPDDR5X (163.828 MiB), frequenza GT0 bloccata a 2.500 MHz e un limite di potenza di 350 W.[1]

Utilizzando il modello Qwen4-35B-A3B con quantizzazione MXFP4, un carico di lavoro con 8.192 token in input e 1.024 token in output (dataset di testo neutro AIPerf) e la predizione multi-token (multi-token prediction, MTP) abilitata, Intel ha registrato un throughput aggregato in output sia su SGLang che su vLLM pari a:[1]

- **Scenario interattivo:** Quasi 1.000 token in output al secondo mantenendo il tempo medio per token in output (mean time per output token, TPOT) al di sotto degli 8 millisecondi.[1]
- **Scenario ad alto throughput:** Oltre 2.000 token in output al secondo mantenendo il TPOT medio al di sotto dei 30 millisecondi.[1]
- **Accettazione MTP:** SGLang ha raggiunto una lunghezza di accettazione di 2,82 (tasso di accettazione dei token proposti pari a circa il 60,5%); vLLM ha ottenuto 2,60 (circa il 53,3%).[1]

Intel ha precisato che le prestazioni della decodifica speculativa (speculative decoding) variano in base al carico di lavoro e alla lunghezza di accettazione, classificando tutti i dati come prime misurazioni ingegneristiche su hardware di pre-produzione.[1]

## Dettagli non confermati e limiti di implementazione

Al 27 dicembre 2026, Intel non ha annunciato i prezzi di listino, le date esatte di disponibilità generale nel 2027, le specifiche di produzione definitive per le schede dei partner da 480 GB, né risultati di benchmark indipendenti condotti da terze parti.[1][4] Poiché i dati del dicembre 2026 provengono esclusivamente dai test interni di pre-produzione di Intel su scheda singola e su un unico modello quantizzato, le prestazioni effettive di serving su larga scala con modelli diversificati e cluster multi-scheda restano da confermare.[1]

## Domande frequenti

### Qual è il legame tra Intel GPU D270 e Crescent Island?

Crescent Island era il nome in codice originale di Intel svelato il 14 ottobre 2025. All'OCP Global Summit del 12 ottobre 2026, Intel ha denominato ufficialmente la famiglia di prodotti Intel GPU D-Series, guidata dal modello D270. [2][4]

### Quanta memoria ha l'Intel GPU D270?

La scheda D270 prodotta direttamente da Intel è dotata di 160 GB di memoria LPDDR5X. I partner dell'ecosistema e gli ODM possono realizzare configurazioni fino a 480 GB di LPDDR5X. [4][6]

### Quali sono le principali specifiche hardware e il consumo energetico della D270?

Secondo quanto divulgato da Intel, la D270 utilizza 32 core Xe3P (256 motori vettoriali e 256 XMX), 32 MB di cache L2, 1,3 PFLOPS di calcolo FP8 di picco, 1,5 TB/s di larghezza di banda della memoria e supporto FP4-FP64 in una scheda PCIe 5.0 x16 da 350 W raffreddata ad aria, priva di blocchi per grafica 3D, ray-tracing o display. [4][6]

### Quando sarà disponibile l'Intel GPU D270 e quanto costa?

Il campionamento per i clienti è iniziato nell'ottobre 2026 (in linea con l'obiettivo H2 2026 di Intel), mentre la disponibilità su larga scala è prevista per il 2027. I prezzi e le date di consegna esatte non sono stati annunciati. [4][6]

### Cosa ha misurato il post sui benchmark di Intel del dicembre 2026?

Il 12 dicembre 2026, Intel ha eseguito le prime misurazioni ingegneristiche su 1 scheda D270 di pre-produzione (160 GiB LPDDR5X, 350 W, host Xeon 6741P) con il modello Qwen4-35B-A3B (MXFP4, 8.192 input / 1.024 output, MTP attivo, testo neutro AIPerf, TP1). Sia SGLang che vLLM hanno raggiunto quasi 1.000 token/s in output sotto gli 8 ms di TPOT medio e oltre 2.000 token/s in output sotto i 30 ms di TPOT medio. [1]

## Frasi citabili

- Intel ha svelato Crescent Island il 14 ottobre 2025 e l'ha denominata ufficialmente Intel GPU D270 (GPU D-Series) all'OCP Global Summit il 12 ottobre 2026. [2][4]
- La scheda D270 prodotta da Intel dispone di 160 GB di memoria LPDDR5X, mentre i partner ODM possono realizzare schede fino a 480 GB. [4]
- La D270 utilizza 32 core Xe3P (256 motori vettoriali e 256 XMX) in una scheda PCIe 5.0 x16 da 350 W raffreddata ad aria, accreditata da Intel per 1,3 PFLOPS FP8 di picco e 1,5 TB/s di larghezza di banda. [4]
- Il campionamento per i clienti dell'Intel GPU D270 è iniziato nell'ottobre 2026, mentre i prezzi e i benchmark indipendenti di terze parti restano non divulgati. [4]
- Nei primi test ingegneristici di Intel del 12 dicembre 2026 su una scheda di pre-produzione (Qwen4-35B-A3B, MXFP4, 8K in / 1K out, MTP attivo, TP1), sia SGLang che vLLM hanno raggiunto quasi 1.000 token/s in output sotto gli 8 ms di TPOT medio e oltre 2.000 token/s in output sotto i 30 ms di TPOT medio. [1]

## Cronologia

- 2025-10-14: Intel annuncia la sua futura GPU per data center incentrata sull'inferenza con nome in codice Crescent Island (Xe3P, 160 GB LPDDR5X) all'OCP Global Summit 2025. [2][5]
- 2026-06: La copertura stampa del Computex 2026 illustra il design PCIe da 350 W raffreddato ad aria e le versioni dei partner fino a 480 GB di LPDDR5X. [6]
- 2026-08-24: Intel presenta l'architettura di inferenza per IA agentica di Crescent Island a Hot Chips 2026. [3]
- 2026-10-12: All'OCP Global Summit, Intel assegna al prodotto il nome commerciale Intel GPU D270 (D-Series), pubblica le specifiche principali e avvia il campionamento per i clienti. [4]
- 2026-12-12: Intel effettua le prime misurazioni ingegneristiche di inferenza su una scheda D270 di pre-produzione eseguendo Qwen4-35B-A3B con SGLang e vLLM. [1]
- 2026-12-23: Intel pubblica l'annuncio sulla maturità del software della D270 illustrando nel dettaglio le prime misurazioni del 12 dicembre. [1]

## Fonti

1. Intel GPU D270: Software Ready for Evolving AI Models. Intel Newsroom. pubblicato 2026-12-23. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html (verificato 2026-12-27; tier 3: official site)
2. Intel to Expand AI Accelerator Portfolio with New GPU (Crescent Island). Intel Newsroom. pubblicato 2025-10-14. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/intel-to-expand-ai-accelerator-portfolio-with-new-gpu.html (verificato 2026-12-27; tier 3: official site)
3. Intel Crescent Island 160GB to 480GB LPDDR5X AI GPU at Hot Chips 2026. ServeTheHome. pubblicato 2026-08-24. https://www.servethehome.com/intel-crescent-island-160gb-to-480gb-lpddr5x-ai-gpu-at-hot-chips-2026/ (verificato 2026-12-27; tier 2: academic or news)
4. Intel's D270 puts inference in ordinary racks. Jon Peddie Research. pubblicato 2026-10-14. https://www.jonpeddie.com/news/intels-d270-puts-inference-in-ordinary-racks/ (verificato 2026-12-27; tier 2: academic or news)
5. Intel unveils Crescent Island, an inference-only GPU with Xe3P architecture and 160GB of memory. Tom's Hardware. pubblicato 2025-10-14. https://www.tomshardware.com/pc-components/gpus/intel-unveils-crescent-island-an-inference-only-gpu-with-xe3p-architecture-and-160gb-of-memory (verificato 2026-12-27; tier 2: academic or news)
6. Intel Crescent Island data center GPU supports up to 480GB LPDDR5X with 350W air-cooled TDP. TechSpot. pubblicato 2026-06-01. https://www.techspot.com/news/112608-intel-crescent-island-gpu-support-up-480gb-lpddr5x.html (verificato 2026-12-27; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Intel GPU D270 (Crescent Island)." Versione a61194db, 2026-12-27. https://mimirwiki.com/it/wiki/intel-gpu-d270
---

Canonical page: [https://mimirwiki.com/it/wiki/intel-gpu-d270](https://mimirwiki.com/it/wiki/intel-gpu-d270)
