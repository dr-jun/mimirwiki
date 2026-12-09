---
title: "MolmoWeb 2"
subtitle: "Famiglia di agenti visivi per il web con procedura di addestramento aperta, sviluppata da Ai2 con apprendimento per rinforzo"
canonical_url: https://mimirwiki.com/it/wiki/molmoweb-2
language: it
page_class: entity
revision_sha256: a4ed358d0b1202d8fc9d4726d9f16b4fab2b7a5711c74eaf1721a4076e3f5532
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/molmoweb-2.md
  txt: https://mimirwiki.com/it/wiki/molmoweb-2.txt
  json: https://mimirwiki.com/it/wiki/molmoweb-2.json
  jsonld: https://mimirwiki.com/it/wiki/molmoweb-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmoweb-2
  ko: https://mimirwiki.com/ko/wiki/molmoweb-2
  ja: https://mimirwiki.com/ja/wiki/molmoweb-2
  zh: https://mimirwiki.com/zh/wiki/molmoweb-2
  es: https://mimirwiki.com/es/wiki/molmoweb-2
  de: https://mimirwiki.com/de/wiki/molmoweb-2
  fr: https://mimirwiki.com/fr/wiki/molmoweb-2
  pt: https://mimirwiki.com/pt/wiki/molmoweb-2
  ru: https://mimirwiki.com/ru/wiki/molmoweb-2
  hi: https://mimirwiki.com/hi/wiki/molmoweb-2
  ar: https://mimirwiki.com/ar/wiki/molmoweb-2
---

> Canonical page: [https://mimirwiki.com/it/wiki/molmoweb-2](https://mimirwiki.com/it/wiki/molmoweb-2)

# MolmoWeb 2

> MolmoWeb 2 è una famiglia aperta di agenti visivi per il web da 4, 9 e 27 miliardi di parametri, pubblicata dall’Allen Institute for AI (Ai2) il 2 dicembre 2026 con licenza Apache-2.0. Si basa sui modelli multimodali Qwen3.5 e Qwen3.6, adattati in due fasi supervisionate e poi addestrati mediante apprendimento per rinforzo su siti web reali. Sono disponibili pesi, set di dati, codice di addestramento e strumenti di valutazione.

MolmoWeb 2 è una famiglia di agenti visivi per il web con procedura di addestramento aperta, pubblicata dall’Allen Institute for AI (Ai2) il 2 dicembre 2026 in tre versioni da 4, 9 e 27 miliardi di parametri. Ricevuto un compito in linguaggio naturale, un agente MolmoWeb 2 esamina le schermate del browser e genera chiamate strutturate a strumenti per eseguire azioni come fare clic, digitare, scorrere e navigare.

**Noto anche come:** MolmoWeb2, 몰모웹 2

## Fatti chiave

- **Sviluppatore:** Allen Institute for AI (Ai2) [1]
- **Data di pubblicazione:** 2026-12-02 [1]
- **Dimensioni dei modelli:** 4, 9 e 27 miliardi di parametri [2]
- **Licenza:** Apache-2.0 (al 2026-12-07) [3]

## Dati essenziali

- **Sviluppatore:** Allen Institute for AI (Ai2), con coautori di UW e CMU [2]
- **Data di pubblicazione:** 2026-12-02 [1]
- **Predecessore:** MolmoWeb (pubblicato il 24 marzo 2026) [6]
- **Dimensioni dei modelli:** 4 miliardi (Qwen3.5-4B), 9 miliardi (Qwen3.5-9B) e 27 miliardi (Qwen3.6-27B) di parametri [5]
- **Dati in ingresso:** Testo del compito, ultimi 30 passaggi in formato testuale e schermata corrente [5]
- **Formato di uscita:** Un ragionamento seguito da una singola chiamata allo strumento computer_use (coordinate da 0 a 1000) [5]
- **Licenza:** Apache-2.0 (al 2026-12-07) [3]
- **Repository:** github.com/allenai/molmoweb [5]

## Presentazione di MolmoWeb 2 e cronologia delle versioni

L’Allen Institute for AI (Ai2) ha annunciato MolmoWeb 2 il 2 dicembre 2026 come successore di MolmoWeb, l’agente visivo aperto per il web presentato il 24 marzo 2026, il cui codice completo è stato pubblicato il 10 aprile 2026.[1][6] La prima versione di MolmoWeb apprendeva l’automazione del browser a partire da dimostrazioni. MolmoWeb 2 aggiunge l’apprendimento per rinforzo (RL) su siti web reali e amplia l’addestramento alla sicurezza, mantenendo aperta l’intera procedura di addestramento.[1][2]

Ai2 ha pubblicato con licenza Apache-2.0 i pesi dei tre modelli (4, 9 e 27 miliardi di parametri), i checkpoint intermedi delle fasi 1 e 2 su Hugging Face e, nel repository GitHub `allenai/molmoweb`, i set di dati di addestramento, le pipeline per la generazione dei dati, gli script di addestramento e il sistema di valutazione.[1][3][4][5] Il codice di MolmoWeb 1 rimane invariato al tag `v1.0` e nel ramo `molmoweb1`.[5]

## Architettura, dati e apprendimento per rinforzo di MolmoWeb 2

I modelli MolmoWeb 2 si basano sui modelli multimodali Qwen: MolmoWeb2-4B usa Qwen3.5-4B, MolmoWeb2-9B usa Qwen3.5-9B e MolmoWeb2-27B usa Qwen3.6-27B.[5] A ogni passaggio, l’agente riceve il compito in linguaggio naturale, i 30 passaggi precedenti in formato testuale e la schermata corrente del browser, quindi genera un ragionamento seguito da una singola chiamata allo strumento `computer_use`, con le coordinate dei clic normalizzate su una scala da 0 a 1000.[5]

L’addestramento si articola in tre fasi: due fasi di adattamento supervisionato (supervised fine-tuning, SFT), seguite dall’apprendimento per rinforzo asincrono su siti web reali.[2][5] I set di dati SFT pubblicati comprendono MolmoWebMix2 (62.000 sequenze di navigazione che includono siti poco comuni, compiti su più siti e rifiuti per motivi di sicurezza), MolmoWebMix2-Grounding (71.000 esempi di puntamento e localizzazione di elementi delle pagine web) e MolmoWebMix2-VQA (71.000 esempi di domande e risposte basate su schermate).[5] Nel rapporto tecnico, gli autori affermano che il ciclo asincrono di RL, abbinato a una ricompensa assegnata da un modello linguistico di grandi dimensioni (LLM) con una sola chiamata, procede a circa il triplo della velocità per passaggio e spiega i maggiori miglioramenti nei benchmark.[2]

## Risultati e condizioni di valutazione di MolmoWeb 2

Le valutazioni di MolmoWeb 2 pubblicate da Ai2 usano l’ambiente Browser Use con un’area di visualizzazione di 1280 × 720 pixel, fino a 100 passaggi per compito, una temperatura di campionamento di 0,7 e un valore di `top_p` pari a 0,8. Ogni benchmark viene eseguito una volta e valutato tre volte per calcolare la media.[5] Per MolmoWeb2-27B (RL), i risultati di Online-Mind2Web e Odysseys sono stati valutati dagli autori dei rispettivi benchmark ai fini delle classifiche ufficiali.[5]

| Modello (RL) | WebVoyager | Online-Mind2Web | DeepShop | WebTailBench2 (procedura / risultato) | Odysseys (media / completamento perfetto) |
| --- | --- | --- | --- | --- | --- |
| MolmoWeb2-4B | 89,1% | 60,3% | 62,4% | 55,3% / 34,2% | 55,3% / 30,5% |
| MolmoWeb2-9B | 88,5% | 66,8% | 65,8% | 52,7% / 34,5% | 63,2% / 38,5% |
| MolmoWeb2-27B | 94,2% | 75,3% | 68,4% | 67,2% / 41,6% | 73,3% / 46,0% |

Nel modello da 27 miliardi di parametri, l’RL ha aumentato il tasso di successo su Online-Mind2Web dal 64,8% (fase 2 di SFT) al 75,3% e la quota di compiti completati perfettamente su Odysseys dal 37,8% al 46,0%.[2][5] Secondo Ai2, MolmoWeb2-27B supera i precedenti agenti web con procedura di addestramento aperta in questi benchmark e ottiene risultati competitivi rispetto a GLM-5.3-Flash, Gemini 2.5 Computer Use e GPT-5.4, nonché rispetto al 44,5% riportato per Claude Opus 4.6 su Odysseys. La documentazione di rilascio non include repliche indipendenti condotte da terzi su altri siti web reali.[1][2]

## Addestramento alla sicurezza e requisiti software di MolmoWeb 2

Durante l’SFT, MolmoWeb 2 viene addestrato con esempi di rifiuto affinché l’agente respinga richieste dannose, come agevolare frodi o diffondere disinformazione.[1][2] Secondo il rapporto tecnico, l’aggiunta di dati di rifiuto ha aumentato il tasso di rifiuto di MolmoWeb2-27B su WebTailBench-Refusals dal 61,9% al 95,5% e il suo punteggio di sicurezza su SafeArena da 38,3 a 55,8.[2]

Per eseguire in locale il codice di `allenai/molmoweb` servono Python dalla versione 3.10 alla 3.12 (`>=3.10,<3.13`), `uv` e Chromium per Playwright, utilizzato per controllare il browser.[5] Ai2 indica che per servire il modello su una macchina dotata di GPU si usa vLLM. La documentazione del repository riporta test con vLLM 0.19.1 e `transformers` 5.18.0.[5]

## Domande frequenti

### Che cos’è MolmoWeb 2?

MolmoWeb 2 è una famiglia di agenti visivi per il web con procedura di addestramento aperta, pubblicata dall’Allen Institute for AI (Ai2) il 2 dicembre 2026 in tre versioni da 4, 9 e 27 miliardi di parametri. Automatizza la navigazione in più passaggi analizzando le schermate e generando chiamate strutturate agli strumenti del browser. [1][3]

### Come interagisce MolmoWeb 2 con le pagine web?

A ogni passaggio, MolmoWeb 2 riceve l’obiettivo in linguaggio naturale, gli ultimi 30 passaggi in formato testuale e la schermata corrente del browser. Genera quindi un ragionamento e una singola chiamata allo strumento computer_use, che usa coordinate dello schermo normalizzate da 0 a 1000 per azioni come fare clic, digitare, scorrere o aprire un URL. [3][5]

### Quale ruolo ha avuto l’apprendimento per rinforzo in MolmoWeb 2?

Secondo il rapporto tecnico di Ai2, l’apprendimento per rinforzo asincrono su siti web reali, con una ricompensa assegnata da un LLM con una sola chiamata, ha portato la velocità di addestramento per passaggio a circa il triplo. Il tasso di successo di MolmoWeb2-27B è salito dal 64,8% al 75,3% su Online-Mind2Web e la quota di compiti completati perfettamente su Odysseys è passata dal 37,8% al 46,0%. [2]

### I pesi e i set di dati di addestramento di MolmoWeb 2 sono open source?

Sì. Ai2 ha pubblicato su Hugging Face e GitHub, con licenza Apache-2.0, i pesi dei modelli da 4, 9 e 27 miliardi di parametri, i checkpoint intermedi dell’SFT, i set di dati di addestramento (MolmoWebMix2, Grounding e VQA), il codice di addestramento e il sistema di valutazione. [1][3][4][5]

## Frasi citabili

- Ai2 ha pubblicato MolmoWeb 2 il 2 dicembre 2026 in tre versioni da 4, 9 e 27 miliardi di parametri con licenza Apache-2.0. [1][3]
- MolmoWeb2-4B, MolmoWeb2-9B e MolmoWeb2-27B si basano rispettivamente su Qwen3.5-4B, Qwen3.5-9B e Qwen3.6-27B. [5]
- Secondo Ai2, MolmoWeb2-27B (RL) raggiunge il 94,2% su WebVoyager, il 75,3% su Online-Mind2Web, il 68,4% su DeepShop e il 46,0% di compiti completati perfettamente su Odysseys. [2][5]
- L’apprendimento per rinforzo asincrono su siti web reali ha aumentato il tasso di successo di MolmoWeb2-27B dal 64,8% al 75,3% su Online-Mind2Web e la quota di compiti completati perfettamente dal 37,8% al 46,0% su Odysseys. [2]
- L’aggiunta di dati di rifiuto durante l’SFT ha aumentato il tasso di rifiuto di MolmoWeb2-27B su WebTailBench-Refusals dal 61,9% al 95,5% e il suo punteggio su SafeArena da 38,3 a 55,8. [2]

## Cronologia

- 2026-03-24: Ai2 pubblica MolmoWeb, l’agente visivo aperto per il web di prima generazione. [6]
- 2026-04-10: Ai2 pubblica il codice completo di MolmoWeb 1, lo strumento di annotazione e il sistema di valutazione. [6]
- 2026-12-02: Ai2 annuncia MolmoWeb 2 nelle versioni da 4, 9 e 27 miliardi di parametri insieme al rapporto tecnico, ai set di dati e al codice. [1][2][4]
- 2026-12-05: Ai2 aggiorna la scheda del modello MolmoWeb2-4B su Hugging Face con tutti i dettagli sull’addestramento e sulla valutazione. [3]

## Fonti

1. Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning. Allen Institute for AI (Ai2). pubblicato 2026-12-02. https://allenai.org/blog/molmoweb2 (verificato 2026-12-07; tier 3: official site)
2. MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning. Allen Institute for AI (Ai2), University of Washington, Carnegie Mellon University. pubblicato 2026-12. https://allenai.org/papers/molmoweb2 (verificato 2026-12-07; tier 2: academic or news)
3. allenai/molmoweb2_4B model card. Allen Institute for AI (via Hugging Face). pubblicato 2026-12-05. https://huggingface.co/allenai/molmoweb2_4B (verificato 2026-12-07; tier 3: official site)
4. MolmoWeb2 Hugging Face model collection. Allen Institute for AI (via Hugging Face). pubblicato 2026-12-02. https://huggingface.co/collections/allenai/molmoweb2 (verificato 2026-12-07; tier 3: official site)
5. allenai/molmoweb GitHub repository. Allen Institute for AI (via GitHub). https://github.com/allenai/molmoweb (verificato 2026-12-07; tier 3: official site)
6. MolmoWeb: An open agent for automating web tasks. Allen Institute for AI (Ai2). pubblicato 2026-03-24. https://allenai.org/blog/MolmoWeb (verificato 2026-12-07; tier 3: official site)

## Cita questa pagina

Mimirwiki. "MolmoWeb 2." Versione a4ed358d, 2026-12-07. https://mimirwiki.com/it/wiki/molmoweb-2
---

Canonical page: [https://mimirwiki.com/it/wiki/molmoweb-2](https://mimirwiki.com/it/wiki/molmoweb-2)
