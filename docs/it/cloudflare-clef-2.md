---
title: "Clef 2 (Cloudflare)"
subtitle: "Modello decisionale multimodale open-weight di seconda generazione di Cloudflare su Workers AI"
canonical_url: https://mimirwiki.com/it/wiki/cloudflare-clef-2
language: it
page_class: entity
revision_sha256: 37a8008932f170ed22df6119cdc218a8169da8a5ca22c69c9876863d85a2d63a
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/it/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/it/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/it/wiki/cloudflare-clef-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-clef-2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
  es: https://mimirwiki.com/es/wiki/cloudflare-clef-2
  de: https://mimirwiki.com/de/wiki/cloudflare-clef-2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/it/wiki/cloudflare-clef-2](https://mimirwiki.com/it/wiki/cloudflare-clef-2)

# Clef 2 (Cloudflare)

> Rilasciato da Cloudflare l'11 dicembre 2026, Clef 2 si basa su una dorsale Qwen4 mixture-of-experts (MoE) con pesi aperti sotto licenza Apache 2.0 su Hugging Face. Utilizza la stessa API System One e lo stesso prezzo di 0,24 dollari per milione di token in ingresso (senza addebiti per i token in uscita) del modello Clef di prima generazione, amplia l'input multimodale da 4 fino a 32 immagini per richiesta su una finestra di contesto di 65.536 token ed è pensato per attività di classificazione, instradamento, chiamata di strumenti e ragionamento strutturato.

Clef 2 (@cf/cloudflare/clef-2) è il modello decisionale multimodale open-weight di seconda generazione di Cloudflare, rilasciato l'11 dicembre 2026 su Workers AI per valutare testo, JSON e fino a 32 immagini per richiesta e restituire probabilità tipizzate tra opzioni predefinite in un solo passaggio.

**Noto anche come:** Clef 2, @cf/cloudflare/clef-2, Cloudflare Clef 2

## Fatti chiave

- **Sviluppatore:** Cloudflare [1]
- **Data di rilascio:** 11 dicembre 2026 [1]
- **ID modello Workers AI:** @cf/cloudflare/clef-2 [2]
- **Architettura e licenza:** Qwen4 MoE; pesi aperti Apache 2.0 [1]
- **Prezzo Workers AI:** 0,24 $ / 1M token in ingresso (0 $ uscita) (al 2026-12-13) [2]

## Dati essenziali

- **Sviluppatore:** Cloudflare [1]
- **ID modello:** @cf/cloudflare/clef-2 [2]
- **Architettura di base:** Qwen4 mixture-of-experts (MoE) [1]
- **Licenza:** Apache 2.0 [3]
- **Finestra di contesto:** 65.536 token [2]
- **Limite immagini:** Fino a 32 immagini per richiesta [1]

## Architettura del modello e rilascio

Cloudflare ha presentato Clef 2 (`@cf/cloudflare/clef-2`) l'11 dicembre 2026, dopo il lancio del 1 ottobre 2026 dei modelli decisionali di prima generazione Clef e Clef-flash.[1][4] A differenza dei modelli conversazionali aperti che generano testo libero, un modello decisionale riceve uno stato (testo, JSON o immagini) insieme a uno schema di domande tipizzate e restituisce distribuzioni di probabilità su ogni opzione consentita in un unico passaggio.[2][5]

Clef 2 adotta una dorsale Qwen4 mixture-of-experts (`qwen4_moe`) ed è pubblicato con pesi aperti su Hugging Face (`Cloudflare/clef-2`) sotto licenza Apache 2.0, oltre alla disponibilità in hosting su Cloudflare Workers AI (senza conservazione dei dati) e all'instradamento di terze parti tramite OpenRouter.[1][2][3][7]

## Input multimodali, limiti API e fatturazione

Clef 2 utilizza la stessa API System One per modelli decisionali della prima generazione di Clef e supporta una finestra di contesto di 65.536 token.[1][2][5] La capacità multimodale sale da 4 immagini nel primo Clef fino a 32 immagini per richiesta nella valutazione di un insieme condiviso di foto, pagine di documenti o schermate, mentre la nota di rilascio di Cloudflare consiglia un limite di 12 immagini quando sono necessarie risposte distinte per singola immagine.[1][2] L'API dei modelli decisionali supporta fino a 64 domande in una singola richiesta.[5]

Su Workers AI, Clef 2 ha un prezzo di 0,24 dollari per milione di token in ingresso senza costi per i token in uscita.[1][2][6] Le immagini vengono ridimensionate a multipli di 32 pixel (scalate tra circa 65.000 pixel e 1 megapixel) e fatturate come patch da 32x32 pixel più 3 token di confine, con un limite massimo di 1.024 token per immagine.[2]

## Benchmark del fornitore e prestazioni dichiarate

Nel registro delle modifiche di rilascio dell'11 dicembre 2026, Cloudflare ha riferito che Clef 2 risponde in genere in circa 100 millisecondi ed è fino a 2,7 volte più veloce rispetto a Clef di prima generazione sugli input lunghi.[1] Nella selezione di benchmark pubblicata da Cloudflare, Clef 2 ha registrato miglioramenti rispetto alla prima generazione in classificazione, ragionamento e chiamata di strumenti, tra cui 99,4 su BFCL case exact, 96,7 di accuratezza su When2Call (rispetto a 72,5), 99,8 su PhishNChips (rispetto a 79,4), 91,0 su MMLU-Pro (rispetto a 66,0) e 94,9 su MuSR (rispetto a 83,8).[1]

Cloudflare ha inoltre confrontato Clef 2 con modelli decisionali concorrenti quali Jev 1.14, Perplexity Decider v1.3, Liquid d1.3-ultra, Baseten Bison 1, OpenAI GPT-6 Luna (Decisions), Microsoft-Decision-1.1 e Google Gemini Decision 1 su valutazioni selezionate.[1]

## Ambito della verifica indipendente

Tutti i dati di latenza (risposta tipica di ~100 ms, accelerazione fino a 2,7x sugli input lunghi) e i punteggi di benchmark pubblicati al lancio provengono dalla suite di valutazione interna di Cloudflare.[1] Al 13 dicembre 2026 non sono stati confermati benchmark indipendenti di terze parti su carichi di lavoro di produzione, con numeri variabili di immagini e volumi di traffico reali; accuratezza e latenza effettive dipendono dalla progettazione del compito e dalla dimensione della richiesta.[1][2]

## Domande frequenti

### Che cos'è Cloudflare Clef 2?

Clef 2 (@cf/cloudflare/clef-2) è il modello decisionale multimodale open-weight di seconda generazione di Cloudflare su Workers AI, che legge testo, JSON e fino a 32 immagini e restituisce in un solo passaggio le probabilità delle opzioni per domande tipizzate. [1][2]

### Quale architettura e quale licenza utilizza Clef 2?

Clef 2 è basato su una dorsale Qwen4 mixture-of-experts (MoE) e i suoi pesi sono rilasciati su Hugging Face sotto licenza Apache 2.0. [1][3]

### Quanto costa Clef 2 su Cloudflare Workers AI?

Al 13 dicembre 2026, Workers AI applica a Clef 2 un prezzo di 0,24 dollari per milione di token in ingresso senza costi per i token in uscita; le immagini in ingresso vengono convertite in token con un tetto di 1.024 token per immagine. [2][6]

### Quante immagini può elaborare Clef 2 in una singola richiesta?

Clef 2 accetta fino a 32 immagini per richiesta (rispetto alle 4 di Clef di prima generazione), con la nota di rilascio di Cloudflare che indica fino a 12 immagini per richiesta quando sono richieste risposte separate per ciascuna immagine. [1][2]

## Frasi citabili

- Cloudflare ha rilasciato Clef 2 (@cf/cloudflare/clef-2) l'11 dicembre 2026 su Workers AI con pesi aperti Apache 2.0 su Hugging Face basati su una dorsale Qwen4 mixture-of-experts. [1][2][3]
- Clef 2 supporta una finestra di contesto di 65.536 token e fino a 32 immagini per richiesta (con 12 immagini indicate per risposte separate per immagine), mentre l'API dei modelli decisionali gestisce fino a 64 domande per richiesta. [1][2][5]
- Workers AI fattura Clef 2 a 0,24 dollari per milione di token in ingresso senza addebito per i token in uscita, limitando ogni immagine tokenizzata a 1.024 token in ingresso. [1][2][6]
- I benchmark di lancio di Cloudflare segnalano una latenza tipica di circa 100 ms e ampi miglioramenti di accuratezza rispetto a Clef di prima generazione su attività tra cui When2Call, PhishNChips, MMLU-Pro e MuSR. [1]

## Cronologia

- 2026-10-01: Cloudflare introduce i suoi modelli decisionali open-weight di prima generazione, Clef e Clef-flash, su Workers AI. [4]
- 2026-12-08: Cloudflare crea il repository del modello open-weight Cloudflare/clef-2 su Hugging Face sotto licenza Apache 2.0. [3]
- 2026-12-11: Cloudflare lancia Clef 2 (@cf/cloudflare/clef-2) su Workers AI con dorsale Qwen4 MoE, supporto a 32 immagini e scheda su OpenRouter. [1][2][7]

## Fonti

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. pubblicato 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (verificato 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (verificato 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). pubblicato 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (verificato 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. pubblicato 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (verificato 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. pubblicato 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (verificato 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. pubblicato 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (verificato 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. pubblicato 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (verificato 2026-12-13; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Clef 2 (Cloudflare)." Versione 37a80089, 2026-12-13. https://mimirwiki.com/it/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/it/wiki/cloudflare-clef-2](https://mimirwiki.com/it/wiki/cloudflare-clef-2)
