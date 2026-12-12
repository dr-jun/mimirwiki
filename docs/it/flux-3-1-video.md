---
title: "FLUX 3.1 Video"
subtitle: "Modello di IA multimodale di Black Forest Labs per la generazione e la modifica di video a partire da riferimenti"
canonical_url: https://mimirwiki.com/it/wiki/flux-3-1-video
language: it
page_class: entity
revision_sha256: b50f7ae788c763c8721cc48a2e3d2a74ca566e98b74b34f7abc4fd77a62d5764
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/flux-3-1-video.md
  txt: https://mimirwiki.com/it/wiki/flux-3-1-video.txt
  json: https://mimirwiki.com/it/wiki/flux-3-1-video.json
  jsonld: https://mimirwiki.com/it/wiki/flux-3-1-video.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-video
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-video
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-video
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-video
  es: https://mimirwiki.com/es/wiki/flux-3-1-video
  de: https://mimirwiki.com/de/wiki/flux-3-1-video
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-video
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-video
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-video
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-video
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-video
---

> Canonical page: [https://mimirwiki.com/it/wiki/flux-3-1-video](https://mimirwiki.com/it/wiki/flux-3-1-video)

# FLUX 3.1 Video

> FLUX 3.1 Video è il modello video di IA pubblicato da Black Forest Labs il 9 dicembre 2026. Succede a FLUX 3 Video (agosto 2026) ed è distinto da FLUX 3.1 Image. Un unico endpoint consente di generare video da testo, immagini o fino a 8 riferimenti complessivi tra immagini, video e audio, di trasferire il movimento da un video guida e di modificare video tramite prompt. Ogni video include l'audio. Le tariffe API partono da 0,05 USD al secondo con la promozione di lancio valida fino al 23 dicembre 2026.

FLUX 3.1 Video è un modello di IA multimodale per la generazione e la modifica di video a partire da riferimenti, pubblicato da Black Forest Labs il 9 dicembre 2026. Accetta combinazioni di immagini, clip video e tracce audio in un'unica richiesta per generare video da 5 a 20 secondi con audio sincronizzato e risoluzioni da 720p a 4K.

**Noto anche come:** Black Forest Labs FLUX 3.1 Video, API di FLUX 3.1 Video

## Fatti chiave

- **Sviluppatore:** Black Forest Labs [1]
- **Data di rilascio:** 2026-12-09 [5]
- **Durata e risoluzione delle clip:** Da 5 a 20 secondi; 720p, 1080p, 1440p/2K, 4K [2]
- **Input di riferimento:** Fino a 8 riferimenti complessivi tra immagini, clip video e audio [2]
- **Tariffe API promozionali:** Da 0,05 a 0,22 USD al secondo (sconto del 50% fino al 23 dicembre 2026) (al 2026-12-11) [2]

## Dati essenziali

- **Nome del modello:** FLUX 3.1 Video [1]
- **Sviluppatore:** Black Forest Labs [1]
- **Data di rilascio:** 2026-12-09 [5]
- **Predecessore:** FLUX 3 Video (rilasciato il 4 agosto 2026) [4]
- **Modalità di input:** Testo, immagini, video e audio (fino a 8 riferimenti) [2]
- **Formato di output:** Video MP4 con audio (da 5 a 20 secondi) [2]
- **Risoluzioni supportate:** 720p, 1080p, 1440p/2K, 4K [2]
- **Rapporti d'aspetto:** 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1, 9:21 [3]
- **Canali di distribuzione:** API di BFL, fal, OpenRouter, Havincy [2]
- **Generazione dell'audio:** Sempre inclusa (non disattivabile su Havincy) [6]

## Rilascio di FLUX 3.1 Video e modelli precedenti

Black Forest Labs ha rilasciato FLUX 3.1 Video il 9 dicembre 2026 tramite la propria API e piattaforme partner tra cui fal, OpenRouter e Havincy.[1][2][5][6] Il modello segue il rilascio pubblico di FLUX 3 Video del 4 agosto 2026, che ha introdotto la generazione di video di 20 secondi a partire da testo o immagini con audio nativo. È un prodotto distinto da [FLUX 3.1 Image](https://mimirwiki.com/it/wiki/flux-3-1-image).[4][6]

FLUX 3.1 Video gestisce la generazione e la modifica tramite un unico endpoint, che determina l'operazione da eseguire in base agli input forniti.[1][2] Le operazioni supportate comprendono la generazione di video da più riferimenti, da testo o da immagini, la prova virtuale di capi per cataloghi di commercio elettronico, il trasferimento del movimento da un video guida e la modifica di video tramite prompt.[1][2]

## Input di riferimento e specifiche tecniche di FLUX 3.1 Video

FLUX 3.1 Video accetta fino a 8 riferimenti complessivi tra immagini, clip video e tracce audio in un'unica richiesta. Nei prompt è possibile richiamare direttamente i singoli elementi, per esempio come «immagine 1», «video 1» o «audio 1».[2][6] Secondo Black Forest Labs, il modello mantiene coerenti i volti dei personaggi, l'abbigliamento e l'aspetto dei prodotti da un'inquadratura all'altra. Può inoltre ricavare i movimenti e la loro scansione temporale da un video guida, sostituendo l'interprete o l'ambientazione con soggetti tratti dalle immagini di riferimento.[1][2]

Le clip generate durano da 5 a 20 secondi, con incrementi di un secondo. Sono disponibili otto rapporti d'aspetto (21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 2:1 e 9:21) e quattro risoluzioni (720p, 1080p, 1440p o 2K, e 4K).[2][3] La documentazione della piattaforma partner Havincy precisa che i video in 1080p e 4K vengono generati a 720p e poi convertiti alla risoluzione finale tramite upscaling, che di ogni clip video di riferimento vengono usati solo i primi 20 secondi e che la generazione dell'audio è sempre inclusa.[6]

## Tariffe di FLUX 3.1 Video e prestazioni dichiarate dal produttore

All'11 dicembre 2026, fal e OpenRouter fatturano FLUX 3.1 Video per secondo di video generato, senza addebiti separati per immagini, clip o audio di riferimento. Su fal è previsto uno sconto di lancio del 50% fino al 23 dicembre 2026.[2][3] Le tariffe standard di listino su fal variano da 0,10 a 0,44 USD al secondo in base all'operazione, alla modalità e alla risoluzione.[2][6]

| Modalità e operazione | 720p (promozione / listino) | 1080p (promozione / listino) | 1440p / 2K (promozione / listino) | 4K (promozione / listino) |
| --- | --- | --- | --- | --- |
| Da testo o immagine a video (rapida) | 0,05 / 0,10 USD | 0,10 / 0,20 USD | 0,13 / 0,26 USD | 0,195 / 0,39 USD |
| Da testo o immagine a video (qualità) | 0,06 / 0,12 USD | 0,11 / 0,22 USD | 0,14 / 0,28 USD | 0,205 / 0,41 USD |
| Da riferimenti a video (rapida) | 0,055 / 0,11 USD | 0,105 / 0,21 USD | 0,14 / 0,28 USD | 0,21 / 0,42 USD |
| Da riferimenti a video (qualità) | 0,065 / 0,13 USD | 0,115 / 0,23 USD | 0,15 / 0,30 USD | 0,22 / 0,44 USD |

Su Havincy il costo parte da 90 crediti per una clip di 5 secondi a 720p.[6] Nell'annuncio di lancio, Black Forest Labs ha riferito che il 9 dicembre 2026 FLUX 3.1 Video ha esordito al primo posto in entrambe le classifiche di Design Arena by Intelligence per la generazione di video da riferimenti. In modalità qualità, il modello ha generato in 28,1 secondi un video di 5 secondi a 720p a partire da due immagini di riferimento. L'azienda ha indicato una velocità superiore a 2,4 volte quella media dei modelli.[1]

## Condizioni d'uso dell'API di FLUX 3.1 Video e aspetti da confermare

In una nota informativa del 10 dicembre 2026, la European Generative Film Association (EuGFA) ha osservato che la generazione di video da riferimenti richiede il caricamento di foto di scena, filmati o registrazioni vocali. Ha richiamato la sezione 2(b) delle condizioni del servizio API di Black Forest Labs per l'UE, aggiornate il 26 agosto 2026, che accorda all'azienda una licenza perpetua, irrevocabile, mondiale, non esclusiva e sublicenziabile sugli input e sugli output, con il diritto di usarli per addestrare e migliorare i propri modelli di IA.[5] EuGFA ha inoltre osservato che la pagina di lancio non specificava come i contenuti prodotti fossero contrassegnati come generati dall'IA ai sensi dell'articolo 50 del regolamento dell'UE sull'intelligenza artificiale (AI Act). Nella scheda comparativa relativa all'accesso tramite la propria API, OpenRouter riporta la voce «Nessun addestramento sui prompt: sì» («No prompt training: Yes»).[3][5]

Black Forest Labs dichiara che le aziende possono ottenere in licenza i pesi dei modelli FLUX per il fine-tuning. All'11 dicembre 2026, la documentazione pubblica non precisa se siano disponibili i pesi di FLUX 3.1 Video per l'esecuzione su infrastrutture proprie, né quali siano le condizioni di licenza commerciale del modello. Oltre alla classifica di Design Arena citata dal produttore, non risultano pubblicate valutazioni indipendenti e riproducibili della qualità.[1][5]

## Domande frequenti

### Quali input può combinare FLUX 3.1 Video in un'unica richiesta?

FLUX 3.1 Video può combinare fino a 8 riferimenti complessivi tra immagini, clip video e tracce audio in un'unica richiesta, insieme a prompt testuali che richiamano i singoli input, per esempio come «immagine 1», «video 1» o «audio 1». [1][2]

### Quanto costa FLUX 3.1 Video al secondo?

All'11 dicembre 2026, le tariffe promozionali di lancio su fal e OpenRouter vanno da 0,05 USD al secondo per la generazione rapida a 720p da testo o immagine a 0,22 USD al secondo per la generazione da riferimenti in modalità qualità a 4K. Lo sconto del 50% sulle tariffe di listino, comprese tra 0,10 e 0,44 USD al secondo, è valido fino al 23 dicembre 2026. [2][3]

### In che cosa si distingue FLUX 3.1 Video da FLUX 3 Video e FLUX 3.1 Image?

FLUX 3.1 Video succede a FLUX 3 Video, rilasciato il 4 agosto 2026, e aggiunge in un unico endpoint la generazione di video da più riferimenti, il trasferimento del movimento da un video guida, la modifica di video e l'output in 4K tramite upscaling. È un modello video distinto da FLUX 3.1 Image. [1][4][6]

### Che cosa ha osservato EuGFA sulle condizioni dell'API di Black Forest Labs per FLUX 3.1 Video nell'UE?

Il 10 dicembre 2026 EuGFA ha riferito che la sezione 2(b) delle condizioni del servizio API di Black Forest Labs per l'UE, aggiornate il 26 agosto 2026, consente all'azienda di usare gli input caricati e gli output per addestrare e migliorare i propri modelli di IA. Le condizioni non menzionano la possibilità di escludere i propri contenuti da tale uso. [5]

## Frasi citabili

- Black Forest Labs ha rilasciato FLUX 3.1 Video il 9 dicembre 2026 come modello unico per la generazione di video da riferimenti, testo o immagini e per la modifica di video. [1][5]
- FLUX 3.1 Video accetta fino a 8 riferimenti complessivi tra immagini, video e audio per richiesta e genera video con audio da 5 a 20 secondi, con risoluzioni da 720p a 4K. [2][6]
- All'11 dicembre 2026, su fal FLUX 3.1 Video costa da 0,05 a 0,22 USD per secondo di video generato, con uno sconto di lancio del 50% valido fino al 23 dicembre 2026. Le tariffe di listino vanno da 0,10 a 0,44 USD al secondo. [2]
- Black Forest Labs ha riferito che il 9 dicembre 2026 FLUX 3.1 Video si è classificato al primo posto nelle classifiche di Design Arena per la generazione di video da riferimenti e ha prodotto in 28,1 secondi una clip di 5 secondi a 720p partendo da due riferimenti. [1]
- EuGFA ha sottolineato che le condizioni del servizio API di Black Forest Labs per l'UE del 26 agosto 2026 concedono una licenza per l'utilizzo degli input caricati e degli output nell'addestramento dei modelli di IA. [5]

## Cronologia

- 2026-08-04: Black Forest Labs rende FLUX 3 Video disponibile al pubblico per la generazione di video da testo e da immagini con audio nativo. [4]
- 2026-08-26: Black Forest Labs aggiorna le condizioni del servizio API per l'UE, successivamente citate da EuGFA in relazione al caricamento di materiali di riferimento in FLUX 3.1 Video. [5]
- 2026-12-09: Black Forest Labs rilascia FLUX 3.1 Video tramite la propria API e piattaforme partner, tra cui fal. [5][6]
- 2026-12-10: EuGFA pubblica una nota informativa sulle tariffe di FLUX 3.1 Video e sulle condizioni dell'API per l'UE, mentre Havincy annuncia la disponibilità del modello nel proprio studio video. [5][6]

## Fonti

1. FLUX 3.1 Video: Ranked #1 for reference-to-video | Black Forest Labs. Black Forest Labs. https://bfl.ai/blog/flux-3-1-video (verificato 2026-12-11; tier 3: official site)
2. FLUX 3.1 AI Video Generator by Black Forest Labs | fal. fal. https://fal.ai/flux-3.1-video (verificato 2026-12-11; tier 3: official site)
3. FLUX 3.1 Video vs FLUX Video Edit - AI Model Comparison | OpenRouter. OpenRouter. https://openrouter.ai/compare/black-forest-labs/flux-3-1-video/black-forest-labs/flux-video-edit (verificato 2026-12-11; tier 3: official site)
4. FLUX 3 Video, Part 1: Generation | Black Forest Labs. Black Forest Labs. pubblicato 2026-08-04. https://bfl.ai/blog/flux-3-video (verificato 2026-12-11; tier 3: official site)
5. Black Forest Labs' FLUX 3.1 Video builds shots from makers' own references. EuGFA. pubblicato 2026-12-10. https://eugfa.org/briefing/flux-3-1-video-terms (verificato 2026-12-11; tier 2: academic or news)
6. FLUX 3.1 Video is live on Havincy: Black Forest Labs' newest. Havincy. pubblicato 2026-12-10. https://havincy.com/blog/flux-3-1-video-live-on-havincy (verificato 2026-12-11; tier 3: official site)

## Cita questa pagina

Mimirwiki. "FLUX 3.1 Video." Versione b50f7ae7, 2026-12-11. https://mimirwiki.com/it/wiki/flux-3-1-video
---

Canonical page: [https://mimirwiki.com/it/wiki/flux-3-1-video](https://mimirwiki.com/it/wiki/flux-3-1-video)
