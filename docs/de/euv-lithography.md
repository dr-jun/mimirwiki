---
title: "Extrem-ultraviolette Lithografie (EUV)"
subtitle: "Chipherstellungsverfahren mit Licht der Wellenlänge 13,5 nm"
canonical_url: https://mimirwiki.com/de/wiki/euv-lithography
language: de
page_class: concept
revision_sha256: 6d31d575071841e33b35f21f5f9541c446269d0e4d5dc2898d0b68f77936ded4
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/de/wiki/euv-lithography.md
  txt: https://mimirwiki.com/de/wiki/euv-lithography.txt
  json: https://mimirwiki.com/de/wiki/euv-lithography.json
  jsonld: https://mimirwiki.com/de/wiki/euv-lithography.jsonld
translations:
  en: https://mimirwiki.com/wiki/euv-lithography
  ko: https://mimirwiki.com/ko/wiki/euv-lithography
  ja: https://mimirwiki.com/ja/wiki/euv-lithography
  zh: https://mimirwiki.com/zh/wiki/euv-lithography
  es: https://mimirwiki.com/es/wiki/euv-lithography
  fr: https://mimirwiki.com/fr/wiki/euv-lithography
  pt: https://mimirwiki.com/pt/wiki/euv-lithography
  ru: https://mimirwiki.com/ru/wiki/euv-lithography
  it: https://mimirwiki.com/it/wiki/euv-lithography
  hi: https://mimirwiki.com/hi/wiki/euv-lithography
  ar: https://mimirwiki.com/ar/wiki/euv-lithography
---

> Canonical page: [https://mimirwiki.com/de/wiki/euv-lithography](https://mimirwiki.com/de/wiki/euv-lithography)

# Extrem-ultraviolette Lithografie (EUV)

> Die extrem-ultraviolette Lithografie (EUV) belichtet die komplexesten Schichten fortschrittlicher Chips mit Licht von 13,5 nm Wellenlänge. Ausschließlich ASML fertigt diese Anlagen, die laut Tom's Hardware jeweils rund 180 Millionen US-Dollar oder beim neueren High-NA-Typ etwa 380 Millionen US-Dollar kosten. Nach China wurden sie nie verkauft. Die Forschungsgruppe Epoch AI schätzt, dass die Fertigung der KI-Chips von Nvidia im Jahr 2026 etwa 5,8 bis 8,9 % der weltweiten EUV-Kapazität beanspruchte.

Die extrem-ultraviolette Lithografie (EUV) ist ein Verfahren der Chipherstellung, bei dem Schaltkreismuster mithilfe von extrem kurzwelligem Licht mit einer Wellenlänge von 13,5 Nanometern auf Siliziumwafer belichtet werden. Chiphersteller nutzen sie für die feinsten Strukturen in fortschrittlichen KI- und Smartphone-Chips. Da selbst Luft dieses Licht absorbiert, arbeiten die Anlagen im Vakuum und verwenden Spiegel anstelle von Linsen. Das niederländische Unternehmen ASML ist der einzige Hersteller von EUV-Anlagen.

**Auch bekannt als:** EUV, EUVL, EUV-Lithografie, High-NA-EUV

## Wichtige Fakten

- **Wellenlänge:** 13,5 nm, mehr als 14-mal kürzer als das 193-nm-Licht älterer Anlagen [2]
- **Hersteller:** Ausschließlich ASML; 48 ausgelieferte EUV-Systeme im Jahr 2025 [7]
- **Preis (Tom's Hardware):** Etwa 180 Mio. US-Dollar (NXE:3800E); etwa 380 Mio. US-Dollar (EXE:5200B, High-NA) (Stand 2026-05-01) [7]
- **Auflösung:** 13 nm (Standard-EUV); 8 nm (High-NA-EUV) [3]
- **Anteil für Nvidias KI-Chips (Schätzung von Epoch AI):** 5,8-8,9 % der weltweiten EUV-Kapazität im Jahr 2026 (Stand 2026-12-22) [1]

## Grunddaten

- **Wellenlänge:** 13,5 nm [2]
- **Lichtquelle:** Zinntropfen-Laserplasma (50.000-mal pro Sekunde) [2]
- **Optik:** Vakuum-Strahlengang, Mehrschichtspiegel, reflektierendes Retikel [3]
- **Standard-EUV (NXE):** 0,33 NA, 13 nm Auflösung [3]
- **High-NA-EUV (EXE):** 0,55 NA, 8 nm Auflösung [3]
- **Hersteller:** ASML (einziger Hersteller) [1]
- **Auslieferungen 2025:** 48 EUV-Anlagen (Tom's Hardware) [7]
- **Berichtete Preise:** Etwa 180 Mio. US-Dollar (NXE:3800E); etwa 380 Mio. US-Dollar (EXE:5200B) (Stand 2026-05-01) [7]

## Wie extrem-ultraviolette Lithografie Licht erzeugt und Schaltkreise druckt

Zur Erzeugung von Licht mit 13,5 nm Wellenlänge verschießt die kommerzielle EUV-Lithografie laut [ASML](https://mimirwiki.com/de/wiki/asml) Tröpfchen aus geschmolzenem Zinn mit einem Durchmesser von etwa 25 Mikrometern und einer Geschwindigkeit von 70 Metern pro Sekunde.[2] Ein erster, schwächerer Laserpuls flacht jedes Tröpfchen ab, und ein zweiter, stärkerer Puls verdampft es zu Plasma, das extrem-ultraviolettes Licht abstrahlt; dies geschieht 50.000-mal pro Sekunde.[2]

Da Luft 13,5-nm-Licht absorbiert, verläuft der gesamte Strahlengang im Vakuum.[3] Anstelle von Glaslinsen lenken EUV-Systeme das Licht über Mehrschichtspiegel um und verkleinern dabei das Schaltkreismuster eines reflektierenden Retikels (der Vorlagenmaske) um das Vierfache auf den Siliziumwafer.[3] Chiphersteller belichten nicht jede Schicht mit EUV: Nur für die komplexesten Schichten kommt EUV zum Einsatz, während für einfachere Schichten weiterhin ältere Anlagen mit tiefem Ultraviolett (DUV) genutzt werden.[3]

## Vergleich von DUV, EUV und High-NA-EUV

Eine kürzere Wellenlänge ermöglicht feinere Strukturen. Ältere Anlagen für tiefes Ultraviolett (DUV) mit Argonfluorid-Laser nutzen Licht mit 193 nm Wellenlänge; EUV-Licht ist mehr als 14-mal kurzwelliger.[2] Die numerische Apertur (NA) beschreibt, wie viel Licht die Optik einfangen kann, wobei eine höhere NA ebenfalls feinere Linien erlaubt.[3][6]

| Verfahren | Wellenlänge | NA | Kleinste Strukturgröße | Beispielanlage |
| --- | --- | --- | --- | --- |
| DUV (Argonfluorid) | 193 nm [2] | 1,35 (Immersion NXT:2100i) [7] | 38 nm (ASML) [2] | TWINSCAN NXT:2100i [7] |
| EUV (Low-NA) | 13,5 nm [2] | 0,33 [3] | 13 nm [3] | NXE:3800E [7] |
| High-NA-EUV | 13,5 nm [2] | 0,55 [3] | 8 nm [3] | EXE:5200B [7] |

High-NA-EUV bringt laut *Semiconductor Engineering* neue Herausforderungen mit sich. Das Bild bleibt nur über einen geringeren Höhenbereich scharf, und die in einem Schritt belichtete Fläche ist in einer Richtung kleiner, sodass große Chipdesigns unter Umständen aus zwei Belichtungen zusammengesetzt werden müssen.[6]

## Geschichte der EUV-Lithografie vom Labor bis zur Fabrik

Nach der historischen Darstellung von ASML projizierte der japanische Forscher Hiroo Kinoshita Mitte der 1980er-Jahre die ersten EUV-Bilder und stellte das Ergebnis 1986 auf einer Konferenz vor.[4] ASML begann 1997 mit der Entwicklung von EUV-Systemen und lieferte 2006 seine ersten Prototypen an das belgische Forschungszentrum imec sowie an die State University of New York in Albany aus.[4]

Im Jahr 2010 lieferte ASML sein erstes Vorseriengerät, die `NXE:3100`, an ein Forschungslabor von Samsung. Es dauerte neun weitere Jahre, bis Kunden mit EUV gefertigte Produkte auf den Markt brachten.[4] Nach eigenen Angaben investierte ASML über einen Zeitraum von 17 Jahren mehr als 6 Milliarden Euro, um EUV zur Serienreife zu führen.[3]

## Hersteller von EUV-Anlagen, Preise, Anwender und Exportregeln für China

ASML aus den Niederlanden ist das einzige Unternehmen, das EUV-Anlagen herstellt.[1][7] Laut *Tom's Hardware* (1. Mai 2026) lieferte ASML im Jahr 2025 insgesamt 48 EUV-Systeme aus, deren Preis bei rund 180 Millionen US-Dollar für eine `NXE:3800E` und rund 380 Millionen US-Dollar für eine High-NA-Anlage des Typs `EXE:5200B` lag.[7] TrendForce berichtete am 17. Juli 2025, ASML habe die erste Auslieferung einer High-NA-Anlage der Reihe `EXE:5200` bestätigt, die Berichten zufolge mit Intels Vorbereitungen für den `14A`-Prozess zusammenhing.[9]

- **Intel:** Plant den Einsatz von High-NA-EUV beim `14A`-Prozess und strebt die Risikoproduktion für 2027 an (*Tom's Hardware*).[7]
- **SK hynix:** Installierte im September 2025 ein kommerzielles High-NA-System in seinem Werk M16 im südkoreanischen Icheon (*Tom's Hardware*).[7]
- **[Samsung Electronics](https://mimirwiki.com/de/wiki/samsung-foundry):** Erhielt im Oktober 2025 seine erste `EXE:5200B` (*Tom's Hardware*).[7]
- **TSMC:** Erklärte, bei seinen Fertigungsknoten `A16` und `A14` kein High-NA-EUV einzusetzen (*Tom's Hardware*).[7]
- **imec:** Gab am 18. März 2026 das Eintreffen eines High-NA-Systems vom Typ ASML `EXE:5200` bekannt.[5]

EUV-Anlagen wurden nie nach China verkauft. Wie *Tom's Hardware* berichtete, sind Verkäufe seit 2019 auf Druck der USA blockiert, obwohl chinesische Kunden Bestellungen aufgegeben hatten.[7] Das US-Gesetz zur Modernisierung der Exportkontrollen ([Export Controls Modernization Act](https://mimirwiki.com/de/wiki/export-controls-modernization-act)), das der US-Kongress im Dezember 2026 verabschiedete, könnte laut BBC News auch weniger fortschrittliche Anlagen sowie Wartungsleistungen betreffen, falls es in Kraft tritt.[8]

## Geschätzte EUV-Kapazität für KI-Chips von Nvidia

Am 22. Dezember 2026 veröffentlichte die Forschungsgruppe Epoch AI eine modellgestützte Schätzung dazu, wie viel der weltweiten EUV-Wafer-Belichtungskapazität für die Herstellung von KI-Chips von [Nvidia](https://mimirwiki.com/de/wiki/nvidia) aufgewendet wird.[1] Eine Belichtung bedeutet, dass ein Siliziumwafer eine EUV-Anlage einmal durchläuft, um eine einzelne Schaltkreisschicht zu drucken.[1]

| Jahr | Anteil an weltweiter EUV-Kapazität (geschätzte Spanne) | Belichtungen (Schätzung) |
| --- | --- | --- |
| 2023 | 0,6-1,2 % [1] | 0,73 Millionen [1] |
| 2025 | 4,1-6,6 % [1] | 7,4 Millionen [1] |
| 2026 | 5,8-8,9 % [1] | 12,6 Millionen [1] |

Etwa 60 % des Anstiegs entfielen laut Epoch AI auf den mit den Chips verbundenen [Speicher mit hoher Bandbreite (High-Bandwidth Memory, HBM)](https://mimirwiki.com/de/wiki/hbm4e).[1] Im Jahr 2026 nahmen die Belichtungen für Nvidias Chips um geschätzte 72 % zu, während die weltweite EUV-Kapazität um 24 bis 25 % wuchs.[1] Die Schätzungen gehen davon aus, dass Chips zwei Quartale vor ihrem Verkauf belichtet werden, sodass die Zahlen ab dem zweiten Quartal 2026 teilweise auf Absatzprognosen beruhen.[1] Nvidia und seine Zulieferer veröffentlichen nur wenige der zugrunde liegenden Daten.[1]

## Häufig gestellte Fragen

### Was ist extrem-ultraviolette Lithografie (EUV)?

Die extrem-ultraviolette Lithografie (EUV) ist ein Verfahren der Chipherstellung, das Schaltkreise mithilfe von Licht einer Wellenlänge von 13,5 Nanometern auf Siliziumwafer belichtet. Chiphersteller verwenden es für die komplexesten Schichten fortschrittlicher Chips und nutzen für die übrigen Schichten ältere Anlagen mit tiefem Ultraviolett (DUV). [2][3]

### Wer stellt EUV-Lithografieanlagen her?

ASML aus den Niederlanden ist das einzige Unternehmen, das EUV-Anlagen herstellt. Laut Tom's Hardware lieferte es im Jahr 2025 insgesamt 48 dieser Systeme aus. [1][7]

### Wie viel kostet eine EUV-Anlage?

Eine EUV-Anlage kostet etwa 180 Millionen US-Dollar (ASML NXE:3800E), und das neuere High-NA-Modell EXE:5200B kostet laut Angaben von Tom's Hardware vom Mai 2026 rund 380 Millionen US-Dollar. [7]

### Wie unterscheidet sich High-NA-EUV von Standard-EUV?

High-NA-EUV verwendet dasselbe Licht mit 13,5 nm Wellenlänge, fängt jedoch mehr davon ein: Die numerische Apertur (NA) steigt von 0,33 auf 0,55. Dadurch lassen sich Strukturen von 8 nm belichten, verglichen mit 13 nm bei Standard-EUV. Im Gegenzug ist die in einem Schritt belichtete Fläche in einer Richtung kleiner. [3][6]

### Kann China EUV-Lithografieanlagen kaufen?

Nein. EUV-Anlagen wurden nie nach China verkauft, und der Verkauf ist laut Tom's Hardware seit 2019 auf Druck der USA blockiert. Das im Dezember 2026 vom US-Kongress verabschiedete Gesetz zur Modernisierung der Exportkontrollen (Export Controls Modernization Act) könnte bei Inkrafttreten auch weniger fortschrittliche Anlagen und die Wartung betreffen. [7][8]

### Wie viel der weltweiten EUV-Kapazität beanspruchen KI-Chips von Nvidia?

Die Herstellung der KI-Chips von Nvidia beanspruchte laut Epoch AI im Jahr 2026 geschätzte 5,8 bis 8,9 % der weltweiten EUV-Kapazität, nach 0,6 bis 1,2 % im Jahr 2023. Etwa 60 % dieses Wachstums gingen auf den mit den Chips verbundenen Speicher mit hoher Bandbreite (High-Bandwidth Memory) zurück. [1]

## Zitierfähige Sätze

- Die extrem-ultraviolette Lithografie (EUV) belichtet Chipschaltkreise mit 13,5-nm-Licht, dessen Wellenlänge mehr als 14-mal kürzer ist als die 193 nm von Argonfluorid-DUV. [2]
- Laut ASML wird EUV-Licht 50.000-mal pro Sekunde erzeugt, indem Tröpfchen aus geschmolzenem Zinn (etwa 25 Mikrometer breit, 70 m/s schnell) im Vakuum von zwei Laserpulsen getroffen werden. [2][3]
- ASML baut zwei EUV-Klassen: NXE-Systeme mit 0,33 NA (13 nm Auflösung) und High-NA-EXE-Systeme mit 0,55 NA (8 nm Auflösung). [3]
- ASML startete sein EUV-Programm 1997, lieferte 2006 die ersten Prototypen aus und übergab 2010 die Vorserienanlage NXE:3100 an Samsung. [4]
- ASML ist der einzige Hersteller von EUV-Anlagen; laut Tom's Hardware lieferte das Unternehmen 2025 insgesamt 48 Systeme aus, die etwa 180 Millionen US-Dollar (NXE:3800E) beziehungsweise 380 Millionen US-Dollar (High-NA EXE:5200B) kosten. [1][7]
- Intel plant den Einsatz von High-NA-EUV für seinen 14A-Prozess, SK hynix und Samsung Electronics erhielten 2025 High-NA-Anlagen, und TSMC hat angekündigt, bei seinen Prozessen A16 und A14 auf High-NA zu verzichten. [7]
- Epoch AI schätzt, dass die Herstellung von Nvidias KI-Chips im Jahr 2026 etwa 5,8 bis 8,9 % der weltweiten EUV-Kapazität beanspruchte, verglichen mit 0,6 bis 1,2 % im Jahr 2023. [1]
- EUV-Anlagen wurden nie nach China verkauft; der Verkauf ist laut Tom's Hardware seit 2019 auf Druck der USA blockiert. [7]

## Zeitleiste

- 1986: Hiroo Kinoshita stellt auf einer Konferenz die ersten projizierten EUV-Bilder vor. [4]
- 1997: ASML beginnt mit der kommerziellen Entwicklung der EUV-Lithografie. [4]
- 2006: ASML liefert seine ersten EUV-Prototypen an das imec in Belgien und die State University of New York in Albany aus. [4]
- 2010: ASML liefert sein erstes EUV-Vorseriengerät, die NXE:3100, an ein Forschungslabor von Samsung. [4]
- 2025-07-17: TrendForce berichtet, dass ASML seine erste High-NA-EUV-Auslieferung der Reihe EXE:5200 bestätigt hat, die Berichten zufolge mit Intels 14A-Vorbereitungen verknüpft ist. [9]
- 2025-09: SK hynix installiert ein kommerzielles High-NA-EUV-System in seinem Werk M16 in Icheon (Tom's Hardware). [7]
- 2025-10: Samsung Electronics erhält sein erstes High-NA-EUV-System des Typs EXE:5200B (Tom's Hardware). [7]
- 2026-03-18: imec gibt das Eintreffen eines High-NA-EUV-Systems vom Typ ASML EXE:5200 bekannt. [5]
- 2026-12-22: Epoch AI schätzt, dass die Herstellung der KI-Chips von Nvidia im Jahr 2026 etwa 5,8 bis 8,9 % der weltweiten EUV-Kapazität in Anspruch nahm. [1]

## Quellen

1. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. veröffentlicht 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (geprüft 2026-12-28; tier 2: academic or news)
2. Light & lasers - Lithography principles. ASML. https://www.asml.com/en/technology/lithography-principles/light-and-lasers (geprüft 2026-12-28; tier 3: official site)
3. EUV lithography systems - Products. ASML. https://www.asml.com/en/products/euv-lithography-systems (geprüft 2026-12-28; tier 3: official site)
4. Making EUV: from lab to fab. ASML. veröffentlicht 2022-03-30. https://www.asml.com/en/company/stories/2022/making-euv-lab-to-fab (geprüft 2026-12-28; tier 3: official site)
5. Imec receives the world's most advanced High NA EUV system. imec. veröffentlicht 2026-03-18. https://www.imec-int.com/en/press/imec-receives-worlds-most-advanced-high-na-euv-system (geprüft 2026-12-28; tier 3: official site)
6. EUV: Extreme Ultraviolet Lithography. Semiconductor Engineering. https://semiengineering.com/knowledge_centers/manufacturing/lithography/euv/ (geprüft 2026-12-28; tier 2: academic or news)
7. ASML's roadmap for chipmaking lithography tools examined - from DUV to Low-NA, High-NA, Hyper-NA, and beyond. Tom's Hardware. veröffentlicht 2026-05-01. https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na (geprüft 2026-12-28; tier 2: academic or news)
8. China warns of global economic chaos over US chip law. BBC News. veröffentlicht 2026-12-25. https://www.bbc.co.uk/news/articles/c9x22ny8pjpno (geprüft 2026-12-28; tier 2: academic or news)
9. [News] ASML Confirms First High-NA EUV EXE:5200 Shipment, Reportedly Prepping for Intel's 14A in 2027. TrendForce. veröffentlicht 2025-07-17. https://www.trendforce.com/news/2025/07/17/news-asml-confirms-first-high-na-euv-exe5200-shipment-reportedly-prepping-for-intels-14a-in-2027/ (geprüft 2026-12-28; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Extrem-ultraviolette Lithografie (EUV)." Version 6d31d575, 2026-12-28. https://mimirwiki.com/de/wiki/euv-lithography
---

Canonical page: [https://mimirwiki.com/de/wiki/euv-lithography](https://mimirwiki.com/de/wiki/euv-lithography)
