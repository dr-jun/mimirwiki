---
title: "Agent gestiti da Claude per Amazon Bedrock"
subtitle: "Servizio in anteprima di Amazon Bedrock per la gestione di cicli, sessioni e tool di agenti Claude eseguiti nell'account del cliente"
canonical_url: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
language: it
page_class: entity
revision_sha256: 240b70422375d8f5479f606378c004f5a8b4aed7d49f9ff9d2049dee13d9eca0
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
  ko: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
  ja: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
  zh: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
  es: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
  de: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
  fr: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
  pt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
  ru: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
  hi: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
  ar: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock)

# Agent gestiti da Claude per Amazon Bedrock

> Annunciato in anteprima il 1° dicembre 2026 e dettagliato da AWS l'11 dicembre, il servizio di agenti gestiti da Claude per Amazon Bedrock esegue un harness di agenti ottimizzato per Claude e il ciclo di vita delle sessioni in 14 regioni AWS in Nord America, Sud America, Europa e Asia Pacifico. Mentre Amazon Bedrock orchestra i turni, i tentativi (retry), i negozi di memoria e i flussi di eventi, gli strumenti integrati come bash e file vengono eseguiti all'interno di un tool runner nell'account AWS del cliente (tramite AgentCore Runtime o self-hosted) utilizzando ruoli IAM, Amazon S3 e AgentCore Gateways.

Gli agenti gestiti da Claude per Amazon Bedrock (Claude Managed Agents for Amazon Bedrock) sono un servizio in anteprima pubblica di Amazon Web Services (AWS) e Anthropic che gestisce il ciclo degli agenti, le sessioni, gli eventi e le chiamate ai modelli per gli agenti autonomi basati su Claude all'interno di Amazon Bedrock, eseguendo al contempo strumenti integrati in un runner di strumenti controllato dal cliente.

**Noto anche come:** Agent gestiti da Claude su Bedrock, Bedrock Claude Managed Agents

## Fatti chiave

- **Fornitori:** Amazon Web Services (AWS) e Anthropic [1]
- **Lancio dell'anteprima:** 1° dicembre 2026 (anteprima pubblica) [1]
- **Regioni supportate:** 14 regioni AWS in 4 continenti (al 2026-12-12) [5]
- **Esecuzione degli strumenti:** AgentCore Runtime o runner self-hosted [7]
- **Fase di rilascio:** Anteprima pubblica (data di disponibilità generale non annunciata) (al 2026-12-12) [5]

## Dati essenziali

- **Nome del servizio:** Claude Managed Agents for Amazon Bedrock [1]
- **Piattaforma:** Amazon Bedrock (AWS) [1]
- **Partner di modelli:** Anthropic (Claude) [3]
- **Anteprima annunciata:** 1° dicembre 2026 [1]
- **Copertura regionale:** 14 regioni AWS (anteprima) [5]
- **Stati delle sessioni:** idle, running, terminated [6]

## Architettura e modello di esecuzione

AWS ha annunciato gli agenti gestiti da Claude per Amazon Bedrock in anteprima pubblica il 1° dicembre 2026, seguito da una panoramica del prodotto di Anthropic il 2 dicembre e da un post sul blog di architettura tecnica di AWS l'11 dicembre.[1][2][3] Il servizio fornisce API componibili e un harness di agenti ottimizzato specificamente per i modelli Claude, gestendo le chiamate agli strumenti, la gestione del contesto, i tentativi, le chiamate tra coordinatore e sub-agente e i negozi di memoria persistente all'interno dell'infrastruttura AWS.[3][4][5]

Nel modello di deployment di Bedrock, Amazon Bedrock esegue il ciclo dell'agente e le invocazioni del modello, mentre gli strumenti integrati come bash e file vengono eseguiti all'interno di un runner di strumenti nell'account AWS del cliente.[7] I clienti possono distribuire il tool runner come container per sessione su Amazon Bedrock AgentCore Runtime (supportato da un repository Amazon ECR denominato cma-tool-runner) oppure connettere un tool runner self-hosted sulle proprie macchine.[5][7] Le risorse IAM richieste includono ClaudeManagedAgentsSessionRole, CmaToolRunnerRuntimeRole (o CmaSelfHostedToolRunnerRole) e una policy ClaudeManagedAgentsCaller.[7]

## Sessioni, eventi e disponibilità regionale

Ciascuna sessione rappresenta una conversazione con un agente che mantiene lo stato tra i vari turni fino all'archiviazione o all'eliminazione.[6] Una sessione transita tra tre stati: idle (in attesa di input utente, approvazione della chiamata a uno strumento o risultati di strumenti personalizzati), running (in fase di esecuzione attiva di un turno o di uno strumento integrato) e terminated (terminata per archiviazione o errore, che non accetta ulteriori eventi).[6] Al termine di un turno, un evento session.status_idle segnala stop_reason.type come end_turn, requires_action o retries_exhausted, con i rifiuti del modello indicati in stop_details.[6]

Durante l'anteprima, gli agenti gestiti da Claude per Amazon Bedrock sono disponibili in 14 regioni AWS: US East (N. Virginia), US East (Ohio), US West (Oregon), Canada (Central), South America (San Paolo), Europe (Francoforte), Europe (Irlanda), Europe (Londra), Europe (Stoccolma), Asia Pacific (Mumbai), Asia Pacific (Seoul), Asia Pacific (Singapore), Asia Pacific (Sydney) e Asia Pacific (Tokyo).[5]

## Limiti dell'anteprima ed elementi non confermati

La documentazione AWS definisce diversi limiti dell'anteprima rispetto all'API autonoma di Anthropic.[5] I modelli devono essere specificati tramite l'ID del profilo di inferenza di Amazon Bedrock (ad esempio, us.anthropic.claude-sonnet-5-5), i nomi semplici dei modelli Claude vengono rifiutati e inference_geo non può essere impostato direttamente.[5] Gli strumenti integrati web_fetch e web_search non sono disponibili (la ricerca sul web viene invece instradata tramite un AgentCore Gateway), i server MCP devono essere collegati tramite AgentCore Gateways e non sono presenti API per ambienti, API per le skill di Anthropic, API per i file o API per i vault; i clienti montano cartelle o file di Amazon S3 sul runtime e recuperano credenziali a breve durata da AWS Secrets Manager.[5]

All'interno di un progetto, non esiste un isolamento integrato per singolo utente al di là delle autorizzazioni IAM sul progetto, e l'identità dell'utente finale JWT/on-behalf-of è limitata all'anteprima privata.[5] Al 12 dicembre 2026, la data di disponibilità generale (GA), i prezzi post-anteprima o le modifiche agli SLA e i benchmark indipendenti su scala di produzione rimangono non confermati.[1][5]

## Prerequisiti dell'account e ruoli IAM

AWS fornisce flussi di lavoro della console e un modello AWS CloudFormation per configurare i prerequisiti IAM e di runtime in un account cliente.[7] L'esecuzione gestita degli strumenti utilizza ClaudeManagedAgentsSessionRole (assunto dal servizio come execution_identity dell'agente), CmaToolRunnerRuntimeRole per il container AgentCore, un repository Amazon ECR denominato cma-tool-runner, un AgentCore Runtime denominato cma_tool_runner e la policy ClaudeManagedAgentsCaller.[7]

I clienti che eseguono gli strumenti esclusivamente sulle proprie macchine possono omettere il repository ECR e l'AgentCore Runtime e configurare invece CmaSelfHostedToolRunnerRole insieme al ruolo di sessione e alla policy del chiamante, mentre la policy del chiamante nega esplicitamente bedrock:CreateAnthropicSessionConnection in modo che i chiamanti dell'applicazione non possano collegare direttamente un tool runner.[7]

## Domande frequenti

### Cosa gestiscono gli agenti gestiti da Claude per Amazon Bedrock?

Amazon Bedrock gestisce il ciclo dell'agente ottimizzato per Claude, le sessioni, gli eventi, i tentativi, i negozi di memoria e le chiamate ai modelli, mentre gli strumenti integrati come bash e file vengono eseguiti in un tool runner all'interno dell'account AWS del cliente o su una macchina self-hosted. [3][4][7]

### Quali regioni AWS supportano l'anteprima?

L'anteprima è disponibile in 14 regioni AWS: N. Virginia, Ohio, Oregon, Canada (Central), San Paolo, Francoforte, Irlanda, Londra, Stoccolma, Mumbai, Seoul, Singapore, Sydney e Tokyo. [5]

### Quali sono le principali limitazioni dell'anteprima rispetto alle API Anthropic autonome?

I modelli devono utilizzare gli ID dei profili di inferenza di Bedrock, web_fetch e web_search integrati non sono disponibili (è necessario usare AgentCore Gateway), i server MCP richiedono AgentCore Gateways e i file/credenziali utilizzano Amazon S3 e AWS Secrets Manager anziché le API per file o vault di Anthropic. [5]

### Come comunica una sessione il proprio stato di esecuzione?

Le sessioni passano attraverso gli stati idle, running e terminated; quando un turno si interrompe, l'evento session.status_idle segnala stop_reason.type come end_turn, requires_action o retries_exhausted. [6]

## Frasi citabili

- AWS ha annunciato gli agenti gestiti da Claude per Amazon Bedrock in anteprima pubblica il 1° dicembre 2026 e ha pubblicato l'analisi approfondita dell'architettura tecnica l'11 dicembre 2026. [1][2][3]
- L'anteprima è disponibile in 14 regioni AWS in Nord America, Sud America, Europa e Asia Pacifico, inclusa Asia Pacific (Seoul). [5]
- Amazon Bedrock esegue il ciclo dell'agente e le chiamate al modello, mentre gli strumenti integrati vengono eseguiti in un tool runner dell'account del cliente su AgentCore Runtime o su macchine self-hosted tramite ruoli IAM. [4][5][7]
- I limiti dell'anteprima richiedono ID dei profili di inferenza di Bedrock, indirizzano MCP e ricerca web tramite AgentCore Gateways, sostituiscono le API di file e vault di Anthropic con Amazon S3 e AWS Secrets Manager e limitano l'identità JWT all'anteprima privata. [5]

## Cronologia

- 2026-12-01: AWS annuncia l'anteprima pubblica degli agenti gestiti da Claude per Amazon Bedrock. [1]
- 2026-12-02: Anthropic pubblica la sua panoramica del prodotto sugli agenti gestiti da Claude per Amazon Bedrock insieme a Claude Platform su AWS. [3]
- 2026-12-11: AWS pubblica un approfondimento sul Machine Learning Blog che descrive in dettaglio l'architettura dell'anteprima, le sessioni e il tool runner nell'account del cliente. [2]

## Fonti

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). pubblicato 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (verificato 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). pubblicato 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (verificato 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). pubblicato 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (verificato 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (verificato 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (verificato 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (verificato 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (verificato 2026-12-12; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Agent gestiti da Claude per Amazon Bedrock." Versione 240b7042, 2026-12-12. https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock)
