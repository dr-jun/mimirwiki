---
title: "Claude Opus 5.6 e Claude Sonnet 5.6"
subtitle: "I modelli linguistici di punta e di fascia media di Anthropic, rilasciati con prezzi API per token invariati"
canonical_url: https://mimirwiki.com/it/wiki/claude-5-6
language: it
page_class: entity
revision_sha256: a3972a4c4bb737649a053b842da3093f41c62b8648c70a0618ae297013277acb
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> Lanciati il 21 dicembre 2026 su piattaforme Anthropic, Claude Duet e AWS Bedrock, Opus 5.6 e Sonnet 5.6 offrono una finestra di contesto da 1 milione di token a prezzo standard fisso ($4/$20 e $2/$10 per MTok; sconto del 50% tramite Batch API). Sonnet 5.6 è diventato il modello predefinito nel piano Free di claude.ai. Entrambi applicano il preserved thinking, Opus 5.6 rientra nella conservazione dei dati di 30 giorni per i Covered Model, e salvaguardie conservative reindirizzano le richieste su cybersicurezza, crittografia e ricerca sul pretraining di LLM.

Claude Opus 5.6 e Claude Sonnet 5.6 sono i modelli linguistici di grandi dimensioni di punta e di fascia media di Anthropic, rilasciati il 21 dicembre 2026. Mantengono i prezzi API standard della generazione precedente 5.5 ($4/$20 e $2/$10 per milione di token) e ampliano le capacità in programmazione, ricerca scientifica, ragionamento spaziale e salvaguardie di sicurezza.

**Noto anche come:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6

## Fatti chiave

- **Data di rilascio:** 21 dicembre 2026 (al 2026-12-21) [1]
- **Prezzo API di Opus 5.6:** $4 input / $20 output per MTok [3]
- **Prezzo API di Sonnet 5.6:** $2 input / $10 output per MTok [3]
- **AAII v5.1 (AI Times):** Opus 5.6: 65 (n. 1) / Sonnet 5.6: 59 (al 2026-12-22) [7]
- **Finestra di contesto:** 1M token a prezzo standard [3]

## Dati essenziali

- **Modelli:** Claude Opus 5.6 e Claude Sonnet 5.6 [1]
- **Sviluppatore:** Anthropic [1]
- **Data di rilascio:** 21 dicembre 2026 [1]
- **ID AWS Bedrock:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Modalità veloce di Opus 5.6:** $8 / $40 per MTok (fino a 2,5x di velocità, GCP) [1]
- **Sconto Batch API:** 50% su token di input e output [3]
- **Conservazione per Opus 5.6:** Conservazione per sicurezza di 30 giorni per i Covered Model [6]
- **Predefinito del piano Free:** Claude Sonnet 5.6 su claude.ai [1]

## Panoramica e rilascio di Claude Opus 5.6 e Claude Sonnet 5.6

Il 21 dicembre 2026 Anthropic ha rilasciato contemporaneamente **Claude Opus 5.6** (modello di punta) e **Claude Sonnet 5.6** (fascia media) su claude.ai, Claude Platform API, **Claude Duet** e Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` e `global.anthropic.claude-sonnet-5-6`).[1][2] Anthropic ha reso **Sonnet 5.6** il nuovo modello predefinito per il **piano Free** di claude.ai e ha introdotto **Claude 3D Builds**, un nuovo tipo di artifact che sfrutta un ragionamento spaziale migliorato per creare e modificare modelli 3D a partire da prompt in linguaggio naturale.[1][7]

Insieme al lancio, Anthropic ha annunciato una promozione per le festività che offre fino al doppio dei limiti di utilizzo sui piani idonei Pro, Max, Ultra, Team e Enterprise con posti a pagamento, dal 21 dicembre 2026 al 3 gennaio 2027 alle 16:00 PT (per gli account creati prima del 21 dicembre alle 10:00 PT), oltre a un ripristino una tantum gratuito dell'utilizzo, riscattabile entro il 24 dicembre.[1]

## Prezzi, conservazione e modifiche API di Claude 5.6

I prezzi standard dei token API restano invariati rispetto alla generazione 5.5, anche sull'intera **finestra di contesto da 1 milione di token** (fatturata alla stessa tariffa per token oltre i 200K token).[3][7] **Claude Opus 5.6** costa **$4 per milione di token di input** e **$20 per milione di token di output**, mentre **Claude Sonnet 5.6** costa **$2 di input** e **$10 di output**.[3] L'API asincrona **Batch** applica uno **sconto del 50%** sia ai token di input sia a quelli di output.[3] La **modalità veloce** opzionale per Opus 5.6 funziona fino a 2,5 volte più velocemente a **$8 di input / $40 di output per milione di token** (disponibile su Google Cloud al lancio e in arrivo sulla Claude Platform nativa; incompatibile con la Batch API).[1][3]

Due dettagli tecnici di migrazione riguardano gli sviluppatori. In primo luogo, la **guida alla migrazione** di Anthropic per `claude-sonnet-5-6` indica che il thinking non può essere disabilitato, che l'impegno predefinito passa da `high` a `medium` e che le modifiche ai turni precedenti della conversazione restituiscono errori per impostazione predefinita, insieme ai controlli di **preserved thinking** sui blocchi di thinking precedenti.[4][5] In secondo luogo, Anthropic designa **Claude Opus 5.6** come **Covered Model** ai sensi della politica di sicurezza del 9 giugno 2026, che richiede la **conservazione di 30 giorni** di prompt e output su tutte le piattaforme (i piani web, desktop e mobile per i consumatori erano già soggetti a conservazione e non sono interessati).[6]

## Benchmark e capacità di Claude 5.6

Nei dati di benchmark citati da AI Times (riferiti all'Artificial Analysis Intelligence Index, **AAII v5.1**, con massimo impegno di ragionamento), **Claude Opus 5.6** si è classificato primo con **65 punti**, davanti a Claude Fable 5.2 (62), GPT-6.3 Astra (61) e Opus 5.5 (55).[7] **Claude Sonnet 5.6** è salito di 7 punti rispetto a Sonnet 5.5 (52), raggiungendo **59 punti** e pareggiando con Google Gemini 4 Neon.[7] AI Times riporta inoltre che Opus 5.6 è in testa all'indice degli agenti di programmazione di Artificial Analysis (60 punti contro 59 di Gemini 4 Neon e 58 di Opus 5.5), ha portato **FrontierPhysics** dal 24% al 34% e ha ridotto le allucinazioni su **AA-Omniscience** dal 50% al 31%, restando però dietro a Gemini 4 Neon su AutomationBench 1.5 (63% contro 71%).[7]

Nelle tabelle pubblicate da Anthropic, Opus 5.6 ha ottenuto il **73,0%** su Terminal-Bench 4.1 e il **79,3%** su Terminal-Bench-Science 0.1 (dal 58,7%, superando di poco GPT-6.3 Astra al 78,9%).[1][7] Anthropic ha osservato che in Claude Code Opus 5.6 può costare circa il 10% in più con le impostazioni predefinite, perché include più strumenti nel contesto, mentre Sonnet 5.6 con impegno Low riduce i costi pur superando Sonnet 5.5.[1] AI Times ha aggiunto che Sonnet 5.6 ha individuato il 94% degli errori inseriti intenzionalmente in un test su un documento di 540 pagine (contro il 65% del predecessore).[7]

## Salvaguardie e voci non confermate di Claude 5.6

Partendo da un post sulla politica del 18 dicembre 2026 del co-fondatore e Responsible Scaling Officer Sam McCandlish, Anthropic applica salvaguardie ampliate che bloccano la **ricerca sul pretraining di large language model (LLM)** a partire da Opus 5.6, insieme ad aggiustamenti di addestramento introdotti da Fable 5.2 con l'obiettivo di impedire che le capacità di R&D sugli LLM avanzino in modo sostanziale oltre Opus 5.5.[8] Il normale sviluppo software e il machine learning non basato su LLM (come i sistemi di raccomandazione o la prevenzione delle frodi) non sono interessati.[8] Al lancio, Anthropic ha osservato che le salvaguardie su cybersicurezza, ricerca sull'IA soggetta a restrizioni e crittografia **reindirizzano in genere alcune richieste a un modello precedente**, riconoscendo che sono conservative e potrebbero inizialmente generare falsi positivi.[1]

Al 22 dicembre 2026, l'accesso diretto all'articolo originale di rilascio di Artificial Analysis restituiva HTTP 404 durante la verifica, quindi AAII v5.1 e i confronti sui costi delle attività si basano sul rapporto di AI Times che cita Artificial Analysis.[7] I tassi reali di falsi positivi del blocco sul pretraining di LLM per attività di fine-tuning o ricerca al limite, così come la data esatta in cui la modalità veloce sarà disponibile sulla Claude Platform nativa, restano non confermati nelle fonti citate.[1][8]

## Domande frequenti

### Quando sono stati rilasciati Claude Opus 5.6 e Claude Sonnet 5.6?

Anthropic ha rilasciato entrambi i modelli contemporaneamente il 21 dicembre 2026 su claude.ai, Claude Platform API, Claude Duet e AWS Bedrock. [1][2]

### Quanto costano Claude Opus 5.6 e Sonnet 5.6 tramite API?

I prezzi standard sono invariati rispetto alla 5.5: Opus 5.6 costa $4 per milione di token di input e $20 per milione di token di output, mentre Sonnet 5.6 costa $2 di input e $10 di output sull'intera finestra di contesto da 1M token. La Batch API offre uno sconto del 50% sia sui token di input sia su quelli di output. [3]

### Qual è ora il modello predefinito nel piano Free di claude.ai?

Claude Sonnet 5.6 è il nuovo modello predefinito nel piano Free di claude.ai. [1]

### Claude Opus 5.6 richiede la conservazione dei dati per 30 giorni tramite API?

Sì. Anthropic designa Claude Opus 5.6 come Covered Model ai sensi della politica di sicurezza del 9 giugno 2026, che richiede la conservazione di 30 giorni di prompt e output su ogni piattaforma in cui è offerto. [6]

### Quali salvaguardie di ricerca sull'IA si applicano a Opus 5.6?

A partire da Opus 5.6, Anthropic blocca la ricerca sul pretraining di LLM e reindirizza alcune richieste su cybersicurezza, ricerca sull'IA soggetta a restrizioni e crittografia a un modello precedente. La programmazione generica e il machine learning non basato su LLM non sono interessati. [1][8]

## Frasi citabili

- Anthropic ha rilasciato Claude Opus 5.6 e Claude Sonnet 5.6 il 21 dicembre 2026 su piattaforme Anthropic, Claude Duet e AWS Bedrock. [1][2]
- Il prezzo standard API è $4/$20 per milione di token per Opus 5.6 e $2/$10 per Sonnet 5.6 sull'intera finestra di contesto da 1M token, con sconto del 50% tramite Batch API. [3]
- La modalità veloce di Opus 5.6 funziona fino a 2,5 volte più velocemente a $8 di input e $40 di output per milione di token su Google Cloud. [1]
- Secondo AI Times, che cita AAII v5.1, Opus 5.6 ha ottenuto 65 (n. 1) e Sonnet 5.6 59, pareggiando con Gemini 4 Neon. [7]
- Claude Opus 5.6 è designato come Covered Model soggetto alla conservazione per sicurezza di prompt e output per 30 giorni su tutte le piattaforme. [6]
- A partire da Opus 5.6, Anthropic applica salvaguardie che bloccano la ricerca sul pretraining di LLM e reindirizzano a un modello precedente le richieste segnalate su cybersicurezza, crittografia e ricerca sull'IA. [1][8]

## Cronologia

- 2026-06-09: Entra in vigore la politica di conservazione dei dati di 30 giorni per i Covered Model di Anthropic. [6]
- 2026-12-18: Anthropic annuncia salvaguardie ampliate che bloccano la ricerca sul pretraining di LLM a partire dal prossimo modello Opus. [8]
- 2026-12-21: Claude Opus 5.6 e Claude Sonnet 5.6 vengono lanciati su Anthropic, Claude Duet e AWS Bedrock. [1][2]
- 2027-01-03: Fine prevista della promozione festiva di Anthropic con limiti di utilizzo raddoppiati (16:00 PT). [1]

## Fonti

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. pubblicato 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (verificato 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. pubblicato 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (verificato 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (verificato 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (verificato 2026-12-22; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (verificato 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (verificato 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). pubblicato 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (verificato 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. pubblicato 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (verificato 2026-12-22; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Claude Opus 5.6 e Claude Sonnet 5.6." Versione a3972a4c, 2026-12-22. https://mimirwiki.com/it/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/it/wiki/claude-5-6](https://mimirwiki.com/it/wiki/claude-5-6)
