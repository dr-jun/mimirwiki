---
title: "Modello mondo-azione (WAM)"
subtitle: "Tipo di modello di IA per robot che prevede come cambierà una scena e quali azioni il robot dovrebbe compiere"
canonical_url: https://mimirwiki.com/it/wiki/world-action-model
language: it
page_class: concept
revision_sha256: 76d206cbad7caf0ee7e085468bea40b5211547f577020bd39e5828f691567b9f
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/world-action-model.md
  txt: https://mimirwiki.com/it/wiki/world-action-model.txt
  json: https://mimirwiki.com/it/wiki/world-action-model.json
  jsonld: https://mimirwiki.com/it/wiki/world-action-model.jsonld
translations:
  en: https://mimirwiki.com/wiki/world-action-model
  ko: https://mimirwiki.com/ko/wiki/world-action-model
  ja: https://mimirwiki.com/ja/wiki/world-action-model
  zh: https://mimirwiki.com/zh/wiki/world-action-model
  es: https://mimirwiki.com/es/wiki/world-action-model
  de: https://mimirwiki.com/de/wiki/world-action-model
  fr: https://mimirwiki.com/fr/wiki/world-action-model
  pt: https://mimirwiki.com/pt/wiki/world-action-model
  ru: https://mimirwiki.com/ru/wiki/world-action-model
  hi: https://mimirwiki.com/hi/wiki/world-action-model
  ar: https://mimirwiki.com/ar/wiki/world-action-model
---

> Canonical page: [https://mimirwiki.com/it/wiki/world-action-model](https://mimirwiki.com/it/wiki/world-action-model)

# Modello mondo-azione (WAM)

> Un modello mondo-azione (world action model, WAM) è un modello di IA per robot che prevede come cambierà una scena insieme alle azioni da compiere. Quasi tutti i WAM partono da un modello di generazione video, mentre i modelli visione-linguaggio-azione (VLA) derivano da modelli addestrati su immagini e testo. In un preprint del dicembre 2026, un WAM ha superato un modello VLA progettato e addestrato in modo equivalente in 62 compiti simulati su 114. Nello stesso studio, un altro modello VLA, π0.5, ha ottenuto risultati migliori su un robot reale, completando 93 prove su 100 contro 78 e 72. Inoltre, generare video futuri rende molti WAM lenti.

Un modello mondo-azione (in inglese world action model, abbreviato WAM) è un modello di intelligenza artificiale per robot che prevede come cambierà la scena di fronte al robot e quali azioni quest'ultimo dovrebbe intraprendere. La maggior parte di questi sistemi si basa su modelli addestrati a generare video, imparando così come si muovono gli oggetti a partire da grandi quantità di filmati. Vengono solitamente confrontati con i modelli visione-linguaggio-azione (vision-language-action, VLA), che partono invece da modelli addestrati su immagini e testo e passano direttamente dalla vista corrente e da un'istruzione a un'azione. La maggior parte dei confronti pubblicati risale al 2026 e i risultati non favoriscono sempre lo stesso approccio.

**Noto anche come:** WAM, World Action Model, modello world-action

## Fatti chiave

- **Cosa prevede:** Scene future e azioni del robot [1]
- **Tipi principali:** In cascata (prima il futuro, poi l'azione) e congiunti (entrambi insieme) [2]
- **Modelli di NVIDIA:** DreamZero e GR00T 2 (al 2026-12-27) [1]
- **Costo della generazione di video futuri (un test):** 399,91 ms per previsione anziché 83,25 ms [8]
- **Prove su robot reale completate (uno studio):** WAM 78, VLA equivalente 72, π0.5 (VLA) 93, su 100 ciascuno [8]

## Dati essenziali

- **Abbreviazione:** WAM [1]
- **Ambito:** Robotica, IA incarnata (embodied AI) [2]
- **Prevede:** Stati futuri del mondo e azioni del robot [2]
- **Tipi:** In cascata (cascaded), congiunti (joint) [2]
- **Punto di partenza abituale:** Modello video preaddestrato [9]
- **Primo esempio dell'idea:** UniPi (2023) [4]
- **Modelli NVIDIA:** DreamZero, GR00T 2 [1]
- **Altri modelli in test pubblicati:** LingBot-VA, Cosmos-Policy, Fast-WAM [9]
- **Solitamente confrontato con:** Modelli visione-linguaggio-azione (VLA) [9]

## Cos'è un modello mondo-azione e in cosa differisce da un modello VLA

Il glossario di NVIDIA descrive un modello mondo-azione come un modello di IA per la robotica che prevede gli stati futuri del mondo insieme alle azioni del robot.[1] Una rassegna pubblicata nel maggio 2026 fornisce una definizione simile e distingue due tipologie. I modelli **in cascata** (cascaded) prevedono prima il futuro e poi ne ricavano le azioni. I modelli **congiunti** (joint) prevedono contemporaneamente il futuro e le azioni.[2]

Un semplice **modello del mondo** (world model) prevede come cambierà una scena ma non controlla un robot. Un modello mondo-azione collega tale previsione ad azioni che il robot può effettivamente eseguire.[12]

|  | Modello visione-linguaggio-azione (VLA) | Modello mondo-azione (WAM) |
| --- | --- | --- |
| Punto di partenza | Un modello addestrato su immagini e testo[1][9] | Un modello addestrato su video[1][9] |
| Cosa impara | A passare dalla vista corrente e da un'istruzione a un'azione[1][2] | Come cambierà la scena, insieme all'azione[1][2] |
| Durante l'esecuzione sul robot | Prevede direttamente l'azione[1] | Prevede anche le immagini future, oppure salta questo passaggio per risparmiare tempo, come fa Fast-WAM[7] |
| Punti deboli segnalati | Nuovi movimenti fisici in ambienti non familiari[3] | Lento quando genera il futuro; più debole quando cambiano l'inquadratura o la posizione iniziale del robot[9] |

Il confine tra i due approcci non è netto. Gli autori di JAM, un preprint dell'ottobre 2026, sostengono che il dibattito mescoli tre scelte distinte: da quale modello preaddestrato partire, se includere la previsione del futuro nell'addestramento e se mantenere tale previsione quando il robot è in funzione.[11]

## Storia dei modelli mondo-azione ed esempi noti

L'idea di controllare un robot tramite video generati è nata prima del nome stesso. **UniPi**, pubblicato su arXiv il 31 gennaio 2023 e presentato alla conferenza NeurIPS 2023, generava un video dell'obiettivo descritto in un'istruzione testuale e ricavava poi da quel video le azioni del robot.[4]

- **DreamZero** (ricercatori NVIDIA, 17 febbraio 2026) è costruito su un modello video da 14 miliardi di parametri e controlla un robot 7 volte al secondo. Nei test su robot condotti dagli stessi autori, ha generalizzato a nuovi compiti e ambienti oltre due volte meglio rispetto ai modelli VLA esistenti.[3]
- **Fast-WAM** (17 marzo 2026) impara dai video futuri durante l'addestramento, ma non li genera quando il robot è in funzione. I suoi autori riportano 190 ms per previsione, risultando più di 4 volte più veloce rispetto ai WAM che immaginano prima il futuro.[7]
- **GR00T 2** (NVIDIA, novembre 2026) prevede insieme video futuri e azioni del robot. NVIDIA ne aveva presentato un'anteprima il 16 marzo 2026 con il nome GR00T N2.[5][6] È stato addestrato su 402.730 ore di video girati da persone in prima persona, 10.184 ore di dimostrazioni con una pinza manuale e 23.500 ore di lavoro robotico teleoperato.[5] Su 50 compiti mai praticati prima dal robot, NVIDIA riporta un successo del 40% senza alcuna dimostrazione e del 95% dopo cinque dimostrazioni per compito.[5] Al 27 dicembre 2026 la pagina del progetto indica il codice come disponibile a dicembre.[5]

## Test di confronto tra modelli mondo-azione e modelli VLA

Due preprint confrontano direttamente i due approcci. I dati riportati di seguito sono quelli dichiarati dagli autori e nessuna delle due pagine arXiv menziona l'accettazione da parte di una rivista o conferenza.[8][9] LIBERO, RoboTwin e RoboCasa sono raccolte di compiti simulati per testare il modo in cui i robot manipolano gli oggetti. LIBERO-Plus e RoboTwin 2.0-Plus aggiungono variazioni come illuminazione, sfondi o formulazioni testuali differenti.[8][9]

| Test | WAM | VLA |
| --- | --- | --- |
| 114 compiti simulati, modelli equivalenti (dicembre 2026)[8] | W-WAM ha vinto in 62 compiti, con 20 pareggi | Q-VLA ha vinto nei restanti |
| Braccio robotico reale, 4 compiti, 100 prove per modello[8] | W-WAM: 78 completate | Q-VLA: 72; **π0.5: 93** |
| Stesso robot con oggetti di distrazione, 120 prove per modello[8] | W-WAM: 40,0% | Q-VLA: 26,7%; **π0.5: 68,3%** |
| RoboTwin 2.0-Plus (versione di luglio 2026)[9] | **LingBot-VA: 74,2%**; Fast-WAM: 72,7% | π0.5: 58,6% |
| LIBERO-Plus (versione di luglio 2026)[9] | Cosmos-Policy: 82,2% | **π0.5: 85,7%** |

Nello studio di dicembre, W-WAM e Q-VLA sono stati addestrati sugli stessi dati robotici e con lo stesso tipo di modulo d'azione, in modo da poter essere confrontati direttamente. L'altro modello VLA, π0.5, disponeva di un proprio addestramento robotico precedente e gli autori lo utilizzano come riferimento esterno.[8] Quando hanno rimosso la componente video dall'addestramento di W-WAM, quest'ultimo è rimasto indietro rispetto a Q-VLA in tutte e sei le configurazioni testate.[8]

Altri lavori cercano di semplificare i WAM. JAM mantiene la previsione del futuro solo durante l'addestramento e ha ottenuto il 64,5% su LIBERO-Plus, contro il 55,3% di Fast-WAM.[11] FAR prevede le azioni direttamente da caratteristiche visive fisse e ha registrato il 98,50% su LIBERO.[10]

## Velocità e altri limiti dei modelli mondo-azione

Generare il futuro richiede tempo. Nello studio del dicembre 2026, consentire a W-WAM di generare video futuri ha aumentato il suo tasso di successo su LIBERO-Plus dall'87,17% al 90,31%, ma ogni previsione ha richiesto 399,91 ms anziché 83,25 ms, ovvero 4,8 volte più tempo.[8] Lo studio del luglio 2026 ha rilevato che i WAM che prevedono gli stati futuri durante l'esecuzione erano almeno 4,8 volte più lenti di π0.5, al quale bastavano 63 ms. Fast-WAM, che salta quel passaggio, è risultato 3,0 volte più lento in base alle tempistiche riportate dai suoi stessi autori.[9]

I WAM hanno retto bene ai cambiamenti di illuminazione, rumore dell'immagine o disposizione degli oggetti, ma sono rimasti deboli quando cambiavano l'angolazione della telecamera o la posizione iniziale del robot.[9] NVIDIA elenca altri due problemi: i modelli addestrati su video bidimensionali possono valutare erroneamente la profondità e il trasferimento di un modello su un robot con una conformazione diversa richiede ancora un addestramento aggiuntivo.[1]

## Domande frequenti

### Cos'è un modello mondo-azione?

Un modello mondo-azione (world action model, WAM) è un modello di IA per robot che prevede come cambierà la scena e quali azioni il robot dovrebbe intraprendere. La maggior parte si basa su modelli addestrati a generare video. [1][2][9]

### Qual è la differenza tra un modello del mondo e un modello mondo-azione?

Un modello del mondo (world model) prevede come cambierà una scena. Un modello mondo-azione fornisce anche le azioni che un robot dovrebbe eseguire, permettendo così di utilizzarlo per controllare il robot. [12]

### Qual è la differenza tra un modello WAM e un modello VLA?

Un modello VLA parte da un modello addestrato su immagini e testo e passa direttamente dalla vista corrente a un'azione. Un WAM parte solitamente da un modello video e impara come cambierà la scena insieme all'azione. [1][9]

### I modelli mondo-azione sono migliori dei modelli VLA?

Dipende dal test. In un preprint del dicembre 2026, un WAM ha battuto un modello VLA addestrato in modo equivalente in 62 compiti simulati su 114. Il modello VLA π0.5 ha fatto meglio di entrambi su un robot reale, completando 93 prove su 100 contro le 78 del WAM. [8]

### Perché i modelli mondo-azione sono lenti?

Molti di essi generano immagini del futuro prima che il robot si muova, il che richiede una notevole potenza di calcolo. In un test, ogni previsione ha richiesto 399,91 ms con il video futuro e 83,25 ms senza. Fast-WAM e architetture simili saltano questo passaggio quando il robot è in funzione. [7][8]

### GR00T 2 di NVIDIA è un modello mondo-azione?

Sì. NVIDIA descrive GR00T 2, presentato nel novembre 2026, come un modello mondo-azione che prevede insieme video futuri e azioni del robot. NVIDIA ne aveva mostrato un'anteprima nel marzo 2026 con il nome GR00T N2. [5][6]

## Frasi citabili

- Un modello mondo-azione è un modello di IA per robot che prevede gli stati futuri del mondo insieme alle azioni del robot. [1][2]
- Una rassegna del maggio 2026 suddivide i modelli mondo-azione in modelli in cascata, che prevedono prima il futuro, e modelli congiunti, che prevedono insieme il futuro e le azioni. [2]
- UniPi, pubblicato nel gennaio 2023, generava un video dell'obiettivo e ricavava da quel video le azioni del robot. [4]
- Nel novembre 2026 NVIDIA ha presentato GR00T 2, un modello mondo-azione addestrato su 402.730 ore di video umani in prima persona. [5]
- In un preprint del dicembre 2026, il modello mondo-azione W-WAM ha superato il modello VLA equivalente Q-VLA in 62 compiti simulati su 114, con 20 pareggi. [8]
- Su un braccio robotico reale nello stesso preprint, il modello VLA π0.5 ha completato 93 prove su 100, W-WAM 78 e Q-VLA 72. [8]
- La generazione di video futuri ha aumentato il tempo per previsione di W-WAM da 83,25 ms a 399,91 ms in un preprint del dicembre 2026. [8]

## Cronologia

- 2023-01-31: UniPi, che controlla un robot tramite video generati, viene pubblicato su arXiv. [4]
- 2026-02-17: I ricercatori di NVIDIA pubblicano DreamZero, un modello mondo-azione da 14 miliardi di parametri. [3]
- 2026-03-16: NVIDIA presenta in anteprima GR00T N2, in seguito denominato GR00T 2. [6]
- 2026-03-17: Fast-WAM viene pubblicato su arXiv. [7]
- 2026-05-12: Una rassegna definisce i modelli mondo-azione e li suddivide in tipi in cascata e congiunti. [2]
- 2026-11: NVIDIA presenta GR00T 2. [5]
- 2026-12-24: Un preprint confronta un WAM e un modello VLA progettati e addestrati in modo equivalente. [8]

## Fonti

1. What Is a World Action Model (WAM)? | NVIDIA Glossary. NVIDIA. https://www.nvidia.com/en-us/glossary/world-action-model/ (verificato 2026-12-27; tier 3: official site)
2. [2605.12090] World Action Models: The Next Frontier in Embodied AI. arXiv (preprint). pubblicato 2026-05-12. https://arxiv.org/abs/2605.12090 (verificato 2026-12-27; tier 2: academic or news)
3. [2602.15922] World Action Models are Zero-shot Policies. arXiv (preprint). pubblicato 2026-02-17. https://arxiv.org/abs/2602.15922 (verificato 2026-12-27; tier 2: academic or news)
4. [2302.00111] Learning Universal Policies via Text-Guided Video Generation. arXiv (NeurIPS 2023). pubblicato 2023-01-31. https://arxiv.org/abs/2302.00111 (verificato 2026-12-27; tier 2: academic or news)
5. GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation. NVIDIA Research. pubblicato 2026-11. https://research.nvidia.com/labs/gear/gr00t-2/ (verificato 2026-12-27; tier 3: official site)
6. NVIDIA and Global Robotics Leaders Take Physical AI to the Real World | NVIDIA Newsroom. NVIDIA Newsroom. pubblicato 2026-03-16. https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world (verificato 2026-12-27; tier 3: official site)
7. [2603.16666] Fast-WAM: Do World Action Models Need Test-time Future Imagination?. arXiv (preprint). pubblicato 2026-03-17. https://arxiv.org/abs/2603.16666 (verificato 2026-12-27; tier 2: academic or news)
8. [2612.41454] WAM Beats VLA on Most Tasks in a Controlled Comparison. arXiv (preprint). pubblicato 2026-12-24. https://arxiv.org/abs/2612.41454 (verificato 2026-12-27; tier 2: academic or news)
9. [2603.22078] Do World Action Models Generalize Better than VLAs? A Robustness Study. arXiv (preprint). pubblicato 2026-07-30. https://arxiv.org/abs/2603.22078 (verificato 2026-12-27; tier 2: academic or news)
10. [2612.07966] A Simple World Action Model. arXiv (preprint). pubblicato 2026-12-04. https://arxiv.org/abs/2612.07966 (verificato 2026-12-27; tier 2: academic or news)
11. [2610.37219] Vision-Language-Action or World-Action? Just Action Models. arXiv (preprint). pubblicato 2026-10-27. https://arxiv.org/abs/2610.37219 (verificato 2026-12-27; tier 2: academic or news)
12. [2607.00836] From World Models to World Action Models: A Concise Tutorial for Robotics. arXiv (preprint). pubblicato 2026-07-01. https://arxiv.org/abs/2607.00836 (verificato 2026-12-27; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Modello mondo-azione (WAM)." Versione 76d206cb, 2026-12-27. https://mimirwiki.com/it/wiki/world-action-model
---

Canonical page: [https://mimirwiki.com/it/wiki/world-action-model](https://mimirwiki.com/it/wiki/world-action-model)
