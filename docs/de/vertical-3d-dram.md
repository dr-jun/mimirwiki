---
title: "Vertikaler 3D-DRAM"
subtitle: "DRAM-Architektur der nächsten Generation mit vertikaler Stapelung von Speicherzellen in mehreren Schichten innerhalb eines einzelnen Siliziumchips"
canonical_url: https://mimirwiki.com/de/wiki/vertical-3d-dram
language: de
page_class: concept
revision_sha256: 1b9e9ca28ce53262e8e3699717a280d1442e5343acdfb786f242f195d087f219
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/vertical-3d-dram.md
  txt: https://mimirwiki.com/de/wiki/vertical-3d-dram.txt
  json: https://mimirwiki.com/de/wiki/vertical-3d-dram.json
  jsonld: https://mimirwiki.com/de/wiki/vertical-3d-dram.jsonld
translations:
  en: https://mimirwiki.com/wiki/vertical-3d-dram
  ko: https://mimirwiki.com/ko/wiki/vertical-3d-dram
  ja: https://mimirwiki.com/ja/wiki/vertical-3d-dram
  zh: https://mimirwiki.com/zh/wiki/vertical-3d-dram
  es: https://mimirwiki.com/es/wiki/vertical-3d-dram
  fr: https://mimirwiki.com/fr/wiki/vertical-3d-dram
  pt: https://mimirwiki.com/pt/wiki/vertical-3d-dram
  ru: https://mimirwiki.com/ru/wiki/vertical-3d-dram
  it: https://mimirwiki.com/it/wiki/vertical-3d-dram
  hi: https://mimirwiki.com/hi/wiki/vertical-3d-dram
  ar: https://mimirwiki.com/ar/wiki/vertical-3d-dram
---

> Canonical page: [https://mimirwiki.com/de/wiki/vertical-3d-dram](https://mimirwiki.com/de/wiki/vertical-3d-dram)

# Vertikaler 3D-DRAM

> Auf dem 72. IEEE International Electron Devices Meeting (IEDM 2026) in San Francisco setzte Samsung Electronics für den 15. Dezember 2026 in Session 11 einen Vortrag zur Vorstellung eines vertikal gestapelten 16-Schicht-3D-DRAM-Prototyps an. In derselben Session für DRAM der nächsten Generation stellte SK hynix einen separaten kondensatorlosen 4F2-DRAM-Prototyp vor und verdeutlichte damit konkurrierende Architekturansätze zur Überwindung planarer DRAM-Skalierungsgrenzen für KI-Speicher.

Vertikaler 3D-DRAM (Vertical 3D DRAM) ist eine Architektur für dynamischen Direktzugriffsspeicher (DRAM), bei der Speicherzellen während der Front-End-Fertigung direkt auf dem Siliziumwafer vertikal in mehreren Schichten gestapelt werden, um die Speicherkapazität pro Flächeneinheit zu erhöhen, da sich die planare Skalierung unter 10 nm physikalischen Grenzen nähert. Sie unterscheidet sich von High Bandwidth Memory (HBM), bei dem fertige separate DRAM-Dies während des Packaging gestapelt werden.

**Auch bekannt als:** Vertical 3D DRAM, 3D DRAM, Vertikal gestapelter 3D-DRAM

## Wichtige Fakten

- **Grundkonzept:** Vertikale Stapelung von DRAM-Speicherzellen auf dem Wafer [3]
- **Unterschied zu HBM:** Zellstapelung auf Wafer-Ebene vs. Die-Stapelung beim Packaging [3]
- **IEDM-2026-Meilenstein:** Samsung 16-Schicht-3D-DRAM-Beitrag (15. Dez. 2026) (Stand 2026-12-15) [1]
- **Konkurrierender Ansatz:** SK hynix kondensatorloser 4F2-DRAM (gleiche Session) (Stand 2026-12-15) [3]
- **Reifegrad:** Forschungsprototyp (keine Serienproduktion) (Stand 2026-12-15) [3]

## Grunddaten

- **Konzept:** Vertikaler 3D-DRAM (Vertical 3D DRAM) [3]
- **Fachgebiet:** Halbleiter-Speicherarchitektur [1]
- **Fertigungsstufe:** Front-End-Wafer-Zellstapelung (innerhalb eines Dies) [3]
- **Wichtige Konferenz:** 72. IEEE IEDM 2026 (San Francisco, 12.-16. Dez.) [1]
- **Samsung-Veröffentlichung:** Vertikal gestapelter 16-Schicht-3D-DRAM (Session 11) [1]
- **Abgrenzung zu HBM:** HBM stapelt fertige separate Dies beim Packaging [3]
- **Kommerzieller Status:** F&E- / Prototypenstadium (Serienproduktion offen) [3]

## Zellstapelung bei Vertical 3D DRAM im Vergleich zur Die-Stapelung bei HBM

Herkömmlicher planarer DRAM verkleinert Transistoren und Kondensatoren auf einer einzigen flachen Ebene, ein Ansatz, der unterhalb von 10 Nanometern an physikalische Grenzen stößt, während KI-Arbeitslasten Speicherengpässe verschärfen (wobei NVIDIA-Forschende in einem IEDM-2026-Abstract darauf hinweisen, dass rund 91 % der Leistung beim LLM-Decode auf Datenbewegung statt auf Berechnung entfallen).[3][4]

Vertikaler 3D-DRAM begegnet Dichtegrenzen, indem Speicherzellen während der Wafer-Fertigung innerhalb eines einzelnen Chips vertikal über mehrere Ebenen gestapelt werden, statt allein planare Strukturen zu verkleinern.[2][3] Dies unterscheidet sich strukturell von High Bandwidth Memory (HBM), bei dem mehrere fertige DRAM-Chips in der Back-End-Packaging-Phase übereinandergestapelt werden; Dies mit Vertical 3D DRAM könnten später potenziell mit HBM-Stapelung kombiniert werden, um die Kapazität pro Package zu erweitern.[3]

## Samsungs 16-Schicht-3D-DRAM auf der IEDM 2026 und konkurrierende Pfade

In Session 11 des 72. IEEE International Electron Devices Meeting (IEDM 2026, 12. bis 16. Dezember in San Francisco) präsentierte Samsung Electronics am 15. Dezember 2026 einen vertikal gestapelten 16-Schicht-3D-DRAM-Prototyp.[1][2][3] Im selben Programm stellte SK hynix ein separates Design der nächsten Generation vor und hielt eine IEDM-2026-Plenar-Keynote mit Fokus auf integrierte KI-Speicherplattformen.[3][6]

| Architektur (IEDM-2026-Kontext) | Struktureller Ansatz | Berichteter Status / Unterscheidung | Quelle |
| --- | --- | --- | --- |
| Samsung Vertical 3D DRAM | Stapelt Speicherzellen während der Wafer-Fertigung vertikal in 16 Schichten innerhalb eines Dies | Forschungsbeitrag in Session 11 am 15. Dez. 2026 | [1][2][3] |
| SK hynix kondensatorloser 4F2-DRAM | Entfernt den Kondensator aus der 1T1C-Zelle und speichert Ladung im Transistorkörper (~1/3 kleinere Zelle vs. 6F2, 170 s Datenerhalt bei 85 C) | Separater Forschungsprototyp in Session 11 | [3] |
| Peripherieschaltungs- und Plattformarbeiten | Samsung und SK hynix erforschen zudem Innovationen bei Peripherieschaltungen und integrierten KI-Speicherplattformen | Ergänzende F&E neben der Zellskalierung | [5][6] |

## Abgrenzung zwischen IEDM-Forschungsprototypen und kommerziellem DRAM

Beiträge zu Halbleiterbauelementen auf der IEEE IEDM demonstrieren experimentelle Zellstrukturen und die Machbarkeit der Fertigung, nicht jedoch auslieferbare kommerzielle Speicherprodukte.[1][3][4] Branchenberichte hoben hervor, dass Vertical 3D DRAM und kondensatorloser 4F2-DRAM zwar einen strukturellen Wandel weg von rein planarer Verkleinerung signalisieren, die kommerzielle Einführung jedoch von Fertigungskosten, Prozesskomplexität und Wafer-Ausbeuten abhängt.[3][5]

## Berichtsumfang zu Vertical 3D DRAM und nicht verifizierte Punkte

Dieser Artikel stützt sich auf das technische Programm der IEEE IEDM 2026, die Pressemitteilung zur IEDM-Plenar-Keynote von SK hynix sowie koreanische Fachpresseberichte zur Halbleiterindustrie vom 14. und 15. Dezember 2026.[1][2][3][4][5][6]

Mit Stand vom 15. Dezember 2026 sind Fertigungsausbeuten, langfristige Zellbeständigkeit und Datenerhaltung unter kommerziellen Betriebsbedingungen, Zeitpläne für die Serienproduktion sowie Bandbreiten- oder Leistungsbenchmarks fertiger Produkte für Vertical 3D DRAM nicht belegt.[2][3]

## Häufig gestellte Fragen

### Wie unterscheidet sich Vertical 3D DRAM von High Bandwidth Memory (HBM)?

HBM stapelt mehrere fertige DRAM-Chips während des Packaging, während Vertical 3D DRAM Speicherzellen während der Wafer-Fertigung vertikal in mehreren Schichten innerhalb eines einzelnen Chips stapelt. [3]

### Was präsentierte Samsung Electronics am 15. Dezember 2026 auf der IEDM 2026?

Laut dem technischen Programm der IEEE IEDM 2026 und koreanischen Presseberichten stellte Samsung Electronics in Session 11 einen Forschungsprototyp eines vertikal gestapelten 16-Schicht-3D-DRAM vor. [1][2][3]

### Wie unterscheidet sich der DRAM-Beitrag von SK hynix auf der IEDM 2026 von Samsungs 3D-DRAM?

Statt vertikaler 16-Schicht-Zellstapelung präsentierte SK hynix einen separaten kondensatorlosen 4F2-DRAM-Prototyp, der auf den herkömmlichen Kondensator verzichtet und Daten im Transistorkörper speichert, um die Zellfläche gegenüber 6F2 um rund ein Drittel zu verringern. [3]

### Ist der 16-Schicht-Vertical-3D-DRAM bereit für die kommerzielle Serienproduktion?

Nein. Die Veröffentlichung auf der IEDM 2026 ist ein Forschungsprototyp; Fertigungsausbeute, Langzeitbeständigkeit, Zeitplan für die Serienproduktion und Leistung kommerzieller Produkte sind noch unbestätigt. [2][3]

## Zitierfähige Sätze

- Vertikaler 3D-DRAM stapelt Speicherzellen während der Wafer-Fertigung vertikal über mehrere Schichten innerhalb eines einzelnen Chips und unterscheidet sich damit von der Packaging-Stapelung separater Dies bei HBM. [2][3]
- Am 15. Dezember 2026 präsentierte Samsung Electronics auf der IEEE IEDM 2026 (Session 11) einen Forschungsprototyp eines vertikal gestapelten 16-Schicht-3D-DRAM. [1][2][3]
- In derselben IEDM-2026-Session stellte SK hynix einen separaten kondensatorlosen 4F2-DRAM-Prototyp vor, der 170 Sekunden Datenerhalt bei 85 C mit einer gegenüber 6F2 um rund ein Drittel kleineren Zellfläche erreicht. [3]
- Sowohl Samsungs 16-Schicht-3D-DRAM als auch der kondensatorlose 4F2-DRAM von SK hynix sind Forschungsprototypen, deren Serienproduktionsausbeuten und Zeitpläne noch nicht bestätigt sind. [2][3]

## Zeitleiste

- 2026-12-12: Das 72. IEEE International Electron Devices Meeting (IEDM 2026) beginnt in San Francisco und läuft bis zum 16. Dezember mit rund 280 Fachbeiträgen. [1][3][4]
- 2026-12-15: Samsung Electronics präsentiert seinen vertikal gestapelten 16-Schicht-3D-DRAM-Prototyp in Session 11 der IEDM 2026 neben dem Beitrag von SK hynix zum kondensatorlosen 4F2-DRAM. [1][2][3]

## Quellen

1. IEDM 2026 Technical Program. IEEE International Electron Devices Meeting. veröffentlicht 2026-11-30. https://ieee-iedm.org/wp-content/uploads/2026/11/2026_IEDM_Program_v3.pdf (geprüft 2026-12-15; tier 2: academic or news)
2. 평면에서 수직으로 … 삼성 '3D D램' 기술 공개. Maeil Business Newspaper. veröffentlicht 2026-12-15. https://www.mk.co.kr/news/business/12234871 (geprüft 2026-12-15; tier 2: academic or news)
3. 삼성 '수직 적층' vs SK '무(無)커패시터'…IEDM 2026서 미래 D램 표준 진검승부. Electronic Times. veröffentlicht 2026-12-14. https://www.etnews.com/20261214000360 (geprüft 2026-12-15; tier 2: academic or news)
4. IEDM 2026 개막: 소자가 아니라 시스템이 첫날의 메시지였다. VLSI.kr. veröffentlicht 2026-12-14. https://www.vlsi.kr/ko/iedm-2026-opening-flash-ko/ (geprüft 2026-12-15; tier 2: academic or news)
5. “D램 미세화 한계 넘자”…삼성·SK, ‘주변회로’서 AI 메모리 해법 찾는다. Herald Business. veröffentlicht 2026-12-15. https://mbiz.heraldcorp.com/article/10970311 (geprüft 2026-12-15; tier 2: academic or news)
6. 'Memory performance is AI performance': SK hynix presents vision for integrated AI memory platform in IEDM 2026 plenary keynote. SK hynix Newsroom. https://news.skhynix.com/en/keynote-speech-in-iedm-2026/ (geprüft 2026-12-15; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Vertikaler 3D-DRAM." Version 1b9e9ca2, 2026-12-15. https://mimirwiki.com/de/wiki/vertical-3d-dram
---

Canonical page: [https://mimirwiki.com/de/wiki/vertical-3d-dram](https://mimirwiki.com/de/wiki/vertical-3d-dram)
