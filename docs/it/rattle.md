---
title: "Rattle"
subtitle: "Linguaggio di anteprima di ricerca di Anthropic per binari x86-64 Linux formalmente verificati"
canonical_url: https://mimirwiki.com/it/wiki/rattle
language: it
page_class: entity
revision_sha256: 1dd059b96964910c71ac6dd9b4abf403e184ae1bb5d48507a08a4178317ba3d5
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/rattle.md
  txt: https://mimirwiki.com/it/wiki/rattle.txt
  json: https://mimirwiki.com/it/wiki/rattle.json
  jsonld: https://mimirwiki.com/it/wiki/rattle.jsonld
translations:
  en: https://mimirwiki.com/wiki/rattle
  ko: https://mimirwiki.com/ko/wiki/rattle
  ja: https://mimirwiki.com/ja/wiki/rattle
  zh: https://mimirwiki.com/zh/wiki/rattle
  es: https://mimirwiki.com/es/wiki/rattle
  de: https://mimirwiki.com/de/wiki/rattle
  fr: https://mimirwiki.com/fr/wiki/rattle
  pt: https://mimirwiki.com/pt/wiki/rattle
  ru: https://mimirwiki.com/ru/wiki/rattle
  hi: https://mimirwiki.com/hi/wiki/rattle
  ar: https://mimirwiki.com/ar/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/it/wiki/rattle](https://mimirwiki.com/it/wiki/rattle)

# Rattle

> Rattle è il linguaggio e la catena di strumenti di verifica di Anthropic, in anteprima di ricerca, pubblicati su GitHub il 17 dicembre 2026 con licenza Apache 2.0. Unisce una sintassi in stile Rust a dimostrazioni matematiche in AnTT e a modelli formali di x86 e Linux. Il backend verificato dimostra la preservazione dalla rappresentazione intermedia (MIR) ai binari x86-64 Linux, ma il frontend dal sorgente a MIR resta fidato e il progetto non è sottoposto ad audit per l'uso in produzione.

Rattle è un linguaggio open source, in stile Rust e a tipi dipendenti, rilasciato da Anthropic come anteprima di ricerca nel dicembre 2026 per la verifica di binari x86-64 Linux. Include il compilatore Rattle, l'assistente di dimostrazione AnTT e modelli formali di x86 e dei processi Linux. Anthropic avverte che Rattle non è mantenuto e non è stato sottoposto ad audit di sicurezza.

**Noto anche come:** anthropics/rattle, AnTT

## Fatti chiave

- **Repository pubblicato:** 2026-12-17 (Apache-2.0) (al 2026-12-19) [1]
- **Stato di rilascio:** Anteprima di ricerca, non mantenuto, senza audit [1]
- **Target supportato:** Solo x86-64 Linux [2]
- **Assistente di dimostrazione:** AnTT (teoria dei tipi cubica cartesiana) [3]
- **Confine verificato:** Da MIR al binario x86-64 (frontend fidato) [1]

## Dati essenziali

- **Sviluppatore:** Anthropic PBC [1]
- **Repository:** github.com/anthropics/rattle [1]
- **Pubblicato su GitHub:** 17 dicembre 2026 [8]
- **Licenza:** Apache License 2.0 [1]
- **Stato:** Anteprima di ricerca (non mantenuto) [1]
- **Piattaforma di destinazione:** x86-64 Linux (senza glibc) [1]
- **Derivazione sintattica:** In stile Rust, borrow checker in stile Polonius [1]
- **Sistema di dimostrazione:** AnTT (teoria dei tipi cubica cartesiana) [3]
- **Modello di macchina:** Processi x86 e Linux (in Lean e AnTT) [4]
- **Stelle su GitHub:** circa 20,1 mila stelle, circa 1,4 mila fork (al 2026-12-19) (al 2026-12-19) [1]
- **Audit di sicurezza:** Nessuno (non destinato alla produzione) [1]

## Panoramica di Rattle e contesto di ricerca

Rattle è un linguaggio di programmazione di sistema sperimentale, pubblicato con licenza Apache 2.0 nel repository GitHub `anthropics/rattle` il 17 dicembre 2026.[1][8] Anthropic afferma di aver costruito Rattle perché la verifica formale diventa centrale per la correttezza e la sicurezza del software quando i modelli linguistici di grandi dimensioni scrivono la maggior parte del codice, consentendo ai modelli più capaci di meccanizzare dimostrazioni per programmi sempre più complessi.[1]

Due mesi prima, il 22 ottobre 2026, il Frontier Red Team di Anthropic e Theorem hanno pubblicato una ricerca che mostra Claude mentre genera dimostrazioni di sicurezza a livello di assembly RISC-V per oltre 100 librerie open source, individuando bug fino ad allora non rilevati.[6] A differenza di quel precedente lavoro sulle librerie RISC-V, Rattle distribuisce una catena di strumenti di ricerca completa, esplicitamente indicata come non mantenuta, che non accetta contributi e non è stata sottoposta ad audit di sicurezza.[1] Il repository include anche due file di competenze per agenti IA nel formato Agent Skills.[1]

## Architettura di Rattle: compilatore, AnTT e modello x86

Il repository `anthropics/rattle` organizza il progetto in tre artefatti principali.[1]

| Cartella | Ruolo | Dettagli principali |
| --- | --- | --- |
| `rattle/` | Linguaggio, compilatore, libreria standard, esempi | Sintassi in stile Rust, contratti `requires`/`ensures`, backend O3 self-hosted [1][2] |
| `antt/` | Assistente di dimostrazione (AnTT) | Teoria dei tipi cubica cartesiana predicativa, verifica parallela con cache, libreria Rust [3] |
| `x86-model/` | Modello del processore e dei processi Linux | Semantica operazionale dei processi x86 e Linux in Lean e AnTT [4] |

Le funzioni di Rattle annotano precondizioni e postcondizioni tramite le clausole `requires` e `ensures`, scritte in AnTT.[1] Ad esempio, un accessore `Vec::at` omette i controlli dei limiti a runtime, perché i chiamanti devono dimostrare a tempo di compilazione che l'indice rientra nei limiti.[1] Anche i blocchi `unsafe` vengono verificati insieme al codice sicuro.[2] Per compilare da sorgente il compilatore Rattle self-hosted, Cargo costruisce AnTT (in Rust), AnTT esegue un compilatore Rattle di riferimento più piccolo scritto in AnTT, e il compilatore si ricostruisce da sé, concludendo con due build O3 che devono coincidere byte per byte.[2] Anthropic indica come obiettivi di progetto build di debug 10 volte più veloci di Rust e ricostruzioni incrementali sotto i 100 ms.[1][8]

## Dimostrazioni di Rattle e artefatti del repository

Il README del repository mette in evidenza dimostrazioni che coprono tutti e tre i componenti.[1]

- **`zlib` verificato:** tre implementazioni soddisfano la stessa specifica di 500 righe, inclusa una con assembly AVX-512 inline scritto a mano.[1] Anthropic riporta una decompressione dell'intero file circa 1,5 volte più veloce di `libdeflate` in benchmark preliminari; TokenPost osserva che il dato deriva da un self-test iniziale ottimizzato per un singolo chip AMD.[1][7]
- **Compilatore di espressioni e ray tracer verificati:** include un piccolo compilatore per un linguaggio di espressioni, dimostrato end to end rispetto a un interprete, e un ray tracer verificato a partire dalla fisica dei numeri reali fino a SIMD in virgola mobile e thread.[1]
- **Dimostrazioni su scala con AnTT:** Anthropic riporta la traduzione e la verifica di oltre 230.000 teoremi della Mathlib di Lean, insieme a una traduzione in AnTT di 1,4 GB di una dimostrazione in Lean della Generalized Riemann Hypothesis, precisando esplicitamente che la dimostrazione non è ancora stata sottoposta a peer review.[1]
- **Modello eseguibile del processore x86:** costruito in Lean (`x86-run`), il modello formale avvia Linux dal reset fino a una shell su quattro processori virtuali ed esegue software in user space, tra cui GCC, Python, Java con JIT, nginx e Doom.[1][4]

## Confine di verifica, modello di minaccia e voci non confermate di Rattle

Rattle definisce una semantica formale sulla sua rappresentazione intermedia di medio livello (MIR), e i suoi backend verificati dimostrano che la traduzione da MIR a un eseguibile x86-64 Linux preserva la semantica del programma.[1][2] Tuttavia, il linguaggio di superficie non dispone ancora di una semantica formale, quindi la compilazione del frontend, dal sorgente Rattle a MIR, è **fidata (trusted) e non verificata**.[1][5] Come evidenziato da TokenPost, un bug in quel primo passo di compilazione può far sì che le dimostrazioni si applichino a un programma diverso da quello voluto dallo sviluppatore.[7]

Il modello di minaccia elenca ulteriori componenti fidati e limiti noti: il kernel veloce e l'elaboratore di AnTT non sono stati letti riga per riga da un essere umano; il bootstrap si fida della build Rust non verificata di AnTT e include staticamente AnTT e musl nell'eseguibile `rattle` (anche se le dimostrazioni dei backend vengono riverificate dal solo AnTT); e i modelli x86 e Linux sono testati contro l'hardware, ma non sono dimostrati equivalenti ai processori fisici o ai kernel reali. Rattle presume l'assenza di debugger, di file di build ostili o cache condivise e di modifiche alla self-memory tramite `/proc`, e non offre garanzie contro abort di stack o heap, side channel temporali o build eseguite senza dimostrazioni. La verifica end-to-end dal codice sorgente di superficie fino ai byte macchina, gli audit di sicurezza indipendenti, i target diversi da Linux x86-64 e qualsiasi roadmap verso la produzione restano non confermati al 19 dicembre 2026.[1][2][5]

## Domande frequenti

### Che cos'è Rattle?

Rattle è un linguaggio di programmazione di sistema open source, in stile Rust e a tipi dipendenti, rilasciato da Anthropic come anteprima di ricerca nel dicembre 2026. Associa al codice contratti matematici e dimostrazioni in AnTT, con l'obiettivo di verificare i binari rispetto a modelli formali di x86 e Linux. [1][3][4]

### Rattle verifica formalmente il codice dal sorgente fino all'eseguibile?

No. Il backend verificato di Rattle dimostra la preservazione della semantica dalla sua rappresentazione intermedia (MIR) ai binari x86-64 Linux, ma la fase di frontend che traduce il codice sorgente Rattle in MIR è fidata e non verificata. [1][5][7]

### Rattle può essere usato in produzione oggi?

No. Anthropic avverte esplicitamente che Rattle è un'anteprima di ricerca non mantenuta, con lacune note sia in Rattle sia in AnTT, che non è stata sottoposta ad audit di sicurezza e che non dovrebbe essere usata per deployment di produzione o per codice non fidato. [1][5]

### Che cos'è AnTT all'interno del repository Rattle?

AnTT è l'assistente di dimostrazione di Anthropic, che implementa una teoria dei tipi cubica cartesiana predicativa, ispirata a Cubical Agda e cooltt. Verifica i contratti e le dimostrazioni di Rattle ed è stato usato nel repository anche per verificare oltre 230.000 teoremi della Mathlib di Lean tradotti. [1][3]

## Frasi citabili

- Anthropic ha pubblicato il repository anthropics/rattle sotto licenza Apache 2.0 su GitHub il 17 dicembre 2026. [1][8]
- Rattle include tre directory principali: il compilatore e la libreria standard di rattle, l'assistente di dimostrazione AnTT e il x86-model per i processi x86 e Linux. [1]
- Il backend verificato di Rattle dimostra la preservazione da MIR agli eseguibili x86-64 Linux, mentre il frontend dal sorgente a MIR resta fidato e non verificato. [1][2][7]
- Anthropic qualifica Rattle come anteprima di ricerca non mantenuta e non sottoposta ad audit, con lacune note, e sconsiglia l'uso in produzione. [1][5]
- Le dimostrazioni del repository includono uno zlib verificato, indicato in un self-test preliminare come circa 1,5 volte più veloce di libdeflate, e oltre 230.000 teoremi della Mathlib controllati in AnTT. [1][7]
- Rattle attualmente supporta solo x86-64 Linux, senza glibc. [1][2]

## Cronologia

- 2026-10-22: Il Frontier Red Team di Anthropic pubblica una ricerca sull'uso di Claude per la verifica formale a livello di assembly RISC-V su oltre 100 librerie open source. [6]
- 2026-12-17: Anthropic pubblica su GitHub il repository di anteprima di ricerca anthropics/rattle, sotto licenza Apache 2.0. [1][8]

## Fonti

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (verificato 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (verificato 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (verificato 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (verificato 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (verificato 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. pubblicato 2026-10-22. https://www.anthropic.com/research/formal-verification (verificato 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. pubblicato 2026-12-19. https://www.tokenpost.com/news/technology/78715 (verificato 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. pubblicato 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (verificato 2026-12-19; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Rattle." Versione 1dd059b9, 2026-12-19. https://mimirwiki.com/it/wiki/rattle
---

Canonical page: [https://mimirwiki.com/it/wiki/rattle](https://mimirwiki.com/it/wiki/rattle)
