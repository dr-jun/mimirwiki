---
title: "HBM4E"
subtitle: "Hochbandbreitenspeicher der siebten Generation für KI-Prozessoren"
canonical_url: https://mimirwiki.com/de/wiki/hbm4e
language: de
page_class: concept
revision_sha256: a63b977e259fe9bd912e782119b9eb891a5bacee671010c167dcf1b79c8659af
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/hbm4e.md
  txt: https://mimirwiki.com/de/wiki/hbm4e.txt
  json: https://mimirwiki.com/de/wiki/hbm4e.json
  jsonld: https://mimirwiki.com/de/wiki/hbm4e.jsonld
translations:
  en: https://mimirwiki.com/wiki/hbm4e
  ko: https://mimirwiki.com/ko/wiki/hbm4e
  ja: https://mimirwiki.com/ja/wiki/hbm4e
  zh: https://mimirwiki.com/zh/wiki/hbm4e
  es: https://mimirwiki.com/es/wiki/hbm4e
  fr: https://mimirwiki.com/fr/wiki/hbm4e
  pt: https://mimirwiki.com/pt/wiki/hbm4e
  ru: https://mimirwiki.com/ru/wiki/hbm4e
  it: https://mimirwiki.com/it/wiki/hbm4e
  hi: https://mimirwiki.com/hi/wiki/hbm4e
  ar: https://mimirwiki.com/ar/wiki/hbm4e
---

> Canonical page: [https://mimirwiki.com/de/wiki/hbm4e](https://mimirwiki.com/de/wiki/hbm4e)

# HBM4E

> HBM4E ist Hochbandbreitenspeicher der siebten Generation für KI-Prozessoren. Das Speichertechnologie-Unternehmen Rambus beziffert die Rate auf 16 Gbit/s pro Pin und rund 4,1 TB/s pro Stapel, das Doppelte der HBM4-Standardrate. Samsung Electronics lieferte am 29. Mai 2026 erste Muster aus. SK hynix gab am 27. Dezember 2026 den Beginn der Massenproduktion einer 8-lagigen 32-GB-Version bekannt.

HBM4E ist die siebte Generation von Hochbandbreitenspeicher (High Bandwidth Memory, HBM), einem Speichertyp, bei dem DRAM-Chips übereinander gestapelt und direkt neben einem KI-Prozessor platziert werden. Er liefert Daten schneller an den Prozessor als die Vorgängergeneration HBM4. An der Unterseite jedes Stapels befindet sich ein Basis-Die (Base Die), ein Chip, der den Datenverkehr zwischen Speicher und Prozessor steuert. SK hynix, Samsung Electronics und Micron entwickeln oder fertigen HBM4E für KI-Prozessoren, die ab 2027 erwartet werden.

**Auch bekannt als:** High Bandwidth Memory 4E, HBM der 7. Generation

## Wichtige Fakten

- **Geschwindigkeit (Rambus-Vergleich):** 16 Gbit/s pro Pin; 4.096 GB/s pro Stapel [7]
- **Erste Muster:** Samsung Electronics, 12-lagig, 48 GB, 29. Mai 2026 (Stand 2026-05-29) [5]
- **SK hynix Muster:** 12-lagig, 48 GB, 18. Juni 2026 (Stand 2026-06-18) [2]
- **SK hynix Massenproduktion:** 8-lagig, 32 GB, angekündigt am 27. Dezember 2026 (Stand 2026-12-27) [1]
- **Standard der Vorgängergeneration:** HBM4, JEDEC-Standard JESD270-4A (Dezember 2025) [6]

## Grunddaten

- **Generation:** HBM der 7. Generation (Nachfolger von HBM4) [11]
- **Speichertyp:** Auf einem Basis-Die gestapelte DRAM-Chips [1]
- **Schnittstellenbreite:** 2.048 Bit, identisch mit HBM4 [7]
- **Geschwindigkeit (Rambus-Vergleich):** 16 Gbit/s pro Pin; 4.096 GB/s pro Stapel [7]
- **Angekündigte Kapazitäten:** 8-lagig 32 GB, 12-lagig 48 GB, 16-lagig 64 GB (geplant) [5]
- **Standard der Vorgängergeneration:** JEDEC JESD270-4A, Version 1.1 (Dezember 2025) [6]
- **Hauptfertiger:** SK hynix, Samsung Electronics, Micron [9]
- **Jüngster Meilenstein:** SK hynix startet Massenproduktion der 8-lagigen 32-GB-Version (27.12.2026) (Stand 2026-12-27) [1]

## Funktionsweise von HBM4E und Einsatz in KI-Chips

Wie frühere Generationen von Hochbandbreitenspeicher stapelt auch HBM4E DRAM-Chips übereinander und platziert den Stapel unmittelbar neben dem Prozessor.[6][7] Beide sind über einen sehr breiten Datenpfad mit 2.048 Datenleitungen verbunden, sodass große Datenmengen gleichzeitig übertragen werden können.[7] KI-Prozessoren sind darauf angewiesen, da die Speicherbandbreite zu einem wesentlichen Engpass bei KI-Anwendungen geworden ist.[7]

Der Basis-Die (Base Die) an der Unterseite des Stapels steuert den Datenaustausch zwischen den gestapelten DRAM-Chips und dem restlichen System.[1] Die Zwischenräume der Chips werden aufgefüllt, um die Schaltkreise zu schützen. SK hynix bezeichnet sein Verfahren als Advanced MR-MUF: Dabei wird ein flüssiges Schutzmaterial zwischen die Chips injiziert und ausgehärtet.[1]

## Vergleich von HBM4E mit HBM3E und HBM4

HBM4 verdoppelte die Schnittstellenbreite gegenüber HBM3E, und HBM4E verdoppelt die HBM4-Standardgeschwindigkeit pro Pin; dies geht aus Angaben von Rambus hervor, einem Unternehmen, das Speichercontroller-Designs vertreibt.[7] Der vom Branchenverband JEDEC veröffentlichte HBM4-Standard trägt die Bezeichnung JESD270-4A (Version 1.1, Dezember 2025).[6]

| Generation | Geschwindigkeit pro Pin | Schnittstellenbreite | Bandbreite pro Stapel |
| --- | --- | --- | --- |
| HBM3E | 9,6 Gbps [7] | 1.024 Bit [7] | 1.229 GB/s [7] |
| HBM4 | 8,0 Gbps [7] | 2.048 Bit [7] | 2.048 GB/s [7] |
| HBM4E | 16,0 Gbps [7] | 2.048 Bit [7] | 4.096 GB/s [7] |

Gbps steht für Gigabit pro Sekunde (Gbit/s). Reale Produkte weichen von diesen Referenzwerten ab. So meldete Samsung Electronics für seinen HBM4 in Tests eine Rate von 11,7 Gbps.[5]

## HBM4E-Entwicklung bei SK hynix, Samsung Electronics und Micron

SK hynix, Samsung Electronics und Micron haben mit Stand Dezember 2026 Produkte oder Pläne für HBM4E angekündigt.[1][5][9]

| Unternehmen | Lagen und Kapazität | Geschwindigkeit laut Unternehmen | Basis-Die | Status |
| --- | --- | --- | --- | --- |
| [SK hynix](https://mimirwiki.com/de/wiki/sk-hynix) | 8-lagig 32 GB und 12-lagig 48 GB [1] | Mehr als 16 Gbit/s pro Pin (8-lagig) [1] | 12-nm-Prozess [1] | 12-lagige Muster im Juni 2026; 8-lagige Version in Massenproduktion, angekündigt am 27. Dezember 2026 [1][2] |
| [Samsung Electronics](https://mimirwiki.com/de/wiki/samsung-foundry) | 12-lagig 48 GB; 8-lagig 32 GB und 16-lagig 64 GB geplant [5] | 14 Gbit/s pro Pin, bis zu 16 Gbit/s; bis zu 3,6 TB/s pro Stapel [5] | 4-nm-Prozess, gefertigt von Samsung Foundry [5] | 12-lagige Muster im Mai 2026; Massenproduktion geplant für die erste Jahreshälfte 2027, laut SamMobile möglicherweise ab März [5][8] |
| [Micron Technology](https://mimirwiki.com/de/wiki/micron-technology) | Nicht bekannt gegeben | Nicht bekannt gegeben | Kundenspezifische Versionen gefertigt von TSMC [10] | Massenproduktion geplant für 2027 [9] |

Sowohl SK hynix als auch Samsung fertigen die DRAM-Chips im Prozess der sechsten Generation der 10-nm-Klasse, bekannt als 1c.[1][5] Laut Samsung ist sein 12-lagiger HBM4E um 16 % energieeffizienter als HBM4 und weist einen um mehr als 14 % verbesserten Wärmewiderstand auf.[5]

## Ankündigung der Massenproduktion von 8-lagigem HBM4E durch SK hynix

SK hynix gab am 27. Dezember 2026 bekannt, die Entwicklung von HBM4E abgeschlossen und die Massenproduktion der 8-lagigen Version (8-high) aufgenommen zu haben. Jeder Stapel umfasst acht 32-Gigabit-DRAM-Chips, was einer Gesamtkapazität von 32 GB entspricht.[1] Der Nachrichtenagentur Yonhap zufolge hatte zuvor noch kein anderes Unternehmen 8-lagigen HBM4E in Serie gefertigt.[11] Laut SK hynix erreicht das Produkt mehr als 16 Gbit/s pro Pin und ist über 20 % energieeffizienter als HBM4. Dieser Wert bezieht sich auf den direkten Vergleich der beiden Speicherprodukte.[1]

Bereits im Juni 2026 hatte SK hynix Muster einer 12-lagigen 48-GB-Version ausgeliefert.[2] Das Unternehmen entschied sich jedoch zuerst für die Massenproduktion der 8-lagigen Variante, da Kunden für den Bau zusätzlicher KI-Beschleuniger mehr HBM-Stapel benötigen und sich die Nachfrage daher hin zu 8-lagigen 32-GB-Stapeln verlagert habe.[1] Wie *The Hankyoreh* berichtete, dient die erste Produktionscharge vorwiegend zu Testzwecken bei Kunden.[3] Die Auslieferung in großem Maßstab soll sich laut SK hynix nach den Markteinführungsplänen der Kundenprodukte richten.[1]

## Geplante KI-Beschleuniger und Lieferausblick für HBM4E

HBM4E ist für KI-Beschleuniger konzipiert, also jene Prozessoren, mit denen KI-Modelle trainiert und ausgeführt werden. *The Korea Times* berichtete im Juni 2026, dass [Nvidias](https://mimirwiki.com/de/wiki/nvidia) für 2027 erwarteter Vera Rubin Ultra voraussichtlich 12 HBM4E-Stapel pro GPU nutzen wird, verglichen mit acht HBM4-Stapeln beim Modell Vera Rubin.[4]

Die zunehmende Verbreitung von HBM wirkt sich auch auf die Anlagen zur Chipherstellung aus. Die Forschungsgruppe Epoch AI schätzte im Dezember 2026, dass HBM im Zeitraum von 2023 bis 2026 rund 60 % des Wachstums beim Einsatz der [extrem ultravioletten Lithografie (EUV-Lithografie)](https://mimirwiki.com/de/wiki/euv-lithography) für Nvidias KI-Chips ausmachte.[12]

## Häufig gestellte Fragen

### Was ist HBM4E?

HBM4E ist die siebte Generation von Hochbandbreitenspeicher (High Bandwidth Memory). Dabei werden DRAM-Chips übereinander gestapelt und neben einem KI-Prozessor platziert, sodass Daten den Prozessor schneller erreichen als bei der Vorgängergeneration HBM4. [1][7][11]

### Wie unterscheidet sich HBM4E von HBM4?

HBM4E überträgt Daten schneller über dieselbe 2.048-Bit-Schnittstelle wie HBM4. In einem Vergleich von Rambus arbeitet HBM4E mit 16 Gbit/s pro Pin und 4.096 GB/s pro Stapel, was der doppelten HBM4-Standardgeschwindigkeit von 8 Gbit/s und 2.048 GB/s entspricht. Reale Produkte weichen davon ab: Samsungs HBM4 erreichte in Tests 11,7 Gbit/s. [5][7]

### Wie schnell ist HBM4E?

In einem Vergleich von Rambus wird HBM4E mit 16 Gbit/s pro Pin beziehungsweise 4.096 GB/s pro Stapel angegeben. Laut SK hynix erreicht sein 8-lagiges Produkt mehr als 16 Gbit/s pro Pin. Samsung Electronics gibt für seine 12-lagigen Muster 14 Gbit/s an, wobei bis zu 16 Gbit/s erreicht werden können. [1][5][7]

### Wann hat SK hynix mit der HBM4E-Massenproduktion begonnen?

SK hynix gab den Start der HBM4E-Massenproduktion am 27. Dezember 2026 mit der 8-lagigen 32-GB-Version bekannt. Der Nachrichtenagentur Yonhap zufolge handelte es sich um den ersten 8-lagigen HBM4E in Serienfertigung. Die Belieferung in großem Umfang richtet sich nach den Markteinführungsplänen der Kundenprodukte. [1][11]

### Warum fertigte SK hynix 8-lagigen HBM4E vor der 12-lagigen Version in Serie?

Laut SK hynix hat sich die Kundennachfrage auf die 8-lagige 32-GB-Version verlagert, da der Bau von mehr KI-Beschleunigern eine größere Anzahl an HBM-Stapeln erfordert. Im Juni 2026 hatte das Unternehmen bereits 12-lagige 48-GB-Muster ausgeliefert. Wie The Hankyoreh berichtete, ist die erste 8-lagige Produktion hauptsächlich für Kundentests bestimmt. [1][2][3]

### Wann werden Samsung Electronics und Micron HBM4E in Serie fertigen?

Samsung Electronics plante die Massenproduktion ursprünglich für die erste Jahreshälfte 2027; am 14. Dezember 2026 berichtete SamMobile unter Berufung auf eine südkoreanische Zeitung, dass der Termin auf März 2027 vorgezogen wurde. Micron plant die Massenproduktion von HBM4E laut TrendForce für das Jahr 2027. [8][9]

## Zitierfähige Sätze

- HBM4E ist die siebte Generation von Hochbandbreitenspeicher, bei dem DRAM-Chips auf einem Basis-Die neben einem KI-Prozessor gestapelt werden. [1][11]
- In einem Vergleich von Rambus erreicht HBM4E über eine 2.048-Bit-Schnittstelle 16 Gbit/s pro Pin und damit 4.096 GB/s pro Stapel, das Doppelte der HBM4-Standardrate. [7]
- JEDEC veröffentlichte den Standard JESD270-4A (Version 1.1) für die Vorgängergeneration HBM4 im Dezember 2025. [6]
- SK hynix gab am 27. Dezember 2026 den Start der Massenproduktion von 8-lagigem 32-GB-HBM4E bekannt, was laut der Nachrichtenagentur Yonhap ein Novum in der Branche darstellte. [1][11]
- Laut SK hynix erreicht sein 8-lagiger HBM4E mehr als 16 Gbit/s pro Pin und ist über 20 % energieeffizienter als HBM4. [1]
- Samsung Electronics begann am 29. Mai 2026 mit der Auslieferung von 12-lagigen 48-GB-HBM4E-Mustern und gibt deren Geschwindigkeit mit 14 Gbit/s pro Pin an, wobei bis zu 16 Gbit/s möglich sind. [5]
- Micron plant die Massenproduktion von HBM4E für 2027, wobei TSMC die kundenspezifischen Basis-Dies fertigen soll. [9][10]
- The Korea Times berichtete im Juni 2026, dass Nvidias für 2027 erwarteter Vera Rubin Ultra voraussichtlich 12 HBM4E-Stapel pro GPU verwenden wird. [4]

## Zeitleiste

- 2024-12-20: Tom's Hardware berichtet, dass TSMC kundenspezifische HBM4E-Basis-Dies für Micron fertigen wird. [10]
- 2025-12-01: JEDEC veröffentlicht den HBM4-Standard JESD270-4A (Version 1.1, datiert auf Dez. 2025). [6]
- 2026-05-29: Samsung Electronics liefert 12-lagige HBM4E-Muster mit 48 GB an Kunden aus. [5]
- 2026-06-18: SK hynix liefert 12-lagige HBM4E-Muster mit 48 GB an Kunden aus. [2]
- 2026-12-14: SamMobile berichtet, dass Samsung Electronics seine HBM4E-Massenproduktion auf März 2027 vorgezogen hat. [8]
- 2026-12-27: SK hynix gibt den Beginn der Massenproduktion von 8-lagigem HBM4E mit 32 GB bekannt. [1][11]

## Quellen

1. SK hynix Completes Development and Begins Mass Production of 'HBM4E'. SK hynix. veröffentlicht 2026-12-27. https://news.skhynix.com/en/mass-production-hbm4e/ (geprüft 2026-12-28; tier 3: official site)
2. SK hynix Ships Samples of 12-Layer Next-Gen 'HBM4E'. SK hynix. veröffentlicht 2026-06-18. https://news.skhynix.com/en/sk-hynix-ships-samples-of-12-layer-next-gen-hbm4e-2/ (geprüft 2026-12-28; tier 3: official site)
3. SK하이닉스, 차세대 메모리 'HBM4E' 8단 양산 개시. 한겨레. veröffentlicht 2026-12-27. https://www.hani.co.kr/arti/economy/marketing/1293787.html (geprüft 2026-12-28; tier 2: academic or news)
4. SK hynix ships 12-high HBM4E samples to customers. The Korea Times. veröffentlicht 2026-06-18. https://www.koreatimes.co.kr/business/tech-science/20260618/sk-hynix-ships-12-high-hbm4e-samples-to-customers (geprüft 2026-12-28; tier 2: academic or news)
5. Samsung Electronics Begins Shipment of Industry-First HBM4E Samples. Samsung Electronics. veröffentlicht 2026-05-29. https://news.samsung.com/global/samsung-electronics-begins-shipment-of-industry-first-hbm4e-samples (geprüft 2026-12-28; tier 3: official site)
6. High Bandwidth Memory (HBM4) DRAM. JEDEC. veröffentlicht 2025-12-01. https://www.jedec.org/standards-documents/docs/jesd270-4a (geprüft 2026-12-28; tier 2: academic or news)
7. High Bandwidth Memory (HBM): Everything You Need to Know. Rambus. veröffentlicht 2026-03-04. https://www.rambus.com/blogs/hbm3-everything-you-need-to-know/ (geprüft 2026-12-28; tier 3: official site)
8. Samsung could become the world's first company to mass-produce HBM4E chips. SamMobile. veröffentlicht 2026-12-14. https://www.sammobile.com/news/samsung-become-world-first-company-make-hbm4e-chips/ (geprüft 2026-12-28; tier 2: academic or news)
9. [News] Samsung Starts Shipping Industry-First HBM4E Samples 3 Months After HBM4 Ramp; Performance Up 20%+. TrendForce. veröffentlicht 2026-05-29. https://www.trendforce.com/news/2026/05/29/news-samsung-starts-shipping-industry-first-hbm4e-samples-three-months-after-hbm4-mass-production-performance-up-over-20/ (geprüft 2026-12-28; tier 2: academic or news)
10. Micron's HBM4E heralds a new era of customized memory for AI GPUs and beyond. Tom's Hardware. veröffentlicht 2024-12-20. https://www.tomshardware.com/pc-components/gpus/microns-hbm4e-heralds-a-new-era-of-customized-memory-for-ai-gpus-and-beyond (geprüft 2026-12-28; tier 2: academic or news)
11. SK하이닉스, 7세대 HBM4E 개발 완료…세계 최초 8단 양산 개시(종합). 연합뉴스. veröffentlicht 2026-12-27. https://www.yna.co.kr/view/AKR20261227012800003 (geprüft 2026-12-28; tier 2: academic or news)
12. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. veröffentlicht 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (geprüft 2026-12-28; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "HBM4E." Version a63b977e, 2026-12-28. https://mimirwiki.com/de/wiki/hbm4e
---

Canonical page: [https://mimirwiki.com/de/wiki/hbm4e](https://mimirwiki.com/de/wiki/hbm4e)
