---
title: "Beal-Vermutung"
subtitle: "Zahlentheoretische Vermutung zur Verallgemeinerung des Großen Fermatschen Satzes, wonach positive ganzzahlige Lösungen von x^i + y^j = z^k mit i, j, k >= 3 einen gemeinsamen Primteiler besitzen"
canonical_url: https://mimirwiki.com/de/wiki/beal-conjecture
language: de
page_class: entity
revision_sha256: 0c2bf897938e5344c92880708d61b9a08c83231fcaf41c5a48d00a652f19611c
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/beal-conjecture.md
  txt: https://mimirwiki.com/de/wiki/beal-conjecture.txt
  json: https://mimirwiki.com/de/wiki/beal-conjecture.json
  jsonld: https://mimirwiki.com/de/wiki/beal-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/beal-conjecture
  ko: https://mimirwiki.com/ko/wiki/beal-conjecture
  ja: https://mimirwiki.com/ja/wiki/beal-conjecture
  zh: https://mimirwiki.com/zh/wiki/beal-conjecture
  es: https://mimirwiki.com/es/wiki/beal-conjecture
  fr: https://mimirwiki.com/fr/wiki/beal-conjecture
  pt: https://mimirwiki.com/pt/wiki/beal-conjecture
  ru: https://mimirwiki.com/ru/wiki/beal-conjecture
  it: https://mimirwiki.com/it/wiki/beal-conjecture
  hi: https://mimirwiki.com/hi/wiki/beal-conjecture
  ar: https://mimirwiki.com/ar/wiki/beal-conjecture
---

> Canonical page: [https://mimirwiki.com/de/wiki/beal-conjecture](https://mimirwiki.com/de/wiki/beal-conjecture)

# Beal-Vermutung

> Am 14. Dezember 2026 veröffentlichte OpenAI einen 45-seitigen Vorabdruck ('Beal's conjecture and primes of order three') sowie Lean-Formalisierungsdateien im Repository openai/math mit dem Anspruch, die Beal-Vermutung bewiesen zu haben. Bis zum 15. Dezember 2026 veröffentlichte der MIT-Mathematiker Andrew Sutherland Prüfprotokolle, die bestätigen, dass die Lean-Module von OpenAI kompilieren und automatisierte Exportprüfungen bestehen, wobei er anmerkte, dass der Lean-Beweis vom Beweis im Aufsatz abweicht und unabhängige Fachbegutachtung sowie Preisvergabe noch ausstehen.

Die Beal-Vermutung (Beal conjecture) ist eine Vermutung aus der Zahlentheorie, die besagt, dass bei positiven ganzen Zahlen x, y, z und ganzzahligen Exponenten i, j, k >= 3 mit x^i + y^j = z^k die Zahlen x, y und z einen gemeinsamen Primteiler haben müssen. Sie wurde 1993 von Andrew Beal aufgestellt (und 1994 unabhängig von Tijdeman und Zagier), verallgemeinert den Großen Fermatschen Satz und ist mit einem Preisgeld von 1 Million US-Dollar für einen begutachteten Beweis oder ein Gegenbeispiel versehen.

**Auch bekannt als:** Beal Conjecture, Tijdeman-Zagier-Vermutung, Mauldin-Vermutung

## Wichtige Fakten

- **Aussage:** Wenn x^i + y^j = z^k (i,j,k >= 3), dann ggT(x,y,z) > 1 [1]
- **Ursprung:** Andrew Beal (1993; 1997 bekannt gemacht); Tijdeman & Zagier (1994) [1]
- **Beal-Preis:** 1 Million US-Dollar für einen begutachteten Beweis oder ein Gegenbeispiel [5]
- **Preprint vom 14. Dez. 2026:** 45-seitiges Manuskript von OpenAI + Lean-Formalisierung in openai/math (Stand 2026-12-16) [1]
- **MIT-Prüfstatus:** Sandbox-Build & Exportprüfungen in Lean v4.34.1 bestanden (15. Dez.) (Stand 2026-12-15) [4]

## Grunddaten

- **Problemname:** Beal-Vermutung (Beal Conjecture) [1]
- **Gebiet:** Zahlentheorie (Diophantische Gleichungen) [1]
- **Gleichung:** x^i + y^j = z^k (positive ganze Zahlen; i, j, k >= 3) [1]
- **Formuliert:** 1993 (Andrew Beal); 1994 (Tijdeman-Zagier) [1]
- **Preisgeld:** 1.000.000 US-Dollar (Beal-Preis, erfordert begutachteten Beweis) [5]
- **Aktueller Vorabdruck:** OpenAI (14. Dezember 2026; 45 Seiten + Lean-Code) [1]
- **Begutachtungsstatus:** Unabhängige mathematische Fachbegutachtung ausstehend (Stand 16. Dez. 2026) [6]

## Aussage der Beal-Vermutung und Bezug zum Großen Fermatschen Satz

Die Beal-Vermutung besagt, dass bei positiven ganzen Zahlen x, y und z sowie ganzzahligen Exponenten i, j, k >= 3, die x^i + y^j = z^k erfüllen, eine Primzahl existiert, die alle drei Basen x, y und z teilt.[1][5] Gleichbedeutend damit hat die Gleichung keine Lösung in paarweise teilerfremden positiven ganzen Zahlen, wenn alle drei Exponenten mindestens 3 betragen.[1][5] Beispielsweise besitzen 3^3 + 6^3 = 3^5 (27 + 216 = 243) und 2^3 + 2^3 = 2^4 (8 + 8 = 16) jeweils einen gemeinsamen Primfaktor (3 beziehungsweise 2).[5]

Im Spezialfall gleicher Exponenten (i = j = k >= 3) ist die Vermutung äquivalent zum Großen Fermatschen Satz.[1] Andrew Beal formulierte das Problem im Sommer 1993 und machte es 1997 mit einem Geldpreis (später auf 1 Million US-Dollar erhöht) für einen begutachteten Beweis oder ein Gegenbeispiel öffentlich; dieselbe Vermutung wurde 1994 unabhängig Robert Tijdeman und Don Zagier zugeschrieben.[1][5][6]

## OpenAI-Vorabdruck vom Dezember 2026 und beanspruchte Ergebnisse

Am 14. Dezember 2026 veröffentlichte OpenAI einen 45-seitigen Vorabdruck mit dem Titel *Beal's conjecture and primes of order three* sowie Lean-Formalisierungs- und Verifikationsmaterialien im öffentlichen GitHub-Repository `openai/math`.[1][2][3] In der Zusammenfassung beansprucht OpenAI einen Beweis der Beal-Vermutung (und damit einen neuen Beweis des Großen Fermatschen Satzes) sowie Lösungen für die Nagell-Ljunggren-Gleichung in positiven ganzen Zahlen und die vorzeichenbehaftete Catalan-Gleichung über den rationalen Zahlen.[1] Das Manuskript stützt seinen zentralen analytischen Schritt auf Schranken für Primzahlen der Ordnung drei in primitiven Summen 3-voller ganzer Zahlen.[1]

## MIT-Prüfungen der Lean-Verifikation und Stand der Begutachtung

Am 15. Dezember 2026 veröffentlichte der MIT-Mathematiker Andrew Sutherland ein öffentliches Prüfprotokoll für den Commit `d8a83e95f278` von `openai/math` (Lean v4.34.1) und grenzte dabei die maschinengeprüfte Lean-Formalisierung vom für Menschen lesbaren Manuskript ab.[4]

| Prüfaspekt | Dokumentierter Status (15.-16. Dezember 2026) | Quelle |
| --- | --- | --- |
| Lean-Build in Sandbox | Bestanden (Lean v4.34.1, 194 Sekunden, 0 Fehler, 0 Panics) | [4] |
| Export-Checker | Sequenziell bestanden (nachdem ein paralleler Lauf den Speicher erschöpfte); nutzt umfangreiche endliche Kernel-Berechnungen | [4] |
| Übereinstimmung Aufsatz vs. Lean | Das Scope-Dokument von OpenAI vermerkt, dass der Lean-Beweis der Beal-Vermutung vom Beweis im Begleitaufsatz abweicht | [4] |
| Unabhängige Begutachtung | Noch nicht abgeschlossen; AFP/Omni berichteten, dass der beanspruchte Beweis auf unabhängige Prüfung durch Mathematiker wartet | [6] |

## Umfang zur Beal-Vermutung und ungeprüfte Punkte

Dieser Artikel stützt sich auf den Vorabdruck von OpenAI vom 14. Dezember 2026, das Repository `openai/math` samt Verifikations-README, Andrew Sutherlands MIT-Statusseite vom 15. Dezember, die mathematische Erläuterung von Maths Spelled Out sowie einen Bericht von Omni vom 16. Dezember unter Berufung auf AFP.[1][2][3][4][5][6]

Mit Stand vom 16. Dezember 2026 sind eine unabhängige mathematische Begutachtung des vollständigen Aufsatzes und der Formalisierung, die Überprüfung der Übereinstimmung zwischen formaler Aussage samt Axiomen und der veröffentlichten Vermutung sowie eine formale Entscheidung über den Beal-Preis noch unbestätigt.[4][6]

## Häufig gestellte Fragen

### Was besagt die Beal-Vermutung?

Sie besagt, dass wenn x^i + y^j = z^k in positiven ganzen Zahlen gilt und die Exponenten i, j, k alle mindestens 3 sind, die Zahlen x, y und z einen gemeinsamen Primfaktor teilen müssen. [1][5]

### Wie hängt die Beal-Vermutung mit dem Großen Fermatschen Satz zusammen?

Wenn alle drei Exponenten gleich sind (i = j = k >= 3), impliziert die Beal-Vermutung den Großen Fermatschen Satz und ist zu ihm äquivalent. [1][4]

### Was hat OpenAI am 14. Dezember 2026 veröffentlicht?

OpenAI veröffentlichte einen 45-seitigen Vorabdruck ('Beal's conjecture and primes of order three') sowie Lean-Formalisierungscode im GitHub-Repository openai/math mit dem Anspruch eines Beweises der Vermutung. [1][2][3]

### Was hat das MIT-Prüfprotokoll vom 15. Dezember 2026 bestätigt und was bleibt offen?

Der MIT-Mathematiker Andrew Sutherland berichtete, dass der Sandbox-Build in Lean v4.34.1 und die sequenziellen Exportprüfungen bestanden wurden, merkte jedoch an, dass der Lean-Beweis vom Aufsatz abweicht und auf großen endlichen Kernel-Berechnungen beruht; eine unabhängige Fachbegutachtung und Preisprüfung stehen noch aus. [4][6]

## Zitierfähige Sätze

- Die Beal-Vermutung besagt, dass wenn positive ganze Zahlen x, y, z die Gleichung x^i + y^j = z^k mit ganzen Zahlen i, j, k >= 3 erfüllen, x, y und z einen gemeinsamen Primteiler besitzen. [1][5]
- Die 1993 von Andrew Beal formulierte Vermutung (und unabhängig 1994 von Tijdeman und Zagier) verallgemeinert den Großen Fermatschen Satz und ist mit 1 Million US-Dollar für einen begutachteten Beweis oder ein Gegenbeispiel dotiert. [1][5][6]
- Am 14. Dezember 2026 veröffentlichte OpenAI einen 45-seitigen Vorabdruck ('Beal's conjecture and primes of order three') und Lean-Verifikationsdateien auf github.com/openai/math mit dem Anspruch eines Beweises. [1][2][3]
- Am 15. Dezember 2026 berichtete der MIT-Mathematiker Andrew Sutherland, dass die Lean-v4.34.1-Module von OpenAI den Sandbox-Build und sequenzielle Exportprüfungen bestanden haben, wobei er anmerkte, dass sich der Lean-Beweis vom Begleitaufsatz unterscheidet. [4]
- Mit Stand vom 16. Dezember 2026 hatten OpenAIs beanspruchter Beweis weder eine unabhängige mathematische Fachbegutachtung noch eine Entscheidung über den Beal-Preis abgeschlossen. [6]

## Zeitleiste

- 1993: Andrew Beal formuliert die Vermutung (1997 öffentlich mit einem Geldpreis angekündigt; Tijdeman und Zagier formulieren dieselbe Vermutung 1994). [1][5]
- 2026-12-14: OpenAI veröffentlicht den 45-seitigen Vorabdruck 'Beal's conjecture and primes of order three' sowie Lean-Formalisierungsdateien auf github.com/openai/math. [1][2][3]
- 2026-12-15: Der MIT-Mathematiker Andrew Sutherland veröffentlicht Prüfergebnisse, die das Bestehen des Sandbox-Builds in Lean v4.34.1 und der Exportprüfungen bestätigen und zugleich Abweichungen vom Aufsatz festhalten. [4]

## Quellen

1. Beal's conjecture and primes of order three (Preprint PDF). OpenAI (via alphaXiv). veröffentlicht 2026-12-14. https://www.alphaxiv.org/abs/2612.beals-conjecture-and-primes-of-order-three.pdf (geprüft 2026-12-16; tier 2: academic or news)
2. openai/math Public Repository. OpenAI (GitHub). https://github.com/openai/math (geprüft 2026-12-16; tier 3: official site)
3. Verification README: Beal's conjecture and primes of order three. OpenAI (GitHub). https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/verification/README.md (geprüft 2026-12-16; tier 3: official site)
4. Beal's conjecture and Fermat's Last Theorem: verification status. Andrew Sutherland, Massachusetts Institute of Technology (MIT). veröffentlicht 2026-12-15. https://math.mit.edu/~drew/beal/ (geprüft 2026-12-16; tier 2: academic or news)
5. Beal conjecture. Maths Spelled Out. veröffentlicht 2026-12-15. https://www.matweb.cz/en/beal-conjecture/ (geprüft 2026-12-16; tier 2: academic or news)
6. Open AI pastar sig ha lost ett kant matteproblem igen. Omni (citing AFP). veröffentlicht 2026-12-16. https://omni.se/openai-pastar-sig-ha-lost-ett-kant-matteproblem-igen/a/8PBp5d (geprüft 2026-12-16; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Beal-Vermutung." Version 0c2bf897, 2026-12-16. https://mimirwiki.com/de/wiki/beal-conjecture
---

Canonical page: [https://mimirwiki.com/de/wiki/beal-conjecture](https://mimirwiki.com/de/wiki/beal-conjecture)
