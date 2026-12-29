---
title: "DiscoverPhysics"
subtitle: "Il test che chiede ai modelli di IA di scoprire le leggi di mondi inventati"
canonical_url: https://mimirwiki.com/it/wiki/discoverphysics-benchmark
language: it
page_class: entity
revision_sha256: 40b3e9e7bb3bf5bf86b309ec9f6d8a200da12e736788c3acf4bfc1c260d63344
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/discoverphysics-benchmark.md
  txt: https://mimirwiki.com/it/wiki/discoverphysics-benchmark.txt
  json: https://mimirwiki.com/it/wiki/discoverphysics-benchmark.json
  jsonld: https://mimirwiki.com/it/wiki/discoverphysics-benchmark.jsonld
translations:
  en: https://mimirwiki.com/wiki/discoverphysics-benchmark
  ko: https://mimirwiki.com/ko/wiki/discoverphysics-benchmark
  ja: https://mimirwiki.com/ja/wiki/discoverphysics-benchmark
  zh: https://mimirwiki.com/zh/wiki/discoverphysics-benchmark
  es: https://mimirwiki.com/es/wiki/discoverphysics-benchmark
  de: https://mimirwiki.com/de/wiki/discoverphysics-benchmark
  fr: https://mimirwiki.com/fr/wiki/discoverphysics-benchmark
  pt: https://mimirwiki.com/pt/wiki/discoverphysics-benchmark
  ru: https://mimirwiki.com/ru/wiki/discoverphysics-benchmark
  hi: https://mimirwiki.com/hi/wiki/discoverphysics-benchmark
  ar: https://mimirwiki.com/ar/wiki/discoverphysics-benchmark
---

> Canonical page: [https://mimirwiki.com/it/wiki/discoverphysics-benchmark](https://mimirwiki.com/it/wiki/discoverphysics-benchmark)

# DiscoverPhysics

> DiscoverPhysics è un test che chiede ai modelli di IA di trovare le leggi nascoste di 22 mondi inventati eseguendo esperimenti. Nella classifica del 7 novembre 2026, Claude Fable 5 e Claude Opus 5.5 condividono il primo posto, superando ciascuno il 72,7% dei mondi entro cinque tentativi. Seguono Claude Sonnet 5.5 con il 59,1%, Claude Opus 4.7 con il 50,0%, GPT-5.5 con il 36,4% e GLM-5.2 con il 27,3%. Anche i modelli migliori falliscono nei mondi che nascondono elementi, come particelle invisibili o dimensioni extra.

DiscoverPhysics è un test per modelli di intelligenza artificiale (IA). Ogni modello esegue esperimenti in un mondo generato al computer la cui fisica differisce dalla nostra, e deve ricavarne la legge nascosta. I ricercatori lo hanno pubblicato nel maggio 2026 per verificare se l'IA ragioni su situazioni nuove o si limiti a ripetere ciò che ha appreso.

**Noto anche come:** Benchmark DiscoverPhysics, Classifica DiscoverPhysics, Benchmark per la scoperta della fisica tramite IA, arXiv:2605.26087

## Fatti chiave

- **Mondi simulati:** 22 (11 pubblici, 11 privati) (al 2026-12-28) [2]
- **Miglior risultato entro cinque tentativi:** 72,7%: Claude Fable 5 e Claude Opus 5.5 (al 2026-11-07) [3]
- **Miglior risultato al primo tentativo:** 57,5%: Claude Fable 5 (al 2026-11-07) [3]
- **Soglia di superamento:** Errore di previsione inferiore a 0,1 e punteggio di spiegazione di almeno 0,9 (al 2026-12-28) [2]
- **Articolo:** arXiv 2605.26087, pubblicato per la prima volta il 25 maggio 2026, rivisto il 10 dicembre 2026 (al 2026-12-28) [1]
- **Licenza:** MIT (codice e sito della classifica) (al 2026-12-28) [3]

## Dati essenziali

- **Nome:** DiscoverPhysics [1]
- **Tipo:** Benchmark per modelli di IA [1]
- **Autori:** Matt L. Wiemann, Lindsay M. Smith, Peter Melchior, Siddharth Mishra-Sharma, Andrew Gordon Wilson, Pavel Izmailov, Carolina Cuesta-Lázaro [1]
- **Prima pubblicazione:** 25 maggio 2026 (arXiv) [1]
- **Ultima revisione dell'articolo:** 10 dicembre 2026 (versione 3) [1]
- **Aggiornamento della classifica:** 7 novembre 2026, 16 modelli [3]
- **Mondi:** 22 (11 pubblici, 11 privati) [2]
- **Cicli di esperimenti:** Fino a 16 [2]
- **Soglia di superamento:** Errore di previsione inferiore a 0,1 e punteggio di spiegazione di almeno 0,9 [2]
- **Licenza:** Licenza MIT (codice del benchmark e sito della classifica) [3]

## Che cos'è DiscoverPhysics

DiscoverPhysics è un test per modelli linguistici di grandi dimensioni (large language models), i sistemi di IA alla base dei chatbot.[1] Questi modelli ottengono già buoni risultati nelle domande di fisica, ed è difficile stabilire se ragionino o si limitino a richiamare alla memoria ciò che hanno imparato.[1] DiscoverPhysics utilizza 22 mondi generati al computer la cui fisica è diversa dalla nostra, in modo che una legge memorizzata dai libri di testo non fornisca la risposta.[1][2]

Sette ricercatori hanno scritto l'articolo, apparso su arXiv il 25 maggio 2026.[1][5] La pagina di arXiv lo inserisce nella sezione Valutazioni e Dataset (Evaluations and Datasets) di NeurIPS 2026, una conferenza di ricerca sull'IA.[1] Undici mondi sono pubblici, mentre altri undici restano privati per preservare la validità del test.[2] Ecco alcuni esempi dei mondi pubblici:

| Mondo | Cosa cambia |
| --- | --- |
| gravità (gravity) | Una semplice attrazione in un mondo piatto e bidimensionale[2] |
| yukawa | Un'attrazione che si attenua molto rapidamente con la distanza[2] |
| materia oscura (dark matter) | Particelle invisibili che esercitano anch'esse un'attrazione[2] |
| tre specie (three species) | Tre tipi nascosti di particelle, uno dei quali esercita una repulsione[2] |
| hubble | Una spinta aggiuntiva verso l'esterno che dipende dalla posizione[2][4] |
| etere (ether) | Una deriva aggiuntiva in una direzione[2][4] |
| oscillatore (oscillator) | Un'attrazione che si trasforma in repulsione e viceversa nel corso del tempo[2][4] |

## Come funziona il test

Il modello di IA deve pianificare autonomamente i propri esperimenti, senza conoscere il nome o la legge del mondo.[2][3] Una prova si svolge così: 1. Il modello sceglie la posizione iniziale delle particelle e la velocità con cui si muovono.[2] 2. Un simulatore restituisce le traiettorie delle particelle, con l'aggiunta di un rumore del 5%.[2] 3. Il modello studia il risultato e pianifica l'esperimento successivo. Ha a disposizione fino a 16 cicli.[2] 4. Il modello invia una spiegazione scritta e il codice Python corrispondente alla legge trovata.[2]

Due verifiche determinano l'esito. Il codice deve prevedere le traiettorie di nuove particelle con un errore inferiore a 0,1.[2][3] La spiegazione scritta deve ottenere un punteggio di almeno 0,9 su 1.[2][3] Un altro modello di IA, Claude Opus 4.6, assegna questo punteggio seguendo una guida di valutazione redatta da esperti.[2] Un mondo è considerato superato solo quando entrambe le condizioni sono soddisfatte.[2][3]

La classifica mostra la percentuale di mondi superati al primo tentativo (pass@1) ed entro cinque tentativi (pass@5).[3]

## Punteggi di 16 modelli di IA

Il 7 novembre 2026 la classifica ufficiale elencava 16 modelli, e la tabella seguente ne riporta i dati.[3] In base al calcolo, il 72,7% equivale a 16 dei 22 mondi. Il punteggio di spiegazione è una media compresa tra 0 e 1.[3]

| Modello | Superati al primo tentativo (%) | Superati entro cinque tentativi (%) | Punteggio di spiegazione |
| --- | --- | --- | --- |
| Claude Fable 5 | 57,5 | 72,7 | 0,83 |
| Claude Opus 5.5 | 48,6 | 72,7 | 0,78 |
| Claude Sonnet 5.5 | 35,1 | 59,1 | 0,74 |
| Claude Opus 4.7 | 26,4 | 50,0 | 0,61 |
| GPT-5.5 | 21,7 | 36,4 | 0,59 |
| GLM-5.2 | 16,5 | 27,3 | 0,62 |
| Claude Opus 4.8 | 14,7 | 27,3 | 0,58 |
| Qwen3.5-397B-A17B | 4,5 | 9,1 | 0,33 |
| Kimi-K2.5 | 2,6 | 9,1 | 0,29 |
| Claude Sonnet 4.6 | 1,8 | 9,1 | 0,27 |
| GPT-5.4 | 0,9 | 4,5 | 0,29 |
| Qwen3-235B-A22B | 0,9 | 4,5 | 0,23 |
| Claude Haiku 4.5 | 0,0 | 0,0 | 0,23 |
| gpt-oss-120b | 0,0 | 0,0 | 0,22 |
| gpt-oss-20b | 0,0 | 0,0 | 0,14 |
| Llama 3.3 70B | 0,0 | 0,0 | 0,10 |

La tabella principale dell'articolo, rivista il 10 dicembre 2026, comprende 13 modelli.[2] GLM-5.2, gpt-oss e Llama 3.3 figurano tra i modelli aperti, i cui file possono essere scaricati da chiunque.[2] Gli autori hanno riscontrato che i modelli aperti restano nettamente indietro rispetto a quelli commerciali.[1] GPT-5.5 e Claude Opus 4.7 sono stati eseguiti con le impostazioni predefinite, pertanto impostazioni più elevate potrebbero migliorarne i punteggi.[2]

## Dove falliscono i modelli di IA

Anche i modelli migliori falliscono nei mondi che nascondono qualcosa.[1] La classifica mostra con quanta efficacia Claude Fable 5, il modello con il punteggio medio di spiegazione più alto, ha spiegato ciascun mondo pubblico.[3]

| Mondo | Punteggio di spiegazione di Claude Fable 5 |
| --- | --- |
| gravità (gravity) | 1,00[3] |
| yukawa (attrazione che si attenua rapidamente) | 1,00[3] |
| hubble (spinta verso l'esterno) | 1,00[3] |
| coulomb | 0,98[3] |
| tre specie (three species) | 0,94[3] |
| oscillatore (oscillator) | 0,92[3] |
| etere (ether) | 0,90[3] |
| cerchio (circle) | 0,70[3] |
| materia oscura (dark matter, particelle invisibili) | 0,56[3] |
| dimensioni extra (extra dimensions) | 0,50[3] |
| frazionario (fractional, variazione insolita con la distanza) | 0,48[3] |

Una buona previsione non è sempre accompagnata da una buona spiegazione.[1] GPT-5.5 ha registrato uno degli errori di previsione più bassi, ma di solito non ha ottenuto i punteggi di spiegazione più elevati.[2] Gli autori interpretano questo fenomeno come un adattamento ai dati senza una piena comprensione.[2]

## Limiti del test e come provarlo

Gli autori indicano i seguenti limiti di DiscoverPhysics:[2] - I mondi sono piccoli, contengono poche particelle e sono stati progettati da esseri umani.[2] - Le soglie di superamento di 0,1 e 0,9 sono in parte arbitrarie.[2] - Un addestramento che aumenti il punteggio potrebbe non favorire la scoperta scientifica in generale.[2]

Anche la valutazione delle spiegazioni è affidata a un modello di IA. Gli autori hanno fatto rivalutare tutte le 1.481 spiegazioni archiviate da altri tre modelli di IA e la graduatoria è rimasta quasi invariata.[2] Claude Fable 5 si è classificato primo con ciascun giudice.[2] In una verifica su scala ridotta, un esperto umano ha assegnato punteggi leggermente inferiori rispetto ai giudici di IA.[2]

Il codice è disponibile su GitHub con licenza MIT e funziona in Python.[4] La raccolta completa con i mondi privati è disponibile su richiesta.[2][3] Un test precedente, NewtonBench, comprende 324 compiti in 12 ambiti della fisica e modifica leggi note.[2][6] Secondo gli autori di DiscoverPhysics, NewtonBench mantiene la forma generale di tali leggi.[2]

## Domande frequenti

### Che cos'è DiscoverPhysics?

DiscoverPhysics è un test per modelli di IA pubblicato nel maggio 2026. Un modello esegue esperimenti in un mondo generato al computer e deve ricavarne la legge del moto nascosta. Le leggi differiscono dalla fisica reale, quindi il modello non può semplicemente richiamare una risposta da un libro di testo. [1][2]

### Quale modello di IA ottiene i risultati migliori su DiscoverPhysics?

Claude Fable 5 e Claude Opus 5.5 condividono il primo posto nella classifica di DiscoverPhysics del 7 novembre 2026. Ciascuno supera il 72,7% dei mondi entro cinque tentativi. Con un singolo tentativo, Claude Fable 5 ne supera il 57,5% e Claude Opus 5.5 il 48,6%. [3]

### Quanti mondi ci sono in DiscoverPhysics?

DiscoverPhysics comprende 22 mondi. Undici sono pubblici, come gravità, materia oscura e dimensioni extra. Gli altri undici sono privati per mantenere valido il test. [2][3]

### Come viene calcolato il punteggio in DiscoverPhysics?

DiscoverPhysics utilizza due verifiche. Il codice del modello deve prevedere le traiettorie di nuove particelle con un errore inferiore a 0,1. La spiegazione scritta deve ottenere almeno 0,9 su 1 da parte di un giudice di IA che segue una guida redatta da esperti. [2][3]

### In cosa sbagliano i modelli di IA su DiscoverPhysics?

I modelli di IA falliscono più spesso nei mondi di DiscoverPhysics che nascondono qualcosa, come particelle invisibili e dimensioni extra. Inoltre, alcuni modelli prevedono bene il moto ma spiegano male la legge. [1][2][3]

### DiscoverPhysics è open source?

Sì. Il codice di DiscoverPhysics e gli 11 mondi pubblici sono disponibili su GitHub con licenza MIT. Gli 11 mondi privati non sono pubblici, ma i ricercatori possono richiedere l'accesso alla raccolta completa. [2][3][4]

## Frasi citabili

- DiscoverPhysics è un test per modelli di IA composto da 22 mondi simulati (11 pubblici, 11 privati). Il relativo articolo è stato pubblicato su arXiv il 25 maggio 2026. [1][2]
- Nella classifica di DiscoverPhysics del 7 novembre 2026, Claude Fable 5 e Claude Opus 5.5 condividono il primo posto, superando ciascuno il 72,7% dei mondi entro cinque tentativi. [3]
- Un modello supera un mondo di DiscoverPhysics solo quando il suo errore di previsione è inferiore a 0,1 e il suo punteggio di spiegazione è pari ad almeno 0,9. [2][3]
- Su DiscoverPhysics, Claude Fable 5 ha ottenuto 1,00 nella spiegazione della gravità, 0,56 per la materia oscura, 0,50 per le dimensioni extra e 0,48 per il mondo frazionario. [3]
- Gli autori di DiscoverPhysics hanno riscontrato che una buona previsione non garantisce una buona spiegazione. [1][2]
- GLM-5.2 è il miglior modello aperto nella classifica di DiscoverPhysics del 7 novembre 2026, superando il 27,3% dei mondi entro cinque tentativi. [1][3]
- Il codice e il sito della classifica di DiscoverPhysics utilizzano la licenza MIT, mentre gli 11 mondi privati sono disponibili solo su richiesta. [2][3][4]

## Cronologia

- 2025-10-08: NewtonBench, un test precedente per valutare se l'IA sia in grado di trovare leggi fisiche, viene pubblicato su arXiv. [6]
- 2026-05-25: La prima versione dell'articolo su DiscoverPhysics viene pubblicata su arXiv. [1]
- 2026-11-07: La classifica viene aggiornata e comprende 16 modelli. [3]
- 2026-12-10: La terza versione dell'articolo riporta i risultati di 13 modelli nella sua tabella principale. [1][2]

## Fonti

1. [2605.26087] DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. arXiv. pubblicato 2026-05-25. https://arxiv.org/abs/2605.26087 (verificato 2026-12-28; tier 2: academic or news)
2. DiscoverPhysics: Benchmarking LLMs for out-of-the-box scientific thinking. arXiv. pubblicato 2026-12-10. https://arxiv.org/html/2605.26087v3 (verificato 2026-12-28; tier 2: academic or news)
3. DiscoverPhysics - Benchmarking LLMs for scientific discovery. DiscoverPhysics Leaderboard. pubblicato 2026-11-07. https://sampsonml.github.io/DiscoverPhysicsLeaderboard/ (verificato 2026-12-28; tier 3: official site)
4. GitHub - SampsonML/DiscoverPhysics. GitHub. https://github.com/SampsonML/DiscoverPhysics (verificato 2026-12-28; tier 3: official site)
5. Paper page - DiscoverPhysics: Benchmarking LLMs for Out-of-the-Box Scientific Thinking. Hugging Face Papers. pubblicato 2026-05-25. https://huggingface.co/papers/2605.26087 (verificato 2026-12-28; tier 3: official site)
6. [2510.07172] NewtonBench: Benchmarking Generalizable Scientific Law Discovery in LLM Agents. arXiv. pubblicato 2025-10-08. https://arxiv.org/abs/2510.07172 (verificato 2026-12-28; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "DiscoverPhysics." Versione 40b3e9e7, 2026-12-28. https://mimirwiki.com/it/wiki/discoverphysics-benchmark
---

Canonical page: [https://mimirwiki.com/it/wiki/discoverphysics-benchmark](https://mimirwiki.com/it/wiki/discoverphysics-benchmark)
