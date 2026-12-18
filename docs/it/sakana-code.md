---
title: "Sakana Code"
subtitle: "Insieme di strumenti per agenti di codifica open-source rilasciato da Sakana AI"
canonical_url: https://mimirwiki.com/it/wiki/sakana-code
language: it
page_class: entity
revision_sha256: 6ab912a4d1df76d46f9a883e2b23d6a73a421ed887191878f48952fdb9154935
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/sakana-code.md
  txt: https://mimirwiki.com/it/wiki/sakana-code.txt
  json: https://mimirwiki.com/it/wiki/sakana-code.json
  jsonld: https://mimirwiki.com/it/wiki/sakana-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/sakana-code
  ko: https://mimirwiki.com/ko/wiki/sakana-code
  ja: https://mimirwiki.com/ja/wiki/sakana-code
  zh: https://mimirwiki.com/zh/wiki/sakana-code
  es: https://mimirwiki.com/es/wiki/sakana-code
  de: https://mimirwiki.com/de/wiki/sakana-code
  fr: https://mimirwiki.com/fr/wiki/sakana-code
  pt: https://mimirwiki.com/pt/wiki/sakana-code
  ru: https://mimirwiki.com/ru/wiki/sakana-code
  hi: https://mimirwiki.com/hi/wiki/sakana-code
  ar: https://mimirwiki.com/ar/wiki/sakana-code
---

> Canonical page: [https://mimirwiki.com/it/wiki/sakana-code](https://mimirwiki.com/it/wiki/sakana-code)

# Sakana Code

> Sakana AI ha introdotto Sakana Code per consentire a sviluppatori e utenti non tecnici di ispezionare repository, eseguire comandi protetti da autorizzazioni e generare report o grafici basati su fonti a partire da documenti e fogli di calcolo locali. Il motore principale e la CLI sono pubblicati su GitHub con licenza Apache 2.0 e presentano un'architettura a plugin che copre il ciclo di controllo, il set di strumenti, l'interfaccia utente, il prompt di sistema modificabile e il middleware WebAssembly. Sebbene il software sia open source, l'utilizzo del modello predefinito Fugu Max v2 richiede un account sulla piattaforma API di Sakana fatturato in base ai token, con un credito promozionale gratuito di 10 dollari offerto fino al 31 gennaio 2027.

Sakana Code è un insieme di strumenti open-source ed estensibile per agenti di codifica, rilasciato da Sakana AI il 15 dicembre 2026, che fornisce un'applicazione desktop e un'interfaccia a riga di comando abbinate per impostazione predefinita al modello di orchestrazione Fugu Max v2.

**Noto anche come:** SakanaCode, Sakana AI Coding Agent

## Fatti chiave

- **Sviluppatore:** Sakana AI [1]
- **Data di rilascio:** 15 dicembre 2026 [1]
- **Licenza:** Apache 2.0 (motore principale e CLI) [1]
- **Modello predefinito:** Fugu Max v2 (Piattaforma API Sakana) [1]
- **Piattaforme:** App desktop macOS; CLI per macOS e Linux (supporto Windows pianificato) [1]

## Dati essenziali

- **Sviluppatore:** Sakana AI [1]
- **Rilascio iniziale:** 15 dicembre 2026 [1]
- **Repository:** github.com/SakanaAI/SakanaCode [2]
- **Licenza:** Apache 2.0 [2]
- **Modello predefinito:** Fugu Max v2 [1]
- **Prezzi API:** 1,00 $ input / 4,50 $ output / 0,10 $ memorizzati nella cache per 1M di token [4]

## Panoramica e architettura

Sakana Code è un insieme di strumenti per agenti di codifica progettato per orchestrare modelli linguistici attraverso flussi di lavoro di sviluppo software e analisi di documenti. Annunciato da Sakana AI il 15 dicembre 2026, viene distribuito come applicazione desktop per macOS insieme a un'interfaccia a riga di comando per macOS e Linux, con il supporto per Windows indicato come pianificato. Il codice sorgente del motore principale e della CLI è pubblicato nel repository GitHub pubblico SakanaAI/SakanaCode con licenza Apache 2.0. Piuttosto che vincolarsi a un singolo flusso di lavoro, lo strumento espone un'architettura a plugin modulare che consente agli sviluppatori di sostituire o estendere il ciclo di controllo dell'agente, il set di strumenti disponibile, l'interfaccia utente, il prompt di sistema modificabile e il middleware basato su WebAssembly.[1][2][5]

## Funzionalità e flussi di lavoro

Oltre a leggere e modificare il codice sorgente, Sakana Code può ispezionare file locali, eseguire comandi di shell con esplicita autorizzazione dell'utente e analizzare documenti aziendali o fogli di calcolo per produrre report e grafici basati su fonti. Secondo le note di rilascio di Sakana AI e la stampa tecnologica giapponese, il client desktop supporta anche l'importazione di file da Google Drive in modo che gli utenti non tecnici possano combinare documenti cloud con l'analisi dello spazio di lavoro locale. I prompt di autorizzazione e le istruzioni di sistema modificabili sono integrati nello strumento in modo che i team possano ispezionare e limitare il modo in cui l'agente interagisce con gli ambienti locali.[1][5][6]

## Modello predefinito e prezzi delle API

Sakana Code è abbinato per impostazione predefinita a Fugu Max v2, una versione aggiornata del modello di orchestrazione Fugu Max di Sakana AI introdotto per la prima volta nel settembre 2026. È importante distinguere il software open-source dal servizio di modelli ospitato: mentre Sakana Code è distribuito sotto licenza Apache 2.0, l'utilizzo di Fugu Max v2 richiede la registrazione sulla piattaforma API di Sakana. Nel catalogo dei modelli della piattaforma API di Sakana, Fugu Max v2 ha un prezzo di 1,00 dollaro per un milione di token di input, 4,50 dollari per un milione di token di output e 0,10 dollari per un milione di token di input memorizzati nella cache. Per incoraggiare l'adozione iniziale, Sakana AI ha offerto 10 dollari di crediti API gratuiti fino al 31 gennaio 2027, che ITmedia ha riportato essere limitati ai primi 5.000 account.[1][3][4][6]

## Disponibilità e dettagli non confermati

Al momento del lancio, l'applicazione desktop è limitata a macOS, mentre gli utenti Linux sono supportati tramite la CLI e il supporto per Windows rimane un elemento futuro della roadmap. Poiché il rilascio è avvenuto il 15 dicembre 2026, i confronti indipendenti di benchmark di terze parti rispetto ad altri strumenti concorrenti per agenti di codifica, i livelli di distribuzione aziendale o regionale e la tipica spesa di token nel mondo reale con carichi di lavoro pesanti a più fasi non sono ancora stati documentati in modo indipendente.[1][5][6]

## Domande frequenti

### Sakana Code è completamente gratuito?

Il motore principale e la CLI di Sakana Code sono open source con licenza Apache 2.0, ma l'utilizzo del modello ospitato predefinito Fugu Max v2 richiede un account sulla piattaforma API di Sakana fatturato in base ai token, con un credito promozionale di 10 dollari disponibile fino al 31 gennaio 2027. [1][2][4][6]

### Quali sistemi operativi supporta Sakana Code al lancio?

Al momento del lancio il 15 dicembre 2026, Sakana Code supporta un'applicazione desktop per macOS e una CLI per macOS e Linux, con il supporto per Windows pianificato. [1][5]

### Come possono gli sviluppatori personalizzare Sakana Code?

Sakana Code fornisce un'architettura a plugin che consente di sostituire o estendere il ciclo di controllo, il set di strumenti, l'interfaccia utente, il prompt di sistema modificabile e il middleware WebAssembly. [1][2]

### Gli utenti non tecnici possono usare Sakana Code per documenti non di programmazione?

Sì. Sakana Code supporta l'analisi di documenti locali e fogli di calcolo per produrre report e grafici basati su fonti, e la sua app desktop può importare file da Google Drive. [1][5][6]

## Frasi citabili

- Sakana AI ha rilasciato Sakana Code il 15 dicembre 2026 come insieme estensibile di strumenti per agenti di codifica con un'app desktop per macOS e una CLI per macOS e Linux. [1][5]
- Il motore principale e la CLI di Sakana Code sono pubblicati su GitHub con licenza Apache 2.0 con supporto per plugin per il ciclo di controllo, il set di strumenti, l'interfaccia utente e il middleware WebAssembly. [1][2]
- Sakana Code utilizza Fugu Max v2 come modello di orchestrazione predefinito tramite la piattaforma API di Sakana. [1][4]
- I prezzi delle API di Fugu Max v2 sono indicati a 1,00 dollaro per un milione di token di input, 4,50 dollari per un milione di token di output e 0,10 dollari per un milione di token di input memorizzati nella cache. [4][6]
- Sakana AI ha offerto un credito API promozionale di 10 dollari fino al 31 gennaio 2027, segnalato da ITmedia come disponibile per i primi 5.000 account. [1][6]

## Cronologia

- 2026-09-11: Sakana AI introduce il modello di orchestrazione Fugu Max. [3]
- 2026-12-15: Sakana AI rilascia Sakana Code (app desktop e CLI) sotto licenza Apache 2.0 insieme a Fugu Max v2 sulla piattaforma API di Sakana. [1][2][5]
- 2027-01-31: Data di scadenza programmata per la promozione di 10 dollari di crediti API gratuiti al lancio. [1][6]

## Fonti

1. Sakana Code Release. Sakana AI. pubblicato 2026-12-15. https://sakana.ai/sakana-code-release/ (verificato 2026-12-17; tier 3: official site)
2. SakanaAI/SakanaCode GitHub Repository. GitHub. https://github.com/SakanaAI/SakanaCode (verificato 2026-12-17; tier 3: official site)
3. Fugu Max Release. Sakana AI. pubblicato 2026-09-11. https://sakana.ai/fugu-max-release/ (verificato 2026-12-17; tier 3: official site)
4. Sakana API Platform Models. Sakana AI. https://console.sakana.ai/models (verificato 2026-12-17; tier 3: official site)
5. Sakana AI releases open-source coding agent harness Sakana Code. Impress Watch (AI Watch). pubblicato 2026-12-15. https://ai.watch.impress.co.jp/docs/news/2164954.html (verificato 2026-12-17; tier 2: academic or news)
6. Sakana AI launches Sakana Code with Fugu Max v2 and API credit campaign. ITmedia AI+. pubblicato 2026-12-15. https://www.itmedia.co.jp/aiplus/article/2612/15/2000004039/ (verificato 2026-12-17; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Sakana Code." Versione 6ab912a4, 2026-12-17. https://mimirwiki.com/it/wiki/sakana-code
---

Canonical page: [https://mimirwiki.com/it/wiki/sakana-code](https://mimirwiki.com/it/wiki/sakana-code)
