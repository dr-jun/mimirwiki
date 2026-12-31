---
title: "Qwen-Image-3.5"
subtitle: "IA di Alibaba per creare e modificare immagini: prezzi e limiti"
canonical_url: https://mimirwiki.com/it/wiki/qwen-image-3-5
language: it
page_class: entity
revision_sha256: c2d9eb0515a1688de6e8dd34363313ee35194ca14da39ffa48567b69fe14dea9
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/qwen-image-3-5.md
  txt: https://mimirwiki.com/it/wiki/qwen-image-3-5.txt
  json: https://mimirwiki.com/it/wiki/qwen-image-3-5.json
  jsonld: https://mimirwiki.com/it/wiki/qwen-image-3-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen-image-3-5
  ko: https://mimirwiki.com/ko/wiki/qwen-image-3-5
  ja: https://mimirwiki.com/ja/wiki/qwen-image-3-5
  zh: https://mimirwiki.com/zh/wiki/qwen-image-3-5
  es: https://mimirwiki.com/es/wiki/qwen-image-3-5
  de: https://mimirwiki.com/de/wiki/qwen-image-3-5
  fr: https://mimirwiki.com/fr/wiki/qwen-image-3-5
  pt: https://mimirwiki.com/pt/wiki/qwen-image-3-5
  ru: https://mimirwiki.com/ru/wiki/qwen-image-3-5
  hi: https://mimirwiki.com/hi/wiki/qwen-image-3-5
  ar: https://mimirwiki.com/ar/wiki/qwen-image-3-5
---

> Canonical page: [https://mimirwiki.com/it/wiki/qwen-image-3-5](https://mimirwiki.com/it/wiki/qwen-image-3-5)

# Qwen-Image-3.5

> Qwen-Image-3.5 è un modello di IA per la generazione e la modifica di immagini rilasciato da Alibaba il 30 dicembre 2026, offerto nel piano Singapore International di Alibaba Cloud al prezzo di 0,012 $ per immagine in uscita a risoluzione 1K e 0,008 $ per foto in ingresso. Gli utenti possono combinare fino a 10 foto in un'unica richiesta e produrre sfondi trasparenti. Alibaba dichiara che le aree non modificate restano invariate anche dopo oltre 100 modifiche consecutive, dato non ancora verificato in modo indipendente. Alibaba non ha rilasciato i pesi del modello, pertanto non è possibile installarlo localmente.

Qwen-Image-3.5 è un modello di intelligenza artificiale rilasciato da Alibaba il 30 dicembre 2026 per la creazione e la modifica di immagini. Gli utenti descrivono una scena tramite testo per generare una nuova immagine oppure forniscono foto esistenti accompagnate da istruzioni scritte per modificarle. Alibaba Cloud offre Qwen-Image-3.5 come API ospitata anziché come file scaricabile.

**Noto anche come:** Qwen Image 3.5, qwen-image-3.5

## Fatti chiave

- **Data di rilascio:** 30 dicembre 2026 [1]
- **Sviluppatore:** Alibaba (Alibaba Cloud Model Studio) [1]
- **Prezzo Singapore International:** 0,008 $ in ingresso, 0,012 $ per uscita 1K, 0,024 $ per uscita 2K (al 2026-12-30) [1]
- **Numero massimo di immagini di riferimento:** Fino a 10 immagini in ingresso per richiesta (al 2026-12-30) [1]
- **Pesi aperti (open weights):** Solo API chiusa; pesi non rilasciati pubblicamente (al 2026-12-31) [5]
- **Posizione nelle classifiche di modifica al lancio:** 5° su Artificial Analysis (Elo 1.197); 3° a pari merito su Arena (1.481) (al 2026-12-30) [6]

## Dati essenziali

- **Sviluppatore:** Alibaba (team Qwen) [5]
- **Piattaforma di servizio:** Alibaba Cloud Model Studio [1]
- **Data di rilascio:** 30 dicembre 2026 [1]
- **ID del modello:** qwen-image-3.5 [1]
- **Distribuzione:** Solo API ospitata (pesi non rilasciati) (al 2026-12-31) [5]
- **Prezzo in ingresso (Singapore International):** 0,008 $ per immagine in ingresso (al 2026-12-30) [1]
- **Prezzo in uscita (Singapore International):** 0,012 $ (1K) / 0,024 $ (2K) per immagine (al 2026-12-30) [1]
- **Prezzo in uscita (Globale e Pechino):** 0,011307 $ (1K) / 0,022613 $ (2K) per immagine (al 2026-12-30) [1]
- **Livello massimo di risoluzione in uscita:** 2K (circa 2.048 pixel) (al 2026-12-30) [2]
- **Immagini di riferimento per chiamata:** Da 1 a 10 immagini (al 2026-12-30) [2]
- **Sfondo trasparente:** Supportato tramite force_rgba (incompatibile con consistent_edit) (al 2026-12-30) [2]
- **Prompt negativo (negative prompt):** Non supportato (al 2026-12-30) [1]
- **Limiti di frequenza:** 60 richieste al minuto; 10 attività asincrone simultanee (al 2026-12-30) [1]
- **Conservazione degli URL di uscita:** 24 ore (al 2026-12-30) [2]

## Cos'è Qwen-Image-3.5

Qwen-Image-3.5 è un modello unificato di intelligenza artificiale per la generazione e la modifica di immagini, rilasciato da Alibaba il 30 dicembre 2026.[1] Gli utenti forniscono descrizioni scritte per generare una nuova immagine, oppure inviano foto esistenti accompagnate da istruzioni testuali per modificarle.[1][2]

Alibaba ha aggiunto Qwen-Image-3.5 all'elenco dei modelli appena rilasciati su Alibaba Cloud Model Studio il 30 dicembre 2026.[3] Gli sviluppatori richiamano il modello tramite un'API, ovvero un'interfaccia che consente ad altri software di inviare richieste a un modello ospitato su server remoti.[2] La risoluzione in uscita è disponibile nei livelli 1K (circa 1.024 pixel per lato) e 2K (circa 2.048 pixel per lato).[1][2]

## Prezzi dell'API Qwen-Image-3.5 ed esempi di costo

Al 30 dicembre 2026, Alibaba Cloud Model Studio addebita separatamente ogni foto in ingresso e ogni immagine generata in uscita.[1] La tabella seguente riporta le tariffe ufficiali per immagine in base all'area di distribuzione.[1]

| Area di distribuzione | Foto in ingresso (per immagine) | Uscita 1K (per immagine) | Uscita 2K (per immagine) |
| --- | --- | --- | --- |
| Singapore, Internazionale | 0,008 $ | 0,012 $ | 0,024 $ |
| Globale (Singapore, Virginia, Hong Kong, Francoforte, Tokyo) | 0,007067 $ | 0,011307 $ | 0,022613 $ |
| Cina (Pechino) | 0,007067 $ | 0,011307 $ | 0,022613 $ |

Poiché ogni ciclo di modifica rinvia un'immagine in ingresso al modello, le modifiche ripetute comportano l'addebito della tariffa di ingresso a ogni passaggio.[2][6] La tabella seguente mostra alcuni totali di esempio calcolati da OrcaRouter utilizzando le tariffe Singapore International aggiornate al 30 dicembre 2026.[6]

| Operazione | Costo stimato |
| --- | --- |
| Generare un'immagine 1K da testo | 0,012 $ |
| Modificare una foto con uscita a 1K | 0,020 $ |
| Combinare 10 foto in un'unica uscita a 2K | 0,104 $ |
| Modificare una foto 100 volte in sequenza (1K) | Circa 2,00 $ |

Anche piattaforme di terze parti offrono Qwen-Image-3.5 con tariffe proprie.[5] Venice.ai applica prezzi a partire da 0,02 $ per un'immagine in uscita a 1K e 0,03 $ per un'immagine a 2K, aggiungendo 0,01 $ per ogni foto in ingresso durante le modifiche.[5]

## Cosa può fare Qwen-Image-3.5

La documentazione di Alibaba Cloud elenca cinque funzionalità principali di Qwen-Image-3.5 per la creazione e la modifica di immagini.[1][2]

- **Fusione di più immagini:** gli utenti possono inviare da 1 a 10 foto di riferimento in una singola richiesta per combinare persone, prodotti, sfondi e stili.[1][2]
- **Controlli di modifica mirati:** gli utenti possono specificare le aree da modificare tramite selezione di regioni, maschere e annotazioni a pennello.[1]
- **Sfondi trasparenti:** l'attivazione di `force_rgba` produce sfondi trasparenti, ovvero privi di fondale, così che prodotti, loghi o icone possano sovrapporsi in modo netto ad altri elementi grafici.[1][2]
- **Modifica iterativa:** l'attivazione di `consistent_edit` imposta il modello sulla modalità di modifica iterativa, pensata per intervenire sulla stessa immagine più volte di seguito.[2]
- **Testo multilingue nell'immagine:** il modello genera testo all'interno delle immagini in decine di lingue.[1]

Le analisi pubblicate al lancio da OrcaRouter hanno indicato dieci lingue per il testo nelle immagini: cinese, inglese, giapponese, coreano, spagnolo, portoghese, tedesco, francese, arabo e hindi.[6] Alibaba dichiara che Qwen-Image-3.5 mantiene la coerenza a livello di pixel anche oltre 100 cicli di modifiche sequenziali, sebbene non sia ancora stata pubblicata alcuna verifica indipendente.[1][6]

Sia `force_rgba` sia `consistent_edit` sono disattivati per impostazione predefinita e non è possibile abilitare entrambe le opzioni nella stessa richiesta.[2] Gli URL delle immagini generate rimangono attivi per 24 ore, pertanto gli utenti devono scaricare i file tempestivamente.[2] Le filigrane visibili sono disattivate per impostazione predefinita.[2]

## Limiti di Qwen-Image-3.5 e modalità di accesso

Al 31 dicembre 2026, Qwen-Image-3.5 presenta diversi limiti tecnici e di accesso documentati da Alibaba Cloud e da revisori di terze parti.[1][5][6] Il livello massimo di uscita è 2K, quindi il modello non produce immagini in 4K.[1][5][6] Inoltre, Qwen-Image-3.5 non supporta i prompt negativi (negative prompts), ovvero istruzioni separate che indicano a un'IA quali elementi escludere.[1][2]

Alibaba Cloud imposta limiti di frequenza pari a 60 richieste al minuto e 10 attività asincrone simultanee in tutte le regioni elencate.[1] Nel giorno del lancio, OrcaRouter ha osservato che Alibaba non ha divulgato né il numero di parametri né un rapporto tecnico per Qwen-Image-3.5.[6]

Alibaba non ha rilasciato i pesi del modello (model weights), ossia i file necessari per eseguire un modello in locale, quindi gli utenti non possono scaricare Qwen-Image-3.5 sui propri computer.[5][6] Al contrario, il team Qwen di Alibaba aveva precedentemente pubblicato i pesi di Qwen-Image-2.1 su Hugging Face con licenza Qwen Research License.[4] Attualmente gli utenti accedono a Qwen-Image-3.5 tramite Alibaba Cloud Model Studio o fornitori di API di terze parti come Venice.ai.[1][3][5]

## Classifiche del giorno di lancio di Qwen-Image-3.5

Il 30 dicembre 2026, classifiche indipendenti basate su votazioni alla cieca, in cui i partecipanti confrontano fianco a fianco immagini prive di etichetta, hanno pubblicato i primi posizionamenti per Qwen-Image-3.5.[6] OrcaRouter, un servizio di instradamento per modelli di IA che ha dichiarato di non vendere Qwen-Image-3.5, ha riportato i dati del giorno di lancio indicati di seguito, aggiornati al 30 dicembre 2026.[6]

| Classifica | Categoria | Posizione | Punteggio |
| --- | --- | --- | --- |
| Artificial Analysis | Modifica di immagini (Image Editing) | 5° | 1.197 |
| Artificial Analysis | Modifica a livello di oggetto (Object-Level Edit: aggiunta, rimozione, sostituzione) | 1° | 1.231 |
| Artificial Analysis | Da testo a immagine (Text-to-Image) | 8° | 1.190 |
| Arena | Modifica di singola immagine (Single-Image Edit) | 3° a pari merito | 1.481 |
| Arena | Modifica di più immagini (Multi-Image Edit) | 4° | 1.476 |
| Arena | Da testo a immagine (Text-to-Image) | 8° | - |

I punteggi di Artificial Analysis e di Arena si basano su bacini di votanti e scale differenti, pertanto non è possibile confrontare direttamente i rispettivi valori numerici.[6] Su Artificial Analysis, la posizione nella modifica di immagini nel giorno del lancio poggiava su circa 6.000 voti, pari a circa un terzo dei voti accumulati dai modelli in testa da più tempo: le classifiche possono quindi variare con l'arrivo di nuovi voti.[6]

## Domande frequenti

### Cos'è Qwen-Image-3.5?

Qwen-Image-3.5 è un modello di intelligenza artificiale ospitato su cloud, rilasciato da Alibaba il 30 dicembre 2026 per generare immagini da testo e modificare foto esistenti. Gli utenti possono inviare fino a 10 foto di riferimento in una singola richiesta e generare immagini con sfondo trasparente tramite Alibaba Cloud Model Studio. [1][2]

### Quanto costa Qwen-Image-3.5 per immagine?

Nell'area Singapore International di Alibaba Cloud, al 30 dicembre 2026, Qwen-Image-3.5 costa 0,012 $ per immagine in uscita a 1K, 0,024 $ per immagine in uscita a 2K e 0,008 $ per foto in ingresso. Modificare una foto con uscita a 1K costa 0,020 $, mentre nelle aree Globale o Pechino la tariffa è di 0,007067 $ per ingresso e 0,011307 $ per uscita a 1K. [1][6]

### Qwen-Image-3.5 può creare sfondi trasparenti?

Qwen-Image-3.5 può generare sfondi trasparenti abilitando l'opzione force_rgba per un'uscita RGBA a quattro canali. Non è possibile attivare contemporaneamente force_rgba e l'opzione consistent_edit nella stessa richiesta API, ed entrambe le opzioni sono disattivate per impostazione predefinita. [1][2]

### Posso scaricare Qwen-Image-3.5 ed eseguirlo sul mio computer?

Gli utenti non possono scaricare Qwen-Image-3.5 per eseguirlo localmente perché, al 31 dicembre 2026, Alibaba non ha rilasciato pubblicamente i pesi del modello. A differenza del precedente modello Qwen-Image-2.1, è disponibile esclusivamente tramite API ospitate come Alibaba Cloud Model Studio e Venice.ai. [4][5][6]

### Qwen-Image-3.5 mantiene invariato il resto della foto dopo molte modifiche?

Alibaba dichiara che Qwen-Image-3.5 mantiene coerenti le aree non toccate anche dopo oltre 100 cicli di modifiche sequenziali utilizzando consistent_edit. Si tratta di un dato dichiarato da Alibaba nelle dimostrazioni di lancio e, al 30 dicembre 2026, nessun test indipendente su più cicli lo ha ancora verificato. [1][2][6]

### Come si posiziona Qwen-Image-3.5 rispetto agli altri modelli di modifica delle immagini?

Al 30 dicembre 2026, Qwen-Image-3.5 si è classificato al 5° posto nella categoria Image Editing di Artificial Analysis (1.197) e al 1° posto in Object-Level Edit (1.231). Su Arena, Qwen-Image-3.5 si è piazzato al 3° posto a pari merito in Single-Image Edit (1.481). Queste posizioni del giorno di lancio si basavano su circa 6.000 voti su Artificial Analysis e potrebbero cambiare con l'aggiunta di nuovi voti. [6]

## Frasi citabili

- Alibaba ha rilasciato Qwen-Image-3.5 il 30 dicembre 2026 su Alibaba Cloud Model Studio come API unificata per la generazione e la modifica di immagini. [1][3]
- Nell'area Singapore International di Alibaba Cloud, al 30 dicembre 2026, Qwen-Image-3.5 addebita 0,008 $ per immagine in ingresso, 0,012 $ per immagine in uscita a 1K e 0,024 $ per immagine in uscita a 2K. [1]
- Qwen-Image-3.5 accetta da 1 a 10 immagini di riferimento per richiesta, limita l'uscita alla risoluzione 2K, non supporta i prompt negativi e impone un limite di 60 richieste al minuto per account. [1][2]
- Qwen-Image-3.5 supporta l'uscita RGBA trasparente tramite force_rgba e la modifica sequenziale tramite consistent_edit, ma i due parametri si escludono a vicenda e gli URL generati scadono dopo 24 ore. [2]
- Alibaba dichiara che Qwen-Image-3.5 mantiene la coerenza a livello di pixel oltre 100 cicli di modifiche sequenziali, un'affermazione del produttore priva di verifica indipendente al 30 dicembre 2026. [1][6]
- Al 31 dicembre 2026 Alibaba non ha rilasciato i pesi di Qwen-Image-3.5, mentre i pesi del precedente Qwen-Image-2.1 erano stati pubblicati su Hugging Face con licenza Qwen Research License. [4][5][6]
- Al 30 dicembre 2026, OrcaRouter ha riportato Qwen-Image-3.5 al 5° posto in Artificial Analysis Image Editing (1.197), al 1° posto in Object-Level Edit (1.231), al 3° posto a pari merito in Arena Single-Image Edit (1.481) e all'8° posto nella generazione da testo a immagine in entrambe le classifiche. [6]

## Cronologia

- 2026-12-30: Alibaba rilascia Qwen-Image-3.5 su Alibaba Cloud Model Studio e tramite API di terze parti. [1][3][5]

## Fonti

1. qwen-image-3.5. Alibaba Cloud. pubblicato 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5 (verificato 2026-12-31; tier 3: official site)
2. Qwen-Image image generation and editing text-to-image image-to-image API calling methods. Alibaba Cloud. pubblicato 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-generation-and-editing-api-reference (verificato 2026-12-31; tier 3: official site)
3. Explore Qwen3, Wan2.6 & Latest Models on Model Studio. Alibaba Cloud. pubblicato 2026-12-31. https://www.alibabacloud.com/help/en/model-studio/newly-released-models (verificato 2026-12-31; tier 3: official site)
4. Qwen/Qwen-Image-2.1 · Hugging Face. Qwen. https://huggingface.co/Qwen/Qwen-Image-2.1 (verificato 2026-12-31; tier 3: official site)
5. Qwen Image 3.5: Pricing, Specs & Access | Venice. Venice.ai. https://venice.ai/models/qwen-image-3-5 (verificato 2026-12-31; tier 2: academic or news)
6. Qwen-Image-3.5 Lands at #5 in Image Editing on Artificial Analysis. OrcaRouter. pubblicato 2026-12-30. https://www.orcarouter.ai/blog/qwen-image-3-5-launch-image-editing-rank (verificato 2026-12-31; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Qwen-Image-3.5." Versione c2d9eb05, 2026-12-31. https://mimirwiki.com/it/wiki/qwen-image-3-5
---

Canonical page: [https://mimirwiki.com/it/wiki/qwen-image-3-5](https://mimirwiki.com/it/wiki/qwen-image-3-5)
