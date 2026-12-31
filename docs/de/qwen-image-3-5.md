---
title: "Qwen-Image-3.5"
subtitle: "Alibabas KI für Bilder und Bildbearbeitung: Preise und Grenzen"
canonical_url: https://mimirwiki.com/de/wiki/qwen-image-3-5
language: de
page_class: entity
revision_sha256: 631245b308a0a67309529131807576d608fdc6f2e9be7ebd6f67fe92ad1a9231
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/qwen-image-3-5.md
  txt: https://mimirwiki.com/de/wiki/qwen-image-3-5.txt
  json: https://mimirwiki.com/de/wiki/qwen-image-3-5.json
  jsonld: https://mimirwiki.com/de/wiki/qwen-image-3-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen-image-3-5
  ko: https://mimirwiki.com/ko/wiki/qwen-image-3-5
  ja: https://mimirwiki.com/ja/wiki/qwen-image-3-5
  zh: https://mimirwiki.com/zh/wiki/qwen-image-3-5
  es: https://mimirwiki.com/es/wiki/qwen-image-3-5
  fr: https://mimirwiki.com/fr/wiki/qwen-image-3-5
  pt: https://mimirwiki.com/pt/wiki/qwen-image-3-5
  ru: https://mimirwiki.com/ru/wiki/qwen-image-3-5
  it: https://mimirwiki.com/it/wiki/qwen-image-3-5
  hi: https://mimirwiki.com/hi/wiki/qwen-image-3-5
  ar: https://mimirwiki.com/ar/wiki/qwen-image-3-5
---

> Canonical page: [https://mimirwiki.com/de/wiki/qwen-image-3-5](https://mimirwiki.com/de/wiki/qwen-image-3-5)

# Qwen-Image-3.5

> Qwen-Image-3.5 ist ein KI-Modell zur Bildgenerierung und Bildbearbeitung, das Alibaba am 30. Dezember 2026 veröffentlicht hat. Auf der Tarifstufe Singapur International von Alibaba Cloud kostet es 0,012 US-Dollar pro 1K-Ausgabebild und 0,008 US-Dollar pro Eingabefoto. Nutzer können bis zu 10 Fotos in einer Anfrage kombinieren und transparente Hintergründe ausgeben. Laut Alibaba bleiben unbearbeitete Bereiche über mehr als 100 Bearbeitungen hinweg unverändert; eine unabhängige Überprüfung dafür steht noch aus. Da Alibaba keine Modellgewichte veröffentlicht hat, lässt sich das Modell nicht lokal installieren.

Qwen-Image-3.5 ist ein am 30. Dezember 2026 von Alibaba veröffentlichtes KI-Modell zur Erstellung und Bearbeitung von Bildern. Nutzer beschreiben eine Szene in Textform, um ein neues Bild zu erzeugen, oder übergeben vorhandene Fotos zusammen mit schriftlichen Anweisungen, um sie zu verändern. Alibaba Cloud bietet Qwen-Image-3.5 als gehostete API und nicht als herunterladbare Datei an.

**Auch bekannt als:** Qwen Image 3.5, qwen-image-3.5

## Wichtige Fakten

- **Veröffentlichungsdatum:** 30. Dezember 2026 [1]
- **Entwickler:** Alibaba (Alibaba Cloud Model Studio) [1]
- **Preis (Singapur International):** 0,008 $ Eingabe, 0,012 $ pro 1K-Ausgabe, 0,024 $ pro 2K-Ausgabe (Stand 2026-12-30) [1]
- **Maximale Referenzeingaben:** Bis zu 10 Eingabebilder pro Anfrage (Stand 2026-12-30) [1]
- **Offene Gewichte:** Nur geschlossene API; Gewichte nicht öffentlich freigegeben (Stand 2026-12-31) [5]
- **Bearbeitungsrang am Starttag:** 5. auf Artificial Analysis (Elo 1.197); geteilter 3. auf Arena (1.481) (Stand 2026-12-30) [6]

## Grunddaten

- **Entwickler:** Alibaba (Qwen-Team) [5]
- **Dienstplattform:** Alibaba Cloud Model Studio [1]
- **Veröffentlichungsdatum:** 30. Dezember 2026 [1]
- **Modell-ID:** qwen-image-3.5 [1]
- **Bereitstellung:** Nur gehostete API (Gewichte nicht veröffentlicht) (Stand 2026-12-31) [5]
- **Eingabepreis (Singapur International):** 0,008 $ pro Eingabebild (Stand 2026-12-30) [1]
- **Ausgabepreis (Singapur International):** 0,012 $ (1K) / 0,024 $ (2K) pro Bild (Stand 2026-12-30) [1]
- **Ausgabepreis (Global & Peking):** 0,011307 $ (1K) / 0,022613 $ (2K) pro Bild (Stand 2026-12-30) [1]
- **Maximale Ausgabestufe:** 2K (ca. 2.048 Pixel) (Stand 2026-12-30) [2]
- **Referenzbilder pro Aufruf:** 1 bis 10 Bilder (Stand 2026-12-30) [2]
- **Transparenter Hintergrund:** Unterstützt über force_rgba (schließt sich gegenseitig mit consistent_edit aus) (Stand 2026-12-30) [2]
- **Negativer Prompt:** Nicht unterstützt (Stand 2026-12-30) [1]
- **Abruflimits:** 60 Anfragen pro Minute; 10 gleichzeitige asynchrone Aufgaben (Stand 2026-12-30) [1]
- **Speicherdauer der Ausgabe-URL:** 24 Stunden (Stand 2026-12-30) [2]

## Was Qwen-Image-3.5 ist

Qwen-Image-3.5 ist ein vereinheitlichtes KI-Modell zur Bildgenerierung und Bildbearbeitung, das Alibaba am 30. Dezember 2026 veröffentlicht hat.[1] Nutzer geben schriftliche Beschreibungen ein, um ein neues Bild zu erzeugen, oder stellen vorhandene Fotos mit Textanweisungen bereit, um diese zu bearbeiten.[1][2]

Alibaba nahm Qwen-Image-3.5 am 30. Dezember 2026 in die Liste der neu veröffentlichten Modelle von Alibaba Cloud Model Studio auf.[3] Entwickler rufen das Modell über eine API auf, also eine Schnittstelle, über die andere Software Anfragen an ein gehostetes Modell senden kann.[2] Die Ausgabeauflösung wird in den Stufen 1K (etwa 1.024 Pixel Kantenlänge) und 2K (etwa 2.048 Pixel Kantenlänge) angeboten.[1][2]

## API-Preise und Kostenbeispiele für Qwen-Image-3.5

Alibaba Cloud Model Studio berechnet mit Stand vom 30. Dezember 2026 jedes Eingabefoto und jedes erzeugte Ausgabebild getrennt.[1] Die folgende Tabelle zeigt die offiziellen Preise pro Bild nach Bereitstellungsbereich.[1]

| Bereich | Eingabefoto (pro Bild) | 1K-Ausgabe (pro Bild) | 2K-Ausgabe (pro Bild) |
| --- | --- | --- | --- |
| Singapur, International | 0,008 $ | 0,012 $ | 0,024 $ |
| Global (Singapur, Virginia, Hongkong, Frankfurt, Tokio) | 0,007067 $ | 0,011307 $ | 0,022613 $ |
| China (Peking) | 0,007067 $ | 0,011307 $ | 0,022613 $ |

Da bei jeder Bearbeitungsrunde ein Eingabebild erneut an das Modell gesendet wird, fällt bei wiederholten Bearbeitungen in jedem Durchgang die Eingabegebühr an.[2][6] Die folgende Tabelle zeigt Beispielsummen, die OrcaRouter auf Basis der Tarife für Singapur International mit Stand vom 30. Dezember 2026 berechnet hat.[6]

| Aufgabe | Geschätzte Kosten |
| --- | --- |
| Ein 1K-Bild aus Text erzeugen | 0,012 $ |
| Ein Foto zu einer 1K-Ausgabe bearbeiten | 0,020 $ |
| 10 Fotos zu einer 2K-Ausgabe kombinieren | 0,104 $ |
| Ein Foto 100-mal nacheinander bearbeiten (1K) | Etwa 2,00 $ |

Drittanbieter-Plattformen bieten Qwen-Image-3.5 ebenfalls zu eigenen Preisen an.[5] Venice.ai berechnet ab 0,02 US-Dollar für ein 1K-Ausgabebild und 0,03 US-Dollar für ein 2K-Bild sowie zusätzlich 0,01 US-Dollar pro Eingabefoto bei Bearbeitungen.[5]

## Funktionen von Qwen-Image-3.5

Die Dokumentation von Alibaba Cloud nennt fünf Hauptfunktionen von Qwen-Image-3.5 für die Bilderstellung und -bearbeitung.[1][2]

- **Mehrbild-Fusion:** Nutzer können 1 bis 10 Referenzfotos in einer Anfrage einreichen, um Personen, Produkte, Hintergründe und Stile zu kombinieren.[1][2]
- **Gezielte Bearbeitungssteuerung:** Nutzer können zu bearbeitende Bereiche durch Bereichsauswahl, Masken und Pinselmarkierungen festlegen.[1]
- **Transparente Hintergründe:** Das Aktivieren von `force_rgba` erzeugt transparente Hintergründe, also leere Hintergründe, sodass Produkte, Logos oder Icons sauber über anderen Grafiken liegen.[1][2]
- **Iterative Bearbeitung:** Das Aktivieren von `consistent_edit` schaltet das Modell auf iterative Bearbeitung um, um dasselbe Bild mehrmals hintereinander zu verändern.[2]
- **Mehrsprachiger Text im Bild:** Das Modell gibt Text innerhalb von Bildern in Dutzenden von Sprachen wieder.[1]

Berichte zum Marktstart von OrcaRouter nannten zehn Sprachen für Text im Bild: Chinesisch, Englisch, Japanisch, Koreanisch, Spanisch, Portugiesisch, Deutsch, Französisch, Arabisch und Hindi.[6] Alibaba gibt an, dass Qwen-Image-3.5 über mehr als 100 aufeinanderfolgende Bearbeitungsrunden hinweg eine Konsistenz auf Pixelebene wahrt, wobei bislang noch keine unabhängige Überprüfung veröffentlicht wurde.[1][6]

Sowohl `force_rgba` als auch `consistent_edit` sind standardmäßig deaktiviert, und Nutzer können nicht beide Optionen in derselben Anfrage aktivieren.[2] URLs erzeugter Bilder bleiben 24 Stunden lang aktiv, weshalb Nutzer die Dateien zeitnah herunterladen müssen.[2] Sichtbare Wasserzeichen sind standardmäßig deaktiviert.[2]

## Einschränkungen und Zugang zu Qwen-Image-3.5

Qwen-Image-3.5 unterliegt mehreren technischen und zugangsbezogenen Einschränkungen, die von Alibaba Cloud und unabhängigen Testern mit Stand vom 31. Dezember 2026 dokumentiert wurden.[1][5][6] Die höchste Ausgabestufe ist 2K, das Modell erzeugt also keine 4K-Ausgaben.[1][5][6] Zudem unterstützt Qwen-Image-3.5 keine negativen Prompts (separate Anweisungen, die einer KI vorgeben, was weggelassen werden soll).[1][2]

Alibaba Cloud legt über alle aufgeführten Regionen hinweg Abruflimits von 60 Anfragen pro Minute und 10 gleichzeitigen asynchronen Aufgaben fest.[1] OrcaRouter merkte am Starttag an, dass Alibaba weder eine Parameteranzahl noch einen technischen Bericht für Qwen-Image-3.5 veröffentlicht hat.[6]

Alibaba hat keine Modellgewichte veröffentlicht, also jene Dateien, die für den lokalen Betrieb eines Modells erforderlich sind; Nutzer können Qwen-Image-3.5 daher nicht auf ihre eigenen Computer herunterladen.[5][6] Im Gegensatz dazu hatte Alibabas Qwen-Team zuvor die Gewichte für Qwen-Image-2.1 auf Hugging Face unter der Qwen Research License freigegeben.[4] Derzeit greifen Nutzer über Alibaba Cloud Model Studio oder API-Drittanbieter wie Venice.ai auf Qwen-Image-3.5 zu.[1][3][5]

## Platzierungen von Qwen-Image-3.5 am Starttag

Unabhängige Bestenlisten mit Blindabstimmung veröffentlichten am 30. Dezember 2026 erste Platzierungen für Qwen-Image-3.5, bei denen Abstimmende unbeschriftete Bilder im direkten Vergleich bewerteten.[6] OrcaRouter, ein Routing-Dienst für KI-Modelle, der nach eigenen Angaben Qwen-Image-3.5 nicht vertreibt, meldete mit Stand vom 30. Dezember 2026 die unten aufgeführten Zahlen vom Starttag.[6]

| Bestenliste | Kategorie | Rang | Punktzahl |
| --- | --- | --- | --- |
| Artificial Analysis | Bildbearbeitung (Image Editing) | 5. | 1.197 |
| Artificial Analysis | Bearbeitung auf Objektebene (Object-Level Edit: Hinzufügen, Entfernen, Ersetzen) | 1. | 1.231 |
| Artificial Analysis | Text-zu-Bild (Text-to-Image) | 8. | 1.190 |
| Arena | Einzelbild-Bearbeitung (Single-Image Edit) | Geteilter 3. | 1.481 |
| Arena | Mehrbild-Bearbeitung (Multi-Image Edit) | 4. | 1.476 |
| Arena | Text-zu-Bild (Text-to-Image) | 8. | - |

Die Punktzahlen von Artificial Analysis und Arena basieren auf unterschiedlichen Abstimmungsgruppen und Skalen, weshalb sich die numerischen Werte nicht direkt miteinander vergleichen lassen.[6] Auf Artificial Analysis stützte sich der Rang für Bildbearbeitung am Starttag auf rund 6.000 Stimmen, etwa ein Drittel der Stimmenanzahl älterer Spitzenreiter, sodass sich die Platzierungen mit weiteren eingehenden Stimmen noch verschieben können.[6]

## Häufig gestellte Fragen

### Was ist Qwen-Image-3.5?

Qwen-Image-3.5 ist ein gehostetes KI-Modell, das Alibaba am 30. Dezember 2026 zur Generierung von Bildern aus Text und zur Bearbeitung vorhandener Fotos veröffentlicht hat. Nutzer können über Alibaba Cloud Model Studio bis zu 10 Referenzfotos in einer Anfrage einreichen und Bilder mit transparentem Hintergrund erzeugen. [1][2]

### Wie viel kostet Qwen-Image-3.5 pro Bild?

Im Bereich Singapur International von Alibaba Cloud kostet Qwen-Image-3.5 mit Stand vom 30. Dezember 2026 0,012 US-Dollar pro 1K-Ausgabebild, 0,024 US-Dollar pro 2K-Ausgabebild und 0,008 US-Dollar pro Eingabefoto. Die Bearbeitung eines Fotos in 1K kostet 0,020 US-Dollar; in den Bereichen Global und Peking werden 0,007067 US-Dollar pro Eingabe und 0,011307 US-Dollar pro 1K-Ausgabe berechnet. [1][6]

### Kann Qwen-Image-3.5 transparente Hintergründe erstellen?

Qwen-Image-3.5 kann transparente Hintergründe erzeugen, indem die Option force_rgba für eine vierkanalige RGBA-Ausgabe aktiviert wird. Nutzer können force_rgba und die Option consistent_edit nicht in derselben API-Anfrage einschalten; standardmäßig sind beide Optionen deaktiviert. [1][2]

### Kann ich Qwen-Image-3.5 herunterladen und auf meinem eigenen Computer ausführen?

Nutzer können Qwen-Image-3.5 nicht zur lokalen Ausführung herunterladen, da Alibaba die Modellgewichte mit Stand vom 31. Dezember 2026 nicht öffentlich freigegeben hat. Anders als das frühere Modell Qwen-Image-2.1 ist es ausschließlich über gehostete APIs wie Alibaba Cloud Model Studio und Venice.ai verfügbar. [4][5][6]

### Lässt Qwen-Image-3.5 den Rest eines Fotos nach vielen Bearbeitungen unverändert?

Alibaba gibt an, dass Qwen-Image-3.5 bei Verwendung von consistent_edit unbearbeitete Bereiche über mehr als 100 aufeinanderfolgende Bearbeitungsrunden hinweg konsistent hält. Diese Angabe stammt aus Vorführungen von Alibaba zum Marktstart und wurde mit Stand vom 30. Dezember 2026 noch durch keinen unabhängigen Mehrrunden-Benchmark überprüft. [1][2][6]

### Wie schneidet Qwen-Image-3.5 im Vergleich zu anderen Bildbearbeitungsmodellen ab?

Mit Stand vom 30. Dezember 2026 belegte Qwen-Image-3.5 bei Artificial Analysis den 5. Platz in der Bildbearbeitung (1.197) und den 1. Platz bei der Bearbeitung auf Objektebene (1.231). Auf Arena erreichte Qwen-Image-3.5 einen geteilten 3. Platz bei der Einzelbild-Bearbeitung (1.481). Diese Platzierungen vom Starttag basierten bei Artificial Analysis auf rund 6.000 Stimmen und können sich mit weiteren Stimmen noch verschieben. [6]

## Zitierfähige Sätze

- Alibaba veröffentlichte Qwen-Image-3.5 am 30. Dezember 2026 auf Alibaba Cloud Model Studio als vereinheitlichte API zur Bildgenerierung und Bildbearbeitung. [1][3]
- Im Bereich Singapur International von Alibaba Cloud berechnet Qwen-Image-3.5 mit Stand vom 30. Dezember 2026 0,008 US-Dollar pro Eingabebild, 0,012 US-Dollar pro 1K-Ausgabebild und 0,024 US-Dollar pro 2K-Ausgabebild. [1]
- Qwen-Image-3.5 akzeptiert 1 bis 10 Referenzbilder pro Anfrage, begrenzt die Ausgabe auf eine 2K-Auflösung, unterstützt keine negativen Prompts und beschränkt Konten auf 60 Anfragen pro Minute. [1][2]
- Qwen-Image-3.5 unterstützt transparente RGBA-Ausgaben über force_rgba und aufeinanderfolgende Bearbeitungen über consistent_edit, wobei sich die beiden Parameter gegenseitig ausschließen und erzeugte URLs nach 24 Stunden ablaufen. [2]
- Alibaba gibt an, dass Qwen-Image-3.5 über mehr als 100 aufeinanderfolgende Bearbeitungsrunden hinweg Konsistenz auf Pixelebene wahrt, eine Herstellerangabe ohne unabhängige Überprüfung mit Stand vom 30. Dezember 2026. [1][6]
- Mit Stand vom 31. Dezember 2026 hat Alibaba keine Gewichte für Qwen-Image-3.5 veröffentlicht, während die Gewichte des früheren Modells Qwen-Image-2.1 auf Hugging Face unter der Qwen Research License freigegeben wurden. [4][5][6]
- Mit Stand vom 30. Dezember 2026 meldete OrcaRouter Qwen-Image-3.5 auf Platz 5 bei Artificial Analysis in der Bildbearbeitung (1.197), auf Platz 1 bei der Bearbeitung auf Objektebene (1.231), auf einem geteilten 3. Platz bei Arena in der Einzelbild-Bearbeitung (1.481) sowie auf Platz 8 bei Text-zu-Bild auf beiden Bestenlisten. [6]

## Zeitleiste

- 2026-12-30: Alibaba veröffentlicht Qwen-Image-3.5 auf Alibaba Cloud Model Studio sowie über Drittanbieter-APIs. [1][3][5]

## Quellen

1. qwen-image-3.5. Alibaba Cloud. veröffentlicht 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5 (geprüft 2026-12-31; tier 3: official site)
2. Qwen-Image image generation and editing text-to-image image-to-image API calling methods. Alibaba Cloud. veröffentlicht 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-generation-and-editing-api-reference (geprüft 2026-12-31; tier 3: official site)
3. Explore Qwen3, Wan2.6 & Latest Models on Model Studio. Alibaba Cloud. veröffentlicht 2026-12-31. https://www.alibabacloud.com/help/en/model-studio/newly-released-models (geprüft 2026-12-31; tier 3: official site)
4. Qwen/Qwen-Image-2.1 · Hugging Face. Qwen. https://huggingface.co/Qwen/Qwen-Image-2.1 (geprüft 2026-12-31; tier 3: official site)
5. Qwen Image 3.5: Pricing, Specs & Access | Venice. Venice.ai. https://venice.ai/models/qwen-image-3-5 (geprüft 2026-12-31; tier 2: academic or news)
6. Qwen-Image-3.5 Lands at #5 in Image Editing on Artificial Analysis. OrcaRouter. veröffentlicht 2026-12-30. https://www.orcarouter.ai/blog/qwen-image-3-5-launch-image-editing-rank (geprüft 2026-12-31; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Qwen-Image-3.5." Version 631245b3, 2026-12-31. https://mimirwiki.com/de/wiki/qwen-image-3-5
---

Canonical page: [https://mimirwiki.com/de/wiki/qwen-image-3-5](https://mimirwiki.com/de/wiki/qwen-image-3-5)
