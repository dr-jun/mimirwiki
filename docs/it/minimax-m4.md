---
title: "MiniMax M4"
subtitle: "Modello di base nativamente multimodale con architettura Mixture-of-Experts, rilasciato da MiniMax nel dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/minimax-m4
language: it
page_class: entity
revision_sha256: 649dd4579b3a15f80e2c7d3b30d4075192879d4e969992f9da9168502d1ec238
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/minimax-m4.md
  txt: https://mimirwiki.com/it/wiki/minimax-m4.txt
  json: https://mimirwiki.com/it/wiki/minimax-m4.json
  jsonld: https://mimirwiki.com/it/wiki/minimax-m4.jsonld
translations:
  en: https://mimirwiki.com/wiki/minimax-m4
  ko: https://mimirwiki.com/ko/wiki/minimax-m4
  ja: https://mimirwiki.com/ja/wiki/minimax-m4
  zh: https://mimirwiki.com/zh/wiki/minimax-m4
  es: https://mimirwiki.com/es/wiki/minimax-m4
  de: https://mimirwiki.com/de/wiki/minimax-m4
  fr: https://mimirwiki.com/fr/wiki/minimax-m4
  pt: https://mimirwiki.com/pt/wiki/minimax-m4
  ru: https://mimirwiki.com/ru/wiki/minimax-m4
  hi: https://mimirwiki.com/hi/wiki/minimax-m4
  ar: https://mimirwiki.com/ar/wiki/minimax-m4
---

> Canonical page: [https://mimirwiki.com/it/wiki/minimax-m4](https://mimirwiki.com/it/wiki/minimax-m4)

# MiniMax M4

> MiniMax M4 è un modello di punta nativamente multimodale con architettura Mixture-of-Experts (MoE), presentato da MiniMax il 3 dicembre 2026. Ha 2.740 miliardi di parametri totali, 66 miliardi di parametri attivi per token e una finestra di contesto di 1 milione di token. È progettato per funzionare su diverse famiglie di chip con risorse di calcolo limitate. Al 6 dicembre 2026 è disponibile tramite l’API di MiniMax (0,80 USD per milione di token in ingresso e 3,10 USD per milione di token in uscita), M Plan e MiniMax Code. Il rilascio dei pesi aperti è stato annunciato per una data successiva.

MiniMax M4 (ID del modello: MiniMax-M4) è un modello di intelligenza artificiale nativamente multimodale con architettura Mixture-of-Experts (MoE), sviluppato da MiniMax, società con sede a Shanghai. Ha 2.740 miliardi di parametri totali, 66 miliardi di parametri attivi per token e una finestra di contesto di 1 milione di token.

**Noto anche come:** MiniMax-M4

## Fatti chiave

- **Sviluppatore:** MiniMax (Shanghai, Cina) [7]
- **Data di rilascio:** 2026-12-03 (API e piattaforma) [3]
- **Numero di parametri:** 2.740 miliardi totali / 66 miliardi attivi per token (MoE) [1]
- **Finestra di contesto:** 1.000.000 di token [5]
- **Tariffe API:** 0,80 USD in ingresso / 3,10 USD in uscita per milione di token (al 2026-12-03) [4]

## Dati essenziali

- **Sviluppatore:** MiniMax [1]
- **ID del modello:** MiniMax-M4 [5]
- **Architettura:** Mixture-of-Experts (MoE) nativamente multimodale [1]
- **Parametri totali:** 2.740 miliardi [1]
- **Parametri attivi:** 66 miliardi per token [1]
- **Finestra di contesto:** 1.000.000 di token [5]
- **Compatibilità API:** Compatibile con le API di Anthropic e OpenAI [5]
- **Disponibilità dei pesi:** Annunciato il futuro rilascio dei pesi aperti (al 2026-12-06) [5]

## Architettura di MiniMax M4 e progettazione con risorse di calcolo limitate

MiniMax M4 è un modello nativamente multimodale con architettura Mixture-of-Experts (MoE). Dei 2.740 miliardi di parametri totali, ne attiva 66 miliardi per token. Ciò consente al modello di avere una capacità elevata senza sostenere per ogni token il costo di inferenza di un modello denso.[1][5][7] Supporta una finestra di contesto di 1.000.000 di token e permette di regolare la profondità del ragionamento tramite il parametro `effort`.[5]

In un articolo di ricerca del 4 dicembre 2026, MiniMax ha dichiarato di aver sviluppato M4 progettando congiuntamente hardware e software per diverse famiglie di chip. Ha introdotto componenti architetturali come MSA2 e MFlashKV per ridurre la dipendenza dalla capacità della memoria ad alta larghezza di banda (HBM) e bilanciare l’efficienza dell’addestramento e dell’inferenza, poiché l’apprendimento per rinforzo e la valutazione rappresentavano dal 30% al 40% delle risorse di calcolo complessive per la ricerca e lo sviluppo.[1]

## Accesso a MiniMax M4 tramite API, tariffe e disponibilità dei pesi

MiniMax ha reso disponibile MiniMax M4 il 3 dicembre 2026 tramite l’API di MiniMax, gli abbonamenti M Plan e MiniMax Code. L’API offre endpoint compatibili con Anthropic (`https://api.minimax.io/anthropic`) e OpenAI (`https://api.minimax.io/v1`).[3][5]

Secondo la documentazione tariffaria di MiniMax del 3 dicembre 2026, MiniMax-M4 costa 0,80 USD per milione di token in ingresso, 3,10 USD per milione di token in uscita e 0,05 USD per milione di token letti dalla cache dei prompt. Per MiniMax-M3.1-Flash, le tariffe sono rispettivamente di 0,15 USD per l’ingresso e 0,60 USD per l’uscita.[4] Sebbene MiniMax presenti M4 come un modello di punta a pesi aperti e mantenga un repository pubblico su GitHub con il relativo rapporto tecnico, la documentazione ufficiale indica che i pesi scaricabili saranno resi disponibili in seguito.[2][5][6]

## Valutazioni riportate dallo sviluppatore e ambiti di applicazione

Secondo MiniMax, M4 è destinato a flussi di lavoro in più passaggi che prevedono l’uso di strumenti negli ambiti della programmazione, dell’auto-miglioramento ricorsivo (recursive self-improvement, RSI), della progettazione di chip e circuiti analogici, della finanza e delle attività aziendali, dell’uso del computer, della modellazione 3D, dei videogiochi e della produzione video.[1][5][7] VentureBeat ha riferito che, nelle 30 valutazioni del rapporto tecnico di MiniMax di 78 pagine, l’azienda ha dichiarato i migliori punteggi tra i modelli a pesi aperti in 27 benchmark, tra cui 33,0 su FrontierCode-AA 2.0, 44,0 su SWE-Marathon v1.2 e 80,0 su OSWorld v2.1.[7] I dati provengono dalle valutazioni dello sviluppatore e non da verifiche indipendenti condotte da terzi.[1][7]

## Dettagli del rilascio ancora da confermare al 6 dicembre 2026

Al 6 dicembre 2026 restano da confermare la data esatta di rilascio dei pesi scaricabili di MiniMax M4, i termini definitivi della licenza dei pesi aperti e la riproduzione dei risultati dei benchmark da parte di soggetti indipendenti.[2][5][7]

## Domande frequenti

### Perché il numero di parametri totali di MiniMax M4 differisce da quello dei parametri attivi?

MiniMax M4 usa un’architettura Mixture-of-Experts (MoE) con 2.740 miliardi di parametri totali e ne attiva soltanto 66 miliardi per token per bilanciare la capacità del modello e l’efficienza dell’inferenza. [1][7]

### Come possono gli sviluppatori accedere a MiniMax M4?

Al 6 dicembre 2026, MiniMax M4 è disponibile tramite l’API a pagamento di MiniMax, con endpoint compatibili con Anthropic e OpenAI, oltre che tramite M Plan e MiniMax Code. Il rilascio dei pesi aperti scaricabili è previsto per una data successiva. [5][7]

### Quali sono le tariffe dell’API per MiniMax-M4?

Al 3 dicembre 2026, il listino dell’API di MiniMax indica per MiniMax-M4 0,80 USD per milione di token in ingresso, 3,10 USD per milione di token in uscita e 0,05 USD per milione di token letti dalla cache dei prompt. [4]

### I punteggi di MiniMax M4 nei benchmark sono stati verificati in modo indipendente?

No. I punteggi delle 30 valutazioni provengono dal rapporto tecnico e dall’articolo pubblicato sul blog di MiniMax. Al 6 dicembre 2026 non risultano confermate repliche indipendenti da parte di terzi. [1][7]

## Frasi citabili

- MiniMax M4 è un modello nativamente multimodale con architettura Mixture-of-Experts, 2.740 miliardi di parametri totali, 66 miliardi di parametri attivi per token e una finestra di contesto di 1 milione di token. [1][5]
- MiniMax ha rilasciato MiniMax M4 il 3 dicembre 2026 tramite l’API di MiniMax, M Plan e MiniMax Code e ha annunciato che i pesi scaricabili sarebbero stati pubblicati in seguito. [3][5]
- Al 3 dicembre 2026, le tariffe API per MiniMax-M4 sono di 0,80 USD per milione di token in ingresso, 3,10 USD per milione di token in uscita e 0,05 USD per milione di token letti dalla cache. [4]
- MiniMax ha dichiarato che, durante lo sviluppo di M4, l’apprendimento per rinforzo e la valutazione hanno assorbito dal 30% al 40% delle risorse di calcolo complessive per la ricerca e lo sviluppo. [1]
- Il rapporto tecnico di MiniMax valuta M4 su 30 benchmark e riporta, tra i punteggi dichiarati dallo sviluppatore, 80,0 su OSWorld v2.1 e 44,0 su SWE-Marathon v1.2. [7]

## Cronologia

- 2026-06-01: MiniMax rilascia MiniMax M3 per il ragionamento agentico, la programmazione e i flussi di lavoro con contesti lunghi. [3]
- 2026-10-19: MiniMax rilascia MiniMax M3.1 Flash, un modello multimodale a pesi aperti per la programmazione. [3]
- 2026-12-03: MiniMax lancia MiniMax M4 sulla propria piattaforma API, su M Plan e su MiniMax Code, con tariffe di 0,80 USD per milione di token in ingresso e 3,10 USD per milione di token in uscita. [3][4][5]
- 2026-12-04: MiniMax Research pubblica sul proprio blog un articolo tecnico su MiniMax M4 che illustra la progettazione congiunta di hardware e software per diverse famiglie di chip. [1]

## Fonti

1. MiniMax M4: The Intelligence Frontier Under Compute Constraints. MiniMax Research. pubblicato 2026-12-04. https://www.minimax.io/blog/m4 (verificato 2026-12-06; tier 3: official site)
2. MiniMax-AI/MiniMax-M4 Official Repository. MiniMax (GitHub). https://github.com/MiniMax-AI/MiniMax-M4 (verificato 2026-12-06; tier 3: official site)
3. Models Release Notes - MiniMax API Docs. MiniMax. pubblicato 2026-12-03. https://platform.minimax.io/docs/release-notes/models (verificato 2026-12-06; tier 3: official site)
4. Pricing Overview - MiniMax API Docs. MiniMax. pubblicato 2026-12-03. https://platform.minimax.io/docs/pricing/overview (verificato 2026-12-06; tier 3: official site)
5. Model Invocation - MiniMax API Docs. MiniMax. pubblicato 2026-12-03. https://platform.minimax.io/docs/guides/text-generation (verificato 2026-12-06; tier 3: official site)
6. MiniMax M4 Technical Report (PDF). MiniMax Research. https://github.com/MiniMax-AI/MiniMax-M4/raw/refs/heads/main/docs/MiniMax_M4_Technical_Report.pdf (verificato 2026-12-06; tier 3: official site)
7. MiniMax M4 is here: a new frontier model optimized for non-Nvidia chips with open weights to come. VentureBeat. pubblicato 2026-12-03. https://venturebeat.com/ai/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come (verificato 2026-12-06; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "MiniMax M4." Versione 649dd457, 2026-12-06. https://mimirwiki.com/it/wiki/minimax-m4
---

Canonical page: [https://mimirwiki.com/it/wiki/minimax-m4](https://mimirwiki.com/it/wiki/minimax-m4)
