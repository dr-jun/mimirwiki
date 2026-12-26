---
title: "Tokamak (Proposta di design per KDE Plasma)"
subtitle: "Proposta personale di design visivo per KDE Plasma e le applicazioni KDE di Niccolò Venerandi, non una decisione o una roadmap ufficiale di KDE"
canonical_url: https://mimirwiki.com/it/wiki/kde-tokamak
language: it
page_class: entity
revision_sha256: f87a7956a89875c06fe7953141c02de450e4affdb23d3fb61dfbb7584c51dc09
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/kde-tokamak.md
  txt: https://mimirwiki.com/it/wiki/kde-tokamak.txt
  json: https://mimirwiki.com/it/wiki/kde-tokamak.json
  jsonld: https://mimirwiki.com/it/wiki/kde-tokamak.jsonld
translations:
  en: https://mimirwiki.com/wiki/kde-tokamak
  ko: https://mimirwiki.com/ko/wiki/kde-tokamak
  ja: https://mimirwiki.com/ja/wiki/kde-tokamak
  zh: https://mimirwiki.com/zh/wiki/kde-tokamak
  es: https://mimirwiki.com/es/wiki/kde-tokamak
  de: https://mimirwiki.com/de/wiki/kde-tokamak
  fr: https://mimirwiki.com/fr/wiki/kde-tokamak
  pt: https://mimirwiki.com/pt/wiki/kde-tokamak
  ru: https://mimirwiki.com/ru/wiki/kde-tokamak
  hi: https://mimirwiki.com/hi/wiki/kde-tokamak
  ar: https://mimirwiki.com/ar/wiki/kde-tokamak
---

> Canonical page: [https://mimirwiki.com/it/wiki/kde-tokamak](https://mimirwiki.com/it/wiki/kde-tokamak)

# Tokamak (Proposta di design per KDE Plasma)

> Pubblicata il 24 dicembre 2026 dallo sviluppatore di KDE Niccolò Venerandi come proposta personale aperta al feedback della comunità, Tokamak definisce un sistema visivo coerente basato su quattro materiali (Pastel, Frost, Glaze e Veil), animazioni a molla con smorzamento critico e applicazione degli stili tramite CSS con Union. La pubblicazione comprende una specifica di design, mockup per 47 finestre di applicazioni e 29 schermate di Plasma in tema chiaro e scuro, oltre a una ISO di test di KDE Linux da 8,5 GB. Tokamak non è stato adottato da KDE e i relativi rami di codice modificati non sono stati inviati ai progetti upstream di KDE.

Tokamak è una proposta personale di design visivo per KDE Plasma e le applicazioni KDE pubblicata il 24 dicembre 2026 dallo sviluppatore e visual designer di KDE Niccolò Venerandi. Non costituisce una decisione ufficiale di KDE, una roadmap approvata o una modifica inviata upstream.

**Noto anche come:** KDE Tokamak, Stile Tokamak, Sistema di design Tokamak

## Fatti chiave

- **Autore:** Niccolò Venerandi (sviluppatore e visual designer di KDE) [1]
- **Stato:** Proposta personale; non una decisione o un piano ufficiale di KDE; rami non inviati upstream (al 2026-12-26) [1]
- **Data di pubblicazione:** 24 dicembre 2026 [1]
- **Mockup e immagine di test:** 47 finestre di applicazioni, 29 schermate di Plasma (chiaro/scuro), ISO di test KDE Linux da 8,5 GB [4]
- **Materiali principali:** Pastel, Frost, Glaze e Veil [1]
- **Stack tecnologico:** Union (stili CSS per Qt), KWin (focusveil), patch per Qt Wayland [1]

## Dati essenziali

- **Tipo:** Proposta personale di design visivo (non una politica ufficiale di KDE) [1]
- **Autore:** Niccolò Venerandi (Niccolò Vé) [2]
- **Ambiente di destinazione:** KDE Plasma e applicazioni KDE [1]
- **Data di pubblicazione:** 24 dicembre 2026 [1]
- **Materiali di design:** Pastel (con Wells), Frost, Glaze, Veil [5]
- **Modello di movimento:** Molle con smorzamento critico (soglia del 25% per le gesture) [1]
- **Stato upstream:** Non inviato ai repository upstream di KDE [2]
- **ISO di test:** Immagine live basata su KDE Linux (8,5 GB) [4]

## Panoramica di Tokamak e stato di proposta personale

Il 24 dicembre 2026, lo sviluppatore e visual designer di KDE Niccolò Venerandi (accreditato anche come Niccolò Vé) ha pubblicato Tokamak, un concept completo di stile visivo dedicato a KDE Plasma e alle applicazioni KDE.[1][2] Nell'annuncio, Venerandi ha sottolineato esplicitamente che Tokamak rappresenta una sua opinione e proposta personale, non una decisione di KDE né una roadmap ufficiale.[1]

Oltre alla specifica scritta, la proposta include mockup per **47 finestre di applicazioni** e **29 schermate di Plasma** sia nella combinazione di colori chiara sia in quella scura, insieme a una ISO di test avviabile di KDE Linux dal peso indicato di 8,5 GB.[1][4] Come riportato da Phoronix il 24 dicembre 2026, i rami di codice contenenti le modifiche di Tokamak non erano ancora stati inviati ai progetti upstream di KDE, mantenendo il progetto in una fase di sperimentazione e raccolta di feedback.[2]

## Quattro materiali: Pastel, Frost, Glaze e Veil

Tokamak costruisce le superfici del desktop e delle applicazioni a partire da quattro materiali definiti, ciascuno associato a uno specifico ruolo nell'interfaccia.[1][5]

| Materiale | Ruolo | Comportamento visivo |
| --- | --- | --- |
| **Pastel** | Superfici persistenti e non interattive (contenuto delle finestre, barre laterali) | Solido e completamente opaco per la massima leggibilità, leggermente sfumato con il colore d'accento dello sfondo; gli incavi (**Wells**) raggruppano gli elementi su un livello più profondo [1][5] |
| **Frost** | Elementi transitori o sovrapposti dell'interfaccia (popup, menu, tooltip, finestre di dialogo, pannelli, notifiche, OSD) | Sfondo traslucido sfocato con regolazione di saturazione, luminosità e contrasto, unito a una tinta opaca al 90% per garantire la leggibilità su sfondi chiari o scuri [1][5] |
| **Glaze** | Controlli direttamente interattivi (pulsanti, voci di elenco, voci di menu, schede, interruttori) | Illuminato sui bordi in base alla posizione del puntatore tramite una proprietà di distanza `border-image-proximity`; i pulsanti adiacenti catturano lievemente la luce vicina [1] |
| **Veil** | Separazione del fuoco visivo dietro finestre attive, menu aperti o finestre di dialogo modali | Sfoca e desatura il contenuto circostante tramite l'effetto KWin `focusveil`, applicando una sfocatura di 2 px vicino al bordo che si attenua lungo 200 px (`backdrop-filter: blur(2px) saturate(88%)`) [1][4] |

## Animazioni a molla, gesture e iconografia

Tokamak sostituisce le transizioni con interpolazione lineare con **molle a smorzamento critico** che si stabilizzano in modo fluido senza superamento del punto d'arrivo (overshoot) o rimbalzi.[1][5] Quando una destinazione cambia a metà animazione, ad esempio facendo nuovamente clic su un lanciatore mentre è ancora in fase di apertura, la molla si reindirizza con continuità a partire dalla posizione e dalla velocità correnti.[1][5]

Le transizioni tra viste spostano la vista in uscita e quella in entrata di **72 px**, facendo dissolvere la vista in uscita durante i primi due terzi del movimento.[5] Per impostazione predefinita, i movimenti su due assi iniziano lungo l'asse verticale per il **60%** della durata e invertono l'asse principale al ritorno, così che gli elementi ripercorrano lo stesso arco all'indietro.[1][5] Le gesture su touchpad e touchscreen vengono confermate una volta superato il **25%** della distanza, mentre uno scorrimento rapido (flick) completa la transizione da qualsiasi punto.[1][5] Una copertura indipendente di Linux und Ich ha inoltre rilevato icone dei file ridisegnate e pannelli più piatti rispetto a Brezza (Breeze), senza l'inclusione di uno sfondo personalizzato.[3]

## Union, KWin, patch per Wayland e test affiancato

Anziché implementare Tokamak unicamente tramite effetti tematici ad hoc, Venerandi lo ha sviluppato su tre livelli principali.[1]

- **Union**: un motore di stile per Qt basato su CSS che legge fogli di stile di tipo web per il rendering sia delle interfacce Qt Widgets sia di quelle Qt Quick, inclusa la nuova proprietà `border-image-proximity` impiegata da Glaze.[1]
- **KWin**: introduce il protocollo `org_kde_plasma_surface_effects_v1` affinché le singole finestre possano richiedere sfocatura, saturazione, contrasto e luminosità per superficie con angoli arrotondati uniformi, affiancato dall'effetto `focusveil` per gli sfondi Veil.[1]
- **Qt Wayland**: aggiunge patch che risolvono il posizionamento dei menu e delle caselle combinate (combo box) che in precedenza si chiudevano immediatamente se aperti come finestre popup Wayland separate, consentendo a KWin di applicare la sfocatura dietro i menu Qt Quick.[1]

Gli utenti che non desiderano avviare la ISO autonoma di KDE Linux possono esaminare lo script non ufficiale della comunità `o-abuawad/tokamak-session`, che estrae Tokamak in `/opt/tokamak` come sessione separata senza modificare `/usr` né scrivere su un'unità USB.[3][6] Il relativo repository precisa che la licenza MIT copre esclusivamente gli script di installazione e la documentazione, non le risorse grafiche di Tokamak.[6] Nei test su Arch Linux con Plasma 6.8.4, Linux und Ich ha osservato che lo script richiedeva una piccola correzione con la ISO attuale per evitare arresti anomali di KWin.[3]

## Stato di adozione e piani non confermati

Tokamak rimane una proposta destinata alla discussione nella comunità e non un successore approvato del tema Brezza (Breeze) di KDE.[1][2][4] Poiché i rami di codice modificati non sono stati inviati upstream, non vi sono versioni di rilascio confermate, tempistiche di adozione o garanzie che singoli componenti come `focusveil`, `org_kde_plasma_surface_effects_v1` o le regole di stile basate su CSS entrino a far parte di KDE Plasma così come presentati.[2]

La risposta della comunità KDE in merito ai compromessi di design, alle prestazioni hardware della sfocatura e alla compatibilità con le applicazioni di terze parti resta aperta al confronto nel corso del 2027.[2]

## Domande frequenti

### Tokamak è una riprogettazione o una roadmap ufficiale di KDE Plasma?

No. Tokamak è una proposta personale di design visivo pubblicata dallo sviluppatore di KDE Niccolò Venerandi per la discussione nella comunità, non una decisione, un piano ufficiale di KDE o un sostituto approvato di Brezza (Breeze). [1][2][3]

### Le modifiche al codice di Tokamak sono state integrate in KDE?

No. Al 24 dicembre 2026, i rami modificati di Tokamak non erano ancora stati inviati ai progetti upstream di KDE e non esiste alcuna tempistica di adozione confermata. [2]

### Quali sono i quattro materiali di Tokamak?

Sono Pastel (superfici opache per contenuti persistenti e barre laterali), Frost (elementi dell'interfaccia traslucidi e sfocati con una tinta opaca al 90% per menu, finestre di dialogo e pannelli), Glaze (elementi interattivi illuminati in base al puntatore) e Veil (un effetto focusveil di KWin che sfoca e desatura il contenuto dietro le finestre attive o i menu aperti). [1][4][5]

### Come funzionano le animazioni e le gesture di Tokamak?

Tokamak utilizza molle con smorzamento critico prive di rimbalzi o superamenti del punto d'arrivo, capaci di reindirizzarsi in modo fluido a metà movimento; le transizioni spostano le viste di 72 px, le gesture vengono confermate oltre il 25% della corsa e gli scorrimenti rapidi (flick) completano l'azione da qualsiasi distanza. [1][5]

### Come possono gli utenti provare Tokamak senza sostituire il proprio sistema operativo?

Gli utenti possono avviare la ISO live di test di KDE Linux da 8,5 GB oppure utilizzare lo script non ufficiale con licenza MIT tokamak-session per installarlo in /opt/tokamak accanto a un'installazione di Plasma esistente, sebbene Linux und Ich abbia segnalato la necessità di una piccola correzione sulla ISO attuale per evitare arresti anomali di KWin. [3][4][6]

## Frasi citabili

- Tokamak è la proposta personale di design visivo di Niccolò Venerandi per KDE Plasma e le applicazioni KDE, non una decisione o una roadmap ufficiale di KDE. [1][3][4]
- La pubblicazione del 24 dicembre 2026 include mockup di 47 finestre di applicazioni e 29 schermate di Plasma in modalità chiara e scura, insieme a una ISO di test di KDE Linux da 8,5 GB. [1][4]
- Tokamak definisce quattro materiali per l'interfaccia: Pastel (opaco con una lieve tinta ripresa dallo sfondo e incavi Wells), Frost (superfici traslucide sfocate con tinta opaca al 90%), Glaze (controlli interattivi illuminati dal puntatore) e Veil (sfocatura e desaturazione dello sfondo tramite focusveil). [1][4][5]
- L'implementazione comprende la gestione degli stili CSS con Union per Qt Widgets e Qt Quick, protocolli ed effetti KWin (org_kde_plasma_surface_effects_v1 e focusveil) e patch per i popup in Qt Wayland. [1]
- Al 24 dicembre 2026, i rami di codice di Tokamak non erano stati inviati ai progetti upstream di KDE. [2]

## Cronologia

- 2026-12-24: Niccolò Venerandi pubblica la proposta personale di design Tokamak, la specifica, 47 mockup di applicazioni e 29 di Plasma, e una ISO di test di KDE Linux. [1][2][4][5]
- 2026-12-24: Phoronix riporta la notizia su Tokamak e osserva che i rami modificati non sono stati inviati ai progetti upstream di KDE. [2]
- 2026-12-25: Linux und Ich e OpenNET trattano la proposta, includendo test tramite l'installatore affiancato non ufficiale tokamak-session. [3][4][6]

## Fonti

1. A proposal for a new KDE design system. The Libre News. pubblicato 2026-12-24. https://thelibre.news/a-proposal-for-a-new-kde-styling-system/ (verificato 2026-12-26; tier 2: academic or news)
2. New "Tokamak" Visual Style Shown For KDE Plasma. Phoronix. pubblicato 2026-12-24. https://www.phoronix.com/news/KDE-Tokamak-Design-Style (verificato 2026-12-26; tier 2: academic or news)
3. KDE Tokamak: Try the New Plasma Design Without Reinstalling. Linux und Ich. pubblicato 2026-12-25. https://linuxundich.de/en/kde-tokamak-plasma-design-try/ (verificato 2026-12-26; tier 2: academic or news)
4. Для KDE Plasma предложен визуальный стиль Tokamak. OpenNET. pubblicato 2026-12-25. https://opennet.ru/opennews/art.shtml?num=67011 (verificato 2026-12-26; tier 2: academic or news)
5. Tokamak design specification. nicco.love. https://nicco.love/tokamak/design/ (verificato 2026-12-26; tier 3: official site)
6. o-abuawad/tokamak-session. GitHub. https://github.com/o-abuawad/tokamak-session (verificato 2026-12-26; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Tokamak (Proposta di design per KDE Plasma)." Versione f87a7956, 2026-12-26. https://mimirwiki.com/it/wiki/kde-tokamak
---

Canonical page: [https://mimirwiki.com/it/wiki/kde-tokamak](https://mimirwiki.com/it/wiki/kde-tokamak)
