---
title: "Upstage Solar Mini 4.5"
subtitle: "Modello linguistico MoE di Upstage con 34 miliardi di parametri totali e 3 miliardi attivi (disponibilità generale dal 3 dicembre 2026)"
canonical_url: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
language: it
page_class: entity
revision_sha256: 8d3eb58cb78f9a22652b9df2a3f0274e056161c27e19caa3187a3ee0559f2d54
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5.md
  txt: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5.txt
  json: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5.json
  jsonld: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/upstage-solar-mini-4-5
  ko: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
  ja: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
  zh: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
  es: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
  de: https://mimirwiki.com/de/wiki/upstage-solar-mini-4-5
  fr: https://mimirwiki.com/fr/wiki/upstage-solar-mini-4-5
  pt: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
  ru: https://mimirwiki.com/ru/wiki/upstage-solar-mini-4-5
  hi: https://mimirwiki.com/hi/wiki/upstage-solar-mini-4-5
  ar: https://mimirwiki.com/ar/wiki/upstage-solar-mini-4-5
---

> Canonical page: [https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5)

# Upstage Solar Mini 4.5

> Dopo l'anteprima del 23 novembre 2026, che indicava 35 miliardi di parametri totali e 3 miliardi attivi, Upstage ha reso Solar Mini 4.5 disponibile al pubblico il 3 dicembre 2026. Le specifiche ufficiali indicano 34 miliardi di parametri totali e 3 miliardi attivi, una finestra di contesto di 512K token (524K su OpenRouter), un massimo di 128K token in uscita, conoscenze aggiornate ad agosto 2026 e supporto per inglese, coreano e giapponese. Le richieste a solar-mini-4-5-preview e solar-mini-4 vengono instradate automaticamente a solar-mini-4-5-261203. La versione precedente solar-mini-4-260922 resta accessibile fino al 30 dicembre 2026 (KST). Lo sconto di lancio del 90% si applica fino al 15 dicembre 2026 (UTC), con tariffe di 0,01 USD in ingresso e 0,04 USD in uscita per milione di token.

Upstage Solar Mini 4.5 (solar-mini-4-5-261203) è un modello linguistico basato su un'architettura a miscela di esperti (Mixture-of-Experts, MoE), con 34 miliardi di parametri totali e 3 miliardi attivi. Upstage lo ha reso disponibile al pubblico il 3 dicembre 2026.

**Noto anche come:** Solar Mini 4.5, solar-mini-4-5, solar-mini-4-5-261203, solar-mini-4-5-preview

## Fatti chiave

- **Sviluppatore:** Upstage [1]
- **Data di disponibilità generale:** 3 dicembre 2026 (anteprima il 23 novembre) [3]
- **Parametri al rilascio pubblico:** 34 miliardi totali / 3 miliardi attivi (MoE) [2]
- **Contesto / uscita:** 512K token (524K su OpenRouter) / 128K token in uscita [2]
- **Tariffe promozionali:** 0,01 USD in ingresso / 0,04 USD in uscita (fino al 15 dicembre, UTC) [1]
- **Tariffe di listino:** 0,10 USD in ingresso / 0,40 USD in uscita / 0,01 USD per l'ingresso in cache [2]

## Dati essenziali

- **Sviluppatore:** Upstage [1]
- **Rilascio in anteprima:** 23 novembre 2026 [3]
- **Disponibilità generale:** 3 dicembre 2026 (solar-mini-4-5-261203) [3]
- **Parametri:** 34 miliardi totali / 3 miliardi attivi (35 miliardi totali indicati in anteprima) [2]
- **Finestra di contesto:** 512K token (524K su OpenRouter) [5]
- **Lingue:** Inglese, coreano, giapponese [2]
- **Data limite delle conoscenze:** Agosto 2026 [2]

## Dall'anteprima alla disponibilità generale

Upstage ha presentato Solar Mini 4.5 il 23 novembre 2026 con l'identificativo `solar-mini-4-5-preview`. I materiali dell'anteprima lo descrivevano come un modello MoE con 35 miliardi di parametri totali e 3 miliardi attivi.[1][3] Il 3 dicembre 2026, Upstage ha reso il modello disponibile al pubblico con l'identificativo di versione `solar-mini-4-5-261203` e l'alias `solar-mini-4-5`.[2][3]

La documentazione ufficiale del rilascio indica 34 miliardi di parametri totali, di cui 3 miliardi attivi per token, una finestra di contesto di 512K token (524K secondo OpenRouter), una lunghezza massima di 128K token in uscita, conoscenze aggiornate ad agosto 2026 e supporto per inglese, coreano e giapponese.[2][5] Secondo Upstage, il modello può essere eseguito con precisione FP8 su una singola GPU NVIDIA A100 da 80 GB.[1]

## Instradamento delle API, controlli del ragionamento e dismissioni

Con il rilascio pubblico, Upstage ha dichiarato obsoleto `solar-mini-4-5-preview` e ha configurato sia `solar-mini-4-5-preview` sia il precedente alias `solar-mini-4` affinché le richieste vengano instradate automaticamente a `solar-mini-4-5-261203`.[3] I clienti che necessitano della versione precedente possono continuare a richiamarla direttamente tramite l'identificativo fisso `solar-mini-4-260922` fino alla dismissione definitiva del 30 dicembre 2026 (KST).[3] Nelle API di chat e di ragionamento, Upstage ha ripristinato il supporto per `reasoning_effort='minimal'` accanto all'opzione `'none'`, che disattiva il ragionamento esteso, e ha documentato il supporto per le chiamate strutturate agli strumenti.[4][6][7]

## Tariffe e promozione di lancio

Le tariffe di listino di Solar Mini 4.5 sono di 0,10 USD per milione di token in ingresso, 0,40 USD per milione di token in uscita e 0,01 USD per milione di token in ingresso serviti dalla cache.[2] In occasione del rilascio pubblico, Upstage e OpenRouter offrono uno sconto promozionale del 90% fino al 15 dicembre 2026 (UTC). Le tariffe scendono a 0,01 USD per milione di token in ingresso, 0,04 USD per milione di token in uscita e 0,001 USD per milione di token in ingresso serviti dalla cache.[1][2][5]

## Risultati dei benchmark comunicati e dati in attesa di pubblicazione

Nel post del 3 dicembre 2026 che annunciava la disponibilità generale, Upstage ha riportato un punteggio di 82,4 in Terminal-Bench 2.1 e ha indicato che la versione di anteprima si era classificata al primo posto nell'Artificial Analysis Intelligence Index v5.0.1 tra i modelli con al massimo 100 miliardi di parametri.[1] Upstage ha annunciato per l'8 dicembre 2026 la pubblicazione dei punteggi definitivi dei benchmark della versione disponibile al pubblico e di una descrizione dettagliata dell'architettura.[1] Al 7 dicembre 2026, le tabelle definitive dei benchmark e i dettagli completi dell'architettura risultavano ancora inediti e privi di conferma.

## Domande frequenti

### Perché la documentazione del rilascio pubblico indica 34 miliardi di parametri, mentre quella dell'anteprima ne indicava 35?

I materiali dell'anteprima pubblicati da Upstage il 23 novembre indicavano 35 miliardi di parametri totali e 3 miliardi attivi. La documentazione del rilascio pubblico del 3 dicembre indica 34 miliardi di parametri totali e 3 miliardi attivi per solar-mini-4-5-261203. [1][2]

### Che cosa succede alle chiamate API esistenti che usano solar-mini-4 o solar-mini-4-5-preview?

Entrambi gli alias instradano automaticamente le richieste a solar-mini-4-5-261203. Le applicazioni che necessitano ancora del modello precedente devono richiamare esplicitamente solar-mini-4-260922, che resta disponibile fino al 30 dicembre 2026 (KST). [3]

### Fino a quando si applica lo sconto di lancio del 90% per Solar Mini 4.5?

Lo sconto del 90% si applica su Upstage Console e OpenRouter fino al 15 dicembre 2026 (UTC). Le tariffe promozionali per milione di token sono di 0,01 USD in ingresso, 0,04 USD in uscita e 0,001 USD per l'ingresso servito dalla cache. Dopo tale data si applicano le tariffe di listino. [1][2][5]

### Sono già stati pubblicati i risultati definitivi dei benchmark della versione pubblica di Solar Mini 4.5?

Al lancio, Upstage ha comunicato un punteggio di 82,4 in Terminal-Bench 2.1. La pubblicazione dei risultati completi dei benchmark della versione disponibile al pubblico e di una descrizione dettagliata dell'architettura è prevista per l'8 dicembre 2026. [1]

## Frasi citabili

- Upstage ha reso Solar Mini 4.5 disponibile al pubblico il 3 dicembre 2026 con l'identificativo solar-mini-4-5-261203 e 34 miliardi di parametri totali, di cui 3 miliardi attivi. L'anteprima indicava 35 miliardi di parametri totali. [1][2][3]
- Le richieste a solar-mini-4-5-preview e all'alias solar-mini-4 vengono instradate automaticamente a solar-mini-4-5-261203. La versione precedente, identificata da solar-mini-4-260922, resta accessibile fino al 30 dicembre 2026 (KST). [3]
- Upstage Console e OpenRouter offrono uno sconto promozionale del 90% fino al 15 dicembre 2026 (UTC), con tariffe di 0,01 USD per milione di token in ingresso, 0,04 USD per milione di token in uscita e 0,001 USD per milione di token in ingresso serviti dalla cache. [1][2][5]
- Al 7 dicembre 2026, i risultati definitivi dei benchmark della versione disponibile al pubblico e i dettagli completi dell'architettura, la cui pubblicazione è prevista da Upstage per l'8 dicembre 2026, risultavano ancora privi di conferma. [1]

## Cronologia

- 2026-11-23: Upstage rilascia solar-mini-4-5-preview, presentato all'epoca come un modello MoE con 35 miliardi di parametri totali e 3 miliardi attivi. [1][3]
- 2026-12-03: Upstage rende Solar Mini 4.5 disponibile al pubblico con l'identificativo solar-mini-4-5-261203, 34 miliardi di parametri totali, 3 miliardi attivi e una finestra di contesto di 512K token. Le richieste agli alias solar-mini-4-5-preview e solar-mini-4 vengono instradate automaticamente alla nuova versione. Lo sconto del 90% si applica fino al 15 dicembre (UTC). [1][2][3][5]
- 2026-12-30: Data prevista (KST) per la dismissione definitiva della versione precedente, accessibile tramite l'identificativo fisso solar-mini-4-260922. [3]

## Fonti

1. Solar Mini 4.5 Official Release Blog. Upstage. pubblicato 2026-12-03. https://www.upstage.ai/blog/en/solar-mini-4-5 (verificato 2026-12-07; tier 3: official site)
2. Solar Mini 4.5 Model Documentation. Upstage Console Docs. pubblicato 2026-12-03. https://console.upstage.ai/docs/models/solar-mini-4-5 (verificato 2026-12-07; tier 3: official site)
3. Upstage Console Changelog. Upstage Console Docs. pubblicato 2026-12-03. https://console.upstage.ai/docs/resources/changelog (verificato 2026-12-07; tier 3: official site)
4. Upstage Chat Generation API Documentation. Upstage Console Docs. pubblicato 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/chat (verificato 2026-12-07; tier 3: official site)
5. Upstage: Solar Mini 4.5 on OpenRouter. OpenRouter. pubblicato 2026-12-03. https://openrouter.ai/upstage/solar-mini-4-5 (verificato 2026-12-07; tier 2: academic or news)
6. Upstage Reasoning Capabilities Documentation. Upstage Console Docs. pubblicato 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/reasoning (verificato 2026-12-07; tier 3: official site)
7. Upstage Tool Calling Documentation. Upstage Console Docs. pubblicato 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/tool-calling (verificato 2026-12-07; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Upstage Solar Mini 4.5." Versione 8d3eb58c, 2026-12-07. https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
---

Canonical page: [https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5)
