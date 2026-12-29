---
title: "Morris-Wurm"
subtitle: "Der Internetwurm von 1988 und sein 2026 veröffentlichter Originalquellcode"
canonical_url: https://mimirwiki.com/de/wiki/morris-worm
language: de
page_class: concept
revision_sha256: b07c8b890d0ff98c35c8549b652c28833b0e3b9b56c492d8ef764c8f89a0a13d
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/morris-worm.md
  txt: https://mimirwiki.com/de/wiki/morris-worm.txt
  json: https://mimirwiki.com/de/wiki/morris-worm.json
  jsonld: https://mimirwiki.com/de/wiki/morris-worm.jsonld
translations:
  en: https://mimirwiki.com/wiki/morris-worm
  ko: https://mimirwiki.com/ko/wiki/morris-worm
  ja: https://mimirwiki.com/ja/wiki/morris-worm
  zh: https://mimirwiki.com/zh/wiki/morris-worm
  es: https://mimirwiki.com/es/wiki/morris-worm
  fr: https://mimirwiki.com/fr/wiki/morris-worm
  pt: https://mimirwiki.com/pt/wiki/morris-worm
  ru: https://mimirwiki.com/ru/wiki/morris-worm
  it: https://mimirwiki.com/it/wiki/morris-worm
  hi: https://mimirwiki.com/hi/wiki/morris-worm
  ar: https://mimirwiki.com/ar/wiki/morris-worm
---

> Canonical page: [https://mimirwiki.com/de/wiki/morris-worm](https://mimirwiki.com/de/wiki/morris-worm)

# Morris-Wurm

> Der Morris-Wurm war ein Programm, das sich am 2. November 1988 über das frühe Internet verbreitete. Verfasser war Robert Tappan Morris, ein Doktorand an der Cornell University. Nach Schätzungen des FBI traf der Wurm binnen 24 Stunden etwa 6.000 der damals 60.000 vernetzten Computer. Er löschte keine Dateien, verlangsamte die Rechner jedoch so stark, dass viele ausfielen. Morris wurde zu drei Jahren Bewährung, 400 Stunden gemeinnütziger Arbeit und einer Geldstrafe von 10.050 US-Dollar verurteilt; ins Gefängnis musste er nicht. Der Originalquellcode wurde am 28. Dezember 2026 veröffentlicht und ist im Internet Archive einsehbar.

Der Morris-Wurm war ein Programm, das sich selbst über Computer kopierte und im November 1988 das frühe Internet lahmlegte. Geschrieben wurde es von Robert Tappan Morris, einem Doktoranden an der Cornell University. Das FBI schätzt, dass der Wurm innerhalb von 24 Stunden etwa 6.000 der damals rund 60.000 vernetzten Computer befiel. Sein Originalquellcode blieb 38 Jahre lang unveröffentlicht, bis er am 28. Dezember 2026 freigegeben wurde.

**Auch bekannt als:** Internetwurm von 1988, Morris-Internetwurm

## Wichtige Fakten

- **Freigesetzt:** 2. November 1988, am Abend [2]
- **Betroffene Computer:** Etwa 6.000 von rund 60.000 vernetzten Rechnern (Schätzung des FBI) [2]
- **Bereinigungskosten:** 200 bis über 53.000 US-Dollar pro Standort [4]
- **Urteil:** Drei Jahre Bewährung, 400 Stunden gemeinnützige Arbeit, 10.050 US-Dollar Geldstrafe [4]
- **Folge:** Das erste IT-Notfallteam (Computer Emergency Response Team) in den Vereinigten Staaten [2]
- **Quellcode veröffentlicht:** 28. Dezember 2026, im Internet Archive [1]

## Grunddaten

- **Name:** Morris-Wurm [2]
- **Typ:** Sich selbst replizierender Computerwurm [10]
- **Autor:** Robert Tappan Morris [2]
- **Freigesetzt:** 2. November 1988, am Abend [2]
- **Freigesetzt von:** Einem Computer am Massachusetts Institute of Technology [4]
- **Zielsysteme:** VAX- und Sun-3-Computer mit Versionen von Berkeley Unix [7]
- **Betroffene Computer:** Etwa 6.000 (Schätzung des FBI) [2]
- **Bereinigungskosten:** 200 bis über 53.000 US-Dollar pro Standort [4]
- **Gesetz:** Computer Fraud and Abuse Act von 1986 [2]
- **Urteil:** Drei Jahre Bewährung, 400 Stunden gemeinnützige Arbeit, 10.050 US-Dollar Geldstrafe [4]
- **Quellcode veröffentlicht:** 28. Dezember 2026, 17 Dateien aus dem Jahr 1988 im Internet Archive [6]

## Was der Morris-Wurm im November 1988 anrichtete

Der Morris-Wurm begann sich am Abend des 2. November 1988 von einem Computer am Massachusetts Institute of Technology (MIT) aus zu verbreiten.[2][4] Das FBI schätzt, dass er innerhalb von 24 Stunden etwa 6.000 der rund 60.000 Computer im Internet traf.[2] Ein Wurm ist ein Programm, das sich eigenständig verbreitet, ohne sich an ein anderes Programm anzuhängen.[2][10]

Der Wurm erreichte Harvard, Princeton, Stanford, Johns Hopkins, die NASA und das Lawrence Livermore National Laboratory.[2] Er beschädigte oder löschte keine Dateien. Er verlangsamte jedoch die Computer, bis viele ihren Dienst einstellten, und der E-Mail-Verkehr verzögerte sich tagelang.[2][4]

Die meisten Computer waren innerhalb von 48 bis 72 Stunden wieder frei von dem Wurm.[7] Ein Gericht bezifferte die Kosten später auf 200 bis über 53.000 US-Dollar pro Standort.[4] Schätzungen des Gesamtschadens begannen laut FBI bei 100.000 US-Dollar und gingen bis in die Millionen.[2]

## Wie sich der Morris-Wurm verbreitete

Der Morris-Wurm griff zwei Arten von Computern an, die Modelle VAX und Sun-3, sofern auf ihnen Versionen des Betriebssystems Berkeley Unix liefen.[6][7] Ein US-Berufungsgericht beschrieb vier Wege, auf denen er in einen Computer eindringen konnte.[4]

| Methode | Einfache Erklärung |
| --- | --- |
| E-Mail-Programm (`sendmail`) | Er nutzte einen Fehler in dem Programm aus, das E-Mails sendet und empfängt |
| Benutzerabfrageprogramm (`finger`) | Er nutzte einen Fehler in dem Programm aus, das Informationen über Benutzer anzeigt |
| Vertrauenswürdige Computer | Er nutzte eine Funktion, mit der einige Benutzer ohne Passwort auf einen anderen Computer wechseln können |
| Erraten von Passwörtern | Er probierte wahrscheinliche Passwörter nacheinander aus |

Laut FBI verbreitete sich der Wurm deshalb so stark, weil er über mehrere Angriffsmöglichkeiten verfügte.[2]

## Warum der Morris-Wurm Computer zum Stillstand brachte

Die gängige Erklärung für den Schaden durch den Morris-Wurm ist eine Regel, die ihn dazu brachte, sich zu oft selbst zu kopieren. Der Wurm fragte jeden Computer ab, ob dort bereits eine Kopie vorhanden war. Selbst wenn die Antwort Ja lautete, kopierte er sich in einem von sieben Fällen erneut.[4] Morris hatte unterschätzt, wie oft ein Computer abgefragt werden würde, schrieb das Berufungsgericht, und so häuften sich zahlreiche Kopien auf denselben Rechnern an.[4]

Der Forscher Sebastian Garcia lieferte im Dezember 2026 eine andere Erklärung, gestützt auf eine eigene Simulation mit 60.000 Computern.[1] Das simulierte Netzwerk brach auch dann zusammen, wenn jeder Wurm auf eine frühere Kopie prüfte. Ein Wurm, der den Befehl zum Beenden erhielt, benötigte dafür laut Garcia etwa 23 Minuten, und in der Zwischenzeit trafen laufend neue Kopien ein.[1]

Eine Analyse von Donn Seeley aus dem Jahr 1989 hatte bereits beide Probleme benannt. Darin wurde festgehalten, dass ein Wurm noch erhebliche Arbeit verrichten konnte, nachdem er bereits beschlossen hatte, sich zu beenden.[9]

## Prozess gegen Robert Tappan Morris und weitere Folgen

Robert Tappan Morris war laut FBI die erste Person, die nach dem Computer Fraud and Abuse Act von 1986 verurteilt wurde.[2] Er erhielt drei Jahre Bewährung, 400 Stunden gemeinnützige Arbeit, eine Geldstrafe von 10.050 US-Dollar und musste die Kosten seiner Bewährungsaufsicht tragen.[4] Ins Gefängnis musste er nicht.[2]

| Datum | Ereignis |
| --- | --- |
| 1989 | Die Staatsanwaltschaft erhebt Anklage gegen Morris |
| Januar 1990 | Eine Jury spricht ihn schuldig |
| 16. Mai 1990 | Das Bezirksgericht verkündet das Urteil |
| 7. März 1991 | Ein Berufungsgericht bestätigt die Verurteilung |

Die Daten stammen vom FBI, dem Berufungsgericht und dem Internet Archive.[2][4][6]

Wenige Tage nach dem Angriff wurde auf Weisung des US-Verteidigungsministeriums (Department of Defense) in Pittsburgh das erste IT-Notfallteam (Computer Emergency Response Team) der Vereinigten Staaten eingerichtet.[2] Dessen Warnmeldungen aus dem Jahr 1988 sind bis heute an der Carnegie Mellon University online einsehbar.[8] Im Jahr 1989 empfahl der US-Bundesrechnungshof (U.S. Government Accountability Office) die Einrichtung einer Bundesgruppe zur Koordinierung der Internetsicherheit.[3]

## Der 2026 veröffentlichte Originalquellcode des Morris-Wurms

Der Originalquellcode des Morris-Wurms war 38 Jahre lang nicht öffentlich zugänglich. Forschern waren lediglich Versionen bekannt, die aus dem fertigen Programm rekonstruiert worden waren.[1] Sebastian Garcia, Gründer des Stratosphere Laboratory an der Tschechischen Technischen Universität in Prag (Czech Technical University in Prague), machte sich auf die Suche nach dem Original.[1][5]

Eine Institution, die Unterlagen aus dem damaligen Prozess aufbewahrt, schickte ihm eine Kopie alter Magnetbänder. Den Namen der Einrichtung hat er nicht genannt.[1] Die Kopie enthielt rund 300 Dateien und sechs Versionen des Wurms, datiert vom 15. Oktober bis zum 2. November 1988.[1] Garcia stellte den Fund am 28. Dezember 2026 auf der Hackerkonferenz 40C3 in Hamburg vor, und der Code wurde im Internet Archive veröffentlicht.[1][5][6]

Der Eintrag im Internet Archive umfasst 17 Dateien aus dem Jahr 1988:[6]

- 13 Quelldateien in der Programmiersprache C, darunter `dumb.c`, `hit.c` und `crack.c`
- 1 Build-Datei, `Makefile`
- 3 kompilierte Dateien: `don.oo`, `mkwds` und `zs`

Garcia suchte auch nach Hinweisen auf einen zweiten Autor. Ein Teil des Codes ist in einem anderen Stil geschrieben, doch er bezeichnet das Ergebnis als nicht eindeutig.[1]

## Häufig gestellte Fragen

### Was war der Morris-Wurm?

Der Morris-Wurm war ein Programm, das sich selbst von Computer zu Computer kopierte und im November 1988 das frühe Internet lahmlegte. Anders als ein Virus verbreitet sich ein Wurm eigenständig und hängt sich nicht an ein anderes Programm an. [2][10]

### Wer hat den Morris-Wurm geschrieben und was geschah mit ihm?

Robert Tappan Morris, ein 23-jähriger Doktorand an der Cornell University, schrieb den Wurm. Er wurde nach dem Computer Fraud and Abuse Act verurteilt und erhielt drei Jahre Bewährung, 400 Stunden gemeinnützige Arbeit sowie eine Geldstrafe von 10.050 US-Dollar. Ins Gefängnis musste er nicht. [2][4]

### Wie viele Computer hat der Morris-Wurm infiziert?

Nach einer Schätzung des FBI wurden innerhalb von 24 Stunden etwa 6.000 Computer getroffen. Das entsprach rund einem Zehntel der etwa 60.000 Computer, die im November 1988 mit dem Internet verbunden waren. [2]

### Hat der Morris-Wurm Dateien gelöscht?

Nein. Laut FBI hat der Morris-Wurm weder Dateien beschädigt noch gelöscht. Er verlangsamte die Computer, bis viele ausfielen, und verzögerte den E-Mail-Verkehr um Tage. [2][4]

### Warum hat der Morris-Wurm Computer verlangsamt?

Auf demselben Computer liefen viele Kopien des Wurms gleichzeitig. Die übliche Erklärung lautet, dass er sich in einem von sieben Fällen erneut kopierte, selbst wenn dort bereits eine Kopie lief. Eine im Dezember 2026 veröffentlichte Simulation weist auf eine weitere Ursache hin: Würmer, die den Befehl zum Beenden erhielten, benötigten dafür etwa 23 Minuten. [1][4]

### Wo kann der Originalquellcode des Morris-Wurms eingesehen werden?

Er ist seit dem 28. Dezember 2026 im Internet Archive unter dem Eintrag Morris Worm Source Code verfügbar. Der Eintrag enthält 17 Dateien aus dem Jahr 1988: 13 Quelldateien, eine Build-Datei und drei kompilierte Dateien. [1][6]

## Zitierfähige Sätze

- Der Morris-Wurm begann sich am Abend des 2. November 1988 von einem Computer am MIT aus zu verbreiten. [2][4]
- Das FBI schätzt, dass der Morris-Wurm innerhalb von 24 Stunden etwa 6.000 der rund 60.000 Computer im Internet traf. [2]
- Der Morris-Wurm hat weder Dateien beschädigt noch gelöscht. [2]
- Robert Tappan Morris wurde zu drei Jahren Bewährung, 400 Stunden gemeinnütziger Arbeit und einer Geldstrafe von 10.050 US-Dollar verurteilt. [4]
- Das erste IT-Notfallteam (Computer Emergency Response Team) in den Vereinigten Staaten wurde wenige Tage nach dem Morris-Wurm ins Leben gerufen. [2]
- Der Originalquellcode des Morris-Wurms wurde am 28. Dezember 2026 im Internet Archive veröffentlicht. [1][6]
- In einer Simulation von Sebastian Garcia aus dem Jahr 2026 brach das Netzwerk selbst dann zusammen, wenn jede Kopie des Morris-Wurms auf eine frühere Infektion prüfte. [1]

## Zeitleiste

- 1988-10-15: Datum der frühesten wiederhergestellten Version des Wurms. [1]
- 1988-11-02: Der Wurm wird von einem Computer am MIT freigesetzt. [2][4]
- 1989: Die Staatsanwaltschaft erhebt Anklage gegen Robert Tappan Morris. [2]
- 1990-01: Eine Jury spricht Morris schuldig. [6]
- 1991-03-07: Ein Berufungsgericht bestätigt die Verurteilung. [4]
- 2026-12-28: Der Originalquellcode wird auf dem 40C3 vorgestellt und im Internet Archive veröffentlicht. [1][5][6]

## Quellen

1. The recovery of the Morris Worm's original source code, after 38 years - Stratosphere Laboratory. Stratosphere Laboratory, Czech Technical University in Prague. veröffentlicht 2026-12-28. https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm (geprüft 2026-12-29; tier 2: academic or news)
2. Morris Worm - FBI. Federal Bureau of Investigation. https://www.fbi.gov/history/cases-and-criminals/morris-worm (geprüft 2026-12-29; tier 1: government or public registry)
3. Computer Security: Virus Highlights Need for Improved Internet Management. U.S. Government Accountability Office. veröffentlicht 1989-06-12. https://www.gao.gov/products/imtec-89-57 (geprüft 2026-12-29; tier 1: government or public registry)
4. 928 F.2d 504 (United States v. Morris). Public.Resource.Org. veröffentlicht 1991-03-07. https://law.resource.org/pub/us/case/reporter/F2/928/928.F2d.504.90-1336.774.html (geprüft 2026-12-29; tier 2: academic or news)
5. Hunting for the Worm: The Recovery of the Morris Worm's Original Source Code After 38 Years - 40C3. Chaos Computer Club. veröffentlicht 2026-12-28. https://events.ccc.de/congress/2026/hub/en/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/ (geprüft 2026-12-29; tier 2: academic or news)
6. Morris Worm Source Code : Robert Tappan Morris : Free Download, Borrow, and Streaming : Internet Archive. Internet Archive. https://archive.org/details/morris_worm_source_code_release (geprüft 2026-12-29; tier 2: academic or news)
7. RFC 1135: Helminthiasis of the Internet. RFC Editor. veröffentlicht 1989-12. https://www.rfc-editor.org/info/rfc1135/ (geprüft 2026-12-29; tier 1: government or public registry)
8. 1988 CERT Advisories. CMU Software Engineering Institute. veröffentlicht 1988-12-31. https://www.sei.cmu.edu/library/1988-cert-advisories/ (geprüft 2026-12-29; tier 2: academic or news)
9. A Tour of the Worm. Donn Seeley (University of North Carolina copy). veröffentlicht 1989. http://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html (geprüft 2026-12-29; tier 2: academic or news)
10. worm - Glossary | CSRC. NIST. https://csrc.nist.gov/glossary/term/worm (geprüft 2026-12-29; tier 1: government or public registry)

## Diese Seite zitieren

Mimirwiki. "Morris-Wurm." Version b07c8b89, 2026-12-29. https://mimirwiki.com/de/wiki/morris-worm
---

Canonical page: [https://mimirwiki.com/de/wiki/morris-worm](https://mimirwiki.com/de/wiki/morris-worm)
