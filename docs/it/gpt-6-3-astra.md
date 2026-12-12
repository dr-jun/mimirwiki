---
title: "GPT-6.3 Astra"
subtitle: "Modello di intelligenza artificiale di OpenAI per uso generale con comprensione nativa di video e audio e ragionamento persistente in beta"
canonical_url: https://mimirwiki.com/it/wiki/gpt-6-3-astra
language: it
page_class: entity
revision_sha256: 5400b035caa57b270a37f0587734068958eba9c0e4346bdd261801f6133c46d3
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/gpt-6-3-astra.md
  txt: https://mimirwiki.com/it/wiki/gpt-6-3-astra.txt
  json: https://mimirwiki.com/it/wiki/gpt-6-3-astra.json
  jsonld: https://mimirwiki.com/it/wiki/gpt-6-3-astra.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-6-3-astra
  ko: https://mimirwiki.com/ko/wiki/gpt-6-3-astra
  ja: https://mimirwiki.com/ja/wiki/gpt-6-3-astra
  zh: https://mimirwiki.com/zh/wiki/gpt-6-3-astra
  es: https://mimirwiki.com/es/wiki/gpt-6-3-astra
  de: https://mimirwiki.com/de/wiki/gpt-6-3-astra
  fr: https://mimirwiki.com/fr/wiki/gpt-6-3-astra
  pt: https://mimirwiki.com/pt/wiki/gpt-6-3-astra
  ru: https://mimirwiki.com/ru/wiki/gpt-6-3-astra
  hi: https://mimirwiki.com/hi/wiki/gpt-6-3-astra
  ar: https://mimirwiki.com/ar/wiki/gpt-6-3-astra
---

> Canonical page: [https://mimirwiki.com/it/wiki/gpt-6-3-astra](https://mimirwiki.com/it/wiki/gpt-6-3-astra)

# GPT-6.3 Astra

> GPT-6.3 Astra è il modello di punta di OpenAI, introdotto l'11 dicembre 2026 in ChatGPT, Codex e nell'API di OpenAI con l'identificativo `gpt-6.3-astra`. Introduce la comprensione nativa di video e audio, triplica rispetto a GPT-6.2 Astra i limiti di utilizzo per gli utenti Plus, Pro e Business e aggiunge il ragionamento persistente in beta con una scadenza di 24 ore nella Responses API. Sotto i 272.000 token in ingresso, le tariffe base restano di 8 $ per milione di token in ingresso e 40 $ per milione di token in uscita.

GPT-6.3 Astra è un modello di intelligenza artificiale per uso generale pubblicato da OpenAI l'11 dicembre 2026 per la programmazione, la progettazione visiva e i flussi di lavoro professionali. Introduce la capacità di analizzare direttamente movimenti e suoni nei file video e audio caricati, oltre a una modalità beta di ragionamento persistente che consente di impostare scadenze fino a 24 ore per le attività eseguite tramite API.

**Noto anche come:** gpt-6.3-astra, OpenAI GPT-6.3 Astra

## Fatti chiave

- **Sviluppatore:** OpenAI [1]
- **Data di pubblicazione:** 2026-12-11 [1]
- **Identificativo del modello nell'API:** gpt-6.3-astra [1]
- **Tariffe API (meno di 272.000 token in ingresso):** 8 $ in ingresso / 0,40 $ in ingresso con cache / 40 $ in uscita per milione di token (al 2026-12-12) [1]
- **Scadenza in modalità persistente:** 24 ore (beta, Responses API) (al 2026-12-12) [4]

## Dati essenziali

- **Nome del modello:** GPT-6.3 Astra [1]
- **Sviluppatore:** OpenAI [1]
- **Data di pubblicazione:** 2026-12-11 [1]
- **Predecessore:** GPT-6.2 Astra [1]
- **Identificativo nell'API:** gpt-6.3-astra [1]
- **Piani ChatGPT e Codex:** Plus, Pro, Business, Edu, Enterprise (al 2026-12-11) [1]
- **Analisi multimediale:** Video (MP4/WebM fino a 512 MB) e audio (al 2026-12-12) [5]
- **Modalità per attività di lunga durata:** Ragionamento persistente (beta, scadenza di 24 ore) (al 2026-12-12) [4]
- **Tariffe API per fascia:** 8 $ in ingresso / 40 $ in uscita sotto i 272.000 token in ingresso; 16 $ in ingresso / 60 $ in uscita sopra tale soglia, per milione di token (al 2026-12-11) [7]

## Lancio, disponibilità e tariffe API di GPT-6.3 Astra

OpenAI ha presentato GPT-6.3 Astra l'11 dicembre 2026, avviandone la distribuzione graduale in ChatGPT e Codex per i piani Plus, Pro, Business, Edu ed Enterprise e rendendolo disponibile tramite API con l'identificativo `gpt-6.3-astra`.[1][2][8] Rispetto a [GPT-6.2](https://mimirwiki.com/it/wiki/gpt-6-2) Astra a parità di piano, OpenAI ha dichiarato di aver triplicato i limiti di utilizzo per gli utenti di ChatGPT Plus, Pro e Business e di aver aumentato del 25% la velocità di risposta dell'API sia in modalità standard sia in modalità rapida.[1]

Nell'API di OpenAI, le tariffe base di GPT-6.3 Astra restano quelle di GPT-6.2 Astra per le richieste con meno di 272.000 token in ingresso: 8 $ per milione di token in ingresso, 0,40 $ per milione di token in ingresso serviti dalla cache e 40 $ per milione di token in uscita.[1][7] Secondo Artificial Analysis, per i contesti lunghi GPT-6.3 Astra adotta tariffe per fascia. Se una richiesta supera i 272.000 token in ingresso, all'intera richiesta si applicano le tariffe di 16 $ per milione di token in ingresso e 60 $ per milione di token in uscita.[7]

## Comprensione di video e audio in GPT-6.3 Astra

GPT-6.3 Astra è la prima versione di Astra in grado di percepire direttamente movimenti e suoni. Può quindi analizzare insieme il parlato, i suoni di sottofondo e ciò che accade nelle immagini, senza dover ricorrere esclusivamente a trascrizioni o fotogrammi statici.[1] Gli sviluppatori possono accedere alle funzioni di comprensione di video e audio tramite la Responses API e la Agents API, mentre gli utenti finali possono usare entrambe le funzioni in ChatGPT Work e Codex.[1][5][6]

Secondo la documentazione del Centro assistenza di OpenAI, le funzioni di comprensione dei video (Video Understanding) e dell'audio (Audio Understanding) sono disponibili in ChatGPT Work e Codex per gli utenti Plus, Pro, Business ed Enterprise. La disponibilità effettiva può variare tra Work e Codex anche sullo stesso account e dipende dalle impostazioni dello spazio di lavoro gestito.[5][6] La comprensione dei video accetta file MP4 o WebM fino a 512 MB e non è disponibile nelle chat temporanee (Temporary Chat) o quando è attiva la modalità di blocco (Lockdown Mode).[5] OpenAI segnala che i riferimenti temporali, il riconoscimento del parlato, il rilevamento di suoni deboli o sovrapposti e l'identificazione di chi parla possono risultare incompleti o imprecisi. Consiglia quindi di verificare i dettagli essenziali consultando le registrazioni originali.[5][6]

## Modalità di ragionamento persistente di GPT-6.3 Astra

In occasione del lancio del modello, OpenAI ha introdotto in beta il ragionamento persistente, indicato anche come modalità persistente nelle impostazioni di Codex. La funzione permette a GPT-6.3 Astra di dedicare più tempo ad attività complesse articolate in più passaggi, come la migrazione del codice, lo sviluppo di videogiochi o il monitoraggio di processi di lunga durata.[1][2][4]

Nella Responses API, il ragionamento persistente sostituisce i livelli standard di impegno del modello e viene eseguito in background con lo strumento `clock` ospitato da OpenAI abilitato e il parametro `reasoning.experimental.persistent.deadline` impostato su `"24h"`. La documentazione di OpenAI indica questo valore come l'unica scadenza supportata durante la fase beta.[4][7] OpenAI segnala che le specifiche dell'API possono cambiare durante la fase beta.[4]

## Risultati dei benchmark e aspetti ancora da verificare per GPT-6.3 Astra

OpenAI e il valutatore indipendente Artificial Analysis hanno pubblicato i risultati dei benchmark di GPT-6.3 Astra l'11 dicembre 2026.[1][7] Al livello massimo di ragionamento, Artificial Analysis ha registrato per GPT-6.3 Astra un punteggio di 64 nell'Intelligence Index v5.0.2, in aumento di 2 punti rispetto a GPT-6.2 Astra. Il modello si è classificato secondo, dietro Claude Fable 5.2 (65) e davanti a Gemini 4 Neon (62), con un costo di 6,13 $ per attività rispetto ai 26,54 $ di Claude Fable 5.2.[1][7]

| Benchmark | GPT-6.3 Astra | Confronto | Fonte |
| --- | --- | --- | --- |
| AA Intelligence Index v5.0.2 (livello massimo di ragionamento) | 64,0 | 6,13 $ per attività rispetto a Claude Fable 5.2 (64,8 / 65, 26,54 $ per attività) | [1][7] |
| Terminal-Bench 4.1 (programmazione tramite agenti) | 67,3% | 4,40 $ per attività rispetto a Claude Fable 5.2 (65,8%, 49,98 $ per attività) | [1] |
| FrontierCode-AA 2.0 | 48,4% | 1 punto dietro Claude Fable 5.2 (48,8%) | [1][7] |
| AA Intelligence Index (modalità persistente) | 63 | Tra i livelli `xhigh` e `max`, a un costo triplo rispetto al livello `max` | [7] |
| Tasso di allucinazioni in AA-Omniscience | 64% | 5 punti percentuali in più rispetto a GPT-6.2 Astra e Claude Fable 5.2 (59%) | [7] |

Artificial Analysis ha inoltre riferito che GPT-6.3 Astra ha raggiunto l'83% in Terminal-Bench-Science 0.1 e un punteggio Elo di 1755 in AA-Briefcase. In AutomationBench-AA è sceso di 1 punto percentuale al 76%, mentre in AA-Omniscience ha registrato un tasso di allucinazioni più elevato, pari al 64%.[7] Al 12 dicembre 2026 restavano da verificare i tempi esatti di attivazione per singolo account o area geografica, i tassi di completamento e i costi tipici nell'uso reale per le attività di ragionamento persistente della durata di più ore, e la riproducibilità dei risultati di accuratezza nell'analisi di video e audio in valutazioni indipendenti.[1][5][7]

## Domande frequenti

### Dove sono disponibili GPT-6.3 Astra e le sue funzioni di comprensione di video e audio?

OpenAI ha avviato la distribuzione di GPT-6.3 Astra l'11 dicembre 2026 in ChatGPT e Codex per gli utenti Plus, Pro, Business, Edu ed Enterprise, e nell'API con l'identificativo gpt-6.3-astra. La documentazione indica che le funzioni di comprensione di video e audio sono disponibili in ChatGPT Work e Codex per gli utenti Plus, Pro, Business ed Enterprise, in base alle impostazioni dello spazio di lavoro. La funzione video è disattivata nelle chat temporanee o quando è attiva la modalità di blocco. [1][5][6]

### Cos'è la modalità di ragionamento persistente di GPT-6.3 Astra e quali sono i suoi limiti?

Il ragionamento persistente è una modalità beta disponibile in Codex e nella Responses API. Sostituisce le impostazioni standard del livello di ragionamento e permette a GPT-6.3 Astra di lavorare su attività di lunga durata per un massimo di 24 ore. Nella Responses API richiede l'esecuzione in background, lo strumento `clock` ospitato da OpenAI e un parametro di scadenza impostato su `24h`. L'API può cambiare durante la fase beta. [4][7]

### Quanto costa GPT-6.3 Astra nell'API di OpenAI?

Per le richieste con meno di 272.000 token in ingresso, GPT-6.3 Astra costa 8 $ per milione di token in ingresso, 0,40 $ per milione di token in ingresso serviti dalla cache e 40 $ per milione di token in uscita. Se la richiesta supera i 272.000 token in ingresso, all'intera richiesta si applicano le tariffe di 16 $ per milione di token in ingresso e 60 $ per milione di token in uscita. [1][7]

### Quali risultati ha ottenuto GPT-6.3 Astra nelle valutazioni indipendenti?

Nell'Intelligence Index v5.0.2 di Artificial Analysis, GPT-6.3 Astra ha ottenuto 64 punti al livello massimo di ragionamento, classificandosi secondo dietro Claude Fable 5.2, che ha ottenuto 65 punti, con un costo per attività pari a circa un quarto di quello di Claude. In modalità di ragionamento persistente ha ottenuto 63 punti, a un costo triplo rispetto al livello massimo. Artificial Analysis ha inoltre rilevato un tasso di allucinazioni del 64% in AA-Omniscience, pari a 5 punti percentuali in più rispetto a GPT-6.2 Astra. [7]

### Come sono cambiati i limiti di utilizzo rispetto a GPT-6.2 Astra?

OpenAI ha annunciato di aver triplicato i limiti di utilizzo di GPT-6.3 Astra rispetto a GPT-6.2 Astra per gli utenti di ChatGPT Plus, Pro e Business e di aver aumentato del 25% la velocità di risposta dell'API sia in modalità standard sia in modalità rapida. [1]

## Frasi citabili

- OpenAI ha pubblicato GPT-6.3 Astra l'11 dicembre 2026 in ChatGPT e Codex per i piani Plus, Pro, Business, Edu ed Enterprise, e nell'API con l'identificativo gpt-6.3-astra. [1][2]
- GPT-6.3 Astra introduce la comprensione nativa di video e audio in ChatGPT Work, Codex, nella Responses API e nella Agents API. Work e Codex supportano il caricamento di video MP4 o WebM fino a 512 MB. [1][5][6]
- OpenAI ha triplicato i limiti di utilizzo di GPT-6.3 Astra rispetto a GPT-6.2 Astra per gli utenti di ChatGPT Plus, Pro e Business e ha aumentato del 25% la velocità di risposta dell'API. [1]
- Nell'API, per le richieste con meno di 272.000 token in ingresso, GPT-6.3 Astra costa 8 $ per milione di token in ingresso, 0,40 $ per milione di token in ingresso serviti dalla cache e 40 $ per milione di token in uscita. Sopra tale soglia, costa 16 $ per milione di token in ingresso e 60 $ per milione di token in uscita. [1][7]
- Nella Responses API, la modalità beta di ragionamento persistente di GPT-6.3 Astra accetta un parametro di scadenza di 24 ore e prevede l'esecuzione in background con lo strumento `clock` ospitato da OpenAI. [4]
- Nei test di Artificial Analysis, GPT-6.3 Astra ha ottenuto 64 punti nell'Intelligence Index v5.0.2 al livello massimo di ragionamento (6,13 $ per attività) e 63 punti in modalità di ragionamento persistente. Il tasso di allucinazioni in AA-Omniscience è salito al 64%. [7]

## Cronologia

- 2026-12-11: OpenAI pubblica GPT-6.3 Astra in ChatGPT, Codex e nell'API di OpenAI con funzioni di comprensione di video e audio e ragionamento persistente in beta. [1][2]
- 2026-12-11: Artificial Analysis pubblica i risultati indipendenti dell'Intelligence Index v5.0.2. GPT-6.3 Astra si colloca al secondo posto con 64 punti al livello massimo di ragionamento e ottiene 63 punti in modalità persistente. [7]

## Fonti

1. Introducing GPT-6.3 Astra. OpenAI. pubblicato 2026-12-11. https://openai.com/index/introducing-gpt-6-3-astra/ (verificato 2026-12-12; tier 3: official site)
2. Changelog - OpenAI API. OpenAI. pubblicato 2026-12-11. https://developers.openai.com/api/docs/changelog (verificato 2026-12-12; tier 3: official site)
3. GPT-6.3 Astra Model - OpenAI API. OpenAI. https://developers.openai.com/api/docs/models/gpt-6.3-astra (verificato 2026-12-12; tier 3: official site)
4. Persistent reasoning - OpenAI API. OpenAI. https://developers.openai.com/api/docs/guides/persistent-reasoning (verificato 2026-12-12; tier 3: official site)
5. Analyze uploaded videos with Video Understanding. OpenAI. https://help.openai.com/en/articles/20001708-analyze-uploaded-videos-with-video-understanding (verificato 2026-12-12; tier 3: official site)
6. Analyze uploaded audio with Audio Understanding. OpenAI. https://help.openai.com/en/articles/20001743-analyze-uploaded-audio-with-audio-understanding (verificato 2026-12-12; tier 3: official site)
7. OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task. Artificial Analysis. pubblicato 2026-12-11. https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence (verificato 2026-12-12; tier 2: academic or news)
8. OpenAI unveils GPT-6.3 Astra as it seeks to keep pace with Anthropic. Channel NewsAsia (Reuters). pubblicato 2026-12-12. https://www.channelnewsasia.com/business/openai-chatgpt-gpt-astra-new-ai-model-6711276 (verificato 2026-12-12; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "GPT-6.3 Astra." Versione 5400b035, 2026-12-12. https://mimirwiki.com/it/wiki/gpt-6-3-astra
---

Canonical page: [https://mimirwiki.com/it/wiki/gpt-6-3-astra](https://mimirwiki.com/it/wiki/gpt-6-3-astra)
