---
title: "Agnes Video 3.0 Preview"
subtitle: "Modello preliminare di generazione da testo a video di Agnes AI con output audio-video 1080p tramite API"
canonical_url: https://mimirwiki.com/it/wiki/agnes-video-3
language: it
page_class: entity
revision_sha256: 8da60b1090ca7376f12c3b71bfe5958fc1d5a1abe8265cc55130aca00812658c
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/agnes-video-3.md
  txt: https://mimirwiki.com/it/wiki/agnes-video-3.txt
  json: https://mimirwiki.com/it/wiki/agnes-video-3.json
  jsonld: https://mimirwiki.com/it/wiki/agnes-video-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/agnes-video-3
  ko: https://mimirwiki.com/ko/wiki/agnes-video-3
  ja: https://mimirwiki.com/ja/wiki/agnes-video-3
  zh: https://mimirwiki.com/zh/wiki/agnes-video-3
  es: https://mimirwiki.com/es/wiki/agnes-video-3
  de: https://mimirwiki.com/de/wiki/agnes-video-3
  fr: https://mimirwiki.com/fr/wiki/agnes-video-3
  pt: https://mimirwiki.com/pt/wiki/agnes-video-3
  ru: https://mimirwiki.com/ru/wiki/agnes-video-3
  hi: https://mimirwiki.com/hi/wiki/agnes-video-3
  ar: https://mimirwiki.com/ar/wiki/agnes-video-3
---

> Canonical page: [https://mimirwiki.com/it/wiki/agnes-video-3](https://mimirwiki.com/it/wiki/agnes-video-3)

# Agnes Video 3.0 Preview

> Nel dicembre 2026, Agnes AI ha annunciato che Agnes Video 3.0 Preview si è classificato al primo posto nella graduatoria da testo a video AA-Video-T2V v2.1 di Artificial Analysis con un punteggio Elo di 1.178 su 6.362 voti comparativi a coppie in cieco. La documentazione ufficiale dell'API indica un prezzo di listino di 0,08 USD al secondo (4,80 USD al minuto) per la generazione da testo a video a 1080p, mentre analisi indipendenti degli sviluppatori segnalano vincoli operativi quali il polling asincrono e i limiti di frequenza.

Agnes Video 3.0 Preview (ID modello: agnes-video-3.0-preview) è un modello preliminare di generazione da testo a video sviluppato da Agnes AI che produce video a 1080p con audio sincronizzato a partire da prompt testuali tramite un'API asincrona.

**Noto anche come:** agnes-video-3.0-preview, Agnes Video 3.0

## Fatti chiave

- **Sviluppatore:** Agnes AI [1]
- **ID modello API:** agnes-video-3.0-preview [1]
- **Risoluzione e prezzo di listino:** 1080p a 0,08 USD al secondo [1]
- **Posizione riportata:** 1° su AA-Video-T2V v2.1 (Elo 1.178) [2]
- **Modalità:** Da testo a video con audio [2]

## Dati essenziali

- **Nome del modello:** Agnes Video 3.0 Preview [1]
- **ID modello:** agnes-video-3.0-preview [1]
- **Sviluppatore:** Agnes AI [1]
- **Formato di uscita:** Video 1080p con audio (fino a 15 s) [4]
- **Prezzo di listino:** 0,08 USD/s (4,80 USD/min) [1]
- **Annuncio:** Dicembre 2026 [2]

## Capacità del modello e specifiche dell'API

Agnes Video 3.0 Preview (identificativo API `agnes-video-3.0-preview`) è il modello in fase preliminare di Agnes AI per la generazione di video a 1080p con sonoro a partire da prompt testuali.[1][2] La documentazione ufficiale riporta un prezzo di listino di 0,08 USD al secondo (pari a 0,40 USD per una clip di 5 secondi o 4,80 USD al minuto), con accesso prioritario fornito tramite crediti Agent Plan convertiti dal prezzo di listino.[1][4][6]

L'API opera in modo asincrono: gli sviluppatori inviano un'attività di creazione da testo a video ed effettuano il polling fino al completamento per recuperare il video generato.[1] I materiali informativi di Agnes AI indicano che il modello genera fino a 15 secondi di video con audio, mentre valutazioni tecniche indipendenti osservano che l'API preliminare supporta esclusivamente la generazione da testo a video.[4][5]

## Risultato nella classifica Artificial Analysis

In un comunicato stampa dell'11 dicembre 2026 diffuso tramite PR Newswire, Agnes AI ha dichiarato che il 9 dicembre 2026 Agnes Video 3.0 Preview ha raggiunto il primo posto nella classifica da testo a video AA-Video-T2V v2.1 di Artificial Analysis con un punteggio Elo di 1.178 basato su 6.362 voti comparativi a coppie in cieco.[2][3] In tale benchmark, i valutatori confrontano due video sonori generati dallo stesso prompt testuale senza conoscere i nomi dei modelli.[2]

Agnes AI ha riferito che al momento dell'annuncio il modello precedeva di sei punti Elo sia Utopai X sia Wan 3.0 e risultava primo in Illuminazione e Materiali (Lighting & Materials), Sincronizzazione Audio (Audio Synchronization) e in quattro delle dieci categorie di casi d'uso valutate.[2] Poiché la classifica di Artificial Analysis viene aggiornata continuamente man mano che si aggiungono nuovi modelli e voti, le graduatorie pubblicate rappresentano un'istantanea al momento della misurazione.[3]

## Vincoli di produzione e recensioni degli sviluppatori

Analisi indipendenti di sviluppatori pubblicate il 10 e il 12 dicembre 2026 hanno esaminato le differenze tra le posizioni in classifica e il comportamento dell'API in produzione.[4][6] Le analisi hanno evidenziato margini Elo ridotti ai vertici della classifica, variabilità dei piazzamenti per categoria, limiti di frequenza dell'API (segnalati tra 2 e 5 richieste al minuto a seconda del piano), timeout nel polling asincrono e fatturazione tramite conversione di crediti secondo le condizioni di Agent Plan.[1][4][6]

## Disponibilità generale e condizioni a lungo termine non confermate

Al 13 dicembre 2026, Agnes AI non ha ancora confermato la riproducibilità indipendente su suite esterne di valutazione video, la data di fine della fase preliminare né i prezzi, i limiti di frequenza e l'ampliamento delle funzionalità (come il supporto da immagine a video) successivi alla fase preliminare.[1][4]

## Domande frequenti

### Che cosa genera Agnes Video 3.0 Preview e quanto costa?

Agnes Video 3.0 Preview genera video a 1080p con audio sincronizzato da prompt testuali tramite l'API agnes-video-3.0-preview, a un prezzo di listino di 0,08 USD al secondo (0,40 USD per 5 secondi). [1][4]

### Che cosa ha misurato la classifica Artificial Analysis?

La classifica AA-Video-T2V v2.1 utilizza confronti umani a coppie in cieco su output da testo a video con audio. Nel dicembre 2026 Agnes AI ha riportato un punteggio Elo di 1.178 derivante da 6.362 voti. [2][3]

### In che modo le condizioni dell'API in produzione differiscono dalla classifica?

Mentre la classifica misura la preferenza visiva e sonora in confronti a coppie in cieco, l'utilizzo dell'API in produzione è soggetto a polling asincrono delle attività, limiti di frequenza, regole sui crediti Agent Plan e vincoli di input limitati al solo testo-video. [1][4][6]

### Quando Agnes Video 3.0 uscirà dalla fase preliminare?

Al 13 dicembre 2026, Agnes AI non ha annunciato una data di conclusione della fase preliminare né ha finalizzato prezzi e disponibilità successivi. [1][4]

## Frasi citabili

- Agnes Video 3.0 Preview (agnes-video-3.0-preview) è il modello preliminare da testo a video 1080p di Agnes AI, prezzato a 0,08 USD al secondo nella documentazione ufficiale dell'API. [1][4]
- Agnes AI ha annunciato che Agnes Video 3.0 Preview si è classificato primo nella graduatoria AA-Video-T2V v2.1 di Artificial Analysis con un punteggio Elo di 1.178 su 6.362 voti in cieco. [2][3]
- Nell'istantanea riportata di AA-Video-T2V v2.1, Agnes Video 3.0 Preview ha preceduto Utopai X e Wan 3.0 di sei punti Elo e si è posizionato al primo posto in Illuminazione e Materiali e Sincronizzazione Audio. [2]
- Recensioni indipendenti di sviluppatori hanno rilevato che l'uso in produzione comporta polling asincrono, limiti di frequenza dell'API, conversione dei crediti Agent Plan e supporto esclusivamente da testo a video. [1][4][6]

## Cronologia

- 2026-12-09: Agnes AI annuncia il raggiungimento del 1° posto di Agnes Video 3.0 Preview nella classifica da testo a video di Artificial Analysis (Elo 1.178). [2]
- 2026-12-10: Testate tecnologiche e pubblicazioni per sviluppatori analizzano parametri API, prezzo (0,08 USD/s) e limiti di frequenza di Agnes Video 3.0 Preview. [5][6]
- 2026-12-11: Agnes AI diffonde un comunicato su PR Newswire con i dettagli del benchmark AA-Video-T2V v2.1 basato su 6.362 voti. [2]
- 2026-12-12: Nureta pubblica un'analisi indipendente su prezzi, limiti e regole sui contenuti dell'API di Agnes Video 3.0 Preview. [4]

## Fonti

1. Agnes Video 3.0 Preview - Agnes-Ai Docs. Agnes AI. https://wiki.agnes-ai.com/en/docs/agnes-video-30-preview (verificato 2026-12-13; tier 3: official site)
2. Agnes Video 3.0 Preview Ranks #1 on the Artificial Analysis Text-to-Video Leaderboard. PR Newswire APAC (Agnes AI). pubblicato 2026-12-11. https://en.prnasia.com/releases/apac/agnes-video-3-0-preview-ranks-1-on-the-artificial-analysis-text-to-video-leaderboard-560292.shtml (verificato 2026-12-13; tier 3: official site)
3. Text-to-Video Leaderboard. Artificial Analysis. https://artificialanalysis.ai/video/leaderboard/text-to-video (verificato 2026-12-13; tier 2: academic or news)
4. Agnes Video 3.0 API: Price, Limits and Content Rules. Nureta Developer. pubblicato 2026-12-12. https://developer.nureta.ai/blog/agnes-video-3-api (verificato 2026-12-13; tier 2: academic or news)
5. Agnes Video 3.0 Preview Release Coverage. ITHome. pubblicato 2026-12-10. https://www.ithome.com/1/039/640.htm (verificato 2026-12-13; tier 2: academic or news)
6. Agnes Video 3.0 Takes #1 in Text-to-Video AI, With 5 API Catches. Developers Codex. pubblicato 2026-12-10. https://developerscodex.com/agnes-video-3-0-preview/ (verificato 2026-12-13; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Agnes Video 3.0 Preview." Versione 8da60b10, 2026-12-13. https://mimirwiki.com/it/wiki/agnes-video-3
---

Canonical page: [https://mimirwiki.com/it/wiki/agnes-video-3](https://mimirwiki.com/it/wiki/agnes-video-3)
