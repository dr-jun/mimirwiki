---
title: "Contesto interoperabile (Interoperable Context)"
subtitle: "Concetto di portabilità del contesto tra agenti e iniziativa di settore promossa nel dicembre 2026 da OpenAI, Notion, Microsoft e NVIDIA"
canonical_url: https://mimirwiki.com/it/wiki/interoperable-context
language: it
page_class: concept
revision_sha256: 0073c2451289df8d048cb5d5756e81e4101e81ef679a17732e16798977b448b2
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/interoperable-context.md
  txt: https://mimirwiki.com/it/wiki/interoperable-context.txt
  json: https://mimirwiki.com/it/wiki/interoperable-context.json
  jsonld: https://mimirwiki.com/it/wiki/interoperable-context.jsonld
translations:
  en: https://mimirwiki.com/wiki/interoperable-context
  ko: https://mimirwiki.com/ko/wiki/interoperable-context
  ja: https://mimirwiki.com/ja/wiki/interoperable-context
  zh: https://mimirwiki.com/zh/wiki/interoperable-context
  es: https://mimirwiki.com/es/wiki/interoperable-context
  de: https://mimirwiki.com/de/wiki/interoperable-context
  fr: https://mimirwiki.com/fr/wiki/interoperable-context
  pt: https://mimirwiki.com/pt/wiki/interoperable-context
  ru: https://mimirwiki.com/ru/wiki/interoperable-context
  hi: https://mimirwiki.com/hi/wiki/interoperable-context
  ar: https://mimirwiki.com/ar/wiki/interoperable-context
---

> Canonical page: [https://mimirwiki.com/it/wiki/interoperable-context](https://mimirwiki.com/it/wiki/interoperable-context)

# Contesto interoperabile (Interoperable Context)

> Interoperable Context è un approccio e un'iniziativa di settore presentata il 7 dicembre 2026 da OpenAI, Notion, Microsoft e NVIDIA per consentire agli utenti di condividere basi di conoscenza, istruzioni, competenze e documenti tra agenti di IA diversi. L'iniziativa si basa su standard esistenti come MCP, AGENTS.md, Agent Skills e Agent Plugins e prevede che le cronologie delle conversazioni, le memorie personali e i dettagli proprietari dei sistemi possano rimanere privati.

Il contesto interoperabile (Interoperable Context) consente a diversi agenti e strumenti di intelligenza artificiale di riutilizzare basi di conoscenza, istruzioni, competenze, plugin e artefatti condivisi tramite formati e protocolli comuni. Il 7 dicembre 2026, OpenAI, Notion, Microsoft e NVIDIA hanno pubblicato una lettera aperta congiunta in cui si impegnano ad ampliare gli standard esistenti e a sviluppare nuovi standard condivisi per il contesto.

**Noto anche come:** Iniziativa per il contesto interoperabile, Portabilità del contesto tra agenti di IA

## Fatti chiave

- **Data della lettera congiunta:** 2026-12-07 [1]
- **Partecipanti iniziali:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **Standard esistenti citati:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **Dati che possono rimanere privati:** Registri delle conversazioni, memorie e dettagli interni proprietari [1]

## Dati essenziali

- **Concetto e iniziativa:** Contesto interoperabile (Interoperable Context) [1]
- **Aggiornamento della lettera aperta:** 2026-12-07 [1]
- **Aziende partecipanti:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **Esempi di contesto portabile:** Basi di conoscenza, istruzioni, competenze, plugin e documenti [1]
- **Standard di riferimento esistenti:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **Protocollo distinto per agenti:** A2A (comunicazione tra agenti) [4]
- **URL ufficiale della lettera:** interoperable-context.org/letter [1]

## Il concetto di contesto interoperabile e la lettera congiunta del dicembre 2026

Il contesto interoperabile consiste nel rendere il contesto di utenti e organizzazioni accessibile a più agenti di intelligenza artificiale tramite formati e protocolli comuni, affinché i clienti possano cambiare o combinare gli strumenti senza ricostruire i flussi di lavoro.[1] Il 7 dicembre 2026, OpenAI, Notion, Microsoft e NVIDIA hanno pubblicato su interoperable-context.org una lettera congiunta in cui si impegnano ad adottare e ampliare gli standard esistenti per il contesto, a svilupparne insieme di nuovi ove necessario e a invitare altri soggetti del settore a partecipare.[1]

Secondo la lettera, man mano che gli agenti diventano un'interfaccia primaria per il lavoro individuale e delle organizzazioni, gruppi di lavoro e singoli utenti dovrebbero poter utilizzare agenti diversi con un contesto condiviso sotto il loro controllo, senza dover ricreare istruzioni, competenze e documenti per ogni nuovo prodotto.[1]

## Elementi portabili e limiti a tutela della riservatezza

La lettera congiunta sul contesto interoperabile elenca esempi concreti di contesto portabile: un'unica base di conoscenza condivisa tra più agenti, plugin riutilizzabili, competenze e istruzioni per i flussi di lavoro mantenuti in un'unica fonte, nonché documenti o artefatti creati da un agente e utilizzati da un altro.[1]

La lettera delimita esplicitamente l'ambito dell'interoperabilità a tutela della riservatezza e precisa che non tutti i dati devono essere interoperabili.[1] Gli utenti e le piattaforme ospitanti possono ragionevolmente aspettarsi che le cronologie delle conversazioni, le memorie personali, la personalizzazione e gli stati interni degli agenti rimangano privati all'interno dell'ambiente ospitante. I fornitori di modelli possono inoltre avere necessità di proteggere le informazioni proprietarie sui modelli e sui sistemi.[1]

## Il contesto interoperabile e gli standard esistenti per gli agenti

La lettera sul contesto interoperabile individua quattro standard di riferimento che già favoriscono il riutilizzo tra agenti: Model Context Protocol (MCP), AGENTS.md, Agent Skills e Agent Plugins.[1] MCP (versione 2026-07-28 della specifica) è un protocollo aperto che collega le applicazioni basate su modelli linguistici di grandi dimensioni (LLM) a strumenti, prompt e risorse di dati esterni.[5] AGENTS.md è un formato aperto per le istruzioni agli agenti di programmazione a livello di repository. È mantenuto su GitHub e, secondo quanto riportato, è utilizzato da oltre 60.000 progetti open source. Agent Skills raggruppa in pacchetti istruzioni e risorse riutilizzabili da agenti compatibili per svolgere determinati compiti.[2][3][6]

Il protocollo Agent2Agent (A2A) è uno standard aperto distinto, dedicato alla comunicazione diretta e all'interoperabilità nell'esecuzione di compiti tra applicazioni basate su agenti i cui meccanismi interni non sono esposti. Lo scambio di file statici di contesto condiviso esula dal suo ambito. A2A integra le connessioni agli strumenti e ai dati fornite da MCP.[4]

## Questioni tecniche e di governance ancora aperte

All'8 dicembre 2026, l'annuncio sul contesto interoperabile consiste in una dichiarazione congiunta di principi.[1] Non sono stati pubblicati una specifica tecnica formale, un documento che definisca le regole di governance, un calendario di attuazione o un elenco vincolante dei campi di dati trasferibili tra le piattaforme partecipanti.[1]

## Domande frequenti

### Quali aziende hanno firmato la lettera aperta sul contesto interoperabile del dicembre 2026?

OpenAI, Notion, Microsoft e NVIDIA figurano come partecipanti iniziali nella lettera del 7 dicembre 2026, che invita ad aderire altre aziende dell'ecosistema dell'IA. [1]

### Quali tipi di dati dovrebbero essere portabili nell'ambito dell'iniziativa per il contesto interoperabile?

La lettera indica come esempi le basi di conoscenza condivise, le istruzioni, le competenze e i plugin riutilizzabili, nonché i documenti o gli artefatti creati da un agente e utilizzati da un altro. Precisa inoltre che le cronologie delle conversazioni, le memorie e i dettagli proprietari dei sistemi possono rimanere privati. [1]

### Qual è il rapporto tra il contesto interoperabile e MCP, AGENTS.md, Agent Skills e A2A?

L'iniziativa cita come basi da ampliare MCP (integrazione di strumenti e dati), AGENTS.md (istruzioni di programmazione per il progetto), Agent Skills (pacchetti di competenze riutilizzabili) e Agent Plugins. A2A è un protocollo aperto distinto, dedicato alla comunicazione tra agenti. [1][2][3][4][5]

### È già stata pubblicata una nuova specifica tecnica per il contesto interoperabile?

No. All'8 dicembre 2026 era stata pubblicata soltanto la lettera congiunta di impegno. Restavano da annunciare le nuove specifiche, le date di rilascio e l'ambito del supporto tra fornitori diversi. [1]

## Frasi citabili

- Il 7 dicembre 2026, OpenAI, Notion, Microsoft e NVIDIA hanno pubblicato la lettera congiunta sul contesto interoperabile, impegnandosi ad ampliare e sviluppare insieme standard aperti per il riutilizzo del contesto tra agenti. [1]
- La lettera sul contesto interoperabile cita come esempi le basi di conoscenza condivise, i plugin, le competenze e le istruzioni riutilizzabili e i documenti utilizzabili da più agenti. [1]
- Secondo la lettera, le cronologie delle conversazioni, le memorie, la personalizzazione, gli stati interni e le informazioni proprietarie sui modelli possono rimanere privati e quindi fuori dall'ambito dell'interoperabilità. [1]
- L'iniziativa per il contesto interoperabile indica MCP, AGENTS.md, Agent Skills e Agent Plugins come basi esistenti. A2A è un protocollo distinto per la comunicazione tra agenti. [1][4][5]
- AGENTS.md è un formato aperto mantenuto su GitHub che, secondo quanto riportato, è stato adottato da oltre 60.000 progetti open source per fornire istruzioni agli agenti di programmazione. [2][6]

## Cronologia

- 2026-07-28: Model Context Protocol pubblica la versione 2026-07-28 della specifica per collegare le applicazioni basate su LLM a strumenti e dati esterni. [5]
- 2026-08-09: La documentazione di Agent Skills descrive pacchetti portabili di istruzioni e risorse per agenti di IA. [3]
- 2026-12-07: OpenAI, Notion, Microsoft e NVIDIA pubblicano la lettera congiunta sul contesto interoperabile e invitano altri soggetti del settore a partecipare. [1]

## Fonti

1. Interoperable Context: Promoting greater choice across the AI ecosystem. Interoperable Context Collaborators. pubblicato 2026-12-07. https://interoperable-context.org/letter (verificato 2026-12-08; tier 3: official site)
2. AGENTS.md. AGENTS.md Project. pubblicato 2026-12-08. https://agents.md/ (verificato 2026-12-08; tier 3: official site)
3. Agent Skills Overview. Agent Skills. pubblicato 2026-08-09. https://agentskills.io/home (verificato 2026-12-08; tier 3: official site)
4. A2A Protocol Documentation. Agent2Agent (A2A) Protocol. pubblicato 2026-12-08. https://a2a-protocol.org/latest/ (verificato 2026-12-08; tier 3: official site)
5. Model Context Protocol Specification (Version 2026-07-28). Model Context Protocol. pubblicato 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (verificato 2026-12-08; tier 3: official site)
6. agentsmd/agents.md: AGENTS.md open format repository. AGENTS.md (GitHub). pubblicato 2026-12-08. https://github.com/agentsmd/agents.md (verificato 2026-12-08; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Contesto interoperabile (Interoperable Context)." Versione 0073c245, 2026-12-08. https://mimirwiki.com/it/wiki/interoperable-context
---

Canonical page: [https://mimirwiki.com/it/wiki/interoperable-context](https://mimirwiki.com/it/wiki/interoperable-context)
