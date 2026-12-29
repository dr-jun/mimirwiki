---
title: "TinyASR"
subtitle: "Modello gratuito di riconoscimento vocale di Telegram eseguito localmente sul dispositivo"
canonical_url: https://mimirwiki.com/it/wiki/tinyasr
language: it
page_class: entity
revision_sha256: 353e02af8e84ba1fee552eb9cae2b60a5588151dfbbb703e2c9f5b3125c01aa9
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/tinyasr.md
  txt: https://mimirwiki.com/it/wiki/tinyasr.txt
  json: https://mimirwiki.com/it/wiki/tinyasr.json
  jsonld: https://mimirwiki.com/it/wiki/tinyasr.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinyasr
  ko: https://mimirwiki.com/ko/wiki/tinyasr
  ja: https://mimirwiki.com/ja/wiki/tinyasr
  zh: https://mimirwiki.com/zh/wiki/tinyasr
  es: https://mimirwiki.com/es/wiki/tinyasr
  de: https://mimirwiki.com/de/wiki/tinyasr
  fr: https://mimirwiki.com/fr/wiki/tinyasr
  pt: https://mimirwiki.com/pt/wiki/tinyasr
  ru: https://mimirwiki.com/ru/wiki/tinyasr
  hi: https://mimirwiki.com/hi/wiki/tinyasr
  ar: https://mimirwiki.com/ar/wiki/tinyasr
---

> Canonical page: [https://mimirwiki.com/it/wiki/tinyasr](https://mimirwiki.com/it/wiki/tinyasr)

# TinyASR

> TinyASR è il programma gratuito di riconoscimento vocale sul dispositivo di Telegram che mantiene l'audio vocale fuori dai server remoti. Ogni pacchetto occupa circa da 30 a 38 MiB (il coreano pesa 36,0 MiB) per 75 lingue, utilizzando circa 120 MiB di RAM. Funziona su telefoni, computer e browser web. Concesso in licenza sotto Apache License 2.0 (passato da GPL-3.0 il 29 dicembre 2026), è utilizzabile in applicazioni commerciali. Tutti i dati pubblicati su precisione e velocità provengono dai test condotti dal creatore stesso.

TinyASR è un programma gratuito di riconoscimento vocale rilasciato da Telegram che converte le parole pronunciate in testo direttamente su un telefono o un computer. Poiché viene eseguito localmente sul dispositivo, non invia l'audio vocale a un server remoto. I suoi pacchetti linguistici compressi occupano circa da 30 a 38 MiB ciascuno e coprono 75 lingue e varianti di scrittura.

**Noto anche come:** tinyasr, TelegramMessenger/TinyASR, dkaraush/tinyasr, tinylid

## Fatti chiave

- **Editore:** Telegram (Hugging Face: TelegramMessenger/TinyASR) [1]
- **Dimensione pacchetto linguistico:** Circa da 30 a 38 MiB (coreano: 36,0 MiB) (al 2026-12-29) [2]
- **Lingue supportate:** 75 lingue e varianti di scrittura (al 2026-12-29) [2]
- **Utilizzo della memoria:** Circa 120 MiB di RAM (al 2026-12-29) [2]
- **Licenza:** Apache License 2.0 (modificata da GPL-3.0 il 2026-12-29) (al 2026-12-29) [2]
- **Piattaforme:** Dispositivi mobili, desktop e browser web (WebAssembly) [2]

## Dati essenziali

- **Sviluppatore / Editore:** Telegram (GitHub: dkaraush/tinyasr) [1]
- **Tipo:** Libreria e modelli di riconoscimento vocale automatico sul dispositivo [2]
- **Architettura del modello:** Variante di Zipformer (quantizzata a INT4) [1]
- **Dataset di addestramento:** YODAS v3 (ESPnet, CC BY 3.0) [1]
- **Lingue supportate:** 75 lingue e varianti di scrittura (al 2026-12-29) [2]
- **Dimensione download per pacchetto:** Circa da 30 a 38 MiB compressi (38 pacchetti in totale) (al 2026-12-29) [1]
- **Dimensione pacchetto coreano:** 36,0 MiB (al 2026-12-29) [2]
- **Utilizzo della memoria:** Circa 120 MiB di RAM (al 2026-12-29) [2]
- **Rilevatore di lingua:** tinylid (78 lingue, ~4 MiB, codificatore Whisper-tiny) [2]
- **Linguaggio di runtime:** Rust (con API C e WebAssembly) [2]
- **Licenza:** Apache License 2.0 (passata da GPL-3.0 il 2026-12-29) (al 2026-12-29) [2]
- **Demo web:** dkaraush.github.io/tinyasr/web/ [4]

## Che cos'è TinyASR e quali funzionalità include

TinyASR è una libreria open-source per il riconoscimento vocale con relativo set di modelli, pubblicata da Telegram su Hugging Face e mantenuta su GitHub all'indirizzo dkaraush/tinyasr.[1][2] Converte l'audio parlato in testo direttamente su telefoni, computer desktop e browser web senza caricare il suono su server cloud.[2] La libreria è scritta in Rust con un'interfaccia di programmazione in C ed è eseguita nei browser tramite WebAssembly (un formato che esegue codice veloce all'interno delle pagine web).[2]

I suoi modelli vocali utilizzano una versione compatta di Zipformer, un'architettura di rete neurale progettata per il riconoscimento vocale rapido e a basso consumo di memoria.[1][5] I modelli sono archiviati in formato quantizzato a 4 bit (numeri compressi che riducono le dimensioni dei file mantenendo una precisione vicina ai modelli completi).[2] TinyASR include diverse funzionalità vocali integrate:[2] - Dettatura dal vivo che aggiorna il testo mentre si parla, seguita da un secondo passaggio sull'intera registrazione per una maggiore precisione.[2] - Punteggiatura automatica, uso delle maiuscole, marcature temporali per parola e interruzioni di paragrafo per testi superiori a 300 caratteri.[2] - Rilevamento dell'attività vocale (Silero VAD) e rilevamento di fine turno (end-of-turn detection) per individuare quando il parlato inizia e finisce.[2] - Identificazione della lingua parlata (tinylid), un modulo da 4 MiB che copre 78 lingue basato su un codificatore Whisper-tiny quantizzato.[2][6]

## Copertura linguistica, dimensioni e velocità di TinyASR

TinyASR distribuisce 38 pacchetti linguistici compressi che coprono complessivamente 75 lingue e varianti di scrittura.[1][2] Ogni pacchetto scaricato misura circa da 30 a 38 MiB, e alcuni pacchetti raggruppano lingue correlate.[2] Il pacchetto coreano pesa 36,0 MiB, il pacchetto inglese (condiviso con russo e ucraino) pesa 31,9 MiB e il pacchetto giapponese pesa 37,0 MiB.[2] Secondo la documentazione su GitHub, l'esecuzione di TinyASR richiede circa 120 MiB di memoria (RAM).[2]

Il progetto pubblica inoltre dati sulla velocità di elaborazione ricavati dai test del creatore nella modalità di secondo passaggio a contesto completo:[2] - Samsung Galaxy Z Fold7: circa 48 volte più veloce del parlato in tempo reale.[2] - Apple M5 Pro (4 thread): circa 155 volte più veloce del parlato in tempo reale.[2] - Browser web tramite WebAssembly (singolo thread su M5 Pro): circa 65 volte più veloce del parlato in tempo reale, oppure oltre 90 volte con quattro thread in Chrome.[2]

## Test di precisione di TinyASR rispetto ad Apple, Google e Whisper

Tutti i dati pubblicati sulla precisione di TinyASR provengono da test eseguiti dal creatore del progetto e non da gruppi esterni.[2][3] La tabella seguente mostra i tassi di errore riportati nel README del creatore sul set di test vocale FLEURS, dove una percentuale inferiore indica meno errori.[2]

| Lingua (metrica) | Dimensione pacchetto | TinyASR | Google ML Kit | Apple Speech |
| --- | --- | --- | --- | --- |
| Inglese (tasso di errore per parola) | 31,9 MiB | 7,8% | 11,6% | 7,4% |
| Tedesco (tasso di errore per parola) | 30,8 MiB (condiviso con il francese) | 7,7% | 13,6% | 6,8% |
| Giapponese (tasso di errore per carattere) | 37,0 MiB | 7,7% | 11,9% | 6,2% |
| Coreano (tasso di errore per carattere) | 36,0 MiB | 5,5% | 8,2% | 5,3% |
| Spagnolo (tasso di errore per parola) | 30,7 MiB | 5,7% | 7,4% | 4,9% |

Su FLEURS, in queste cinque lingue, Apple Speech ha mostrato un tasso di errore inferiore rispetto a TinyASR, mentre TinyASR ha registrato un tasso di errore inferiore rispetto a Google ML Kit.[2] I risultati variano a seconda dei dataset di test.[2] Sul set di test Common Voice 17 per il coreano, la tabella del creatore riporta il 5,1% per TinyASR, il 6,4% per Apple Speech e l'11,9% per Google ML Kit.[2]

La pagina più ampia dei benchmark del creatore confronta TinyASR con i modelli Whisper di OpenAI su 73 lingue e 209 test.[3][6] Su FLEURS in coreano, TinyASR (tasso di errore del 5,51%) ha ottenuto un valore inferiore rispetto a Whisper Small (7,60%).[3] I modelli più grandi Whisper Large v3 (4,91%) e Whisper Large v3 Turbo (5,14%) hanno registrato valori ancora inferiori.[3] Su Common Voice 17 in coreano, TinyASR (5,06%) ha ottenuto un tasso inferiore sia a Whisper Small (14,57%) sia a Whisper Large v3 (6,17%).[3]

## Come provare o integrare TinyASR

Chiunque può testare TinyASR direttamente in un browser web utilizzando la demo online collegata dalla pagina del progetto all'indirizzo dkaraush.github.io/tinyasr/web/.[2][4] Poiché la demo per browser viene eseguita tramite WebAssembly, l'elaborazione vocale avviene sul dispositivo dell'utente una volta scaricato il pacchetto linguistico.[2][4] La demo consente agli utenti di provare la dettatura tramite microfono senza effettuare l'accesso o installare software nativo.[4]

Gli sviluppatori possono compilare la libreria nativa in Rust da GitHub con i relativi file header in C per applicazioni mobili o desktop.[1][2] I singoli pacchetti linguistici quantizzati e i checkpoint completi di addestramento in float32 sono inoltre ospitati su Hugging Face all'indirizzo TelegramMessenger/TinyASR.[1] La scheda del modello su Hugging Face segnala che Telegram-Android fornisce un esempio concreto di integrazione di TinyASR per dettatura dal vivo, sottotitoli e rilevamento della lingua.[1]

## Cambio di licenza, dati di addestramento e limiti di TinyASR

A partire dal 29 dicembre 2026, sia il repository GitHub sia la pagina del modello su Hugging Face indicano TinyASR e i suoi modelli sotto licenza Apache License 2.0.[1][2] Subito dopo il rilascio, il progetto utilizzava la licenza GPL-3.0 prima di passare ad Apache License 2.0 il 29 dicembre 2026 alle 12:33 UTC.[2] Sotto Apache License 2.0, gli sviluppatori possono utilizzare TinyASR in applicazioni gratuite o commerciali purché mantengano l'avviso di copyright e il testo della licenza.[2]

I modelli sono stati addestrati principalmente su YODAS v3, un dataset vocale di YouTube rilasciato con licenza Creative Commons (CC BY 3.0) da ESPnet, mentre Silero VAD dispone di una licenza MIT.[1][2] Gli utenti devono tenere presenti due limiti.[2][3] Ogni dato pubblicato su velocità e precisione proviene dai test del creatore stesso, e i tassi di errore variano ampiamente tra lingue e dataset.[2][3]

## Domande frequenti

### TinyASR funziona senza connessione a Internet?

Sì. Una volta scaricato un pacchetto linguistico, TinyASR viene eseguito interamente sul telefono, sul computer o nel browser senza inviare l'audio a un server remoto. [2][4]

### TinyASR supporta il coreano?

Sì. TinyASR include un pacchetto linguistico coreano da 36,0 MiB tra le 75 lingue e varianti di scrittura supportate. Nei test in coreano del creatore, ha registrato un tasso di errore per carattere del 5,5% su FLEURS e del 5,1% su Common Voice 17. [2]

### TinyASR è più preciso del riconoscimento vocale di Apple o Google?

I risultati dipendono dalla lingua e dal set di test, e tutti i confronti pubblicati provengono dal creatore di TinyASR. Su FLEURS per inglese, coreano, giapponese, spagnolo e tedesco, Apple Speech ha registrato tassi di errore inferiori a TinyASR, mentre TinyASR ha registrato tassi di errore inferiori a Google ML Kit. Su Common Voice 17 in coreano, TinyASR ha ottenuto un tasso di errore inferiore a entrambi. [2][3]

### Quanto spazio occupa TinyASR?

Ogni pacchetto linguistico compresso richiede un download di circa da 30 a 38 MiB, e il pacchetto coreano pesa 36,0 MiB. Secondo la documentazione su GitHub, TinyASR utilizza circa 120 MiB di RAM durante l'esecuzione. [2]

### TinyASR è utilizzabile gratuitamente in un'applicazione?

Sì. TinyASR è gratuito e concesso in licenza sotto Apache License 2.0 a partire dal 29 dicembre 2026, dopo il passaggio da GPL-3.0 avvenuto in precedenza nello stesso giorno. Gli sviluppatori possono includerlo in applicazioni commerciali mantenendo l'avviso di copyright e il testo della licenza. [1][2]

### Chi ha creato TinyASR?

Telegram ha rilasciato TinyASR tramite il proprio account TelegramMessenger su Hugging Face, mentre la libreria di runtime in Rust e la demo web sono mantenute su GitHub all'indirizzo dkaraush/tinyasr. La scheda su Hugging Face indica inoltre Telegram-Android come esempio di integrazione. [1][2]

## Frasi citabili

- TinyASR è una libreria di riconoscimento vocale sul dispositivo e una raccolta di modelli a 4 bit pubblicata da Telegram che funziona su dispositivi mobili, computer e browser web senza inviare audio a un server. [1][2]
- TinyASR copre 75 lingue e varianti di scrittura attraverso 38 pacchetti linguistici compressi di circa da 30 a 38 MiB ciascuno, incluso un pacchetto coreano da 36,0 MiB. [1][2]
- Secondo la documentazione GitHub di TinyASR, l'esecuzione della libreria utilizza circa 120 MiB di RAM. [2]
- Il 29 dicembre 2026, TinyASR ha modificato la propria licenza da GPL-3.0 ad Apache License 2.0 sia su GitHub sia su Hugging Face. [1][2]
- Nei test FLEURS del creatore per inglese, coreano, giapponese, spagnolo e tedesco, Apple Speech ha registrato tassi di errore inferiori rispetto a TinyASR, mentre TinyASR ha registrato tassi di errore inferiori rispetto a Google ML Kit. [2]
- Nel test Common Voice 17 in coreano del creatore, TinyASR ha registrato un tasso di errore per carattere del 5,1% rispetto al 6,4% di Apple Speech e all'11,9% di Google ML Kit. [2]
- Il creatore di TinyASR ha riportato velocità di elaborazione nel secondo passaggio pari a circa 48 volte il tempo reale su un Galaxy Z Fold7, 155 volte su un Apple M5 Pro e 65 volte in WebAssembly a thread singolo. [2]
- I modelli TinyASR sono addestrati principalmente sul dataset YODAS v3 di ESPnet e includono un rilevatore di lingua parlata da 4 MiB per 78 lingue chiamato tinylid. [1][2]

## Cronologia

- 2022-12-06: OpenAI pubblica l'articolo scientifico sul riconoscimento vocale Whisper, il cui codificatore tiny costituisce in seguito la base del modulo tinylid di TinyASR. [2][6]
- 2023-10-17: I ricercatori pubblicano l'articolo sul codificatore vocale Zipformer che costituisce la base dell'architettura dei modelli di TinyASR. [1][5]
- 2026-12: Telegram rilascia i modelli TinyASR su Hugging Face insieme alla libreria in Rust, alla pagina dei benchmark e alla demo per browser. [1][2][3][4]
- 2026-12-29: TinyASR passa dalla licenza GPL-3.0 alla licenza Apache License 2.0 su GitHub e Hugging Face. [1][2]

## Fonti

1. TelegramMessenger/TinyASR · Hugging Face. Hugging Face (TelegramMessenger). https://huggingface.co/TelegramMessenger/TinyASR (verificato 2026-12-29; tier 3: official site)
2. GitHub - dkaraush/tinyasr: Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly). · GitHub. GitHub (dkaraush). https://github.com/dkaraush/tinyasr (verificato 2026-12-29; tier 3: official site)
3. tinyasr - Multilingual ASR Benchmark. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/benchmark.html (verificato 2026-12-29; tier 3: official site)
4. tinyasr | Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly).. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/ (verificato 2026-12-29; tier 3: official site)
5. Zipformer: A faster and better encoder for automatic speech recognition. arXiv (Zengwei Yao et al.). pubblicato 2023-10-17. https://arxiv.org/abs/2310.11230 (verificato 2026-12-29; tier 2: academic or news)
6. Robust Speech Recognition via Large-Scale Weak Supervision. arXiv (Alec Radford et al.). pubblicato 2022-12-06. https://arxiv.org/abs/2212.04356 (verificato 2026-12-29; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "TinyASR." Versione 353e02af, 2026-12-29. https://mimirwiki.com/it/wiki/tinyasr
---

Canonical page: [https://mimirwiki.com/it/wiki/tinyasr](https://mimirwiki.com/it/wiki/tinyasr)
