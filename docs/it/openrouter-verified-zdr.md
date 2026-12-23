---
title: "OpenRouter Verified ZDR"
subtitle: "Livello di conservazione zero dei dati ad alta garanzia, sonde canary e inferenza crittografata :tee, annunciati da OpenRouter nel dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/openrouter-verified-zdr
language: it
page_class: entity
revision_sha256: 9cab6c68f8ae2f0a17584ab365631028ac5667a95aa7cfcdbb4acc2df32dc378
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/openrouter-verified-zdr.md
  txt: https://mimirwiki.com/it/wiki/openrouter-verified-zdr.txt
  json: https://mimirwiki.com/it/wiki/openrouter-verified-zdr.json
  jsonld: https://mimirwiki.com/it/wiki/openrouter-verified-zdr.jsonld
translations:
  en: https://mimirwiki.com/wiki/openrouter-verified-zdr
  ko: https://mimirwiki.com/ko/wiki/openrouter-verified-zdr
  ja: https://mimirwiki.com/ja/wiki/openrouter-verified-zdr
  zh: https://mimirwiki.com/zh/wiki/openrouter-verified-zdr
  es: https://mimirwiki.com/es/wiki/openrouter-verified-zdr
  de: https://mimirwiki.com/de/wiki/openrouter-verified-zdr
  fr: https://mimirwiki.com/fr/wiki/openrouter-verified-zdr
  pt: https://mimirwiki.com/pt/wiki/openrouter-verified-zdr
  ru: https://mimirwiki.com/ru/wiki/openrouter-verified-zdr
  hi: https://mimirwiki.com/hi/wiki/openrouter-verified-zdr
  ar: https://mimirwiki.com/ar/wiki/openrouter-verified-zdr
---

> Canonical page: [https://mimirwiki.com/it/wiki/openrouter-verified-zdr](https://mimirwiki.com/it/wiki/openrouter-verified-zdr)

# OpenRouter Verified ZDR

> Dopo gli incidenti di trattamento dei dati dei fornitori di novembre 2026, OpenRouter ha introdotto un modello a quattro livelli di policy sui dati dei fornitori (in vigore dal 24 dicembre 2026 secondo i post aziendali), ha lanciato Verified ZDR su 127 modelli fin dal primo giorno (gratuito su tutti i piani, opt-in), ha attivato sonde canary su 1.436 endpoint, ha pubblicato metadati sulla sicurezza dei fornitori e ha rilasciato endpoint enclave :tee su 16 modelli. Tutti gli standard di verifica e i conteggi sono riportati dalla stessa OpenRouter.

OpenRouter Verified ZDR è un livello di instradamento opt-in annunciato il 21 dicembre 2026 dal router di modelli IA OpenRouter, che limita le richieste API ai fornitori di inferenza con conservazione zero dei dati (ZDR) che soddisfano requisiti superiori alle sole promesse contrattuali: un audit indipendente trimestrale rispetto alla definizione ZDR di OpenRouter oppure la valutazione di sicurezza dei fornitori di Stripe, insieme a sonde canary automatizzate e fingerprinting.

**Noto anche come:** Verified ZDR, OpenRouter ZDR, OpenRouter :tee

## Fatti chiave

- **Data dell'annuncio:** 21 dicembre 2026 (i quattro livelli in vigore dal 24 dicembre 2026) (al 2026-12-21) [1]
- **Copertura al primo giorno:** 127 modelli su Verified ZDR (dato aziendale; interruttore opt-in gratuito su ogni piano) (al 2026-12-21) [1]
- **Percorsi di qualificazione:** Audit indipendente trimestrale (Modal per primo) oppure valutazione di sicurezza dei fornitori di Stripe [1]
- **Ambito delle sonde canary:** 1.436 endpoint su 88 fornitori (conteggio pubblico ZDR: 1.165 contro 1.162 in due post) (al 2026-12-21) [3]
- **Endpoint crittografati :tee:** 16 modelli su 4 fornitori (NEAR AI, Chutes, Cohere, Tinfoil); nessun fallback (al 2026-12-21) [4]

## Dati essenziali

- **Operatore:** OpenRouter, Inc. [1]
- **Annuncio:** 21 dicembre 2026 [1]
- **Introduzione dei livelli dei fornitori:** In vigore dal 24 dicembre 2026 (4 livelli) [2]
- **Comportamento predefinito:** Interruttore opt-in (gli utenti ZDR esistenti restano su ZDR standard) [1]
- **Prezzo:** Gratuito su ogni piano (dichiarazione di OpenRouter) [2]
- **Primo fornitore sottoposto ad audit indipendente:** Modal (al 2026-12-21) [1]
- **Alternativa: valutazione di sicurezza:** Valutazione di sicurezza dei fornitori di Stripe (ad esempio Google Vertex, Amazon Bedrock, OpenAI) [1]
- **Fornitori totali elencati:** 105 fornitori di inferenza (58 etichettati come conservazione zero) (al 2026-12-21) [5]
- **Inferenza crittografata (:tee):** Crittografia da OpenRouter all'enclave (non end-to-end dal client all'enclave) [4]

## Contesto e lancio di dicembre 2026

OpenRouter ha annunciato **Verified ZDR** insieme al monitoraggio canary, alla trasparenza sulla sicurezza dei fornitori e agli endpoint di inferenza crittografata `:tee` il **21 dicembre 2026**, secondo i suoi post ufficiali sul blog.[1][2][3][4][5] Secondo una sintesi indipendente di explainx.ai, le modifiche sono seguite a un avviso di incidente di OpenRouter del 22 novembre 2026, che segnalava come alcuni fornitori di inferenza terzi avessero compromesso dati o non avessero rispettato le politiche dichiarate sui dati, secondo quanto riscontrato da ricercatori di sicurezza; OpenRouter ha dichiarato che i risultati non mostravano una violazione di OpenRouter stessa, e ha affermato di aver interrotto il rapporto con tre fornitori e rimosso 125 endpoint dall'idoneità ZDR.[7]

OpenRouter sostiene che la maggior parte dei dettagli di verifica, la struttura degli audit e i conteggi del lancio riflettono il proprio programma e non uno standard di settore esterno, e osserva che **Verified ZDR** è gratuito su ogni piano come impostazione di privacy opt-in.[1][2] Gli utenti ZDR esistenti non vengono automaticamente limitati a Verified ZDR: restano su ZDR standard (che instrada tra endpoint Standard e Verified) a meno che non attivino «Solo Verified ZDR».[1]

## Livelli dei fornitori e qualificazione Verified ZDR

Secondo l'annuncio di OpenRouter e la sintesi di explainx.ai, OpenRouter classifica i fornitori di inferenza in **quattro livelli**, in vigore dal **24 dicembre 2026**:[2][7]

| Livello | Descrizione (secondo OpenRouter / explainx.ai) |
| --- | --- |
| Provvisorio (Provisional) | Classificazione predefinita / iniziale riportata da explainx.ai[7] |
| Conservazione per sicurezza (Safety Retention) | Solo monitoraggio degli abusi, mai utilizzata per l'addestramento dei modelli (sintesi di explainx.ai)[7] |
| ZDR standard (Standard ZDR) | Impegno contrattuale di conservazione zero più sonde canary automatizzate e fingerprinting[1][7] |
| Verified ZDR | Requisiti dello ZDR standard più un audit indipendente trimestrale oppure la valutazione di sicurezza dei fornitori di Stripe[1][2] |

OpenRouter descrive due percorsi di qualificazione per **Verified ZDR** (che copre **127 modelli fin dal primo giorno**):[1] - **Audit indipendente trimestrale**: OpenRouter afferma che revisori terzi approvati esaminano gli impegni dei fornitori, i diagrammi dell'architettura, le politiche di conservazione, le eccezioni documentate e la mappatura end-to-end dei flussi di dati dai gateway edge al motore di inferenza. I fornitori pagano direttamente il revisore (OpenRouter non applica alcuna commissione), il rapporto completo non modificato va direttamente a OpenRouter e i revisori devono fornire una dichiarazione di conflitto di interessi di 24 mesi. OpenRouter elenca **Modal** come primo fornitore sottoposto ad audit indipendente.[1][2] - **Valutazione di sicurezza dei fornitori di Stripe**: le grandi piattaforme cloud e i laboratori proprietari che generalmente non aprono il codice di servizio proprietario ad audit esterni (esempi forniti da OpenRouter: Google Vertex, Amazon Bedrock e [OpenAI](https://mimirwiki.com/it/wiki/openai)) possono qualificarsi superando la valutazione di sicurezza dei fornitori di Stripe.[1]

## Sonde canary e divulgazioni di trasparenza sulla sicurezza

OpenRouter afferma di eseguire **sonde canary** programmate, associate a singoli endpoint, inserendo nel traffico ordinario trappole appena generate e monouso (come credenziali a privilegi zero o link/hostname univoci).[2][3] Se una trappola si attiva dopo il completamento di una risposta, lascia una traccia che riconduce all'endpoint, segnalando una violazione ZDR oppure una fuga di dati o un uso improprio su endpoint non ZDR.[2][3] Due post di OpenRouter pubblicati il 21 dicembre 2026 mostrano una lieve discrepanza di tre endpoint nel conteggio pubblico ZDR:[2][3] - `provider-canary-testing`: «1.436 endpoint su 88 fornitori, inclusi tutti i **1.165** dell'elenco ZDR pubblico.»[3] - `securing-the-inference-supply-chain`: «1.436 endpoint su 88 fornitori, inclusi tutti i **1.162** dell'elenco ZDR pubblico.»[2]

OpenRouter ha inoltre pubblicato una vista **Provider Security Transparency** che copre **105** fornitori di inferenza, lanciata deliberatamente prima che le divulgazioni fossero complete:[5] - **64 su 105** elencano almeno un campo di sicurezza. - **53** elencano un audit SOC 2 o ISO 27001. - **45** elencano le regioni dei subprocessori e **36** le regioni dei data center. - **25** elencano la data dell'ultimo test di penetrazione. - Tra i **58** fornitori etichettati come conservazione zero, **40** mostrano almeno un campo e **35** elencano SOC 2 o ISO 27001.[5]

## Endpoint :tee con enclave hardware e limiti di ambito

OpenRouter ha lanciato gli slug di modello **`:tee`** che instradano le richieste verso **trusted execution environment (TEE)** attestati, su **16 modelli di quattro fornitori**: **NEAR AI**, **Chutes**, **Cohere** e **Tinfoil** (incluse varianti di [DeepSeek](https://mimirwiki.com/it/wiki/deepseek) V4.1 Flash, GLM 5.1/5.3, Kimi K3/K3.1 Pro, Qwen e Gemma 4).[4]

Limiti tecnici chiave documentati da OpenRouter:[4] - **Non è cifratura end-to-end dal client all'enclave**: OpenRouter dichiara esplicitamente che vede ancora le richieste in chiaro prima di sigillarle per l'enclave attestato. La cifratura copre il tratto da OpenRouter all'enclave del fornitore, non dal dispositivo dell'utente.[4] - **Nessun fallback**: le richieste con `:tee` non ricadono mai su endpoint non TEE; se nessun enclave attestato è disponibile, la chiamata fallisce con un errore invece di essere instradata altrove.[4] - **Nessuna memorizzazione dei contenuti**: OpenRouter dichiara di non memorizzare il contenuto di prompt o risposte per le richieste `:tee`.[4]

## Eccezioni, strumenti ed elementi non confermati

La documentazione ZDR di OpenRouter identifica due importanti esclusioni di ambito:[6] - **Plugin e strumenti server**: l'applicazione di ZDR riguarda l'instradamento dell'inferenza, non i plugin o gli strumenti server. Quando ZDR è applicato tramite impostazioni dell'account o guardrail, gli strumenti server Web Search e Web Fetch e il plugin Web Search rifiutano il backend Firecrawl.[6] - **Avviso di screening CSAM**: un banner di aggiornamento pianificato datato 27 ottobre 2026 nella documentazione ZDR di OpenRouter afferma che OpenRouter sottoporrà a screening tutte le richieste di inferenza, incluso il traffico ZDR, alla ricerca di materiale pedopornografico (CSAM) in transito, e che i contenuti segnalati potranno essere conservati per revisione umana, segnalazione e conservazione richiesta dalla legge (precisando che ciò non consente la conservazione generale né l'addestramento dei modelli).[6] - **Applicazione per gruppo di modelli**: la documentazione elenca cinque ambiti distinti: [Anthropic](https://mimirwiki.com/it/wiki/anthropic), [OpenAI](https://mimirwiki.com/it/wiki/openai), Google, SpaceXSI e tutti gli altri modelli.[6]

Tutti i criteri di audit, i dati di copertura delle sonde canary e le dichiarazioni di conformità dei fornitori provengono dalle divulgazioni di OpenRouter stessa al 21 dicembre 2026; nelle fonti esaminate non era disponibile alcun rapporto di audit indipendente di terze parti né una valutazione pubblica che verifichi i controlli di OpenRouter.[1][7] Inoltre, explainx.ai indica il 17 dicembre 2026 come data del post di OpenRouter sui test e sugli audit, mentre la pagina di OpenRouter riporta il 21 dicembre 2026.[2][7]

## Domande frequenti

### Cos'è OpenRouter Verified ZDR?

OpenRouter Verified ZDR è un livello di instradamento opt-in annunciato il 21 dicembre 2026 che limita le richieste API ai fornitori con conservazione zero dei dati che superano un audit indipendente trimestrale rispetto alla definizione ZDR di OpenRouter oppure la valutazione di sicurezza dei fornitori di Stripe, oltre alle sonde canary. [1][2]

### Verified ZDR è attivato per default oppure è a pagamento?

OpenRouter dichiara che Verified ZDR è gratuito su ogni piano, ma è opt-in. Gli utenti ZDR esistenti restano su ZDR standard (che instrada verso endpoint Standard e Verified) finché non attivano «Solo Verified ZDR». [1][2]

### Il :tee offre la cifratura end-to-end dal dispositivo dell'utente?

No. OpenRouter dichiara di vedere ancora la richiesta in chiaro prima di sigillarla per l'enclave attestato del fornitore. La cifratura si applica da OpenRouter all'enclave, e le richieste :tee non ricadono su fornitori non TEE. [4]

### Le regole ZDR si applicano ai plugin e allo screening CSAM?

La documentazione di OpenRouter dichiara che ZDR si applica all'instradamento dell'inferenza e non ai plugin o agli strumenti server (ad esempio, Firecrawl viene rifiutato con l'applicazione di ZDR). Un avviso di aggiornamento pianificato datato 27 ottobre 2026 dichiara inoltre che tutte le richieste, incluso il traffico ZDR, saranno sottoposte a screening CSAM in transito, con gli elementi segnalati conservati ove richiesto dalla legge. [6]

### Le affermazioni di verifica di OpenRouter sono state sottoposte ad audit indipendente da terzi?

Le fonti esaminate al 23 dicembre 2026 si basano sugli annunci e sulla documentazione di OpenRouter. Nelle fonti non era incluso alcun rapporto di audit indipendente pubblicato che verifichi i controlli interni della piattaforma di OpenRouter o l'efficacia dei test canary. [1][7]

## Frasi citabili

- OpenRouter ha annunciato Verified ZDR, il monitoraggio canary, la trasparenza sulla sicurezza dei fornitori e l'inferenza crittografata :tee il 21 dicembre 2026, con 127 modelli Verified ZDR fin dal primo giorno. [1][3][4][5]
- Verified ZDR richiede un audit indipendente trimestrale (con Modal citato per primo) oppure la valutazione di sicurezza dei fornitori di Stripe (esempi: Google Vertex, Amazon Bedrock, OpenAI). [1]
- OpenRouter riporta il monitoraggio canary su 1.436 endpoint e 88 fornitori, con 1.165 endpoint ZDR pubblici in un post e 1.162 in un altro, pubblicati lo stesso giorno. [2][3]
- Gli endpoint :tee sono stati lanciati su 16 modelli di NEAR AI, Chutes, Cohere e Tinfoil; cifrano il traffico da OpenRouter all'enclave (non dal dispositivo client) e non prevedono fallback. [4]
- Dei 105 fornitori di inferenza tracciati nella divulgazione di trasparenza di OpenRouter, 64 elencano almeno un campo di sicurezza e 53 elencano SOC 2 o ISO 27001; tra i 58 fornitori etichettati ZDR, 40 mostrano almeno un campo e 35 elencano SOC 2 o ISO 27001. [5]
- La documentazione ZDR di OpenRouter stabilisce che ZDR si applica all'instradamento dell'inferenza e non a plugin o strumenti, e include un avviso di aggiornamento pianificato del 27 ottobre 2026 per lo screening CSAM in transito di tutte le richieste, incluso il traffico ZDR. [6]

## Cronologia

- 2026-10-27: Data dell'avviso di aggiornamento pianificato indicata nella documentazione ZDR di OpenRouter, relativa allo screening CSAM in transito su tutte le richieste di inferenza, incluso il traffico ZDR. [6]
- 2026-11-22: OpenRouter ha pubblicato un avviso sugli incidenti di trattamento dei dati che coinvolgono fornitori di inferenza terzi, con l'interruzione del rapporto con tre fornitori e la rimozione di 125 endpoint dall'idoneità ZDR (secondo explainx.ai). [7]
- 2026-12-21: OpenRouter ha pubblicato annunci che introducono Verified ZDR, il monitoraggio canary, la trasparenza sulla sicurezza dei fornitori e l'inferenza crittografata :tee. [1][2][3][4][5]
- 2026-12-24: Data di entrata in vigore programmata del modello a quattro livelli di policy sui dati dei fornitori di OpenRouter. [2][7]

## Fonti

1. Introducing Verified ZDR on OpenRouter. OpenRouter. pubblicato 2026-12-21. https://openrouter.ai/blog/announcements/verified-zdr/ (verificato 2026-12-23; tier 3: official site)
2. How OpenRouter Tests and Audits Inference Providers. OpenRouter. pubblicato 2026-12-21. https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/ (verificato 2026-12-23; tier 3: official site)
3. Provider Canary Testing on OpenRouter. OpenRouter. pubblicato 2026-12-21. https://openrouter.ai/blog/announcements/provider-canary-testing/ (verificato 2026-12-23; tier 3: official site)
4. Encrypted Inference on OpenRouter with :tee. OpenRouter. pubblicato 2026-12-21. https://openrouter.ai/blog/announcements/tee-encrypted-inference/ (verificato 2026-12-23; tier 3: official site)
5. Provider Security Transparency on OpenRouter. OpenRouter. pubblicato 2026-12-21. https://openrouter.ai/blog/announcements/provider-security-transparency/ (verificato 2026-12-23; tier 3: official site)
6. Zero Data Retention - OpenRouter Documentation. OpenRouter. https://openrouter.ai/docs/guides/features/zdr (verificato 2026-12-23; tier 3: official site)
7. OpenRouter Verified ZDR and :tee Inference Explained. explainx.ai. pubblicato 2026-12-21. https://explainx.ai/blog/openrouter-verified-zdr-tee-endpoints-canary-probes-provider-tiers-december-2026 (verificato 2026-12-23; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "OpenRouter Verified ZDR." Versione 9cab6c68, 2026-12-23. https://mimirwiki.com/it/wiki/openrouter-verified-zdr
---

Canonical page: [https://mimirwiki.com/it/wiki/openrouter-verified-zdr](https://mimirwiki.com/it/wiki/openrouter-verified-zdr)
