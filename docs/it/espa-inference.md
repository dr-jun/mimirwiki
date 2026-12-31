---
title: "ESPA (assistente IA locale)"
subtitle: "Un modello da 1,6 bilioni di parametri su laptop"
canonical_url: https://mimirwiki.com/it/wiki/espa-inference
language: it
page_class: entity
revision_sha256: 58a59816f40460a71e90b852fe72041b555bfe237acd96a8bc6fb5299358cca8
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/espa-inference.md
  txt: https://mimirwiki.com/it/wiki/espa-inference.txt
  json: https://mimirwiki.com/it/wiki/espa-inference.json
  jsonld: https://mimirwiki.com/it/wiki/espa-inference.jsonld
translations:
  en: https://mimirwiki.com/wiki/espa-inference
  ko: https://mimirwiki.com/ko/wiki/espa-inference
  ja: https://mimirwiki.com/ja/wiki/espa-inference
  zh: https://mimirwiki.com/zh/wiki/espa-inference
  es: https://mimirwiki.com/es/wiki/espa-inference
  de: https://mimirwiki.com/de/wiki/espa-inference
  fr: https://mimirwiki.com/fr/wiki/espa-inference
  pt: https://mimirwiki.com/pt/wiki/espa-inference
  ru: https://mimirwiki.com/ru/wiki/espa-inference
  hi: https://mimirwiki.com/hi/wiki/espa-inference
  ar: https://mimirwiki.com/ar/wiki/espa-inference
---

> Canonical page: [https://mimirwiki.com/it/wiki/espa-inference](https://mimirwiki.com/it/wiki/espa-inference)

# ESPA (assistente IA locale)

> ESPA è un assistente IA gratuito sul dispositivo realizzato dal DAGroup dell'Università di Pechino che esegue il modello DeepSeek V4 Pro da 1,6 bilioni di parametri su un laptop con 24 GB di memoria grafica a circa 2,1 token al secondo trasmettendo i file del modello da un SSD. Sullo stesso laptop, DeepSeek V4.1 Flash opera a circa 9-21 token al secondo. I programmi di installazione sono disponibili per Mac, Windows e Linux con licenza MIT per il codice proprio di ESPA. Quel test ha utilizzato anche 160 GiB di memoria di sistema e il modello da 1,6 bilioni di parametri richiede 1,7 TiB di spazio libero su disco.

ESPA (Edge-Safe Personal Assistant) è un programma gratuito di assistente di intelligenza artificiale (IA) che esegue grandi modelli di IA direttamente sul computer dell'utente anziché inviare richieste a server cloud. Il gruppo di ricerca DAGroup dell'Università di Pechino ha sviluppato ESPA sulla base di un motore di inferenza chiamato LUMI. ESPA aiuta gli utenti a redigere e-mail, pianificare riunioni e inviare messaggi WeChat mantenendo i dati personali sul dispositivo locale.

**Noto anche come:** ESPA, LUMI, Edge-Safe Personal Assistant, DAGroup-PKU ESPA

## Fatti chiave

- **Sviluppatore:** DAGroup, Università di Pechino (app ESPA e motore LUMI) [1]
- **Velocità su laptop (modello da 1,6 bilioni):** 2,07 tok/s (modalità Full) / 2,406 tok/s (Performance) su RTX 5090 Laptop (al 2026-12-31) [1]
- **Velocità su laptop (modello da 748 miliardi):** Da 9,871 tok/s (FP8 ufficiale) a 20,516 tok/s (a 2 bit) in modalità Full (al 2026-12-31) [1]
- **Spazio su disco richiesto:** 1,7 TiB per DeepSeek V4 Pro; da 550 GiB a 1,1 TiB per DeepSeek V4.1 Flash (al 2026-12-31) [1]
- **Ultima build per Mac:** ESPA per Mac 2.3.1 (Build 35), Apple silicon, macOS 26.2+ (al 2026-12-31) [5]
- **Licenza:** Licenza MIT per il codice e la documentazione propri di ESPA [1]

## Dati essenziali

- **Nome completo:** Edge-Safe Personal Assistant (ESPA) [1]
- **Motore di inferenza:** LUMI (Local Ultra-Large Model Inference) [1]
- **Sviluppatore:** DAGroup, Università di Pechino [1]
- **Data del preprint:** 17 dicembre 2026 (arXiv:2612.29160, prima della revisione paritaria) [2]
- **Ultima versione per Mac:** 2.3.1 (Build 35, rilasciata il 25 dicembre 2026) [5]
- **Build per Windows e Linux:** 0.4.10-r2 (Windows x64, Linux x86-64, RTX Spark ARM64) (al 2026-12-31) [1]
- **Licenza:** MIT (codice e documentazione ESPA; le parti di terze parti mantengono le proprie licenze) [1]
- **Requisiti Mac:** Apple silicon, macOS 26.2 o successivo (privo di autentica Apple) [5]
- **GPU per Windows e Linux:** Serie GeForce RTX 30, 40 o 50 con driver CUDA 13 (al 2026-12-31) [1]
- **Spazio su disco (DeepSeek V4 Pro):** 1,7 TiB di spazio libero su disco (al 2026-12-31) [1]
- **Spazio su disco (V4.1 Flash):** Da 550 GiB a 1,1 TiB di spazio libero su disco (al 2026-12-31) [1]
- **Stato su iPhone:** L'articolo testa un telefono da 12 GB; il codice sorgente su GitHub da solo non può compilare l'app iOS (al 2026-12-31) [1]

## Che cos'è ESPA

ESPA (Edge-Safe Personal Assistant) è un programma gratuito di assistente di intelligenza artificiale (IA) che esegue grandi modelli di IA direttamente su un personal computer in modo che i dati privati rimangano al di fuori di server esterni.[1][2] Il gruppo di ricerca DAGroup dell'Università di Pechino ha sviluppato ESPA insieme a LUMI, un motore progettato per eseguire localmente modelli di IA di enormi dimensioni.[1]

Un modello di IA memorizza le conoscenze apprese in parametri, ovvero valori numerici interni calibrati durante l'addestramento.[2] I modelli con oltre mille miliardi (un bilione) di parametri richiedono solitamente grandi server nei data center.[2] ESPA conserva invece i file del modello su un SSD, una veloce unità di archiviazione a stato solido, e carica in memoria solo le parti necessarie.[1][2]

ESPA funge da assistente personale che redige e-mail, pianifica riunioni e invia messaggi WeChat.[1] ESPA chiede l'autorizzazione dell'utente prima di accedere a informazioni personali sensibili o di inviare richieste di rete.[2][3] Il codice sorgente e la documentazione propri di ESPA utilizzano la licenza MIT, mentre i componenti integrati di terze parti mantengono le rispettive licenze.[1]

## Velocità di ESPA su laptop e Mac

Tutti i dati di velocità e i confronti tra modelli per ESPA sono misurazioni riportate dal team di sviluppo al 31 dicembre 2026.[1][2][6] La velocità è misurata in token generati al secondo, dove i token sono brevi frammenti di parole che un'IA genera mentre scrive una risposta.[1] Per quantizzazione si intende la riduzione dei numeri del modello a un minor numero di bit, come il formato a 2 bit, per rendere i file più piccoli e più veloci da leggere.[1]

La prima tabella elenca le velocità di decodifica misurate su un laptop con GPU RTX 5090 Laptop dotata di 24 GB di memoria grafica e 160 GiB di memoria di sistema riservata come cache.[1][6]

| Modello | Parametri | Modalità Full (tok/s) | Modalità Performance (tok/s) |
| --- | --- | --- | --- |
| DeepSeek V4 Pro | 1,6 bilioni | 2,07 | 2,406 |
| Muse Spark Open | 816 miliardi | 2,599 | 2,593 |
| DeepSeek V4.1 Flash (FP8 ufficiale) | 748 miliardi | 9,871 | 11,162 |
| DeepSeek V4.1 Flash (quantizzato a 2 bit) | 748 miliardi | 20,516 | 22,591 |

Gli sviluppatori precisano che la modalità Performance utilizza scorciatoie approssimate che possono modificare l'output di un modello rispetto alla modalità Full.[1] Il rapporto di benchmark di DeepSeek V4 Pro del 7 novembre 2026 documenta la configurazione del laptop da 24 GB su Linux con un SSD NVMe e quantizzazione densa parziale.[6]

La seconda tabella elenca le velocità di decodifica riportate dagli sviluppatori su un Mac con chip Apple M5 Max e 128 GiB di memoria unificata al 31 dicembre 2026.[1]

| Modello | Velocità di decodifica su Apple M5 Max (tok/s) |
| --- | --- |
| DeepSeek V4 Pro | 1,52 |
| DeepSeek V4.1 Flash (FP8 ufficiale) | 8,92 |
| DeepSeek V4.1 Flash (a 2 bit) | 18,31 |

Sulla pagina del progetto ESPA, gli sviluppatori segnalano che i video dimostrativi registrati sono velocizzati, con una riproduzione da 2x a 4x nelle clip di generazione locale.[4]

## Requisiti hardware e software di ESPA

ESPA offre programmi di installazione desktop per sistemi Mac, Windows, Linux e RTX Spark, mentre gli utenti scaricano separatamente i file di grandi dimensioni dei modelli di IA.[1][5] Al 31 dicembre 2026, i requisiti variano a seconda del sistema operativo.[1]

- **Mac:** Richiede un Mac con Apple silicon dotato di macOS 26.2 o successivo.[1][5] L'ultima versione è ESPA per Mac 2.3.1 (Build 35), pubblicata il 25 dicembre 2026.[5]
- **Windows x64 e Linux x86-64:** I programmi di installazione (versione 0.4.10-r2) sono destinati alle GPU NVIDIA SM120 e supportano le schede delle serie GeForce RTX 30, 40 e 50 con un driver CUDA 13.[1]
- **RTX Spark:** Un archivio autonomo 0.4.10-r2 supporta i sistemi Windows 11 ARM64 con 32 GiB di memoria unificata.[1]
- **Spazio libero su disco:** L'esecuzione di DeepSeek V4.1 Flash richiede da 550 GiB a 1,1 TiB di spazio di archiviazione libero, mentre DeepSeek V4 Pro richiede 1,7 TiB.[1]

Gli sviluppatori dichiarano che ESPA per Mac 2.3.1 è privo di autentica Apple (Apple notarization), un controllo ufficiale di sicurezza di Apple.[1][5] Poiché l'app utilizza una firma ad hoc, macOS potrebbe bloccare ESPA al primo avvio.[1][5]

## Come ESPA e LUMI eseguono localmente modelli enormi

I moderni modelli aperti di dimensioni ultra-grandi suddividono i propri parametri in molte sottoreti specializzate chiamate esperti (experts) e ne attivano solo una piccola frazione per ciascun token.[1][3] Ad esempio, DeepSeek V4 Pro contiene 1,6 bilioni di parametri totali, di cui 49 miliardi si attivano per token, con 765,6 GiB di esperti instradati (routed experts) archiviati su SSD.[1][3]

Il motore LUMI tratta la memoria grafica, la RAM di sistema e l'archiviazione SSD come un'unica cache stratificata.[2][3] LUMI mantiene nella memoria veloce i blocchi di esperti usati di frequente e precarica (prefetch) da SSD i blocchi successivi mentre il chip grafico calcola i passaggi correnti, sovrapponendo le letture da disco ai calcoli matematici.[1][2][3] In modalità Full, LUMI produce risultati identici al bit rispetto al modello di riferimento.[2][3]

Attorno al motore LUMI, ESPA aggiunge due ottimizzazioni per l'assistente descritte nell'articolo del 17 dicembre 2026.[2][3] Il contesto strutturato a registro (Log-Structured Context) mantiene la cronologia della conversazione in modalità di solo accodamento (append-only), cosicché i turni successivi riutilizzano gli stati di memoria precedenti invece di rielaborare il testo antecedente.[2][3] FusedSearch combina la ricerca web in più passaggi e la lettura delle pagine in un'unica chiamata a strumento delimitata, mentre un meccanismo di protezione in uscita (outbound guard) trattiene le azioni di rete finché l'utente non le approva.[2][3]

## Supporto iPhone e limiti attuali di ESPA

Nel loro articolo su arXiv del 17 dicembre 2026, gli autori riferiscono di aver eseguito localmente un modello da 748 miliardi di parametri su uno smartphone con 12 GB di memoria.[2] Tale articolo è un preprint su arXiv che non è ancora stato sottoposto a revisione paritaria.[2]

Allo stesso tempo, al 31 dicembre 2026 gli sviluppatori dichiarano su GitHub che il codice sorgente pubblico per iPhone non è in grado di compilare da solo un'app per iPhone.[1] La configurazione del progetto iOS fa riferimento a quattro pacchetti locali mancanti (`LLMCore`, `LLMEngineMLX`, `LLMEngineLlama` e `LLMEngineApple`) e a uno script di compilazione mancante (`embed-qwen36-ftw.sh`).[1]

Al 31 dicembre 2026 si applicano anche diversi limiti pratici all'uso su desktop.[1][5] Gli utenti devono scaricare separatamente i pesanti checkpoint dei modelli e riservare fino a 1,7 TiB di spazio libero su SSD per il modello più grande.[1] Tutti i dati di velocità pubblicati provengono dai test interni del team di sviluppo e le build per Mac sono prive di autentica Apple.[1][5]

## Domande frequenti

### Che cos'è ESPA?

ESPA è un assistente IA gratuito sul dispositivo sviluppato dal DAGroup dell'Università di Pechino che esegue localmente grandi modelli di IA tramite il motore di inferenza LUMI. ESPA aiuta gli utenti a scrivere bozze di e-mail, gestire l'agenda e inviare messaggi WeChat mantenendo i dati personali sul proprio computer. [1][2]

### Un laptop può eseguire un modello da 1,6 bilioni di parametri con ESPA?

Secondo i test degli sviluppatori al 31 dicembre 2026, ESPA esegue il modello DeepSeek V4 Pro da 1,6 bilioni di parametri su un laptop con GPU RTX 5090 Laptop. Il laptop usato nel test impiega 24 GB di memoria grafica e 160 GiB di cache RAM. L'esecuzione di DeepSeek V4 Pro richiede 1,7 TiB di spazio libero su disco e trasmette da un SSD le parti del modello non in uso. [1][2][6]

### Quanto è veloce ESPA?

Nei test degli sviluppatori al 31 dicembre 2026, ESPA esegue DeepSeek V4 Pro a 2,07 token al secondo in modalità Full su un laptop con GPU RTX 5090 Laptop. Su un Mac con Apple M5 Max, ESPA raggiunge 1,52 token al secondo con lo stesso modello. Con il modello DeepSeek V4.1 Flash da 748 miliardi di parametri, ESPA raggiunge da 9,871 a 20,516 token al secondo in modalità Full sullo stesso laptop. [1]

### Di quale hardware ha bisogno ESPA?

ESPA funziona su Mac con Apple silicon e macOS 26.2 o successivo. Sui PC Windows x64 e Linux x86-64, ESPA richiede una GPU delle serie GeForce RTX 30, 40 o 50 e un driver CUDA 13. ESPA supporta inoltre i sistemi RTX Spark con Windows 11 ARM64 e 32 GiB di memoria unificata. Gli utenti necessitano da 550 GiB a 1,7 TiB di spazio libero su disco a seconda del modello. [1][5]

### ESPA funziona su iPhone?

L'articolo di ESPA su arXiv riporta l'esecuzione di un modello da 748 miliardi di parametri su un telefono da 12 GB. Tuttavia, al 31 dicembre 2026, il repository pubblico di ESPA su GitHub non può compilare da solo un'app per iPhone. Gli sviluppatori precisano che nel codice pubblico mancano quattro pacchetti locali Apple richiesti e uno script di compilazione. [1][2]

### ESPA è gratuito?

Al 31 dicembre 2026, il codice, i programmi di installazione e la documentazione propri di ESPA sono gratuiti sotto licenza MIT. I componenti di terze parti mantengono le proprie licenze e gli utenti scaricano autonomamente i file separati dei pesi dei modelli di IA. [1]

## Frasi citabili

- ESPA è un assistente personale di IA sul dispositivo sviluppato dal DAGroup dell'Università di Pechino sulla base del motore di inferenza LUMI, con il proprio codice rilasciato sotto licenza MIT. [1]
- Al 31 dicembre 2026, i test degli sviluppatori riportano che ESPA esegue il modello DeepSeek V4 Pro da 1,6 bilioni di parametri a 2,07 token al secondo in modalità Full e 2,406 token al secondo in modalità Performance su un laptop con GPU RTX 5090 Laptop dotato di 24 GB di VRAM e 160 GiB di cache RAM. [1][6]
- Sullo stesso laptop con RTX 5090 Laptop, al 31 dicembre 2026 gli sviluppatori riportano 9,871 token al secondo per DeepSeek V4.1 Flash in formato FP8 ufficiale e 20,516 token al secondo per DeepSeek V4.1 Flash quantizzato a 2 bit in modalità Full. [1]
- Su un Mac con Apple M5 Max e 128 GiB di memoria unificata, al 31 dicembre 2026 gli sviluppatori riportano velocità di decodifica di 1,52 token al secondo per DeepSeek V4 Pro, 8,92 per DeepSeek V4.1 Flash in formato FP8 ufficiale e 18,31 per DeepSeek V4.1 Flash a 2 bit. [1]
- L'esecuzione di DeepSeek V4 Pro con ESPA richiede 1,7 TiB di spazio libero su disco, mentre DeepSeek V4.1 Flash richiede da 550 GiB a 1,1 TiB. [1]
- ESPA per Mac 2.3.1 (Build 35) richiede Apple silicon e macOS 26.2 o successivo ed è privo di autentica Apple, pertanto macOS potrebbe bloccarne il primo avvio. [1][5]
- Sebbene il preprint su arXiv del 17 dicembre 2026 riporti l'esecuzione di un modello da 748 miliardi di parametri su un telefono da 12 GB, il repository pubblico su GitHub è privo di quattro pacchetti locali e di uno script di compilazione necessari per compilare l'app per iPhone. [1][2]

## Cronologia

- 2026-11-07: Il DAGroup registra i benchmark di decodifica su RTX 5090 Laptop per DeepSeek V4 Pro tramite LUMI. [6]
- 2026-12-17: Il DAGroup dell'Università di Pechino invia il preprint tecnico di ESPA (arXiv:2612.29160). [2][3]
- 2026-12-25: Il DAGroup rilascia ESPA per Mac 2.3.1 (Build 35) su GitHub. [5]

## Fonti

1. GitHub - DAGroup-PKU/ESPA. GitHub. https://github.com/DAGroup-PKU/ESPA (verificato 2026-12-31; tier 3: official site)
2. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. pubblicato 2026-12-17. https://arxiv.org/abs/2612.29160 (verificato 2026-12-31; tier 2: academic or news)
3. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. pubblicato 2026-12-17. https://arxiv.org/html/2612.29160v1 (verificato 2026-12-31; tier 2: academic or news)
4. ESPA × LUMI - Edge Safe Personal Assistant · Local Ultra-Large Model Inference. DAGroup-PKU. https://dagroup-pku.github.io/ESPAxLUMI.github.io/ (verificato 2026-12-31; tier 3: official site)
5. Release ESPA for Mac 2.3.1 (Build 35) · GitHub and Hugging Face · DAGroup-PKU/ESPA · GitHub. GitHub. pubblicato 2026-12-25. https://github.com/DAGroup-PKU/ESPA/releases/tag/macos-2.3.1-35 (verificato 2026-12-31; tier 3: official site)
6. ESPA/docs/performance-5090-laptop-pro-20261107.md at main · DAGroup-PKU/ESPA · GitHub. GitHub. pubblicato 2026-11-07. https://github.com/DAGroup-PKU/ESPA/blob/main/docs/performance-5090-laptop-pro-20261107.md (verificato 2026-12-31; tier 3: official site)

## Cita questa pagina

Mimirwiki. "ESPA (assistente IA locale)." Versione 58a59816, 2026-12-31. https://mimirwiki.com/it/wiki/espa-inference
---

Canonical page: [https://mimirwiki.com/it/wiki/espa-inference](https://mimirwiki.com/it/wiki/espa-inference)
