---
title: "Dither (linguaggio di programmazione)"
subtitle: "Linguaggio per disegno e suono su CPU e GPU"
canonical_url: https://mimirwiki.com/it/wiki/dither-lang
language: it
page_class: entity
revision_sha256: c51727ec72128f6aee5d8dc17573f4a502616c0cc74a514419e09e30e1054918
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/dither-lang.md
  txt: https://mimirwiki.com/it/wiki/dither-lang.txt
  json: https://mimirwiki.com/it/wiki/dither-lang.json
  jsonld: https://mimirwiki.com/it/wiki/dither-lang.jsonld
translations:
  en: https://mimirwiki.com/wiki/dither-lang
  ko: https://mimirwiki.com/ko/wiki/dither-lang
  ja: https://mimirwiki.com/ja/wiki/dither-lang
  zh: https://mimirwiki.com/zh/wiki/dither-lang
  es: https://mimirwiki.com/es/wiki/dither-lang
  de: https://mimirwiki.com/de/wiki/dither-lang
  fr: https://mimirwiki.com/fr/wiki/dither-lang
  pt: https://mimirwiki.com/pt/wiki/dither-lang
  ru: https://mimirwiki.com/ru/wiki/dither-lang
  hi: https://mimirwiki.com/hi/wiki/dither-lang
  ar: https://mimirwiki.com/ar/wiki/dither-lang
---

> Canonical page: [https://mimirwiki.com/it/wiki/dither-lang](https://mimirwiki.com/it/wiki/dither-lang)

# Dither (linguaggio di programmazione)

> Dither è un linguaggio di programmazione creato da Lingdong Huang presso il MIT Media Lab per realizzare programmi grafici e sonori eseguibili sia su CPU che su GPU. I programmatori possono eseguire lo stesso codice direttamente in modalità interpretata oppure convertirlo in C o JavaScript al termine dello sviluppo. Dither compila il codice direttamente in shader, piccoli programmi eseguiti su una scheda grafica, e supporta Windows, macOS, Linux e i browser web. Chiunque può testare Dither senza installarlo tramite un editor online nel browser, e lo sviluppatore dichiara che Dither è ancora in fase di sviluppo attivo con alcune parti incomplete.

Dither è un linguaggio di programmazione progettato per la programmazione creativa (creative coding), ovvero la scrittura di programmi che disegnano immagini e generano suoni. Lingdong Huang, del gruppo Future Sketches presso il MIT Media Lab, sviluppa Dither dal 2025. I programmatori possono eseguire il codice Dither direttamente senza compilazione oppure convertirlo in C, JavaScript o shader per schede grafiche.

**Noto anche come:** dither-lang, linguaggio Dither, LingDong Dither

## Fatti chiave

- **Creatore:** Lingdong Huang (MIT Media Lab, gruppo Future Sketches) [7]
- **Prima versione binaria:** v0.0.1 (11 agosto 2025) [3]
- **Ultima versione:** v0.0.4 (5 ottobre 2026) (al 2026-12-30) [3]
- **Piattaforme supportate:** Windows, macOS, Linux e browser web [2]
- **Destinazioni di esecuzione:** Macchina virtuale Dither, C, JavaScript/HTML e shader GPU [2]
- **Stato dello sviluppo:** In fase di sviluppo attivo; alcuni componenti non sono completamente funzionanti (al 2026-12-30) [2]

## Dati essenziali

- **Nome:** Dither (dither-lang) [2]
- **Sviluppatore:** Lingdong Huang [1]
- **Gruppo di ricerca:** Gruppo Future Sketches, MIT Media Lab [7]
- **Scopo:** Programmazione creativa per grafica visiva e suono [1]
- **Prima versione binaria:** v0.0.1 (11 agosto 2025) [3]
- **Ultima versione:** v0.0.4 (5 ottobre 2026) (al 2026-12-30) [3]
- **Estensione dei file:** .dh [2]
- **Modalità di esecuzione:** Interpretata (Dither VM) e compilata (C, JavaScript) [2]
- **Supporto GPU:** Compila il codice Dither direttamente in shader [2]
- **Piattaforme:** Windows, macOS, Linux e browser web [2]
- **Strumenti per browser:** Editor di testo online ed editor a blocchi [1]
- **Licenza del repository:** Nessuna indicata su GitHub (al 2026-12-30) [2]

## Che cos'è Dither

Dither è un linguaggio di programmazione creato per la programmazione creativa (creative coding), ovvero la realizzazione di arte visiva, grafica interattiva e suono tramite il codice.[1][2] Lingdong Huang sta sviluppando Dither come studente al primo anno di master nel gruppo Future Sketches presso il MIT Media Lab.[1][7] Huang ha conseguito una laurea di primo livello (bachelor's degree) in informatica e arte presso la Carnegie Mellon University nel 2019.[7]

Il gruppo Future Sketches studia il software come materiale per l'arte e il design e sviluppa strumenti per la programmazione creativa.[8] Secondo il sito web di Dither, i programmatori possono eseguire il codice Dither immediatamente senza una fase di compilazione, oppure convertire il codice finito in C o JavaScript.[1][2] I programmatori possono anche scrivere nello stesso linguaggio gli shader, che sono piccoli programmi eseguiti su una scheda grafica (GPU).[1][2]

Il sito web ufficiale di Dither afferma che la sintassi risulta familiare a chi proviene da linguaggi simili al C.[1] Il sito introduce Dither con l'esempio di output su una singola riga `io.println("hello world from dither!")`.[1]

## Caratteristiche di Dither

La documentazione di Dither elenca cinque scelte progettuali fondamentali compiute dal suo creatore.[1][2]

- **Scelta tra interpretato e compilato:** i programmatori possono eseguire il codice direttamente in modalità interpretata durante la modifica, per poi tradurlo in C o JavaScript una volta terminato.[2]
- **Inferenza di tipo:** Dither rileva automaticamente il tipo di dato di ciascuna variabile, evitando ai programmatori di dover scrivere etichette di tipo su ogni variabile.[1][2]
- **Matematica vettoriale e matriciale integrata:** le operazioni su vettori e matrici (griglie numeriche utilizzate per posizioni 2D e 3D) sono integrate nella sintassi.[1][2]
- **Librerie per pixel e suono:** le librerie standard si concentrano sulla visualizzazione dei pixel sullo schermo e sull'invio dell'audio agli altoparlanti.[1][2]
- **Editor per browser:** il sito ufficiale offre un editor di codice online e un editor in stile Scratch in cui gli utenti trascinano e collegano blocchi.[1]

Dietro le quinte, Dither converte innanzitutto il codice sorgente in una rappresentazione intermedia di livello inferiore.[2] Successivamente, Dither traduce tale codice intermedio in C o JavaScript, oppure lo esegue direttamente all'interno della macchina virtuale Dither (un programma che esegue il codice passo dopo passo).[2]

## Come eseguire Dither

Gli utenti possono provare Dither senza installare software aprendo l'editor di codice online o l'editor a blocchi sul sito web ufficiale di Dither.[1][2] Per l'uso in locale, il creatore distribuisce strumenti a riga di comando per macOS, Windows e Linux, oltre a un'applicazione desktop per macOS chiamata `DitherIDE`.[3]

La tabella seguente elenca le quattro opzioni principali a riga di comando documentate nel repository di Dither.[2]

| Comando | Funzione |
| --- | --- |
| `dither -x file.dh` | Esegue direttamente in modalità interpretata sulla macchina virtuale Dither |
| `dither -xvt c file.dh` | Traduce in C ed esegue (richiede un compilatore C come GCC, Clang o MSVC) |
| `dither -xvt html file.dh` | Traduce in JavaScript e avvia un server locale per l'esecuzione in un browser web |
| `dither -i` | Apre una shell interattiva per inserire il codice una riga alla volta |

La compilazione di Dither dal codice sorgente richiede un compilatore C/C++ (GCC, Clang o MSVC) e Node.js versione 18 o superiore, secondo la guida allo sviluppo del repository.[4] L'esecuzione in locale di applicazioni grafiche compilate dal codice sorgente richiede inoltre la compilazione di un sottosistema di gestione delle finestre (windowing backend) specifico per la piattaforma, come Cocoa su macOS o X11/GLX su Linux.[4]

## Grafica e suono in Dither

Dither mappa le funzionalità hardware come la grafica e l'audio sulle interfacce di programmazione native di ciascun sistema operativo, mantenendo al contempo un'unica interfaccia coerente in Dither.[2] Il sito web ufficiale mostra quattro moduli creativi principali: disegno 2D (`std/drw`), uscita audio diretta (`std/snd`), rendering 3D accelerato tramite GPU (`std/rdr`) e shader di frammento (fragment shader) su GPU (`std/frag`).[1] Il sito web osserva che il modulo di disegno 2D utilizza comandi simili a Processing, un altro strumento concepito per la programmazione visiva.[1]

Il repository di Dither include file `.dh` di esempio nella cartella `examples` che riguardano il disegno interattivo (`mousepaint.dh`), il suono (`piano.dh`), l'illuminazione (`light2d.dh`) e la retinatura digitale o dithering (`odither.dh`).[5] Il creatore Lingdong Huang mantiene inoltre un repository GitHub separato chiamato `dither-sketches`, contenente scene 3D, giochi e paesaggi generativi scritti in Dither.[2][6]

## Stato dello sviluppo e versioni di Dither

Lingdong Huang dichiara all'inizio del file README di Dither che il linguaggio è in fase di sviluppo attivo e che alcuni componenti non sono ancora completamente funzionanti.[2] La pagina delle versioni su GitHub registra quattro rilasci binari tra agosto 2025 e ottobre 2026.[3]

- **v0.0.1 (11 agosto 2025):** prima versione sperimentale a riga di comando per macOS, Windows e Linux.[3]
- **v0.0.2 (13 novembre 2025):** aggiunta la shell interattiva `-i`, rinominate le librerie standard ed estese le macro.[3]
- **v0.0.3 (3 aprile 2026):** introdotto un pacchetto sperimentale da 8 MB comprendente un IDE desktop per macOS e gli strumenti a riga di comando.[3]
- **v0.0.4 (5 ottobre 2026):** ultima versione binaria al 30 dicembre 2026, che fornisce gli strumenti CLI per macOS, Windows e Linux e `DitherIDE` per macOS.[3]

Al 30 dicembre 2026, il repository GitHub di Dither non indica alcuna licenza software.[2]

## Domande frequenti

### Che cos'è Dither?

Dither è un linguaggio di programmazione concepito per la programmazione creativa (creative coding), che consente agli utenti di scrivere programmi per disegnare immagini e produrre suoni. Supporta l'esecuzione diretta del codice in modalità interpretata, la compilazione in C o JavaScript e la compilazione del codice in shader per GPU. [1][2]

### Chi ha creato Dither?

Lingdong Huang ha creato Dither come studente al primo anno di master nel gruppo Future Sketches presso il MIT Media Lab. Huang si è laureato alla Carnegie Mellon University nel 2019 in informatica e arte. [1][7][8]

### Come posso provare Dither senza installarlo?

Chiunque può provare Dither in un browser web utilizzando l'Online Editor o il Blocks Editor in stile Scratch sul sito web ufficiale di Dither. Gli utenti possono modificare programmi di esempio ed eseguirli direttamente sulla pagina senza scaricare file. [1][2]

### Dither può essere eseguito sulla GPU?

Sì, Dither compila il codice scritto in Dither direttamente in shader, che sono piccoli programmi eseguiti su una scheda grafica (GPU). Il sito web ufficiale mostra anche il rendering 3D accelerato tramite GPU insieme agli shader di frammento (fragment shader). [1][2]

### Quali sistemi supporta Dither?

Dither e le sue librerie standard funzionano su Windows, macOS, Linux e nei browser web. La versione v0.0.4 del 5 ottobre 2026 fornisce eseguibili binari a riga di comando per Windows, macOS e Linux, oltre all'applicazione desktop DitherIDE per macOS. [2][3]

### Dither è completato?

No, lo sviluppatore dichiara sulla pagina GitHub di Dither che il linguaggio è in fase di sviluppo attivo e presenta ancora componenti non completamente funzionanti. Al 30 dicembre 2026, l'ultima versione è la v0.0.4 del 5 ottobre 2026. [2][3]

## Frasi citabili

- Dither è un linguaggio di programmazione per la programmazione creativa sviluppato da Lingdong Huang nel gruppo Future Sketches presso il MIT Media Lab. [1][7]
- Dither traduce il codice sorgente in una forma intermedia che può essere eseguita direttamente sulla macchina virtuale Dither oppure compilata in C o JavaScript. [2]
- Dither compila il codice Dither direttamente in shader per schede grafiche e funziona con le sue librerie standard su Windows, macOS, Linux e nei browser web. [1][2]
- Dither include l'inferenza automatica dei tipi, operazioni integrate su vettori e matrici, librerie per pixel e audio, ed editor di testo e a blocchi basati su browser. [1][2]
- La prima versione binaria di Dither, v0.0.1, è stata pubblicata l'11 agosto 2025, mentre l'ultima versione, v0.0.4, è uscita il 5 ottobre 2026. [3]
- La compilazione di Dither dal codice sorgente richiede un compilatore C/C++ (GCC, Clang o MSVC) e Node.js v18 o versioni successive. [4]
- Lo sviluppatore di Dither dichiara che il linguaggio è in fase di sviluppo attivo con componenti incompleti e il repository GitHub non indica alcuna licenza al 30 dicembre 2026. [2]

## Cronologia

- 2025-08-11: Lingdong Huang pubblica la v0.0.1, la prima versione binaria sperimentale a riga di comando di Dither. [3]
- 2025-11-13: Dither v0.0.2 aggiunge la shell interattiva -i e librerie standard aggiornate. [3]
- 2026-04-03: Dither v0.0.3 introduce un pacchetto sperimentale comprendente un IDE desktop per macOS e gli strumenti CLI. [3]
- 2026-10-05: Dither v0.0.4 distribuisce gli eseguibili binari a riga di comando per macOS, Windows e Linux insieme a DitherIDE per macOS. [3]

## Fonti

1. Dither: a programming language for creative coding. Lingdong Huang. https://dither-lang.netlify.app/ (verificato 2026-12-30; tier 3: official site)
2. LingDong-/dither-lang: A New Language for Creative Coding. GitHub. pubblicato 2026-12-29. https://github.com/LingDong-/dither-lang (verificato 2026-12-30; tier 3: official site)
3. Releases · LingDong-/dither-lang. GitHub. pubblicato 2026-10-05. https://github.com/LingDong-/dither-lang/releases (verificato 2026-12-30; tier 3: official site)
4. dither-lang/DEVELOPMENT.md. GitHub. https://github.com/LingDong-/dither-lang/blob/main/DEVELOPMENT.md (verificato 2026-12-30; tier 3: official site)
5. dither-lang/examples. GitHub. https://github.com/LingDong-/dither-lang/tree/main/examples (verificato 2026-12-30; tier 3: official site)
6. LingDong-/dither-sketches: Sketches in the Dither Programming Language. GitHub. https://github.com/LingDong-/dither-sketches (verificato 2026-12-30; tier 3: official site)
7. Overview, Lingdong Huang. MIT Media Lab. https://www.media.mit.edu/people/lingdong/overview/ (verificato 2026-12-30; tier 2: academic or news)
8. Overview, Future Sketches. MIT Media Lab. https://www.media.mit.edu/groups/future-sketches/overview/ (verificato 2026-12-30; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Dither (linguaggio di programmazione)." Versione c51727ec, 2026-12-30. https://mimirwiki.com/it/wiki/dither-lang
---

Canonical page: [https://mimirwiki.com/it/wiki/dither-lang](https://mimirwiki.com/it/wiki/dither-lang)
