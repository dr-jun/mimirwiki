---
title: "DRAM 3D verticale"
subtitle: "Architettura DRAM di nuova generazione che impila celle di memoria verticalmente su più strati all'interno di un singolo chip di silicio"
canonical_url: https://mimirwiki.com/it/wiki/vertical-3d-dram
language: it
page_class: concept
revision_sha256: dedd958b3c284a8a9cc8ee8edf82eafc742cb8bcf2debbd72c26e3275275e6d7
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/vertical-3d-dram.md
  txt: https://mimirwiki.com/it/wiki/vertical-3d-dram.txt
  json: https://mimirwiki.com/it/wiki/vertical-3d-dram.json
  jsonld: https://mimirwiki.com/it/wiki/vertical-3d-dram.jsonld
translations:
  en: https://mimirwiki.com/wiki/vertical-3d-dram
  ko: https://mimirwiki.com/ko/wiki/vertical-3d-dram
  ja: https://mimirwiki.com/ja/wiki/vertical-3d-dram
  zh: https://mimirwiki.com/zh/wiki/vertical-3d-dram
  es: https://mimirwiki.com/es/wiki/vertical-3d-dram
  de: https://mimirwiki.com/de/wiki/vertical-3d-dram
  fr: https://mimirwiki.com/fr/wiki/vertical-3d-dram
  pt: https://mimirwiki.com/pt/wiki/vertical-3d-dram
  ru: https://mimirwiki.com/ru/wiki/vertical-3d-dram
  hi: https://mimirwiki.com/hi/wiki/vertical-3d-dram
  ar: https://mimirwiki.com/ar/wiki/vertical-3d-dram
---

> Canonical page: [https://mimirwiki.com/it/wiki/vertical-3d-dram](https://mimirwiki.com/it/wiki/vertical-3d-dram)

# DRAM 3D verticale

> Alla 72a edizione dell'IEEE International Electron Devices Meeting (IEDM 2026) a San Francisco, Samsung Electronics ha programmato per il 15 dicembre 2026 nella Sessione 11 una presentazione dedicata a un prototipo di DRAM 3D impilata verticalmente a 16 strati. Nella stessa sessione sulle DRAM di nuova generazione, SK hynix ha presentato un prototipo distinto di DRAM 4F2 priva di condensatore, evidenziando percorsi architetturali concorrenti per superare i limiti di miniaturizzazione planare della DRAM per la memoria IA.

La DRAM 3D verticale (Vertical 3D DRAM) è un'architettura di memoria dinamica ad accesso casuale (DRAM) che impila le celle di memoria verticalmente su più strati direttamente su un wafer di silicio durante la fabbricazione front-end per aumentare la capacità per unità di superficie mentre la miniaturizzazione planare sotto i 10 nm si avvicina ai limiti fisici. Si differenzia dalla High Bandwidth Memory (HBM), che impila singoli die DRAM già completati durante il packaging.

**Noto anche come:** Vertical 3D DRAM, 3D DRAM, DRAM 3D impilata verticalmente

## Fatti chiave

- **Concetto chiave:** Impilamento verticale delle celle di memoria DRAM su wafer [3]
- **Differenza rispetto a HBM:** Impilamento di celle a livello di wafer contro impilamento di die nel packaging [3]
- **Tappa IEDM 2026:** Articolo Samsung su DRAM 3D a 16 strati (15 dic. 2026) (al 2026-12-15) [1]
- **Approccio concorrente:** DRAM 4F2 senza condensatore di SK hynix (stessa sessione) (al 2026-12-15) [3]
- **Stato di maturità:** Prototipo di ricerca (non produzione di massa) (al 2026-12-15) [3]

## Dati essenziali

- **Concetto:** DRAM 3D verticale (Vertical 3D DRAM) [3]
- **Ambito:** Architettura di memoria a semiconduttori [1]
- **Fase di fabbricazione:** Impilamento di celle su wafer in front-end (in un singolo die) [3]
- **Conferenza chiave:** 72o IEEE IEDM 2026 (San Francisco, 12-16 dic.) [1]
- **Annuncio Samsung:** DRAM 3D impilata verticalmente a 16 strati (Sessione 11) [1]
- **Confronto con HBM:** HBM impila die completati separati nel packaging [3]
- **Stato commerciale:** Fase R&S / prototipo (produzione di massa da definire) [3]

## Impilamento di celle nella Vertical 3D DRAM rispetto all'impilamento di die in HBM

La DRAM planare convenzionale riduce transistor e condensatori su un unico strato piatto, un approccio che incontra limiti fisici sotto i 10 nanometri mentre i carichi di lavoro IA amplificano i colli di bottiglia della memoria (con i ricercatori NVIDIA che in un abstract dell'IEDM 2026 rilevano come circa il 91% dell'energia durante il decode degli LLM venga assorbito dallo spostamento dei dati anziché dal calcolo).[3][4]

La DRAM 3D verticale affronta i limiti di densità impilando le celle di memoria verticalmente su più livelli all'interno di un singolo chip durante la fabbricazione del wafer, invece di ridurre soltanto le dimensioni planari.[2][3] Questo approccio è strutturalmente distinto dalla High Bandwidth Memory (HBM), che impila più chip DRAM completati uno sopra l'altro nella fase di packaging back-end; i die di Vertical 3D DRAM potrebbero potenzialmente essere combinati in futuro con l'impilamento HBM per espandere la capacità per pacchetto.[3]

## La DRAM 3D a 16 strati di Samsung all'IEDM 2026 e i percorsi concorrenti

Nella Sessione 11 del 72o IEEE International Electron Devices Meeting (IEDM 2026, dal 12 al 16 dicembre a San Francisco), Samsung Electronics ha presentato il 15 dicembre 2026 un prototipo di DRAM 3D impilata verticalmente a 16 strati.[1][2][3] Nello stesso programma, SK hynix ha presentato un progetto distinto di nuova generazione e tenuto un intervento plenario all'IEDM 2026 incentrato sulle piattaforme integrate di memoria per l'IA.[3][6]

| Architettura (Contesto IEDM 2026) | Approccio strutturale | Stato riportato / Distinzione | Fonte |
| --- | --- | --- | --- |
| Vertical 3D DRAM di Samsung | Impila celle di memoria verticalmente su 16 strati in un singolo die durante la fabbricazione su wafer | Presentazione di ricerca in Sessione 11 il 15 dic. 2026 | [1][2][3] |
| DRAM 4F2 senza condensatore di SK hynix | Elimina il condensatore dalla cella 1T1C, immagazzinando carica nel corpo del transistor (cella ~1/3 più piccola rispetto a 6F2, ritenzione di 170 s a 85 C) | Prototipo di ricerca separato in Sessione 11 | [3] |
| Lavori su circuiti periferici e piattaforma | Samsung e SK hynix ricercano inoltre innovazioni nei circuiti periferici e piattaforme integrate di memoria IA | R&S complementare accanto allo scaling delle celle | [5][6] |

## Distinguere i prototipi di ricerca IEDM dalla DRAM commerciale

Gli articoli sui dispositivi a semiconduttore presentati all'IEEE IEDM dimostrano strutture di celle sperimentali e fattibilità di fabbricazione piuttosto che prodotti di memoria commerciali già in spedizione.[1][3][4] La stampa di settore ha osservato che, sebbene la Vertical 3D DRAM e la DRAM 4F2 senza condensatore segnalino un cambio strutturale rispetto alla sola riduzione planare, l'adozione commerciale dipende dai costi di produzione, dalla complessità di processo e dalle rese sui wafer.[3][5]

## Ambito della trattazione su Vertical 3D DRAM ed elementi non verificati

Questo articolo riflette il programma tecnico dell'IEEE IEDM 2026, il comunicato sull'intervento plenario di SK hynix all'IEDM e gli articoli della stampa specializzata coreana sui semiconduttori del 14 e 15 dicembre 2026.[1][2][3][4][5][6]

Al 15 dicembre 2026, non risultano confermati per la Vertical 3D DRAM le rese produttive, la durata e la ritenzione delle celle a lungo termine in condizioni operative commerciali, le tempistiche di produzione di massa e i parametri di banda o consumo del prodotto finito.[2][3]

## Domande frequenti

### In cosa si differenzia la Vertical 3D DRAM dalla High Bandwidth Memory (HBM)?

La HBM impila più chip DRAM completati durante il packaging, mentre la Vertical 3D DRAM impila le celle di memoria verticalmente su più strati all'interno di un singolo chip durante la fabbricazione su wafer. [3]

### Cosa ha presentato Samsung Electronics all'IEDM 2026 il 15 dicembre 2026?

Secondo il programma tecnico dell'IEEE IEDM 2026 e la stampa coreana, Samsung Electronics ha presentato nella Sessione 11 un prototipo di ricerca di DRAM 3D impilata verticalmente a 16 strati. [1][2][3]

### Come differisce l'articolo DRAM di SK hynix all'IEDM 2026 dalla 3D DRAM di Samsung?

Anziché l'impilamento verticale delle celle a 16 strati, SK hynix ha presentato un prototipo distinto di DRAM 4F2 senza condensatore che rimuove il condensatore tradizionale e immagazzina i dati nel corpo del transistor per ridurre l'area della cella di circa un terzo rispetto al 6F2. [3]

### La Vertical 3D DRAM a 16 strati è pronta per la produzione commerciale di massa?

No. La presentazione all'IEDM 2026 riguarda un prototipo di ricerca; la resa produttiva, la durabilità a lungo termine, la tempistica di produzione di massa e le prestazioni del prodotto commerciale restano non confermate. [2][3]

## Frasi citabili

- La Vertical 3D DRAM impila le celle di memoria verticalmente su più strati all'interno di un singolo chip durante la fabbricazione su wafer, distinguendosi dall'impilamento di die separati a livello di packaging della HBM. [2][3]
- Il 15 dicembre 2026 all'IEEE IEDM 2026 (Sessione 11), Samsung Electronics ha presentato un prototipo di ricerca di DRAM 3D impilata verticalmente a 16 strati. [1][2][3]
- Nella stessa sessione dell'IEDM 2026, SK hynix ha presentato un prototipo distinto di DRAM 4F2 senza condensatore che raggiunge 170 secondi di ritenzione dei dati a 85 C con un'area di cella inferiore di circa un terzo rispetto a 6F2. [3]
- Sia la 3D DRAM a 16 strati di Samsung sia la DRAM 4F2 senza condensatore di SK hynix sono prototipi di ricerca le cui rese e tempistiche di produzione di massa non sono ancora confermate. [2][3]

## Cronologia

- 2026-12-12: Si apre a San Francisco il 72o IEEE International Electron Devices Meeting (IEDM 2026), che prosegue fino al 16 dicembre con circa 280 articoli. [1][3][4]
- 2026-12-15: Samsung Electronics presenta il proprio prototipo di DRAM 3D impilata verticalmente a 16 strati nella Sessione 11 dell'IEDM 2026 insieme all'articolo di SK hynix sulla DRAM 4F2 senza condensatore. [1][2][3]

## Fonti

1. IEDM 2026 Technical Program. IEEE International Electron Devices Meeting. pubblicato 2026-11-30. https://ieee-iedm.org/wp-content/uploads/2026/11/2026_IEDM_Program_v3.pdf (verificato 2026-12-15; tier 2: academic or news)
2. 평면에서 수직으로 … 삼성 '3D D램' 기술 공개. Maeil Business Newspaper. pubblicato 2026-12-15. https://www.mk.co.kr/news/business/12234871 (verificato 2026-12-15; tier 2: academic or news)
3. 삼성 '수직 적층' vs SK '무(無)커패시터'…IEDM 2026서 미래 D램 표준 진검승부. Electronic Times. pubblicato 2026-12-14. https://www.etnews.com/20261214000360 (verificato 2026-12-15; tier 2: academic or news)
4. IEDM 2026 개막: 소자가 아니라 시스템이 첫날의 메시지였다. VLSI.kr. pubblicato 2026-12-14. https://www.vlsi.kr/ko/iedm-2026-opening-flash-ko/ (verificato 2026-12-15; tier 2: academic or news)
5. “D램 미세화 한계 넘자”…삼성·SK, ‘주변회로’서 AI 메모리 해법 찾는다. Herald Business. pubblicato 2026-12-15. https://mbiz.heraldcorp.com/article/10970311 (verificato 2026-12-15; tier 2: academic or news)
6. 'Memory performance is AI performance': SK hynix presents vision for integrated AI memory platform in IEDM 2026 plenary keynote. SK hynix Newsroom. https://news.skhynix.com/en/keynote-speech-in-iedm-2026/ (verificato 2026-12-15; tier 3: official site)

## Cita questa pagina

Mimirwiki. "DRAM 3D verticale." Versione dedd958b, 2026-12-15. https://mimirwiki.com/it/wiki/vertical-3d-dram
---

Canonical page: [https://mimirwiki.com/it/wiki/vertical-3d-dram](https://mimirwiki.com/it/wiki/vertical-3d-dram)
