---
title: "OCRia-nano"
subtitle: "Famiglia di modelli open-weight ottimizzati per CPU per OCR e analisi del layout di documenti sviluppata da LlamaIndex per LiteParse"
canonical_url: https://mimirwiki.com/it/wiki/ocria-nano
language: it
page_class: entity
revision_sha256: 196a6beaedd632cff434b33b917bd35e4b499f2929e4de695a7aa668e1422f9a
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/ocria-nano.md
  txt: https://mimirwiki.com/it/wiki/ocria-nano.txt
  json: https://mimirwiki.com/it/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/it/wiki/ocria-nano.jsonld
translations:
  en: https://mimirwiki.com/wiki/ocria-nano
  ko: https://mimirwiki.com/ko/wiki/ocria-nano
  ja: https://mimirwiki.com/ja/wiki/ocria-nano
  zh: https://mimirwiki.com/zh/wiki/ocria-nano
  es: https://mimirwiki.com/es/wiki/ocria-nano
  de: https://mimirwiki.com/de/wiki/ocria-nano
  fr: https://mimirwiki.com/fr/wiki/ocria-nano
  pt: https://mimirwiki.com/pt/wiki/ocria-nano
  ru: https://mimirwiki.com/ru/wiki/ocria-nano
  hi: https://mimirwiki.com/hi/wiki/ocria-nano
  ar: https://mimirwiki.com/ar/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/it/wiki/ocria-nano](https://mimirwiki.com/it/wiki/ocria-nano)

# OCRia-nano

> Dopo l'articolo su OCRia-nano-1 da 8,1 milioni di parametri pubblicato il 23 novembre 2026, LlamaIndex ha rilasciato OCRia-nano-1.5 il 10 dicembre 2026. La pipeline 1.5 totalizza 32 milioni di parametri con modelli ricostruiti per il rilevamento del testo, il riconoscimento e il layout, raggiungendo 26 pagine al secondo nel benchmark su CPU a 16 core di LlamaIndex, con pesi aperti distribuiti su Hugging Face sotto una licenza OpenRAIL modificata.

OCRia-nano è una famiglia di modelli per il riconoscimento e l'analisi di documenti basata su CPU, sviluppata da LlamaIndex per il proprio parser locale open source LiteParse, capace di estrarre testo, tabelle e ordine di lettura da documenti scansionati e nativi senza richiedere GPU server.

**Noto anche come:** OCRia-nano-1.5, OCRia-nano-1

## Fatti chiave

- **Sviluppatore:** LlamaIndex [1]
- **Ultima versione:** OCRia-nano-1.5 (10 dicembre 2026) [1]
- **Dimensione pipeline (1.5):** 32 milioni di parametri (contro 8,1M nella v1) [1]
- **Velocità CPU dichiarata:** 26 pagine/sec su CPU a 16 core (test del produttore) [1]
- **Licenza:** Licenza OpenRAIL modificata [4]

## Dati essenziali

- **Famiglia di modelli:** OCRia-nano [3]
- **Sviluppatore:** LlamaIndex [1]
- **Ambiente target:** CPU locale (LiteParse) [5]
- **Data di rilascio v1.5:** 10 dicembre 2026 [1]
- **Parametri v1.5:** 32 milioni in totale [1]
- **Licenza dei pesi:** OpenRAIL modificata [4]

## Scopo e ruolo all'interno di LiteParse

OCRia-nano è la famiglia leggera di modelli di analisi documentale orientata alla CPU di LlamaIndex, progettata per funzionare localmente all'interno di LiteParse e distinta dai modelli GPU di fascia server come OCRia-1.5.[1][2][5] Invece di elaborare ogni pagina attraverso un grande modello vision-language su GPU, LiteParse estrae testo e geometria PDF nativi quando disponibili e richiama i modelli OCRia-nano per il riconoscimento ottico dei caratteri (OCR), la struttura delle tabelle e l'ordine di lettura del documento.[5][7]

Gli sviluppatori possono invocare OCRia-nano direttamente tramite le guide di LiteParse e le opzioni da riga di comando documentate nel riferimento CLI di LiteParse.[2][6]

## Evoluzione da OCRia-nano-1 a OCRia-nano-1.5

Il 23 novembre 2026, i ricercatori di LlamaIndex Logan Markewich e Simon Suo hanno pubblicato il preprint di OCRia-nano-1 su arXiv, descrivendo una pipeline di parsing su CPU da 8,1 milioni di parametri che combina l'estrazione spaziale di LiteParse con un modello congiunto di ricostruzione di tabelle e layout (LayoutNet), riportando 27,8 pagine al secondo su 16 vCPU e un punteggio di 59,2 su ParseBench-2.[7]

Il 10 dicembre 2026, LlamaIndex ha rilasciato OCRia-nano-1.5, ricostruendo le architetture dei modelli, potenziando il rilevamento e il riconoscimento del testo ed estendendo l'addestramento a tipologie di documenti più ampie.[1] La pipeline di riconoscimento documentale 1.5 totalizza 32 milioni di parametri e gestisce testo, tabelle e layout nei documenti scansionati.[1][2]

## Condizioni di benchmark del produttore e licenza

Nel post di lancio del 10 dicembre 2026, LlamaIndex ha riportato una velocità di elaborazione di 26 pagine al secondo per OCRia-nano-1.5 nel proprio ambiente di benchmark su CPU a 16 core.[1] Tale cifra riflette la configurazione di test dello sviluppatore su un sistema con CPU a 16 core piuttosto che una velocità garantita su tutti i processori consumer o server.[1]

I pesi del modello sono ospitati su Hugging Face (`llamaindex/OCRia-nano`, aggiornato il 10 dicembre 2026) sotto una licenza OpenRAIL modificata fornita nel file `LICENSE` del repository.[3][4]

## Riproducibilità multilingua e multi-hardware non confermata

Al 14 dicembre 2026, non è stato verificato da benchmark indipendenti di terze parti se OCRia-nano-1.5 riproduca la velocità di 26 pagine al secondo e l'accuratezza dichiarate dal produttore su diverse tipologie di documenti, lingue non inglesi, scansioni rumorose e differenti architetture CPU.[1][3]

## Domande frequenti

### Quali elementi del documento elabora OCRia-nano-1.5?

OCRia-nano-1.5 è una pipeline su CPU da 32 milioni di parametri per LiteParse che estrae testo, tabelle e layout o ordine di lettura da documenti scansionati e nativi. [1][2][5]

### In quali condizioni è stata misurata la velocità di 26 pagine al secondo?

LlamaIndex ha riportato 26 pagine al secondo per OCRia-nano-1.5 nel proprio test di benchmark su CPU a 16 core annunciato il 10 dicembre 2026. [1]

### In cosa differisce OCRia-nano-1.5 da OCRia-nano-1?

OCRia-nano-1 (articolo arXiv del 23 novembre 2026) utilizzava una pipeline da 8,1 milioni di parametri, mentre OCRia-nano-1.5 (10 dicembre 2026) ha ricostruito l'architettura a 32 milioni di parametri con un rilevamento e un riconoscimento del testo più efficaci. [1][7]

### Quale licenza si applica ai pesi del modello OCRia-nano?

I pesi pubblici del modello su Hugging Face (llamaindex/OCRia-nano) sono distribuiti sotto una licenza OpenRAIL modificata. [3][4]

## Frasi citabili

- LlamaIndex ha rilasciato OCRia-nano-1.5 il 10 dicembre 2026 come pipeline di OCR e analisi del layout basata su CPU da 32 milioni di parametri per LiteParse. [1][2][5]
- LlamaIndex ha riportato che OCRia-nano-1.5 elabora 26 pagine al secondo nel proprio test di benchmark su CPU a 16 core. [1]
- Il precedente articolo su arXiv di OCRia-nano-1 (23 novembre 2026) ha introdotto una pipeline di parsing su CPU da 8,1 milioni di parametri che combina LiteParse con LayoutNet. [7]
- I pesi pubblici di OCRia-nano ospitati su Hugging Face (llamaindex/OCRia-nano) sono regolati da una licenza OpenRAIL modificata. [3][4]

## Cronologia

- 2026-11-23: I ricercatori di LlamaIndex pubblicano l'articolo arXiv su OCRia-nano-1 che descrive una pipeline di parsing su CPU da 8,1M di parametri per LiteParse. [7]
- 2026-12-10: LlamaIndex rilascia OCRia-nano-1.5 (32M di parametri, 26 pagine/sec su CPU a 16 core) e aggiorna il repository del modello su Hugging Face. [1][3]

## Fonti

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. pubblicato 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (verificato 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (verificato 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). pubblicato 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (verificato 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (verificato 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (verificato 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (verificato 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. pubblicato 2026-11-23. https://arxiv.org/abs/2611.38018 (verificato 2026-12-14; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "OCRia-nano." Versione 196a6bea, 2026-12-14. https://mimirwiki.com/it/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/it/wiki/ocria-nano](https://mimirwiki.com/it/wiki/ocria-nano)
