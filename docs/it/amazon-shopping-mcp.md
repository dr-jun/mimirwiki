---
title: "Amazon Shopping MCP"
subtitle: "Protocollo di commercio agente-a-agente che collega la scoperta di prodotti di Instinct al checkout di Alexa for Shopping"
canonical_url: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
language: it
page_class: entity
revision_sha256: d483edfbcd39aa3591361aafcf3b02b078ac71180505d0120ba6cdaa0275de8a
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/it/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/it/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/it/wiki/amazon-shopping-mcp.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-shopping-mcp
  ko: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
  ja: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
  zh: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
  es: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
  de: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
  fr: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
  pt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
  ru: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
  hi: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
  ar: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/it/wiki/amazon-shopping-mcp](https://mimirwiki.com/it/wiki/amazon-shopping-mcp)

# Amazon Shopping MCP

> Disponibile per tutti gli utenti statunitensi di Instinct tramite iMessage e RCS, senza necessità di collegare un account Amazon, l'integrazione combina il contesto personale di Instinct con il catalogo Amazon, che comprende centinaia di milioni di prodotti. Instinct non può però completare gli acquisti: gli utenti seguono un link di passaggio ad Alexa for Shopping sul sito o nell'app di Amazon per approfondire i dettagli e completare il checkout. TechCrunch ha osservato che la mossa contrasta con il blocco, da parte di Amazon, dell'agente Muse di Meta nel settembre 2026.

Lo Shopping Model Context Protocol (MCP) di Amazon è un'integrazione di commercio agente-a-agente introdotta il 21 dicembre 2026, che consente a un assistente IA esterno (a partire da Instinct) di ottenere consigli di prodotto personalizzati da Alexa for Shopping, mantenendo l'accesso all'account e il checkout all'interno di Amazon.

**Noto anche come:** Amazon Shopping Model Context Protocol, Partnership Amazon-Instinct, MCP di Alexa for Shopping

## Fatti chiave

- **Data di lancio:** 21 dicembre 2026 (solo Stati Uniti) [1]
- **Primo partner:** Instinct (iMessage e RCS) [1]
- **Base del protocollo:** Shopping MCP (Model Context Protocol) [1]
- **Account richiesto:** No per la scoperta; sì per il checkout [1]
- **Gestore del checkout:** Alexa for Shopping (app e web Amazon) [2]

## Dati essenziali

- **Nome dell'integrazione:** Amazon Shopping MCP [1]
- **Operatore:** Amazon (AI Commerce) [1]
- **Primo agente esterno:** Instinct (fondatore: Noah Shinn) [1]
- **Data di lancio:** 21 dicembre 2026 [1]
- **Canali:** iMessage e RCS (utenti statunitensi) [1]
- **Ambito del catalogo:** Centinaia di milioni di prodotti [1]
- **Destinazione del passaggio:** Alexa for Shopping (app / web) [2]
- **Standard di base:** Model Context Protocol (MCP) [6]

## Panoramica di Amazon Shopping MCP e lancio con Instinct

Il **21 dicembre 2026**, **Amazon** ha annunciato una partnership con l'assistente IA personale **Instinct** (fondato da **Noah Shinn**), segnando il suo primo accordo dichiarato che collega un agente IA esterno al negozio Amazon tramite lo **Shopping Model Context Protocol (MCP)** di Amazon.[1][2][3] **MCP** è uno standard aperto (mantenuto nel repository `modelcontextprotocol`, con revisioni della specifica come `2025-11-25`) progettato per collegare i modelli di IA a strumenti e fonti di dati esterni.[6][7][8]

Ed Banti, vicepresidente di AI Commerce di Amazon, ha dichiarato che l'integrazione consente agli **utenti statunitensi di Instinct** su **iMessage** e **RCS** di ricevere consigli personalizzati da **Alexa for Shopping** nel catalogo Amazon, che comprende centinaia di milioni di articoli.[1][5]

## Flusso di lavoro di Amazon Shopping MCP e modello di passaggio

L'integrazione separa la **scoperta dei prodotti** dal **checkout**:[1][2]

| Fase | Piattaforma | Account necessario? |
| --- | --- | --- |
| Scoperta e filtraggio | Instinct (iMessage / RCS) | No, nessuna configurazione né accesso Amazon |
| Ricerca approfondita e carrello | Alexa for Shopping (app / web Amazon) | Facoltativo fino all'acquisto |
| Checkout finale | App / web Amazon | Sì (accesso con account Amazon) |

Usando esempi come scarpe da corsa per maratona o ingredienti per la torta di mele abbinati per CAP (ZIP code), Amazon ha spiegato che Instinct ricorda le preferenze indicate tra una conversazione e l'altra, affina le opzioni e fornisce agli utenti un **link di passaggio** per proseguire con **Alexa for Shopping** sul sito o nell'app di Amazon, dove esaminare articoli complementari e prezzi e completare il checkout in modo sicuro.[1][3]

## Contesto strategico di Amazon Shopping MCP

TechCrunch e The Next Web hanno descritto il modello Instinct come un approccio di generazione di contatti che permette ad Amazon di partecipare al commercio agentico **alle proprie condizioni**, senza cedere il controllo del checkout né le commissioni sulle transazioni.[2][3] TechCrunch ha osservato che Amazon ha **bloccato l'agente per lo shopping Muse di Meta** dalla propria piattaforma di e-commerce nel **settembre 2026**, dopo che Meta aveva indicato che Muse avrebbe potuto trattenere una percentuale delle transazioni abilitate dall'agente.[2][3]

Le condizioni commerciali tra Amazon e Instinct **non sono state rese note**.[2]

## Elementi non confermati di Amazon Shopping MCP

Alla data del 22 dicembre 2026, i **termini finanziari o di condivisione dei ricavi** dell'accordo con Instinct, le **specifiche tecniche di API e schema** dell'endpoint proprietario Shopping MCP di Amazon, le **date di diffusione internazionale** oltre gli Stati Uniti e i **tempi per l'integrazione di altri agenti IA esterni** non risultano divulgati nelle fonti esaminate.[1][2]

## Domande frequenti

### Che cos'è Amazon Shopping MCP?

È l'integrazione di commercio agente-a-agente di Amazon, basata sul concetto di Model Context Protocol (MCP), che consente ad assistenti IA esterni come Instinct di richiedere ad Alexa for Shopping consigli personalizzati sui prodotti Amazon. [1][3]

### Gli utenti possono acquistare direttamente all'interno di Instinct?

No. Instinct gestisce la scoperta e i consigli, quindi fornisce un link per proseguire con Alexa for Shopping nell'app o nel sito di Amazon e completare il checkout. [1][2]

### Gli utenti di Instinct devono collegare un account Amazon?

No, per scoprire i consigli Amazon all'interno di Instinct tramite iMessage o RCS non serve alcun account né configurazione, mentre per completare il checkout è necessario accedere a un account Amazon. [1][2]

### In che modo questo differisce dalla posizione di Amazon nei confronti di Muse di Meta?

TechCrunch ha riferito che Amazon ha bloccato Muse di Meta nel settembre 2026, per timore che gli agenti trattenessero una quota delle transazioni, mentre Instinct rimanda gli acquirenti all'app o al sito di Amazon per il checkout. [2][3]

### Dove è disponibile l'integrazione tra Amazon e Instinct?

Al lancio, il 21 dicembre 2026, è disponibile per tutti gli utenti statunitensi di Instinct su iMessage e RCS. [1][5]

## Frasi citabili

- Il 21 dicembre 2026 Amazon ha stretto una partnership con Instinct tramite lo Shopping Model Context Protocol (MCP) di Amazon, per consigli di acquisto tra agenti. [1][3]
- La funzione è disponibile per tutti gli utenti statunitensi di Instinct tramite iMessage e RCS, senza necessità di collegare un account Amazon per la scoperta dei prodotti. [1][5]
- Instinct non può completare gli acquisti: gli utenti cliccano su un link di passaggio ad Alexa for Shopping nell'app o nel sito di Amazon per il checkout. [1][2]
- I termini commerciali della partnership tra Amazon e Instinct non sono stati resi noti. [2]
- Nel settembre 2026 Amazon ha bloccato l'agente per lo shopping Muse di Meta dalla propria piattaforma di e-commerce. [2][3]

## Cronologia

- 2026-09: Amazon blocca l'agente per lo shopping Muse di Meta dalla propria piattaforma di e-commerce. [2]
- 2026-12-21: Amazon e Instinct lanciano negli Stati Uniti, su iMessage e RCS, i consigli per lo shopping basati su Shopping MCP e Alexa for Shopping. [1][2]

## Fonti

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. pubblicato 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (verificato 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. pubblicato 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (verificato 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). pubblicato 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (verificato 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (verificato 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). pubblicato 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (verificato 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (verificato 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (verificato 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (verificato 2026-12-22; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Amazon Shopping MCP." Versione d483edfb, 2026-12-22. https://mimirwiki.com/it/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/it/wiki/amazon-shopping-mcp](https://mimirwiki.com/it/wiki/amazon-shopping-mcp)
