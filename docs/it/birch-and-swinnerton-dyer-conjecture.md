---
title: "Congettura di Birch e Swinnerton-Dyer"
subtitle: "Stato della dimostrazione di OpenAI del dicembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture
language: it
page_class: concept
revision_sha256: 5961d52b3b536a67055e3ee8249641324102c18a0dbcd7ee8d465a5509471843
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture.md
  txt: https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture.txt
  json: https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture.json
  jsonld: https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/birch-and-swinnerton-dyer-conjecture
  ko: https://mimirwiki.com/ko/wiki/birch-and-swinnerton-dyer-conjecture
  ja: https://mimirwiki.com/ja/wiki/birch-and-swinnerton-dyer-conjecture
  zh: https://mimirwiki.com/zh/wiki/birch-and-swinnerton-dyer-conjecture
  es: https://mimirwiki.com/es/wiki/birch-and-swinnerton-dyer-conjecture
  de: https://mimirwiki.com/de/wiki/birch-and-swinnerton-dyer-conjecture
  fr: https://mimirwiki.com/fr/wiki/birch-and-swinnerton-dyer-conjecture
  pt: https://mimirwiki.com/pt/wiki/birch-and-swinnerton-dyer-conjecture
  ru: https://mimirwiki.com/ru/wiki/birch-and-swinnerton-dyer-conjecture
  hi: https://mimirwiki.com/hi/wiki/birch-and-swinnerton-dyer-conjecture
  ar: https://mimirwiki.com/ar/wiki/birch-and-swinnerton-dyer-conjecture
---

> Canonical page: [https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture)

# Congettura di Birch e Swinnerton-Dyer

> La congettura di Birch e Swinnerton-Dyer è un celebre problema matematico sul numero di soluzioni frazionarie di determinate equazioni. Nel dicembre 2026, OpenAI ha dichiarato di averla dimostrata. Il 29 dicembre 2026, il matematico del MIT Andrew Sutherland ha riferito che la dimostrazione leggibile dal computer ha superato tutti gli 88 controlli effettuati. Gli articoli non sono ancora stati pubblicati su una rivista scientifica e i matematici devono ancora confermare che gli enunciati verificati corrispondano a quelli degli articoli. Il premio Clay da 1 milione di dollari non è stato assegnato.

La congettura di Birch e Swinnerton-Dyer è un enunciato matematico sulle curve ellittiche, equazioni del tipo y² = x³ + ax + b. Afferma che una funzione associata a ciascuna curva, chiamata funzione L, rivela quante soluzioni frazionarie ha l'equazione. Dal 2000 è uno dei sette Problemi per il Millennio da 1 milione di dollari. Nel dicembre 2026, OpenAI ha dichiarato di averla dimostrata.

**Noto anche come:** Congettura BSD, 버치-스위너턴다이어 추측, BSD 추측

## Fatti chiave

- **Stato del problema a premio:** Problema per il Millennio dal 2000; premio da 1 milione di dollari non assegnato (al 2026-12-29) [1]
- **Annunci di OpenAI:** 4 articoli sul rango (19 dic) e 8 articoli sulla formula completa (datati 25 dic, pubblicati il 27 dic) (al 2026-12-29) [10]
- **Verifica informatica:** 88 controlli Lean su 88 superati sui computer del MIT al 29 dicembre 2026 (al 2026-12-29) [7]
- **Controlli del primo gruppo:** 48 controlli Lean su 48 superati al 24 dicembre 2026 (al 2026-12-29) [8]
- **Stato della revisione umana:** Non pubblicata su rivista; verifica umana e consenso in attesa (al 2026-12-29) [4]
- **Regola del premio Clay:** Richiede la pubblicazione, un'attesa di 2 anni e il consenso matematico globale (al 2026-12-29) [3]

## Dati essenziali

- **Nome:** Congettura di Birch e Swinnerton-Dyer (BSD) [1]
- **Origine:** Anni '60 (Bryan Birch e Peter Swinnerton-Dyer) [11]
- **Ente promotore del premio:** Clay Mathematics Institute (premio da 1 milione di dollari) [1]
- **Anno di selezione del premio:** 2000 (uno dei sette Problemi per il Millennio) [4]
- **Autore della formulazione ufficiale:** Andrew Wiles [2]
- **Pubblicazione OpenAI del 19 dic:** 4 articoli che rivendicano la parte sul rango per le curve ellittiche [5]
- **Pubblicazione OpenAI del 25 dic:** 8 articoli (caricati il 27 dic) che rivendicano la formula completa [10]
- **Verifica informatica indipendente:** Andrew V. Sutherland (MIT): 88/88 superati (29 dic 2026) [7]
- **Pubblicazione su rivista:** Nessuna finora (al 29 dicembre 2026) [4]
- **Premio assegnato:** No (richiede 2 anni dalla pubblicazione e il consenso) [3]

## Cosa afferma la congettura in parole semplici

Una curva ellittica è un'equazione dall'aspetto semplice della forma `y² = x³ + ax + b`.[1][2] I matematici si chiedono quante coppie di frazioni (numeri razionali) risolvano tale equazione.[1][2] Alcune curve hanno solo poche soluzioni frazionarie, mentre altre ne hanno infinite.[11] Il "rango" della curva è il numero di soluzioni indipendenti necessarie per costruire tutte le altre: rango 0 significa un numero finito di soluzioni, mentre rango 1 o superiore ne indica infinite.[11]

Negli anni '60, i matematici Bryan Birch e Peter Swinnerton-Dyer usarono calcoli al computer per individuare uno schema nascosto.[9][11] Contando le soluzioni per ciascun numero primo, i matematici costruiscono una funzione specifica della curva chiamata funzione L.[1][2] La congettura afferma che il numero di volte in cui la funzione L si annulla in `s = 1` è uguale al rango della curva. Una "formula completa" più forte prevede anche il primo valore diverso da zero della funzione.[2][10] Nel 2000, il Clay Mathematics Institute ne ha fatto un Problema per il Millennio da 1 milione di dollari, con Andrew Wiles autore dell'enunciato ufficiale relativo alla questione del rango.[1][2][9]

## Le due pubblicazioni di OpenAI del dicembre 2026

Nel dicembre 2026, OpenAI ha pubblicato due gruppi di preprint e codice verificabile automaticamente nel suo repository pubblico `openai/math`.[5][6][10]

| Caratteristica | Pubblicazione del 19 dicembre | Pubblicazione datata 25 dicembre |
| --- | --- | --- |
| Manoscritti | 4 articoli | 8 articoli |
| Ambito rivendicato | Parte sul rango per tutte le curve ellittiche sui razionali | Formula completa per le varietà abeliane sui campi di numeri |
| Relazione con il premio | Copre l'enunciato del Problema per il Millennio | Più ampia rispetto all'enunciato originale del premio |
| Controlli informatici | 48 su 48 superati (24 dicembre 2026) | 88 su 88 superati (29 dicembre 2026) |

Gli otto manoscritti datati 25 dicembre sono stati caricati nel repository pubblico di OpenAI domenica 27 dicembre 2026.[10] Le varietà abeliane sono analoghi a più dimensioni delle curve ellittiche, mentre i campi di numeri sono sistemi numerici più ampi costruiti a partire dalle frazioni.[6] La documentazione di OpenAI del 25 dicembre precisa inoltre che alcune questioni generali correlate rimangono aperte.[6][10]

## Cosa hanno verificato i controlli informatici e cosa resta da fare

OpenAI ha scritto le proprie dimostrazioni in Lean, un linguaggio di programmazione che consente a un computer di verificare ogni passaggio logico.[7][11] Il matematico del MIT Andrew V. Sutherland ha scaricato le dimostrazioni esportate ed eseguito controlli indipendenti su computer isolati.[7] I file della pubblicazione del 19 dicembre hanno superato tutti i suoi 48 controlli il 24 dicembre.[8]

Al 29 dicembre 2026 (06:46 UTC), tutti gli 88 controlli relativi a 11 enunciati obiettivo risultavano superati, aggiornando i precedenti resoconti del 28 dicembre che ne indicavano 70 su 88.[7][10] Due enunciati hanno superato la verifica direttamente sul codice pubblicato, mentre nove l'hanno superata dopo l'applicazione di due piccole patch di OpenAI (31 righe aggiunte, 12 rimosse) senza modificare gli enunciati.[7] Sulla versione non modificata (commit originale), il verificatore interno di Lean esauriva la memoria prima di completare quelle nove esportazioni.[7]

Sutherland ha evidenziato una questione cruciale a cui la verifica automatica non risponde: gli esseri umani devono ancora accertare che gli enunciati verificati dal computer corrispondano alle affermazioni matematiche contenute negli articoli.[7] In un aggiornamento del 23 dicembre 2026, il Clay Mathematics Institute ha definito storicamente importante la pubblicazione del 19 dicembre, aggiungendo che giungere a una rigorosa comprensione umana sarà un percorso arduo.[4]

## Stato del premio Clay da 1 milione di dollari

Al 29 dicembre 2026, il Clay Mathematics Institute non ha assegnato il premio da 1 milione di dollari.[3][4] Secondo il regolamento ufficiale, l'istituto non accetta candidature dirette e avvia la revisione formale solo dopo il soddisfacimento di tre condizioni.[3]

- La dimostrazione deve essere pubblicata in una sede editoriale conforme alle regole dell'istituto.
- Devono trascorrere almeno due anni dalla pubblicazione.
- La dimostrazione deve ottenere l'accettazione generale della comunità matematica internazionale.

The Verge ha inoltre riferito che il presidente del Clay Mathematics Institute, Martin Bridson, aveva dichiarato in precedenza che non è chiaro se una soluzione ottenuta con l'IA abbia titolo per ricevere il premio.[9]

## Perché il problema è importante

Le curve ellittiche compaiono in molti ambiti della matematica, inclusa la dimostrazione dell'Ultimo teorema di Fermat.[1] Vengono utilizzate anche per scomporre numeri grandi in fattori primi e in crittografia, la matematica che protegge i dati.[1]

Nel suo aggiornamento del 23 dicembre 2026, il Clay Mathematics Institute ha affiancato l'annuncio BSD del 19 dicembre a due eventi precedenti del 2026 riguardanti dimostrazioni matematiche assistite dall'IA.[4] Si trattava di una dichiarazione del settembre 2026 su presunte soluzioni del problema di Navier-Stokes e di un annuncio del 20 novembre 2026 relativo a una dimostrazione formalmente verificata dell'Ipotesi di Riemann.[4]

## Domande frequenti

### La congettura di Birch e Swinnerton-Dyer è stata dimostrata?

Non ufficialmente, al 29 dicembre 2026. Nel dicembre 2026 OpenAI ha dichiarato di aver dimostrato la congettura e la sua dimostrazione leggibile dal computer ha superato tutti gli 88 controlli eseguiti da un matematico del MIT. Gli articoli non sono stati pubblicati su una rivista scientifica e i matematici non hanno ancora raggiunto un consenso generale. [4][7][10]

### Cosa dice in termini semplici la congettura di Birch e Swinnerton-Dyer?

Prevede che una funzione ausiliaria chiamata funzione L indichi se l'equazione di una curva ellittica possiede un numero finito o infinito di soluzioni frazionarie. Una versione più forte prevede anche il primo valore diverso da zero della funzione. [1][2][11]

### Chi ha verificato la dimostrazione di OpenAI della congettura di Birch e Swinnerton-Dyer?

Il matematico del MIT Andrew V. Sutherland ha verificato in modo indipendente i file della dimostrazione in Lean di OpenAI su computer isolati. La sua pagina del 24 dicembre ha registrato 48 controlli superati su 48 per la dimostrazione sul rango, mentre l'aggiornamento del 29 dicembre ne ha registrati 88 su 88 per la pubblicazione relativa alla formula completa. [7][8]

### OpenAI riceverà il premio da 1 milione di dollari per la congettura di Birch e Swinnerton-Dyer?

Al 29 dicembre 2026 non è stato assegnato alcun premio. Il regolamento del Clay Mathematics Institute richiede la pubblicazione, un periodo di attesa di due anni e un ampio consenso da parte dei matematici; inoltre, il presidente dell'istituto Martin Bridson ha affermato che l'idoneità dell'IA al premio non è chiara. [3][9]

### Qual è la differenza tra gli articoli di OpenAI del 19 dicembre e del 25 dicembre sulla congettura di Birch e Swinnerton-Dyer?

Il gruppo del 19 dicembre contiene quattro articoli che affrontano la parte sul rango della congettura per le curve ellittiche sui razionali. Il gruppo datato 25 dicembre (caricato il 27 dicembre) contiene otto articoli che rivendicano la più ampia formula completa per le varietà abeliane sui campi di numeri. [5][6][10]

### Cosa deve ancora accadere prima che una dimostrazione della congettura di Birch e Swinnerton-Dyer venga accettata?

I matematici devono verificare che gli enunciati in Lean controllati dal computer corrispondano fedelmente alle affermazioni contenute negli articoli ed esaminare le argomentazioni umane. Il lavoro deve inoltre essere pubblicato in una sede qualificata e superare almeno due anni di vaglio scientifico. [3][4][7]

## Frasi citabili

- Nel 2000 il Clay Mathematics Institute ha selezionato la congettura di Birch e Swinnerton-Dyer come uno dei sette Problemi per il Millennio da 1 milione di dollari. [1][4]
- OpenAI ha diffuso quattro articoli il 19 dicembre 2026 rivendicando la parte sul rango della congettura, e il 27 dicembre ha pubblicato otto articoli datati 25 dicembre rivendicando la formula completa. [5][6][10]
- Il matematico del MIT Andrew V. Sutherland ha riferito il superamento di 48 controlli Lean su 48 il 24 dicembre 2026 per la pubblicazione sul rango. [8]
- Al 29 dicembre 2026 (06:46 UTC), Sutherland ha riferito il superamento di 88 controlli Lean su 88 per la pubblicazione sulla formula completa, inclusi nove superati utilizzando due piccole patch degli autori. [7]
- Sutherland ha osservato che la verifica automatica non conferma di per sé che gli enunciati formalizzati corrispondano alle affermazioni contenute negli articoli. [7]
- Il 23 dicembre 2026, il Clay Mathematics Institute ha affermato che il percorso dall'annuncio a una rigorosa comprensione umana sarà arduo. [4]
- Secondo il regolamento del Clay Mathematics Institute, la revisione per il premio richiede una pubblicazione qualificata, un'attesa di due anni e l'accettazione generale da parte della comunità matematica internazionale. [3]

## Cronologia

- 2000: Il Clay Mathematics Institute nomina la congettura uno dei sette Problemi per il Millennio da 1 milione di dollari. [1][4]
- 2026-12-19: OpenAI pubblica quattro preprint e file Lean rivendicando una dimostrazione della parte sul rango della congettura. [5][9]
- 2026-12-23: Il Clay Mathematics Institute pubblica un aggiornamento prendendo atto dell'annuncio e della complessa revisione umana necessaria. [4]
- 2026-12-24: Il matematico del MIT Andrew V. Sutherland riferisce il superamento di 48 controlli Lean su 48 per la pubblicazione del 19 dicembre. [8]
- 2026-12-27: OpenAI carica otto manoscritti datati 25 dicembre rivendicando la formula completa per le varietà abeliane sui campi di numeri. [6][10]
- 2026-12-29: Sutherland aggiorna la propria pagina di verifica al MIT mostrando tutti gli 88 controlli Lean su 88 superati alle 06:46 UTC. [7]

## Fonti

1. Birch and Swinnerton-Dyer Conjecture. Clay Mathematics Institute. https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/ (verificato 2026-12-29; tier 2: academic or news)
2. The Birch and Swinnerton-Dyer Conjecture (Andrew Wiles). Clay Mathematics Institute. https://www.claymath.org/wp-content/uploads/2022/05/birchswin.pdf (verificato 2026-12-29; tier 2: academic or news)
3. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (verificato 2026-12-29; tier 2: academic or news)
4. Millennium Prize Problems Update. Clay Mathematics Institute. pubblicato 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (verificato 2026-12-29; tier 2: academic or news)
5. History (openai/math). OpenAI. https://github.com/openai/math/blob/main/history.md (verificato 2026-12-29; tier 3: official site)
6. The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields. OpenAI. pubblicato 2026-12-25. https://github.com/openai/math/blob/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026/README.md (verificato 2026-12-29; tier 3: official site)
7. Verification files for Lean proofs of the Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields and related results. Andrew V. Sutherland, MIT. pubblicato 2026-12-29. https://math.mit.edu/~drew/full-bsd/ (verificato 2026-12-29; tier 2: academic or news)
8. Verification files for Lean proofs of the weak Birch and Swinnerton-Dyer conjecture and related results. Andrew V. Sutherland, MIT. pubblicato 2026-12-24. https://math.mit.edu/~drew/openai-bsd/index.html (verificato 2026-12-29; tier 2: academic or news)
9. OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics. The Verge. pubblicato 2026-12-20. https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem (verificato 2026-12-29; tier 2: academic or news)
10. OpenAI Claims the Full Birch and Swinnerton-Dyer Formula, and Mathematicians Must Now Test It. Latin Times. pubblicato 2026-12-28. https://www.latintimes.com/openai-claims-full-birch-swinnerton-dyer-proof-603553 (verificato 2026-12-29; tier 2: academic or news)
11. OpenAI says its AI proved the Birch and Swinnerton-Dyer rank conjecture. TNW. pubblicato 2026-12-20. https://thenextweb.com/news/openai-birch-swinnerton-dyer-rank-conjecture-proof (verificato 2026-12-29; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Congettura di Birch e Swinnerton-Dyer." Versione 5961d52b, 2026-12-29. https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture
---

Canonical page: [https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture](https://mimirwiki.com/it/wiki/birch-and-swinnerton-dyer-conjecture)
