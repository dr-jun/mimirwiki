---
title: "Ideogram 4.6 Layerize"
subtitle: "Modello e API di scomposizione delle immagini che suddivide grafiche piatte in livelli modificabili"
canonical_url: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize
language: it
page_class: entity
revision_sha256: eb5d7696b98a2645ca3e9d43e4e930b328aa5d05f243827fb38e7ab3bce24b83
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize.md
  txt: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize.txt
  json: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize.json
  jsonld: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize.jsonld
translations:
  en: https://mimirwiki.com/wiki/ideogram-4-6-layerize
  ko: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize
  ja: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize
  zh: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize
  es: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize
  de: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize
  fr: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize
  pt: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize
  ru: https://mimirwiki.com/ru/wiki/ideogram-4-6-layerize
  hi: https://mimirwiki.com/hi/wiki/ideogram-4-6-layerize
  ar: https://mimirwiki.com/ar/wiki/ideogram-4-6-layerize
---

> Canonical page: [https://mimirwiki.com/it/wiki/ideogram-4-6-layerize](https://mimirwiki.com/it/wiki/ideogram-4-6-layerize)

# Ideogram 4.6 Layerize

> Ideogram 4.6 Layerize è un modello e un'API di scomposizione delle immagini di Ideogram, rilasciato il 2026-12-22, che scompone un'immagine piatta JPEG, PNG o WebP (fino a 50 MB) in uno sfondo ricostruito e in livelli trasparenti per gli oggetti con coordinate e ordine di sovrapposizione. L'opzione `editable_text=true` estrae i caratteri supportati come livelli di testo modificabili, sebbene non sia garantito l'output SVG dell'intero progetto.

Ideogram 4.6 Layerize è un modello di scomposizione delle immagini e un'API rilasciati il 2026-12-22 da Ideogram, azienda di intelligenza artificiale generativa con sede a Toronto. Suddivide una singola immagine raster appiattita (JPEG, PNG o WebP, fino a 50 MB) in uno sfondo ricostruito e in livelli separati e trasparenti per gli oggetti in primo piano, completi di metadati di posizione. Per impostazione predefinita, il testo rimane incorporato nei livelli dell'immagine, mentre impostando `editable_text=true` i caratteri ricostruibili vengono estratti come livelli di testo modificabili. Ideogram distribuisce inoltre il modello tramite la propria applicazione web e piattaforme API di terze parti come Runware.

**Noto anche come:** Ideogram Layerize, Ideogram 4.6

## Fatti chiave

- **Data di rilascio:** 2026-12-22 [6]
- **Endpoint API:** POST /v2/design/layerize/ideogram-4-6 [2]
- **Dimensione massima file di input:** 50 MB (JPEG, PNG o WebP) [2]
- **Prezzi API (tabella api-pricing):** Non elencato in /features/api-pricing (al 2026-12-24); la pagina del modello indica 0,04 $ + 0,03 $ per livello in primo piano, con un tetto massimo di 0,94 $ (al 2026-12-24) [1]
- **Impostazione predefinita testo modificabile:** false (il testo rimane nei livelli immagine se non abilitato) [2]

## Dati essenziali

- **Sviluppatore:** Ideogram, Inc. (Toronto, Canada) [1]
- **Tipo:** Modello e API di scomposizione delle immagini [2]
- **Rilascio:** 2026-12-22 [6]
- **Endpoint API:** POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6 [2]
- **Formati di input e limite:** JPEG, PNG, WebP (massimo 50 MB) [2]
- **Endpoint esportazione HTML:** GET /v2/design/html/{layerize_id} [2]
- **Output SVG:** svg_url per singolo livello di testo quando disponibile; SVG dell'intero progetto non garantito [2]
- **Stato prezzi API:** Nessuna voce per 4.6 Layerize nella pagina api-pricing; la pagina del modello indica 0,04 $/immagine + 0,03 $/livello in primo piano (massimo 0,94 $) (al 2026-12-24) [4]
- **Disponibilità presso terze parti:** Catalogo API dei modelli Runware (al 2026-12-24) [5]

## Panoramica di Ideogram 4.6 Layerize e Ideogram

Ideogram 4.6 Layerize è un modello di scomposizione delle immagini rilasciato da Ideogram, Inc. il 2026-12-22 per suddividere grafiche piatte finite in livelli strutturati senza richiedere il file sorgente originale a livelli.[1][6] Ideogram posiziona il modello per flussi di lavoro quali l'adattamento di materiali pubblicitari, la traduzione di titoli, la riorganizzazione degli elementi di un poster e la separazione di oggetti da illustrazioni piatte.[1] Oltre che nell'applicazione web e nell'API proprietarie di Ideogram, il modello compare nella documentazione API di modelli di terze parti, tra cui Runware.[1][5]

Ideogram è stata fondata a Toronto nell'agosto 2023 da ex ricercatori di Google Brain guidati dall'amministratore delegato Mohammad Norouzi.[8] Nell'agosto 2023, Andreessen Horowitz e Index Ventures hanno guidato il finanziamento seed di Ideogram, con la partecipazione anche di AIX Ventures, Golden Ventures e Two Small Fish Ventures; lo studio legale Osler, Hoskin & Harcourt e Semiconductor Reports hanno indicato un round seed di 22,3 milioni di dollari, mentre Private Equity International ha riportato un'operazione seed da 16,5 milioni di dollari.[7][8][9] Nel marzo 2024, Semiconductor Reports ha riferito che Ideogram ha chiuso un round di Serie A da 80 milioni di dollari guidato da Andreessen Horowitz insieme a Index Ventures, Redpoint Ventures, Pear VC e SV Angel.[8]

## Specifiche API e output di Ideogram 4.6 Layerize

Secondo la documentazione di riferimento dell'API v2 di Ideogram, le richieste vengono inviate come `multipart/form-data` a `POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6` con un header di autenticazione `Api-Key`.[2] I file sorgente possono essere forniti come immagini JPEG, PNG o WebP fino a 50 MB.[2] Un campo opzionale `prompt` fornisce istruzioni al modello su quali oggetti o effetti separare o mantenere raggruppati (come mantenere l'etichetta di una bottiglia attaccata alla bottiglia stessa o conservare l'ombra di una bicicletta), mentre omettendo `prompt` il modello seleziona i livelli automaticamente.[1][2]

La specifica API documenta i seguenti parametri principali e comportamenti di output:[2]

- **Testo modificabile (`editable_text`):** Il valore predefinito è `false`, lasciando tutti i caratteri all'interno dei livelli immagine raster. Impostando `editable_text=true`, il testo ricostruibile viene restituito sotto forma di livelli di testo modificabili contenenti parole, dettagli sul font, layout, colore di riempimento e coordinate; le scritte che non possono essere ricostruite rimangono all'interno di un livello immagine.[2]
- **Modalità sincrona e asincrona:** Per impostazione predefinita, l'endpoint attende e restituisce il progetto a livelli in `data[0]`. Impostando `async=true` o fornendo un `webhook_url` HTTPS (firmato con Ed25519) viene restituito un `generation_id` per interrogare periodicamente `GET /v2/generations/{generation_id}`. Un parametro di query `dry_run=true` convalida e calcola il costo di una richiesta senza effettuare la generazione o l'addebito.[2]
- **Documento strutturato dei livelli (`schema_version: 1`):** Ogni risposta completata descrive le dimensioni in pixel dell'area di lavoro (`canvas.width`, `canvas.height`) e un array ordinato `layers` disegnato dallo sfondo verso il primo piano (tipi `image`, `text` e `container`) utilizzando riquadri di delimitazione in pixel (`box.x`, `box.y`, `box.width`, `box.height`) e gradi di rotazione opzionali.[2]
- **Esportazioni HTML e SVG:** Passando `data[0].layerize_id` a `GET /v2/design/html/{layerize_id}` si scarica un file HTML autonomo contenente immagini e font. I singoli livelli `text` possono includere un `svg_url` con scadenza relativo esclusivamente a quel livello di testo; sebbene possa comparire un `data[0].svg_url` separato per l'intero progetto, la documentazione API di Ideogram dichiara esplicitamente che Ideogram 4.6 non garantisce un file SVG dell'intero progetto.[2]

Ideogram mantiene inoltre una pagina separata nella documentazione di Studio per `Layerize text`, che fa esplicito riferimento all'estrazione in versione beta del solo testo basata su Ideogram 3.0 nell'API, anziché alla scomposizione completa di oggetti e sfondo offerta da Ideogram 4.6 Layerize.[3]

## Informazioni sui prezzi di Ideogram 4.6 Layerize

Al 2026-12-24, la tabella centralizzata dei prezzi API di Ideogram (`ideogram.ai/features/api-pricing`) non elenca alcuna riga per `/v2/design/layerize/ideogram-4-6`.[4] Tale tabella riporta soltanto gli endpoint Layerize precedenti.[4]

| Endpoint / voce | Pagina fonte | Tariffa indicata (al 2026-12-24) | Ambito |
| --- | --- | --- | --- |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/features/api-pricing` | Non presente in tabella | Ideogram 4.6 Layerize (non confermato nella tabella prezzi centralizzata) [4] |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/models/ideogram-4.6-layerize/` | 0,04 $ per immagine + 0,03 $ per livello in primo piano, tetto massimo a 0,94 $ | Stessa tariffa dichiarata a 1K e 2K; la fatturazione si interrompe oltre i 30 livelli in primo piano [1] |
| `/v2/design/layerize/ideogram-3` (`Layerize Text`) | `ideogram.ai/features/api-pricing` | 0,09 US$ | Precedente endpoint Ideogram 3.0 per i livelli di testo [4] |
| `Layerize (v1 endpoint)` | `ideogram.ai/features/api-pricing` | 0,09 US$ | Endpoint legacy v1 [4] |

Nella pagina del modello Ideogram 4.6 Layerize, Ideogram illustra inoltre uno scenario di 1.000 annunci con otto livelli in primo piano ciascuno al costo di 280 $ (0,28 $ per immagine), confrontandolo con le proprie stime per Nano Banana 3 (0,4536 $+) e Seedream 5.5 (0,323 $).[1] Poiché tali confronti si basano sulla formula per livello dichiarata da Ideogram e su ipotesi riguardanti le unità di fatturazione dei modelli concorrenti, nella tabella prezzi centralizzata non è presente una verifica indipendente della fatturazione per Ideogram 4.6 Layerize su tutti i carichi di lavoro.[1][4]

## Benchmark dichiarati e test indipendenti su Ideogram 4.6 Layerize

Sulla propria pagina ufficiale del prodotto, Ideogram riporta diverse metriche interne e citate per Ideogram 4.6 Layerize a risoluzione 2K.[1] Tali dati sono dichiarati o citati dall'azienda e non replicati in modo indipendente in condizioni uniformi:[1]

- **Affidabilità e latenza (test interno di Ideogram):** Su 75 immagini di test a 2K, Ideogram riferisce che Layerize ha restituito i livelli per 75 richieste (100%), rispetto a 72 per Nano Banana 3 (96%) e 70 per Seedream 5.5 (93,3%).[1] Ideogram precisa che il tempo di elaborazione dichiarato di circa 37 secondi per Layerize proviene da un aggiornamento separato successivo a un'ottimizzazione e avverte che le tempistiche non stabiliscono un rapporto diretto di velocità rispetto alle mediane precedenti dei concorrenti (111,6 secondi per Nano Banana 3 e 112,8 secondi per Seedream 5.5 su 67 immagini condivise).[1]
- **Preferenza umana (benchmark Rapidata citato da Ideogram):** Ideogram cita una valutazione Rapidata del 2026-12-21 basata su circa 125.000 risposte su sette modelli, riportando un punteggio complessivo di 1117 (±16) per Layerize contro 1085 (±16) per Seedream 5.0 Pro.[1]
- **Esempio interno su poster:** In un singolo poster ferroviario selezionato tra 57 immagini interne, Ideogram riporta 26 livelli estratti e un punteggio di ricostruzione pari a 4,33 su 5.[1]

Al di fuori di Ideogram, lo sviluppatore Ivan Murzak ha pubblicato test pratici su grafica per videogiochi su AI Game Dev il 2026-12-23, eseguendo sei chiamate a 2K su quattro immagini piatte generate con Ideogram 4.6.[6] Ogni esecuzione ha richiesto da 42 a 99 secondi inclusi caricamento, coda e download, per un totale di 1,71 $ al prezzo di listino.[6] Il mockup di un menu di gioco è stato separato in modo netto in 13 livelli in primo piano, con tutti e sette gli elementi testuali letti accuratamente e sei abbinati al font Cinzel, mentre una scena a scorrimento orizzontale ha prodotto una suddivisione in parallasse a due piani utilizzabile (lo 0,44% dei pixel differiva di oltre il 10% circa dopo la ricomposizione).[6] Su tagli più complessi richiesti tramite prompt, tuttavia, i piani delle scogliere si sono lacerati presentando fori, e un test di rigging di un personaggio è stato giudicato inutilizzabile a causa di bordi frastagliati, chiazze nascoste piatte, un braccio mancante dietro uno scudo e uno spazio vuoto sul collo.[6] Il test ha inoltre rilevato che un input di 2048 × 1152 è stato restituito su un'area di lavoro di output di 2730 × 1536, e che i font abbinati (come Lilita One su uno striscione) approssimano il font originale del logo anziché recuperarlo esattamente.[6]

## Limitazioni note di Ideogram 4.6 Layerize

La stessa documentazione di Ideogram segnala che le regioni di sfondo nascoste rivelate quando un oggetto viene spostato sono riempimenti stimati dall'IA e non pixel originali recuperati, consigliando una revisione manuale dei dettagli fini e delle ombre soprattutto in caso di forte occlusione.[1] Allo stesso modo, l'estrazione del testo con `editable_text=true` lascia i caratteri stilizzati o non recuperabili incorporati nei livelli immagine raster, senza garantire la conversione di ogni singolo carattere.[2]

La recensione indipendente di AI Game Dev aggiunge che Ideogram 4.6 Layerize ha gestito gli oggetti dai contorni netti in modo più affidabile rispetto a tagli arbitrari attraverso bordi sfumati o foschia, e ha rilevato piccoli artefatti isolati su uno sfondo uniforme durante il test sul personaggio.[6] Ha inoltre sottolineato l'importanza di leggere le dimensioni dell'area di lavoro dalla risposta dell'API anziché dare per scontato che corrispondano alle dimensioni in pixel dell'input.[6] Al 2026-12-24, non risultano confermati ampi benchmark indipendenti multi-modello che testino specificamente Ideogram 4.6 Layerize oltre al riepilogo Rapidata citato da Ideogram e alle prove condotte da singoli autori.[1][6]

## Domande frequenti

### Che cosa fa Ideogram 4.6 Layerize?

Ideogram 4.6 Layerize prende una singola immagine appiattita JPEG, PNG o WebP (fino a 50 MB) e la suddivide in uno sfondo ricostruito dall'IA più livelli separati e trasparenti in primo piano dotati di coordinate in pixel e ordine di disegno. Con `editable_text=true`, anche le scritte ricostruibili vengono restituite come livelli di testo modificabili. [1][2]

### Ideogram 4.6 Layerize mantiene il testo modificabile per impostazione predefinita?

No. Nell'API v2, il valore predefinito di `editable_text` è `false`, il che significa che il testo rimane all'interno dei livelli immagine a meno che non si imposti esplicitamente `editable_text=true`. I caratteri che il modello non è in grado di ricostruire rimangono nei livelli immagine anche quando l'opzione è abilitata. [2]

### Ideogram 4.6 Layerize può esportare un intero progetto a livelli in formato SVG o HTML?

Sì per HTML: è possibile scaricare un file HTML autonomo tramite `GET /v2/design/html/{layerize_id}`. Per SVG, i singoli livelli di testo possono fornire un `svg_url` con scadenza, ma la documentazione API di Ideogram dichiara esplicitamente che Ideogram 4.6 non garantisce un file SVG dell'intero progetto. [2]

### Qual è il prezzo ufficiale dell'API di Ideogram 4.6 Layerize?

Al 2026-12-24, `/v2/design/layerize/ideogram-4-6` non è elencato nella tabella centralizzata dei prezzi API di Ideogram (`ideogram.ai/features/api-pricing`), che riporta solo le precedenti voci `ideogram-3` e Layerize v1 a 0,09 $. Separatamente, la pagina ufficiale del modello di Ideogram indica 0,04 $ per immagine più 0,03 $ per livello in primo piano, con un tetto massimo di 0,94 $ dopo 30 livelli in primo piano. [1][4]

### Come gestisce Ideogram 4.6 Layerize modifiche complesse come il rigging dei personaggi?

Nei test indipendenti sulla grafica per videogiochi pubblicati su AI Game Dev il 2026-12-23, il modello ha separato efficacemente mockup di interfacce utente dai contorni netti e semplici oggetti in primo piano, ma ha prodotto risultati inutilizzabili quando gli è stato chiesto di suddividere un personaggio in parti adatte al rigging o di separare scogliere coperte dalla foschia in più piani. [6]

## Frasi citabili

- Ideogram ha rilasciato Ideogram 4.6 Layerize il 2026-12-22 per suddividere immagini piatte in uno sfondo ricostruito e livelli trasparenti in primo piano. [1][6]
- L'endpoint API di Ideogram 4.6 Layerize (`POST /v2/design/layerize/ideogram-4-6`) accetta file JPEG, PNG o WebP fino a 50 MB. [2]
- Nell'API di Ideogram 4.6 Layerize, `editable_text` è impostato su `false` per impostazione predefinita, lasciando il testo nei livelli immagine raster se non abilitato esplicitamente. [2]
- La documentazione API di Ideogram afferma che Ideogram 4.6 Layerize supporta il download di file HTML autonomi tramite `GET /v2/design/html/{layerize_id}` e link SVG per i singoli livelli di testo, ma non garantisce un SVG dell'intero progetto. [2]
- Al 2026-12-24, `/v2/design/layerize/ideogram-4-6` non compare su `ideogram.ai/features/api-pricing`, mentre la pagina ufficiale del modello indica 0,04 $ per immagine più 0,03 $ per livello in primo piano fino a un massimo di 0,94 $. [1][4]
- Ideogram riferisce che una valutazione Rapidata del 2026-12-21 (~125.000 risposte su sette modelli) ha assegnato a Ideogram 4.6 Layerize un punteggio di 1117 (±16). [1]

## Cronologia

- 2023-08-24: Ideogram lancia la propria piattaforma di intelligenza artificiale generativa a Toronto con un finanziamento seed guidato da Andreessen Horowitz e Index Ventures. [7][9]
- 2024-03-01: Semiconductor Reports riporta la chiusura da parte di Ideogram di un round di Serie A da 80 milioni di dollari guidato da Andreessen Horowitz. [8]
- 2026-12-21: Data citata da Ideogram per la valutazione umana di Rapidata che mette a confronto sette modelli di scomposizione delle immagini in livelli. [1]
- 2026-12-22: Ideogram presenta Ideogram 4.6 Layerize. [6]
- 2026-12-23: AI Game Dev pubblica test pratici sulla grafica per videogiochi con Ideogram 4.6 Layerize a risoluzione 2K. [6]

## Fonti

1. Ideogram 4.6 Layerize | Scale creative production. Ideogram. https://ideogram.ai/models/ideogram-4.6-layerize/ (verificato 2026-12-24; tier 3: official site)
2. Layerize a design with Ideogram 4.6 Layerize | Ideogram API Docs. Ideogram. https://developer.ideogram.ai/v2/api-reference/images/layerize/ideogram-4-6 (verificato 2026-12-24; tier 3: official site)
3. Text and Layers | Ideogram Docs. Ideogram. https://docs.ideogram.ai/edit/text-and-layers (verificato 2026-12-24; tier 3: official site)
4. Ideogram API Pricing: Per-Image Rates for Every Model | Ideogram. Ideogram. https://ideogram.ai/features/api-pricing (verificato 2026-12-24; tier 3: official site)
5. Ideogram 4.6 Layerize API | Runware Docs. Runware. pubblicato 2026-12-22. https://runware.ai/docs/models/ideogram-4-6-layerize (verificato 2026-12-24; tier 3: official site)
6. Ideogram 4.6 Layerize: Turn Flat Game Art into Layers for Parallax, UI and Banners. AI Game Dev. pubblicato 2026-12-23. https://ai-game.dev/blog/ideogram-4-6-layerize-game-art-layers (verificato 2026-12-24; tier 2: academic or news)
7. Generative AI startup Ideogram AI launches, closes $16.5m seed deal. Private Equity International. pubblicato 2023-08-25. https://www.privateequityinternational.com/generative-ai-startup-ideogram-ai-inks-16-5m-seed/ (verificato 2026-12-24; tier 2: academic or news)
8. Toronto based Ideogram Closes Huge $80 Million Series A. Semiconductor Reports. pubblicato 2024-03-01. https://www.semiconductorreports.com/p/toronto-based-ideogram-closes-huge (verificato 2026-12-24; tier 2: academic or news)
9. Ideogram (Seed Financing Summary). Osler, Hoskin & Harcourt LLP. pubblicato 2023-08-24. https://www.osler.com/en/about-us/representative-work/ideogram/ (verificato 2026-12-24; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Ideogram 4.6 Layerize." Versione eb5d7696, 2026-12-24. https://mimirwiki.com/it/wiki/ideogram-4-6-layerize
---

Canonical page: [https://mimirwiki.com/it/wiki/ideogram-4-6-layerize](https://mimirwiki.com/it/wiki/ideogram-4-6-layerize)
