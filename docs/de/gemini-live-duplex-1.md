---
title: "Gemini Live Duplex 1"
subtitle: "Googles KI-Modell für audiovisuelle Konversation im Vollduplex-Betrieb"
canonical_url: https://mimirwiki.com/de/wiki/gemini-live-duplex-1
language: de
page_class: entity
revision_sha256: 3642e1c304330bdd0f987aa2c3f99cd99578b43b1cedecbc0a466bda420480ac
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/gemini-live-duplex-1.md
  txt: https://mimirwiki.com/de/wiki/gemini-live-duplex-1.txt
  json: https://mimirwiki.com/de/wiki/gemini-live-duplex-1.json
  jsonld: https://mimirwiki.com/de/wiki/gemini-live-duplex-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-live-duplex-1
  ko: https://mimirwiki.com/ko/wiki/gemini-live-duplex-1
  ja: https://mimirwiki.com/ja/wiki/gemini-live-duplex-1
  zh: https://mimirwiki.com/zh/wiki/gemini-live-duplex-1
  es: https://mimirwiki.com/es/wiki/gemini-live-duplex-1
  fr: https://mimirwiki.com/fr/wiki/gemini-live-duplex-1
  pt: https://mimirwiki.com/pt/wiki/gemini-live-duplex-1
  ru: https://mimirwiki.com/ru/wiki/gemini-live-duplex-1
  it: https://mimirwiki.com/it/wiki/gemini-live-duplex-1
  hi: https://mimirwiki.com/hi/wiki/gemini-live-duplex-1
  ar: https://mimirwiki.com/ar/wiki/gemini-live-duplex-1
---

> Canonical page: [https://mimirwiki.com/de/wiki/gemini-live-duplex-1](https://mimirwiki.com/de/wiki/gemini-live-duplex-1)

# Gemini Live Duplex 1

> Als v1beta-Forschungsvorschau über die Live Interactions API von Google neben Gemini Live 1 veröffentlicht, entfernt Duplex 1 starre Grenzen für den Sprecherwechsel, sodass Nutzer Zwischenrufe tätigen, nahtlos unterbrechen und über Live-Kamera- oder Bildschirm-Feeds mit 1 FPS zusammenarbeiten können. Es ist für Englisch optimiert und wird über kostenlose und kostenpflichtige Tarife von Google AI Studio mit Obergrenzen für gleichzeitige Sitzungen sowie über das AI Gateway von Vercel angeboten. Google warnt vor dem Dauerbetrieb, da kontinuierliches Zuhören Audio- und Videoaufnahmen von unbeteiligten Personen erfassen kann.

Gemini Live Duplex 1 (gemini-live-duplex-1) ist ein von Google am 16. Dezember 2026 angekündigtes KI-Modell für audiovisuelle Konversation im Vollduplex-Betrieb, das gleichzeitig Live-Sprach- und Videoeingaben empfangen sowie auf einem einzigen durchgehenden Zeitstrahl sprechen kann.

**Auch bekannt als:** gemini-live-duplex-1, Google Gemini Live Duplex 1

## Wichtige Fakten

- **Developer:** Google / Google DeepMind [1]
- **Release Date:** December 16, 2026 (v1beta research preview) [1]
- **Core Mode:** Full-duplex live audio and 1 FPS camera/screen input [3]
- **API Access:** Live Interactions API (Google AI Studio) and Vercel AI Gateway [3]
- **Language Focus:** English-optimized research preview [3]

## Grunddaten

- **Entwickler:** Google / Google DeepMind [2]
- **Modell-ID:** gemini-live-duplex-1 [3]
- **Veröffentlichungsdatum:** 16. Dezember 2026 [1]
- **API-Status:** v1beta (Live Interactions API) [3]
- **Modalitäten:** Gleichzeitige Audio- und 1 FPS Live-Kamera-/Bildschirmeingabe sowie Sprachausgabe [3]
- **Drittanbieter-Gateway:** Vercel AI Gateway (hinzugefügt am 16. Dezember 2026) [5]

## Vollduplex-Architektur und Unterscheidung zum Sprecherwechsel

Traditionelle Sprachassistenten arbeiten in einer schleifenbasierten Wechselschicht, bei der der Nutzer zu sprechen aufhört, bevor das Modell verarbeitet und antwortet. Gemini Live Duplex 1 (gemini-live-duplex-1), das von Google am 16. Dezember 2026 zeitgleich mit Gemini Live 1 angekündigt wurde, arbeitet auf einem einzigen durchgehenden Zeitstrahl, der gleichzeitig zuhört, sieht, denkt und spricht.[1][3] Dieses Vollduplex-Design ermöglicht es Nutzern, kurze sprachliche Bestätigungen zu geben (Backchanneling), mitten im Satz zu unterbrechen oder umzulenken (Barge-In) und ohne starre Sprecherwechselgrenzen über Live-Kamera- oder Bildschirm-Feeds mit 1 Bild pro Sekunde (1 FPS) zusammenzuarbeiten.[3][4] Das Vollduplex-Verhalten und die Sprachoptimierung sollten separat vom Begleitmodell Gemini Live 1 überprüft werden.[1][2]

## Entwicklerzugriff und Gateway-Unterstützung

Google stellt Gemini Live Duplex 1 in der Version v1beta über die Live Interactions API und Google AI Studio bereit und unterstützt sowohl kostenlose als auch kostenpflichtige Tarife, vorbehaltlich gestaffelter Limits für gleichzeitige Sitzungen.[3][4] Entwicklerhandbücher dokumentieren WebRTC-Schnellstarts, WebSocket-Stille-Keepalives, UI-Muster für laufende Untertitel (Rolling Captions) sowie Abstimmungsparameter für Backchannel- und Unterbrechungsverhalten.[3][4] Am 16. Dezember 2026 fügte Vercel zudem sowohl Gemini Live 1 als auch Gemini Live Duplex 1 zu seinem AI Gateway hinzu, wobei die Preis- und Funktionsbedingungen je nach Plattformanbieter variieren können.[5][6]

## Dokumentierte Einschränkungen und Datenschutzwarnungen

Die offizielle Modelldokumentation von Google AI Studio hebt ausdrückliche betriebliche Einschränkungen für die v1beta-Vorschau hervor. Entwickler werden davor gewarnt, gemini-live-duplex-1 in Anwendungen einzusetzen, die permanent eingeschaltet sind, da kontinuierliches Zuhören Audio- und Videoaufnahmen von unbeteiligten Dritten erfassen kann, was klare Endnutzerhinweise und gesetzlich vorgeschriebene Einwilligungen erfordert.[3] Die Dokumentation weist zudem darauf hin, dass das Modell für Englisch optimiert ist, Obergrenzen für gleichzeitige Sitzungen erzwingt und Funktionen wie Sprachreplikation oder Sitzungsübergreifende Fortsetzung nicht unterstützt.[3][4]

## Unbestätigte Details zur Roadmap

Da Gemini Live Duplex 1 als eine für Englisch optimierte v1beta-Forschungsvorschau am 16. Dezember 2026 gestartet ist, bleiben unabhängige Qualitätsbewertungen in anderen Sprachen als Englisch, ein Zeitplan für die allgemeine Verfügbarkeit (GA) sowie der Umfang von Migrationen oder Integrationen in bestehende Google-Verbraucherdienste unbestätigt.[1][2][3]

## Häufig gestellte Fragen

### Wie unterscheidet sich Gemini Live Duplex 1 von standardmäßigen, auf Sprecherwechsel basierenden Sprachmodellen?

Anstatt auf strenge Sprecherwechselgrenzen zu warten, hört Gemini Live Duplex 1 zu, sieht, denkt und spricht gleichzeitig auf einem durchgehenden Zeitstrahl, was natürliches Backchanneling und Unterbrechungen mitten im Satz ermöglicht. [1][3][4]

### Wo können Entwickler auf Gemini Live Duplex 1 zugreifen?

Entwickler können auf gemini-live-duplex-1 in der Version v1beta über die Live Interactions API von Google und Google AI Studio (kostenlose und kostenpflichtige Tarife mit Obergrenzen für gleichzeitige Sitzungen) sowie über das AI Gateway von Vercel zugreifen. [3][5][6]

### Warum warnt Google vor dauerhaft eingeschalteten Bereitstellungen von Duplex 1?

Da das Modell kontinuierlich zuhört und Audio- und Videoaufnahmen von unbeteiligten Personen erfassen kann, rät Google vom dauerhaften Betrieb ab und gibt an, dass Entwickler Endnutzer benachrichtigen und die gesetzlich vorgeschriebene Einwilligung einholen müssen. [3]

### Ist Gemini Live Duplex 1 für alle Sprachen optimiert?

Nein. Google beschreibt die v1beta-Forschungsvorschau als für Englisch optimiert, und unabhängige Qualitätsbewertungen für andere Sprachen liegen noch nicht vor. [2][3]

## Zitierfähige Sätze

- Google hat Gemini Live Duplex 1 (gemini-live-duplex-1) am 16. Dezember 2026 neben Gemini Live 1 als vollduplexes, audiovisuelles Konversationsmodell angekündigt. [1][2]
- Gemini Live Duplex 1 verarbeitet Live-Audio- und 1 FPS-Kamera- oder Bildschirm-Feeds auf einem durchgehenden Zeitstrahl, sodass Nutzer ohne strenge Sprecherwechselgrenzen Zwischenrufe tätigen und unterbrechen können. [3][4]
- Google bietet gemini-live-duplex-1 in der Version v1beta über die Live Interactions API in kostenlosen und kostenpflichtigen Tarifen mit Obergrenzen für gleichzeitige Sitzungen an und warnt vor dem Dauerbetrieb. [3]
- Vercel hat am 16. Dezember 2026 sowohl Gemini Live 1 als auch Gemini Live Duplex 1 zu seinem AI Gateway hinzugefügt. [5][6]

## Zeitleiste

- 2026-12-16: Google kündigt Gemini Live Duplex 1 sowie Gemini Live 1 an und veröffentlicht die DeepMind-Modellkarte sowie die Dokumentation für AI Studio v1beta. [1][2][3]
- 2026-12-16: Vercel fügt Gemini Live 1 und Gemini Live Duplex 1 dem Vercel AI Gateway hinzu. [5][6]

## Quellen

1. Gemini Live 1 and Gemini Live Duplex 1. Google. veröffentlicht 2026-12-16. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/ (geprüft 2026-12-17; tier 3: official site)
2. Gemini Live Duplex 1 - Model Card. Google DeepMind. veröffentlicht 2026-12-16. https://deepmind.google/models/model-cards/gemini-live-duplex-1/ (geprüft 2026-12-17; tier 3: official site)
3. Gemini Live Duplex 1 Developer Documentation. Google AI Studio. https://aistudio.google.com/docs/models/gemini-live-duplex-1.md (geprüft 2026-12-17; tier 3: official site)
4. Full-duplex audio and video with Duplex 1. Google AI Studio. https://aistudio.google.com/docs/live-api/duplex.md (geprüft 2026-12-17; tier 3: official site)
5. Gemini Live 1 and Gemini Live Duplex 1 now available on AI Gateway. Vercel. veröffentlicht 2026-12-16. https://vercel.com/changelog/gemini-live-1-and-gemini-live-duplex-1-now-available-on-ai-gateway (geprüft 2026-12-17; tier 2: academic or news)
6. Gemini Live Duplex 1 API, Pricing & Playground. Vercel AI Gateway. veröffentlicht 2026-12-16. https://vercel.com/ai-gateway/models/google/gemini-live-duplex-1 (geprüft 2026-12-17; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Gemini Live Duplex 1." Version 3642e1c3, 2026-12-17. https://mimirwiki.com/de/wiki/gemini-live-duplex-1
---

Canonical page: [https://mimirwiki.com/de/wiki/gemini-live-duplex-1](https://mimirwiki.com/de/wiki/gemini-live-duplex-1)
