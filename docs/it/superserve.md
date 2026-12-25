---
title: "Superserve"
subtitle: "Piattaforma sandbox basata su microVM Firecracker con SDK, CLI e server MCP open source sotto licenza Apache-2.0 per agenti di intelligenza artificiale a lunga esecuzione"
canonical_url: https://mimirwiki.com/it/wiki/superserve
language: it
page_class: entity
revision_sha256: 0f3d4c08572567227ce3d56cd97df5323c303ba5339e6698d647c89ab5454f1b
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/superserve.md
  txt: https://mimirwiki.com/it/wiki/superserve.txt
  json: https://mimirwiki.com/it/wiki/superserve.json
  jsonld: https://mimirwiki.com/it/wiki/superserve.jsonld
translations:
  en: https://mimirwiki.com/wiki/superserve
  ko: https://mimirwiki.com/ko/wiki/superserve
  ja: https://mimirwiki.com/ja/wiki/superserve
  zh: https://mimirwiki.com/zh/wiki/superserve
  es: https://mimirwiki.com/es/wiki/superserve
  de: https://mimirwiki.com/de/wiki/superserve
  fr: https://mimirwiki.com/fr/wiki/superserve
  pt: https://mimirwiki.com/pt/wiki/superserve
  ru: https://mimirwiki.com/ru/wiki/superserve
  hi: https://mimirwiki.com/hi/wiki/superserve
  ar: https://mimirwiki.com/ar/wiki/superserve
---

> Canonical page: [https://mimirwiki.com/it/wiki/superserve](https://mimirwiki.com/it/wiki/superserve)

# Superserve

> Secondo il sito web e il repository GitHub di Superserve, la piattaforma si rivolge ad ambienti per agenti come Claude Code, Codex, Cursor, OpenCode, Hermes e OpenClaw offrendo macchine virtuali isolate tramite un servizio gestito a partire da 20 $/mese (oltre a una prova gratuita limitata). Il repository con licenza Apache-2.0 comprende gli SDK client, la CLI, il server MCP e il codice della console, ma non il runtime del server Firecracker ospitato. I benchmark sulle prestazioni e le dichiarazioni di conformità provengono dai materiali del progetto e non sono stati sottoposti a verifica indipendente nelle fonti esaminate.

Superserve è una piattaforma sandbox in cloud basata su microVM Firecracker per agenti di intelligenza artificiale (IA) a lunga esecuzione, che offre dischi persistenti, sospensione e ripresa con stato della VM preservato, diramazione di istantanee, regole per il traffico in uscita e un broker di segreti con sostituzione delle credenziali. Il suo repository pubblico su GitHub (superserve-ai/superserve) è rilasciato con licenza Apache-2.0 e distribuisce gli SDK per TypeScript e Python, l'interfaccia a riga di comando (CLI), il server Model Context Protocol (MCP), la console web e la documentazione.

**Noto anche come:** superserve-ai/superserve, @superserve/sdk, @superserve/cli, @superserve/mcp

## Fatti chiave

- **Ambito open source / Licenza:** Apache-2.0 (SDK, CLI, server MCP, console, documentazione; escluso il runtime del server) [1]
- **Linguaggi SDK supportati:** TypeScript (@superserve/sdk 0.15.0) e Python (superserve 0.15.0, Python >=3.9) [2]
- **Pacchetti CLI / MCP:** @superserve/cli (2.0.0) e @superserve/mcp (0.8.0) [1]
- **Prezzi del servizio gestito (sito):** Prova gratuita limitata; i piani a pagamento partono da 20 $/mese (20 $ di utilizzo inclusi) (al 2026-12-23) [3]
- **Deployment in VPC:** VPC su AWS, GCP o Azure (onboarding per partner iniziali; nessun runtime pubblico per il self-hosting) [3]
- **Repository GitHub:** 533 stelle, 63 fork (creato il 10 ott 2025; ultimo push il 22 dic 2026) (al 2026-12-23) [1]

## Dati essenziali

- **Nome del progetto:** Superserve [3]
- **Repository:** github.com/superserve-ai/superserve [1]
- **Licenza del repository:** Apache License 2.0 [1]
- **Stack del monorepo:** Bun workspaces, Turborepo, uv, console Next.js 16, documentazione Mintlify [2]
- **SDK:** TypeScript (@superserve/sdk), Python (superserve) [2]
- **Virtualizzazione (dichiarazione del sito):** MicroVM Firecracker su host bare-metal con archiviazione NVMe [3]
- **Integrazioni per agenti (sito):** Claude Code, Codex, Cursor, LangChain, OpenCode, Kilo Code, Hermes, OpenClaw, Agno [3]
- **Stato di conformità (dichiarazione del sito):** Dichiara conformità HIPAA; SOC 2 Type II in fase di audit (al 2026-12-23) [3]
- **Sito web:** https://www.superserve.ai/ [3]

## Panoramica e ambito open source

**Superserve** è una piattaforma cloud di sandbox progettata per agenti di intelligenza artificiale (IA) a lunga esecuzione che necessitano di ambienti persistenti tra più turni, giorni o settimane.[3] Secondo il sito web del progetto e la relativa scheda nelle directory di prodotto, ciascuna sandbox viene eseguita come una **microVM Firecracker** (una tecnologia di virtualizzazione leggera) su host bare-metal dotati di archiviazione NVMe, isolandola dalle altre sandbox e dalla macchina locale dello sviluppatore.[3][7]

L'analisi del repository pubblico su GitHub (`superserve-ai/superserve`, creato il 10 ottobre 2025; 533 stelle e 63 fork al 23 dicembre 2026) evidenzia un'importante distinzione di ambito:[1][2] - **Cosa è open source (Apache-2.0)**: la directory `packages/` contiene `cli` (`@superserve/cli`), `mcp` (`@superserve/mcp`), `python-sdk` (`superserve`, Python >=3.9), `sdk` (`@superserve/sdk`), `ui`, `tailwind-config` e `typescript-config`; `apps/` contiene `console` (dashboard basata su Next.js 16), `mcp` e `ui-docs`; sono inoltre presenti `docs/` (Mintlify) e test end-to-end, gestiti tramite Bun workspaces, Turborepo e uv.[1][2] Allo stesso modo, il sito web del progetto afferma che gli "SDK TypeScript e Python, la CLI e il server MCP sono su GitHub con licenza Apache-2.0" ("TypeScript and Python SDKs, the CLI, and the MCP server are on GitHub under Apache-2.0").[3] - **Cosa non è nel repository pubblico**: l'hypervisor delle microVM Firecracker ospitato e il runtime del server del piano di controllo (control plane) non sono presenti nel repository.[1] Per le infrastrutture private, il sito descrive l'opzione **"Deploy in your own VPC"** (distribuisci nella tua VPC) su AWS, GCP o Azure riservata a un ristretto gruppo di partner iniziali, anziché fornire documentazione per il self-hosting open source.[3]

## Funzionalità, server MCP e controlli di sicurezza (dichiarazioni del progetto)

Secondo il sito web di Superserve, gli annunci sul blog e le sintesi di directory di terze parti, la piattaforma offre le seguenti funzionalità:[3][4][6][7] - **Pausa, ripresa e biforcazione tramite snapshot (snapshot forking)**: la messa in pausa salva su disco lo stato della memoria, dei processi in esecuzione e del filesystem, interrompendo la fatturazione del calcolo durante l'inattività; i comandi successivi o le chiamate a `connect()` riattivano la sandbox. Gli snapshot consentono di creare diramazioni (fork) indipendenti a partire da uno stato preparato condiviso per esecuzioni o valutazioni in parallelo.[3][7] - **Rete programmabile**: supporta liste di autorizzazione e blocco (allow/deny list) del traffico in uscita per CIDR e domini, la registrazione delle richieste HTTP/HTTPS in uscita (consentite, bloccate o fallite) e URL di anteprima pubblici o protetti da token.[3][7] - **Broker di segreti**: il blog del progetto e le descrizioni sui marketplace indicano che le chiavi API non vengono inserite direttamente all'interno della sandbox; le variabili d'ambiente contengono invece token proxy e le credenziali reali vengono sostituite al margine della rete (network edge) esclusivamente per gli host di destinazione approvati, con registrazione di audit dell'utilizzo.[4][7] - **Interfacce e integrazioni**: supporta TypeScript, Python, API REST, CLI (`superserve mcp serve`) e `@superserve/mcp` (documentato in CorpusIQ per configurazioni MCP via stdio tramite `SUPERSERVE_API_KEY` o accesso da CLI mediante `~/.superserve/config.json`).[3][6] Gli articoli del blog pubblicati tra maggio e novembre 2026 descrivono integrazioni con le valutazioni Harbor/Terminal-Bench, Cursor Cloud Agents, Phaser, Claude Managed Agents, Hermes e OpenClaw.[4] - **Prezzi e dichiarazioni di conformità**: Superserve dichiara che gli utenti possono iniziare con una prova gratuita limitata (senza carta di credito), con piani a pagamento a partire da **20 $/mese** che includono 20 $ di utilizzo, oltre ai livelli Pro ed Enterprise.[3] Il sito web dichiara che la piattaforma è conforme a HIPAA (**"HIPAA compliant"**) con certificazione **"SOC 2 Type II in audit"** (in fase di verifica) e rimanda a un trust center.[3]

## Versioni dei pacchetti e confronti non verificati

Al 23 dicembre 2026, il ramo `main` del repository GitHub riporta `@superserve/sdk` **0.15.0**, il pacchetto Python `superserve` **0.15.0**, `@superserve/cli` **2.0.0** e `@superserve/mcp` **0.8.0**.[1] Un precedente post della community su daily.dev (14 maggio 2026) faceva riferimento a una versione precedente dell'SDK, la `0.6.0`.[5]

La homepage di Superserve mostra un grafico sulla latenza di avvio attribuito a **"ComputeSDK, Oct 23, 2026"** (23 ottobre 2026), che indica il tempo mediano dalla chiamata `create()` al primo comando su 100 sandbox simultanee (`0,41 s` per Superserve, rispetto ai valori riportati per Cloudflare `0,68 s`, Vercel `0,72 s`, Modal `1,07 s`, Daytona `1,09 s`, E2B `1,44 s` e Google Cloud Run `3,12 s`).[3] Poiché la metodologia di test sottostante di ComputeSDK, la configurazione hardware e il set di dati grezzi non sono stati consultati né verificati in modo indipendente nell'ambito di questa analisi, tali cifre sono riportate esclusivamente come **dichiarazioni esposte dal progetto** e non come una classifica di prestazioni accertata in modo indipendente.[3]

## Limitazioni ed elementi non confermati

Al 23 dicembre 2026, i seguenti elementi non risultavano confermati nelle fonti esaminate:[1][3] - Audit di sicurezza indipendenti di terze parti sull'isolamento delle sandbox, sulla resistenza agli attacchi side-channel o sul completamento della certificazione SOC 2 Type II (indicata dal sito come "in audit").[3] - Tabelle complete dei prezzi per i livelli Pro ed Enterprise, limiti esatti di credito per la prova gratuita e termini degli accordi sul livello di servizio (SLA).[3] - Riproduzione indipendente o metodologia dettagliata alla base del grafico di latenza di ComputeSDK mostrato sulla homepage di Superserve.[3] - Codice pubblico per il deployment in self-hosting o istruzioni per eseguire il backend Firecracker al di fuori del servizio gestito di Superserve o del programma VPC per partner iniziali.[1][3]

## Domande frequenti

### L'intero backend di Superserve è open source?

No. Il repository GitHub con licenza Apache-2.0 (superserve-ai/superserve) contiene gli SDK TypeScript e Python, la CLI, il server MCP, la console Next.js, i pacchetti dell'interfaccia utente, la documentazione e i test. Il runtime ospitato delle microVM Firecracker e il piano di controllo non sono inclusi nel repository; l'utilizzo su cloud privato è offerto tramite un programma di onboarding VPC per partner iniziali. [1][2][3]

### Quali linguaggi SDK e strumenti fornisce Superserve?

Il repository include gli SDK per TypeScript (@superserve/sdk 0.15.0) e Python (superserve 0.15.0, che richiede Python 3.9 o versioni successive), una CLI (@superserve/cli 2.0.0), un server MCP (@superserve/mcp 0.8.0) e un'API REST. [1][2][3]

### Come funziona il broker di segreti di Superserve secondo la documentazione del progetto?

Secondo il blog di Superserve e la scheda sul marketplace, le chiavi API non vengono memorizzate direttamente all'interno della sandbox. Le variabili d'ambiente contengono token proxy e la piattaforma li sostituisce con la credenziale reale al margine della rete solo per gli host di destinazione approvati, registrando al contempo l'utilizzo. [4][7]

### È stato verificato in modo indipendente che Superserve sia più veloce di E2B, Modal o Daytona?

La homepage di Superserve cita un grafico di ComputeSDK datato 23 ottobre 2026 che riporta un tempo mediano di avvio di 0,41 s su 100 sandbox simultanee. Poiché la metodologia di test sottostante e i dati grezzi non sono stati verificati in modo indipendente nelle fonti esaminate, non è confermato che Superserve sia più veloce rispetto alle piattaforme concorrenti. [3]

### Quali dettagli sui prezzi e sulla conformità dichiara Superserve?

Il sito web indica una prova gratuita limitata senza carta di credito e piani a pagamento a partire da 20 $/mese (inclusi 20 $ di utilizzo), con livelli Pro ed Enterprise per sandbox di dimensioni maggiori. Dichiara inoltre la conformità allo standard HIPAA e che la certificazione SOC 2 Type II è attualmente in fase di audit. [3]

## Frasi citabili

- Il repository GitHub superserve-ai/superserve è distribuito con licenza Apache-2.0 e comprende gli SDK per TypeScript (@superserve/sdk 0.15.0) e Python (superserve 0.15.0, >=3.9), @superserve/cli (2.0.0), @superserve/mcp (0.8.0), l'interfaccia della console e la documentazione, ma non il runtime del server Firecracker ospitato. [1][2]
- Superserve descrive le proprie sandbox come microVM Firecracker che supportano pausa e ripresa (con conservazione di memoria, processi e disco), biforcazione tramite snapshot, regole di traffico in uscita per CIDR e domini, registrazione delle richieste e sostituzione delle credenziali al margine della rete. [3][4][7]
- Il sito web di Superserve dichiara che i piani a pagamento partono da 20 $/mese (20 $ di utilizzo inclusi), che il deployment su cloud privato avviene tramite onboarding VPC su AWS/GCP/Azure per partner iniziali e attesta la conformità HIPAA con certificazione SOC 2 Type II in fase di audit. [3]
- La homepage di Superserve mostra un grafico sulla latenza di avvio attribuito a ComputeSDK (23 ott 2026) che indica 0,41 s per Superserve, ma la metodologia dettagliata e una verifica indipendente non sono state esaminate. [3]
- CorpusIQ documenta la configurazione di @superserve/mcp tramite SUPERSERVE_API_KEY o accesso da CLI (~/.superserve/config.json) utilizzando il trasporto stdio. [6]

## Cronologia

- 2025-10-10: Creazione del repository pubblico GitHub superserve-ai/superserve. [1]
- 2026-05-14: daily.dev mette in evidenza il repository, citando la precedente versione 0.6.0 dell'SDK. [5]
- 2026-06-19: Superserve pubblica un articolo sul blog che presenta la sostituzione delle credenziali al margine della rete con Superserve Secrets (dopo un post del 12 giugno sull'integrazione con Claude Managed Agents). [4]
- 2026-10-01: Superserve pubblica un articolo sull'integrazione per l'esecuzione di Cursor Cloud Agents sulle sandbox Superserve. [4]
- 2026-11-04: Superserve pubblica una guida sull'esecuzione delle valutazioni Harbor e Terminal-Bench in sandbox cloud parallele. [4]
- 2026-12-22: Commit più recente inviato al ramo main di superserve-ai/superserve (rilevato il 23 dic 2026). [1]

## Fonti

1. superserve-ai/superserve: Sandbox infrastructure for AI Agents. GitHub / Superserve. https://github.com/superserve-ai/superserve (verificato 2026-12-23; tier 3: official site)
2. Superserve README.md. GitHub / Superserve. https://raw.githubusercontent.com/superserve-ai/superserve/main/README.md (verificato 2026-12-23; tier 3: official site)
3. Superserve | Virtual machines for long-running agents. Superserve. https://www.superserve.ai/ (verificato 2026-12-23; tier 3: official site)
4. Blog | Superserve - Virtual machines for long-horizon agents. Superserve. https://www.superserve.ai/blog/ (verificato 2026-12-23; tier 3: official site)
5. GitHub - superserve-ai/superserve: Sandbox infrastructure for AI Agents. daily.dev. pubblicato 2026-05-14. https://daily.dev/posts/yba8xuinv (verificato 2026-12-23; tier 2: academic or news)
6. Superserve MCP - Sandbox Infrastructure for AI Agents. CorpusIQ Docs. https://www.corpusiq.io/docs/hermes/mcp/servers/external/superserve-mcp (verificato 2026-12-23; tier 2: academic or news)
7. Superserve: Firecracker VM Sandboxes for AI Agents, Pricing. The AI Agent Marketplace. https://theaiagentmarketplace.ai/launches/superserve (verificato 2026-12-23; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Superserve." Versione 0f3d4c08, 2026-12-23. https://mimirwiki.com/it/wiki/superserve
---

Canonical page: [https://mimirwiki.com/it/wiki/superserve](https://mimirwiki.com/it/wiki/superserve)
