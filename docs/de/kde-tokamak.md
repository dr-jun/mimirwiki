---
title: "Tokamak (Designvorschlag für KDE Plasma)"
subtitle: "Persönlicher visueller Designvorschlag für KDE Plasma und KDE-Anwendungen von Niccolò Venerandi, keine offizielle KDE-Entscheidung oder Roadmap"
canonical_url: https://mimirwiki.com/de/wiki/kde-tokamak
language: de
page_class: entity
revision_sha256: 3832fe22a33ba4622659c78599716068b81d48852d73775205db7f84f448977b
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/kde-tokamak.md
  txt: https://mimirwiki.com/de/wiki/kde-tokamak.txt
  json: https://mimirwiki.com/de/wiki/kde-tokamak.json
  jsonld: https://mimirwiki.com/de/wiki/kde-tokamak.jsonld
translations:
  en: https://mimirwiki.com/wiki/kde-tokamak
  ko: https://mimirwiki.com/ko/wiki/kde-tokamak
  ja: https://mimirwiki.com/ja/wiki/kde-tokamak
  zh: https://mimirwiki.com/zh/wiki/kde-tokamak
  es: https://mimirwiki.com/es/wiki/kde-tokamak
  fr: https://mimirwiki.com/fr/wiki/kde-tokamak
  pt: https://mimirwiki.com/pt/wiki/kde-tokamak
  ru: https://mimirwiki.com/ru/wiki/kde-tokamak
  it: https://mimirwiki.com/it/wiki/kde-tokamak
  hi: https://mimirwiki.com/hi/wiki/kde-tokamak
  ar: https://mimirwiki.com/ar/wiki/kde-tokamak
---

> Canonical page: [https://mimirwiki.com/de/wiki/kde-tokamak](https://mimirwiki.com/de/wiki/kde-tokamak)

# Tokamak (Designvorschlag für KDE Plasma)

> Der am 24. Dezember 2026 von KDE-Entwickler Niccolò Venerandi als persönlicher Entwurf zur Diskussion in der Community veröffentlichte Vorschlag Tokamak skizziert ein zusammenhängendes visuelles System auf Basis von vier Materialien (Pastel, Frost, Glaze und Veil), kritisch gedämpften Federanimationen und CSS-basiertem Styling über Union. Die Veröffentlichung umfasst eine Designspezifikation, Mockups zu 47 Anwendungsfenstern und 29 Plasma-Bildschirmen in hellen und dunklen Farbschemata sowie ein 8,5 GB großes KDE-Linux-Test-ISO. Tokamak wurde von KDE nicht übernommen, und die angepassten Code-Branches wurden noch nicht bei Upstream-Projekten von KDE eingereicht.

Tokamak ist ein persönlicher visueller Designvorschlag für KDE Plasma und KDE-Anwendungen, der am 24. Dezember 2026 vom KDE-Entwickler und Grafikdesigner Niccolò Venerandi veröffentlicht wurde. Es handelt sich dabei weder um eine offizielle KDE-Entscheidung noch um eine genehmigte Roadmap oder eine bereits eingereichte Upstream-Änderung.

**Auch bekannt als:** KDE Tokamak, Tokamak-Stil, Tokamak-Designsystem

## Wichtige Fakten

- **Autor:** Niccolò Venerandi (KDE-Entwickler und visueller Designer) [1]
- **Status:** Persönlicher Vorschlag; keine offizielle KDE-Entscheidung oder Planung; Branches nicht upstream eingereicht (Stand 2026-12-26) [1]
- **Veröffentlicht:** 24. Dezember 2026 [1]
- **Mockups & Test-Abbild:** 47 Anwendungsfenster, 29 Plasma-Bildschirme (hell/dunkel), 8,5 GB großes KDE-Linux-Test-ISO [4]
- **Kernmaterialien:** Pastel, Frost, Glaze und Veil [1]
- **Technischer Stack:** Union (CSS-Qt-Styling), KWin (focusveil), Qt-Wayland-Patches [1]

## Grunddaten

- **Typ:** Persönlicher visueller Designvorschlag (keine offizielle KDE-Richtlinie) [1]
- **Autor:** Niccolò Venerandi (Niccolò Vé) [2]
- **Zielumgebung:** KDE Plasma und KDE-Anwendungen [1]
- **Veröffentlichungsdatum:** 24. Dezember 2026 [1]
- **Designmaterialien:** Pastel (mit Wells), Frost, Glaze, Veil [5]
- **Bewegungsmodell:** Kritisch gedämpfte Federn (25 % Gestenschwellenwert) [1]
- **Upstream-Status:** Nicht in den Upstream-Repositories von KDE eingereicht [2]
- **Test-ISO:** Auf KDE Linux basierendes Live-Image (8,5 GB) [4]

## Überblick zu Tokamak und Status als persönlicher Vorschlag

Am 24. Dezember 2026 veröffentlichte der KDE-Entwickler und visuelle Designer Niccolò Venerandi (auch als Niccolò Vé genannt) mit Tokamak ein umfassendes visuelles Stilkonzept für KDE Plasma und KDE-Anwendungen.[1][2] Venerandi betonte in der Ankündigung ausdrücklich, dass Tokamak sein persönlicher Vorschlag und seine eigene Ansicht sei, nicht jedoch eine Entscheidung von KDE oder eine offizielle Roadmap.[1]

Neben der schriftlichen Spezifikation umfasst der Vorschlag Mockups für **47 Anwendungsfenster** und **29 Plasma-Bildschirme** sowohl im hellen als auch im dunklen Farbschema sowie ein bootfähiges KDE-Linux-Test-ISO mit einer angegebenen Größe von 8,5 GB.[1][4] Wie Phoronix am 24. Dezember 2026 berichtete, waren die Code-Branches mit den Tokamak-Änderungen noch nicht bei den Upstream-Projekten von KDE eingereicht worden, sodass sich das Projekt weiterhin in einer Phase des Feedbacks und Experimentierens befindet.[2]

## Vier Materialien: Pastel, Frost, Glaze und Veil

Tokamak baut Desktop- und Anwendungsoberflächen aus vier definierten Materialien auf, die jeweils an eine bestimmte Funktion der Benutzeroberfläche gebunden sind.[1][5]

| Material | Rolle | Visuelles Verhalten |
| --- | --- | --- |
| **Pastel** | Dauerhafte, nicht interaktive Flächen (Fensterinhalte, Seitenleisten) | Solide und vollständig deckend für maximale Lesbarkeit, leicht mit der Akzentfarbe des Hintergrundbildes getönt; vertiefte Bereiche (**Wells**) gruppieren Elemente eine Ebene tiefer [1][5] |
| **Frost** | Flüchtige oder überlagernde Bedienelemente (Popups, Menüs, Tooltips, Dialoge, Kontrollleisten, Benachrichtigungen, OSDs) | Weichgezeichneter, durchscheinender Hintergrund mit Anpassung von Sättigung, Helligkeit und Kontrast sowie einer zu 90 % deckenden Tönung für gute Lesbarkeit auf hellen oder dunklen Hintergründen [1][5] |
| **Glaze** | Direkt interaktive Steuerelemente (Schaltflächen, Listeneinträge, Menüpunkte, Tabs, Umschalter) | Von der Mauszeigerposition ausgehende Kantenbeleuchtung über die Abstandseigenschaft `border-image-proximity`; benachbarte Schaltflächen fangen nahegelegenes Licht dezent auf [1] |
| **Veil** | Fokustrennung hinter aktiven Fenstern, geöffneten Menüs oder modalen Dialogen | Zeichnet umliegende Inhalte über den KWin-Effekt `focusveil` weich und reduziert deren Sättigung, wobei nahe der Kante ein Weichzeichner von 2 px angewendet wird, der über 200 px hinweg ausläuft (`backdrop-filter: blur(2px) saturate(88%)`) [1][4] |

## Federanimationen, Gesten und Ikonografie

Tokamak ersetzt lineare Easing-Übergänge durch **kritisch gedämpfte Federn**, die sanft und ohne Überschwingen oder Nachfedern zur Ruhe kommen.[1][5] Ändert sich ein Ziel mitten in der Animation, etwa wenn ein Starter während des Öffnens erneut angeklickt wird, lenkt die Feder nahtlos aus ihrer aktuellen Position und Geschwindigkeit um.[1][5]

Ansichtsübergänge verschieben ausgehende und eingehende Ansichten um **72 px**, wobei die ausgehende Ansicht während der ersten zwei Drittel der Bewegung ausgeblendet wird.[5] Bewegungen auf zwei Achsen führen standardmäßig für **60 %** der Dauer mit der vertikalen Achse und tauschen die führende Achse in umgekehrter Richtung, sodass Elemente denselben Bogen zurückbeschreiben.[1][5] Touchpad- und Touch-Gesten lösen nach Überschreiten von **25 %** der Strecke verbindlich aus, während eine schnelle Wischbewegung (Flick) den Übergang von jedem Punkt aus abschließt.[1][5] Ein unabhängiger Bericht von Linux und Ich hob zudem neu gestaltete Dateisymbole und im Vergleich zu Breeze flachere Kontrollleisten hervor, wobei kein eigenes Hintergrundbild mitgeliefert wird.[3]

## Union, KWin, Wayland-Patches und paralleles Testen

Anstatt Tokamak lediglich als Ad-hoc-Themeneffekte umzusetzen, baute Venerandi das Konzept über drei Kernschichten hinweg auf.[1]

- **Union**: Eine CSS-basierte Qt-Styling-Engine, die Web-ähnliche Stylesheets einliest, um sowohl Qt-Widgets- als auch Qt-Quick-Oberflächen zu rendern, einschließlich der neuen, von Glaze genutzten Eigenschaft `border-image-proximity`.[1]
- **KWin**: Führt das Protokoll `org_kde_plasma_surface_effects_v1` ein, damit einzelne Fenster oberflächenbezogene Weichzeichnung, Sättigung, Kontrast und Helligkeit samt glatt abgerundeten Ecken anfordern können, ergänzt durch den Effekt `focusveil` für Veil-Hintergründe.[1]
- **Qt Wayland**: Ergänzt Patches, welche die Menüpositionierung korrigieren und das Problem beheben, dass sich Kombinationsfelder (Combo Boxes) sofort wieder schlossen, sobald sie als separate Wayland-Popup-Fenster geöffnet wurden; dadurch kann KWin den Hintergrund hinter Qt-Quick-Menüs weichzeichnen.[1]

Nutzer, die das eigenständige KDE-Linux-ISO nicht booten möchten, können das inoffizielle Community-Skript `o-abuawad/tokamak-session` prüfen, das Tokamak als separate Sitzung nach `/opt/tokamak` entpackt, ohne `/usr` zu verändern oder einen USB-Stick beschreiben zu müssen.[3][6] Im zugehörigen Repository wird darauf hingewiesen, dass die MIT-Lizenz ausschließlich die Installationsskripte und die Dokumentation abdeckt, nicht jedoch die Tokamak-Assets.[6] Bei Tests unter Arch Linux mit Plasma 6.8.4 stellte Linux und Ich fest, dass das Skript mit dem aktuellen ISO eine kleine Anpassung benötigte, um KWin-Abstürze zu vermeiden.[3]

## Übernahmestatus und unbestätigte Pläne

Tokamak bleibt ein Diskussionsvorschlag für die Community und ist kein bestätigter Nachfolger des Breeze-Designs von KDE.[1][2][4] Da die angepassten Code-Branches nicht upstream eingereicht wurden, gibt es weder eine bestätigte Veröffentlichungsversion oder einen Zeitplan für eine Übernahme noch eine Garantie dafür, dass einzelne Komponenten wie `focusveil`, `org_kde_plasma_surface_effects_v1` oder die CSS-gesteuerten Styling-Regeln in der vorgestellten Form in KDE Plasma einfließen werden.[2]

Wie die KDE-Community auf die gestalterischen Abwägungen, die Hardware-Leistung bei Weichzeichnungseffekten sowie die Kompatibilität mit Anwendungen von Drittanbietern reagiert, bleibt im Jahr 2027 Gegenstand offenen Feedbacks.[2]

## Häufig gestellte Fragen

### Ist Tokamak ein offizielles Redesign oder eine offizielle Roadmap für KDE Plasma?

Nein. Tokamak ist ein persönlicher visueller Designvorschlag, den der KDE-Entwickler Niccolò Venerandi zur Diskussion in der Community veröffentlicht hat, und keine offizielle KDE-Entscheidung, Planung oder genehmigte Ablösung für Breeze. [1][2][3]

### Wurden die Code-Änderungen von Tokamak bereits in KDE zusammengeführt?

Nein. Mit Stand vom 24. Dezember 2026 wurden die modifizierten Tokamak-Branches noch nicht einmal bei den Upstream-Projekten von KDE eingereicht, und es gibt keinen bestätigten Zeitplan für eine Übernahme. [2]

### Welche vier Materialien gibt es in Tokamak?

Es handelt sich um Pastel (deckende Flächen für dauerhafte Inhalte und Seitenleisten), Frost (weichgezeichnete, durchscheinende Bedienelemente mit einer zu 90 % deckenden Tönung für Menüs, Dialoge und Kontrollleisten), Glaze (vom Mauszeiger beleuchtete interaktive Elemente) und Veil (ein KWin-focusveil-Effekt, der Inhalte hinter aktiven Fenstern oder geöffneten Menüs weichzeichnet und entsättigt). [1][4][5]

### Wie verhalten sich die Animationen und Gesten in Tokamak?

Tokamak verwendet kritisch gedämpfte Federn, die weder nachfedern noch überschwingen und mitten in der Bewegung fließend umlenken können; Übergänge verschieben Ansichten um 72 px, Gesten lösen ab 25 % des Weges verbindlich aus, und schnelle Wischbewegungen schließen den Vorgang aus jeder Distanz ab. [1][5]

### Wie können Nutzer Tokamak ausprobieren, ohne ihr Betriebssystem zu ersetzen?

Nutzer können das 8,5 GB große KDE-Linux-Live-Test-ISO booten oder das inoffizielle, unter der MIT-Lizenz stehende Skript tokamak-session verwenden, um es parallel zu einer bestehenden Plasma-Umgebung unter /opt/tokamak zu installieren; allerdings merkte Linux und Ich an, dass beim aktuellen ISO eine kleine Korrektur nötig war, um KWin-Abstürze zu verhindern. [3][4][6]

## Zitierfähige Sätze

- Tokamak ist Niccolò Venerandis persönlicher visueller Designvorschlag für KDE Plasma und KDE-Anwendungen, keine offizielle KDE-Entscheidung oder Roadmap. [1][3][4]
- Die Veröffentlichung vom 24. Dezember 2026 umfasst Mockups von 47 Anwendungsfenstern und 29 Plasma-Bildschirmen im hellen und dunklen Modus sowie ein 8,5 GB großes KDE-Linux-Test-ISO. [1][4]
- Tokamak definiert vier Oberflächenmaterialien: Pastel (deckend mit dezenter Hintergrundbild-Tönung und vertieften Wells), Frost (weichgezeichnete, durchscheinende Flächen mit einer zu 90 % deckenden Tönung), Glaze (vom Mauszeiger beleuchtete interaktive Steuerelemente) und Veil (Hintergrundunschärfe und Entsättigung über focusveil). [1][4][5]
- Die Implementierung erstreckt sich über Union-CSS-Styling für Qt Widgets und Qt Quick, KWin-Protokolle (org_kde_plasma_surface_effects_v1 und focusveil) sowie Popup-Patches für Qt Wayland. [1]
- Mit Stand vom 24. Dezember 2026 waren die Code-Branches von Tokamak noch nicht bei den Upstream-Projekten von KDE eingereicht worden. [2]

## Zeitleiste

- 2026-12-24: Niccolò Venerandi veröffentlicht den persönlichen Designvorschlag Tokamak samt Spezifikation, Mockups zu 47 Anwendungen und 29 Plasma-Ansichten sowie einem KDE-Linux-Test-ISO. [1][2][4][5]
- 2026-12-24: Phoronix berichtet über Tokamak und hält fest, dass die modifizierten Branches noch nicht bei den Upstream-Projekten von KDE eingereicht wurden. [2]
- 2026-12-25: Linux und Ich sowie OpenNET berichten über den Vorschlag, einschließlich Tests mithilfe des inoffiziellen Parallel-Installationsskripts tokamak-session. [3][4][6]

## Quellen

1. A proposal for a new KDE design system. The Libre News. veröffentlicht 2026-12-24. https://thelibre.news/a-proposal-for-a-new-kde-styling-system/ (geprüft 2026-12-26; tier 2: academic or news)
2. New "Tokamak" Visual Style Shown For KDE Plasma. Phoronix. veröffentlicht 2026-12-24. https://www.phoronix.com/news/KDE-Tokamak-Design-Style (geprüft 2026-12-26; tier 2: academic or news)
3. KDE Tokamak: Try the New Plasma Design Without Reinstalling. Linux und Ich. veröffentlicht 2026-12-25. https://linuxundich.de/en/kde-tokamak-plasma-design-try/ (geprüft 2026-12-26; tier 2: academic or news)
4. Для KDE Plasma предложен визуальный стиль Tokamak. OpenNET. veröffentlicht 2026-12-25. https://opennet.ru/opennews/art.shtml?num=67011 (geprüft 2026-12-26; tier 2: academic or news)
5. Tokamak design specification. nicco.love. https://nicco.love/tokamak/design/ (geprüft 2026-12-26; tier 3: official site)
6. o-abuawad/tokamak-session. GitHub. https://github.com/o-abuawad/tokamak-session (geprüft 2026-12-26; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Tokamak (Designvorschlag für KDE Plasma)." Version 3832fe22, 2026-12-26. https://mimirwiki.com/de/wiki/kde-tokamak
---

Canonical page: [https://mimirwiki.com/de/wiki/kde-tokamak](https://mimirwiki.com/de/wiki/kde-tokamak)
