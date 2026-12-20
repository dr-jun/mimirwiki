---
title: "CANOS-Stromnetzmodelle"
subtitle: "Graph-Neural-Network-Familie von Google DeepMind für schnellen Wechselstrom-Leistungsfluss und Optimierung von Netzengpässen"
canonical_url: https://mimirwiki.com/de/wiki/canos-power-grid
language: de
page_class: concept
revision_sha256: 6dda4a71d11d6a74a062527e0381fdd0d86dc42202ece0e53ffb13f963f3c5d6
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/canos-power-grid.md
  txt: https://mimirwiki.com/de/wiki/canos-power-grid.txt
  json: https://mimirwiki.com/de/wiki/canos-power-grid.json
  jsonld: https://mimirwiki.com/de/wiki/canos-power-grid.jsonld
translations:
  en: https://mimirwiki.com/wiki/canos-power-grid
  ko: https://mimirwiki.com/ko/wiki/canos-power-grid
  ja: https://mimirwiki.com/ja/wiki/canos-power-grid
  zh: https://mimirwiki.com/zh/wiki/canos-power-grid
  es: https://mimirwiki.com/es/wiki/canos-power-grid
  fr: https://mimirwiki.com/fr/wiki/canos-power-grid
  pt: https://mimirwiki.com/pt/wiki/canos-power-grid
  ru: https://mimirwiki.com/ru/wiki/canos-power-grid
  it: https://mimirwiki.com/it/wiki/canos-power-grid
  hi: https://mimirwiki.com/hi/wiki/canos-power-grid
  ar: https://mimirwiki.com/ar/wiki/canos-power-grid
---

> Canonical page: [https://mimirwiki.com/de/wiki/canos-power-grid](https://mimirwiki.com/de/wiki/canos-power-grid)

# CANOS-Stromnetzmodelle

> CANOS ist die physikbasierte Graph-Neural-Network-Familie von Google DeepMind für die Optimierung von Stromnetzen. Das Modell wurde im März 2024 für die AC-Optimalleistungsflussberechnung (AC-OPF) veröffentlicht. Im Dezember 2026 wurde es um CANOS-PST (Steuerung von Phasenschiebertransformatoren, in synthetischen Tests Überlastungen um 31 % reduziert) und CANOS-Switch (Umkonfiguration von Schaltanlagen in Umspannwerken, in synthetischen Tests Überlastungen um 21 % reduziert) erweitert, mit Beschleunigungen im Millisekundenbereich.

CANOS ist eine Familie von Forschungsmodellen auf Basis von Graph Neural Networks (GNN) von Google DeepMind, die die Optimierung von Wechselstrom-Stromnetzen unter Einhaltung der Netzphysik löst. Aufbauend auf dem AC-OPF-Löser von 2024 stellte DeepMind am 11. Dezember 2026 CANOS-PST und CANOS-Switch vor, die Leitungsüberlastungen mithilfe von Phasenschiebertransformatoren und Schaltanlagen in Umspannwerken verringern sollen.

**Auch bekannt als:** CANOS, CANOS-PST, CANOS-Switch

## Wichtige Fakten

- **Ursprüngliche CANOS-Veröffentlichung:** 26.03.2024 (arXiv:2403.17660) [4]
- **Blogbeitrag zu CANOS-PST und Switch:** 11.12.2026 (Google DeepMind) [1]
- **Steuergerät von CANOS-PST:** Phasenschiebertransformatoren (PSTs) [1]
- **Steuergerät von CANOS-Switch:** Schaltanlagen in Umspannwerken (Topologie) [1]
- **Reduzierung synthetischer Überlastungen:** 31 % (PST) / 21 % (Switch) (Stand 2026-12-11) [1]

## Grunddaten

- **Entwickler:** Google DeepMind [1]
- **Modelltyp:** Graph Neural Network und differenzierbarer Leistungsfluss [1]
- **Basismodell (2024):** CANOS (AC-OPF, bis zu 10.000 Sammelschienen) [4]
- **CANOS-PST-Paper:** arXiv:2612.08029 (eingereicht am 15.10.2026) [2]
- **CANOS-Switch-Paper:** arXiv:2612.11860 (eingereicht am 07.12.2026) [3]
- **Ankündigung von DeepMind:** 11. Dezember 2026 [1]
- **Zitierte Engpasskosten in den USA:** über 17 Mrd. US-Dollar im Jahr 2025 (Switch-Paper) [3]
- **Evaluierungsdatensätze:** Synthetische, an den USA modellierte Netze und Daten des ARPA-E GO [1]

## Hintergrund der CANOS-Stromnetzmodelle und der AC-OPF-Basis von 2024

Netzengpässe im Übertragungsnetz entstehen, wenn bestimmte Leitungen ihre Kapazitätsgrenze erreichen, während benachbarte Leitungen noch freie Kapazität haben. Betreiber müssen dann auf kostspielige Redispatch-Maßnahmen oder Einspeisekürzungen zurückgreifen.[1][3] Das CANOS-Switch-Preprint weist darauf hin, dass sich die Kosten für Übertragungsengpässe allein in den Vereinigten Staaten im Jahr 2025 auf über 17 Mrd. US-Dollar beliefen.[3]

Im März 2024 veröffentlichten Forschende das ursprüngliche **CANOS**-Modell (`arXiv:2403.17660`), ein Graph Neural Network für die AC-Optimalleistungsflussberechnung (AC-OPF). Es sagte Lösungen innerhalb von 1 % der tatsächlichen AC-OPF-Kosten in 33 bis 65 Millisekunden voraus, auf Netzen mit bis zu 10.000 Sammelschienen, auch unter N-1-Topologiestörungen.[4] Diese Arbeit steht im Kontext breiterer Forschung zu physikinformierten Leistungsflussmodellen und topologiebewussten neuronalen Surrogatmodellen.[5][6][7]

## CANOS-PST im Vergleich zu CANOS-Switch

Am 11. Dezember 2026 stellte Google DeepMind gemeinsam zwei Modelle zum Engpassmanagement vor. Beide erweitern CANOS um einen eingebetteten, differenzierbaren Leistungsflusslöser, sodass die vorhergesagten Einstellungen die Physik des Wechselstrom-Leistungsgleichgewichts einhalten.[1][2]

| Modell | Gesteuerte Betriebsmittel | Problemklasse | Ergebnis synthetischer Tests (Dez. 2026) |
| --- | --- | --- | --- |
| CANOS (Basis 2024) | Generatoreinsatz | AC-OPF | Innerhalb von 1 % der Kosten, 33 bis 65 ms, bis zu 10.000 Sammelschienen [4] |
| CANOS-PST (`2612.08029`) | Phasenschiebertransformatoren (PSTs) | Steuerung des Leistungsflusses (MINLP-Stufeneinstellungen) | 31 % weniger Überlastungen (29 PSTs), 2 bis 3 Größenordnungen schneller [1][2] |
| CANOS-Switch (`2612.11860`) | Schaltanlagen in Umspannwerken | Topologieoptimierung (MINLP) | 21 % weniger Überlastungen (15 Schalter) gegenüber 10 % bei einer schnellen Näherung und 20 % bei einem langsameren Optimierer [1][3] |

DeepMind hat beide neuen Modelle an synthetischen Netzen getestet, die US-Übertragungssystemen nachempfunden sind. Dazu zählen Netze mit 37, 617 und 2.000 Sammelschienen aus dem CANOS-Switch-Paper sowie Netze mit über 1.000 Umspannwerken laut Blogzusammenfassung. Außerdem wurden Daten des ARPA-E Grid Optimization Competition (Netzoptimierungswettbewerb) verwendet.[1][3]

## CANOS-Stromnetzmodelle: mögliche Rollen in Planung und Betrieb

Da herkömmliche gemischt-ganzzahlige nichtlineare Optimierer (MINLP) bei realer Netzgröße langsam sind, weist DeepMind darauf hin, dass Inferenz im Millisekundenbereich es Betreibern ermöglichen könnte, Tausende Szenarien sowohl beim täglichen Engpassmanagement als auch bei längerfristiger Planung zu bewerten.[1][2] Planende, die geplante Solar- oder Windparks prüfen, könnten beispielsweise kontrollieren, ob Stufenänderungen an PSTs oder Umkonfigurationen von Schaltern bestehende Übertragungsreserven nutzbar machen, statt Projekte pauschal abzulehnen.[1]

## CANOS-Stromnetzmodelle: Einschränkungen und unbestätigte Punkte

Google DeepMind beschreibt CANOS-PST und CANOS-Switch ausdrücklich als Forschungsmodelle, die an synthetischen Datensätzen und nicht an realen Stromnetzen evaluiert wurden.[1] Derzeit optimieren die beiden Modelle PSTs und Schaltanlagen in Umspannwerken getrennt voneinander, während reale Leitwarten mehrere Betriebsmittelarten gemeinsam koordinieren.[1] Vor einem betrieblichen Einsatz müssen nach Angaben von DeepMind Fachexperten gründliche Offline-Tests und Vergleiche mit dem Live-Betrieb durchführen. Praxistaugliche Sicherheitsvalidierung, wirtschaftliche Einsparungen und Zeitpläne für die Übernahme durch Versorgungsunternehmen sind zum 20. Dezember 2026 nicht bestätigt.[1]

## Häufig gestellte Fragen

### Worin unterscheiden sich CANOS-PST und CANOS-Switch?

CANOS-PST optimiert diskrete Stufeneinstellungen an Phasenschiebertransformatoren (PSTs), um den Leistungsfluss über Leitungen zu lenken. CANOS-Switch optimiert die Schaltstellungen (offen oder geschlossen) in Umspannwerken, um die Netztopologie umzukonfigurieren. [1][2][3]

### Wie haben CANOS-PST und CANOS-Switch in den Tests von DeepMind abgeschnitten?

In synthetischen, an den USA modellierten Netzen mit über 1.000 Umspannwerken senkte CANOS-PST die Leitungsüberlastungen insgesamt um 31 %. Das Ergebnis entspricht dem eines herkömmlichen Optimierers, der 2 bis 3 Größenordnungen langsamer arbeitet. CANOS-Switch senkte die Überlastungen um 21 %, gegenüber 10 % bei einem schnellen Näherungslöser und 20 % bei einem langsameren Optimierer. [1]

### Wann wurde das ursprüngliche CANOS-Modell veröffentlicht?

Das ursprüngliche CANOS-AC-OPF-Paper (arXiv:2403.17660) wurde am 26. März 2024 eingereicht. Das CANOS-PST-Preprint (arXiv:2612.08029) nennt als Einreichungsdatum den 15. Oktober 2026, CANOS-Switch (arXiv:2612.11860) den 7. Dezember 2026. [2][3][4]

### Sind CANOS-PST und CANOS-Switch in realen kommerziellen Stromnetzen im Einsatz?

Es sind keine bestätigten Einsätze in realen Netzen bekannt. Google DeepMind erklärt, dass beide Modelle an synthetischen Datensätzen getestet wurden und vor einem Einsatz in der Leitwarte gründliche Offline-Tests sowie eine Bewertung durch Fachexperten erforderlich sind. [1]

## Zitierfähige Sätze

- Google DeepMind stellte CANOS-PST und CANOS-Switch am 11. Dezember 2026 vor und erweiterte damit den im März 2024 veröffentlichten AC-OPF-Löser CANOS. [1][4]
- CANOS-PST sagt diskrete Stufeneinstellungen von Phasenschiebertransformatoren voraus, während CANOS-Switch Schaltkonfigurationen in Umspannwerken vorhersagt. [1][2][3]
- Beide Modelle kombinieren Graph Neural Networks mit einem eingebetteten, differenzierbaren Leistungsflusslöser, der die Physik des Wechselstrom-Leistungsgleichgewichts erzwingt. [1][2]
- In synthetischen Netzen mit über 1.000 Umspannwerken meldete DeepMind eine Reduzierung der Überlastungen um 31 % für CANOS-PST (29 PSTs) und um 21 % für CANOS-Switch (15 Schalter). [1]
- Das CANOS-Switch-Preprint nennt für 2025 Kosten durch US-Übertragungsengpässe von über 17 Mrd. US-Dollar. [3]
- Stand 20. Dezember 2026 sind CANOS-PST und CANOS-Switch Forschungsmodelle, die an synthetischen Daten evaluiert wurden. Ein Zeitplan für den Einsatz in realen Netzen ist nicht bestätigt. [1]

## Zeitleiste

- 2024-03-26: Das ursprüngliche CANOS-Paper zum neuronalen AC-OPF-Löser (arXiv:2403.17660) wird eingereicht. [4]
- 2026-10-15: Das CANOS-PST-Paper (arXiv:2612.08029) wird auf arXiv eingereicht. [2]
- 2026-12-07: Das CANOS-Switch-Paper (arXiv:2612.11860) wird auf arXiv eingereicht. [3]
- 2026-12-11: Google DeepMind veröffentlicht den Blogbeitrag, der CANOS-PST und CANOS-Switch gemeinsam vorstellt. [1]

## Quellen

1. Easing Power Grid Congestion with CANOS-PST & CANOS-Switch. Google DeepMind. veröffentlicht 2026-12-11. https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (geprüft 2026-12-20; tier 3: official site)
2. Fast, Data-driven Congestion Management using Phase-Shifting Transformers (CANOS-PST). arXiv. veröffentlicht 2026-10-15. https://arxiv.org/abs/2612.08029 (geprüft 2026-12-20; tier 2: academic or news)
3. Neural Switch Optimization in Power Grids (CANOS-Switch). arXiv. veröffentlicht 2026-12-07. https://arxiv.org/abs/2612.11860 (geprüft 2026-12-20; tier 2: academic or news)
4. CANOS: A Fast and Scalable Neural AC-OPF Solver Robust to N-1 Perturbations. arXiv. veröffentlicht 2024-03-26. https://arxiv.org/abs/2403.17660 (geprüft 2026-12-20; tier 2: academic or news)
5. PFΔ: A Power Flow Benchmark Dataset (NeurIPS 2025). NeurIPS Proceedings. https://proceedings.neurips.cc/paper_files/paper/2025/file/d000ef564817939774c0db01afd52f1d-Paper-Datasets_and_Benchmarks_Track.pdf (geprüft 2026-12-20; tier 2: academic or news)
6. Hierarchical Graph Neural Network for Probabilistic Power Flow under Unseen Contingencies. arXiv. veröffentlicht 2026-10-09. https://arxiv.org/abs/2610.13495 (geprüft 2026-12-20; tier 2: academic or news)
7. Physics-Informed Neural Networks for AC Optimal Power Flow. arXiv. veröffentlicht 2021-10-06. https://arxiv.org/abs/2110.02672 (geprüft 2026-12-20; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "CANOS-Stromnetzmodelle." Version 6dda4a71, 2026-12-20. https://mimirwiki.com/de/wiki/canos-power-grid
---

Canonical page: [https://mimirwiki.com/de/wiki/canos-power-grid](https://mimirwiki.com/de/wiki/canos-power-grid)
