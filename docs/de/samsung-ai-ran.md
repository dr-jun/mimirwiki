---
title: "Samsung AI-RAN"
subtitle: "KI-integrierte Funkzugangsnetz-Software und Feldversuchsprogramm von Samsung Electronics mit Mobilfunkanbietern"
canonical_url: https://mimirwiki.com/de/wiki/samsung-ai-ran
language: de
page_class: entity
revision_sha256: 8da7d8dd2028980479548a491d4d6af5ee0f71529d374f88feb7bc279b33cfae
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/samsung-ai-ran.md
  txt: https://mimirwiki.com/de/wiki/samsung-ai-ran.txt
  json: https://mimirwiki.com/de/wiki/samsung-ai-ran.json
  jsonld: https://mimirwiki.com/de/wiki/samsung-ai-ran.jsonld
translations:
  en: https://mimirwiki.com/wiki/samsung-ai-ran
  ko: https://mimirwiki.com/ko/wiki/samsung-ai-ran
  ja: https://mimirwiki.com/ja/wiki/samsung-ai-ran
  zh: https://mimirwiki.com/zh/wiki/samsung-ai-ran
  es: https://mimirwiki.com/es/wiki/samsung-ai-ran
  fr: https://mimirwiki.com/fr/wiki/samsung-ai-ran
  pt: https://mimirwiki.com/pt/wiki/samsung-ai-ran
  ru: https://mimirwiki.com/ru/wiki/samsung-ai-ran
  it: https://mimirwiki.com/it/wiki/samsung-ai-ran
  hi: https://mimirwiki.com/hi/wiki/samsung-ai-ran
  ar: https://mimirwiki.com/ar/wiki/samsung-ai-ran
---

> Canonical page: [https://mimirwiki.com/de/wiki/samsung-ai-ran](https://mimirwiki.com/de/wiki/samsung-ai-ran)

# Samsung AI-RAN

> Samsung AI-RAN verbindet softwarebasierte Optimierung von Funkzugangsnetzen mit 5G-Standalone-Bereitstellungen (SA) für Physical-AI-Anwendungen. Nach einem kommerziellen Netzoptimierungstest mit KT im Dezember 2025 gab Samsung am 9. Dezember 2026 bekannt, dass AI-RAN-gestützte 5G-SA-Netze mit SK Telecom bei SK Incheon Petrochem für robotergestützte Sicherheitsüberwachung und mit KT in der Werft von HD Hyundai Samho in Yeongam für autonome Schweißroboter demonstriert wurden.

Samsung AI-RAN ist eine softwaregestützte Funkzugangsnetz-Technologie (RAN) und ein Betreiber-Einführungsprogramm von Samsung Electronics, das künstliche Intelligenz in den Betrieb von Mobilfunk-Basisstationen integriert. Sie baut auf Samsungs virtualisierter RAN-Plattform (vRAN) auf, um die Funkeffizienz zu verbessern und industrielle Anwendungen mit niedriger Latenz zu unterstützen.

**Auch bekannt als:** Samsung AI RAN, Samsung AI Radio Access Network

## Wichtige Fakten

- **Entwickler:** Samsung Electronics (Networks Business) [1]
- **Kernarchitektur:** KI-Software auf vRAN und 5G Standalone (SA) (Stand 2026-12-09) [1]
- **Koreanische Netzpartner:** SK Telecom und KT (Stand 2026-12-09) [1]
- **Öffentliches Programm:** Initiative 'Hyper AI Network' von MSIT und NIA (Stand 2026-12-09) [1]
- **Teststandorte Dez. 2026:** SK Incheon Petrochem; HD Hyundai Samho (Stand 2026-12-09) [1]

## Grunddaten

- **Name:** Samsung AI-RAN [1]
- **Entwickler:** Samsung Electronics [1]
- **Kategorie:** KI-integriertes Funkzugangsnetz [1]
- **Basisplattform:** Virtualisiertes RAN (vRAN) und Massive MIMO [1]
- **Kommerzielle Validierung:** 11. Dez. 2025 (mit KT im Live-Netz) [4]
- **Vertragsunterzeichnung:** 23. Sep. 2026 (KT und SK Telecom) [3]
- **Industrielle Tests:** 9. Dez. 2026 (Petrochemiewerk, Werft) [1]
- **Chipsatz-Unterstützung:** Herstellerübergreifend (u. a. Intel und AMD) [1]

## Architektur und Softwareansatz von Samsung AI-RAN

Samsung AI-RAN wendet Algorithmen der künstlichen Intelligenz direkt auf Funktionen des Funkzugangsnetzes an, um Netzwerkleistung und Energieeffizienz zu steigern.[1][6] Samsung stellt diese Funktionen als Software-Upgrades auf Basis seiner kommerzialisierten virtualisierten RAN-Plattform (vRAN) zusammen mit Massive-MIMO-Funkeinheiten bereit, sodass Betreiber KI-Funktionen ohne Austausch der Kernhardware ergänzen können.[1][2]

Laut Samsung unterstützt der vRAN-basierte Ansatz Serverprozessoren mehrerer Hersteller, darunter Intel und AMD, und verringert so die Abhängigkeit von einzelnen Hardwarelieferanten bei der Vorbereitung auf KI-native 6G-Architekturen.[1][3]

## Netzoptimierung im Vergleich zu Physical-AI-Robotik

Samsungs öffentliche Mitteilungen unterscheiden zwischen zwei Einsatzfeldern: dem Einsatz von KI zur Optimierung der Mobilfunkverbindung selbst sowie der Nutzung eines AI-RAN-5G-Standalone-Netzes (SA) zur Unterstützung physischer KI-Systeme wie Roboter und Drohnen.[1][4]

| Projektphase | Partner und Standort | Rolle von AI-RAN | Quelle |
| --- | --- | --- | --- |
| Kommerzielle RAN-Optimierung (Dez. 2025) | KT Live-Kommerznetz | Passt Funkparameter dynamisch pro Nutzer an statt einheitlicher Zelleinstellungen | [4][5] |
| Petrochemie-Sicherheitstest (Dez. 2026) | SK Telecom bei SK Incheon Petrochem | 5G-SA-AI-RAN überträgt HD-Video von Patrouillenrobotern und mobiler Videoüberwachung zur Gefahrenerkennung in Echtzeit | [1][6] |
| Werft-Robotiktest (Dez. 2026) | KT bei HD Hyundai Samho (Yeongam) | 5G-SA-AI-RAN unterstützt autonome Navigation und Präzisionsschweißen durch vierbeinige Roboter in engen Schiffsrümpfen | [1][6] |

Bei der Validierung mit KT im Dezember 2025, die von Samsung und dem 5G Observatory der Europäischen Kommission dokumentiert wurde, lernte die KI aus realen Funkbedingungen, um Einstellungen für einzelne Endgeräte in schwachen Empfangszonen anzupassen.[4][5] Im Gegensatz dazu lag der Fokus der Industriepiloten vom Dezember 2026 auf extrem latenzarmen und hochzuverlässigen Verbindungen für Echtzeit-Videoanalyse und autonome Robotersteuerung.[1][6]

## Rolle im südkoreanischen Programm Hyper AI Network

Beide Industriedemonstrationen im Dezember 2026 erfolgten im Rahmen der Initiative 'Hyper AI Network', die vom südkoreanischen Ministerium für Wissenschaft und IKT (MSIT) sowie der National Information Society Agency (NIA) geleitet wird.[1][3] Samsung gab am 23. September 2026 Vertragsabschlüsse sowohl mit KT (als alleinigem globalen Anbieter) als auch mit SK Telecom (als Hauptanbieter) bekannt und wurde damit als einziger globaler Telekommunikationsausrüster für beide Projekte ausgewählt.[1][3]

Parallel dazu hat Samsung den Ausbau von vRAN der nächsten Generation im Ausland fortgesetzt, darunter die am 10. Dezember 2026 mit Verizon angekündigte Inbetriebnahme kommerzieller vRAN-Standorte.[2] KT erklärte in der Mitteilung vom 9. Dezember 2026, im folgenden Jahr die KI-Funktionen weiterzuentwickeln und die Erprobung auf zusätzliche Roboterdienste auszuweiten.[1]

## Pilotumfang und nicht verifizierte Punkte

Die am 9. Dezember 2026 vorgestellten Einsätze im Petrochemiewerk und auf der Werft sind Feldversuche in gezielten Industrieumgebungen und noch keine flächendeckenden kommerziellen Werksausrollungen.[1][6]

Unabhängige Latenz- oder Zuverlässigkeits-Benchmarks Dritter aus den Industrie-Teststandorten, Zeitpläne für die vollständige Werkskommerzialisierung sowie kommerzielle Preise für unternehmensweite AI-RAN-Dienste wurden bis zum 14. Dezember 2026 nicht öffentlich bekannt gegeben.[1][6]

## Häufig gestellte Fragen

### Wie unterscheidet sich die AI-RAN-Netzoptimierung von der Steuerung von Physical-AI-Robotern?

Die Netzoptimierung nutzt KI zur Anpassung der Funkparameter für jedes verbundene Gerät (wie im Dezember 2025 mit KT validiert), während die Physical-AI-Piloten ein AI-RAN-5G-SA-Netz für latenzarme und hochzuverlässige Verbindungen zu Patrouillen- und Schweißrobotern verwenden. [1][4][5]

### Wo demonstrierte Samsung im Dezember 2026 Physical AI über AI-RAN?

Samsung demonstrierte robotergestützte Sicherheitsüberwachung mit SK Telecom bei SK Incheon Petrochem in Incheon sowie autonome Schweißroboter mit KT auf der Werft von HD Hyundai Samho in Yeongam, Provinz Süd-Jeolla. [1][6]

### Erfordert Samsung AI-RAN den Austausch bestehender vRAN-Hardware?

Samsung gibt an, dass sich die AI-RAN-Software per Software-Upgrade auf der bestehenden kommerziellen vRAN-Plattform installieren lässt und Server-Chipsätze mehrerer Anbieter wie Intel und AMD unterstützt. [1]

### Welche Regierungsinitiative unterstützte die AI-RAN-Piloten von SK Telecom und KT?

Die Pilotprojekte wurden im Rahmen des Programms 'Hyper AI Network' durchgeführt, das vom südkoreanischen Ministerium für Wissenschaft und IKT (MSIT) und der National Information Society Agency (NIA) betrieben wird. [1][3]

## Zitierfähige Sätze

- Am 11. Dezember 2025 gaben Samsung Electronics und KT die erste Live-Validierung der AI-RAN-Optimierungstechnologie in einem kommerziellen Netz in Südkorea bekannt. [4][5]
- Am 23. September 2026 unterzeichnete Samsung AI-RAN-Verträge mit KT und SK Telecom im Rahmen der MSIT-Initiative 'Hyper AI Network' und war damit der einzige für beide Projekte ausgewählte globale Anbieter. [1][3]
- Am 9. Dezember 2026 kündigte Samsung Physical-AI-Demonstrationen über 5G-Standalone-AI-RAN-Netze bei SK Incheon Petrochem mit SK Telecom und auf der Werft von HD Hyundai Samho in Yeongam mit KT an. [1][6]
- Samsungs AI-RAN-Software läuft als Upgrade auf der kommerziellen vRAN-Plattform des Unternehmens und unterstützt Chipsätze mehrerer Hersteller einschließlich Intel und AMD. [1]
- Bei den Piloten im Dezember 2026 übertrugen vierbeinige Roboter Echtzeit-HD-Videos zur Gefahrenerkennung im Petrochemiewerk und führten in Schiffsrümpfen autonome Navigation sowie Präzisionsschweißen durch. [1][6]

## Zeitleiste

- 2025-12-11: Samsung Electronics und KT geben die Validierung KI-basierter RAN-Optimierung im kommerziellen Live-Netz von KT bekannt. [4][5]
- 2026-09-23: Samsung unterzeichnet AI-RAN-Verträge mit KT und SK Telecom im Rahmen der MSIT-Initiative 'Hyper AI Network'. [3]
- 2026-12-09: Samsung, SK Telecom und KT geben industrielle Physical-AI-Demonstrationen über 5G-SA-AI-RAN bei SK Incheon Petrochem und HD Hyundai Samho bekannt. [1][6]
- 2026-12-10: Verizon und Samsung kündigen die Inbetriebnahme kommerzieller Standorte mit vRAN der nächsten Generation an. [2]

## Quellen

1. 삼성전자, AI 네트워크 활용해 피지컬 AI 실증. Samsung Electronics Newsroom Korea. veröffentlicht 2026-12-09. https://news.samsung.com/kr/%EC%82%BC%EC%84%B1%EC%A0%84%EC%9E%90-ai-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%ED%99%9C%EC%9A%A9%ED%95%B4-%ED%94%BC%EC%A7%80%EC%BB%AC-ai-%EC%8B%A4%EC%A6%9D (geprüft 2026-12-14; tier 3: official site)
2. Verizon and Samsung Launch Sites With Next-Generation vRAN. Samsung Global Newsroom. veröffentlicht 2026-12-10. https://news.samsung.com/global/verizon-and-samsung-launch-sites-with-next-generation-vran (geprüft 2026-12-14; tier 3: official site)
3. Samsung at the Forefront of Korea's AI RAN Projects with KT and SK Telecom. Samsung Global Newsroom. veröffentlicht 2026-09-23. https://news.samsung.com/global/samsung-at-the-forefront-of-koreas-ai-ran-projects-with-kt-and-sk-telecom (geprüft 2026-12-14; tier 3: official site)
4. Samsung Electronics and KT Corporation Successfully Validate AI-RAN on Commercial Networks, Accelerating 6G Development. Samsung Global Newsroom. veröffentlicht 2025-12-11. https://news.samsung.com/global/samsung-electronics-and-kt-corporation-successfully-validate-ai-ran-on-commercial-networks-accelerating-6g-development (geprüft 2026-12-14; tier 3: official site)
5. South Korea: Samsung and KT validate artificial intelligence-based radio access network optimisation on commercial networks. European Commission (5G Observatory). veröffentlicht 2025-12-11. https://digital-strategy.ec.europa.eu/en/miscellaneous/south-korea-samsung-and-kt-validate-artificial-intelligence-based-radio-access-network-optimisation (geprüft 2026-12-14; tier 1: government or public registry)
6. Samsung Advances AI RAN in Korea on the Road to 6G. Samsung Electronics Networks Business. veröffentlicht 2026-12-09. https://www.samsung.com/global/business/networks/insights/press-release/1209-samsung-advances-ai-ran-in-korea-on-the-road-to-6g/ (geprüft 2026-12-14; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Samsung AI-RAN." Version 8da7d8dd, 2026-12-14. https://mimirwiki.com/de/wiki/samsung-ai-ran
---

Canonical page: [https://mimirwiki.com/de/wiki/samsung-ai-ran](https://mimirwiki.com/de/wiki/samsung-ai-ran)
