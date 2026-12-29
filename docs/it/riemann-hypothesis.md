---
title: "Ipotesi di Riemann"
subtitle: "Il problema sui numeri primi dimostrato con l'IA nel novembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/riemann-hypothesis
language: it
page_class: concept
revision_sha256: e22da8fade29080c33afa953a0cd216dd2064b245cf57dc9cd31916d807ef8d0
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/it/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/it/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/it/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/it/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
  zh: https://mimirwiki.com/zh/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  de: https://mimirwiki.com/de/wiki/riemann-hypothesis
  fr: https://mimirwiki.com/fr/wiki/riemann-hypothesis
  pt: https://mimirwiki.com/pt/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  hi: https://mimirwiki.com/hi/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

> Canonical page: [https://mimirwiki.com/it/wiki/riemann-hypothesis](https://mimirwiki.com/it/wiki/riemann-hypothesis)

# Ipotesi di Riemann

> L'ipotesi di Riemann prevede con quale regolarità sono distanziati i numeri primi. Il 20 novembre 2026 Levent Alpöge di Anthropic ha pubblicato una dimostrazione creata con Claude. Il 21 novembre la Lean FRO e Mathlib l'hanno confermata e Andrew Sutherland del MIT ha superato verifiche indipendenti. Non esistono ancora un articolo su rivista né il premio Clay. Una versione di circa 76.000 righe è seguita il 25 novembre e a dicembre i matematici hanno iniziato a spiegare il funzionamento della dimostrazione.

L'ipotesi di Riemann è una congettura del 1859 sulla regolarità con cui sono distribuiti i numeri primi (come 2, 3, 5 e 7, divisibili solo per 1 e per sé stessi). Nel 2000, il Clay Mathematics Institute l'ha inserita tra i sette problemi per il millennio, con un premio da 1 milione di dollari. Nel novembre 2026, Levent Alpöge ha pubblicato una dimostrazione verificata al computer, realizzata con il modello di IA Claude di Anthropic. I matematici sono ancora al lavoro per esporre l'intera dimostrazione in un testo comprensibile agli esseri umani.

**Noto anche come:** RH, Ipotesi di Riemann generalizzata, GRH, Ottavo problema di Hilbert

## Fatti chiave

- **Proposta da:** Bernhard Riemann (1859) [1]
- **Premio per il millennio:** 1.000.000 $ (Clay Mathematics Institute, 2000) [3]
- **Pubblicazione della dimostrazione assistita da IA:** 20 novembre 2026 (Levent Alpöge con Claude) [4]
- **Verifica informatica:** Confermata il 21 novembre 2026 (Lean FRO, Mathlib, MIT) (al 2026-12-29) [4]
- **Dimensione della dimostrazione ridotta:** Circa 76.000 righe di codice Lean (rispetto a 17 milioni) (al 2026-12-29) [5]
- **Stato del premio:** Non assegnato; richiesti pubblicazione su rivista e 2 anni di attesa (al 2026-12-29) [2]

## Dati essenziali

- **Campo:** Teoria dei numeri (matematica) [1]
- **Prima formulazione:** 1859 da Bernhard Riemann [1]
- **Lista di premi:** Problemi per il millennio del Clay Institute (1 milione di dollari, 2000) [3]
- **Autore della dimostrazione del 2026:** Levent Alpöge con Claude (Anthropic) [4]
- **Data di pubblicazione della dimostrazione:** 20 novembre 2026 [6]
- **Dimensione iniziale della dimostrazione in Lean:** 17.374.215 righe (175.187 file) [6]
- **Dimostrazione ridotta in Lean:** Circa 76.000 righe (Luke Sernau, 25 novembre 2026) [5]
- **Verifica formale:** Lean FRO, Mathlib Initiative, Andrew Sutherland (MIT) [4]
- **Verificatori indipendenti:** Kernel di Lean, nanoda, con-leche, con-ron, lean4lean [6]
- **Pubblicazione su rivista:** Non ancora pubblicata (al 2026-12-29) [2]
- **Premio per il millennio assegnato:** No (al 2026-12-29) [3]

## Cosa afferma l'ipotesi di Riemann in termini semplici

L'ipotesi di Riemann si interroga su come siano distanziati i numeri primi (numeri come 2, 3, 5 e 7, divisibili soltanto per 1 e per sé stessi).[1][4] I numeri primi diventano più rari man mano che si sale verso valori più grandi e non seguono uno schema ripetitivo semplice.[1] Un risultato precedente, chiamato teorema dei numeri primi, fornisce il conteggio medio dei numeri primi fino a qualsiasi valore dato.[1] L'ipotesi di Riemann descrive quanto il conteggio effettivo dei numeri primi possa discostarsi da tale media.[1] Scientific American ha illustrato il concetto in modo semplice: per quanto in alto si conti, i numeri primi non si addensano mai in un raggruppamento improvviso e anomalo.[5]

Il matematico tedesco Bernhard Riemann formulò il problema nel 1859 utilizzando la funzione zeta di Riemann, una formula che collega i numeri primi ai punti di un piano numerico.[1][8] In termini matematici, la congettura afferma che ogni punto non banale in cui tale funzione è uguale a zero giace su un'unica retta verticale con parte reale pari a 1/2.[1] Prima che esistesse una dimostrazione completa, i matematici avevano già verificato al computer i primi 10.000 miliardi di tali zeri, e ognuno di essi si trovava su quella retta.[1]

## La dimostrazione dell'ipotesi di Riemann con l'IA del novembre 2026

Il 20 novembre 2026, il matematico di Anthropic Levent Alpöge ha pubblicato una dimostrazione dell'ipotesi di Riemann elaborata insieme al modello di IA Claude di Anthropic.[4][10] La pubblicazione comprendeva anche una versione più ampia, chiamata ipotesi di Riemann generalizzata, valida per una più vasta famiglia di funzioni legate ai numeri primi.[6][8] Invece di un articolo tradizionale, Alpöge ha diffuso una nota di quattro pagine e oltre 17 milioni di righe in Lean, un linguaggio informatico che controlla la logica matematica passo dopo passo.[5][6][8] Alpöge ha scritto che una versione in lingua inglese redatta dall'IA superava le 250.000 pagine ed era illeggibile, perciò ha condiviso direttamente il codice verificato dalla macchina.[8]

La tabella seguente elenca i principali eventi nella storia dell'ipotesi di Riemann.[1][3][4][5][6]

| Data | Tappa fondamentale |
| --- | --- |
| 1859 | Bernhard Riemann formula la congettura |
| 2000 | Il Clay Mathematics Institute la inserisce tra i problemi per il millennio da 1 milione di dollari |
| 2026-11-20 | Levent Alpöge pubblica una dimostrazione di circa 17 milioni di righe di codice Lean |
| 2026-11-21 | Lean FRO e Mathlib Initiative confermano la correttezza dell'enunciato e della dimostrazione |
| 2026-11-25 | Luke Sernau di Anthropic pubblica una dimostrazione più breve di circa 76.000 righe |
| 2026-12-23 | Il Clay Mathematics Institute definisce l'annuncio un momento di enorme portata storica |

Cinque giorni dopo la prima pubblicazione, un altro dipendente di Anthropic, Luke Sernau, ha ridotto la dimostrazione da 17 milioni di righe a circa 76.000 righe.[5][11] Sutherland ha controllato separatamente questa dimostrazione più breve, che ha superato la verifica.[11] Scientific American ha osservato che 76.000 righe rappresentano una dimensione normale per un'importante dimostrazione in Lean scritta da esseri umani e risultano molto più agevoli da leggere per gli esperti.[5]

## Cosa hanno controllato i computer nella dimostrazione dell'ipotesi di Riemann

La verifica informatica ha confermato che i passaggi logici nel codice Lean corrispondono all'effettiva ipotesi di Riemann senza scorciatoie nascoste.[4][6] Il 21 novembre 2026, la Lean Focused Research Organization (Lean FRO) e la Mathlib Initiative (i gruppi responsabili di Lean e della sua libreria matematica standard) hanno rilasciato una dichiarazione congiunta.[4][9] Hanno certificato che sia l'enunciato del teorema sia la dimostrazione dell'ipotesi di Riemann sono corretti.[4][9]

Anche il matematico del MIT Andrew Sutherland ha ricompilato e revisionato in modo indipendente tutti i 175.187 file all'interno di un ambiente informatico isolato e privo di accesso a Internet.[6] Ha dichiarato a Scientific American che la probabilità che vi sia qualcosa di errato nella verifica informatica è approssimativamente pari a zero.[4] La revisione di Sutherland ha confermato tre punti principali:[6] - Corrispondenza esatta dell'enunciato: strumenti di confronto hanno confermato che il codice dimostra la definizione ufficiale dell'ipotesi di Riemann presente in Mathlib, senza alterare il significato dei simboli.[4][6] - Solo regole standard: tutti e cinque i risultati principali si basano esclusivamente sulle tre regole logiche di partenza (assiomi) standard di Lean.[6] - Verificatori indipendenti: programmi di controllo distinti sviluppati da gruppi diversi (tra cui nanoda, con-leche, con-ron e lean4lean) hanno tutti convalidato l'intera dimostrazione.[6]

## Cosa resta da fare ai matematici sull'ipotesi di Riemann

Anche dopo il superamento delle verifiche informatiche, i matematici devono ancora leggere, comprendere ed esporre la dimostrazione dell'ipotesi di Riemann in un chiaro articolo leggibile dagli esseri umani.[3][8] Il matematico Daniel Litt si è espresso così: la dimostrazione in Lean è con ogni probabilità corretta, ma nessun essere umano la comprende ancora.[8] Al tempo stesso, i matematici hanno iniziato rapidamente a scomporre la dimostrazione abbreviata attraverso la collaborazione online.[5]

In un articolo di Scientific American dell'8 dicembre 2026, gli esperti hanno dichiarato di aver già tracciato la struttura generale della dimostrazione.[5] Andrew Sutherland ha affermato che la dimostrazione non è una matematica aliena e illeggibile che gli esseri umani non possano afferrare.[5] Il matematico dell'Università di Aarhus Paul Nelson ha osservato che la dimostrazione raccoglie risultati della teoria dei numeri sviluppata dall'uomo negli ultimi 60 anni.[5] Uno studio pubblicato su arXiv il 1° dicembre 2026 da Leonidas Askianakis ha esaminato 58 passaggi della dimostrazione, riscontrando che ogni passaggio impiega almeno una tecnica pubblicata in precedenza.[7]

Un'altra questione aperta riguarda come suddividere il merito tra Levent Alpöge e il modello interno di Claude.[5] Il matematico di Princeton Will Sawin ha dichiarato a Scientific American che è molto difficile stabilire a chi spetti il merito principale, poiché nessun osservatore esterno ha visto le loro conversazioni.[5]

## Il premio per il millennio e i problemi correlati all'ipotesi di Riemann

Al 29 dicembre 2026, il Clay Mathematics Institute non ha assegnato il premio per il millennio da 1 milione di dollari per l'ipotesi di Riemann.[2][3] Secondo il regolamento ufficiale dell'istituto, quest'ultimo non accetta candidature dirette per un premio.[2] Prima ancora che una revisione possa avere inizio, devono essere soddisfatte tre condizioni:[2] - Pubblicazione in una sede matematica qualificata.[2] - Un periodo di attesa di almeno due anni dopo la pubblicazione.[2] - Ampia accettazione da parte della comunità matematica internazionale.[2]

In un aggiornamento del 23 dicembre 2026, il Clay Mathematics Institute ha definito l'annuncio di Alpöge un momento di enorme portata storica.[3] L'istituto ha sottolineato che raggiungere una rigorosa comprensione umana richiederà un duro lavoro e che il proprio processo di valutazione senza fretta rimane fondamentale.[3] Lo stesso aggiornamento del 23 dicembre ha segnalato una seconda rivendicazione legata ai problemi per il millennio. Il 19 dicembre 2026, OpenAI ha pubblicato una proposta di dimostrazione verificata formalmente della congettura di Birch e Swinnerton-Dyer.[3]

## Domande frequenti

### L'ipotesi di Riemann è stata dimostrata?

Una dimostrazione dell'ipotesi di Riemann verificata al computer è stata pubblicata il 20 novembre 2026 e ha superato controlli indipendenti da parte di Lean FRO, Mathlib Initiative e del matematico del MIT Andrew Sutherland. Tuttavia, al 29 dicembre 2026 non si sono ancora concretizzati un articolo su rivista leggibile dagli esseri umani, il periodo di attesa di due anni e la decisione sul premio del Clay Mathematics Institute. [2][3][4][6]

### Chi ha dimostrato l'ipotesi di Riemann?

Il matematico di Anthropic Levent Alpöge ha pubblicato la dimostrazione del novembre 2026 dopo averla sviluppata insieme al modello di IA Claude di Anthropic. Il matematico di Princeton Will Sawin ha osservato che è difficile ripartire il merito tra Alpöge e l'IA perché le loro conversazioni non sono pubbliche. [4][5]

### Cosa afferma l'ipotesi di Riemann in parole semplici?

L'ipotesi di Riemann prevede con quale regolarità i numeri primi siano distribuiti tra tutti i numeri interi. Come ha riassunto Scientific American, per quanto in alto si conti, i numeri primi non si raggruppano mai in un ammasso improvviso e anomalo. [1][5]

### Chi ha verificato la dimostrazione dell'ipotesi di Riemann?

La Lean Focused Research Organization e la Mathlib Initiative hanno certificato il 21 novembre 2026 la correttezza sia dell'enunciato sia della dimostrazione. Il matematico del MIT Andrew Sutherland ha ricompilato separatamente tutti i 175.187 file in un ambiente offline e li ha verificati con molteplici programmi di controllo indipendenti. [4][6][9]

### Qualcuno ha vinto il premio da 1 milione di dollari per l'ipotesi di Riemann?

Nessuno ha ancora vinto il premio. Secondo il regolamento del Clay Mathematics Institute, prima che inizi la revisione una dimostrazione deve apparire in una sede editoriale qualificata, attendere due anni e ottenere un'ampia accettazione. [2][3]

### Gli esseri umani comprendono la dimostrazione dell'ipotesi di Riemann?

Non ancora del tutto, sebbene gli esperti ne abbiano già tracciato la struttura principale. La dimostrazione è stata ridotta da 17 milioni di righe a circa 76.000 righe. Andrew Sutherland e Paul Nelson hanno affermato che si fonda su 60 anni di teoria dei numeri sviluppata dall'uomo e può essere compresa dalle persone. [5][7][8]

## Frasi citabili

- Bernhard Riemann formulò l'ipotesi di Riemann nel 1859 per descrivere il modo in cui i numeri primi deviano dalla loro distribuzione media. [1]
- Nel 2000, il Clay Mathematics Institute inserì l'ipotesi di Riemann tra i sette problemi per il millennio dotati di un premio da 1 milione di dollari. [1][3]
- Il 20 novembre 2026, il matematico di Anthropic Levent Alpöge ha pubblicato una dimostrazione in Lean dell'ipotesi di Riemann sviluppata con Claude, originariamente estesa per 17.374.215 righe. [4][6][10]
- Il 21 novembre 2026, la Lean FRO e la Mathlib Initiative hanno certificato che sia l'enunciato del teorema sia la dimostrazione dell'ipotesi di Riemann sono corretti. [4][9]
- Il matematico del MIT Andrew Sutherland ha verificato la dimostrazione in Lean utilizzando soltanto tre assiomi standard e programmi di controllo indipendenti tra cui nanoda, con-leche, con-ron e lean4lean. [6]
- Il 25 novembre 2026, Luke Sernau di Anthropic ha pubblicato una dimostrazione in Lean più breve, di circa 76.000 righe, e Andrew Sutherland l'ha controllata separatamente. [5][11]
- Un'analisi pubblicata su arXiv il 1° dicembre 2026 su 58 passaggi della dimostrazione ha rilevato che ogni passaggio esaminato utilizza almeno una tecnica matematica precedentemente documentata. [7]
- Al 29 dicembre 2026, il Clay Mathematics Institute non ha assegnato il premio da 1 milione di dollari poiché sono richiesti la pubblicazione, un'attesa di due anni e un'ampia accettazione da parte della comunità. [2][3]

## Cronologia

- 1859: Bernhard Riemann formula l'ipotesi di Riemann nella sua memoria sui numeri primi. [1]
- 2000: Il Clay Mathematics Institute nomina l'ipotesi di Riemann problema per il millennio con un premio da 1 milione di dollari. [3]
- 2026-11-20: Levent Alpöge pubblica una dimostrazione dell'ipotesi di Riemann sviluppata con Claude in circa 17 milioni di righe di codice Lean. [4][6][10]
- 2026-11-21: Lean FRO e Mathlib Initiative certificano che sia l'enunciato sia la dimostrazione sono corretti. [4][9]
- 2026-11-25: Luke Sernau di Anthropic pubblica una dimostrazione in Lean più breve di circa 76.000 righe. [5][11]
- 2026-12-01: Uno studio su arXiv esamina 58 passaggi della dimostrazione e rileva che ciascuno si basa su tecniche documentate in precedenza. [7]
- 2026-12-23: Il Clay Mathematics Institute definisce l'annuncio della dimostrazione un momento di enorme portata storica, ricordando al contempo che la comprensione umana richiede tempo. [3]

## Fonti

1. Riemann Hypothesis. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (verificato 2026-12-29; tier 2: academic or news)
2. Rules for the Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/rules/ (verificato 2026-12-29; tier 2: academic or news)
3. Millennium Prize Problems Update. Clay Mathematics Institute. pubblicato 2026-12-23. https://www.claymath.org/news/millennium-prize-problems-update-2/ (verificato 2026-12-29; tier 2: academic or news)
4. The AI Riemann hypothesis proof is true, independent mathematicians confirm. Scientific American. pubblicato 2026-11-20. https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/ (verificato 2026-12-29; tier 2: academic or news)
5. No, the Riemann hypothesis proof is not 'alien math'. Scientific American. pubblicato 2026-12-08. https://www.scientificamerican.com/article/no-the-riemann-hypothesis-proof-is-not-alien-math/ (verificato 2026-12-29; tier 2: academic or news)
6. Verification files for the Lean proof of the Riemann Hypothesis. Andrew V. Sutherland (MIT). pubblicato 2026-11-20. https://math.mit.edu/~drew/grh/ (verificato 2026-12-29; tier 2: academic or news)
7. Recombining earlier mathematics in an AI-assisted proof: The Alpöge-Claude Lean proof of the Riemann hypothesis. arXiv (Leonidas Askianakis). pubblicato 2026-12-01. https://arxiv.org/abs/2612.00887 (verificato 2026-12-29; tier 2: academic or news)
8. AI may have solved one of math's greatest mysteries, but no human understands the proof. ScienceDaily (The Conversation). pubblicato 2026-12-26. https://www.sciencedaily.com/releases/2026/12/261220235615.htm (verificato 2026-12-29; tier 2: academic or news)
9. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization and Mathlib Initiative. pubblicato 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (verificato 2026-11-23; tier 3: official site)
10. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpöge. pubblicato 2026-11-20. https://alpo.ge/remark.pdf (verificato 2026-11-23; tier 3: official site)
11. Verification files for the shorter Lean proof of RH and of GRH for Dirichlet L-functions. Andrew V. Sutherland, MIT. pubblicato 2026-12-24. https://math.mit.edu/~drew/shortgrh/ (verificato 2026-12-29; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Ipotesi di Riemann." Versione e22da8fa, 2026-12-29. https://mimirwiki.com/it/wiki/riemann-hypothesis
---

Canonical page: [https://mimirwiki.com/it/wiki/riemann-hypothesis](https://mimirwiki.com/it/wiki/riemann-hypothesis)
