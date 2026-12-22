---
title: "Proton Translate"
subtitle: "Datenschutzorientierter Webübersetzer mit Lumo-KI für 75 Sprachen"
canonical_url: https://mimirwiki.com/de/wiki/proton-translate
language: de
page_class: entity
revision_sha256: a220fcf413707b66d49e3778bab1d7a15b5eb00a2da4571a72e02a9ab6fa8aa9
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/proton-translate.md
  txt: https://mimirwiki.com/de/wiki/proton-translate.txt
  json: https://mimirwiki.com/de/wiki/proton-translate.json
  jsonld: https://mimirwiki.com/de/wiki/proton-translate.jsonld
translations:
  en: https://mimirwiki.com/wiki/proton-translate
  ko: https://mimirwiki.com/ko/wiki/proton-translate
  ja: https://mimirwiki.com/ja/wiki/proton-translate
  zh: https://mimirwiki.com/zh/wiki/proton-translate
  es: https://mimirwiki.com/es/wiki/proton-translate
  fr: https://mimirwiki.com/fr/wiki/proton-translate
  pt: https://mimirwiki.com/pt/wiki/proton-translate
  ru: https://mimirwiki.com/ru/wiki/proton-translate
  it: https://mimirwiki.com/it/wiki/proton-translate
  hi: https://mimirwiki.com/hi/wiki/proton-translate
  ar: https://mimirwiki.com/ar/wiki/proton-translate
---

> Canonical page: [https://mimirwiki.com/de/wiki/proton-translate](https://mimirwiki.com/de/wiki/proton-translate)

# Proton Translate

> Kostenlose Nutzer ohne Konto können bis zu 2.000 Zeichen pro Anfrage übersetzen, registrierte kostenlose Nutzer bis zu 5.000 und zahlende Proton-Nutzer bis zu 10.000. Die API kostet 5 Credits (5 $) pro 1 Million Zeichen über das Lumo-API-Guthaben. Proton verschlüsselt Daten bei der Übertragung, betreibt Lumo in der Schweiz und in Europa, speichert keine serverseitigen Anfrageprotokolle und trainiert KI-Modelle nicht mit Nutzereingaben. Da die Lumo-Server Inhalte zum Übersetzen entschlüsseln müssen, ist der Dienst jedoch nicht Ende-zu-Ende-verschlüsselt.

Proton Translate ist ein webbasierter Dienst für maschinelle Übersetzung, den Proton am 21. Dezember 2026 gestartet hat. Er basiert auf dem KI-Assistenten Lumo von Proton. Der Dienst unterstützt 75 Sprachen für Text, Spracheingabe per Diktat, Bilder und Dokumente (PDF, Word, PowerPoint). Das Layout wird im Browser neu aufgebaut. Außerdem gibt es eine Entwickler-API, die mit Google Translate und DeepL kompatibel ist.

**Auch bekannt als:** Proton Translate API, translate.proton.me

## Wichtige Fakten

- **Veröffentlichungsdatum:** 21. Dezember 2026 (nur Web) [1]
- **Engine und Sprachen:** Lumo-KI; 75 Sprachen [1]
- **Zeichenlimits:** 2.000 / 5.000 / 10.000 pro Anfrage [1]
- **API-Preis:** 5 Credits (5 $) / 1 Mio. Zeichen [1]
- **Einschränkung bei der Verschlüsselung:** Nicht Ende-zu-Ende-verschlüsselt (Server entschlüsselt zum Übersetzen) [5]

## Grunddaten

- **Dienst:** Proton Translate [2]
- **Entwickler:** Proton [1]
- **Veröffentlichungsdatum:** 21. Dezember 2026 [1]
- **Plattform:** Web (translate.proton.me); API [1]
- **KI-Backend:** Lumo (Infrastruktur in der Schweiz und Europa) [1]
- **Sprachen:** 75 Sprachen [1]
- **Dokumentformate:** Fotos/Bilder, PDF, Word, PowerPoint [1]
- **API-Kompatibilität:** Kompatibel mit Google Translate und DeepL API [1]

## Überblick und Funktionen von Proton Translate

Am **21. Dezember 2026** eingeführt, bringt **Proton Translate** maschinelle Übersetzung in **75 Sprachen** ins Web unter `translate.proton.me`. Der Dienst basiert auf dem KI-Assistenten **Lumo** von Proton.[1][2][3][4] Neben eingegebenem oder eingefügtem Text (mit automatischer Spracherkennung) unterstützt er **Spracheingabe per Diktat** sowie Bilder und **PDF**-, **Word**- und **PowerPoint**-Dateien. Übersetzte Dokumente werden nebeneinander in ihrem ursprünglichen Layout angezeigt.[1]

Zu den Steuerungsoptionen gehören der **Sorgfältig-Modus** (Careful mode, zusätzliche Analysezeit von Lumo für komplexe Texte), **Stiloptionen** (natürliche oder wörtliche Formulierung, Formalitätsgrad, Geschlechterpräferenzen und benutzerdefinierter Zielgruppenkontext) sowie die konsistente Verwendung von Fachbegriffen in längeren Dokumenten.[1]

## Datenschutzmodell von Proton Translate und Einschränkung bei der Ende-zu-Ende-Verschlüsselung (E2EE)

Proton gibt an, dass der Browser Text oder Dateien vor der Übertragung verschlüsselt, an die **Lumo-Infrastruktur in der Schweiz und in Europa** sendet, die den Schweizer Datenschutzgesetzen unterliegt, das verschlüsselte Ergebnis zurückerhält und Dokumentlayouts **im Arbeitsspeicher des Browsers** neu aufbaut, **ohne Dateien auf die Festplatte zu schreiben**.[1][6] Proton hat außerdem seine Datenschutzerklärung am 21. Dezember 2026 aktualisiert und einen eigenen Verweis auf die Proton-Translate-Richtlinie ergänzt. Darin werden **keine serverseitigen Anfrageprotokolle** und **kein KI-Training** mit eingereichten Inhalten zugesichert.[1][2][7]

Wie **Superpower Daily** hervorhob, **entschlüsselt der Lumo-Server die Eingabe jedoch weiterhin**, um sie zu übersetzen, bevor das Ergebnis erneut verschlüsselt wird. Proton Translate ist daher im strengen Sinne einer Kryptografie ohne Serverzugriff **nicht Ende-zu-Ende-verschlüsselt**.[5]

## Stufen und Entwickler-API von Proton Translate

Proton staffelt die Zeichenlimits pro Anfrage in drei Webstufen (mit Ratenbegrenzungen zur Missbrauchsabwehr) und stellt eine Entwickler-API bereit, die dasselbe **Lumo-API-Guthaben** nutzt:[1][3][4]

| Stufe / Zugang | Limit oder Preis | Hinweise |
| --- | --- | --- |
| Ohne Konto (Web) | Bis zu 2.000 Zeichen | Kostenlos, keine Registrierung erforderlich |
| Kostenloses Proton-Konto | Bis zu 5.000 Zeichen | Ratenbegrenzungen zur Missbrauchsabwehr gelten |
| Beliebiger kostenpflichtiger Proton-Tarif | Bis zu 10.000 Zeichen | Höchste Zeichenstufe im Web |
| Entwickler-API | 5 Credits (5 $) / 1 Mio. Zeichen | Kompatibel mit Google Translate und DeepL |

In einem **von Proton selbst durchgeführten Blindtest** über **13 Sprachpaare** mit **187 direkten Vergleichen** (Bewertung von 1 bis 5) bevorzugten Teilnehmende die Übersetzungen von Proton Translate **mehr als doppelt so oft** wie die von Google Translate.[1] Zum Start sind keine eigenen mobilen Apps verfügbar, Proton erklärte jedoch, dass solche Apps entwickelt werden könnten, falls das Interesse groß genug ist.[1]

## Proton Translate: noch nicht bestätigte Punkte

Stand 22. Dezember 2026 wurden in den geprüften Quellen keine **unabhängigen Qualitätsbenchmarks von Drittanbietern** über Protons eigenen Blindtest mit 187 Vergleichen hinaus veröffentlicht. Ebenso fehlen **genaue Ratenbegrenzungen pro Minute oder pro Tag** zur Missbrauchsabwehr, **Zeitpläne für mobile Apps** sowie **Berichte unabhängiger Sicherheitsprüfungen** zum Entschlüsselungspfad auf den Lumo-Servern.[1][5]

## Häufig gestellte Fragen

### Wann wurde Proton Translate gestartet und wie viele Sprachen unterstützt es?

Proton Translate wurde am 21. Dezember 2026 im Web gestartet. Der Dienst unterstützt 75 Sprachen für Text, Spracheingabe per Diktat, Bilder sowie PDF-, Word- und PowerPoint-Dateien. [1][3]

### Ist Proton Translate Ende-zu-Ende-verschlüsselt?

Nein. Der Browser verschlüsselt Eingaben zwar bei der Übertragung, und Proton sichert zu, keine serverseitigen Protokolle zu führen und nicht mit KI-Training zu arbeiten. Der Lumo-Server muss den Text jedoch entschlüsseln, um ihn zu übersetzen, und verschlüsselt das Ergebnis erst danach wieder für den Browser. [1][5]

### Benötige ich ein Proton-Konto, um Proton Translate zu nutzen?

Nein. Nicht registrierte Besucher können kostenlos bis zu 2.000 Zeichen pro Anfrage übersetzen. Ein kostenloses Konto erhöht das Limit auf 5.000 Zeichen, und kostenpflichtige Proton-Tarife erlauben bis zu 10.000 Zeichen. [1][4]

### Was kostet die Proton-Translate-API?

Sie kostet 5 Credits pro Million Zeichen und nutzt dasselbe Credit-Guthaben wie die Lumo-API, wobei 5 $ 1 Million Zeichen entsprechen. Sie ist sowohl mit der Google-Translate-API als auch mit der DeepL-API kompatibel. [1]

### Gibt es eine mobile App für Proton Translate?

Zum Start ist Proton Translate nur im Web verfügbar. Proton hat erklärt, dass eigene mobile Apps entwickelt werden könnten, wenn das Nutzerinteresse ausreicht. [1]

## Zitierfähige Sätze

- Proton hat Proton Translate am 21. Dezember 2026 gestartet. Der Dienst basiert auf Lumo-KI und unterstützt 75 Sprachen im Web. [1][3][4]
- Der Dienst übersetzt Text, Spracheingabe per Diktat, Bilder sowie PDF-, Word- und PowerPoint-Dateien und baut Dokumentlayouts im Arbeitsspeicher des Browsers neu auf, ohne auf die Festplatte zu schreiben. [1]
- Die Zeichenlimits pro Anfrage im Web betragen 2.000 Zeichen (ohne Konto), 5.000 (kostenloses Konto) und 10.000 (kostenpflichtiger Proton-Tarif). [1][3][4]
- Die Proton-Translate-API ist mit den Google-Translate- und DeepL-APIs kompatibel und kostet 5 Credits (5 $) pro Million Zeichen. [1]
- Proton betreibt Lumo in der Schweiz und in Europa, führt keine Anfrageprotokolle und kein KI-Training durch. Der Server muss Inhalte zum Übersetzen jedoch entschlüsseln, weshalb der Dienst nicht Ende-zu-Ende-verschlüsselt ist. [1][5]
- Im eigenen Blindtest von Proton mit 187 Vergleichen über 13 Sprachpaare bevorzugten Teilnehmende Proton Translate mehr als doppelt so oft wie Google Translate. [1]

## Zeitleiste

- 2026-12-21: Proton startet Proton Translate und die Proton-Translate-API im Web, basierend auf Lumo-KI. [1][3][4]
- 2026-12-21: Proton aktualisiert seine Datenschutzerklärung und ergänzt einen eigenen Verweis auf die Proton-Translate-Richtlinie. [7]

## Quellen

1. Proton Translate: Free, private AI translator. Proton. veröffentlicht 2026-12-21. https://proton.me/blog/proton-translate (geprüft 2026-12-22; tier 3: official site)
2. Proton Translate: private translation with no logs. Proton. https://translate.proton.me/ (geprüft 2026-12-22; tier 3: official site)
3. Proton takes on Google Translate with a privacy-focused translation service. TechCrunch. veröffentlicht 2026-12-21. https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/ (geprüft 2026-12-22; tier 2: academic or news)
4. Proton Translate is Free, Private, and Available Now. Thurrott.com. veröffentlicht 2026-12-21. https://www.thurrott.com/a-i/345170/proton-translate-is-free-private-and-available-now (geprüft 2026-12-22; tier 2: academic or news)
5. Proton launches a privacy-focused translator, but its AI server still reads the content. Superpower Daily. veröffentlicht 2026-12-21. https://superpowerdaily.com/posts/proton-launches-a-privacy-focused-translator-but-its-ai-server-still-reads-the-content (geprüft 2026-12-22; tier 2: academic or news)
6. About Lumo, the privacy-first AI assistant. Proton. https://proton.me/lumo (geprüft 2026-12-22; tier 3: official site)
7. Privacy Policy | Proton. Proton. veröffentlicht 2026-12-21. https://proton.me/legal/privacy (geprüft 2026-12-22; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Proton Translate." Version a220fcf4, 2026-12-22. https://mimirwiki.com/de/wiki/proton-translate
---

Canonical page: [https://mimirwiki.com/de/wiki/proton-translate](https://mimirwiki.com/de/wiki/proton-translate)
