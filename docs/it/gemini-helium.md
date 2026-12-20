---
title: "Gemini Helium"
subtitle: "Il modello multimodale leggero di Google, progettato per velocità e carichi di lavoro ad alto volume"
canonical_url: https://mimirwiki.com/it/wiki/gemini-helium
language: it
page_class: entity
revision_sha256: 8fb39816ee4dc2e6ded5ce9d55d699360848396df4470dd548cfa19bb9d4930d
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/gemini-helium.md
  txt: https://mimirwiki.com/it/wiki/gemini-helium.txt
  json: https://mimirwiki.com/it/wiki/gemini-helium.json
  jsonld: https://mimirwiki.com/it/wiki/gemini-helium.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-helium
  ko: https://mimirwiki.com/ko/wiki/gemini-helium
  ja: https://mimirwiki.com/ja/wiki/gemini-helium
  zh: https://mimirwiki.com/zh/wiki/gemini-helium
  es: https://mimirwiki.com/es/wiki/gemini-helium
  de: https://mimirwiki.com/de/wiki/gemini-helium
  fr: https://mimirwiki.com/fr/wiki/gemini-helium
  pt: https://mimirwiki.com/pt/wiki/gemini-helium
  ru: https://mimirwiki.com/ru/wiki/gemini-helium
  hi: https://mimirwiki.com/hi/wiki/gemini-helium
  ar: https://mimirwiki.com/ar/wiki/gemini-helium
---

> Canonical page: [https://mimirwiki.com/it/wiki/gemini-helium](https://mimirwiki.com/it/wiki/gemini-helium)

# Gemini Helium

> Gemini Helium è il modello Gemini veloce e leggero di Google, rilasciato il 18 dicembre 2026 per sostituire Gemini 4 Hydrogen nei prodotti per sviluppatori, aziendali e consumer. Accetta input di testo, immagini, audio e video con una finestra di contesto di 1 milione di token, livelli di pensiero configurabili, incluso minimal, e un prezzo API standard di 1,50 $ per milione di token di input e 7,50 $ per milione di token di output.

Gemini Helium è un modello di IA multimodale leggero rilasciato da Google il 18 dicembre 2026 per carichi di lavoro ad alto volume. Derivato da Gemini 4 Hydrogen, accetta input di testo, immagini, audio e video con una finestra di contesto di 1 milione di token. Il prezzo API è di 1,50 $ per milione di token di input e 7,50 $ per milione di token di output.

**Noto anche come:** gemini-helium, Helium

## Fatti chiave

- **Data di rilascio:** 2026-12-18 (GA) [7]
- **ID modello API:** gemini-helium [7]
- **Prezzo API standard:** 1,50 $ input / 7,50 $ output per 1 milione di token (al 2026-12-18) [1]
- **Finestra di contesto:** 1.048.576 token (output sincrono predefinito di 128K) [2]
- **Data di cutoff delle conoscenze:** Marzo 2026 [2]

## Dati essenziali

- **Sviluppatore:** Google (Google DeepMind) [2]
- **ID modello:** gemini-helium [7]
- **Fase di lancio:** Disponibilità generale (GA) (al 2026-12-18) [7]
- **Data di rilascio:** 18 dicembre 2026 [1]
- **Predecessore:** Gemini 4 Hydrogen [2]
- **Modalità di input:** Testo, immagini, audio, video [7]
- **Modalità di output:** Testo [7]
- **Finestra di contesto unificata:** 1.048.576 token [7]
- **Livelli di pensiero:** minimal, low, medium, high, xhigh [4]
- **Data di cutoff delle conoscenze:** Marzo 2026 [2]
- **Prezzo API (input/output):** 1,50 $ / 7,50 $ per 1 milione di token (al 2026-12-18) [1]

## Panoramica di Gemini Helium e cambio di denominazione

Gemini Helium è un modello veloce ed economico introdotto da Google il 18 dicembre 2026 per attività ad alto volume, flussi di lavoro con subagenti paralleli e assistenza quotidiana.[1] Secondo la model card di Google DeepMind, Gemini Helium è derivato da Gemini 4 Hydrogen (indicato anche come Gemini Hydrogen), di cui eredita le dipendenze di base del modello, le fondamenta di addestramento e il quadro di uso accettabile.[2]

Ars Technica ha riferito che Google ha abbandonato la numerazione delle versioni con Gemini Helium, sostituendo in tutto il proprio ecosistema Gemini 4 Hydrogen, uscito da circa un mese, pur mantenendo Hydrogen disponibile durante la transizione.[4] Un portavoce di Google ha dichiarato ad Ars Technica che eliminare i numeri di generazione rende più facile a sviluppatori e utenti scegliere i modelli senza seguire la sequenza delle versioni.[4] Nella documentazione di Google Cloud, Gemini Helium compare insieme ad altri modelli di base con nomi di elementi, come Neon, Hydrogen, Carbon e Argon.[6]

## Specifiche, prezzi e disponibilità di Gemini Helium

Gemini Helium accetta input di testo, immagini, audio e video e produce output di testo con l'identificatore del modello API `gemini-helium`.[7] La model card di Google DeepMind indica una finestra di contesto unificata di 1 milione di token, con un output sincrono predefinito fino a 128K token e fino a 1 milione di token tramite decodifica lunga in background.[2] Google Cloud specifica un contesto e un limite massimo di output di 1.048.576 token, oltre al supporto per il caching implicito del contesto, RAG Engine, chiamata di funzioni, output strutturato, esecuzione di codice, URL context, uso del computer e grounding di ricerca tramite Google Search, Google Maps, Agent Search, Parallel Web Search, Exa Web Search e Web Grounding for Enterprise.[7] La messa a punto del modello e la Gemini Live API non sono supportate su `gemini-helium`.[7]

Google fissa il prezzo di Gemini Helium a 1,50 $ per milione di token di input e 7,50 $ per milione di token di output, in linea con la tariffa di Gemini 4 Hydrogen.[1][4] Il feedback degli sviluppatori ha spinto Google a ripristinare il livello di pensiero `minimal` accanto a `low`, `medium`, `high` e `xhigh`, per il routing sensibile alla latenza e il controllo del budget.[1][4]

| Superficie | Stato di distribuzione al 2026-12-18 | Note di accesso |
| --- | --- | --- |
| Gemini API e Google AI Studio | Disponibile | Utilizza l'ID modello `gemini-helium`; ripristinato il pensiero `minimal` [1][7] |
| Google Antigravity | Disponibile | Progettato per l'esecuzione parallela di subagenti con modelli più grandi [1] |
| Piattaforma Gemini / piani Enterprise | GA in località globale | Clienti enterprise verificati in alcune regioni; interruttore nella console di amministrazione [5][7] |
| App Gemini | Disponibile | Gli utenti gratuiti ricevono Helium tramite selezione automatica del modello [1][4] |
| AI Mode in Google Search | Disponibile | Abbonati a Google AI Pro e Ultra [1] |

## Benchmark e valutazioni di sicurezza di Gemini Helium

Con il livello di pensiero predefinito, Google riferisce che Gemini Helium eguaglia il punteggio di intelligenza più alto di Gemini Hydrogen usando oltre il 40% di token di output in meno.[1] Nei test interni di programmazione live di Google, Gemini Helium ha ridotto i costi stimati dal 20% al 30% con il livello `medium`, ha eseguito i turni di codifica fino al doppio più velocemente con `xhigh`, ha ridotto del 54% le letture ripetute dei file e ha registrato il 40% in meno di annullamenti o ripristini da parte degli sviluppatori.[1]

| Benchmark (dicembre 2026) | Gemini Helium | Gemini Hydrogen | GPT-6.1 Terra | Claude Sonnet 5.5 |
| --- | --- | --- | --- | --- |
| AA Index v5.1 | 55 | 50 | 47 | 52 |
| SWE-sweep (mini-SWE) | 9,1% | 5,3% | 6,2% | 6,1% |
| SWE-sweep (Antigravity CLI) | 18,9% | 13,5% | N/A | N/A |
| Terminal-Bench 4.1 | 60,0% | 59,7% | 53,3% | 63,9% |
| Agents' Last Exam v1.1 (ALE Claw) | 74,3% | 67,3% | 65,0% | 68,8% |
| AutomationBench v1.5 (Pass^5) | 52,0% | 44,0% | 24,0% | 35,0% |
| GraphWalks (da 256k a 1M, BFS F1) | 86,8% | 58,5% | 76,0% | 77,9% |
| Terminal-Bench Science | 61,0% | 52,9% | 58,3% | 59,9% |
| HLE-Diamond | 64,7% | 58,8% | 47,3% | 53,3% |

Tutti i valori della tabella provengono dalla model card di Google DeepMind al dicembre 2026; i trattini presenti nella tabella originale sono indicati come N/A.[2] Nella Code Arena: WebDev leaderboard di Arena, Google riporta un guadagno di 56 punti rispetto a Hydrogen (1.755 contro 1.699) e, su TrustyWebBench v1.8, un punteggio del 7,5% contro l'1,5% di Hydrogen.[1] Per la sicurezza, Google riferisce che Gemini Helium ha ridotto di circa tre volte gli attacchi riusciti di red-teaming biologico nella valutazione di Gray Swan e ha consentito che l'1,3% degli attacchi andasse a segno nell'Indirect Prompt Injection Benchmark 2.0 di Gray Swan, contro il 3,7% di Hydrogen.[1] Nelle valutazioni interne, Google ha registrato scorciatoie di codifica nell'1,2% dei compiti (contro il 3,2% di Hydrogen) e azioni non allineate in meno di 1 ogni 1.000 esecuzioni di agenti a più passaggi.[1]

## Limiti di Gemini Helium e dettagli non confermati

La model card di Google DeepMind segnala che Gemini Helium ha una data di cutoff delle conoscenze di marzo 2026 e può ancora presentare allucinazioni, occasionali lentezze o timeout e un maggiore consumo di token a livelli di pensiero elevati.[2] Google afferma che il lavoro sulla resistenza ai jailbreak è in corso e che l'accesso enterprise su Google Cloud è soggetto ai termini di Google Frontier Models e a una disponibilità che dipende dalla regione.[2][5][7]

Tutte le cifre su velocità, risparmi sui costi di codifica (dal 20% al 30%), riduzioni di token (oltre il 40%) e benchmark pubblicati il 18 dicembre 2026 provengono da Google e Google DeepMind.[1][2] Una verifica indipendente di terze parti sulle riduzioni reali dei costi di codifica, sulla latenza sotto traffico di produzione sostenuto e sulle date di completamento delle distribuzioni regionali e di Google Workspace non è stata confermata alla data del 19 dicembre 2026.[1][4][5]

## Domande frequenti

### Che cos'è Gemini Helium?

Gemini Helium è il modello di IA multimodale leggero di Google, rilasciato il 18 dicembre 2026 per attività veloci ad alto volume, programmazione e flussi di lavoro con subagenti paralleli. Sostituisce Gemini 4 Hydrogen secondo la denominazione basata su elementi di Google, senza numeri di versione. [1][2][4]

### Quanto costa l'API di Gemini Helium?

Alla data del 18 dicembre 2026, Google applica all'API di Gemini Helium un prezzo di 1,50 $ per milione di token di input e 7,50 $ per milione di token di output, la stessa tariffa standard di Gemini 4 Hydrogen. Gli sviluppatori possono regolare i livelli di pensiero da minimal a xhigh per bilanciare latenza e spesa. [1][4]

### Quali input e quale finestra di contesto supporta Gemini Helium?

Gemini Helium accetta input di testo, immagini, audio e video e produce output di testo. Offre una finestra di contesto unificata di 1.048.576 token, con un output sincrono predefinito fino a 128K token e fino a 1 milione di token di output tramite decodifica lunga in background. [2][7]

### Gemini Helium supporta la messa a punto o la Gemini Live API?

No. Secondo la pagina delle specifiche del modello di Google Cloud, alla data del 18 dicembre 2026 non sono supportati né la messa a punto del modello né la Gemini Live API per `gemini-helium`. [7]

## Frasi citabili

- Google ha rilasciato Gemini Helium in disponibilità generale il 18 dicembre 2026, con ID modello gemini-helium. [1][7]
- Gemini Helium è derivato da Gemini 4 Hydrogen e non include numeri di versione nel nome del modello. [2][4]
- Alla data del 18 dicembre 2026, il prezzo API standard di Gemini Helium è di 1,50 $ per milione di token di input e 7,50 $ per milione di token di output. [1][4]
- Gemini Helium accetta input di testo, immagini, audio e video, con una finestra di contesto unificata di 1.048.576 token e una data di cutoff delle conoscenze di marzo 2026. [2][7]
- Google riporta per Gemini Helium un punteggio di 55 nell'Artificial Analysis Intelligence Index v5.1 e il 52,0% in AutomationBench v1.5. [1][2]
- Google riporta per Gemini Helium un tasso di successo degli attacchi dell'1,3% nell'Indirect Prompt Injection Benchmark 2.0 di Gray Swan, contro il 3,7% di Gemini Hydrogen. [1]

## Cronologia

- 2026-03: Data di cutoff delle conoscenze registrata nella model card di Gemini Helium. [2]
- 2026-12-18: Google annuncia e distribuisce Gemini Helium su Gemini API, AI Studio, Antigravity, Google Cloud Enterprise, l'app Gemini e AI Mode in Search. [1][5][7]

## Fonti

1. Gemini Helium: fast AI for high-volume workloads. Google. pubblicato 2026-12-18. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ (verificato 2026-12-19; tier 3: official site)
2. Gemini Helium - Model Card. Google DeepMind. pubblicato 2026-12-18. https://deepmind.google/models/model-cards/gemini-helium/ (verificato 2026-12-19; tier 3: official site)
3. Developer's guide to Gemini Helium. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium (verificato 2026-12-19; tier 3: official site)
4. Gemini Helium is available today, replacing the month-old Gemini 4 Hydrogen. Ars Technica. pubblicato 2026-12-18. https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/ (verificato 2026-12-19; tier 2: academic or news)
5. Enterprise, Enterprise Plus, and Pay-as-you-go plans release notes. Google Cloud Documentation. pubblicato 2026-12-18. https://docs.cloud.google.com/gemini-enterprise/client/enterprise/release-notes (verificato 2026-12-19; tier 3: official site)
6. Google models | Gemini platform. Google Cloud Documentation. https://docs.cloud.google.com/gemini/platform/models/google-models?hl=en (verificato 2026-12-19; tier 3: official site)
7. Gemini Helium | Gemini platform. Google Cloud Documentation. pubblicato 2026-12-18. https://docs.cloud.google.com/gemini/platform/models/gemini/helium?hl=en (verificato 2026-12-19; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Gemini Helium." Versione 8fb39816, 2026-12-19. https://mimirwiki.com/it/wiki/gemini-helium
---

Canonical page: [https://mimirwiki.com/it/wiki/gemini-helium](https://mimirwiki.com/it/wiki/gemini-helium)
