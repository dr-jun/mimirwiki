---
title: "OpenAI Voyager"
subtitle: "Programma riservato su invito per imprese e ricerca, con accesso limitato a GPT-Ada"
canonical_url: https://mimirwiki.com/it/wiki/openai-voyager
language: it
page_class: entity
revision_sha256: 3bdb9fe7b1510bbc3b3abf73fc70d74e51f10d7b003f8be2ea5eec825733cc0f
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/openai-voyager.md
  txt: https://mimirwiki.com/it/wiki/openai-voyager.txt
  json: https://mimirwiki.com/it/wiki/openai-voyager.json
  jsonld: https://mimirwiki.com/it/wiki/openai-voyager.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-voyager
  ko: https://mimirwiki.com/ko/wiki/openai-voyager
  ja: https://mimirwiki.com/ja/wiki/openai-voyager
  zh: https://mimirwiki.com/zh/wiki/openai-voyager
  es: https://mimirwiki.com/es/wiki/openai-voyager
  de: https://mimirwiki.com/de/wiki/openai-voyager
  fr: https://mimirwiki.com/fr/wiki/openai-voyager
  pt: https://mimirwiki.com/pt/wiki/openai-voyager
  ru: https://mimirwiki.com/ru/wiki/openai-voyager
  hi: https://mimirwiki.com/hi/wiki/openai-voyager
  ar: https://mimirwiki.com/ar/wiki/openai-voyager
---

> Canonical page: [https://mimirwiki.com/it/wiki/openai-voyager](https://mimirwiki.com/it/wiki/openai-voyager)

# OpenAI Voyager

> Tramite Voyager, OpenAI limita l'accesso a GPT-Ada, un modello di ragionamento a lungo orizzonte valutato insieme a GPT-6.3 Astra con soglie Critical per la cybersicurezza e High per le capacità biologiche, chimiche e di auto-miglioramento dell'IA, secondo il Preparedness Framework di OpenAI. Tra le dimostrazioni di lancio figurano la progettazione di silicio, l'ottimizzazione di kernel GPU, prototipi di giochi 3D (CRITTERZ e Unreal Engine) e jillclimb, un motore JavaScript sperimentale in Rust sicuro realizzato da circa 70 agenti concorrenti in due giorni.

OpenAI Voyager è un programma di partnership e di accesso anticipato su invito, lanciato il 21 dicembre 2026, che concede a imprese e organizzazioni di ricerca selezionate un accesso controllato a capacità di IA di frontiera non offerte ai piani pubblici. Il suo primo modello è GPT-Ada.

**Noto anche come:** GPT-Ada, Accesso limitato Voyager

## Fatti chiave

- **Data di lancio:** 21 dicembre 2026 (al 2026-12-21) [1]
- **Modello inaugurale:** GPT-Ada (riservato, nessun prezzo API pubblico) [8]
- **Partner iniziali:** AMD, Shopify, Higgsfield, Epic Games, Diode [1]
- **Repository jillclimb:** 674 stelle / 47 fork (Apache 2.0, Rust) (al 2026-12-22) [6]
- **Soglie di rischio:** Critical per la cyber; High per bio/chimica e auto-miglioramento dell'IA (RSI) [1]

## Dati essenziali

- **Programma:** OpenAI Voyager [1]
- **Operatore:** OpenAI [1]
- **Data di lancio:** 21 dicembre 2026 [1]
- **Modalità di accesso:** Solo su invito, con verifica caso per caso [2]
- **Primo modello:** GPT-Ada (dedicato ad Ada Lovelace) [8]
- **Partner iniziali:** AMD, Shopify, Higgsfield, Epic Games, Diode Computers [1]
- **Demo open source:** openai/jillclimb (motore JS/Wasm in Rust) [4]
- **Disponibilità generale:** Non annunciata (nessun prezzo pubblico) [8]

## Panoramica di OpenAI Voyager e accesso limitato

Presentato il **21 dicembre 2026**, **OpenAI Voyager** è un programma su invito pensato per offrire ad aziende e istituti di ricerca selezionati un accesso anticipato e controllato a modelli di frontiera non ancora disponibili in ChatGPT o nell'API pubblica.[1][8] Le organizzazioni presentano domanda tramite un modulo di interesse aziendale in cui indicano i problemi di R&S che intendono affrontare.[2] I partner della prima ondata citati da OpenAI sono **AMD**, **Shopify**, **Higgsfield**, **Epic Games** e **Diode Computers**.[1]

OpenAI inquadra esplicitamente Voyager in termini di governance della sicurezza: come GPT-6.3 Astra, **GPT-Ada** (dedicato alla matematica Ada Lovelace) raggiunge la soglia **Critical** per la cybersicurezza e le soglie **High** per le capacità biologiche e chimiche e per l'auto-miglioramento dell'IA, secondo il Preparedness Framework.[1][8] VentureBeat ha osservato che tenere GPT-Ada fuori dai piani pubblici, pur eguagliando le valutazioni formali di rischio di GPT-6.3 Astra, solleva dubbi su un'economia dell'IA a due livelli che favorisce le grandi aziende rispetto agli sviluppatori indipendenti.[8]

## Capacità e benchmark di GPT-Ada in OpenAI Voyager

VentureBeat riferisce che GPT-Ada accetta input di testo, immagini, audio e video, produce output testuali e opera con budget di ragionamento configurabili, oltre a una modalità Persistent a tempo simulato pensata per cicli di ingegneria di più giorni.[8] Tra i risultati riportati dalle valutazioni di OpenAI e dalle verifiche di SemiAnalysis figurano la progettazione di un core processore **RISC-V (RV64GC)** a 64 bit con esecuzione fuori ordine, capace di avviare Linux in simulazione (il 90% delle esecuzioni a massimo sforzo soddisfa tutti i criteri, con una produttività stimata di 5,0× il riferimento, contro 2,1× di GPT-6.3 Astra), la riscrittura di kernel GPU su Kimi K3.1-Pro (SemiAnalysis stima che il costo equivalente dell'hardware per il traffico scenda da 100 milioni di dollari a non meno di 28 milioni di dollari) e un aumento superiore al 30% della produttività di Codex su GPT-6.3 Astra, a latenza comparabile.[8]

In un post complementare sullo sviluppo di giochi, OpenAI descrive la realizzazione di due prototipi giocabili in due settimane con GPT-Ada: un adattamento interattivo del film d'animazione **CRITTERZ** (con Native Foreign e Amersia, rilasciato come anteprima di ricerca per Mac e Windows) e un prototipo originale di oggetti distruttibili per **Unreal Engine**, sviluppato con il supporto di specialisti di Epic Games.[3] Tra le citazioni dei partner nella pagina di lancio di OpenAI figurano AMD, che evidenzia risultati di progettazione di silicio prima impossibili, e un ingegnere di Shopify, che riferisce che due ore di lavoro hanno superato giorni di lavoro con modelli precedenti.[1]

## OpenAI Voyager e il motore Rust jillclimb

Come dimostrazione tecnica pubblica, OpenAI ha rilasciato **`openai/jillclimb`** su GitHub (creato il **16 dicembre 2026**; licenza Apache License 2.0; **674 stelle** e **47 fork** al 22 dicembre 2026).[4][6] Il repository, realizzato con `#![forbid(unsafe_code)]` e `#![no_std]` senza dipendenze esterne, incorpora gli interpreti **jillclimb** (JavaScript) e **willclimb** (WebAssembly), con budget di carburante e memoria, future `Send` riprendibili e snapshot dello stato versionati.[5] OpenAI avverte che il progetto è sperimentale, fornito "così com'è" ed escluso dal proprio programma di bug bounty.[5]

Secondo OpenAI, circa **70 agenti GPT-Ada concorrenti** hanno collaborato per due giorni, consumando **3.000 ore-agente** cumulative, in media circa 270 CPU e oltre 1 TiB di RAM (più di 12.000 ore-vCPU e quasi 50.000 ore-GiB di RAM), guidati da un ingegnere che, secondo VentureBeat, ha inviato 2.130 parole in 88 messaggi.[1][8] Appena tre giorni prima (18 dicembre), uno studio di supervisione separato di OpenAI ha segnalato che le decisioni di progettazione della ricerca interna su Codex sono cresciute di 16 volte da aprile a novembre, mentre i ricercatori hanno identificato correttamente ciò che il loro agente aveva fatto nelle decisioni importanti solo nel 51% dei casi (contro una base casuale del 33%).[7]

## Elementi non confermati in OpenAI Voyager

Al 22 dicembre 2026, OpenAI non ha annunciato una tempistica di disponibilità generale, prezzi API pubblici, numero di parametri o specifiche della finestra di contesto per GPT-Ada.[1][8] Le testimonianze dei partner AMD, Shopify, Higgsfield, Epic Games e Diode Computers compaiono nella pagina promozionale di lancio di OpenAI e non sono verifiche indipendenti di benchmark di terze parti.[1] Anche la riproduzione esterna delle affermazioni su RISC-V, sulla riduzione dei costi dei kernel GPU e sul risultato FrontierMath Erdős (riportato come 25/68 da VentureBeat) resta limitata alle divulgazioni dei fornitori citate e ai commenti di SemiAnalysis.[8]

## Domande frequenti

### Che cos'è OpenAI Voyager?

OpenAI Voyager è un programma di partnership e di accesso anticipato su invito, lanciato il 21 dicembre 2026, che offre a imprese e team di ricerca selezionati un accesso controllato a GPT-Ada. [1][2]

### Gli sviluppatori possono acquistare GPT-Ada tramite l'API pubblica?

No. Al 22 dicembre 2026 GPT-Ada è esclusa da ChatGPT e dai piani API pubblici, senza prezzi pubblicati né data di disponibilità generale. Le organizzazioni devono presentare domanda tramite il modulo di interesse di Voyager di OpenAI. [2][8]

### Che cos'è openai/jillclimb?

È un motore sperimentale open source JavaScript (jillclimb) e WebAssembly (willclimb), scritto in Rust al 100% sicuro e no_std sotto licenza Apache 2.0, creato da circa 70 agenti GPT-Ada concorrenti in due giorni. È escluso dal bug bounty di OpenAI. [1][5][6]

### Quali soglie del Preparedness Framework raggiunge GPT-Ada?

OpenAI afferma che, come GPT-6.3 Astra, GPT-Ada raggiunge la soglia Critical per la cybersicurezza e le soglie High per le capacità biologiche e chimiche e per l'auto-miglioramento dell'IA. [1]

### Chi sono i partner di lancio iniziali di Voyager?

La pagina di lancio di OpenAI cita AMD, Shopify, Higgsfield, Epic Games e Diode Computers come primi partecipanti a Voyager. [1]

## Frasi citabili

- OpenAI ha lanciato Voyager il 21 dicembre 2026 come programma su invito che offre accesso controllato al suo modello inaugurale, GPT-Ada. [1][8]
- OpenAI afferma che GPT-Ada raggiunge le soglie Critical per la cybersicurezza e High per le capacità biologiche, chimiche e di auto-miglioramento dell'IA secondo il suo Preparedness Framework, eguagliando GPT-6.3 Astra. [1]
- Circa 70 agenti GPT-Ada concorrenti hanno realizzato openai/jillclimb in due giorni, usando 3.000 ore-agente, più di 12.000 ore-vCPU e quasi 50.000 ore-GiB di RAM. [1]
- Al 22 dicembre 2026, il repository GitHub openai/jillclimb, con licenza Apache 2.0 e creato il 16 dicembre 2026, contava 674 stelle e 47 fork. [6]
- VentureBeat ha riferito che GPT-Ada ha progettato in simulazione un core RISC-V RV64GC capace di avviare Linux, e SemiAnalysis ha stimato che le ottimizzazioni dei kernel potrebbero ridurre una fattura hardware da 100 milioni di dollari a 28 milioni di dollari. [8]
- Nello studio di supervisione di OpenAI del 18 dicembre 2026, i ricercatori hanno risposto correttamente alle domande a scelta multipla sulle decisioni chiave dei loro agenti nel 51% dei casi, contro una base casuale del 33%. [7]

## Cronologia

- 2026-12-16: Viene creato il repository GitHub openai/jillclimb. [6]
- 2026-12-18: OpenAI pubblica il suo studio di ricerca sulla supervisione umana della ricerca mediata da agenti. [7]
- 2026-12-21: OpenAI annuncia Voyager, GPT-Ada e i prototipi di sviluppo di giochi (CRITTERZ e Unreal Engine). [1][3][8]

## Fonti

1. Introducing OpenAI Voyager. OpenAI. pubblicato 2026-12-21. https://openai.com/index/voyager/ (verificato 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (verificato 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. pubblicato 2026-12-21. https://openai.com/index/next-generation-game-development/ (verificato 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). pubblicato 2026-12-16. https://github.com/openai/jillclimb (verificato 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (verificato 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (verificato 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. pubblicato 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (verificato 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. pubblicato 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (verificato 2026-12-22; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "OpenAI Voyager." Versione 3bdb9fe7, 2026-12-22. https://mimirwiki.com/it/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/it/wiki/openai-voyager](https://mimirwiki.com/it/wiki/openai-voyager)
