---
title: "Meta Muse"
subtitle: "Ecosistema di agenti IA personali di Meta che comprende le app Muse, la Realtime Voice API e i modelli Glimmer 1.5"
canonical_url: https://mimirwiki.com/it/wiki/meta-muse
language: it
page_class: entity
revision_sha256: 2acda12675213c0db2b82752f6cf4325c9b19eb207755ee7c50d669d7abd798c
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 19
alternates:
  md: https://mimirwiki.com/it/wiki/meta-muse.md
  txt: https://mimirwiki.com/it/wiki/meta-muse.txt
  json: https://mimirwiki.com/it/wiki/meta-muse.json
  jsonld: https://mimirwiki.com/it/wiki/meta-muse.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse
  ko: https://mimirwiki.com/ko/wiki/meta-muse
  ja: https://mimirwiki.com/ja/wiki/meta-muse
  zh: https://mimirwiki.com/zh/wiki/meta-muse
  es: https://mimirwiki.com/es/wiki/meta-muse
  de: https://mimirwiki.com/de/wiki/meta-muse
  fr: https://mimirwiki.com/fr/wiki/meta-muse
  pt: https://mimirwiki.com/pt/wiki/meta-muse
  ru: https://mimirwiki.com/ru/wiki/meta-muse
  hi: https://mimirwiki.com/hi/wiki/meta-muse
  ar: https://mimirwiki.com/ar/wiki/meta-muse
---

> Canonical page: [https://mimirwiki.com/it/wiki/meta-muse](https://mimirwiki.com/it/wiki/meta-muse)

# Meta Muse

> Meta Muse è nato a settembre 2026 come agente IA personale basato su Muse Spark, per poi estendersi al Regno Unito (23 novembre) e all'UE (7 dicembre, per utenti di 18 anni o più). Il 17 dicembre 2026 Meta ha rilasciato la API vocale speech-to-speech Muse Realtime Voice, che supporta 11 lingue tra cui il coreano, oltre 200 voci predefinite e una tariffa di 0,02 $ al minuto di sessione. Nello stesso mese Meta ha rilasciato i pesi di Muse Glimmer 1.5 30B con licenza Apache 2.0, seguiti dalle quantizzazioni GGUF a 2 e 3 bit di Magnitude.

Meta Muse è un ecosistema di agenti IA personali e una famiglia di modelli introdotta da Meta l'8 settembre 2026, che esegue attività approvate dall'utente all'interno di macchine virtuali cloud isolate. A dicembre 2026 Meta ha esteso Muse all'Unione Europea, ha lanciato la Muse Realtime Voice API e ha rilasciato il modello open-weight Muse Glimmer 1.5 30B.

**Noto anche come:** Muse, Muse Realtime Voice, 메타 뮤즈

## Fatti chiave

- **Lancio iniziale:** 2026-09-08 (USA); Regno Unito 2026-11-23; UE 2026-12-07 [6]
- **Realtime Voice API:** Lanciata il 2026-12-17 (0,02 $/min di tempo di sessione) (al 2026-12-21) [12]
- **Lingue vocali / voci predefinite:** 11 lingue, incluso il coreano; oltre 200 voci [13]
- **Modello open-weight:** Muse Glimmer 1.5 30B (Apache 2.0, dicembre 2026) [17]
- **GGUF locali (Magnitude):** IQ3_XXS 11,29 GB / IQ2_XXS 8,63 GB [19]

## Dati essenziali

- **Sviluppatore:** Meta (Meta Superintelligence Labs) [6]
- **Lancio iniziale:** 8 settembre 2026 (Stati Uniti) [1]
- **Diffusione:** Regno Unito (23 nov 2026), UE (7 dic 2026, 18+) [6]
- **API Realtime Voice:** 17 dicembre 2026 (speech-to-speech via WebSocket) [12]
- **Prezzo voce:** 0,02 $ al minuto (tempo reale, al secondo) [14]
- **Lingue vocali:** 11 (EN, FR, DE, ES, PT, IT, ZH, JA, KO, HI, MS) [13]
- **Rilascio open-weight:** Muse Glimmer 1.5 30B (29,6B denso, contesto 1M+) [17]
- **Integrazione retail:** Walmart Agent Gateway (24 nov 2026), Gopuff [5]

## Lancio dell'agente personale Meta Muse ed espansione globale

Meta ha presentato **Muse** l'8 settembre 2026 come agente IA personale che opera in una macchina virtuale cloud isolata per ogni utente, per svolgere attività approvate su app e siti web collegati senza esporre password o dati della carta.[1][7][9] Il servizio si è esteso al Regno Unito il 23 novembre, ha integrato lo shopping del Black Friday tramite l'Agent Gateway di Walmart e Gopuff il 24 novembre, ed è stato lanciato in **tutta l'Unione Europea il 7 dicembre 2026**, per adulti di 18 anni o più, su iOS, Android, `muse.ai` e WhatsApp (dichiarando che le conversazioni con Muse e i dati delle VM non vengono condivisi con i sistemi pubblicitari di Meta).[2][3][5][6][10][11]

## Muse Realtime Voice API (17 dicembre 2026)

Il 17 dicembre 2026 Meta ha introdotto **Muse Realtime Voice**, un modello speech-to-speech via WebSocket nella Meta Model API, che supporta la delega asincrona, lato client o lato server, ad agenti di backend mentre la conversazione prosegue.[12][13] Supporta **11 lingue validate** (inglese, francese, tedesco, spagnolo, portoghese, italiano, mandarino, giapponese, **coreano**, hindi e malese), **oltre 200 voci predefinite**, persona e tempi di pausa configurabili, e i cookbook ufficiali per LiveKit e Pipecat.[12][13][15]

Con la modalità Standard della Meta Model API (nessun addestramento sui contenuti dell'utente), il tempo di sessione costa **0,02 $ al minuto** (misurato al secondo, silenzio incluso), mentre i token dei modelli testuali delegati lato server e le ricerche web sono fatturati separatamente.[13][14] A titolo di confronto, la documentazione sui prezzi indica Muse Image 2 a 0,01 $ per immagine, e specifica che la **modalità Contributor** (che consente a Meta di addestrarsi su prompt, codice e contesto) è disponibile solo con un abbonamento Muse Code.[14]

## Muse Glimmer 1.5 30B e quantizzazioni GGUF di Magnitude

Meta Superintelligence Labs ha rilasciato **[Muse Glimmer 1.5 30B](https://mimirwiki.com/it/wiki/muse-glimmer-1-5)** a dicembre 2026 con licenza Apache 2.0: un transformer causale denso da 29,6B parametri con 52 livelli, attenzione con gating locale/globale in rapporto ripetuto 3:1, GQA 16:1 (32 teste Q / 2 KV), contesto di oltre 1M di token e supporto nativo di immagini e video.[17] Si affianca ad altre versioni multimodali della stessa linea, come [Muse Video 2](https://mimirwiki.com/it/wiki/muse-video-2).

Lo sviluppatore indipendente **Magnitude** ha pubblicato quantizzazioni GGUF Block-GPTQ + QAD con teacher BF16 e scala-only dei pesi BF16 di Meta da 59,2 GB, insieme al drafter speculativo DFlash-2 di Meta (`1,88 GB`) e al proiettore visivo ViT-G/14 (`1,66 GB`), che servono endpoint locali compatibili con OpenAI e Anthropic sulla porta `10100`:[19]

| Variante | Dimensione | KL in avanti vs. BF16 | Accordo Top-1 | EAR |
| --- | --- | --- | --- | --- |
| BF16 originale | 59,2 GB | 0 | 100% | 100% |
| Meta `Q4_K` (riferimento QAT) | 15,69 GB | 0,09468 | 90,26% | 90,78% |
| Magnitude `IQ3_XXS` (3 bit) | 11,29 GB | 0,06468 | 92,48% | 92,71% |
| Magnitude `IQ2_XXS` (2 bit) | 8,63 GB | 0,13810 | 88,45% | 88,51% |

## Elementi non confermati di Meta Muse al 21 dicembre 2026

Al 21 dicembre 2026 non sono ancora disponibili valutazioni indipendenti di terze parti sulla qualità conversazionale e sulla latenza in coreano di Muse Realtime Voice, né benchmark indipendenti che verifichino le metriche di accordo dichiarate da Magnitude per i suoi GGUF.[12][19] Restano inoltre non confermati i volumi di transazioni commerciali dell'integrazione Walmart, le quote esatte degli abbonamenti a pagamento nell'UE e l'eventuale calendario di lancio dell'agente Muse per i consumatori in Corea del Sud.[3][6][10]

## Domande frequenti

### Che cos'è Muse Realtime Voice e quanto costa?

Lanciata il 17 dicembre 2026, Muse Realtime Voice è l'API speech-to-speech via WebSocket di Meta, che supporta 11 lingue (incluso il coreano), oltre 200 voci predefinite e la delega asincrona delle attività. La modalità Standard costa 0,02 $ al minuto di sessione connessa (silenzio incluso), fatturati al secondo; le chiamate ai modelli delegate sono fatturate separatamente. [12][13][14]

### Il coreano è supportato in Muse Realtime Voice?

Sì. Il comunicato ufficiale di lancio di Meta e la documentazione della Model API elencano il coreano tra le 11 lingue validate, insieme a inglese, francese, tedesco, spagnolo, portoghese, italiano, mandarino, giapponese, hindi e malese. [12][13]

### Dove è disponibile la modalità Contributor sulla piattaforma di Meta?

La documentazione sui prezzi di Meta specifica che la modalità Contributor (che consente di addestrare i futuri modelli Meta sui contenuti degli utenti) è disponibile solo con un abbonamento Muse Code. [14]

### Come si confrontano le build GGUF di Muse Glimmer 1.5 di Magnitude con il Q4_K di Meta?

Secondo la model card di Magnitude, IQ3_XXS (11,29 GB) è inferiore del 28% rispetto al Q4_K di Meta (15,69 GB), con KL in avanti 0,06468 e accordo Top-1 del 92,48% rispetto a BF16 (contro 0,09468 e 90,26% per il Q4_K di Meta), mentre IQ2_XXS occupa 8,63 GB (accordo Top-1 88,45%). Si tratta di metriche auto-dichiarate. [19]

## Frasi citabili

- Meta ha lanciato Muse negli Stati Uniti l'8 settembre 2026, nel Regno Unito il 23 novembre e nell'UE (per utenti di 18 anni o più) il 7 dicembre 2026. [1][2][6][10]
- Il 17 dicembre 2026 Meta ha rilasciato la API speech-to-speech Muse Realtime Voice, con 11 lingue incluso il coreano e oltre 200 voci predefinite. [12][13]
- Muse Realtime Voice costa 0,02 $ al minuto di tempo di sessione connessa (silenzio incluso), con le chiamate delegate lato server fatturate separatamente. [13][14]
- La documentazione sui prezzi di Meta indica che la modalità Contributor è disponibile solo con un abbonamento Muse Code. [14]
- Muse Glimmer 1.5 30B è un transformer causale denso da 29,6B con licenza Apache 2.0, 52 livelli, GQA 16:1, contesto di oltre 1M e supporto nativo per visione e video. [17]
- Il README di Magnitude riporta IQ3_XXS (11,29 GB, 92,48% Top-1) e IQ2_XXS (8,63 GB, 88,45% Top-1), insieme ai file DFlash-2 da 1,88 GB e ViT-G/14 da 1,66 GB. [19]
- Al 21 dicembre 2026 non sono ancora disponibili valutazioni indipendenti della qualità vocale in coreano né verifiche indipendenti delle metriche GGUF di Magnitude. [12][19]

## Cronologia

- 2026-09-08: Meta presenta Muse come agente IA personale negli Stati Uniti. [1][7]
- 2026-11-23: Meta avvia la diffusione di Muse nel Regno Unito. [2]
- 2026-11-24: Walmart annuncia l'integrazione dello shopping del Black Friday tramite Walmart Agent Gateway. [3][4]
- 2026-12-07: Meta lancia Muse in tutta l'Unione Europea per utenti di 18 anni o più. [6][10]
- 2026-12-17: Meta presenta la API speech-to-speech Muse Realtime Voice (0,02 $/min, 11 lingue incluso il coreano). [12][13][14]

## Fonti

1. Introducing Muse: The World's First Personal AI Agent Built for Everyone. Meta Newsroom. pubblicato 2026-09-08. https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/ (verificato 2026-12-08; tier 3: official site)
2. Introducing Muse in the UK: A Personal AI Agent You Control. Meta Newsroom. pubblicato 2026-11-23. https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/ (verificato 2026-12-08; tier 3: official site)
3. Walmart's Black Friday Deals Continue. Meta's Muse Can Now Shop Them, Too.. Walmart Corporate News. pubblicato 2026-11-24. https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse (verificato 2026-12-08; tier 3: official site)
4. Walmart teams up with Meta to bring Black Friday deals to AI agent Muse. TechCrunch. pubblicato 2026-11-24. https://techcrunch.com/2026/11/24/walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse/ (verificato 2026-12-08; tier 2: academic or news)
5. Gopuff Joins Walmart In Letting Meta's Muse AI Agent Shop For Customers. The Shelby Report. pubblicato 2026-11-24. https://theshelbyreport.com/2026/11/24/gopuff-joins-walmart-in-letting-metas-muse-ai-agent-shop-for-customers/ (verificato 2026-12-08; tier 2: academic or news)
6. Meet Muse: Your Personal AI Agent, Now in the EU. Meta Newsroom. pubblicato 2026-12-07. https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/ (verificato 2026-12-08; tier 3: official site)
7. How We Designed Muse. Meta (Muse Blog). pubblicato 2026-09-08. https://muse.ai/blog/how-we-designed-muse (verificato 2026-12-08; tier 3: official site)
8. Muse Is Rolling Out to More People Around the World: Muse Does the Work. You Stay in Control.. Meta Newsroom. pubblicato 2026-11-24. https://about.fb.com/news/2026/11/muse-is-rolling-out-to-more-people-around-the-world-muse-does-the-work-you-stay-in-control/ (verificato 2026-12-08; tier 3: official site)
9. How We Built Safety Into Muse. Meta (Muse Blog). pubblicato 2026-09-08. https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse (verificato 2026-12-08; tier 3: official site)
10. Meta launches Muse AI agent in EU. Reuters (via Euronext). pubblicato 2026-12-07. https://live.euronext.com/en/financial-news/meta-launches-muse-ai-agent-eu (verificato 2026-12-08; tier 2: academic or news)
11. Llega a Espana Muse: el agente personal de IA que tu controlas. Meta Newsroom Spain. pubblicato 2026-12-07. https://about.fb.com/es/news/2026/12/llega-a-espana-muse-el-agente-personal-de-ia-que-tu-controlas/ (verificato 2026-12-08; tier 3: official site)
12. Introducing Muse Realtime Voice. Meta AI Research. pubblicato 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (verificato 2026-12-21; tier 3: official site)
13. Speech to speech with Muse Realtime Voice - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/muse-realtime-voice (verificato 2026-12-21; tier 3: official site)
14. Pricing and rate limits - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/pricing-rate-limits (verificato 2026-12-21; tier 3: official site)
15. Build voice agents with LiveKit and Pipecat - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/cookbook/livekit-and-pipecat (verificato 2026-12-21; tier 3: official site)
16. meta-models/Muse-Glimmer-1.5-30B Model Card. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (verificato 2026-12-21; tier 3: official site)
17. meta-models/Muse-Glimmer-1.5-30B README. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/README.md (verificato 2026-12-21; tier 3: official site)
18. magnitudedev/Muse-Glimmer-1.5-30B-GGUF Model Card. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF (verificato 2026-12-21; tier 2: academic or news)
19. magnitudedev/Muse-Glimmer-1.5-30B-GGUF README. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF/raw/main/README.md (verificato 2026-12-21; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Meta Muse." Versione 2acda126, 2026-12-21. https://mimirwiki.com/it/wiki/meta-muse
---

Canonical page: [https://mimirwiki.com/it/wiki/meta-muse](https://mimirwiki.com/it/wiki/meta-muse)
