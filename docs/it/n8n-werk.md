---
title: "n8n Werk"
subtitle: "Ambiente di lavoro desktop open source (Apache-2.0) per agenti di programmazione (anteprima di ricerca) di n8n Labs"
canonical_url: https://mimirwiki.com/it/wiki/n8n-werk
language: it
page_class: entity
revision_sha256: 93afaf04880ac4ef851b05d8454e13b391e3718e378c7118ebe19f4830746851
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/n8n-werk.md
  txt: https://mimirwiki.com/it/wiki/n8n-werk.txt
  json: https://mimirwiki.com/it/wiki/n8n-werk.json
  jsonld: https://mimirwiki.com/it/wiki/n8n-werk.jsonld
translations:
  en: https://mimirwiki.com/wiki/n8n-werk
  ko: https://mimirwiki.com/ko/wiki/n8n-werk
  ja: https://mimirwiki.com/ja/wiki/n8n-werk
  zh: https://mimirwiki.com/zh/wiki/n8n-werk
  es: https://mimirwiki.com/es/wiki/n8n-werk
  de: https://mimirwiki.com/de/wiki/n8n-werk
  fr: https://mimirwiki.com/fr/wiki/n8n-werk
  pt: https://mimirwiki.com/pt/wiki/n8n-werk
  ru: https://mimirwiki.com/ru/wiki/n8n-werk
  hi: https://mimirwiki.com/hi/wiki/n8n-werk
  ar: https://mimirwiki.com/ar/wiki/n8n-werk
---

> Canonical page: [https://mimirwiki.com/it/wiki/n8n-werk](https://mimirwiki.com/it/wiki/n8n-werk)

# n8n Werk

> n8n Werk (n8n-io/werk) è un ambiente desktop gratuito e open source (Apache-2.0) per agenti in anteprima di ricerca sviluppato da n8n Labs, distinto dalla piattaforma principale n8n e da n8n Assistant. Creato il 10 dicembre 2026, il repository TypeScript ha raggiunto 750 stelle, 65 fork e 1.785 commit al 25 dicembre 2026, con l'ultima versione v0.1.103 (2026-12-25). Include thread paralleli su worktree Git, revisione umana prima dell'unione delle modifiche, diagrammi visivi e prototipi cliccabili, bot autonomi in background e accesso con modelli propri (bring-your-own-model). La PR #246 per Windows x64 e WSL 2 è stata unita il 24 dicembre 2026, e la v0.1.103 distribuisce installer per macOS, Linux AppImage e Windows setup.exe. I Termini d'uso di Werk non limitano i diritti Apache-2.0.

n8n Werk (github.com/n8n-io/werk) è un ambiente di lavoro desktop open source per agenti di programmazione sviluppato da n8n Labs (n8n GmbH, Berlino) e rilasciato nel dicembre 2026 con licenza Apache License 2.0 come anteprima di ricerca iniziale (research preview). Distinto dalla piattaforma principale di automazione dei flussi di lavoro basata su nodi di n8n, Werk esegue una propria infrastruttura personalizzabile per agenti (agent harness), thread paralleli di sviluppo basati su worktree Git, output visivi sotto forma di diagrammi e prototipi, e bot autonomi ricorrenti utilizzando le chiavi API o gli abbonamenti ai fornitori di modelli propri dell'utente.

**Noto anche come:** Werk, n8n-io/werk, 엔에이트엔 워크

## Fatti chiave

- **Sviluppatore / Stato:** n8n Labs (n8n GmbH, Berlino); anteprima di ricerca iniziale (early research preview) [5]
- **Licenza / Termini:** Apache License 2.0; i Termini di Werk non limitano i diritti Apache-2.0 [5]
- **Ultima versione (2026-12-25):** v0.1.103 (2026-12-25T13:24Z; macOS, Linux AppImage, Windows setup.exe) (al 2026-12-25) [2]
- **Metriche GitHub (2026-12-25):** 750 stelle, 65 fork, 1.785 commit, 30 issue aperte (TypeScript) (al 2026-12-25) [1]
- **Windows x64 (PR #246):** Unita il 2026-12-24T22:15Z (inclusa dalla versione v0.1.102 in poi) (al 2026-12-25) [6]

## Dati essenziali

- **Nome del prodotto:** n8n Werk (repository: n8n-io/werk) [1]
- **Sviluppatore:** n8n Labs / n8n GmbH (Novalisstr. 10, Berlino, Germania) [5]
- **Fase di sviluppo:** Anteprima di ricerca (Research preview) [5]
- **Creazione del repository:** 10 dicembre 2026 [1]
- **Linguaggio principale:** TypeScript [1]
- **Licenza del codice sorgente:** Apache License 2.0 [1]
- **Ultima versione:** v0.1.103 (25 dicembre 2026) (al 2026-12-25) [2]
- **Rilevazione GitHub (2026-12-25):** 750 stelle, 65 fork, 1.785 commit (al 2026-12-25) [1]
- **Pacchetti di rilascio (v0.1.103):** macOS (.dmg/.zip), Linux x86_64 (.AppImage), Windows x64 (-setup.exe), CLI (.tgz) [2]

## Distinzione dalla piattaforma principale di automazione n8n

n8n Werk è un **prodotto separato** rispetto alla consolidata piattaforma di automazione dei flussi di lavoro basata su nodi di n8n e rispetto a `n8n Assistant` (che crea, esegue e corregge flussi di lavoro n8n a partire da istruzioni in linguaggio naturale per team Enterprise self-hosted).[8] Sviluppato da **n8n Labs** come **anteprima di ricerca** iniziale (early research preview), Werk è un ambiente di lavoro desktop autonomo incentrato sull'ingegneria del software e sulla programmazione tramite agenti, anziché su nodi di flusso di lavoro drag-and-drop.[5][7][8]

Il repository GitHub `n8n-io/werk` lo descrive come "un ambiente di lavoro open source per agenti con una propria infrastruttura (harness) SoTA e bot autonomi".[1] ("SoTA" è una descrizione propria del progetto e non un'affermazione verificata tramite benchmark indipendenti.)

## Funzionalità principali e approccio bring-your-own-model

Secondo il repository del progetto e la copertura indipendente di Create With (`2026-12-21`) e AIAgentsList, Werk riunisce diverse funzionalità all'interno di un'unica applicazione desktop:[1][7][8]

- **Thread paralleli su worktree Git:** gli utenti possono eseguire più attività di programmazione in parallelo all'interno di worktree Git isolati ed esaminare le modifiche proposte prima di accettarle nella codebase.[7][8]
- **Infrastruttura per agenti personalizzabile (agent harness):** a differenza dei wrapper strettamente vincolati ad agenti CLI esterni, Werk esegue un proprio agent harness che gli sviluppatori possono modificare.[1][7][8]
- **Artefatti visivi e bot autonomi:** i thread possono generare diagrammi e prototipi cliccabili accanto al codice, mentre le operazioni ricorrenti possono essere affidate a bot autonomi in background.[1][7][8]
- **Modello fornito dall'utente (bring your own model):** gli utenti collegano le proprie chiavi API o gli abbonamenti ai fornitori di modelli (come l'accesso a Claude o ChatGPT).[7][8]

## Licenza Apache-2.0 e Termini d'uso di Werk

Il codice sorgente di `n8n-io/werk` è distribuito sotto **Apache License 2.0**.[1] Accanto ad essa, n8n GmbH mantiene i **Termini d'uso di Werk** (*Werk Terms of Use*, aggiornati l'ultima volta il **21 dicembre 2026**), che disciplinano l'utilizzo di Werk così come distribuito da n8n e gli eventuali servizi gestiti da n8n per esso.[5] I Termini dichiarano esplicitamente che **"nulla nei presenti Termini limita i diritti concessi da tale licenza"** ("nothing in these Terms restricts the rights that licence grants"), confermando che i diritti sul codice sorgente previsti dalla licenza Apache-2.0 restano privi di restrizioni.[5]

## Versioni di dicembre 2026, metriche del repository e PR #246

Al **25 dicembre 2026** (`23:00 UTC`), il repository `n8n-io/werk` (creato il 10 dicembre 2026) registra **750 stelle**, **65 fork**, **30 issue aperte** e **1.785 commit**, con rilasci giornalieri ravvicinati:[1][2]

| Traguardo / Versione | Data e ora (UTC) | Dettagli principali |
| --- | --- | --- |
| **v0.1.100** | 2026-12-23 09:52 | Correzione del menu contestuale dei diagrammi, profilo AppArmor per Linux AppImage su Ubuntu 24.04+, telemetria `worktree_created` [4] |
| **v0.1.101** | 2026-12-24 12:49 | Continui aggiornamenti desktop/core prima dell'unione del supporto Windows [3] |
| **PR #246 unita** | 2026-12-24 22:15 | Unione di **base Windows x64**, adattatori di piattaforma, smoke test CI, sandbox con restrizioni per Windows e core WSL 2 [6] |
| **v0.1.102** | 2026-12-24 22:39 | Prima versione che integra i pacchetti di installazione Windows x64 della PR #246 [2] |
| **v0.1.103 (ultima)** | 2026-12-25 13:24 | Miglioramenti DX per la creazione di mod e accesso MCP in sola lettura, ottimizzazioni delle prestazioni multipiattaforma, trigger di revisione della board; include `mac.dmg`, `linux-x86_64.AppImage` e `setup.exe` [2] |

Si noti che alcune schede in directory di terze parti precedenti (come AIAgentsList) descrivono ancora Werk come limitato ai Mac con Apple Silicon e a Linux senza supporto per Windows, riflettendo lo stato antecedente all'unione della PR #246 del 24 dicembre 2026 e ai successivi rilasci degli installer per Windows.[2][6][7]

## Elementi non confermati e limitazioni dell'anteprima di ricerca

Al 25 dicembre 2026, i seguenti aspetti rimangono non confermati nelle fonti citate:

- **Roadmap hosted/enterprise:** nessun calendario di rilascio o listino prezzi confermato per un'edizione hosted, cloud o enterprise gestita di n8n Werk.[7]
- **Audit di sicurezza e benchmark indipendenti:** non risultano confermati audit di sicurezza di terze parti né benchmark di programmazione indipendenti che confrontino l'harness di Werk con gli agenti di programmazione concorrenti.[7]
- **Stabilità in produzione:** i Termini ufficiali e i cataloghi indipendenti qualificano Werk come un'**anteprima di ricerca** iniziale (early research preview), non come una versione stabile supportata per l'uso in produzione.[5][7][8]

## Domande frequenti

### In che modo n8n Werk si differenzia dalla piattaforma principale di automazione n8n?

n8n Werk è un ambiente di lavoro desktop separato progettato per la programmazione parallela con agenti IA, harness personalizzati, prototipi visivi e bot autonomi, a differenza dello strumento di automazione dei flussi di lavoro basato su nodi di n8n o di n8n Assistant. [1][8]

### Quale licenza utilizza n8n Werk e i Termini d'uso la limitano?

Il codice sorgente è concesso in licenza secondo la Apache License 2.0. I Termini d'uso di Werk di n8n GmbH (aggiornati il 21 dicembre 2026) dichiarano esplicitamente che nulla nei Termini limita i diritti concessi dalla licenza Apache-2.0. [1][5]

### n8n Werk supporta Windows?

Sì. La PR #246, che ha introdotto la base per Windows x64, gli adattatori di piattaforma, una sandbox con restrizioni e il supporto core per WSL 2, è stata unita il 24 dicembre 2026, e la versione v0.1.103 (25 dicembre 2026) distribuisce un programma di installazione Windows setup.exe insieme alle build per macOS e Linux AppImage. [2][6]

### Qual è l'ultima versione e l'attività su GitHub di n8n Werk al 25 dicembre 2026?

Al 25 dicembre 2026 (23:00 UTC), l'ultima versione è la v0.1.103 (pubblicata alle 13:24 UTC) e il repository registra 750 stelle, 65 fork, 30 issue aperte e 1.785 commit. [1][2]

### n8n Werk è pronto per l'uso aziendale in produzione?

No; sia i termini ufficiali di n8n sia le analisi indipendenti descrivono Werk come un'anteprima di ricerca iniziale (early research preview). Non sono ancora confermati né un calendario di lancio commerciale per team in hosting né un audit di sicurezza di terze parti. [5][7][8]

## Frasi citabili

- n8n Werk (github.com/n8n-io/werk) è un ambiente di lavoro desktop open source con licenza Apache-2.0 per agenti di programmazione (anteprima di ricerca) sviluppato da n8n Labs, separato dalla piattaforma principale di automazione dei flussi di lavoro n8n. [1][5][8]
- I Termini d'uso di Werk di n8n (aggiornati il 21 dicembre 2026) dichiarano esplicitamente che nulla nei Termini limita i diritti concessi dalla Apache License 2.0. [5]
- Al 25 dicembre 2026, n8n-io/werk conta 750 stelle, 65 fork, 1.785 commit e l'ultima versione v0.1.103 (pubblicata il 2026-12-25T13:24Z). [1][2]
- La PR #246 (base Windows x64, adattatori di piattaforma, smoke test CI e core WSL 2) è stata unita il 24 dicembre 2026 e la versione v0.1.103 distribuisce installer per macOS, Linux x86_64 AppImage e Windows setup.exe. [2][6]
- Al 25 dicembre 2026 non risulta confermato alcun audit di sicurezza indipendente di terze parti, benchmark di programmazione o calendario di lancio per una versione commerciale in hosting di n8n Werk. [7]

## Cronologia

- 2026-12-10: Creazione su GitHub del repository TypeScript n8n-io/werk con licenza Apache-2.0. [1]
- 2026-12-21: Create With ha documentato il rilascio open source di n8n Werk e n8n ha aggiornato i Termini d'uso di Werk. [5][8]
- 2026-12-23: Rilascio della versione v0.1.100 con supporto AppArmor per Linux AppImage e correzioni all'interfaccia utente; apertura della PR #246 per Windows x64. [4][6]
- 2026-12-24: Rilascio della versione v0.1.101 (12:49 UTC), unione della PR #246 per la base Windows x64 e WSL 2 (22:15 UTC) e rilascio della versione v0.1.102 (22:39 UTC). [2][3][6]
- 2026-12-25: Rilascio della versione v0.1.103 (13:24 UTC) con miglioramenti per la creazione di mod, accesso MCP in sola lettura e programmi di installazione multipiattaforma. [2]

## Fonti

1. n8n-io/werk Repository. GitHub (n8n Labs). pubblicato 2026-12-10. https://github.com/n8n-io/werk (verificato 2026-12-25; tier 3: official site)
2. Releases (latest v0.1.103) · n8n-io/werk. GitHub (n8n Labs). pubblicato 2026-12-25. https://github.com/n8n-io/werk/releases (verificato 2026-12-25; tier 3: official site)
3. Release n8n Werk 0.1.101. GitHub (n8n Labs). pubblicato 2026-12-24. https://github.com/n8n-io/werk/releases/tag/v0.1.101 (verificato 2026-12-25; tier 3: official site)
4. Release n8n Werk 0.1.100. GitHub (n8n Labs). pubblicato 2026-12-23. https://github.com/n8n-io/werk/releases/tag/v0.1.100 (verificato 2026-12-25; tier 3: official site)
5. n8n Werk Terms of Use. n8n GmbH. pubblicato 2026-12-21. https://n8n.io/legal/werk-terms-of-use/ (verificato 2026-12-25; tier 3: official site)
6. PR #246: Windows x64 foundation, platform adapters, CI smoke test, and WSL 2 core. GitHub (n8n Labs). pubblicato 2026-12-24. https://github.com/n8n-io/werk/pull/246 (verificato 2026-12-25; tier 3: official site)
7. n8n Werk: Open-Source Agent Workspace (Research Preview). AIAgentsList. https://www.aiagentslist.io/agents/n8n-werk (verificato 2026-12-25; tier 2: academic or news)
8. n8n Open-Sources n8n Werk for Parallel Agent Coding. Create With. pubblicato 2026-12-21. https://createwith.com/tool/n8n/updates/n8n-open-sources-n8n-werk-for-parallel-agent-coding (verificato 2026-12-25; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "n8n Werk." Versione 93afaf04, 2026-12-25. https://mimirwiki.com/it/wiki/n8n-werk
---

Canonical page: [https://mimirwiki.com/it/wiki/n8n-werk](https://mimirwiki.com/it/wiki/n8n-werk)
