---
title: "Worm di Morris"
subtitle: "Il worm di Internet del 1988 e il suo codice, pubblicato nel 2026"
canonical_url: https://mimirwiki.com/it/wiki/morris-worm
language: it
page_class: concept
revision_sha256: 325043cc61a839d7b05105da993e5083ae511e616115882c833fda619c8e7186
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/morris-worm.md
  txt: https://mimirwiki.com/it/wiki/morris-worm.txt
  json: https://mimirwiki.com/it/wiki/morris-worm.json
  jsonld: https://mimirwiki.com/it/wiki/morris-worm.jsonld
translations:
  en: https://mimirwiki.com/wiki/morris-worm
  ko: https://mimirwiki.com/ko/wiki/morris-worm
  ja: https://mimirwiki.com/ja/wiki/morris-worm
  zh: https://mimirwiki.com/zh/wiki/morris-worm
  es: https://mimirwiki.com/es/wiki/morris-worm
  de: https://mimirwiki.com/de/wiki/morris-worm
  fr: https://mimirwiki.com/fr/wiki/morris-worm
  pt: https://mimirwiki.com/pt/wiki/morris-worm
  ru: https://mimirwiki.com/ru/wiki/morris-worm
  hi: https://mimirwiki.com/hi/wiki/morris-worm
  ar: https://mimirwiki.com/ar/wiki/morris-worm
---

> Canonical page: [https://mimirwiki.com/it/wiki/morris-worm](https://mimirwiki.com/it/wiki/morris-worm)

# Worm di Morris

> Il worm di Morris è stato un programma che si è replicato autonomamente agli albori di Internet il 2 novembre 1988, scritto da Robert Tappan Morris, studente post-laurea della Cornell University. Secondo le stime dell'FBI, in 24 ore colpì circa 6.000 dei 60.000 computer allora connessi. Non cancellò alcun file, ma rallentò le macchine fino a bloccarne molte. Morris fu condannato a tre anni di libertà vigilata, 400 ore di servizi socialmente utili e una multa di 10.050 dollari, evitando il carcere. Il codice sorgente originale è stato pubblicato il 28 dicembre 2026 ed è consultabile su Internet Archive.

Il worm di Morris è stato un programma capace di replicarsi da un computer all'altro che ha paralizzato gli albori di Internet nel novembre 1988. Fu scritto da Robert Tappan Morris, uno studente post-laurea presso la Cornell University. L'FBI stima che in 24 ore abbia colpito circa 6.000 dei circa 60.000 computer all'epoca collegati in rete. Il suo codice sorgente originale è rimasto inedito per 38 anni, fino alla sua pubblicazione il 28 dicembre 2026.

**Noto anche come:** Worm di Internet del 1988, Morris worm

## Fatti chiave

- **Diffusione:** 2 novembre 1988, in serata [2]
- **Computer colpiti:** Circa 6.000 su circa 60.000 connessi (stima dell'FBI) [2]
- **Costo di ripristino:** Da 200 a oltre 53.000 dollari per ciascuna sede [4]
- **Condanna:** Tre anni di libertà vigilata, 400 ore di servizi socialmente utili, multa di 10.050 dollari [4]
- **Conseguenza:** La prima squadra di risposta alle emergenze informatiche negli Stati Uniti [2]
- **Pubblicazione del codice sorgente:** 28 dicembre 2026, su Internet Archive [1]

## Dati essenziali

- **Nome:** Worm di Morris [2]
- **Tipo:** Worm informatico autoreplicante [10]
- **Autore:** Robert Tappan Morris [2]
- **Diffusione:** 2 novembre 1988, in serata [2]
- **Diffuso da:** Un computer del Massachusetts Institute of Technology [4]
- **Sistemi bersaglio:** Computer VAX e Sun-3 con versioni di Berkeley Unix [7]
- **Computer colpiti:** Circa 6.000 (stima dell'FBI) [2]
- **Costo di ripristino:** Da 200 a oltre 53.000 dollari per ciascuna sede [4]
- **Legge applicata:** Computer Fraud and Abuse Act del 1986 [2]
- **Condanna:** Tre anni di libertà vigilata, 400 ore di servizi socialmente utili, multa di 10.050 dollari [4]
- **Pubblicazione del codice sorgente:** 28 dicembre 2026, 17 file del 1988 su Internet Archive [6]

## Che cosa fece il worm di Morris nel novembre 1988

Il worm di Morris iniziò a diffondersi da un computer del Massachusetts Institute of Technology (MIT) nella serata del 2 novembre 1988.[2][4] L'FBI stima che nell'arco di 24 ore abbia colpito circa 6.000 dei circa 60.000 computer connessi a Internet.[2] Un worm è un programma che si diffonde in modo autonomo, senza allegarsi a un altro programma.[2][10]

Il worm raggiunse Harvard, Princeton, Stanford, la Johns Hopkins, la NASA e il Lawrence Livermore National Laboratory.[2] Non danneggiò né cancellò alcun file, ma rallentò i computer fino a renderne molti inutilizzabili, mentre la posta elettronica subì ritardi di giorni.[2][4]

La maggior parte dei computer fu ripulita dal worm entro 48-72 ore.[7] Un tribunale quantificò in seguito i costi tra 200 e oltre 53.000 dollari per ciascuna sede.[4] Secondo l'FBI, le stime del danno complessivo partivano da 100.000 dollari per arrivare a diversi milioni.[2]

## Come si diffuse il worm di Morris

Il worm di Morris attaccava due tipi di computer, i VAX e i Sun-3, sui quali giravano versioni del sistema operativo Berkeley Unix.[6][7] Una corte d'appello statunitense descrisse quattro modalità con cui il programma riusciva a penetrare in un computer.[4]

| Metodo | Spiegazione semplice |
| --- | --- |
| Programma di posta elettronica (`sendmail`) | Sfruttava un errore nel programma che invia e riceve le email |
| Programma di ricerca utenti (`finger`) | Sfruttava un errore nel programma che mostra informazioni sugli utenti |
| Computer fidati | Sfruttava una funzione che consente ad alcuni utenti di passare a un altro computer senza password |
| Tentativi sulle password | Provava in sequenza password probabili, una dopo l'altra |

Secondo l'FBI, il worm si diffuse su vasta scala proprio perché disponeva di diversi vettori d'attacco.[2]

## Perché il worm di Morris bloccò i computer

La spiegazione abituale dei danni causati dal worm di Morris risiede in una regola che lo portava a copiarsi troppo spesso. Il worm chiedeva a ogni computer se ospitasse già una copia; anche in caso di risposta affermativa, si copiava comunque una volta su sette.[4] Come scrisse la corte d'appello, Morris aveva sottovalutato la frequenza con cui un computer sarebbe stato interrogato, facendo sì che numerose copie si accumulassero sulle stesse macchine.[4]

Nel dicembre 2026 il ricercatore Sebastian Garcia ha fornito una spiegazione diversa, basata su una propria simulazione di 60.000 computer.[1] La rete simulata collassava anche quando ogni singolo worm verificava la presenza di una copia precedente. Secondo Garcia, un worm a cui veniva ordinato di arrestarsi impiegava circa 23 minuti per fermarsi, e nel frattempo continuavano ad arrivare nuove copie.[1]

Un'analisi del 1989 firmata da Donn Seeley aveva già individuato entrambi i problemi, osservando che un worm poteva svolgere ancora una notevole quantità di operazioni dopo aver deciso di terminare.[9]

## Il processo a Robert Tappan Morris e le altre conseguenze

Secondo l'FBI, Robert Tappan Morris divenne la prima persona condannata ai sensi del Computer Fraud and Abuse Act del 1986.[2] Fu condannato a tre anni di libertà vigilata, 400 ore di servizi socialmente utili, una multa di 10.050 dollari e al pagamento delle spese di sorveglianza.[4] Non andò in carcere.[2]

| Data | Evento |
| --- | --- |
| 1989 | La procura incrimina Morris |
| Gennaio 1990 | Una giuria lo dichiara colpevole |
| 16 maggio 1990 | La corte distrettuale emette la sentenza |
| 7 marzo 1991 | Una corte d'appello conferma la condanna |

Le date provengono dall'FBI, dalla corte d'appello e da Internet Archive.[2][4][6]

Pochi giorni dopo l'attacco, su disposizione del Dipartimento della Difesa (Department of Defense) fu istituita a Pittsburgh la prima squadra di risposta alle emergenze informatiche degli Stati Uniti.[2] I suoi avvisi del 1988 sono tuttora consultabili online presso la Carnegie Mellon University.[8] Nel 1989, il Government Accountability Office statunitense raccomandò la creazione di un gruppo federale per coordinare la sicurezza di Internet.[3]

## Il codice sorgente originale del worm di Morris, pubblicato nel 2026

Il codice sorgente originale del worm di Morris non è stato reso pubblico per 38 anni; i ricercatori conoscevano soltanto versioni ricostruite a partire dal programma compilato.[1] Sebastian Garcia, fondatore dello Stratosphere Laboratory presso l'Università Tecnica Ceca di Praga (Czech Technical University in Prague), si mise alla sua ricerca.[1][5]

Un'istituzione che conserva materiale del processo, di cui Garcia non ha rivelato il nome, gli inviò una copia di vecchi nastri magnetici.[1] La copia conteneva circa 300 file e sei versioni del worm, datate dal 15 ottobre al 2 novembre 1988.[1] Garcia ha presentato la scoperta alla conferenza hacker 40C3 di Amburgo il 28 dicembre 2026, e il codice è stato pubblicato su Internet Archive.[1][5][6]

La voce su Internet Archive raccoglie 17 file del 1988:[6]

- 13 file sorgente in linguaggio C, tra cui `dumb.c`, `hit.c` e `crack.c`
- 1 file di compilazione, `Makefile`
- 3 file compilati: `don.oo`, `mkwds` e `zs`

Garcia ha inoltre cercato indizi della presenza di un secondo autore. Una parte del codice è scritta in uno stile differente, ma il ricercatore definisce il risultato non conclusivo.[1]

## Domande frequenti

### Che cos'era il worm di Morris?

Il worm di Morris è stato un programma capace di copiarsi da un computer all'altro che paralizzò gli albori di Internet nel novembre 1988. A differenza di un virus, un worm si diffonde autonomamente e non si allega a un altro programma. [2][10]

### Chi ha creato il worm di Morris e che cosa gli è successo?

Il worm fu scritto da Robert Tappan Morris, uno studente post-laurea di 23 anni della Cornell University. Fu condannato ai sensi del Computer Fraud and Abuse Act a tre anni di libertà vigilata, 400 ore di servizi socialmente utili e una multa di 10.050 dollari. Non andò in carcere. [2][4]

### Quanti computer ha infettato il worm di Morris?

Secondo una stima dell'FBI, nell'arco di 24 ore furono colpiti circa 6.000 computer, pari a circa un decimo dei circa 60.000 computer connessi a Internet nel novembre 1988. [2]

### Il worm di Morris ha cancellato dei file?

No. Secondo l'FBI, il worm di Morris non danneggiò né cancellò alcun file, ma rallentò i computer fino a bloccarne molti e ritardò per giorni il recapito delle email. [2][4]

### Perché il worm di Morris rallentava i computer?

Numerose copie del worm venivano eseguite contemporaneamente sullo stesso computer. La spiegazione abituale è che il programma si copiasse nuovamente una volta su sette anche laddove una copia era già attiva. Una simulazione pubblicata nel dicembre 2026 indica un'altra causa: i worm a cui veniva ordinato di fermarsi impiegavano circa 23 minuti per arrestarsi. [1][4]

### Dove si può leggere il codice sorgente originale del worm di Morris?

È disponibile su Internet Archive dal 28 dicembre 2026, in una voce intitolata Morris Worm Source Code. L'archivio raccoglie 17 file del 1988: 13 file sorgente, un file di compilazione e tre file compilati. [1][6]

## Frasi citabili

- Il worm di Morris iniziò a diffondersi da un computer del MIT nella serata del 2 novembre 1988. [2][4]
- L'FBI stima che il worm di Morris abbia colpito circa 6.000 dei circa 60.000 computer connessi a Internet nell'arco di 24 ore. [2]
- Il worm di Morris non danneggiò né cancellò alcun file. [2]
- Robert Tappan Morris fu condannato a tre anni di libertà vigilata, 400 ore di servizi socialmente utili e una multa di 10.050 dollari. [4]
- La prima squadra di risposta alle emergenze informatiche negli Stati Uniti fu creata pochi giorni dopo il worm di Morris. [2]
- Il codice sorgente originale del worm di Morris è stato pubblicato su Internet Archive il 28 dicembre 2026. [1][6]
- In una simulazione del 2026 realizzata da Sebastian Garcia, la rete collassava anche quando ogni copia del worm di Morris verificava la presenza di un'infezione precedente. [1]

## Cronologia

- 1988-10-15: Data della versione più antica del worm recuperata. [1]
- 1988-11-02: Il worm viene diffuso da un computer del MIT. [2][4]
- 1989: La procura incrimina Robert Tappan Morris. [2]
- 1990-01: Una giuria dichiara Morris colpevole. [6]
- 1991-03-07: Una corte d'appello conferma la condanna. [4]
- 2026-12-28: Il codice sorgente originale viene presentato al 40C3 e pubblicato su Internet Archive. [1][5][6]

## Fonti

1. The recovery of the Morris Worm's original source code, after 38 years - Stratosphere Laboratory. Stratosphere Laboratory, Czech Technical University in Prague. pubblicato 2026-12-28. https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm (verificato 2026-12-29; tier 2: academic or news)
2. Morris Worm - FBI. Federal Bureau of Investigation. https://www.fbi.gov/history/cases-and-criminals/morris-worm (verificato 2026-12-29; tier 1: government or public registry)
3. Computer Security: Virus Highlights Need for Improved Internet Management. U.S. Government Accountability Office. pubblicato 1989-06-12. https://www.gao.gov/products/imtec-89-57 (verificato 2026-12-29; tier 1: government or public registry)
4. 928 F.2d 504 (United States v. Morris). Public.Resource.Org. pubblicato 1991-03-07. https://law.resource.org/pub/us/case/reporter/F2/928/928.F2d.504.90-1336.774.html (verificato 2026-12-29; tier 2: academic or news)
5. Hunting for the Worm: The Recovery of the Morris Worm's Original Source Code After 38 Years - 40C3. Chaos Computer Club. pubblicato 2026-12-28. https://events.ccc.de/congress/2026/hub/en/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/ (verificato 2026-12-29; tier 2: academic or news)
6. Morris Worm Source Code : Robert Tappan Morris : Free Download, Borrow, and Streaming : Internet Archive. Internet Archive. https://archive.org/details/morris_worm_source_code_release (verificato 2026-12-29; tier 2: academic or news)
7. RFC 1135: Helminthiasis of the Internet. RFC Editor. pubblicato 1989-12. https://www.rfc-editor.org/info/rfc1135/ (verificato 2026-12-29; tier 1: government or public registry)
8. 1988 CERT Advisories. CMU Software Engineering Institute. pubblicato 1988-12-31. https://www.sei.cmu.edu/library/1988-cert-advisories/ (verificato 2026-12-29; tier 2: academic or news)
9. A Tour of the Worm. Donn Seeley (University of North Carolina copy). pubblicato 1989. http://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html (verificato 2026-12-29; tier 2: academic or news)
10. worm - Glossary | CSRC. NIST. https://csrc.nist.gov/glossary/term/worm (verificato 2026-12-29; tier 1: government or public registry)

## Cita questa pagina

Mimirwiki. "Worm di Morris." Versione 325043cc, 2026-12-29. https://mimirwiki.com/it/wiki/morris-worm
---

Canonical page: [https://mimirwiki.com/it/wiki/morris-worm](https://mimirwiki.com/it/wiki/morris-worm)
