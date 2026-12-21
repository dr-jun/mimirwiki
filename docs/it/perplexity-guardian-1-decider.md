---
title: "Perplexity Guardian 1 Decider"
subtitle: "Modello decisionale per la cybersicurezza che valuta log e sessioni di agenti IA alla ricerca di violazioni delle policy"
canonical_url: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
language: it
page_class: entity
revision_sha256: cd9ab5dd5665d54ed4fc565581c9262e9cf6b3d78a021e155a4e1659b1405971
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
  ko: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
  ja: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
  zh: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
  es: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
  de: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
  fr: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
  pt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
  ru: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
  hi: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
  ar: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider)

# Perplexity Guardian 1 Decider

> Rilasciato a metà dicembre 2026 (changelog dell'API: 15 dicembre; copertura dell'annuncio pubblico: 16 dicembre), Guardian 1 Decider analizza log, sessioni di agenti, attività degli endpoint, messaggi di phishing e rischi di prompt injection con una finestra di contesto di 262.144 token. Costa 0,02 dollari per milione di token di input, con output gratuito, e funziona tramite POST /v1/decisions o con la Batch API asincrona. Le valutazioni autodichiarate mostrano un AUPRC di 0,9229 su un insieme interno di 5.463 casi e un AUPRC medio di 0,8136 su 48 benchmark esterni; non viene nominato alcun tester esterno pre-rilascio.

Perplexity Guardian 1 Decider (ID del modello: guardian-1-decider) è un modello decisionale per la cybersicurezza offerto tramite la Decisions API di Perplexity. Anziché generare testo, valuta log, sessioni di agenti IA o contenuti non attendibili rispetto a domande di policy formulate in linguaggio naturale e restituisce probabilità calibrate.

**Noto anche come:** guardian-1-decider, guardian-decider-latest, Perplexity Guardian

## Fatti chiave

- **ID modello e alias:** guardian-1-decider / guardian-decider-latest [1]
- **Date di rilascio API:** 15 dic 2026 (changelog); 16 dic (copertura stampa) (al 2026-12-16) [2]
- **Prezzo:** 0,02 dollari per 1M di token di input (output gratuito) [1]
- **Finestra di contesto:** 262.144 token (256K) [1]
- **Valutazione basata su SecDetect:** 0,9229 AUPRC (5.463 casi, autodichiarato) [8]

## Dati essenziali

- **Nome:** Guardian 1 Decider [1]
- **Sviluppatore:** Perplexity AI [1]
- **ID modello:** guardian-1-decider [1]
- **Alias dinamico:** guardian-decider-latest [1]
- **Endpoint:** POST /v1/decisions (live e Batch API) [1]
- **Finestra di contesto:** 262.144 token (stato + 1 domanda) [1]
- **Tipi di domanda:** noul, choice (≤255), score (≤10); nessun locate [1]
- **Prezzo:** 0,02 dollari / 1M di token di input; output gratuito [1]

## Panoramica e rilascio di Perplexity Guardian 1 Decider

Perplexity Guardian 1 Decider è il primo modello della famiglia di cybersicurezza Perplexity Guardian e funziona tramite la Decisions API di Perplexity (`POST /v1/decisions`).[1][8] Il changelog dell'API di Perplexity indica il supporto a `guardian-1-decider` a partire dal 15 dicembre 2026, mentre VentureBeat e TMC Insight riportano l'annuncio pubblico di Perplexity del 16 dicembre 2026.[2][7][8] A differenza dei modelli di chat generativi, un modello decisionale restituisce punteggi numerici tipizzati anziché testo in prosa, consentendo alle pipeline software di confrontare le probabilità con soglie fisse.[1][3]

I suoi usi principali documentati coprono cinque attività di screening della sicurezza: verifica della prompt injection su pagine web o output di strumenti, audit delle sessioni di agenti IA rispetto a dichiarazioni di policy, log di audit di cloud e identità, alberi dei processi degli endpoint e comandi shell, e verifica del phishing in entrata.[1] Perplexity consiglia ai team che implementano gate basati su soglie di fissare `guardian-1-decider` invece dell'alias dinamico `guardian-decider-latest`, perché le distribuzioni di probabilità possono cambiare tra una versione e l'altra.[1] VentureBeat ha osservato che, tra sei release di sicurezza IA esaminate alla fine del 2026, Guardian era l'unica offerta tramite un'API self-service.[7]

## API, prezzi e deployment di Perplexity Guardian 1 Decider

Guardian 1 Decider accetta stringhe, oggetti JSON o array come `state`, incluse le immagini, con una finestra di contesto di **262.144 token (256K)** che copre lo stato e una domanda; le richieste che superano questo limite falliscono con HTTP 400.[1] I formati di domanda supportati sono `noul` (probabilità sì/no da 0 a 1), `choice` (fino a 255 opzioni) e `score` (fino a 10 livelli ordinati).[1][3] Non supporta le domande di estrazione di span `locate`: se richieste, restituisce HTTP 400 con `"Locate is not enabled for this model"`.[1][2] Le chiamate live accettano `mode: "web_grounding"`, mentre si applicano i consueti schemi di avvio rapido della Decision API.[1][4]

Il prezzo del servizio in hosting è di **0,02 dollari per milione di token di input**, con output gratuito e nessuna commissione per richiesta, in linea con `pplx-decider-v1.3`.[1][8] Per i job asincroni, come il backfill dei log o gli audit notturni delle sessioni, la Batch API accetta file JSONL fino a 50.000 richieste `/v1/decisions` (768.000 byte per riga, escluse le immagini inline), con completamento previsto entro 24 ore; la modalità `mode` non è supportata in modalità batch e il limite di frequenza documentato è di 10 richieste al secondo.[1][2][5] Al contrario, lo strumento locale nella barra dei menu di Perplexity, **Decider for Mac**, esegue il modello generico da 4B `pplx-decider-flash-v1.2` su `http://127.0.0.1:8080/v1/decisions` anziché Guardian 1 Decider (e `pplx-decider-flash-v1.2` sull'API in hosting è programmato per la dismissione il 28 dicembre 2026).[2][6]

## Benchmark e stime dei costi di screening di Perplexity Guardian 1 Decider

Nella valutazione autodichiarata da Perplexity su 5.463 casi che contengono 2.342 violazioni di policy, Guardian 1 Decider ha ottenuto **0,9229 AUPRC** (area sotto la curva precisione-richiamo), davanti a `pplx-decider-v1.3` (0,8736) e Jev 1.14 (0,8164).[8] Il post del blog di Perplexity si riferiva all'intero insieme di 5.463 casi come SecDetect, ma un portavoce dell'azienda ha detto a VentureBeat che combina 4.463 casi interni di SecDetect con 1.000 casi BrowseSafe++.[7] Con falsi positivi limitati all'1%, Guardian ha rilevato 806 delle 2.342 violazioni (34,4%); con un tasso di falsi positivi del 5%, ne ha rilevate 1.759 (75,1%).[7][8] Nei 48 benchmark esterni di sicurezza eseguiti da Perplexity, i risultati erano molto più ravvicinati: Guardian ha ottenuto in media **0,8136 AUPRC**, contro 0,8120 di Claude Haiku 5.5 e 0,8063 di Decider v1.3.[7][8]

Perplexity ha inoltre pubblicato proiezioni interne dei costi di screening su 30 giorni, basate su quasi 11 miliardi di token di input distribuiti su circa 460.000 richieste offline eseguite tra il 10 novembre e il 3 dicembre 2026: **136 dollari** per Decider Flash v1.3, **272 dollari** per Guardian 1 Decider e Decider v1.3, **572 dollari** per Jev 1.14, **1.362 dollari** per Claude Haiku 5.5 e **27.235 dollari** per Claude Sonnet 5.5 (esclusi i costi di revisione umana e di indagine successiva).[8] Perplexity ha affermato che lo screening di oltre 250.000 sessioni di agenti costerebbe circa 217 dollari e che il suo triage interno ha segnalato 14.513 chiamate che hanno portato a 225 aggiornamenti delle regole di rilevamento integrati, riducendo del 90% il volume di alert della regola più rumorosa.[8]

## Limiti e aspetti non confermati di Perplexity Guardian 1 Decider

Revisori indipendenti hanno evidenziato lacune di trasparenza su test e governance del deployment. VentureBeat ha riferito che, sebbene un portavoce di Perplexity abbia affermato che consulenti esterni, partner e collaboratori hanno testato Guardian prima del lancio, Perplexity non ha nominato alcun tester esterno pre-rilascio e il suo benchmark interno SecDetect non ha una data di pubblicazione annunciata.[7] TMC Insight ha inoltre avvertito che i prezzi di inferenza bassi non tengono conto dei costi di triage degli analisti, e ha consigliato ai responsabili della sicurezza di verificare la gestione dei log sensibili (come token, password e dati personali) prima di trasmettere log di produzione a un'API in hosting.[8]

Al 21 dicembre 2026, l'architettura del modello di base, il numero di parametri, la composizione dei dati di addestramento e le riproduzioni indipendenti di terze parti dei punteggi di benchmark di Perplexity non sono stati divulgati nella documentazione e nelle fonti di notizie esaminate.[1][7][8]

## Domande frequenti

### Che cos'è Perplexity Guardian 1 Decider?

È un modello decisionale per la cybersicurezza offerto tramite la Decisions API di Perplexity (POST /v1/decisions) che valuta log, sessioni di agenti IA o contenuti non attendibili rispetto a domande sì/no, a scelta multipla o di punteggio formulate in linguaggio naturale, restituendo probabilità anziché testo generato. [1][3]

### Quanto costa Guardian 1 Decider e qual è il suo limite di contesto?

Costa 0,02 dollari per milione di token di input, con output gratuito e nessuna commissione per richiesta. La sua finestra di contesto è di 262.144 token (256K), che comprendono l'input dello stato e una domanda. [1]

### Guardian 1 Decider supporta le domande locate o funziona in Decider for Mac?

No in entrambi i casi. Guardian 1 Decider restituisce HTTP 400 per le domande di estrazione di span locate, e Decider for Mac esegue localmente il modello separato pplx-decider-flash-v1.2 da 4B, non Guardian 1 Decider. [1][6]

### Come si è comportato Guardian 1 Decider nei benchmark?

Nelle valutazioni eseguite da Perplexity, ha ottenuto 0,9229 AUPRC su un insieme di 5.463 casi (4.463 casi SecDetect più 1.000 casi BrowseSafe++, secondo un portavoce citato da VentureBeat) e un AUPRC medio di 0,8136 su 48 benchmark esterni, molto vicino a Claude Haiku 5.5 con 0,8120. [7][8]

### Le valutazioni di Guardian 1 Decider sono state verificate in modo indipendente?

No. VentureBeat non ha riportato alcun tester esterno pre-rilascio nominato né alcuna riproduzione di terze parti al 18 dicembre 2026, e SecDetect non ha una data di pubblicazione pubblica annunciata. [7]

## Frasi citabili

- Il changelog dell'API di Perplexity ha aggiunto il supporto a guardian-1-decider a partire dal 15 dicembre 2026, mentre VentureBeat e TMC Insight hanno riportato il suo annuncio pubblico il 16 dicembre 2026. [2][7][8]
- Guardian 1 Decider costa 0,02 dollari per milione di token di input, con output gratuito, e ha una finestra di contesto di 262.144 token. [1]
- Guardian 1 Decider risponde a domande noul, choice (fino a 255 opzioni) e score (fino a 10 livelli), e rifiuta le domande locate con HTTP 400. [1][2]
- Nella valutazione di Perplexity su 5.463 casi (2.342 violazioni), Guardian 1 Decider ha ottenuto 0,9229 AUPRC, rilevando il 34,4% delle violazioni con un tasso di falsi positivi dell'1% e il 75,1% con un tasso del 5%. [7][8]
- Nei 48 benchmark esterni di sicurezza eseguiti da Perplexity, Guardian 1 Decider ha ottenuto in media 0,8136 AUPRC, contro 0,8120 di Claude Haiku 5.5. [7][8]
- Perplexity non ha nominato alcun tester esterno pre-rilascio per Guardian 1 Decider, e SecDetect non ha una data di pubblicazione annunciata. [7]

## Cronologia

- 2026-11-10: Inizio della finestra di carico di lavoro offline interna di Perplexity (fino al 3 dicembre) usata per le proiezioni dei costi. [8]
- 2026-12-15: Il changelog dell'API di Perplexity elenca la disponibilità di guardian-1-decider sulla Decisions API. [2]
- 2026-12-16: VentureBeat e TMC Insight riportano l'annuncio pubblico di Perplexity di Guardian 1 Decider. [7][8]
- 2026-12-18: VentureBeat pubblica un confronto degli audit di sei modelli di sicurezza IA, rilevando l'API self-service di Guardian e i tester non nominati. [7]
- 2026-12-28: Data di dismissione programmata per l'API in hosting pplx-decider-flash-v1.2 (non correlata a Guardian 1 Decider). [2]

## Fonti

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (verificato 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. pubblicato 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (verificato 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (verificato 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (verificato 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (verificato 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (verificato 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. pubblicato 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (verificato 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. pubblicato 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (verificato 2026-12-21; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Perplexity Guardian 1 Decider." Versione cd9ab5dd, 2026-12-21. https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider)
