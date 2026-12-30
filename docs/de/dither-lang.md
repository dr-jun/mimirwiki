---
title: "Dither (Programmiersprache)"
subtitle: "Sprache für Grafik und Klang auf CPU und GPU"
canonical_url: https://mimirwiki.com/de/wiki/dither-lang
language: de
page_class: entity
revision_sha256: 17447de71113455bd987ed3a7cb5084ba72e058ab71d7ed0bd0e76b85e66eded
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/dither-lang.md
  txt: https://mimirwiki.com/de/wiki/dither-lang.txt
  json: https://mimirwiki.com/de/wiki/dither-lang.json
  jsonld: https://mimirwiki.com/de/wiki/dither-lang.jsonld
translations:
  en: https://mimirwiki.com/wiki/dither-lang
  ko: https://mimirwiki.com/ko/wiki/dither-lang
  ja: https://mimirwiki.com/ja/wiki/dither-lang
  zh: https://mimirwiki.com/zh/wiki/dither-lang
  es: https://mimirwiki.com/es/wiki/dither-lang
  fr: https://mimirwiki.com/fr/wiki/dither-lang
  pt: https://mimirwiki.com/pt/wiki/dither-lang
  ru: https://mimirwiki.com/ru/wiki/dither-lang
  it: https://mimirwiki.com/it/wiki/dither-lang
  hi: https://mimirwiki.com/hi/wiki/dither-lang
  ar: https://mimirwiki.com/ar/wiki/dither-lang
---

> Canonical page: [https://mimirwiki.com/de/wiki/dither-lang](https://mimirwiki.com/de/wiki/dither-lang)

# Dither (Programmiersprache)

> Dither ist eine von Lingdong Huang am MIT Media Lab entwickelte Programmiersprache für Grafik- und Klangprogramme, die sowohl auf CPUs als auch auf GPUs laufen. Derselbe Code lässt sich direkt im interpretierten Modus ausführen oder nach der Fertigstellung in C oder JavaScript umwandeln. Dither kompiliert Code direkt in Shader (kleine Programme, die auf einer Grafikkarte laufen) und unterstützt Windows, macOS, Linux sowie Webbrowser. Über einen Online-Editor im Browser kann Dither ohne Installation getestet werden; laut dem Entwickler befindet sich die Sprache noch in aktiver Entwicklung und enthält unvollständige Teile.

Dither ist eine Programmiersprache für Creative Coding, also das Schreiben von Programmen, die Bilder zeichnen und Klänge erzeugen. Lingdong Huang aus der Forschungsgruppe Future Sketches am MIT Media Lab entwickelt Dither seit 2025. Programmierende können Dither-Code direkt ohne Kompilierung ausführen oder ihn in C, JavaScript oder Grafikkarten-Shader umwandeln.

**Auch bekannt als:** dither-lang, Dither-Sprache, LingDong Dither

## Wichtige Fakten

- **Entwickler:** Lingdong Huang (MIT Media Lab, Forschungsgruppe Future Sketches) [7]
- **Erste Binärveröffentlichung:** v0.0.1 (11. August 2025) [3]
- **Aktuelle Version:** v0.0.4 (5. Oktober 2026) (Stand 2026-12-30) [3]
- **Unterstützte Plattformen:** Windows, macOS, Linux und Webbrowser [2]
- **Ausführungsziele:** Virtuelle Maschine von Dither, C, JavaScript/HTML und GPU-Shader [2]
- **Entwicklungsstatus:** In aktiver Entwicklung; einige Komponenten noch nicht voll funktionsfähig (Stand 2026-12-30) [2]

## Grunddaten

- **Name:** Dither (dither-lang) [2]
- **Entwickler:** Lingdong Huang [1]
- **Forschungsgruppe:** Forschungsgruppe Future Sketches, MIT Media Lab [7]
- **Zweck:** Creative Coding für visuelle Grafik und Klang [1]
- **Erste Binärveröffentlichung:** v0.0.1 (11. August 2025) [3]
- **Aktuelle Version:** v0.0.4 (5. Oktober 2026) (Stand 2026-12-30) [3]
- **Dateiendung:** .dh [2]
- **Ausführungsmodi:** Interpretiert (Dither-VM) und kompiliert (C, JavaScript) [2]
- **GPU-Unterstützung:** Kompiliert Dither-Code direkt in Shader [2]
- **Plattformen:** Windows, macOS, Linux und Webbrowser [2]
- **Browser-Werkzeuge:** Online-Texteditor und blockbasierter Editor [1]
- **Repository-Lizenz:** Keine Angabe auf GitHub (Stand 2026-12-30) [2]

## Was Dither ist

Dither ist eine Programmiersprache für Creative Coding, also das Erstellen von visueller Kunst, interaktiver Grafik und Klang mit Programmcode.[1][2] Lingdong Huang entwickelt Dither als Masterstudent im ersten Jahr in der Forschungsgruppe Future Sketches am MIT Media Lab.[1][7] Huang erwarb 2019 einen Bachelorabschluss in Informatik und Kunst an der Carnegie Mellon University.[7]

Die Gruppe Future Sketches erforscht Software als Material für Kunst und Design und entwickelt Werkzeuge für Creative Coding.[8] Laut der Dither-Website können Programmierende Dither-Code sofort ohne vorherigen Build-Schritt ausführen oder den fertigen Code in C oder JavaScript umwandeln.[1][2] Außerdem lassen sich Shader, also kleine Programme, die auf einer Grafikkarte (GPU) ausgeführt werden, in derselben Sprache schreiben.[1][2]

Die offizielle Dither-Website gibt an, dass die Syntax Personen vertraut vorkommt, die aus C-ähnlichen Sprachen kommen.[1] Die Website stellt Dither mit dem einzeiligen Ausgabebeispiel `io.println("hello world from dither!")` vor.[1]

## Funktionen von Dither

Die Dokumentation von Dither führt fünf zentrale Entwurfsentscheidungen des Entwicklers auf.[1][2]

- **Wahl zwischen Interpretation und Kompilierung:** Programmierende können Code während der Bearbeitung direkt im interpretierten Modus ausführen und ihn nach der Fertigstellung in C oder JavaScript übersetzen.[2]
- **Typinferenz:** Dither erkennt den Datentyp jeder Variable automatisch, sodass Programmierende nicht bei jeder Variable explizite Typangaben schreiben müssen.[1][2]
- **Integrierte Vektor- und Matrizenrechnung:** Operationen mit Vektoren und Matrizen (Zahlengittern für 2D- und 3D-Positionen) sind direkt in die Syntax eingebaut.[1][2]
- **Pixel- und Klangbibliotheken:** Die Standardbibliotheken konzentrieren sich auf die Darstellung von Pixeln auf dem Bildschirm und die Ausgabe von Audio über Lautsprecher.[1][2]
- **Browser-Editoren:** Die offizielle Website bietet einen Online-Code-Editor sowie einen Editor im Stil von Scratch, in dem Nutzende Blöcke ziehen und miteinander verbinden.[1]

Intern wandelt Dither den Quellcode zunächst in eine niedrigere Zwischenrepräsentation (Intermediate Representation) um.[2] Anschließend übersetzt Dither diesen Zwischencode entweder in C oder JavaScript oder führt ihn direkt in der virtuellen Maschine von Dither aus (einem Programm, das Code Schritt für Schritt abarbeitet).[2]

## Ausführung von Dither

Nutzende können Dither ohne Softwareinstallation ausprobieren, indem sie den Online-Code-Editor oder den Block-Editor auf der offiziellen Dither-Website öffnen.[1][2] Für die lokale Nutzung stellt der Entwickler Kommandozeilenwerkzeuge für macOS, Windows und Linux sowie eine macOS-Desktop-Anwendung namens `DitherIDE` bereit.[3]

Die folgende Tabelle zeigt die vier wichtigsten im Dither-Repository dokumentierten Kommandozeilenoptionen.[2]

| Befehl | Funktion |
| --- | --- |
| `dither -x file.dh` | Führt die Datei direkt im interpretierten Modus auf der virtuellen Maschine von Dither aus |
| `dither -xvt c file.dh` | Übersetzt in C und führt das Programm aus (erfordert einen C-Compiler wie GCC, Clang oder MSVC) |
| `dither -xvt html file.dh` | Übersetzt in JavaScript und startet einen lokalen Server zur Ausführung im Webbrowser |
| `dither -i` | Öffnet eine interaktive Shell zur zeilenweisen Eingabe von Code |

Das Kompilieren von Dither aus dem Quellcode erfordert laut dem Entwicklungsleitfaden des Repositorys einen C/C++-Compiler (GCC, Clang oder MSVC) sowie Node.js in Version 18 oder höher.[4] Für die Ausführung lokaler grafischer Anwendungen aus dem Quellcode muss außerdem ein plattformspezifisches Fenstersystem-Backend kompiliert werden, etwa Cocoa unter macOS oder X11/GLX unter Linux.[4]

## Grafik und Klang in Dither

Dither bildet Hardwarefunktionen wie Grafik und Audio auf die nativen Programmierschnittstellen des jeweiligen Betriebssystems ab und behält dabei eine einheitliche Dither-Schnittstelle bei.[2] Die offizielle Website demonstriert vier zentrale Kreativmodule: 2D-Zeichnen (`std/drw`), direkte Audioausgabe (`std/snd`), GPU-beschleunigtes 3D-Rendering (`std/rdr`) und GPU-Fragment-Shader (`std/frag`).[1] Laut der Website verwendet das 2D-Zeichenmodul Befehle, die denen von Processing ähneln, einem weiteren Werkzeug für visuelles Programmieren.[1]

Das Dither-Repository enthält im Ordner `examples` Beispiel-`.dh`-Dateien zu interaktivem Zeichnen (`mousepaint.dh`), Klang (`piano.dh`), Beleuchtung (`light2d.dh`) und Dithering (`odither.dh`).[5] Der Entwickler Lingdong Huang pflegt zudem ein separates GitHub-Repository namens `dither-sketches` mit in Dither geschriebenen 3D-Szenen, Spielen und generativen Landschaften.[2][6]

## Entwicklungsstatus und Veröffentlichungen von Dither

Lingdong Huang weist zu Beginn der README-Datei von Dither darauf hin, dass sich die Sprache in aktiver Entwicklung befindet und einige Komponenten noch nicht vollständig funktionieren.[2] Die Veröffentlichungsseite auf GitHub verzeichnet vier Binärveröffentlichungen zwischen August 2025 und Oktober 2026.[3]

- **v0.0.1 (11. August 2025):** Erste experimentelle Kommandozeilenveröffentlichung für macOS, Windows und Linux.[3]
- **v0.0.2 (13. November 2025):** Ergänzte die interaktive Shell `-i`, benannte Standardbibliotheken um und erweiterte Makros.[3]
- **v0.0.3 (3. April 2026):** Führte ein experimentelles, 8 MB großes Paket aus macOS-Desktop-IDE und Kommandozeilenwerkzeug ein.[3]
- **v0.0.4 (5. Oktober 2026):** Aktuellste Binärveröffentlichung mit Stand vom 30. Dezember 2026; bietet CLI-Werkzeuge für macOS, Windows und Linux sowie `DitherIDE` für macOS.[3]

Mit Stand vom 30. Dezember 2026 ist im GitHub-Repository von Dither keine Softwarelizenz angegeben.[2]

## Häufig gestellte Fragen

### Was ist Dither?

Dither ist eine für Creative Coding entwickelte Programmiersprache, mit der Nutzende Programme zum Zeichnen von Bildern und zum Erzeugen von Klang schreiben können. Sie unterstützt die direkte Ausführung im interpretierten Modus, die Kompilierung nach C oder JavaScript sowie die Kompilierung von Code in GPU-Shader. [1][2]

### Wer hat Dither entwickelt?

Lingdong Huang entwickelte Dither als Masterstudent im ersten Jahr in der Forschungsgruppe Future Sketches am MIT Media Lab. Huang schloss 2019 ein Studium in Informatik und Kunst an der Carnegie Mellon University ab. [1][7][8]

### Wie kann ich Dither ohne Installation ausprobieren?

Dither lässt sich im Webbrowser über den Online-Editor (Online Editor) oder den an Scratch angelehnten Block-Editor (Blocks Editor) auf der offiziellen Dither-Website ausprobieren. Nutzende können dort Beispielprogramme bearbeiten und direkt auf der Seite ausführen, ohne Dateien herunterzuladen. [1][2]

### Kann Dither auf der GPU ausgeführt werden?

Ja, Dither kompiliert in Dither geschriebenen Code direkt in Shader, also kleine Programme, die auf einer Grafikkarte (GPU) ausgeführt werden. Die offizielle Website demonstriert neben Fragment-Shadern auch GPU-beschleunigtes 3D-Rendering. [1][2]

### Welche Systeme unterstützt Dither?

Dither und seine Standardbibliotheken laufen unter Windows, macOS, Linux und in Webbrowsern. Die Version v0.0.4 vom 5. Oktober 2026 stellt Kommandozeilen-Binärdateien für Windows, macOS und Linux sowie die Desktop-Anwendung DitherIDE für macOS bereit. [2][3]

### Ist Dither fertiggestellt?

Nein, der Entwickler gibt auf der GitHub-Seite von Dither an, dass sich die Sprache in aktiver Entwicklung befindet und weiterhin Komponenten enthält, die noch nicht vollständig funktionieren. Mit Stand vom 30. Dezember 2026 ist die aktuellste Version v0.0.4 vom 5. Oktober 2026. [2][3]

## Zitierfähige Sätze

- Dither ist eine Programmiersprache für Creative Coding, die von Lingdong Huang in der Forschungsgruppe Future Sketches am MIT Media Lab entwickelt wird. [1][7]
- Dither übersetzt Quellcode in eine Zwischenform, die direkt auf der virtuellen Maschine von Dither ausgeführt oder nach C beziehungsweise JavaScript kompiliert werden kann. [2]
- Dither kompiliert Dither-Code direkt in Grafikkarten-Shader und läuft mit seinen Standardbibliotheken unter Windows, macOS, Linux und in Webbrowsern. [1][2]
- Dither umfasst automatische Typinferenz, integrierte Vektor- und Matrizenoperationen, Pixel- und Audiobibliotheken sowie browserbasierte Text- und Block-Editoren. [1][2]
- Die erste Binärveröffentlichung von Dither, v0.0.1, erschien am 11. August 2025, und die aktuelle Version, v0.0.4, erschien am 5. Oktober 2026. [3]
- Das Kompilieren von Dither aus dem Quellcode erfordert einen C/C++-Compiler (GCC, Clang oder MSVC) sowie Node.js v18 oder neuer. [4]
- Laut dem Entwickler von Dither befindet sich die Sprache mit unvollständigen Komponenten in aktiver Entwicklung, und im GitHub-Repository ist mit Stand vom 30. Dezember 2026 keine Lizenz angegeben. [2]

## Zeitleiste

- 2025-08-11: Lingdong Huang veröffentlicht v0.0.1, die erste experimentelle Kommandozeilen-Binärveröffentlichung von Dither. [3]
- 2025-11-13: Dither v0.0.2 ergänzt die interaktive Shell -i und aktualisierte Standardbibliotheken. [3]
- 2026-04-03: Dither v0.0.3 führt ein experimentelles Paket aus macOS-Desktop-IDE und CLI ein. [3]
- 2026-10-05: Dither v0.0.4 liefert Kommandozeilen-Binärdateien für macOS, Windows und Linux sowie DitherIDE für macOS. [3]

## Quellen

1. Dither: a programming language for creative coding. Lingdong Huang. https://dither-lang.netlify.app/ (geprüft 2026-12-30; tier 3: official site)
2. LingDong-/dither-lang: A New Language for Creative Coding. GitHub. veröffentlicht 2026-12-29. https://github.com/LingDong-/dither-lang (geprüft 2026-12-30; tier 3: official site)
3. Releases · LingDong-/dither-lang. GitHub. veröffentlicht 2026-10-05. https://github.com/LingDong-/dither-lang/releases (geprüft 2026-12-30; tier 3: official site)
4. dither-lang/DEVELOPMENT.md. GitHub. https://github.com/LingDong-/dither-lang/blob/main/DEVELOPMENT.md (geprüft 2026-12-30; tier 3: official site)
5. dither-lang/examples. GitHub. https://github.com/LingDong-/dither-lang/tree/main/examples (geprüft 2026-12-30; tier 3: official site)
6. LingDong-/dither-sketches: Sketches in the Dither Programming Language. GitHub. https://github.com/LingDong-/dither-sketches (geprüft 2026-12-30; tier 3: official site)
7. Overview, Lingdong Huang. MIT Media Lab. https://www.media.mit.edu/people/lingdong/overview/ (geprüft 2026-12-30; tier 2: academic or news)
8. Overview, Future Sketches. MIT Media Lab. https://www.media.mit.edu/groups/future-sketches/overview/ (geprüft 2026-12-30; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Dither (Programmiersprache)." Version 17447de7, 2026-12-30. https://mimirwiki.com/de/wiki/dither-lang
---

Canonical page: [https://mimirwiki.com/de/wiki/dither-lang](https://mimirwiki.com/de/wiki/dither-lang)
