---
title: "FTLC (Faster Than Light Compiler)"
subtitle: "Compilatore C23 e C++23 a processo singolo rilasciato da Rysana, Inc. nel dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/ftlc
language: it
page_class: entity
revision_sha256: 4e4ac12752e92f2b1b49deab85c55bfcb3f2b4ddd1bb6d96e548f27a6faef1df
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/it/wiki/ftlc.md
  txt: https://mimirwiki.com/it/wiki/ftlc.txt
  json: https://mimirwiki.com/it/wiki/ftlc.json
  jsonld: https://mimirwiki.com/it/wiki/ftlc.jsonld
translations:
  en: https://mimirwiki.com/wiki/ftlc
  ko: https://mimirwiki.com/ko/wiki/ftlc
  ja: https://mimirwiki.com/ja/wiki/ftlc
  zh: https://mimirwiki.com/zh/wiki/ftlc
  es: https://mimirwiki.com/es/wiki/ftlc
  de: https://mimirwiki.com/de/wiki/ftlc
  fr: https://mimirwiki.com/fr/wiki/ftlc
  pt: https://mimirwiki.com/pt/wiki/ftlc
  ru: https://mimirwiki.com/ru/wiki/ftlc
  hi: https://mimirwiki.com/hi/wiki/ftlc
  ar: https://mimirwiki.com/ar/wiki/ftlc
---

> Canonical page: [https://mimirwiki.com/it/wiki/ftlc](https://mimirwiki.com/it/wiki/ftlc)

# FTLC (Faster Than Light Compiler)

> FTLC (Faster Than Light Compiler) è un compilatore C23 e C++23 libero con licenza MIT di Rysana, Inc. che converte il codice sorgente in un eseguibile statico in un unico processo, leggendo gli header una sola volta e omettendo assemblatore e linker separati. Rysana dichiara compilazioni in media 405x più veloci di GCC 16 con `-O3` (media geometrica) su progetti selezionati, mentre Daniel Lemire, docente di informatica che lo ha testato in modo indipendente, ha misurato compilazioni 41x più veloci di GCC su un core e codice generato più lento dell'8% in media su 13 librerie. Al 2026-12-27 solo Linux x86-64 è stabile, mentre il linking di librerie precompilate e AddressSanitizer non sono supportati.

FTLC (Faster Than Light Compiler) è un compilatore C23 e C++23 open source pubblicato da Rysana, Inc. sotto licenza MIT con un'eccezione di runtime. Compila congiuntamente tutti i file sorgente in un unico comando, legge ogni header una sola volta, include le proprie librerie standard C e C++ ed emette un eseguibile statico all'interno di un singolo processo, senza un assemblatore o un linker separati. La prima versione pubblica, la 0.4.22, è apparsa il 2026-12-25, seguita dalla 0.4.28 il 2026-12-27. Al 2026-12-27, solo Linux x86-64 è contrassegnato come stabile, mentre altri quattro target rimangono sperimentali.

**Noto anche come:** FTLC, Faster Than Light Compiler

## Fatti chiave

- **Sviluppatore:** Rysana, Inc. [10]
- **Prima e ultima versione:** 0.4.22 (2026-12-25); 0.4.28 (2026-12-27) (al 2026-12-27) [5]
- **Licenza:** MIT con eccezione di runtime (parti matematiche Apache-2.0 WITH LLVM-exception) [10]
- **Piattaforma stabile:** Solo Linux x86-64 (altri 4 target sperimentali) (al 2026-12-27) [4]
- **Test di compilazione esterno (Lemire, 13 librerie):** 4,1 s contro 169 s per GCC 16.2 (1 core, 41x) [7]

## Dati essenziali

- **Nome completo:** Faster Than Light Compiler (FTLC) [1]
- **Entità giuridica:** Rysana, Inc. [10]
- **Repository:** github.com/rysana-os/ftlc [2]
- **Prima versione pubblica:** 0.4.22 (2026-12-25) [5]
- **Ultima versione:** 0.4.28 (2026-12-27) (al 2026-12-27) [5]
- **Linguaggi:** C23 (gnu23 predefinito) e C++23 [3]
- **Ottimizzazione predefinita:** -O3 (baseline Haswell su x86-64) [11]
- **Licenza:** MIT con eccezione di runtime [10]
- **Target stabile:** Linux x86-64 (al 2026-12-27) [4]
- **Target sperimentali:** Linux arm64, macOS (Apple silicon), Windows (x64), WebAssembly (WASI) (al 2026-12-27) [4]

## Architettura, sviluppatore e licenza di FTLC

FTLC è pubblicato da Rysana, Inc. tramite il suo repository GitHub `rysana-os/ftlc`, con il primo tag pubblico (`0.4.22`) datato 2026-12-25 e la versione `0.4.28` pubblicata il 2026-12-27.[2][5][10] La documentazione include una guida per agenti di programmazione IA; il compilatore accetta la sintassi delle opzioni di GCC (`CC=ftlc`, `CXX=ftlc`) e può stampare gli errori in formato JSON con `--diagnostics-format=json`.[6]

Le toolchain C e C++ tradizionali rianalizzano gli header per ogni unità di traduzione e passano i file intermedi attraverso eseguibili separati per preprocessore, compilatore, assemblatore e linker.[1] FTLC compila tutti i file sorgente insieme in un'unica invocazione, legge ogni header una sola volta, integra le proprie librerie C e C++ e scrive il codice macchina direttamente come eseguibile statico su Linux (oppure collegato esclusivamente alle librerie di sistema su macOS e Windows).[1][3] Sebbene la pagina del prodotto di Rysana descriva la pipeline come priva di "file oggetto", Daniel Lemire, professore presso l'Università del Québec (University of Quebec), ha osservato che passando `-c` il codice sorgente viene scritto all'interno dei file `.o`, per cui la generazione del codice macchina attende comunque la fase di linking.[1][7] L'ottimizzazione predefinita è `-O3`, e i programmi compilati per x86-64 hanno come target i processori Haswell (2013) o successivi, salvo diversa indicazione tramite `-march`.[11]

FTLC è distribuito sotto licenza MIT con un'eccezione di runtime che stabilisce che i programmi compilati non recano alcun avviso o condizione derivante dalla licenza di FTLC.[10] Alcune funzioni matematiche nel runtime derivano da LLVM libc e Arm Optimized Routines sotto `Apache-2.0 WITH LLVM-exception`, che analogamente esenta l'output compilato dall'obbligo di riportare avvisi di attribuzione.[10]

## Confronto delle misurazioni di compilazione e runtime di FTLC

I dati di velocità pubblicati per FTLC variano ampiamente in base al codice compilato, alla versione di FTLC, al processore e al numero di thread assegnati agli altri compilatori.[1][7][8] Rysana riporta medie geometriche sui progetti da essa selezionati e mostra la compilazione di RocksDB in 1,98 secondi rispetto a GCC 16 e Clang 23 a singolo thread.[1] I tester indipendenti Daniel Lemire (Università del Québec) e Sean Pedersen hanno eseguito valutazioni separate il 2026-12-26 utilizzando rispettivamente le versioni 0.4.24 e 0.4.22.[7][8]

| Fonte | Versione e flag di FTLC | Compilatore confrontato e CPU | Configurazione thread | Risultato sui tempi di compilazione | Velocità del codice generato |
| --- | --- | --- | --- | --- | --- |
| Pagina prodotto Rysana[1] | Versione non specificata, `-O3` | GCC 16 (`-O3`), Clang 23 (RocksDB); CPU non specificata | GCC e Clang 1 thread (RocksDB); media geometrica sul set di progetti | 405x più veloce rispetto a GCC 16 (media geom.); RocksDB: 1,98 s contro GCC 19 min 7 s, Clang 15 min 57 s | 1,21x più veloce rispetto a GCC 16; binari 1,74x più piccoli (media geom.) |
| Daniel Lemire[7] | `0.4.24`, `-O3 -march=native` | GCC 16.2 (`-O3 -march=native`); Intel Xeon Gold 6548N (Linux) | 1 core (13 librerie in totale); testato anche su tutti i core | 1 core: 4,1 s contro 169 s (41x; per libreria da 15x a 72x); tutti i core: 2,4 s contro 75 s | Media 8% più lento rispetto a GCC 16.2; bug in CRoaring ~20x più lento |
| Sean Pedersen[8] | `0.4.22`, `-O3 -march=haswell` | GCC 16.2, Clang 23.1; container su laptop Intel i7-8550U | GCC e Clang 1 thread (5 programmi) | SQLite: 1,0 s contro GCC 68 s, Clang 23 s; intervallo da 23x a 128x contro GCC, da 13x a 58x contro Clang | Mista, sostanzialmente simile (es. elaborazione stringhe Lua 144 ms contro 208 ms; LZ4 412 contro 406 MB/s) |

Lemire ha inoltre verificato GCC 16.2 con ottimizzazione disattivata (`-O0`) sulle stesse 13 librerie: GCC ha impiegato 78 secondi, mentre FTLC completamente ottimizzato è rimasto 19 volte più veloce.[7] Ha concluso: "Oggi non distribuirei software compilato con FTLC", definendo al contempo "impressionante" un compilatore che compila 40 volte più velocemente di GCC con codice più lento in media solo dell'8%.[7] Il sito di notizie MACCUS ha confrontato entrambi i test esterni con i dati di Rysana il 2026-12-27.[9]

## Supporto per piattaforme e architetture di FTLC

Sebbene il titolo promozionale di Rysana citi x86-64, arm64 e WebAssembly su Linux, macOS e Windows, il file `docs/targets.md` del repository assegna diversi livelli di stabilità a ciascuna piattaforma.[1][4] Ogni target viene distribuito come un proprio eseguibile del compilatore, senza alcun flag `-target` per la compilazione incrociata.[4] La documentazione definisce "sperimentale" una piattaforma che supera la suite di test interna di FTLC pur avendo ricevuto un utilizzo reale limitato.[4]

| Piattaforma target | Stato (al 2026-12-27) | Metodo di distribuzione |
| --- | --- | --- |
| Linux x86-64 | Stabile | Binario rilasciato[4] |
| Linux arm64 | Sperimentale | Binario rilasciato[4] |
| macOS (Apple silicon) | Sperimentale | Binario rilasciato[4] |
| Windows (x64) | Sperimentale | Binario rilasciato[4] |
| WebAssembly (WASI) | Sperimentale | Compilato da `src/`[4] |

## Funzionalità non supportate, compatibilità e bug di FTLC

FTLC documenta le omissioni intenzionali rispetto a GCC e Clang in `docs/differences.md`.[3] Le librerie precompilate `.o`, `.a` e `.so` non possono essere collegate (pertanto i flag di dipendenza come `-lz` o `-lssl` falliscono a meno che i file sorgente delle dipendenze non vengano passati sulla riga di comando), e le librerie condivise non sono supportate (`dlopen` restituisce null).[3][6] Sono assenti OpenMP, la copertura del codice (`--coverage`) e i sanitizer diversi da `-fsanitize=undefined` (il che significa assenza di AddressSanitizer).[3] Le lacune nel linguaggio e nella libreria standard includono `std::wregex` (errore di compilazione), i moduli C++20 oltre `import std;` e `import std.compat;`, le funzioni di Bessel, `iconv`, le grammatiche regex POSIX (che sollevano eccezioni a runtime), la risoluzione DNS tramite `getaddrinfo` su Linux (solo indirizzi numerici, `localhost` e `/etc/hosts`) ed eseguibili privi di randomizzazione PIE su Linux e Windows.[3]

Nei test di Daniel Lemire del 2026-12-26, cinque delle sue librerie sono state compilate senza alcuna modifica: `EWAHBoolArray`, `fast_double_parser`, `fastmod`, `streamvbyte` e `xor_singleheader`; le altre hanno richiesto un piccolo script wrapper o la modifica di alcune righe.[7] Il numero di test superati riportato da Lemire per le suite di test è stato: `fast_float` 19 su 19, `ada` 386 su 462, `simdutf` 93 su 96, `simdjson` 156 su 180 e `CRoaring` 15 su 27.[7] La maggior parte dei test mancanti è dipesa dal rifiuto di FTLC di compilare i relativi programmi di test (ad esempio, due programmi `ada` non compilati rappresentavano 76 test).[7] Un test di `simdjson` che simulava un errore di allocazione della memoria è stato compilato ma ha restituito un risultato errato, mentre due test che verificavano il rifiuto di codice non valido sono falliti.[7] Separatamente, un benchmark sulla dimensione dell'intersezione in `CRoaring` è risultato circa 20 volte più lento con FTLC (33 ms contro 1,6 ms su GCC 16.2) a causa di un bug nel modo in cui FTLC codifica le istruzioni a 128 bit.[7] Lemire ha scritto una patch di prova per il problema, portando `CRoaring` nel suo complesso da una lentezza del 20% rispetto a GCC a una velocità superiore del 4%.[7]

## Domande frequenti

### Perché FTLC compila più velocemente di GCC o Clang?

FTLC compila tutti i file sorgente di un comando insieme all'interno di un unico processo, legge ogni file header una sola volta e omette le fasi separate di assemblatore e linker. Ciò evita l'analisi ripetuta degli header condivisi e la scrittura di file oggetto intermedi. [1][3]

### In quali condizioni è stato ottenuto il dato sulla velocità di compilazione 405x di FTLC?

La pagina del prodotto di Rysana indica 405x come media geometrica su un proprio insieme di progetti, confrontata con GCC 16 a `-O3`, senza specificare il processore o la versione di FTLC. L'esempio di RocksDB (1,98 secondi per FTLC, 19 minuti e 7 secondi per GCC 16, 15 minuti e 57 secondi per Clang 23) ha eseguito GCC e Clang su un singolo thread. Nel test indipendente su singolo core condotto da Daniel Lemire su 13 librerie, il guadagno rispetto a GCC è stato di 41x. [1][7]

### FTLC è pronto per il software in produzione?

Daniel Lemire, che ha testato la versione 0.4.24 il 2026-12-26, ha scritto: "Oggi non distribuirei software compilato con FTLC". FTLC si è rifiutato di compilare alcuni dei suoi programmi di test, un test di `simdjson` ha fornito un risultato errato e un'operazione di `CRoaring` è risultata circa 20 volte più lenta a causa di un bug. Al 2026-12-27 solo Linux x86-64 è classificato come stabile, mentre AddressSanitizer e le librerie condivise non sono supportati. [3][4][7]

### Quali sistemi operativi e CPU supporta FTLC?

Al 2026-12-27, Linux x86-64 è l'unico target stabile. Linux arm64, macOS su Apple silicon, Windows (x64) e WebAssembly (WASI, compilato dai sorgenti) sono classificati come sperimentali, il che significa che superano i test interni di FTLC ma hanno un utilizzo reale limitato. Ogni target utilizza il proprio binario senza alcun flag `-target`. [4]

### FTLC è utilizzabile gratuitamente?

Sì. FTLC è rilasciato sotto licenza MIT da Rysana, Inc. con un'eccezione di runtime affinché i programmi compilati non rechino alcun avviso o condizione di licenza. Il codice matematico integrato proveniente da LLVM libc e Arm Optimized Routines utilizza `Apache-2.0 WITH LLVM-exception`, che prevede la medesima esenzione per l'output compilato. [10]

### FTLC può collegare librerie precompilate?

No. FTLC collega esclusivamente il codice che compila esso stesso, pertanto i file precompilati `.o`, `.a` e `.so` e i flag come `-lz` o `-lssl` generano errori. Le librerie da cui il programma dipende devono essere compilate dai sorgenti insieme al programma stesso. [3][6]

## Frasi citabili

- La prima versione pubblica di FTLC, la 0.4.22, è stata pubblicata il 2026-12-25, mentre la versione 0.4.28 è apparsa il 2026-12-27. [5]
- FTLC è concesso in licenza sotto licenza MIT da Rysana, Inc. con un'eccezione di runtime che esenta gli eseguibili compilati dai requisiti di avviso. [10]
- Al 2026-12-27, Linux x86-64 è l'unico target stabile di FTLC, mentre Linux arm64, macOS su Apple silicon, Windows x64 e WebAssembly WASI sono sperimentali. [4]
- Rysana riporta una compilazione 405x più veloce in media geometrica e un'esecuzione 1,21x più veloce rispetto a GCC 16 `-O3`, oltre a una compilazione di RocksDB in 1,98 secondi rispetto a GCC 16 a singolo thread (19 min 7 s). [1]
- Daniel Lemire ha misurato FTLC 0.4.24 a 4,1 secondi contro i 169 secondi di GCC 16.2 (41x) su un singolo core Intel Xeon Gold 6548N attraverso 13 librerie, con codice generato più lento dell'8% in media. [7]
- Sean Pedersen ha misurato FTLC 0.4.22 nella compilazione di SQLite in 1,0 secondo contro i 68 secondi di GCC 16.2 a singolo thread e i 23 secondi di Clang 23.1 a singolo thread su un laptop i7-8550U. [8]
- FTLC non può collegare file `.o`, `.a` o `.so` precompilati ed è privo di OpenMP, AddressSanitizer, `std::wregex`, output di librerie condivise e risoluzione DNS su Linux. [3]
- Cinque delle librerie di Daniel Lemire sono state compilate con FTLC 0.4.24 senza alcuna modifica; le altre hanno richiesto uno script wrapper o piccole modifiche. [7]

## Cronologia

- 2026-12-25: Rysana, Inc. pubblica FTLC 0.4.22, la prima versione pubblica su GitHub. [5]
- 2026-12-26: Viene rilasciato FTLC 0.4.24; Daniel Lemire e Sean Pedersen pubblicano benchmark indipendenti sul compilatore. [5][7][8]
- 2026-12-27: FTLC 0.4.28 viene rilasciato su GitHub e MACCUS riporta i risultati dei benchmark esterni. [5][9]

## Fonti

1. FTLC - Rysana. Rysana, Inc.. https://rysana.com/ftlc (verificato 2026-12-27; tier 3: official site)
2. rysana-os/ftlc repository README. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc (verificato 2026-12-27; tier 3: official site)
3. How FTLC differs from GCC and Clang. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/differences.md (verificato 2026-12-27; tier 3: official site)
4. Targets. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/targets.md (verificato 2026-12-27; tier 3: official site)
5. FTLC releases. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/releases (verificato 2026-12-27; tier 3: official site)
6. FTLC for coding agents. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/agents.md (verificato 2026-12-27; tier 3: official site)
7. A C++ compiler that is 40 times faster than GCC. Daniel Lemire's blog. pubblicato 2026-12-26. https://lemire.me/blog/2026/12/26/a-c-compiler-that-is-40-times-faster-than-gcc/ (verificato 2026-12-27; tier 2: academic or news)
8. C++. Sean's Blog. pubblicato 2026-12-26. https://seanpedersen.github.io/posts/c-plus-plus/ (verificato 2026-12-27; tier 2: academic or news)
9. FTLC compiles C++ 41 times faster than GCC because AI agents kept waiting. MACCUS. pubblicato 2026-12-27. https://maccus.fr/en/ftlc-compiler-ai-agents/ (verificato 2026-12-27; tier 2: academic or news)
10. FTLC LICENSE. Rysana, Inc. (GitHub). https://raw.githubusercontent.com/rysana-os/ftlc/master/LICENSE (verificato 2026-12-27; tier 3: official site)
11. Start here. Rysana, Inc. (GitHub). https://github.com/rysana-os/ftlc/blob/master/docs/start-here.md (verificato 2026-12-27; tier 3: official site)

## Cita questa pagina

Mimirwiki. "FTLC (Faster Than Light Compiler)." Versione 4e4ac127, 2026-12-27. https://mimirwiki.com/it/wiki/ftlc
---

Canonical page: [https://mimirwiki.com/it/wiki/ftlc](https://mimirwiki.com/it/wiki/ftlc)
