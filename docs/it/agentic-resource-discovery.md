---
title: "Agentic Resource Discovery (ARD)"
subtitle: "Specifica aperta di discovery federata che consente ai client IA di individuare strumenti esterni, skill, server MCP e agenti prima dell'invocazione"
canonical_url: https://mimirwiki.com/it/wiki/agentic-resource-discovery
language: it
page_class: concept
revision_sha256: 372deec91141e04dd8aeabde757c8d510cd879c6221489576aa109f362b78019
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/it/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/it/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/it/wiki/agentic-resource-discovery.jsonld
translations:
  en: https://mimirwiki.com/wiki/agentic-resource-discovery
  ko: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
  ja: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
  zh: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
  es: https://mimirwiki.com/es/wiki/agentic-resource-discovery
  de: https://mimirwiki.com/de/wiki/agentic-resource-discovery
  fr: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
  pt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
  ru: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
  hi: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
  ar: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/it/wiki/agentic-resource-discovery](https://mimirwiki.com/it/wiki/agentic-resource-discovery)

# Agentic Resource Discovery (ARD)

> Pubblicata come Proposta v0.91 il 26 agosto 2026 (redatta da collaboratori di Google e Hugging Face insieme a R.V. Guha), ARD si abbina ad AI Catalog (/.well-known/ai-catalog.json) tramite manifest /.well-known/ard.json e query POST /search. Il 14 dicembre 2026 il Google Developers Blog ha evidenziato l'allineamento dell'ecosistema tra SAP Agent Gateway, AWS, Microsoft e GitHub, Cisco, Snowflake, Hugging Face e Google, oltre alla ricerca congiunta sulla fiducia crittografica con MIT Media Lab e Cisco Outshift.

Agentic Resource Discovery (ARD) è una specifica aperta di discovery che consente ai client IA di interrogare servizi di discovery federati per individuare capacità esterne quali agenti, server MCP, skill, plugin e API prima di invocarle. ARD si colloca rigorosamente prima dell'esecuzione e si basa sugli inventari leggibili da macchina di AI Catalog.

**Noto anche come:** ARD, Agent Resource Discovery

## Fatti chiave

- **Versione della specifica:** Proposta v0.91 (26 agosto 2026) (al 2026-12-15) [3]
- **Manifest Well-Known:** /.well-known/ard.json e /.well-known/ai-catalog.json [1]
- **Tipi di risorse indicizzate:** Plugin per agenti, skill, server MCP, agenti A2A [1]
- **Stato della bozza IETF:** Internet-Draft individuale (30 ott 2026; non RFC) (al 2026-12-15) [6]
- **Allineamento dell'ecosistema:** SAP, AWS, Microsoft/GitHub, Cisco, Snowflake, HF, Google (al 2026-12-15) [1]

## Dati essenziali

- **Nome della specifica:** Agentic Resource Discovery (ARD) [2]
- **Abbreviazione:** ARD [2]
- **Versione della proposta:** v0.91 (datata 26 agosto 2026) [3]
- **Autori della v0.91:** Junjie Bu (Google), R.V. Guha, Shaun Smith (HF) [3]
- **Livello complementare:** AI Catalog (ai-catalog.io) [4]
- **Formato di descrizione:** Nodi e namespace JSON-LD [3]
- **Sottomissione IETF:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **Limite di ambito:** Solo discovery pre-invocazione (non un runtime) [2]

## Scopo di Agentic Resource Discovery e relazione con AI Catalog

Agentic Resource Discovery (ARD) definisce come i client IA chiedono ai servizi di discovery ('finder') quali capacità esterne esistano per una determinata attività prima di eseguire qualsiasi operazione.[2][3] ARD non è esplicitamente un runtime di esecuzione e non sostituisce protocolli come MCP, A2A o Agent Skills; una volta che un client individua una voce corrispondente, invoca tale risorsa utilizzando il protocollo nativo e i controlli di accesso propri della risorsa.[1][2]

ARD opera sopra la specifica complementare AI Catalog: gli editori espongono inventari di risorse leggibili da macchina su `/.well-known/ai-catalog.json`, mentre ARD definisce manifest pronti per la ricerca (`/.well-known/ard.json`), query `POST /search` a runtime e rinvii federati tra più finder indipendenti tramite descrizioni JSON-LD.[1][3][4][5]

## Tipi di risorse indicizzate da Agentic Resource Discovery

Secondo la panoramica del 14 dicembre 2026 sul Google Developers Blog, i cataloghi AI Catalog e i finder ARD indicizzano attualmente quattro categorie principali di risorse affinché i client possano caricare progressivamente solo gli strumenti o gli agenti necessari a un flusso di lavoro.[1]

| Tipo di risorsa | Packaging / Descrittore | Risoluzione tramite ARD | Fonte |
| --- | --- | --- | --- |
| Plugin per agenti | Manifest `plugin.json` con `skills/` e `mcp.json` opzionali | Indicizzato per la discovery di pacchetti prima del caricamento | [1] |
| Skill per agenti | Istruzioni `SKILL.md` e bundle multi-file | Classificato tramite `representativeQueries` per divulgazione progressiva | [1] |
| Client e server MCP | MCP Server Card | `POST /search` risolve endpoint di trasporto remoti e versioni di protocollo | [1] |
| Agenti A2A | Agent Card, `urn:air:<publisher>:...`, manifest di fiducia firmato | Collega le capacità di agenti peer a un'identità verificabile dell'editore | [1] |

## Allineamento dell'ecosistema Agentic Resource Discovery e stato della bozza IETF

Il 14 dicembre 2026 il Google Developers Blog ha riferito di un allineamento dell'ecosistema attorno alla discovery aperta degli agenti che coinvolge SAP (che ha integrato AI Catalog e ARD in SAP Agent Gateway in disponibilità generale), AWS, Microsoft e GitHub, Cisco, Snowflake, Hugging Face e Google, insieme alle implementazioni di riferimento elencate dal gruppo di lavoro ARD.[1][7] Il post ha inoltre messo in luce la ricerca congiunta di MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) e Google per connettere cataloghi aziendali e sviluppatori indipendenti mediante fiducia crittografica.[1]

Parallelamente, un Internet-Draft individuale dell'IETF, `draft-jimenez-dawn-ard-initial-contact-00` (redatto da Jaime Jimenez, Junjie Bu e Jari Arkko, aggiornato l'ultima volta il 30 ottobre 2026), documenta i meccanismi di contatto iniziale per ARD.[6] L'IETF Datatracker precisa che si tratta di una sottomissione individuale priva di flusso RFC definito, di approvazione IETF e di status formale nel processo di standardizzazione IETF.[6]

## Limiti di standardizzazione e adozione di Agentic Resource Discovery

Al 15 dicembre 2026 ARD v0.91 rimane una proposta di specifica e il documento IETF associato è un Internet-Draft individuale anziché uno standard adottato da un gruppo di lavoro o una RFC finalizzata.[3][6]

L'effettiva interoperabilità tra fornitori, i tassi di adozione in produzione su AWS, Microsoft/GitHub, Cisco, Snowflake e sulle altre piattaforme citate, nonché l'esatto perimetro di funzionalità supportato dall'implementazione di ciascun fornitore richiedono una verifica indipendente fornitore per fornitore.[1][7]

## Domande frequenti

### Agentic Resource Discovery (ARD) sostituisce MCP o A2A?

No. ARD interviene rigorosamente prima dell'invocazione per aiutare i client IA a trovare risorse esterne. Una volta individuate, le risorse come server MCP, agenti A2A, skill o API vengono invocate tramite i rispettivi protocolli nativi e controlli di accesso. [1][2]

### Come collaborano ARD e AI Catalog?

AI Catalog definisce come gli editori elencano le risorse su /.well-known/ai-catalog.json, mentre ARD si costruisce sopra di esso con manifest /.well-known/ard.json, query POST /search a runtime e rinvii federati tra finder. [1][4][5]

### ARD è uno standard ufficiale RFC dell'IETF?

No. Al 15 dicembre 2026, draft-jimenez-dawn-ard-initial-contact-00 (aggiornato il 30 ottobre 2026) è un Internet-Draft individuale privo di flusso RFC o approvazione formale IETF, e la specifica ARD v0.91 è una proposta. [3][6]

### Quali piattaforme sono state citate come allineate su ARD nel dicembre 2026?

Il 14 dicembre 2026 il Google Developers Blog ha citato SAP Agent Gateway (disponibilità generale), AWS, Microsoft e GitHub, Cisco, Snowflake, Hugging Face e Google, oltre alla ricerca congiunta con MIT Media Lab e Cisco Outshift. [1]

## Frasi citabili

- Agentic Resource Discovery (ARD) è una specifica aperta di discovery pre-invocazione (Proposta v0.91, 26 agosto 2026) che usa JSON-LD per aiutare i client IA a individuare strumenti esterni, skill, server MCP e agenti. [2][3]
- ARD si basa su AI Catalog (/.well-known/ai-catalog.json) definendo manifest /.well-known/ard.json, query POST /search e rinvii federati tra finder indipendenti. [1][4][5]
- Il 14 dicembre 2026 il Google Developers Blog ha segnalato l'allineamento sulla discovery aperta degli agenti che coinvolge SAP Agent Gateway (GA), AWS, Microsoft e GitHub, Cisco, Snowflake, Hugging Face e Google. [1]
- La ricerca congiunta di MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) e Google esplora la connessione tra cataloghi aziendali e sviluppatori indipendenti con fiducia crittografica. [1]
- Il documento IETF draft-jimenez-dawn-ard-initial-contact-00 (aggiornato il 30 ottobre 2026) è un Internet-Draft individuale privo di approvazione formale IETF o status RFC. [6]

## Cronologia

- 2026-08-26: Viene pubblicata la Proposta v0.91 della specifica ARD, riformulando il livello di descrizione della discovery federata in JSON-LD e namespace. [3]
- 2026-10-30: L'Internet-Draft individuale draft-jimenez-dawn-ard-initial-contact-00 sul contatto iniziale ARD viene aggiornato sull'IETF Datatracker. [6]
- 2026-12-14: Il Google Developers Blog illustra l'integrazione di ARD e AI Catalog in SAP Agent Gateway, l'allineamento più ampio delle piattaforme e la ricerca congiunta sulla fiducia con MIT Media Lab e Cisco Outshift. [1]

## Fonti

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. pubblicato 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (verificato 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (verificato 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. pubblicato 2026-08-26. https://agenticresourcediscovery.org/spec/ (verificato 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (verificato 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (verificato 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. pubblicato 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (verificato 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (verificato 2026-12-15; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Agentic Resource Discovery (ARD)." Versione 372deec9, 2026-12-15. https://mimirwiki.com/it/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/it/wiki/agentic-resource-discovery](https://mimirwiki.com/it/wiki/agentic-resource-discovery)
