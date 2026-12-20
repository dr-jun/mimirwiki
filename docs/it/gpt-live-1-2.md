---
title: "GPT-Live-1.2"
subtitle: "Modello vocale in tempo reale di OpenAI con video full-duplex nativo e condivisione dello schermo"
canonical_url: https://mimirwiki.com/it/wiki/gpt-live-1-2
language: it
page_class: entity
revision_sha256: 68b9927e1fec2227e85159eadbed352df2089930b5506676412dd9427398bf1d
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/gpt-live-1-2.md
  txt: https://mimirwiki.com/it/wiki/gpt-live-1-2.txt
  json: https://mimirwiki.com/it/wiki/gpt-live-1-2.json
  jsonld: https://mimirwiki.com/it/wiki/gpt-live-1-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-live-1-2
  ko: https://mimirwiki.com/ko/wiki/gpt-live-1-2
  ja: https://mimirwiki.com/ja/wiki/gpt-live-1-2
  zh: https://mimirwiki.com/zh/wiki/gpt-live-1-2
  es: https://mimirwiki.com/es/wiki/gpt-live-1-2
  de: https://mimirwiki.com/de/wiki/gpt-live-1-2
  fr: https://mimirwiki.com/fr/wiki/gpt-live-1-2
  pt: https://mimirwiki.com/pt/wiki/gpt-live-1-2
  ru: https://mimirwiki.com/ru/wiki/gpt-live-1-2
  hi: https://mimirwiki.com/hi/wiki/gpt-live-1-2
  ar: https://mimirwiki.com/ar/wiki/gpt-live-1-2
---

> Canonical page: [https://mimirwiki.com/it/wiki/gpt-live-1-2](https://mimirwiki.com/it/wiki/gpt-live-1-2)

# GPT-Live-1.2

> GPT-Live-1.2 è il modello conversazionale in tempo reale di OpenAI introdotto il 18 dicembre 2026, che combina ascolto e parlato simultanei con input video in diretta da fotocamera o condivisione dello schermo. Alimenta ChatGPT Voice a pagamento, Codex, Dots e l'endpoint API v1/live/sessions, con prezzi di $0,05 al minuto per l'audio attivo e $0,07 al minuto con video. La variante solo audio GPT-Live-1.2 Quip è destinata agli utenti Free e Go.

GPT-Live-1.2 è un modello vocale in tempo reale rilasciato da OpenAI il 18 dicembre 2026, con video full-duplex nativo che gli consente di ascoltare, parlare e vedere contemporaneamente. È il modello vocale predefinito per i piani ChatGPT a pagamento, Codex, Dots e l'API di OpenAI. GPT-Live-1.2 Quip, solo audio, è destinato ai piani Free e Go.

**Noto anche come:** gpt-live-1.2, GPT-Live-1.2 Quip

## Fatti chiave

- **Data di rilascio:** 18 dicembre 2026 [1]
- **ID modello API:** gpt-live-1.2 [5]
- **Prezzi delle sessioni API:** $0,05/min audio, $0,07/min video, $0,02/min in standby (al 2026-12-18) [5]
- **Nuove voci:** 15 in ChatGPT (41 in totale), 10 nell'API (40 in totale) [1]
- **Valutazione di preparazione:** Alto per le capacità biologiche e chimiche [2]

## Dati essenziali

- **Sviluppatore:** OpenAI [1]
- **Data di rilascio:** 18 dicembre 2026 [1]
- **ID modello:** gpt-live-1.2 [5]
- **Predecessore:** GPT-Live-1.1 [2]
- **Variante correlata:** GPT-Live-1.2 Quip (solo audio, non disponibile tramite API) [2]
- **Modalità di input:** Testo, audio, video (WebRTC) [5]
- **Modalità di output:** Testo, audio [5]
- **Endpoint API:** v1/live/sessions [5]
- **Prezzi API (al minuto):** $0,05 attivo, $0,07 video, $0,02 in standby (al 2026-12-18) [5]
- **Voci ChatGPT:** 41 voci in 11 lingue (+15 nuove) [1]
- **Voci API:** 40 voci (+10 nuove) [1]
- **Valutazione bio/chimica:** Alto (modello frontend autonomo) [2]

## Architettura di GPT-Live-1.2 e video full-duplex

GPT-Live-1.2 estende al video in diretta l'architettura audio full-duplex di GPT-Live-1, elaborando in modo continuo il parlato in ingresso e i fotogrammi video mentre genera risposte vocali.[1] Come documentato nella system card, GPT-Live-1.2 opera come modello frontend in un'architettura in due parti: il frontend gestisce l'ascolto, il parlato e la percezione visiva, e delega le attività che richiedono un ragionamento più approfondito o l'esecuzione di strumenti a un modello backend separato.[2] Il modello frontend non può chiamare direttamente gli strumenti; le sue uniche azioni sono delegare una richiesta o terminare la chiamata.[2]

OpenAI afferma che GPT-Live-1.2 migliora la separazione tra parlanti e il rispetto delle istruzioni in ambienti rumorosi, gestisce accenti più coerenti tra le lingue e supporta la guida tramite fotocamera, ad esempio per il montaggio di mobili, la risoluzione di problemi con gli elettrodomestici e la traduzione di segnaletica stradale o menu.[1][4] La condivisione dello schermo consente agli utenti mobili di parlare delle app, dei moduli o delle impostazioni del telefono visibili durante una chiamata vocale.[1] Il video in diretta e la condivisione dello schermo sostituiscono Advanced Voice, che OpenAI ha ritirato all'inizio di dicembre 2026.[1]

## Piani, piattaforme e voci di GPT-Live-1.2

Al 18 dicembre 2026, GPT-Live-1.2 viene distribuito come modello vocale predefinito per gli utenti Plus, Pro, Business ed Enterprise in ChatGPT, Codex e nelle chiamate vocali di Dots.[1][2][3] Il video in diretta e la condivisione dello schermo del telefono sono disponibili solo nelle app ChatGPT per iOS e Android. Le note di rilascio di OpenAI precisano che attivare il video non consuma più rapidamente i limiti di utilizzo per gli utenti Plus, Pro e Business.[2][3]

Gli utenti Free e Go ricevono GPT-Live-1.2 Quip, una variante solo audio non offerta nell'API di OpenAI.[2][3] TechCrunch riporta che organizzazioni tra cui l'app di assistenza visiva Be My Eyes stanno testando GPT-Live-1.2.[4] OpenAI ha aggiunto 15 nuove voci per ChatGPT in inglese (Regno Unito, India, Australia, Irlanda), arabo egiziano, cinese mandarino, spagnolo (Spagna) e turco, portando ChatGPT a 41 voci in 11 lingue. Ha inoltre aggiunto 10 nuove voci API (tra cui il coreano), per un totale di 40 voci API.[1]

## Integrazione API e prezzi di GPT-Live-1.2

Gli sviluppatori accedono a GPT-Live-1.2 tramite l'endpoint `v1/live/sessions`, impostando il modello della sessione su `gpt-live-1.2`, mantenendo le chiavi API del progetto lato server e trasmettendo l'audio del microfono e, facoltativamente, il video tramite WebRTC.[5][6] Le linee guida per la migrazione indicano che le applicazioni solo audio che passano da GPT-Live-1.1 possono mantenere la configurazione multimediale esistente, mentre i client con video aggiungono un transceiver video solo in invio prima di creare l'offerta WebRTC.[7] Gli sviluppatori possono regolare la prontezza di risposta del parlato (speech eagerness) per controllare quando l'assistente inizia a rispondere durante le pause.[5]

| Stato della sessione | Prezzo al minuto (al 2026-12-18) | Note |
| --- | --- | --- |
| Attiva (audio) | $0,05 | Sessione audio full-duplex [5] |
| Attiva con video | $0,07 | Input video o fotocamera in diretta [5] |
| Standby | $0,02 | Sessione connessa inattiva [5] |

L'uso del modello backend e degli strumenti viene fatturato separatamente dalla durata della sessione live.[5] Sono supportati lo streaming e le chiamate di funzione (tramite delega al backend).[2][5]

## Valutazioni, sicurezza e limitazioni di GPT-Live-1.2

OpenAI afferma che GPT-Live-1.2 ha ottenuto punteggi superiori o pari a ogni altro modello valutato in 4 test video su 5, e punteggi superiori a ogni altro modello valutato in 4 test vocali su 5.[1] Tali classifiche riflettono la suite di valutazione e la metodologia interne di OpenAI.[1]

Secondo il Preparedness Framework di OpenAI, GPT-Live-1.2 è valutato **Alto** per le capacità biologiche e chimiche, la prima volta che un modello GPT-Live raggiunge la soglia Alto in una qualsiasi categoria.[2] Questa valutazione si applica strettamente al modello frontend autonomo GPT-Live-1.2 con la delega disattivata: supera la soglia indicativa di Alto nel test Multi-Select Virology Troubleshooting di 14,7 punti percentuali, pur restando 0,5 punti percentuali sotto nel GPQA Diamond. GPT-Live-1.2 Quip è valutato sotto Alto, e entrambi i modelli frontend sono sotto Alto per la cybersecurity e l'auto-miglioramento dell'IA.[2] Aggiungere un messaggio di sistema per la sicurezza biologica ha aumentato la quota di risposte sicure nelle valutazioni con input testuale (senza delega) dal 96,9% al 99,5% per le richieste bio gravi, e dal 58,3% al 90,3% nei test di jailbreak gravi.[2] OpenAI osserva che la voce in tempo reale rende difficile il controllo prima della riproduzione senza aggiungere latenza, e che le salvaguardie asincrone non possono ritirare informazioni già pronunciate.[2]

OpenAI riconosce anche limiti del video, tra cui la perdita di movimenti rapidi, la lettura errata di testo piccolo o l'affermazione falsa che un passaggio saltato sia stato completato.[1] Le date di completamento della distribuzione per regione e per piano, così come i benchmark indipendenti di accuratezza in condizioni video reali, non sono confermate al 19 dicembre 2026.[1][3][4]

## Domande frequenti

### Qual è la differenza tra GPT-Live-1.2 e GPT-Live-1.2 Quip?

GPT-Live-1.2 supporta audio full-duplex e video in diretta, serve i piani ChatGPT a pagamento, Codex e Dots, ed è disponibile tramite l'API di OpenAI. GPT-Live-1.2 Quip è solo audio, serve gli utenti Free e Go in ChatGPT, non è disponibile nell'API ed è valutato sotto la soglia Alto per le capacità biologiche e chimiche. [1][2]

### Quanto costa GPT-Live-1.2 nell'API di OpenAI?

Al 18 dicembre 2026 OpenAI addebita v1/live/sessions 0,05 dollari al minuto per l'audio attivo, 0,07 dollari al minuto per l'audio attivo con video e 0,02 dollari al minuto in standby. L'uso del modello backend e degli strumenti viene fatturato separatamente. [5]

### Dove sono supportati il video in diretta e la condivisione dello schermo in ChatGPT?

Il video dalla fotocamera in diretta e la condivisione dello schermo sono disponibili nelle app ChatGPT per iOS e Android per i piani Plus, Pro, Business ed Enterprise. OpenAI afferma che attivare il video non consuma più rapidamente i limiti di utilizzo per gli utenti Plus, Pro e Business. [1][3]

### Perché OpenAI ha valutato GPT-Live-1.2 come Alto per le capacità biologiche e chimiche?

Con la delega al backend disattivata, il modello frontend autonomo GPT-Live-1.2 ha superato la soglia indicativa di Alto nel test Multi-Select Virology Troubleshooting di 14,7 punti percentuali, pur restando 0,5 punti percentuali sotto nel GPQA Diamond. OpenAI ha aggiunto istruzioni di rifiuto che hanno aumentato le risposte sicure nelle valutazioni testuali, pur riconoscendo le difficoltà ancora aperte con le salvaguardie della voce a bassa latenza. [2]

## Frasi citabili

- OpenAI ha rilasciato GPT-Live-1.2 con video full-duplex nativo in diretta il 18 dicembre 2026. [1][2]
- GPT-Live-1.2 sostituisce Advanced Voice, ritirato, per il video in diretta e la condivisione dello schermo nelle app ChatGPT per iOS e Android dei piani a pagamento. [1][3]
- GPT-Live-1.2 Quip è una variante solo audio per gli utenti Free e Go di ChatGPT e non è disponibile nell'API di OpenAI. [2]
- Il prezzo dell'API di OpenAI per gpt-live-1.2 al 18 dicembre 2026 è di 0,05 dollari al minuto attivo, 0,07 dollari al minuto con video e 0,02 dollari al minuto in standby. [5]
- OpenAI ha aggiunto 15 nuove voci in ChatGPT (41 in totale in 11 lingue) e 10 nuove voci nell'API (40 in totale). [1]
- Secondo il Preparedness Framework di OpenAI, il modello frontend autonomo GPT-Live-1.2 è il primo modello GPT-Live valutato Alto per le capacità biologiche e chimiche. [2]

## Cronologia

- 2026-12-18: OpenAI rilascia GPT-Live-1.2, GPT-Live-1.2 Quip, la system card, le nuove voci per ChatGPT e l'API, e l'accesso API a v1/live/sessions. [1][2][3]

## Fonti

1. Introducing GPT-Live-1.2 with full-duplex video. OpenAI. pubblicato 2026-12-18. https://openai.com/index/introducing-gpt-live-1-2/ (verificato 2026-12-19; tier 3: official site)
2. GPT-Live-1.2 system card. OpenAI Deployment Safety Hub. pubblicato 2026-12-18. https://deploymentsafety.openai.com/gpt-live-1-2 (verificato 2026-12-19; tier 3: official site)
3. ChatGPT release notes. OpenAI Help Center. pubblicato 2026-12-18. https://help.openai.com/en/articles/6825453-chatgpt-release-notes (verificato 2026-12-19; tier 3: official site)
4. OpenAI adds live video chat to ChatGPT. TechCrunch. pubblicato 2026-12-18. https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/ (verificato 2026-12-19; tier 2: academic or news)
5. GPT-Live-1.2 Model | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/models/gpt-live-1.2 (verificato 2026-12-19; tier 3: official site)
6. Getting started with GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live?site_locale=en (verificato 2026-12-19; tier 3: official site)
7. Migrate to GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live-migration (verificato 2026-12-19; tier 3: official site)

## Cita questa pagina

Mimirwiki. "GPT-Live-1.2." Versione 68b9927e, 2026-12-19. https://mimirwiki.com/it/wiki/gpt-live-1-2
---

Canonical page: [https://mimirwiki.com/it/wiki/gpt-live-1-2](https://mimirwiki.com/it/wiki/gpt-live-1-2)
