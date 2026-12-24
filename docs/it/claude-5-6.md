---
title: "Claude Opus 5.6 e Claude Sonnet 5.6"
subtitle: "Modelli linguistici di punta e di fascia media di Anthropic rilasciati a prezzi invariati per i token API"
canonical_url: https://mimirwiki.com/it/wiki/claude-5-6
language: it
page_class: entity
revision_sha256: 01e6370c9d3242a58a325d7d36ae29afd877ca970799d44ab103434d4c9aebaa
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/claude-5-6.md
  txt: https://mimirwiki.com/it/wiki/claude-5-6.txt
  json: https://mimirwiki.com/it/wiki/claude-5-6.json
  jsonld: https://mimirwiki.com/it/wiki/claude-5-6.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-5-6
  ko: https://mimirwiki.com/ko/wiki/claude-5-6
  ja: https://mimirwiki.com/ja/wiki/claude-5-6
  zh: https://mimirwiki.com/zh/wiki/claude-5-6
  es: https://mimirwiki.com/es/wiki/claude-5-6
  de: https://mimirwiki.com/de/wiki/claude-5-6
  fr: https://mimirwiki.com/fr/wiki/claude-5-6
  pt: https://mimirwiki.com/pt/wiki/claude-5-6
  ru: https://mimirwiki.com/ru/wiki/claude-5-6
  hi: https://mimirwiki.com/hi/wiki/claude-5-6
  ar: https://mimirwiki.com/ar/wiki/claude-5-6
---

> Canonical page: [https://mimirwiki.com/it/wiki/claude-5-6](https://mimirwiki.com/it/wiki/claude-5-6)

# Claude Opus 5.6 e Claude Sonnet 5.6

> Lanciati il 21 dicembre 2026 sulle piattaforme Anthropic, Claude Duet e AWS Bedrock, Opus 5.6 e Sonnet 5.6 supportano una finestra di contesto da 1 milione di token a tariffe fisse per token (4 $/20 $ e 2 $/10 $ per MTok; sconto del 50% tramite Batch API). Entrambi adottano Structured Outputs v2, che non garantisce più la corrispondenza allo schema e utilizza il motivo di arresto `schema_enforcement_failed` (HTTP 200 sulla Claude API; errore 400 su Bedrock per il momento). Opus 5.6 richiede inoltre una conservazione dei dati di 30 giorni come modello coperto (Covered Model).

Claude Opus 5.6 e Claude Sonnet 5.6 sono i modelli linguistici di grandi dimensioni (LLM) di punta e di fascia media di Anthropic, rilasciati il 21 dicembre 2026. Mantengono le tariffe API standard della precedente generazione 5.5 (4 $/20 $ e 2 $/10 $ per milione di token), introducendo al contempo capacità ampliate in ambito di programmazione, ricerca scientifica e ragionamento spaziale, insieme a Structured Outputs v2.

**Noto anche come:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6, Structured Outputs v2

## Fatti chiave

- **Data di rilascio:** 21 dicembre 2026 (al 2026-12-21) [1]
- **Prezzo API Opus 5.6:** 4 $ input / 20 $ output per MTok [3]
- **Prezzo API Sonnet 5.6:** 2 $ input / 10 $ output per MTok [3]
- **Structured Outputs v2:** schema_enforcement_failed (API 200 / Bedrock 400) (al 2026-12-21) [9]
- **AAII v5.1 (AI Times):** Opus 5.6: 65 (n. 1) / Sonnet 5.6: 59 (al 2026-12-22) [7]

## Dati essenziali

- **Modelli:** Claude Opus 5.6 e Claude Sonnet 5.6 [1]
- **Sviluppatore:** Anthropic [1]
- **Data di rilascio:** 21 dicembre 2026 [1]
- **ID AWS Bedrock:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Modalità veloce Opus 5.6:** 8 $ / 40 $ per MTok (velocità fino a 2,5x, GCP) [1]
- **Sconto Batch API:** 50% di sconto sui token di input e output [3]
- **Structured Outputs v2:** Nessuna garanzia di schema; schema_enforcement_failed [9]
- **Conservazione dati Opus 5.6:** Conservazione di sicurezza di 30 giorni (Covered Model) [6]
- **Predefinito piano gratuito:** Claude Sonnet 5.6 su claude.ai [1]

## Panoramica e rilascio di Claude Opus 5.6 e Claude Sonnet 5.6

Il 21 dicembre 2026, Anthropic ha rilasciato simultaneamente **Claude Opus 5.6** (modello di punta) e **Claude Sonnet 5.6** (fascia media) su claude.ai, tramite l'API di Claude Platform, su **Claude Duet** e su Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` e `global.anthropic.claude-sonnet-5-6`).[1][2] Anthropic ha reso **Sonnet 5.6** il nuovo modello predefinito per il **piano gratuito (Free plan)** di claude.ai e ha introdotto **Claude 3D Builds**, un nuovo tipo di artefatto che sfrutta il ragionamento spaziale migliorato per creare e perfezionare modelli 3D a partire da prompt in linguaggio naturale.[1][7]

In concomitanza con il lancio, Anthropic ha annunciato una promozione festiva che offre limiti di utilizzo fino al doppio sui piani idonei Pro, Max, Ultra, Team ed Enterprise basati su postazioni (seat-based) dal 21 dicembre 2026 fino al 3 gennaio 2027 alle ore 16:00 PT (per gli account creati prima del 21 dicembre alle ore 10:00 PT), oltre a un azzeramento gratuito una tantum dell'utilizzo riscattabile fino al 24 dicembre.[1]

## Prezzi, conservazione dei dati e modifiche API di Claude 5.6

I prezzi standard dei token API rimangono invariati rispetto alla generazione 5.5, anche sull'intera **finestra di contesto da 1 milione di token** (fatturata alla stessa tariffa per token oltre i 200.000 token).[3][7] **Claude Opus 5.6** costa **4 $ per milione di token di input** e **20 $ per milione di token di output**, mentre **Claude Sonnet 5.6** costa **2 $ in input** e **10 $ in output**.[3] La **Batch API** asincrona applica uno **sconto del 50%** sia sui token di input sia su quelli di output.[3] Una **modalità veloce (fast mode)** opzionale per Opus 5.6 funziona fino a 2,5 volte più velocemente al costo di **8 $ in input / 40 $ in output per milione di token** (disponibile su Google Cloud al lancio e in arrivo sulla Claude Platform nativa; incompatibile con la Batch API).[1][3]

Diversi dettagli di migrazione riguardano gli sviluppatori che passano a Claude 5.6. La **guida alla migrazione** di Anthropic per `claude-sonnet-5-6` segnala che il ragionamento (thinking) non può essere disattivato, l'impegno (effort) predefinito passa da `high` a `medium`, le modifiche ai turni precedenti della conversazione restituiscono errori per impostazione predefinita e ai blocchi di ragionamento precedenti si applicano i controlli di **ragionamento preservato (preserved thinking)**.[4][5] Separatamente, una voce del registro delle modifiche (changelog) del 21 dicembre 2026 indica che **i riepiloghi del ragionamento non vengono più trasmessi in streaming** su Opus 5.6 e Sonnet 5.6; ogni riepilogo arriva in un'unica soluzione al termine del ragionamento.[4][9] Inoltre, Anthropic designa **Claude Opus 5.6** come modello coperto (**Covered Model**) ai sensi della propria politica di sicurezza del 9 giugno 2026, imponendo una **conservazione di 30 giorni** di prompt e output su tutte le piattaforme (i piani consumer web, desktop e mobile prevedevano già la conservazione e non subiscono variazioni).[6]

## Modifica incompatibile di Structured Outputs v2 in Claude 5.6

Il 21 dicembre 2026, Anthropic ha annunciato **Structured Outputs v2** come modifica incompatibile con le versioni precedenti (breaking change) per **Claude Opus 5.6** e **Claude Sonnet 5.6**, riguardante sia gli **output JSON** sia l'**uso rigoroso degli strumenti (strict tool use, `strict: true`)**.[9] A differenza delle generazioni precedenti, l'API **non garantisce più** che una risposta corrisponda allo schema JSON fornito; nei rari casi in cui non riesce a rispettarlo, termina con il nuovo motivo di arresto **`schema_enforcement_failed`**.[9][11]

| Piattaforma o funzionalità | Comportamento in caso di mancata corrispondenza allo schema | Note su fatturazione e nuovi tentativi |
| --- | --- | --- |
| Claude API (diretta) | **HTTP 200** (non è un errore); `stop_reason: "schema_enforcement_failed"`, `stop_details: null`; inviato tramite `message_delta` negli stream; `content` può essere vuoto o troncato [11] | Risposta fatturata; gli SDK ufficiali **non** riprovano automaticamente [10][11] |
| Amazon Bedrock | **Errore 400** ("per il momento"), o stream che termina con errore; il JSON 400 dichiara "the response could not be completed to match the schema" (gli errori di stream possono omettere il motivo) [9][11] | Gestire sia il motivo di arresto sia l'errore 400 [9] |
| Risultati Batch API | Il tipo di risultato è **`succeeded`** [11] | Verificare `stop_reason` all'interno di ciascun risultato prima del parsing [11] |
| Compatibilità SDK OpenAI | `finish_reason` viene mappato su **`length`** [11] | Stesso valore utilizzato al raggiungimento del limite di token [11] |
| Thread di messaggi | La risposta può rimanere nel thread [11] | Avviare un nuovo thread senza il messaggio non riuscito [11] |

La guida alla risoluzione dei problemi di Anthropic indica agli sviluppatori di eseguire il parsing del JSON solo quando `stop_reason` è `end_turn` (selezionando l'ultimo blocco `text`) e di eseguire strumenti rigorosi solo su `tool_use`, precisando che le chiamate a strumenti rigorosi non conformi e le chiamate successive vengono omesse, mentre le chiamate precedenti possono rimanere.[11] In caso di risultato `schema_enforcement_failed`, gli sviluppatori devono scartare la risposta e riprovare dal codice dell'applicazione, tenendo conto che **gli strumenti lato server potrebbero essere già stati eseguiti e possono essere eseguiti nuovamente** al nuovo tentativo.[11] Le funzioni ausiliarie degli SDK ufficiali, come `parse()` e gli helper per lo streaming, sollevano `pydantic.ValidationError` (Python) o `AnthropicError` (TypeScript) sul JSON troncato senza indicare il motivo di arresto.[11] La documentazione ufficiale consiglia inoltre di lasciare circa il doppio dell'output previsto in `max_tokens` (incluso il ragionamento), di contrassegnare i valori potenzialmente mancanti come obbligatori e annullabili (`{"type": "null"}` in `anyOf`), di scartare le chiamate agli strumenti in streaming prive di `content_block_stop` e di aumentare i timeout di inattività brevi poiché gli eventi `ping` in streaming e i frammenti di output possono distare **fino a 30 secondi l'uno dall'altro**.[4][10][11]

Al contrario, **Claude Mythos Preview e i modelli con versione 5.5 o inferiore** **non** restituiscono `schema_enforcement_failed`.[12] La documentazione ufficiale segnala che tali modelli precedenti possono modificare l'uso delle maiuscole in `enum`/`const`, saltare le proprietà facoltative elencate prima di quelle obbligatorie, trasmettere in streaming in frammenti più piccoli e accettare parole chiave non standard come `nullable` di OpenAPI (che i modelli successivi rifiutano con un errore).[12]

## Benchmark e capacità di Claude 5.6

Nei resoconti sui benchmark citati da AI Times (con riferimento all'Artificial Analysis Intelligence Index, **AAII v5.1**, al massimo impegno di ragionamento), **Claude Opus 5.6** si è classificato al primo posto con **65 punti**, davanti a Claude Fable 5.2 (62), GPT-6.3 Astra (61) e Opus 5.5 (55).[7] **Claude Sonnet 5.6** è salito di 7 punti rispetto a Sonnet 5.5 (52), raggiungendo **59 punti** a pari merito con Google Gemini 4 Neon.[7] AI Times ha inoltre riferito che Opus 5.6 ha guidato l'indice degli agenti di programmazione di Artificial Analysis (60 punti contro i 59 di Gemini 4 Neon e i 58 di Opus 5.5), ha innalzato **FrontierPhysics** dal 24% al 34% e ha ridotto le allucinazioni su **AA-Omniscience** dal 50% al 31%, pur restando dietro a Gemini 4 Neon su AutomationBench 1.5 (63% contro 71%).[7]

Nelle tabelle pubblicate da Anthropic, Opus 5.6 ha ottenuto il **73,0%** su Terminal-Bench 4.1 e il **79,3%** su Terminal-Bench-Science 0.1 (in aumento rispetto al 58,7%, superando di misura GPT-6.3 Astra fermo al 78,9%).[1][7] Anthropic ha osservato che in Claude Code, Opus 5.6 può costare circa il 10% in più con le impostazioni predefinite perché richiama più strumenti nel contesto, mentre Sonnet 5.6 con impegno basso (Low effort) riduce i costi pur superando le prestazioni di Sonnet 5.5.[1] AI Times ha aggiunto che Sonnet 5.6 ha individuato il 94% degli errori inseriti intenzionalmente in un test su un documento di 540 pagine (in aumento rispetto al 65% del suo predecessore).[7]

## Misure di sicurezza ed elementi non confermati di Claude 5.6

Sulla base di un post sulle politiche aziendali pubblicato il **18 dicembre 2026** dal co-fondatore e Responsible Scaling Officer Sam McCandlish, Anthropic applica misure di sicurezza ampliate che bloccano la **ricerca sul pre-addestramento di modelli linguistici di grandi dimensioni (LLM)** a partire da Opus 5.6, affiancate da modifiche all'addestramento introdotte dopo Fable 5.2 volte a impedire che le capacità di ricerca e sviluppo sugli LLM avanzino in modo sostanziale oltre Opus 5.5.[8] L'ingegneria del software ordinaria e l'apprendimento automatico non legato agli LLM (come i sistemi di raccomandazione o la prevenzione delle frodi) non sono interessati da tali restrizioni.[8] Al momento del lancio, Anthropic ha precisato che le misure di sicurezza relative a cibersicurezza, ricerca sull'IA soggetta a restrizioni e crittografia generalmente **reindirizzano determinate richieste a un modello precedente**, riconoscendo che tali filtri sono prudenziali e possono generare falsi positivi nella fase iniziale.[1]

Al 24 dicembre 2026, Anthropic non ha pubblicato la frequenza reale di occorrenza di `schema_enforcement_failed`, i costi medi dei nuovi tentativi, né ha chiarito se l'attuale comportamento di errore 400 su Amazon Bedrock verrà successivamente allineato al motivo di arresto della Claude API (il changelog specifica "per il momento").[9][11] Rimangono inoltre non confermati i tassi reali di falsi positivi per il blocco della ricerca sul pre-addestramento degli LLM e la data esatta di lancio della modalità veloce sulla Claude Platform nativa.[1][8]

## Domande frequenti

### Quando sono stati rilasciati Claude Opus 5.6 e Claude Sonnet 5.6?

Anthropic ha rilasciato entrambi i modelli simultaneamente il 21 dicembre 2026 su claude.ai, tramite l'API di Claude Platform, su Claude Duet e su AWS Bedrock. [1][2]

### In che modo Structured Outputs v2 gestisce le mancate corrispondenze allo schema su Claude 5.6?

Sulla Claude API diretta, una rara mancata corrispondenza restituisce HTTP 200 con stop_reason "schema_enforcement_failed" (fatturato, senza nuovo tentativo automatico negli SDK). Su Amazon Bedrock, attualmente restituisce un errore 400 o un errore di stream. I modelli precedenti (5.5 e inferiori) non restituiscono schema_enforcement_failed. [9][11][12]

### Quanto costano Claude Opus 5.6 e Sonnet 5.6 tramite API?

I prezzi standard sono invariati rispetto alla versione 5.5: Opus 5.6 costa 4 $ per milione di token di input e 20 $ per milione di token di output, mentre Sonnet 5.6 costa 2 $ in input e 10 $ in output sull'intera finestra di contesto da 1 milione di token. La Batch API offre uno sconto del 50% sui token di input e di output. [3]

### Qual è ora il modello predefinito nel piano gratuito di claude.ai?

Claude Sonnet 5.6 è il nuovo modello predefinito nel piano gratuito (Free plan) di claude.ai. [1]

### Claude Opus 5.6 richiede la conservazione dei dati per 30 giorni tramite API?

Sì. Anthropic designa Claude Opus 5.6 come modello coperto (Covered Model) ai sensi della propria politica di sicurezza del 9 giugno 2026, imponendo la conservazione di prompt e output per 30 giorni su ogni piattaforma in cui viene offerto. [6]

### Quali misure di sicurezza sulla ricerca IA si applicano a Opus 5.6?

A partire da Opus 5.6, Anthropic blocca la ricerca sul pre-addestramento degli LLM e reindirizza determinate richieste riguardanti cibersicurezza, ricerca sull'IA soggetta a restrizioni e crittografia a un modello precedente. La programmazione generale e l'apprendimento automatico non legato agli LLM non sono soggetti a tali blocchi. [1][8]

## Frasi citabili

- Anthropic ha rilasciato Claude Opus 5.6 e Claude Sonnet 5.6 il 21 dicembre 2026 sulle piattaforme Anthropic, Claude Duet e AWS Bedrock. [1][2]
- Il prezzo standard dell'API è di 4 $/20 $ per milione di token per Opus 5.6 e di 2 $/10 $ per Sonnet 5.6 sull'intera finestra di contesto da 1 milione di token, con uno sconto del 50% tramite la Batch API. [3]
- Structured Outputs v2 su Claude Opus 5.6 e Sonnet 5.6 non garantisce più la corrispondenza allo schema; la Claude API diretta restituisce HTTP 200 con stop_reason schema_enforcement_failed (fatturato, senza nuovo tentativo negli SDK), mentre Amazon Bedrock restituisce attualmente un errore 400. [9][11]
- Nella documentazione ufficiale di risoluzione dei problemi di Claude, i risultati della Batch API per schema_enforcement_failed riportano il tipo di risultato succeeded e gli strumenti lato server potrebbero essere già stati eseguiti prima di un nuovo tentativo. [11]
- Claude Mythos Preview e i modelli con versione 5.5 o inferiore non restituiscono il motivo di arresto schema_enforcement_failed. [12]
- La modalità veloce (fast mode) di Opus 5.6 funziona fino a 2,5 volte più velocemente al costo di 8 $ in input e 40 $ in output per milione di token su Google Cloud. [1]
- Secondo AI Times, che cita AAII v5.1, Opus 5.6 ha ottenuto un punteggio di 65 (n. 1) e Sonnet 5.6 ha ottenuto 59, a pari merito con Gemini 4 Neon. [7]
- Claude Opus 5.6 è designato come modello coperto (Covered Model) soggetto a una conservazione di sicurezza di 30 giorni di prompt e output su tutte le piattaforme. [6]

## Cronologia

- 2026-06-09: Entra in vigore la politica di conservazione dei dati di 30 giorni di Anthropic per i modelli coperti (Covered Models). [6]
- 2026-12-18: Anthropic annuncia misure di sicurezza ampliate che bloccano la ricerca sul pre-addestramento degli LLM a partire dal successivo modello Opus. [8]
- 2026-12-21: Claude Opus 5.6 e Claude Sonnet 5.6 vengono lanciati insieme a Structured Outputs v2 (schema_enforcement_failed) e ai riepiloghi del ragionamento non in streaming. [1][2][9]
- 2027-01-03: Termine previsto della promozione festiva di Anthropic con raddoppio dei limiti di utilizzo (ore 16:00 PT). [1]

## Fonti

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. pubblicato 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (verificato 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. pubblicato 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (verificato 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (verificato 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (verificato 2026-12-24; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (verificato 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (verificato 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). pubblicato 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (verificato 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. pubblicato 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (verificato 2026-12-22; tier 3: official site)
9. Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. pubblicato 2026-12-21. https://claude.com/changelog/structured-outputs-v2 (verificato 2026-12-24; tier 3: official site)
10. Structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md (verificato 2026-12-24; tier 3: official site)
11. Troubleshooting structured outputs - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting.md (verificato 2026-12-24; tier 3: official site)
12. Structured outputs on Claude 5.5 and earlier - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models.md (verificato 2026-12-24; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Claude Opus 5.6 e Claude Sonnet 5.6." Versione 01e6370c, 2026-12-24. https://mimirwiki.com/it/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/it/wiki/claude-5-6](https://mimirwiki.com/it/wiki/claude-5-6)
