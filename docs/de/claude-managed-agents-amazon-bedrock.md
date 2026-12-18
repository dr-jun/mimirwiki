---
title: "Claude Managed Agents für Amazon Bedrock"
subtitle: "Amazon Bedrock Vorschau-Dienst zur Verwaltung von Claude-Agentenschleifen, Sitzungen und der Tool-Ausführung im Kundenkonto"
canonical_url: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
language: de
page_class: entity
revision_sha256: d6eab9ab1e9ad1805a2363022eab7147114c811a4648d698e3f81400e59031c0
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
  ko: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
  ja: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
  zh: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
  es: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
  fr: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
  pt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
  ru: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
  it: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
  hi: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
  ar: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock)

# Claude Managed Agents für Amazon Bedrock

> Am 1. Dezember 2026 als Vorschau angekündigt und am 11. Dezember von AWS detailliert vorgestellt, betreibt Claude Managed Agents für Amazon Bedrock ein auf Claude abgestimmtes Agenten-Harness und den Sitzungslebenszyklus in 14 AWS-Regionen in Nordamerika, Südamerika, Europa und dem asiatisch-pazifischen Raum. Während Amazon Bedrock Durchläufe, Wiederholungsversuche, Speichermedien und Ereignisströme orchestriert, werden integrierte Tools wie Bash- und Datei-Tools in einem Tool-Runner im AWS-Konto des Kunden (über die AgentCore Runtime oder selbst gehostet) unter Verwendung von IAM-Rollen, Amazon S3 und AgentCore Gateways ausgeführt.

Claude Managed Agents für Amazon Bedrock ist ein öffentlicher Vorschau-Dienst (Public Preview) von Amazon Web Services (AWS) und Anthropic, der die Agentenschleife, Sitzungen, Ereignisse und Modellaufrufe für autonome Agenten auf Claude-Basis innerhalb von Amazon Bedrock verwaltet, während integrierte Tools in einem vom Kunden kontrollierten Tool-Runner ausgeführt werden.

**Auch bekannt als:** Claude Managed Agents auf Bedrock, Bedrock Claude Managed Agents

## Wichtige Fakten

- **Anbieter:** Amazon Web Services (AWS) und Anthropic [1]
- **Vorschau-Start:** 1. Dezember 2026 (öffentliche Vorschau) [1]
- **Unterstützte Regionen:** 14 AWS-Regionen auf 4 Kontinenten (Stand 2026-12-12) [5]
- **Tool-Ausführung:** AgentCore Runtime oder selbst gehosteter Runner [7]
- **Release-Status:** Öffentliche Vorschau (GA-Datum noch nicht bekannt gegeben) (Stand 2026-12-12) [5]

## Grunddaten

- **Dienstname:** Claude Managed Agents für Amazon Bedrock [1]
- **Plattform:** Amazon Bedrock (AWS) [1]
- **Modellpartner:** Anthropic (Claude) [3]
- **Vorschau angekündigt:** 1. Dezember 2026 [1]
- **Regionale Abdeckung:** 14 AWS-Regionen (Vorschau) [5]
- **Sitzungsstatus:** idle (inaktiv), running (wird ausgeführt), terminated (beendet) [6]

## Architektur und Ausführungsmodell

AWS kündigte Claude Managed Agents für Amazon Bedrock am 1. Dezember 2026 als öffentliche Vorschau an, gefolgt von einer Anthropic-Produktübersicht am 2. Dezember und einem technischen Architektur-Blogbeitrag von AWS am 11. Dezember.[1][2][3] Der Dienst stellt kombinierbare APIs und ein speziell für Claude-Modelle abgestimmtes Agenten-Harness bereit, das Tool-Aufrufe, Kontextverarbeitung, Wiederholungsversuche, Koordinator-Subagenten-Aufrufe und persistente Speicher innerhalb der AWS-Infrastruktur verwaltet.[3][4][5]

Im Bedrock-Bereitstellungsmodell führt Amazon Bedrock die Agentenschleife und Modellaufrufe aus, wohingegen integrierte Tools wie Bash- und Datei-Tools in einem Tool-Runner im eigenen AWS-Konto des Kunden ausgeführt werden.[7] Kunden können den Tool-Runner als Container pro Sitzung in der Amazon Bedrock AgentCore Runtime (unterstützt von einem Amazon-ECR-Repository namens cma-tool-runner) bereitstellen oder einen selbst gehosteten Tool-Runner auf ihren eigenen Maschinen verbinden.[5][7] Erforderliche IAM-Ressourcen umfassen ClaudeManagedAgentsSessionRole, CmaToolRunnerRuntimeRole (oder CmaSelfHostedToolRunnerRole) sowie eine ClaudeManagedAgentsCaller-Richtlinie.[7]

## Sitzungen, Ereignisse und regionale Verfügbarkeit

Jede Sitzung repräsentiert eine Unterhaltung mit einem Agenten, die den Status über mehrere Durchläufe hinweg beibehält, bis sie archiviert oder gelöscht wird.[6] Eine Sitzung wechselt zwischen drei Zuständen: idle (wartet auf Benutzereingabe, Genehmigung von Tool-Aufrufen oder Ergebnisse benutzerdefinierter Tools), running (führt aktiv einen Durchlauf oder ein integriertes Tool aus) und terminated (durch Archivierung oder Fehler beendet, akzeptiert keine weiteren Ereignisse).[6] Wenn ein Durchlauf endet, meldet ein session.status_idle-Ereignis den stop_reason.type als end_turn, requires_action oder retries_exhausted, wobei Modellverweigerungen in stop_details angezeigt werden.[6]

Während der Vorschau ist Claude Managed Agents für Amazon Bedrock in 14 AWS-Regionen verfügbar: USA Ost (Nord-Virginia), USA Ost (Ohio), USA West (Oregon), Kanada (Zentral), Südamerika (São Paulo), Europa (Frankfurt), Europa (Irland), Europa (London), Europa (Stockholm), Asien-Pazifik (Mumbai), Asien-Pazifik (Seoul), Asien-Pazifik (Singapur), Asien-Pazifik (Sydney) und Asien-Pazifik (Tokio).[5]

## Vorschaugrenzen und unbestätigte Elemente

Die AWS-Dokumentation definiert im Vergleich zur eigenständigen API von Anthropic mehrere Vorschaugrenzen.[5] Modelle müssen über ihre Amazon-Bedrock-Inferenzprofil-ID angegeben werden (zum Beispiel us.anthropic.claude-sonnet-5-5), reine Claude-Modellnamen werden abgelehnt, und inference_geo kann nicht direkt festgelegt werden.[5] Die integrierten Tools web_fetch und web_search sind nicht verfügbar (die Websuche wird stattdessen über ein AgentCore Gateway geleitet), MCP-Server müssen über AgentCore Gateways angebunden werden, und es gibt keine Environments-API, Anthropic-Skills-API, Files-API oder Vaults-API; Kunden binden Amazon-S3-Ordner/-Dateien in der Runtime ein und rufen kurzlebige Anmeldeinformationen von AWS Secrets Manager ab.[5]

Innerhalb eines Projekts gibt es keine integrierte Isolierung pro Benutzer über IAM-Berechtigungen für das Projekt hinaus, und die JWT-Endbenutzeridentität (im Auftrag von) ist auf eine private Vorschau beschränkt.[5] Stand 12. Dezember 2026 sind ein Datum für die allgemeine Verfügbarkeit (GA), Preisänderungen nach der Vorschau oder SLA-Änderungen sowie unabhängige Benchmarks im Produktionsmaßstab noch nicht bestätigt.[1][5]

## Kontovoraussetzungen und IAM-Rollen

AWS stellt Konsolen-Workflows und eine AWS-CloudFormation-Vorlage zur Bereitstellung der IAM- und Laufzeitvoraussetzungen in einem Kundenkonto zur Verfügung.[7] Die verwaltete Tool-Ausführung nutzt die ClaudeManagedAgentsSessionRole (die vom Dienst als execution_identity des Agenten angenommen wird), die CmaToolRunnerRuntimeRole für den AgentCore-Container, ein Amazon-ECR-Repository namens cma-tool-runner, eine AgentCore Runtime namens cma_tool_runner sowie die ClaudeManagedAgentsCaller-Richtlinie.[7]

Kunden, die Tools ausschließlich auf ihren eigenen Maschinen ausführen, können das ECR-Repository und die AgentCore Runtime weglassen und stattdessen die CmaSelfHostedToolRunnerRole zusammen mit der Sitzungsrolle und der Aufrufer-Richtlinie bereitstellen, während die Aufrufer-Richtlinie bedrock:CreateAnthropicSessionConnection explizit verweigert, damit Anwendungsaufrufer keinen Tool-Runner direkt anbinden können.[7]

## Häufig gestellte Fragen

### Was verwaltet Claude Managed Agents für Amazon Bedrock?

Amazon Bedrock verwaltet die auf Claude abgestimmte Agentenschleife, Sitzungen, Ereignisse, Wiederholungsversuche, Speichermedien und Modellaufrufe, während integrierte Tools wie Bash- und Datei-Tools in einem Tool-Runner innerhalb des AWS-Kontos des Kunden oder auf einer selbst gehosteten Maschine ausgeführt werden. [3][4][7]

### Welche AWS-Regionen unterstützen die Vorschau?

Die Vorschau ist in 14 AWS-Regionen verfügbar: Nord-Virginia, Ohio, Oregon, Kanada (Zentral), São Paulo, Frankfurt, Irland, London, Stockholm, Mumbai, Seoul, Singapur, Sydney und Tokio. [5]

### Welches sind die wichtigsten Vorschaueinschränkungen im Vergleich zu eigenständigen Anthropic-APIs?

Modelle müssen Bedrock-Inferenzprofil-IDs verwenden, integrierte web_fetch- und web_search-Funktionen sind nicht verfügbar (verwenden Sie stattdessen das AgentCore Gateway), MCP-Server erfordern AgentCore Gateways, und für Dateien/Anmeldeinformationen werden Amazon S3 und AWS Secrets Manager anstelle von Anthropic-Dateien- oder Vaults-APIs verwendet. [5]

### Wie meldet eine Sitzung ihren Ausführungsstatus?

Sitzungen durchlaufen die Zustände idle, running und terminated; wenn ein Durchlauf stoppt, meldet das Ereignis session.status_idle den stop_reason.type als end_turn, requires_action oder retries_exhausted. [6]

## Zitierfähige Sätze

- AWS kündigte Claude Managed Agents für Amazon Bedrock am 1. Dezember 2026 in einer öffentlichen Vorschau an und veröffentlichte am 11. Dezember 2026 eine Übersicht zur technischen Architektur. [1][2][3]
- Die Vorschau ist in 14 AWS-Regionen in Nordamerika, Südamerika, Europa und im asiatisch-pazifischen Raum verfügbar, einschließlich Asien-Pazifik (Seoul). [5]
- Amazon Bedrock führt die Agentenschleife und Modellaufrufe aus, während integrierte Tools in einem Tool-Runner im Kundenkonto auf der AgentCore Runtime oder auf selbst gehosteten Maschinen unter IAM-Rollen laufen. [4][5][7]
- Vorschau-Einschränkungen erfordern Bedrock-Inferenzprofil-IDs, leiten MCP- und Websuchen über AgentCore Gateways um, ersetzen Anthropic-Dateien- und Vaults-APIs durch Amazon S3 und AWS Secrets Manager und beschränken die JWT-Identität auf eine private Vorschau. [5]

## Zeitleiste

- 2026-12-01: AWS kündigt die öffentliche Vorschau von Claude Managed Agents für Amazon Bedrock an. [1]
- 2026-12-02: Anthropic veröffentlicht seine Produktübersicht zu Claude Managed Agents für Amazon Bedrock zusammen mit der Claude Platform auf AWS. [3]
- 2026-12-11: AWS veröffentlicht einen detaillierten Blogbeitrag zum maschinellen Lernen, der die Vorschau-Architektur, Sitzungen und den Tool-Runner im Kundenkonto beschreibt. [2]

## Quellen

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). veröffentlicht 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (geprüft 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). veröffentlicht 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (geprüft 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). veröffentlicht 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (geprüft 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (geprüft 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (geprüft 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (geprüft 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (geprüft 2026-12-12; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Claude Managed Agents für Amazon Bedrock." Version d6eab9ab, 2026-12-12. https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock)
