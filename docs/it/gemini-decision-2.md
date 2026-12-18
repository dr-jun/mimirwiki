---
title: "Gemini Decision 2"
subtitle: "Modello decisionale multimodale di Google DeepMind che restituisce punteggi di probabilità e rubriche in un unico passaggio su testo, immagini, audio, video e PDF"
canonical_url: https://mimirwiki.com/it/wiki/gemini-decision-2
language: it
page_class: entity
revision_sha256: 60b78afff8de9a9fb3b96b9024c51590680c9f9aa1360fbc779deae87dd6c8ed
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/gemini-decision-2.md
  txt: https://mimirwiki.com/it/wiki/gemini-decision-2.txt
  json: https://mimirwiki.com/it/wiki/gemini-decision-2.json
  jsonld: https://mimirwiki.com/it/wiki/gemini-decision-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-decision-2
  ko: https://mimirwiki.com/ko/wiki/gemini-decision-2
  ja: https://mimirwiki.com/ja/wiki/gemini-decision-2
  zh: https://mimirwiki.com/zh/wiki/gemini-decision-2
  es: https://mimirwiki.com/es/wiki/gemini-decision-2
  de: https://mimirwiki.com/de/wiki/gemini-decision-2
  fr: https://mimirwiki.com/fr/wiki/gemini-decision-2
  pt: https://mimirwiki.com/pt/wiki/gemini-decision-2
  ru: https://mimirwiki.com/ru/wiki/gemini-decision-2
  hi: https://mimirwiki.com/hi/wiki/gemini-decision-2
  ar: https://mimirwiki.com/ar/wiki/gemini-decision-2
---

> Canonical page: [https://mimirwiki.com/it/wiki/gemini-decision-2](https://mimirwiki.com/it/wiki/gemini-decision-2)

# Gemini Decision 2

> Annunciato il 15 dicembre 2026 come successore di Gemini Decision 1 (lanciato l'11 novembre 2026), Gemini Decision 2 supporta tre tipi di domande (sì/no, scelta multipla e punteggio con rubrica) a $0,10 per 1 milione di token di input e $0 di commissioni per i token di output. Disponibile tramite la Gemini Decisions API in Google AI Studio, Gemini per le aziende (anteprima pubblica) e gateway come Vercel AI Gateway, richiede agli sviluppatori di ricalibrare le soglie di probabilità durante l'aggiornamento.

Gemini Decision 2 è un modello decisionale di IA multimodale rilasciato da Google DeepMind che valuta un input condiviso (testo, immagine, audio, video o PDF) rispetto a domande di classificazione o a rubriche definite dall'utente, restituendo punteggi di probabilità strutturati in un unico passaggio senza generare testo in forma libera.

**Noto anche come:** Google Gemini Decision 2, google/gemini-decision-2

## Fatti chiave

- **Sviluppatore:** Google DeepMind [1]
- **Data di rilascio:** 15 dicembre 2026 (al 2026-12-17) [1]
- **Input supportati:** Testo, immagini, audio, video e PDF nativi [1]
- **Prezzi delle API:** $0,10 per 1M di token di input; commissioni per i token di output a $0 (al 2026-12-16) [1]
- **Tipi di domande:** Sì/no (booleane), scelta multipla e punteggio con rubrica [6]

## Dati essenziali

- **Nome del modello:** Gemini Decision 2 [1]
- **Sviluppatore:** Google DeepMind [1]
- **Data di rilascio:** 15 dicembre 2026 [1]
- **Predecessore:** Gemini Decision 1 (11 novembre 2026) [6]
- **Tipo di output:** Probabilità in un unico passaggio e punteggi di rubrica (senza prosa) [6]
- **Prezzi:** $0,10 / 1M di token di input; token di output a $0 (livello gratuito in AI Studio) [6]
- **Disponibilità:** Google AI Studio, Gemini per le aziende (anteprima), Vercel AI Gateway [1]

## Punteggio probabilistico in un unico passaggio rispetto ai chatbot generativi

A differenza dei chatbot conversazionali che generano risposte token per token, Gemini Decision 2 legge un input condiviso (testo, immagine, audio, video o PDF) insieme a un insieme fisso di domande definite dall'utente e restituisce punteggi di probabilità strutturati per ogni opzione in un unico passaggio.[1][4][6] La Decisions API supporta tre formati di domanda: giudizi binari sì/no, routing a scelta multipla (`choice`) e punteggio numerico con rubrica (`score`).[4][5][6]

Nel post di lancio del 15 dicembre 2026, Google DeepMind ha riferito che Gemini Decision 2 ha guadagnato 13 punti rispetto a Gemini Decision 1 sull'Artificial Analysis Decision Index pur funzionando più velocemente, e ha osservato che più di 30 miliardi di decisioni sono state valutate tramite la Gemini Decisions API dal lancio di Decision 1 l'11 novembre 2026.[1][6]

## Modello di prezzo, disponibilità della piattaforma e ricalibrazione delle soglie

Gemini Decision 2 mantiene i prezzi di Gemini Decision 1 di $0,10 per 1 milione di token di input con costi per i token di output pari a $0 (oltre a un livello gratuito in Google AI Studio), fatturando i token di input condivisi una sola volta per richiesta indipendentemente da quante domande siano allegate; l'elaborazione in batch e la memorizzazione nella cache del contesto non sono supportate.[1][6]

| Integrazione / Aspetto | Comportamento documentato | Fonte |
| --- | --- | --- |
| Piattaforme Google | Disponibile in Google AI Studio e in anteprima pubblica tramite Gemini per le aziende / Google Cloud | [1][2][3] |
| Gateway di terze parti | Supportato tramite Vercel AI Gateway (`google/gemini-decision-2`), OpenRouter, LangChain, LiteLLM, Pydantic AI e altri | [5][6] |
| Calibrazione delle soglie | Vercel rileva che le probabilità booleane ora coprono l'intero intervallo 0-1 e la confidenza del punteggio riflette il raggruppamento delle predizioni, quindi i team che eseguono l'aggiornamento devono riverificare le soglie esistenti | [5] |

## Note di valutazione tecnica indipendente

Una revisione tecnica del 16 dicembre 2026 condotta dai Research IT Services della NYU Shanghai ha evidenziato che Gemini Decision 2 ha eguagliato il punteggio più alto sull'Artificial Analysis Decision Index a una latenza di 123 ms, pur notando che a $0,10 per milione di token di input costa circa 2,4 volte di più rispetto a un modello concorrente che ha ottenuto lo stesso punteggio di riferimento.[6] Sia la documentazione di Google sia le analisi di terze parti sottolineano che la calibrazione della probabilità e le soglie decisionali dipendono dalla tolleranza agli errori di ciascuna distribuzione.[4][5]

## Ambito di Gemini Decision 2 ed elementi non verificati

Questo articolo si basa sull'annuncio di Google DeepMind del 15 dicembre 2026, sulla documentazione e sulle note di rilascio di Google Cloud Gemini Decision 2 e Decisions API, sul changelog di Vercel del 15 dicembre e sull'analisi tecnica di NYU Shanghai RITS del 16 dicembre.[1][2][3][4][5][6]

Al 17 dicembre 2026, i tassi di errore nel mondo reale specifici per dominio in distribuzioni di produzione ad alto rischio, le verifiche di benchmark indipendenti a lungo termine e le differenze di prezzo o modalità tra i gateway API di terze parti rimangono non confermati.[5][6]

## Domande frequenti

### In cosa differisce Gemini Decision 2 da un chatbot Gemini standard?

Invece di generare risposte di testo parola per parola, Gemini Decision 2 valuta un input condiviso rispetto a domande fisse di tipo sì/no, a scelta multipla o con rubrica e restituisce punteggi di probabilità in un unico passaggio senza commissioni per i token di output. [1][6]

### Quali input e prezzi si applicano a Gemini Decision 2?

Supporta nativamente input di testo, immagini, audio, video e PDF a $0,10 per 1 milione di token di input e commissioni per i token di output pari a $0 (con un livello gratuito in Google AI Studio); i token di input condivisi vengono fatturati una sola volta per richiesta. [1][6]

### Cosa dovrebbero verificare gli sviluppatori quando eseguono l'aggiornamento da Gemini Decision 1?

Il changelog di Vercel nota che, sebbene il formato della richiesta sia invariato, le probabilità booleane ora coprono l'intero intervallo da 0 a 1 e la confidenza del punteggio riflette il raggruppamento delle predizioni, quindi è opportuno riverificare le soglie di probabilità e confidenza esistenti. [5]

### Dove è disponibile Gemini Decision 2?

È disponibile tramite la Gemini Decisions API in Google AI Studio, in anteprima pubblica su Gemini per le aziende / Google Cloud e tramite integrazioni di terze parti tra cui Vercel AI Gateway, LangChain e OpenRouter. [1][3][5][6]

## Frasi citabili

- Il 15 dicembre 2026, Google DeepMind ha rilasciato Gemini Decision 2, un modello decisionale multimodale che supporta input nativi di testo, immagini, audio, video e PDF. [1][2]
- Gemini Decision 2 valuta gli input condivisi rispetto a domande fisse di tipo sì/no, a scelta multipla o con punteggio a rubrica in un unico passaggio al costo di $0,10 per 1 milione di token di input e $0 di commissioni per i token di output. [1][4][6]
- Google DeepMind ha riportato un incremento di 13 punti sull'Artificial Analysis Decision Index rispetto a Gemini Decision 1 e ha dichiarato che oltre 30 miliardi di decisioni sono state valutate da quando la Decisions API è stata lanciata l'11 novembre 2026. [1][6]
- Vercel ha aggiunto google/gemini-decision-2 all'AI Gateway il 15 dicembre 2026 e ha consigliato agli sviluppatori di riverificare le soglie di probabilità e confidenza esistenti durante la migrazione da Decision 1. [5]
- Al 17 dicembre 2026, i tassi di errore di produzione in domini specializzati e la verifica indipendente attraverso i gateway di distribuzione di terze parti rimangono non confermati. [5][6]

## Cronologia

- 2026-11-11: Google lancia la Gemini Decisions API con Gemini Decision 1. [6]
- 2026-12-15: Google DeepMind rilascia Gemini Decision 2 in Google AI Studio e Gemini per le aziende (anteprima pubblica), con disponibilità simultanea su Vercel AI Gateway. [1][3][5]

## Fonti

1. Gemini Decision 2: A frontier decision model. Google DeepMind (The Keyword). pubblicato 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ (verificato 2026-12-17; tier 3: official site)
2. Gemini Decision 2 Model Documentation. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/gemini/decision (verificato 2026-12-17; tier 3: official site)
3. Gemini Platform Release Notes. Google Cloud. pubblicato 2026-12-15. https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes (verificato 2026-12-17; tier 3: official site)
4. Decisions API Overview. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions (verificato 2026-12-17; tier 3: official site)
5. Gemini Decision 2 now available on AI Gateway. Vercel. pubblicato 2026-12-15. https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway (verificato 2026-12-17; tier 3: official site)
6. Gemini Decision 2 Ties the Top of the Decision Index at 123 ms. NYU Shanghai Research IT Services. pubblicato 2026-12-16. https://rits.shanghai.nyu.edu/ai/gemini-decision-2-ties-the-top-of-the-decision-index-at-123-ms/ (verificato 2026-12-17; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Gemini Decision 2." Versione 60b78aff, 2026-12-17. https://mimirwiki.com/it/wiki/gemini-decision-2
---

Canonical page: [https://mimirwiki.com/it/wiki/gemini-decision-2](https://mimirwiki.com/it/wiki/gemini-decision-2)
