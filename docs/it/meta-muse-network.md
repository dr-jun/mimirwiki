---
title: "Meta Muse Network"
subtitle: "Il livello di coordinamento cifrato tra agenti di Meta e gli Shared Spaces per l'IA Muse"
canonical_url: https://mimirwiki.com/it/wiki/meta-muse-network
language: it
page_class: entity
revision_sha256: 5bf6f1e23461c26832c6f8d2a3c7b98fd78f5e46d9545ed9c4856e1e83fd9364
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/it/wiki/meta-muse-network.md
  txt: https://mimirwiki.com/it/wiki/meta-muse-network.txt
  json: https://mimirwiki.com/it/wiki/meta-muse-network.json
  jsonld: https://mimirwiki.com/it/wiki/meta-muse-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse-network
  ko: https://mimirwiki.com/ko/wiki/meta-muse-network
  ja: https://mimirwiki.com/ja/wiki/meta-muse-network
  zh: https://mimirwiki.com/zh/wiki/meta-muse-network
  es: https://mimirwiki.com/es/wiki/meta-muse-network
  de: https://mimirwiki.com/de/wiki/meta-muse-network
  fr: https://mimirwiki.com/fr/wiki/meta-muse-network
  pt: https://mimirwiki.com/pt/wiki/meta-muse-network
  ru: https://mimirwiki.com/ru/wiki/meta-muse-network
  hi: https://mimirwiki.com/hi/wiki/meta-muse-network
  ar: https://mimirwiki.com/ar/wiki/meta-muse-network
---

> Canonical page: [https://mimirwiki.com/it/wiki/meta-muse-network](https://mimirwiki.com/it/wiki/meta-muse-network)

# Meta Muse Network

> Lanciata a livello globale dove Muse è disponibile (con il supporto a WhatsApp previsto), Muse Network richiede l'approvazione reciproca tra amici su Facebook o follower reciproci su Instagram. Ogni Muse resta all'interno della propria Muse Secure VM e scambia risposte minime (come «giovedì va bene») tramite chiavi di cifratura effimere inaccessibili al backend di Meta. Un revisore separato verifica i messaggi in uscita rispetto alle regole di condivisione dell'utente, che può seguire le trascrizioni in tempo reale.

Meta Muse Network è una funzione di collaborazione tra agenti (agent-to-agent) introdotta da Meta il 21 dicembre 2026 per il suo agente IA personale, Muse. Consente ai Muse degli utenti connessi di comunicare direttamente tramite canali cifrati da VM a VM (VM-to-VM) per coordinare pianificazioni, progetti e Shared Spaces, senza esporre calendari privati completi o dati sensibili.

**Noto anche come:** Muse Network, Meta Muse Shared Spaces

## Fatti chiave

- **Data di lancio:** 21 dicembre 2026 (al 2026-12-21) [1]
- **Regola di connessione:** Amicizia su Facebook o follow reciproco su Instagram + consenso esplicito (opt-in) [2]
- **Modello di cifratura:** Diretta da VM a VM, chiavi effimere [2]
- **Disponibilità:** Globale dove opera Muse; WhatsApp in arrivo [1]
- **Funzione complementare:** Shared Spaces (collaborazione per viaggi e progetti) [1]

## Dati essenziali

- **Funzione:** Meta Muse Network [1]
- **Sviluppatore:** Meta [1]
- **Data di lancio:** 21 dicembre 2026 [1]
- **Punto di accesso:** Scheda Network nell'app Muse (WhatsApp in arrivo) [1]
- **Idoneità agli inviti:** Amici su Facebook o follow reciproci su Instagram [2]
- **Ambiente di isolamento:** Muse Secure VM dedicata per utente + sandbox [2]
- **Riservatezza del canale:** Nessun server centrale di inoltro dei messaggi; le chiavi restano sulle VM [2]
- **Supervisione:** Trascrizione in tempo reale per l'utente e revisore dei messaggi in uscita [2]

## Panoramica di Meta Muse Network e Shared Spaces

Il **21 dicembre 2026** Meta ha introdotto **Muse Network**, estendendo il suo agente IA personale **Muse** dall'assistenza a un singolo utente alla **coordinazione agent-to-agent (A2A)** tra partner di fiducia, familiari, amici e colleghi.[1][8] Vi si accede dalla scheda **Network** nel menu laterale dell'app Muse (oppure chiedendo a Muse di invitare qualcuno). Ogni partecipante conserva il proprio Muse, le proprie preferenze e il proprio contesto, mentre gli agenti gestiscono lo scambio di proposte su pianificazione, promemoria e follow-up. Ad esempio, possono trovare una serata libera per cena senza rivelare perché entrambe le persone sono impegnate in altri giorni.[1][8]

Insieme a Muse Network, Meta ha reso condivisibili gli **Spaces** (introdotti il 6 novembre 2026 come strumenti interattivi personalizzabili all'interno di Muse) sotto forma di **Shared Spaces**.[1][3] Gli utenti possono collaborare su pianificatori di viaggi, calendari di concerti, piani di matrimonio o liste della spesa, anche con persone che non fanno parte della propria Muse Network.[1][8] Meta ha dichiarato che entrambe le funzioni saranno disponibili ovunque sia offerto Muse, con l'integrazione di **WhatsApp** per Muse Network prevista in un secondo momento.[1][9]

## Progettazione di sicurezza e privacy di Meta Muse Network

Nel post tecnico pubblicato il 21 dicembre da Tarek Sheasha di Meta, si spiega che far comunicare due agenti personali crea tutti e tre gli elementi della **«lethal trifecta»** (triade letale) dell'iniezione di prompt: accesso a dati privati, esposizione a contenuti esterni non attendibili e comunicazione in uscita.[2] Per contrastare questo modello di minaccia, Muse Network si basa su due scelte architettoniche fondamentali: **canali cifrati diretti da VM a VM**, senza un server centrale di inoltro dei messaggi (con **materiale di chiave effimero** nuovo per ogni sessione, a protezione dagli attacchi «harvest now, decrypt later», così che le chiavi di decifratura non transitino mai dal bilanciatore di carico o dal backend di Meta), e una **gestione delle conversazioni in sandbox**.[2]

All'interno di ogni **Muse Secure VM** dell'utente, l'agente che legge i messaggi in arrivo dal Muse di un'altra persona non può rispondere direttamente: può soltanto proporre un testo, che un **revisore separato** verifica rispetto alle regole di condivisione dell'utente e all'attività richiesta prima dell'invio.[2] Gli inviti devono provenire da un **amico su Facebook o da un follow reciproco su Instagram**, entrambe le parti devono approvare (e ciascuna può revocare l'accesso in qualsiasi momento), e gli utenti possono consultare in tempo reale la trascrizione completa della conversazione tra agenti.[2][9] Il revisore non consente che le risposte riformulate introducano link, file, video o elementi interattivi, e le risposte che concedono un accesso continuativo richiedono un'approvazione esplicita quando non si applica alcuna regola valida.[2]

## Meta Muse Network nel più ampio ecosistema Muse

Muse Network si inserisce in una serie di lanci rapidi dell'ecosistema alla fine del 2026. Il **6 novembre 2026** Meta ha introdotto **Spaces**, applicazioni interattive personalizzate all'interno di Muse.[3] Il **10 dicembre 2026** Meta ha lanciato Muse in **Corea del Sud**, con l'integrazione di Instagram, partnership per il commercio locale e l'architettura Muse Secure VM, che richiede un'approvazione per le azioni sensibili come l'invio di email.[4] Il **17 dicembre 2026** Meta AI Research ha rilasciato **Muse Realtime Voice**, un modello da voce a voce che supporta la delega asincrona in background ai modelli testuali di Muse o agli agenti degli sviluppatori tramite la Meta Model API.[5][6][7]

## Elementi non confermati di Meta Muse Network

Al **22 dicembre 2026**, Meta non ha pubblicato le date esatte di completamento del lancio paese per paese (incluso il momento preciso in cui gli account in Corea del Sud potranno attivare Muse Network) né una data di lancio per l'integrazione di **WhatsApp**.[1][9] L'interoperabilità con agenti IA di terze parti non basati su Muse (come protocolli aperti quali MCP o A2A) e gli audit di sicurezza indipendenti esterni del protocollo da VM a VM e della sandbox del revisore non sono confermati nelle fonti citate.[1][2]

## Domande frequenti

### Cosa fa Meta Muse Network?

Consente al Muse, l'agente IA personale dell'utente, di comunicare direttamente con i Muse degli agenti delle connessioni fidate per coordinare piani, confrontare le disponibilità e gestire i follow-up, senza condividere calendari completi o dettagli privati. [1][2]

### Chi può invitarti a connetterti su Muse Network?

Gli inviti possono provenire solo da un amico su Facebook o da un follow reciproco su Instagram, e la connessione deve essere approvata da entrambi gli utenti (ciascuno dei due può disconnettersi in qualsiasi momento). [2][9]

### Meta può leggere i messaggi scambiati tra due Muse?

Meta dichiara che non esiste alcun server di inoltro intermedio: i Muse comunicano tramite canali cifrati diretti da VM a VM, con chiavi effimere nuove per ogni sessione. Le chiavi di decifratura restano quindi sulle due VM e non sul backend di Meta. [2]

### Come riduce Muse Network le fughe di dati da iniezione di prompt?

Le conversazioni avvengono in sandbox isolate, nelle quali l'agente che legge non può inviare messaggi direttamente: può soltanto proporre risposte, che un revisore separato verifica rispetto alle regole di condivisione dell'utente. Gli utenti possono consultare le trascrizioni in tempo reale. [2]

### Il supporto a WhatsApp è disponibile al lancio?

Non ancora al lancio del 21 dicembre 2026. Meta ha annunciato che Muse Network parte dalla scheda Network dell'app Muse, con il supporto a WhatsApp previsto in un secondo momento. [1][8][9]

## Frasi citabili

- Meta ha introdotto Muse Network e Shared Spaces il 21 dicembre 2026, abilitando il coordinamento tra agenti all'interno dell'app Muse, con il supporto a WhatsApp previsto. [1][8][9]
- Le connessioni su Muse Network richiedono l'approvazione reciproca e sono limitate ad amici su Facebook o a follow reciproci su Instagram. [2][9]
- Secondo il blog tecnico di Meta, i Muse VM comunicano tramite canali cifrati diretti con chiavi di sessione effimere, così che le chiavi di decifratura restano lontane dal backend centrale di Meta. [2]
- Per mitigare l'iniezione di prompt, l'agente che legge i messaggi esterni di Muse può soltanto proporre risposte, che un revisore separato verifica rispetto alle regole di condivisione prima dell'invio. [2]
- Meta ha già lanciato Spaces il 6 novembre 2026, portato Muse in Corea del Sud il 10 dicembre 2026 e rilasciato Muse Realtime Voice il 17 dicembre 2026. [3][4][5]

## Cronologia

- 2026-11-06: Meta introduce Spaces personalizzabili nell'app Muse. [3]
- 2026-12-10: Meta lancia in Corea del Sud l'agente IA personale Muse. [4]
- 2026-12-17: Meta AI Research presenta Muse Realtime Voice sulla Meta Model API. [5]
- 2026-12-21: Meta lancia Muse Network e Shared Spaces a livello globale, dove Muse è offerto. [1][2]

## Fonti

1. Muse Network: Connect Your Muses and Get More Done Together. Meta Newsroom. pubblicato 2026-12-21. https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/ (verificato 2026-12-22; tier 3: official site)
2. How We Built Muse Network. Muse Blog (Meta). pubblicato 2026-12-21. https://muse.ai/blog/how-we-built-muse-network (verificato 2026-12-22; tier 3: official site)
3. Design the Muse App, Just for You (Spaces). Meta Newsroom. pubblicato 2026-11-06. https://about.fb.com/news/2026/11/introducing-spaces-customize-muse-app/ (verificato 2026-12-22; tier 3: official site)
4. Meta의 개인 AI 에이전트 'Muse' 한국 출시. Meta Korea Newsroom. pubblicato 2026-12-10. https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/ (verificato 2026-12-22; tier 3: official site)
5. Introducing Muse Realtime Voice. Meta AI Research. pubblicato 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (verificato 2026-12-22; tier 3: official site)
6. Speech to speech with Muse Realtime Voice. Meta Model API Docs. https://dev.meta.ai/docs/muse-realtime-voice (verificato 2026-12-22; tier 3: official site)
7. Pricing and rate limits - Meta Model API. Meta Model API Docs. https://dev.meta.ai/docs/pricing-rate-limits (verificato 2026-12-22; tier 3: official site)
8. Meta launches AI agent collaboration with Muse Network, WhatsApp support coming. 9to5Mac. pubblicato 2026-12-21. https://9to5mac.com/2026/12/21/meta-muse-network-dinner-plans/ (verificato 2026-12-22; tier 2: academic or news)
9. Your Meta Muse Can Now Make Plans With Your Friend's Muse. MacRumors. pubblicato 2026-12-21. https://www.macrumors.com/2026/12/21/meta-muse-network/ (verificato 2026-12-22; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Meta Muse Network." Versione 5bf6f1e2, 2026-12-22. https://mimirwiki.com/it/wiki/meta-muse-network
---

Canonical page: [https://mimirwiki.com/it/wiki/meta-muse-network](https://mimirwiki.com/it/wiki/meta-muse-network)
