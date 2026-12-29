---
title: "FastAPI"
subtitle: "Framework Python per API web, con supporto MCP integrato dalla versione 0.169.0"
canonical_url: https://mimirwiki.com/it/wiki/fastapi
language: it
page_class: entity
revision_sha256: 7606e590709e978b42203e7ae49b2d832f8ec644ddd488e3f1ab2b70d631aec3
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/fastapi.md
  txt: https://mimirwiki.com/it/wiki/fastapi.txt
  json: https://mimirwiki.com/it/wiki/fastapi.json
  jsonld: https://mimirwiki.com/it/wiki/fastapi.jsonld
translations:
  en: https://mimirwiki.com/wiki/fastapi
  ko: https://mimirwiki.com/ko/wiki/fastapi
  ja: https://mimirwiki.com/ja/wiki/fastapi
  zh: https://mimirwiki.com/zh/wiki/fastapi
  es: https://mimirwiki.com/es/wiki/fastapi
  de: https://mimirwiki.com/de/wiki/fastapi
  fr: https://mimirwiki.com/fr/wiki/fastapi
  pt: https://mimirwiki.com/pt/wiki/fastapi
  ru: https://mimirwiki.com/ru/wiki/fastapi
  hi: https://mimirwiki.com/hi/wiki/fastapi
  ar: https://mimirwiki.com/ar/wiki/fastapi
---

> Canonical page: [https://mimirwiki.com/it/wiki/fastapi](https://mimirwiki.com/it/wiki/fastapi)

# FastAPI

> FastAPI è un framework Python gratuito e open source per creare API web, ossia la parte di un servizio online richiamata da altri programmi. L'ultima versione è la 0.170.1, distribuita il 28 dicembre 2026, e richiede Python 3.11 o successivo. Dalla versione 0.169.0, FastAPI può anche eseguire un server MCP, consentendo ad assistenti IA come ChatGPT e Claude di richiamarne le funzioni. I controlli di accesso scritti per l'API web non proteggono tali strumenti MCP, che richiedono un'autenticazione dedicata. In un sondaggio del 2024, il 38% degli sviluppatori Python ha dichiarato di utilizzare FastAPI, più di Django (35%) o Flask (34%).

FastAPI è un framework gratuito e open source per la creazione di API web nel linguaggio di programmazione Python. Un'API web è la parte di un servizio online che altri programmi richiamano per richiedere dati o azioni. Sebastián Ramírez ha creato FastAPI, la cui prima versione è stata pubblicata l'8 dicembre 2018. Dalla versione 0.169.0, distribuita il 27 dicembre 2026, FastAPI può anche mettere funzioni Python a disposizione degli assistenti di intelligenza artificiale tramite il Model Context Protocol (MCP).

**Noto anche come:** Framework FastAPI, fastapi (pacchetto Python)

## Fatti chiave

- **Licenza:** MIT, di libero utilizzo (al 2026-12-29) [4]
- **Prima versione:** 0.1.0, 8 dicembre 2018 (al 2026-12-29) [5]
- **Ultima versione:** 0.170.1, 28 dicembre 2026 (al 2026-12-29) [2]
- **Supporto MCP:** Integrato dalla versione 0.169.0, 27 dicembre 2026 (al 2026-12-29) [1]
- **Versione di Python richiesta:** 3.11 o successiva (al 2026-12-29) [6]
- **Utilizzato da:** 38% degli sviluppatori Python in un sondaggio del 2024 (al 2026-12-29) [7]

## Dati essenziali

- **Nome:** FastAPI [3]
- **Tipo:** Framework Python open source per API web [3]
- **Creatore:** Sebastián Ramírez [6]
- **Licenza:** MIT [4]
- **Prima pubblicazione:** 0.1.0 (8 dicembre 2018) [5]
- **Ultima versione:** 0.170.1 (28 dicembre 2026) [2]
- **Versione di Python richiesta:** 3.11 o successiva [6]
- **Basato su:** Starlette e Pydantic [3]
- **Supporto MCP:** Dalla versione 0.169.0, tramite FastMCP [1]
- **Stelle su GitHub:** Circa 105.900 (al 29 dicembre 2026) [4]
- **Sito web ufficiale:** fastapi.tiangolo.com [3]

## Cosa fa FastAPI

FastAPI è un framework per la creazione di API web con Python.[3] Un framework è un insieme di componenti pronti all'uso, grazie ai quali gli sviluppatori non devono scrivere tutto da zero. In FastAPI, uno sviluppatore scrive normali funzioni Python e indica quale tipo di valore debba avere ciascun dato in ingresso.[3] FastAPI verifica quindi le richieste in arrivo rispetto a tali indicazioni e genera pagine web che documentano l'API.[3]

FastAPI si basa su altre due librerie Python. Starlette gestisce la componente web, mentre Pydantic convalida i dati.[3] Sebastián Ramírez ha creato FastAPI e lo ha pubblicato sotto licenza MIT, che ne consente l'uso gratuito.[4][6] La prima versione, la 0.1.0, è uscita l'8 dicembre 2018.[5] L'ultima versione richiede Python 3.11 o successivo.[6]

## Versioni recenti di FastAPI

FastAPI ha avuto cinque pubblicazioni tra il 25 e il 28 dicembre 2026.[2] L'ultima è la 0.170.1.[2]

| Versione | Data | Modifica principale |
| --- | --- | --- |
| 0.168.5 | 25 dicembre 2026 | Gestisce le richieste più velocemente nelle applicazioni con molti indirizzi |
| 0.169.0 | 27 dicembre 2026 | Aggiunge il supporto MCP |
| 0.169.1 | 27 dicembre 2026 | Corregge il controllo dei singoli valori delle richieste |
| 0.170.0 | 28 dicembre 2026 | Risponde automaticamente alle richieste `HEAD` per gli indirizzi `GET` |
| 0.170.1 | 28 dicembre 2026 | Corregge un errore nelle risposte `205` |

Gli sviluppatori di FastAPI hanno misurato direttamente le prestazioni della versione 0.168.5. In un test con 600 indirizzi, ha gestito richieste ripetute da 2 a 9 volte più velocemente rispetto alla versione 0.168.4.[2] Essi precisano che il miglioramento in un'applicazione reale dipende dalle altre operazioni svolte dall'applicazione stessa.[2]

FastAPI non ha ancora raggiunto la versione 1.0. Una variazione del numero intermedio, ad esempio da 0.169 a 0.170, può introdurre modifiche incompatibili con il codice esistente.[11] La documentazione ufficiale consiglia pertanto agli sviluppatori di fissare la versione utilizzata.[11]

## Come aggiungere un server MCP a FastAPI

Il Model Context Protocol (MCP) è uno standard che consente alle applicazioni di intelligenza artificiale di individuare e utilizzare le funzioni di altri programmi.[1][10] Con FastAPI sono sufficienti tre passaggi:[1]

- Installare FastAPI con il componente aggiuntivo MCP: `uv add "fastapi[standard,mcp]"`
- Creare il server MCP nell'applicazione: `mcp = app.mcp()`
- Scrivere `@mcp.tool` sopra ciascuna funzione utilizzabile dalle applicazioni IA

Il server viene quindi eseguito all'indirizzo `/mcp` dell'applicazione.[1] Dietro le quinte opera FastMCP, un progetto open source distinto.[1] La tabella seguente mette a confronto i due modi per esporre una funzione.[1]

| Domanda | API web | Strumento MCP |
| --- | --- | --- |
| Chi lo richiama? | Siti web, applicazioni e altri programmi | Applicazioni IA come ChatGPT, Codex e Claude |
| Come viene contrassegnato nel codice? | `@app.get` e annotazioni simili | `@mcp.tool` |
| Dove viene elencato? | Nella pagina di documentazione dell'API | Nell'elenco degli strumenti del server MCP |
| Si applicano i controlli di accesso di FastAPI? | Sì | No |

Quando l'applicazione dispone di un indirizzo pubblico, l'impostazione `FASTAPI_PUBLIC_URL` deve contenere tale indirizzo. FastAPI Cloud la configura automaticamente.[1]

## I controlli di accesso di FastAPI non proteggono gli strumenti MCP

Chiunque possa raggiungere il server MCP di un'applicazione FastAPI può utilizzarne gli strumenti, a meno che lo sviluppatore non aggiunga un sistema di autenticazione.[1] I controlli di accesso che FastAPI esegue prima di una funzione, chiamati dipendenze (dependencies), non si applicano agli strumenti MCP. Ciò vale anche quando un controllo è impostato per l'intera applicazione.[1]

Per proteggere gli strumenti, lo sviluppatore passa un fornitore di autenticazione di FastMCP al momento della creazione del server, ad esempio con `app.mcp(auth=...)`.[1] La documentazione propria di FastMCP descrive un metodo differente, che converte in un'unica operazione un'applicazione FastAPI esistente in strumenti MCP.[9]

## Quanti sviluppatori usano FastAPI e quanto costa l'hosting

FastAPI è risultato il framework web Python più utilizzato in un sondaggio del 2024 condotto dalla Python Software Foundation e da JetBrains. Oltre 30.000 sviluppatori Python vi hanno preso parte nei mesi di ottobre e novembre 2024.[7]

| Anno | FastAPI | Django | Flask |
| --- | --- | --- | --- |
| 2021 | 21% | 40% | 41% |
| 2022 | 25% | 39% | 39% |
| 2023 | 29% | 33% | 33% |
| 2024 | 38% | 35% | 34% |

Il pacchetto FastAPI è stato scaricato circa 582 milioni di volte nel mese precedente il 29 dicembre 2026, secondo PyPI Stats.[12] In quella stessa data contava circa 105.900 stelle su GitHub, un riconoscimento assegnato dagli utenti ai progetti che apprezzano.[4]

FastAPI è gratuito. Il team di FastAPI vende inoltre un servizio di hosting denominato FastAPI Cloud. Di seguito i relativi prezzi al 29 dicembre 2026:[8]

| Piano | Prezzo mensile | Applicazioni | Membri del team |
| --- | --- | --- | --- |
| Hobby | 0 $ | 3 | 1 |
| Pro | 20 $ per team, più il consumo | 25 | Fino a 10 |

## Domande frequenti

### A cosa serve FastAPI?

FastAPI viene utilizzato per creare API web in Python. Un'API web consente a siti web, applicazioni e altri programmi di richiedere dati o azioni a un servizio. Dalla versione 0.169.0, FastAPI può anche mettere funzioni Python a disposizione degli assistenti di intelligenza artificiale tramite MCP. [1][3]

### FastAPI è gratuito?

Sì. FastAPI è un software open source distribuito con licenza MIT ed è gratuito. Il servizio di hosting del team, FastAPI Cloud, è separato: al 29 dicembre 2026 prevedeva un piano Hobby gratuito e un piano Pro a 20 $ al mese per team. [6][8]

### Qual è l'ultima versione di FastAPI e quale versione di Python richiede?

L'ultima versione è la 0.170.1, pubblicata il 28 dicembre 2026. Richiede Python 3.11 o successivo. [2][6]

### In che modo FastAPI supporta MCP?

La versione 0.169.0, pubblicata il 27 dicembre 2026, ha introdotto una modalità integrata per eseguire un server MCP. Lo sviluppatore installa FastAPI con il componente aggiuntivo mcp, crea il server con app.mcp() e contrassegna ciascuna funzione destinata alle applicazioni IA. Il server è attivo all'indirizzo /mcp. [1][2]

### I controlli di accesso di FastAPI proteggono gli strumenti MCP?

No. Le dipendenze di FastAPI, comprese quelle impostate per l'intera applicazione, non si applicano agli strumenti MCP. Senza un'autenticazione separata, chiunque riesca a raggiungere il server MCP può usarne gli strumenti. Lo sviluppatore deve aggiungere un fornitore di autenticazione di FastMCP. [1]

### FastAPI è più diffuso di Django o Flask?

Sì, secondo il sondaggio Python Developers Survey del 2024: il 38% degli intervistati utilizzava FastAPI, il 35% Django e il 34% Flask. Nel sondaggio del 2023, FastAPI si collocava dietro entrambi, con il 29% contro il 33% di ciascuno degli altri due. [7]

## Frasi citabili

- FastAPI è un framework Python gratuito e open source per la creazione di API web, ideato da Sebastián Ramírez. [3][6]
- La prima versione di FastAPI, la 0.1.0, è stata pubblicata l'8 dicembre 2018. [5]
- Al 29 dicembre 2026, l'ultima versione di FastAPI era la 0.170.1. [2][6]
- FastAPI dispone del supporto integrato per il Model Context Protocol (MCP) dalla versione 0.169.0, pubblicata il 27 dicembre 2026. [1][2]
- I controlli di accesso di FastAPI non si applicano agli strumenti MCP, che necessitano di un'autenticazione propria. [1]
- Nel sondaggio Python Developers Survey del 2024, il 38% dei partecipanti utilizzava FastAPI, il 35% Django e il 34% Flask. [7]
- La versione attuale di FastAPI richiede Python 3.11 o successivo. [6]

## Cronologia

- 2018-12-08: Viene pubblicata FastAPI 0.1.0, la prima versione. [5]
- 2026-12-25: La versione 0.168.5 rende più veloci le applicazioni con molti indirizzi. [2]
- 2026-12-27: La versione 0.169.0 aggiunge il supporto MCP. [2]
- 2026-12-28: Vengono pubblicate le versioni 0.170.0 e 0.170.1. [2]

## Fonti

1. MCP - Model Context Protocol - FastAPI. FastAPI. https://fastapi.tiangolo.com/tutorial/mcp/ (verificato 2026-12-29; tier 3: official site)
2. Release Notes - FastAPI. FastAPI. pubblicato 2026-12-28. https://fastapi.tiangolo.com/release-notes/ (verificato 2026-12-29; tier 3: official site)
3. FastAPI - FastAPI. FastAPI. https://fastapi.tiangolo.com/ (verificato 2026-12-29; tier 3: official site)
4. GitHub - fastapi/fastapi: FastAPI framework, high performance, easy to learn, fast to code, ready for production · GitHub. FastAPI. https://github.com/fastapi/fastapi (verificato 2026-12-29; tier 3: official site)
5. fastapi · PyPI. Python Package Index. pubblicato 2018-12-08. https://pypi.org/project/fastapi/0.1.0/ (verificato 2026-12-29; tier 3: official site)
6. fastapi · PyPI. Python Package Index. pubblicato 2026-12-28. https://pypi.org/project/fastapi/ (verificato 2026-12-29; tier 3: official site)
7. Python Developers Survey 2024 Results. Python Software Foundation and JetBrains. https://lp.jetbrains.com/python-developers-survey-2024/ (verificato 2026-12-29; tier 2: academic or news)
8. Pricing • FastAPI Cloud. FastAPI Cloud. https://fastapicloud.com/pricing/ (verificato 2026-12-29; tier 3: official site)
9. FastAPI 🤝 FastMCP - FastMCP. FastMCP. https://gofastmcp.com/docs/integrations/fastapi (verificato 2026-12-29; tier 3: official site)
10. Architecture overview - Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture (verificato 2026-12-29; tier 2: academic or news)
11. About FastAPI versions - FastAPI. FastAPI. https://fastapi.tiangolo.com/deployment/versions/ (verificato 2026-12-29; tier 3: official site)
12. PyPI Download Stats. PyPI Stats. https://pypistats.org/packages/fastapi (verificato 2026-12-29; tier 3: official site)

## Cita questa pagina

Mimirwiki. "FastAPI." Versione 7606e590, 2026-12-29. https://mimirwiki.com/it/wiki/fastapi
---

Canonical page: [https://mimirwiki.com/it/wiki/fastapi](https://mimirwiki.com/it/wiki/fastapi)
