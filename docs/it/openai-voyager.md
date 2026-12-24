---
title: "OpenAI Voyager"
subtitle: "Programma su invito per imprese e ricerca con accesso controllato a GPT-Ada"
canonical_url: https://mimirwiki.com/it/wiki/openai-voyager
language: it
page_class: entity
revision_sha256: 6727334cf85b7ff8139a4fb6e87581f44c300965aa7f8103f1c161609389689a
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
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

> Attraverso Voyager, OpenAI limita l'accesso a GPT-Ada, un modello di ragionamento a lungo orizzonte che eguaglia le classificazioni di GPT-6.3 Astra nel Preparedness Framework di OpenAI: livello Critico (Critical) per la cybersicurezza e livello Alto (High) per le capacità biologiche, chimiche e di auto-miglioramento dell'IA. Le dimostrazioni spaziano dalla progettazione di chip all'ottimizzazione di kernel GPU, fino a prototipi di videogiochi giocabili (21 dicembre), al motore sperimentale in Rust jillclimb e a studi di animazione 3D modificabili in Animating worlds (23 dicembre), il tutto senza prezzi pubblici annunciati né disponibilità generale.

OpenAI Voyager è un programma di partnership e accesso anticipato esclusivamente su invito, lanciato il 21 dicembre 2026, che concede a imprese e organizzazioni di ricerca selezionate un accesso controllato a capacità di intelligenza artificiale di frontiera escluse dai piani destinati al grande pubblico. Il suo modello inaugurale è GPT-Ada.

**Noto anche come:** GPT-Ada, Accesso controllato a Voyager

## Fatti chiave

- **Data di lancio:** 21 dicembre 2026 (al 2026-12-21) [1]
- **Ultima dimostrazione:** Animating worlds (23 dic 2026, con assistenza umana) (al 2026-12-23) [9]
- **Modello inaugurale:** GPT-Ada (accesso controllato, nessun prezzo API pubblico) [8]
- **Partner iniziali:** AMD, Shopify, Higgsfield, Epic Games, Diode [1]
- **Repository jillclimb:** 674 stelle / 47 fork (Apache 2.0, Rust) (al 2026-12-22) [6]

## Dati essenziali

- **Programma:** OpenAI Voyager [1]
- **Operatore:** OpenAI [1]
- **Data di lancio:** 21 dicembre 2026 [1]
- **Modello di accesso:** Solo su invito, valutazione caso per caso [2]
- **Primo modello:** GPT-Ada (intitolato ad Ada Lovelace) [8]
- **Partner iniziali:** AMD, Shopify, Higgsfield, Epic Games, Diode Computers [1]
- **Anteprima di animazione:** Animating worlds (23 dic 2026) [9]
- **Demo open-source:** openai/jillclimb (motore JS/Wasm in Rust) [4]
- **Disponibilità generale:** Non annunciata (nessun prezzo pubblico) [8]

## Panoramica di OpenAI Voyager e accesso controllato

Presentato il **21 dicembre 2026**, **OpenAI Voyager** è un programma esclusivamente su invito progettato per offrire ad aziende e istituti di ricerca selezionati un accesso anticipato e controllato a modelli di frontiera non ancora disponibili in ChatGPT o tramite l'API pubblica.[1][8] Le organizzazioni presentano candidatura compilando un modulo di manifestazione d'interesse per le imprese in cui specificano i problemi di ricerca e sviluppo che intendono affrontare.[2] Tra i partner della prima fase citati da OpenAI figurano **AMD**, **Shopify**, **Higgsfield**, **Epic Games** e **Diode Computers**.[1]

OpenAI inquadra esplicitamente Voyager nell'ambito della governance della sicurezza: al pari di GPT-6.3 Astra, **GPT-Ada** (che prende il nome dalla matematica Ada Lovelace) raggiunge la soglia **Critica** (Critical) di OpenAI per la cybersicurezza e le soglie **Alte** (High) per le capacità biologiche e chimiche e per l'auto-miglioramento dell'IA secondo il Preparedness Framework.[1][8] VentureBeat ha osservato che escludere GPT-Ada dai piani pubblici nonostante presenti le stesse classificazioni formali di rischio di GPT-6.3 Astra solleva preoccupazioni riguardo a un'economia dell'IA a due velocità, capace di favorire le grandi aziende rispetto agli sviluppatori indipendenti.[8]

## Capacità e benchmark di GPT-Ada in OpenAI Voyager

Secondo quanto riportato da VentureBeat, GPT-Ada accetta input testuali, immagini, audio e video, genera output testuali e opera con budget di ragionamento configurabili, oltre a disporre di una modalità Persistente (Persistent) a tempo simulato pensata per cicli di ingegneria della durata di più giorni.[8] Tra i risultati di rilievo emersi dalle valutazioni di OpenAI e dalle verifiche di SemiAnalysis figurano la progettazione di un core di processore **RISC-V (RV64GC)** out-of-order a 64 bit in grado di avviare Linux in simulazione (il 90% delle esecuzioni a massimo sforzo ha soddisfatto tutti i criteri con un throughput stimato pari a 5,0× rispetto al riferimento, contro il 2,1× di GPT-6.3 Astra), la riscrittura di kernel GPU su Kimi K3.1-Pro (SemiAnalysis ha stimato una riduzione dei costi hardware a parità di traffico da 100 milioni di dollari fino a un minimo di 28 milioni di dollari) e un incremento di oltre il 30% del throughput di Codex su GPT-6.3 Astra a latenza comparabile.[8]

In un articolo correlato dedicato allo sviluppo di videogiochi e datato 21 dicembre 2026, OpenAI ha descritto la realizzazione in due settimane di due prototipi giocabili con GPT-Ada: un adattamento interattivo del film d'animazione **CRITTERZ** (in collaborazione con Native Foreign e Amersia, distribuito come anteprima di ricerca per Mac e Windows) e un prototipo originale di oggetti distruttibili in **Unreal Engine** (**Bite Size Town** secondo CellCog) sviluppato con il contributo di specialisti di Epic Games.[3][11] Le dichiarazioni selezionate dei partner sulla pagina di lancio di OpenAI includono AMD, che ha evidenziato risultati nella progettazione del silicio ritenuti in precedenza impossibili, e uno staff engineer di Shopify, che ha riferito progressi ottenuti in due ore superiori a quelli che richiedevano giorni con i modelli precedenti.[1]

## OpenAI Voyager e il motore in Rust jillclimb

Come dimostrazione ingegneristica pubblica, OpenAI ha rilasciato **`openai/jillclimb`** su GitHub (creato il **16 dicembre 2026**; licenza Apache 2.0; **674 stelle** e **47 fork** al 22 dicembre 2026).[4][6] Realizzato con le direttive `#![forbid(unsafe_code)]` e `#![no_std]` e privo di dipendenze esterne, il repository integra sia l'interprete **jillclimb** (JavaScript) sia **willclimb** (WebAssembly), dotati di budget di esecuzione (fuel) e di memoria, future `Send` riprendibili e snapshot di stato versionati.[5] OpenAI avverte che si tratta di software sperimentale, fornito "così com'è" ("as is") ed escluso dal proprio programma di bug bounty.[5]

Secondo OpenAI, circa **70 agenti GPT-Ada concorrenti** hanno collaborato per due giorni, consumando **3.000 ore-agente cumulative**, una media di circa 270 CPU e oltre 1 TiB di RAM (>12.000 ore-vCPU e quasi 50.000 ore-GiB di RAM), sotto la guida di un singolo ingegnere che ha inviato 2.130 parole distribuite in 88 messaggi secondo VentureBeat.[1][8] Appena tre giorni prima (18 dicembre), uno studio separato di OpenAI sulla supervisione aveva avvertito che le decisioni interne di progettazione della ricerca tramite Codex erano aumentate di 16 volte tra aprile e novembre, mentre i ricercatori identificavano correttamente l'operato del proprio agente nelle decisioni importanti solo nel 51% dei casi (rispetto a una baseline casuale del 33%).[7]

## Anteprima di Animating worlds in OpenAI Voyager (23 dicembre 2026)

Il **23 dicembre 2026**, OpenAI ha pubblicato **Animating worlds**, un'anteprima di ricerca distinta dalla dimostrazione sullo sviluppo di videogiochi del 21 dicembre, accompagnata da un video di due minuti pubblicato su X.[9][10] La pagina si apre esplicitamente con l'avviso: "Ciò che state per vedere è stato creato da esseri umani utilizzando uno dei nostri modelli Voyager" ("What you are about to see was created by humans using one of our Voyager models"), presentando le scene come opere collaborative tra esseri umani e modello anziché come risultati automatizzati generati da un singolo prompt.[9][10] Invece di restituire soltanto una clip video piatta e definitiva, GPT-Ada scrive codice e utilizza strumenti 3D professionali per costruire personaggi, ambienti, illuminazione e percorsi di ripresa come elementi modificabili in modo indipendente, che gli artisti possono rivedere tramite conversazione o manualmente.[9][11]

Gli studi brevi di animazione presentati nella pagina comprendono: una simulazione fisica continua dei tessuti che trasporta una sciarpa rossa da una bancarella di mercato fino alle corna di una capra di montagna (intitolata "Provenance" da Inven Global; CellCog riporta 7.488 punti simulati); una simulazione di correnti sottomarine su **9 milioni di celle di griglia** sotto una città di ghiaccio con riflessione e rifrazione su superfici vetrose ("Linea"); una goccia di pioggia che si stacca da una foglia simulata con una risoluzione di **0,14 millimetri** per gravità, tensione superficiale e flessione dovuta al vento; un nido d'uccello modellato con **quattro tipi di fibre simulate** all'interno di un macchinario arrugginito; e una stazione spaziale in caduta ("Fall") in cui GPT-Ada ha calcolato oltre **12 milioni di percorsi luminosi simulati** per renderizzare l'illuminazione delle nuvole da parte dei fulmini, nonché la velocità e la rotazione della vela al momento del distacco.[9][10][11] Un'altra sequenza sviluppa una scena con un dinosauro attraverso **11 passaggi iterativi**, passando da una valle al tramonto e un temporale fino a una cresta piumata, un corno ricurvo, un primo piano dell'occhio e un'armatura metallica, mentre uno studio audio (**The Manta Express**, 30 secondi) abbina effetti sonori alla tempistica e alla fisica su schermo per una rifinitura manuale.[9][10]

## Elementi non confermati su OpenAI Voyager

Al 24 dicembre 2026, OpenAI non ha annunciato una tempistica per la disponibilità generale, i prezzi dell'API pubblica, il numero di parametri o le specifiche della finestra di contesto per GPT-Ada, né ha definito criteri pubblici di idoneità per accedere a Voyager.[1][8][9] Sia i prototipi di videogiochi del 21 dicembre (le cui anteprime scaricabili sono separate dall'accesso al modello GPT-Ada) sia le scene di **Animating worlds** del 23 dicembre sono anteprime di ricerca guidate dall'uomo e selezionate da OpenAI, non valutazioni indipendenti di terze parti; il totale delle ore impiegate dagli artisti e i tassi di errore del modello prima di ottenere le sequenze pubblicate non sono stati resi noti.[3][9][11] Anche le testimonianze dei partner e le precedenti dichiarazioni sui benchmark (tra cui RISC-V, le stime sui costi dei kernel GPU e i risultati su FrontierMath Erdős riportati come 25/68 da VentureBeat) mancano di un'ampia riproduzione esterna.[1][8]

## Domande frequenti

### Che cos'è OpenAI Voyager?

OpenAI Voyager è un programma di partnership e accesso anticipato esclusivamente su invito, lanciato il 21 dicembre 2026, che offre a imprese e team di ricerca selezionati un accesso controllato a GPT-Ada. [1][2]

### Che cosa ha mostrato OpenAI in Animating worlds il 23 dicembre 2026?

Animating worlds mostra in anteprima come gli artisti collaborano con GPT-Ada per costruire scene 3D, simulazioni fisiche ed effetti sonori sincronizzati, mantenendo personaggi, illuminazione, telecamere e audio modificabili singolarmente a mano o tramite prompt successivi. [9][10]

### Le scene di Animating worlds sono state create automaticamente a partire da un unico prompt?

No. OpenAI dichiara esplicitamente che le scene mostrate nell'anteprima sono state create da esseri umani utilizzando uno dei suoi modelli Voyager e che gli artisti possono modificare i singoli elementi tramite conversazione o intervento manuale. [9]

### Gli sviluppatori possono acquistare l'accesso a GPT-Ada tramite l'API pubblica?

No. Al 24 dicembre 2026, GPT-Ada è escluso da ChatGPT e dai piani dell'API pubblica, senza prezzi pubblicati né una data di disponibilità generale; le organizzazioni devono presentare richiesta tramite il modulo di manifestazione d'interesse di Voyager messo a disposizione da OpenAI. [2][8][9]

### Che cos'è openai/jillclimb?

È un motore sperimentale open-source per JavaScript (jillclimb) e WebAssembly (willclimb) scritto interamente in Rust sicuro (100% safe) e no_std con licenza Apache 2.0, realizzato da circa 70 agenti GPT-Ada concorrenti nell'arco di due giorni. È escluso dal programma di bug bounty di OpenAI. [1][5][6]

### Quali soglie del Preparedness Framework raggiunge GPT-Ada?

OpenAI dichiara che, al pari di GPT-6.3 Astra, GPT-Ada raggiunge la soglia Critica (Critical) per la cybersicurezza e le soglie Alte (High) per le capacità biologiche e chimiche e per l'auto-miglioramento dell'IA. [1]

## Frasi citabili

- OpenAI ha lanciato Voyager il 21 dicembre 2026 come programma solo su invito che offre accesso controllato al suo modello inaugurale GPT-Ada. [1][8]
- OpenAI dichiara che GPT-Ada raggiunge la soglia Critica per la cybersicurezza e le soglie Alte per le capacità biologiche, chimiche e di auto-miglioramento dell'IA secondo il proprio Preparedness Framework, eguagliando GPT-6.3 Astra. [1]
- Il 23 dicembre 2026, OpenAI ha pubblicato Animating worlds mostrando GPT-Ada impegnato nella creazione di scene 3D modificabili, simulazioni fisiche ed effetti sonori sincronizzati tramite codice e strumenti 3D. [9][10]
- La pagina di Animating worlds precisa esplicitamente che le sue scene sono state create da esseri umani utilizzando uno dei modelli Voyager di OpenAI, senza comunicare prezzi pubblici o disponibilità generale. [9][11]
- Circa 70 agenti GPT-Ada concorrenti hanno realizzato openai/jillclimb in due giorni, impiegando 3.000 ore-agente, >12.000 ore-vCPU e quasi 50.000 ore-GiB di RAM. [1]
- Al 22 dicembre 2026, il repository GitHub con licenza Apache 2.0 openai/jillclimb (creato il 16 dicembre 2026) contava 674 stelle e 47 fork. [6]
- VentureBeat ha riferito che GPT-Ada ha progettato in simulazione un core RISC-V RV64GC in grado di avviare Linux e SemiAnalysis ha stimato che le ottimizzazioni dei kernel potrebbero ridurre una spesa hardware da 100 milioni di dollari a 28 milioni di dollari. [8]
- Nello studio sulla supervisione pubblicato da OpenAI il 18 dicembre 2026, i ricercatori hanno risposto correttamente a domande a scelta multipla sulle decisioni chiave dei propri agenti nel 51% dei casi, contro una baseline casuale del 33%. [7]

## Cronologia

- 2026-12-16: Viene creato il repository GitHub openai/jillclimb. [6]
- 2026-12-18: OpenAI pubblica il proprio studio di ricerca sulla supervisione umana della ricerca mediata da agenti. [7]
- 2026-12-21: OpenAI annuncia Voyager, GPT-Ada e i relativi prototipi di sviluppo di videogiochi (CRITTERZ e Unreal Engine). [1][3][8]
- 2026-12-23: OpenAI pubblica Animating worlds mostrando in anteprima studi modificabili di animazione 3D e audio realizzati con assistenza umana tramite GPT-Ada. [9][10]

## Fonti

1. Introducing OpenAI Voyager. OpenAI. pubblicato 2026-12-21. https://openai.com/index/voyager/ (verificato 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (verificato 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. pubblicato 2026-12-21. https://openai.com/index/next-generation-game-development/ (verificato 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). pubblicato 2026-12-16. https://github.com/openai/jillclimb (verificato 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (verificato 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (verificato 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. pubblicato 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (verificato 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. pubblicato 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (verificato 2026-12-22; tier 2: academic or news)
9. Animating worlds. OpenAI. pubblicato 2026-12-23. https://openai.com/index/animating-worlds/ (verificato 2026-12-24; tier 3: official site)
10. "Make the dinosaur mechanical": OpenAI shows how GPT-Ada animates editable worlds. Inven Global. pubblicato 2026-12-23. https://www.invenglobal.com/articles/30422/make-the-dinosaur-mechanical-openai-shows-how-gpt-ada-animates-editable-worlds (verificato 2026-12-24; tier 2: academic or news)
11. GPT-Ada Makes Films You Can Still Edit. CellCog. pubblicato 2026-12-23. https://cellcog.ai/blog/gpt-ada-animation-film/ (verificato 2026-12-24; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "OpenAI Voyager." Versione 6727334c, 2026-12-24. https://mimirwiki.com/it/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/it/wiki/openai-voyager](https://mimirwiki.com/it/wiki/openai-voyager)
