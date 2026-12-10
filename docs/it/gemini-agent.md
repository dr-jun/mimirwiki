---
title: "Agente Gemini"
subtitle: "Agente di IA aziendale di Google per flussi di lavoro multi-step tra app e agenti collaboratori specializzati"
canonical_url: https://mimirwiki.com/it/wiki/gemini-agent
language: it
page_class: entity
revision_sha256: 17633e5c03ed04845d91d1a90aa28d54e0e09e653c8e87345747b60607dfb64e
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/gemini-agent.md
  txt: https://mimirwiki.com/it/wiki/gemini-agent.txt
  json: https://mimirwiki.com/it/wiki/gemini-agent.json
  jsonld: https://mimirwiki.com/it/wiki/gemini-agent.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-agent
  ko: https://mimirwiki.com/ko/wiki/gemini-agent
  ja: https://mimirwiki.com/ja/wiki/gemini-agent
  zh: https://mimirwiki.com/zh/wiki/gemini-agent
  es: https://mimirwiki.com/es/wiki/gemini-agent
  de: https://mimirwiki.com/de/wiki/gemini-agent
  fr: https://mimirwiki.com/fr/wiki/gemini-agent
  pt: https://mimirwiki.com/pt/wiki/gemini-agent
  ru: https://mimirwiki.com/ru/wiki/gemini-agent
  hi: https://mimirwiki.com/hi/wiki/gemini-agent
  ar: https://mimirwiki.com/ar/wiki/gemini-agent
---

> Canonical page: [https://mimirwiki.com/it/wiki/gemini-agent](https://mimirwiki.com/it/wiki/gemini-agent)

# Agente Gemini

> L'agente Gemini è l'agente di IA per il lavoro di Google che esegue attività multi-step in Google Workspace e negli strumenti aziendali collegati tramite esecuzione persistente nel cloud e memoria condivisa. Annunciato nell'ottobre 2026 ed esteso a livello globale il 9 dicembre 2026, è ottimizzato per Gemini 4 Neon, supporta minis personali e di team e consente agli amministratori di attivare i modelli Anthropic Claude e i modelli OpenAI in anteprima.

L'agente Gemini è un agente di intelligenza artificiale aziendale sviluppato da Google che collega dati e strumenti professionali per eseguire flussi di lavoro in più passaggi in Google Workspace e applicazioni di terze parti. Presentato l'8 ottobre 2026, ha avviato l'espansione globale il 9 dicembre 2026 con agenti specializzati chiamati minis e una console di amministrazione unificata.

**Noto anche come:** Gemini agent for business, Gemini Minis

## Fatti chiave

- **Sviluppatore:** Google (Google Cloud e Workspace) [1]
- **Annuncio iniziale:** 2026-10-08 (Gemini at Work) [4]
- **Espansione globale:** 2026-12-09 (rilascio graduale) (al 2026-12-09) [1]
- **Modello principale:** Ottimizzato per Gemini 4 Neon (al 2026-12-09) [3]
- **Console di amministrazione:** gemini.admin.google.com (al 2026-12-09) [2]

## Dati essenziali

- **Sviluppatore:** Google [1]
- **Annuncio iniziale:** 2026-10-08 [4]
- **Inizio del rilascio globale:** 2026-12-09 (al 2026-12-09) [1]
- **Agenti specializzati:** Minis personali e minis di team (anteprima) (al 2026-12-09) [2]
- **Modelli supportati:** Famiglia Gemini 4; Claude 5.5 opzionale; anteprima OpenAI (al 2026-12-09) [3]
- **Standard di integrazione:** Connettori nativi e Model Context Protocol (MCP) [3]
- **Runtime di esecuzione:** microVM di Agent Compute Engine (sandbox isolate) [6]
- **Directory di identità:** Google Cloud Identity, Microsoft Entra ID, Okta (al 2026-12-09) [3]
- **Console di amministrazione:** gemini.admin.google.com (al 2026-12-09) [2]

## Panoramica e cronologia del rilascio dell'agente Gemini

L'agente Gemini è un agente di IA per il lavoro presentato dal CEO di Google Cloud Thomas Kurian a Gemini at Work l'8 ottobre 2026 per eseguire attività di conoscenza in più passaggi, analisi dei dati, generazione multimediale e programmazione a partire da obiettivi di alto livello.[4] A differenza degli strumenti di chat a turno singolo, l'agente Gemini opera in modo persistente nel cloud su web, mobile (iOS e Android), CLI e applicazioni integrate, mantenendo memoria di sessione, semantica, procedurale ed episodica tra i dispositivi.[3][4]

Il 9 dicembre 2026 il CEO di Google e Alphabet Sundar Pichai, Google Cloud e Google Workspace hanno annunciato un'espansione globale graduale dell'agente Gemini insieme ad agenti specializzati chiamati minis e a una console di amministrazione unificata.[1][2][3] Un report indipendente di The Verge ha confermato il rilascio progressivo delle integrazioni Workspace, delle opzioni multi-modello e dei minis di team in anteprima.[7] Dal 9 dicembre 2026 il rilascio è iniziato per i nuovi clienti self-service Google Workspace Business Standard e Business Plus (sia all'interno delle app Workspace sia nell'esperienza standalone web e mobile) e per i clienti Business Starter (solo esperienza standalone web e mobile).[2] I clienti Business ed Enterprise idonei già esistenti vengono integrati nelle settimane successive, mentre Enterprise Starter, Google Workspace for Education e gli account personali Google One sono esclusi dal rilascio iniziale; le date precise di accesso per singola organizzazione e la disponibilità regionale finale restano non divulgate.[2]

## Integrazione in Google Workspace e minis

L'agente Gemini opera direttamente all'interno delle applicazioni Google Workspace, tra cui Gmail, Google Chat, Docs, Sheets, Slides, Drive e Calendar.[2][3] Nell'AI Inbox di Gmail gli utenti possono delegare attività multi-step con un clic, come recuperare cronoprogrammi da Drive per redigere risposte o consolidare conversazioni con fornitori in fogli di monitoraggio di Sheets, mentre i passaggi di conferma con supervisione umana sospendono l'esecuzione prima dell'invio di messaggi esterni o inviti di calendario.[2]

Per separare il contesto privato dell'utente dai flussi di lavoro condivisi del team, Google ha introdotto un modello a doppio agente basato su agenti specializzati chiamati minis.[2][3] I minis personali agiscono come estensioni private dell'agente Gemini di un singolo utente con le sue autorizzazioni esistenti e non possono inviare comunicazioni esterne senza approvazione esplicita.[2][3] I minis di team operano come agenti collaboratori dotati di account Workspace dedicato, indirizzo e-mail (`name@agents.yourcompany.com`), spazio Drive, Calendar e computer nel cloud; partono senza alcun accesso ai dati privati e vedono solo cartelle, conversazioni o spazi Chat condivisi esplicitamente con loro.[2][3] In Google Chat e Google Docs i colleghi possono usare `@mention` verso un mini di team per classificare segnalazioni o proporre modifiche tracciate nella cronologia delle versioni sotto la sua identità verificata.[2] Il rilascio in anteprima è partito dai minis di team, con i minis personali e la collaborazione multiutente per i minis di team in Chat, Docs ed e-mail previsti in fasi successive.[2]

## Scelta dei modelli e ancoraggio ai dati aziendali

L'agente Gemini è ottimizzato per Gemini 4 Neon e instrada dinamicamente le richieste tra Gemini 4 Argon e Gemini 4 Hydrogen in base alla complessità dell'attività e ai requisiti di latenza.[3] Google supporta inoltre modelli fondazionali di terze parti nello stesso perimetro di sicurezza mediante attivazione opzionale dell'amministratore: dal 9 dicembre 2026 gli amministratori possono abilitare [Claude](https://mimirwiki.com/it/wiki/claude) Opus 5.5 e Claude Sonnet 5.5 di Anthropic su Google Cloud, mentre l'anteprima dei modelli OpenAI è prevista per la settimana successiva.[1][3][7]

Per accedere ai dati aziendali senza copiare tabelle, l'agente Gemini si collega ad Agentic Data Cloud di Google, includendo Knowledge Catalog (attivo per impostazione predefinita in anteprima per le definizioni semantiche aziendali e l'applicazione dei permessi) e Borderless Lakehouse per interrogazioni sul posto su BigQuery, database operativi, AWS, Azure, Databricks e Snowflake.[3] Nei propri benchmark interni, Google ha riferito che ancorare gli agenti a Knowledge Catalog ha prodotto una precisione quasi 4 volte superiore, fino al 33% di latenza in meno e fino al 75% di token in meno.[1][3] Attraverso connettori nativi e lo standard aperto [Model Context Protocol](https://mimirwiki.com/it/wiki/model-context-protocol) (MCP), l'agente Gemini si integra con oltre 20 partner validati al lancio, tra cui Salesforce (inclusi Slack e Tableau), Jira, Microsoft 365, ServiceNow, GitHub e Workday.[2][3]

## Infrastruttura di calcolo e governance aziendale

L'agente Gemini esegue le attività in sandbox microVM effimere, isolate a livello hardware e basate su Agent Compute Engine, presentato da Google Cloud il 22 ottobre 2026.[3][6] Eseguita con l'unità di elaborazione dell'infrastruttura (IPU) di offload Titanium di Google, ogni microVM utilizza condivisione di memoria copy-on-write, checkpoint e ripristino rapidi per le pause di inattività, persistenza Hyperdisk dedicata e Agent Identity basata su SPIFFE e verificata crittograficamente, con credenziali di servizio iniettate all'esterno della sandbox.[6]

Per il controllo a livello di organizzazione, Google ha lanciato il 9 dicembre 2026 una console di amministrazione unificata (`gemini.admin.google.com`) che consente ai team IT e di sicurezza di gestire agenti, responsabili umani designati, connettori, competenze, disponibilità dei modelli, regole di conformità e limiti di spesa in tempo reale.[2][3][5] Il traffico in uscita verso gli strumenti passa attraverso Agent Gateway con controllo Model Armor contro prompt injection e perdite di dati, mentre ogni chiamata agli strumenti viene registrata in log di audit immutabili.[3][6] Google dichiara che prompt, dati e contesto di Workspace e delle aziende non sono utilizzati per addestrare i modelli fondazionali Gemini senza esplicita autorizzazione, e la creazione di minis di team è disattivata per impostazione predefinita nelle organizzazioni aziendali finché non viene abilitata dagli amministratori.[2][3]

## Domande frequenti

### Che cos'è l'agente Gemini?

L'agente Gemini è l'agente di IA aziendale di Google che si collega a Google Workspace, ai database aziendali e agli strumenti di terze parti per completare lavori in più passaggi nel cloud. È stato annunciato l'8 ottobre 2026 e ha avviato un'espansione globale graduale il 9 dicembre 2026. [1][3][4]

### In cosa differiscono i minis personali dai minis di team?

I minis personali operano con l'identità e i permessi Workspace di un singolo utente per attività private e richiedono l'approvazione dell'utente per le comunicazioni esterne. I minis di team ricevono un proprio account Workspace verificato e un indirizzo e-mail (`name@agents.yourcompany.com`), partono senza accesso ai dati privati e accedono solo ai file e agli spazi condivisi esplicitamente con loro. [2][3]

### L'agente Gemini può utilizzare modelli di Anthropic o OpenAI?

Sì. Pur essendo ottimizzato per Gemini 4 Neon con instradamento dinamico tra i modelli Gemini 4, dal 9 dicembre 2026 gli amministratori possono abilitare in opt-in Anthropic Claude Opus 5.5 e Claude Sonnet 5.5, con i modelli OpenAI in anteprima dalla settimana successiva. [1][3][7]

### Quali piani Google Workspace ricevono il rilascio iniziale di dicembre 2026?

Dal 9 dicembre 2026 il rilascio è iniziato per i nuovi clienti self-service Business Standard e Business Plus (in-app e standalone) e Business Starter (solo web e mobile standalone). I piani Business ed Enterprise idonei già esistenti seguono nelle settimane successive, mentre Enterprise Starter, Education e gli account personali Google One sono inizialmente esclusi. [2]

### Come protegge e governa Google l'agente Gemini?

Le attività vengono eseguite in microVM effimere isolate a livello hardware di Agent Compute Engine con Agent Identity crittografica, ispezione firewall di Agent Gateway, difese Model Armor contro il prompt injection e controlli centralizzati su gemini.admin.google.com. Google dichiara che i dati aziendali Workspace non vengono usati per addestrare modelli fondazionali senza autorizzazione. [2][3][6]

## Frasi citabili

- Google Cloud ha presentato per la prima volta l'agente Gemini come agente di IA universale per il lavoro l'8 ottobre 2026 a Gemini at Work. [4]
- Il 9 dicembre 2026 Google ha avviato un'espansione globale graduale dell'agente Gemini in Google Workspace insieme ad agenti specializzati chiamati minis e alla console di amministrazione gemini.admin.google.com. [1][2][3]
- I minis di team ricevono un account Workspace dedicato e un indirizzo e-mail (`name@agents.yourcompany.com`) senza accesso predefinito ai dati privati degli utenti. [2][3]
- Dal 9 dicembre 2026 gli amministratori dell'agente Gemini possono attivare Anthropic Claude Opus 5.5 e Claude Sonnet 5.5 su Google Cloud, con i modelli OpenAI previsti in anteprima la settimana successiva. [1][3][7]
- La disponibilità iniziale del 9 dicembre 2026 riguarda i nuovi clienti self-service Workspace Business Standard, Business Plus e Business Starter (solo versione standalone), escludendo Enterprise Starter, Education e account personali Google One. [2]
- L'agente Gemini esegue attività in microVM effimere isolate a livello hardware supportate da Agent Compute Engine, Agent Gateway e Model Armor di Google Cloud. [3][6]

## Cronologia

- 2026-10-08: Il CEO di Google Cloud Thomas Kurian presenta l'agente Gemini per il lavoro a Gemini at Work 2026. [4]
- 2026-10-15: Google Cloud illustra i flussi di lavoro per startup, la connettività MCP e i limiti di spesa in tempo reale di Cloud Billing per l'agente Gemini. [5]
- 2026-10-22: Google Cloud presenta le microVM di Agent Compute Engine e la governance estesa di Agent Gateway alla base dell'agente Gemini. [6]
- 2026-12-09: Google annuncia l'espansione globale graduale dell'agente Gemini in Google Workspace, il rilascio in anteprima dei minis di team, l'opt-in multi-modello e la console di amministrazione unificata. [1][2][3][7]

## Fonti

1. Gemini agent for business expands globally. Google. pubblicato 2026-12-09. https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/ (verificato 2026-12-10; tier 3: official site)
2. New Gemini agent integrated in Google Workspace apps | Google Workspace Blog. Google Workspace. pubblicato 2026-12-09. https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace (verificato 2026-12-10; tier 3: official site)
3. Whats new with the Gemini agent | Google Cloud Blog. Google Cloud. pubblicato 2026-12-09. https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent (verificato 2026-12-10; tier 3: official site)
4. Gemini at Work 2026: Introducing Gemini agent | Google Cloud Blog. Google Cloud. pubblicato 2026-10-08. https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026 (verificato 2026-12-10; tier 3: official site)
5. What the Gemini agent means for startups | Google Cloud Blog. Google Cloud. pubblicato 2026-10-15. https://cloud.google.com/blog/topics/startups/what-the-gemini-agent-means-for-startups (verificato 2026-12-10; tier 3: official site)
6. Introducing Agent Compute Engine and expanding agent governance | Google Cloud Blog. Google Cloud. pubblicato 2026-10-22. https://cloud.google.com/blog/topics/ai-infrastructure/introducing-agent-compute-engine-and-expanded-agent-governance (verificato 2026-12-10; tier 3: official site)
7. Google is rolling out its Gemini AI agent for work | The Verge. The Verge. pubblicato 2026-12-09. https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis (verificato 2026-12-10; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Agente Gemini." Versione 17633e5c, 2026-12-10. https://mimirwiki.com/it/wiki/gemini-agent
---

Canonical page: [https://mimirwiki.com/it/wiki/gemini-agent](https://mimirwiki.com/it/wiki/gemini-agent)
