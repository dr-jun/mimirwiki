---
title: "GPTBot"
subtitle: "Crawler web automatizzato di OpenAI per la raccolta di dati di addestramento dei modelli di base di IA generativa"
canonical_url: https://mimirwiki.com/it/wiki/gptbot
language: it
page_class: entity
revision_sha256: 207ec1ef96dfecb31a580d7ab6a5307e96f5fbf0ea7ab1abb27e8369e8d9aa0a
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/gptbot.md
  txt: https://mimirwiki.com/it/wiki/gptbot.txt
  json: https://mimirwiki.com/it/wiki/gptbot.json
  jsonld: https://mimirwiki.com/it/wiki/gptbot.jsonld
translations:
  en: https://mimirwiki.com/wiki/gptbot
  ko: https://mimirwiki.com/ko/wiki/gptbot
  ja: https://mimirwiki.com/ja/wiki/gptbot
  zh: https://mimirwiki.com/zh/wiki/gptbot
  es: https://mimirwiki.com/es/wiki/gptbot
  de: https://mimirwiki.com/de/wiki/gptbot
  fr: https://mimirwiki.com/fr/wiki/gptbot
  pt: https://mimirwiki.com/pt/wiki/gptbot
  ru: https://mimirwiki.com/ru/wiki/gptbot
  hi: https://mimirwiki.com/hi/wiki/gptbot
  ar: https://mimirwiki.com/ar/wiki/gptbot
---

> Canonical page: [https://mimirwiki.com/it/wiki/gptbot](https://mimirwiki.com/it/wiki/gptbot)

# GPTBot

> A fine 2026 GPTBot si identifica con il token User-Agent GPTBot/1.4 (+https://openai.com/gptbot). I suoi prefissi IPv4 di uscita sono verificabili su openai.com/gptbot.json, che al 22 settembre 2026 elencava 18 blocchi CIDR. Tramite robots.txt (RFC 9309), i gestori dei siti possono bloccare GPTBot per escludere la raccolta di dati per l'addestramento e consentire OAI-SearchBot (39 blocchi IPv4) per mantenere la visibilità nella ricerca di ChatGPT. Tra gli standard IETF emergenti figurano AI Preferences (aipref) e le firme crittografiche di Web Bot Auth.

GPTBot è il principale web crawler automatizzato gestito da OpenAI per scoprire e recuperare contenuti web pubblici che possono essere utilizzati per addestrare modelli di fondazione di intelligenza artificiale generativa. Opera insieme a tre distinti user agent di OpenAI con ruoli funzionali separati: OAI-SearchBot (per l'indicizzazione della ricerca di ChatGPT), OAI-AdsBot (per la verifica delle landing page pubblicitarie) e ChatGPT-User (per la navigazione in tempo reale avviata dall'utente e le azioni dei GPT personalizzati).

**Noto anche come:** GPTBot/1.4, OAI-SearchBot, OAI-AdsBot, ChatGPT-User

## Fatti chiave

- **Operatore:** OpenAI (OpenAI OpCo, LLC) [1]
- **Token User-Agent attuale:** GPTBot/1.4 (+https://openai.com/gptbot) (al 2026-11-23) [1]
- **Intervalli IP pubblicati:** 18 prefissi IPv4 in notazione CIDR su openai.com/gptbot.json (aggiornamento del 22 settembre 2026) (al 2026-11-23) [2]
- **Altri agenti di OpenAI:** OAI-SearchBot/1.4 (ricerca), OAI-AdsBot/1.0 (annunci), ChatGPT-User/1.0 (azioni degli utenti) (al 2026-11-23) [1]

## Dati essenziali

- **Operatore:** OpenAI [1]
- **Funzione principale:** Scansione dei contenuti pubblici del web per l'addestramento di modelli di base di IA generativa [1]
- **Stringa User-Agent:** Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot) [1]
- **Elenco per la verifica degli IP:** https://openai.com/gptbot.json (18 prefissi IPv4 al 22 settembre 2026) [2]
- **Crawler per la ricerca:** OAI-SearchBot/1.4 (https://openai.com/searchbot.json, 39 prefissi IPv4) [1]
- **Protocollo di esclusione:** Protocollo di esclusione dei robot (Robots Exclusion Protocol, IETF RFC 9309 / robots.txt) [5]
- **Standard emergenti:** IETF AI Preferences (aipref) e IETF Web Bot Auth (webbotauth) [6]

## Panoramica e classificazione dei crawler di OpenAI

Introdotto da OpenAI nell'agosto 2023 e giunto alla versione 1.4 nel 2026, **GPTBot** è il crawler web dedicato alla raccolta di testi e contenuti multimediali pubblici su Internet, usati per addestrare e migliorare i modelli di base di IA generativa di OpenAI [1]. Poiché i gestori dei siti spesso desiderano distinguere fra raccolta di dati di addestramento, indicizzazione per la ricerca, verifiche di conformità degli annunci e recupero di pagine in tempo reale su richiesta degli utenti, OpenAI suddivide il proprio traffico HTTP automatizzato fra quattro user agent distinti, ciascuno con regole `robots.txt` indipendenti e un proprio elenco di indirizzi IP [1]:

| Token User-Agent | Versione attuale | Finalità e uso per l'addestramento dei modelli | URL dell'elenco IP |
| --- | --- | --- | --- |
| `GPTBot` | `GPTBot/1.4` | Esplora contenuti che possono essere usati per addestrare i modelli di base di IA generativa di OpenAI. Evita i contenuti dietro paywall, le fonti ricche di informazioni di identificazione personale e i contenuti che violano le norme di OpenAI [1]. | `https://openai.com/gptbot.json` (18 prefissi IPv4 al 22 settembre 2026) [2] |
| `OAI-SearchBot` | `OAI-SearchBot/1.4` | Indicizza i siti per mostrare link e riepiloghi nelle funzionalità di ricerca di ChatGPT. **Non** è usato per addestrare i modelli di base di OpenAI [1]. | `https://openai.com/searchbot.json` (39 prefissi IPv4 al 2 gennaio 2026) [3] |
| `OAI-AdsBot` | `OAI-AdsBot/1.0` | Verifica la qualità, la sicurezza e la conformità alle norme delle pagine di destinazione degli inserzionisti. **Non** è usato per addestrare i modelli di base [1]. | Pubblicato nella documentazione di OpenAI sui crawler [1] |
| `ChatGPT-User` | `ChatGPT-User/1.0` | Si attiva quando un utente chiede a ChatGPT o a un GPT personalizzato di recuperare una specifica pagina web. **Non** è usato per la raccolta passiva di dati destinati all'addestramento dei modelli di base [1]. | `https://openai.com/chatgpt-user.json` (aggiornato il 6 novembre 2026) [4] |

A fine 2026, il valore completo dell'intestazione HTTP `User-Agent` inviata da GPTBot è `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot)` [1].

## Esclusione tramite robots.txt e controllo selettivo degli accessi

GPTBot rispetta il protocollo di esclusione dei robot, standardizzato nella **RFC 9309 dell'IETF** [1][5]. Gli amministratori possono impedire a GPTBot di raccogliere contenuti da un intero dominio o limitarne l'accesso a determinati percorsi aggiungendo al file `/robots.txt` del sito regole per `User-agent: GPTBot` [1][5].

Poiché OpenAI distingue la scansione per l'addestramento dall'indicizzazione per la ricerca, un gestore che desidera escludere il proprio sito dall'addestramento dei modelli di IA e continuare a comparire come fonte nella ricerca di ChatGPT può bloccare `GPTBot` e consentire esplicitamente l'accesso a `OAI-SearchBot` [1]:

```text User-agent: GPTBot Disallow: /

User-agent: OAI-SearchBot Allow: / ```

OpenAI indica che, dopo una modifica alle regole `robots.txt` di un sito, possono occorrere circa 24 ore perché la rete distribuita dei suoi crawler aggiorni le regole memorizzate nella cache e interrompa le richieste [1].

## Verifica degli indirizzi IP e autenticazione crittografica dei bot web

I programmi di raccolta dati di terze parti si spacciano spesso per `GPTBot` inserendone la stringa User-Agent nelle intestazioni HTTP. La sola intestazione `User-Agent` è quindi insufficiente per applicare le regole del firewall o per analizzare il traffico [1][8]. OpenAI pubblica elenchi di prefissi IP in formato JSON, leggibili automaticamente, che consentono agli operatori di rete e alle reti di distribuzione dei contenuti (CDN) di verificare l'autenticità del traffico a livello IP [1][2][3][4]: - **`gptbot.json`**: contiene 18 blocchi IPv4 in notazione CIDR (fra cui `20.171.206.0/24`, `52.230.152.0/24`, `20.168.17.192/28`, `172.182.202.0/25`, `172.182.204.0/24` e `172.182.214.0/24`), secondo la data e l'ora di creazione `2026-09-22T00:00:00Z` [2]. - **`searchbot.json`**: contiene 39 blocchi IPv4 in notazione CIDR al `2026-01-02T07:01:00.000000Z` [3]. - **`chatgpt-user.json`**: contiene decine di blocchi regionali di indirizzi IPv4 di uscita in notazione CIDR, aggiornati al `2026-11-06T00:00:00Z` [4].

Come alternativa agli elenchi di IP consentiti, fornitori di servizi di sicurezza al perimetro della rete come Cloudflare e il **gruppo di lavoro IETF Web Bot Auth (`webbotauth`)** hanno introdotto le firme crittografiche dei messaggi HTTP (HTTP Message Signatures), basate sulla RFC 9421, per gli agenti automatizzati [7][8]. Con l'autenticazione crittografica, i crawler e gli agenti di IA verificati aggiungono le intestazioni `Signature` e `Signature-Input`, usando una chiave Ed25519 o RSA associata a un elenco pubblico di chiavi. I server di origine e i firewall per applicazioni web (WAF) possono così verificare crittograficamente l'identità del bot senza dipendere da controlli sugli intervalli IP, che possono risultare inaffidabili [7][8].

## IETF AI Preferences (aipref) e impatto sull'ecosistema del web

La rapida diffusione dei crawler per l'addestramento dell'IA ha suscitato un ampio dibattito sull'adeguatezza di `robots.txt` per esprimere regole sul diritto d'autore e sull'uso dei contenuti per l'apprendimento automatico. Il file era stato concepito nel 1994 per evitare che i crawler dei motori di ricerca sovraccaricassero i server, garantendo in cambio ai siti traffico proveniente dai risultati di ricerca [5][6].

Per colmare questa lacuna, al **gruppo di lavoro IETF AI Preferences (`aipref`)** è stato affidato il compito di standardizzare un vocabolario leggibile automaticamente e i meccanismi per associarlo ai contenuti digitali, così da indicare quali usi sono consentiti ai sistemi di IA e quali sono esclusi [6]. Le specifiche in corso di elaborazione comprendono `draft-ietf-aipref-vocab` (A Vocabulary For Expressing AI Usage Preferences, un vocabolario per esprimere le preferenze sull'uso da parte dell'IA) e `draft-ietf-aipref-attach` (meccanismi per dichiarare le preferenze tramite estensioni di `robots.txt` e intestazioni HTTP `Content-Usage`). Queste specifiche distinguono fra elaborazione automatizzata generica, addestramento dei modelli di base (`train-ai` / `ai`) e uso dei contenuti come fonte di riferimento per la ricerca o l'inferenza [6]. Nel frattempo, la telemetria di rete riportata da Cloudflare nei suoi rapporti sul traffico dell'IA indica che `GPTBot` figura stabilmente fra i crawler di IA con il maggior volume di traffico al mondo, insieme a Bytespider, ClaudeBot e Google-Extended. Questi volumi favoriscono la diffusione di sistemi gestiti per il controllo delle scansioni dei crawler di IA e di architetture con pagamento per scansione [8].

## Domande frequenti

### Qual è la differenza tra GPTBot e OAI-SearchBot?

GPTBot (GPTBot/1.4) esplora le pagine web pubbliche per raccogliere dati di addestramento per i modelli di base di IA generativa di OpenAI. OAI-SearchBot (OAI-SearchBot/1.4) esplora i siti esclusivamente per indicizzarli e mostrarne i link nelle funzionalità di ricerca di ChatGPT. Non è usato per addestrare i modelli di base di OpenAI. [1]

### Come si può bloccare GPTBot mantenendo la visibilità di un sito nella ricerca di ChatGPT?

L'amministratore può inserire nel file /robots.txt alla radice del sito 'User-agent: GPTBot' seguito da 'Disallow: /' e 'User-agent: OAI-SearchBot' seguito da 'Allow: /'. In questo modo OpenAI non raccoglie dati dal sito per addestrare i modelli, mentre le pagine possono essere indicizzate e citate nelle risposte della ricerca di ChatGPT. [1][5]

### Come possono gli amministratori verificare che una richiesta di GPTBot provenga effettivamente da OpenAI?

Gli amministratori possono verificare se l'indirizzo IP di origine della richiesta rientra nei blocchi CIDR ufficiali pubblicati da OpenAI su https://openai.com/gptbot.json (18 prefissi IPv4 a settembre 2026). In alternativa, possono usare i controlli Verified Bot delle CDN e le firme dei messaggi HTTP standardizzate nell'ambito di IETF Web Bot Auth. [1][2][7][8]

### Che cos'è ChatGPT-User e perché si comporta diversamente da GPTBot?

ChatGPT-User (ChatGPT-User/1.0) si attiva quando un utente chiede esplicitamente a ChatGPT o a un'azione di un GPT personalizzato di visitare uno specifico URL in tempo reale. I suoi indirizzi IP di uscita sono pubblicati separatamente su https://openai.com/chatgpt-user.json e le sue richieste non sono usate per la raccolta passiva di dati destinati all'addestramento dei modelli di base. [1][4]

### Quali standard IETF si applicano ai crawler web di IA come GPTBot?

Il rispetto delle regole di robots.txt da parte di GPTBot è disciplinato dalla RFC 9309 dell'IETF (Robots Exclusion Protocol). Il gruppo di lavoro IETF AI Preferences (aipref) sviluppa inoltre vocabolari standardizzati (draft-ietf-aipref-vocab) e regole per dichiarare, tramite HTTP o robots.txt, l'esclusione dei contenuti dall'addestramento dell'IA. Il gruppo di lavoro IETF Web Bot Auth (webbotauth) si occupa di standardizzare l'autenticazione crittografica dei bot. [5][6][7]

## Frasi citabili

- OpenAI suddivide il proprio traffico web fra quattro user agent distinti: GPTBot/1.4 (addestramento dei modelli), OAI-SearchBot/1.4 (indicizzazione per la ricerca), OAI-AdsBot/1.0 (verifica delle pagine di destinazione degli annunci) e ChatGPT-User/1.0 (richieste avviate dagli utenti). [1]
- L'elenco ufficiale degli indirizzi IP di GPTBot pubblicato da OpenAI (https://openai.com/gptbot.json) riporta 18 prefissi IPv4 in notazione CIDR nell'aggiornamento del 22 settembre 2026. [2]
- L'elenco ufficiale degli indirizzi IP di OAI-SearchBot pubblicato da OpenAI (https://openai.com/searchbot.json) riporta 39 prefissi IPv4 in notazione CIDR nell'aggiornamento del 2 gennaio 2026. [3]
- Bloccare GPTBot in robots.txt impedisce a OpenAI di scansionare un sito per l'addestramento dei modelli di base. Consentire l'accesso a OAI-SearchBot mantiene il sito indicizzabile per i risultati di ricerca di ChatGPT. [1][5]
- Il gruppo di lavoro IETF AI Preferences (aipref) sviluppa draft-ietf-aipref-vocab e draft-ietf-aipref-attach per standardizzare la dichiarazione, in un formato leggibile automaticamente, delle preferenze relative all'addestramento e all'uso dei contenuti da parte dell'IA. [6]

## Cronologia

- 2022-09: L'IETF pubblica la RFC 9309, che standardizza formalmente il protocollo di esclusione dei robot (robots.txt). [5]
- 2023-08: OpenAI lancia GPTBot con la possibilità di escluderlo tramite robots.txt e pubblica i suoi intervalli di indirizzi IP di uscita. [1]
- 2024-07: OpenAI introduce OAI-SearchBot per separare l'indicizzazione per la ricerca dalle scansioni di GPTBot destinate all'addestramento dei modelli di base. [1]
- 2026-01-02: OpenAI aggiorna searchbot.json, portando a 39 il numero di blocchi IPv4 in notazione CIDR di OAI-SearchBot. [3]
- 2026-09-22: OpenAI aggiorna gptbot.json, portando a 18 il numero di prefissi IPv4 in notazione CIDR, mentre GPTBot passa alla versione GPTBot/1.4 del proprio user agent. [1][2]
- 2026-11-06: OpenAI aggiorna in chatgpt-user.json gli intervalli di indirizzi IPv4 di uscita per le azioni di navigazione di ChatGPT avviate dagli utenti in tempo reale. [4]

## Fonti

1. Overview of OpenAI Crawlers (GPTBot/1.4, OAI-SearchBot/1.4, OAI-AdsBot/1.0, ChatGPT-User/1.0). OpenAI Platform Documentation. https://platform.openai.com/docs/bots (verificato 2026-11-23; tier 3: official site)
2. OpenAI GPTBot Official IPv4 CIDR Prefix Manifest (gptbot.json). OpenAI. pubblicato 2026-09-22. https://openai.com/gptbot.json (verificato 2026-11-23; tier 3: official site)
3. OpenAI OAI-SearchBot Official IPv4 CIDR Prefix Manifest (searchbot.json). OpenAI. pubblicato 2026-01-02. https://openai.com/searchbot.json (verificato 2026-11-23; tier 3: official site)
4. OpenAI ChatGPT-User Official IPv4 CIDR Prefix Manifest (chatgpt-user.json). OpenAI. pubblicato 2026-11-06. https://openai.com/chatgpt-user.json (verificato 2026-11-23; tier 3: official site)
5. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). pubblicato 2022-09. https://www.rfc-editor.org/rfc/rfc9309 (verificato 2026-11-23; tier 1: government or public registry)
6. IETF AI Preferences (aipref) Working Group Charter and Active Drafts (draft-ietf-aipref-vocab, draft-ietf-aipref-attach). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/aipref/about/ (verificato 2026-11-23; tier 1: government or public registry)
7. IETF Web Bot Auth (webbotauth) Working Group Charter. Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (verificato 2026-11-23; tier 1: government or public registry)
8. From Googlebot to GPTBot: Who's Crawling Your Site and Cryptographic Bot Verification. Cloudflare. pubblicato 2025-05. https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/ (verificato 2026-11-23; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "GPTBot." Versione 207ec1ef, 2026-11-24. https://mimirwiki.com/it/wiki/gptbot
---

Canonical page: [https://mimirwiki.com/it/wiki/gptbot](https://mimirwiki.com/it/wiki/gptbot)
