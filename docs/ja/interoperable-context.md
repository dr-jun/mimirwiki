---
title: "相互運用可能なコンテキスト（Interoperable Context）"
subtitle: "AIエージェント間でコンテキストを持ち運ぶという構想と、OpenAI、Notion、Microsoft、NVIDIAによる2026年12月の業界イニシアチブ"
canonical_url: https://mimirwiki.com/ja/wiki/interoperable-context
language: ja
page_class: concept
revision_sha256: e6d294cd76f560f931949fd22115bd35b1ede4515ada47c61e2bc513ac129fca
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/interoperable-context.md
  txt: https://mimirwiki.com/ja/wiki/interoperable-context.txt
  json: https://mimirwiki.com/ja/wiki/interoperable-context.json
  jsonld: https://mimirwiki.com/ja/wiki/interoperable-context.jsonld
translations:
  en: https://mimirwiki.com/wiki/interoperable-context
  ko: https://mimirwiki.com/ko/wiki/interoperable-context
  zh: https://mimirwiki.com/zh/wiki/interoperable-context
  es: https://mimirwiki.com/es/wiki/interoperable-context
  de: https://mimirwiki.com/de/wiki/interoperable-context
  fr: https://mimirwiki.com/fr/wiki/interoperable-context
  pt: https://mimirwiki.com/pt/wiki/interoperable-context
  ru: https://mimirwiki.com/ru/wiki/interoperable-context
  it: https://mimirwiki.com/it/wiki/interoperable-context
  hi: https://mimirwiki.com/hi/wiki/interoperable-context
  ar: https://mimirwiki.com/ar/wiki/interoperable-context
---

> Canonical page: [https://mimirwiki.com/ja/wiki/interoperable-context](https://mimirwiki.com/ja/wiki/interoperable-context)

# 相互運用可能なコンテキスト（Interoperable Context）

> Interoperable Contextは、知識ベース、指示、スキル、文書を異なるAIエージェント間で共有できるようにする考え方であり、OpenAI、Notion、Microsoft、NVIDIAが2026年12月7日に発表した業界イニシアチブでもある。MCP、AGENTS.md、Agent Skills、Agent Pluginsを基盤とし、会話履歴、個人のメモリ、独自のシステム情報は非公開のままにできるとしている。

相互運用可能なコンテキスト（Interoperable Context）とは、共通の形式やプロトコルを通じて、異なるAIエージェントやツールが、共有の知識ベース、指示、スキル、プラグイン、成果物を再利用できるようにする考え方である。2026年12月7日、OpenAI、Notion、Microsoft、NVIDIAは、既存の標準を拡張し、コンテキストに関する新たな共通標準を策定する方針を示した共同公開書簡を発表した。

**別名:** 相互運用可能なコンテキスト・イニシアチブ（Interoperable Context Initiative）, AIエージェント間のコンテキストの可搬性

## 主要な事実

- **共同書簡の公開日:** 2026-12-07 [1]
- **当初の参加企業:** OpenAI、Notion、Microsoft、NVIDIA [1]
- **書簡で挙げられた既存の標準:** MCP、AGENTS.md、Agent Skills、Agent Plugins [1]
- **非公開にできる情報:** 会話ログ、メモリ、独自の内部情報 [1]

## ファクトシート

- **構想・イニシアチブ:** 相互運用可能なコンテキスト（Interoperable Context） [1]
- **公開書簡の更新日:** 2026-12-07 [1]
- **参加企業:** OpenAI、Notion、Microsoft、NVIDIA [1]
- **移行・再利用できるコンテキストの例:** 知識ベース、指示、スキル、プラグイン、文書 [1]
- **既存の基盤:** MCP、AGENTS.md、Agent Skills、Agent Plugins [1]
- **別個のエージェント向けプロトコル:** A2A（エージェント間通信） [4]
- **公式書簡のURL:** interoperable-context.org/letter [1]

## Interoperable Contextの構想と2026年12月の共同書簡

Interoperable Contextは、共通の形式やプロトコルを使い、利用者や組織のコンテキストを複数のAIエージェントで利用できるようにする構想である。これにより、利用者はワークフローを作り直さずにツールを切り替えたり、組み合わせたりできる。[1] 2026年12月7日、OpenAI、Notion、Microsoft、NVIDIAは、interoperable-context.orgで共同書簡を公開した。書簡では、コンテキストに関する既存の標準を採用・拡張し、必要に応じて新たな標準を共同で策定するとともに、業界の他の関係者にも参加を呼びかける方針を示した。[1]

書簡は、エージェントが個人や組織の業務における主要なインターフェースになるにつれ、チームや個人が、自ら管理する共通のコンテキストをさまざまなエージェントと組み合わせて使えるようにすべきだと論じている。そうすれば、新しい製品を使うたびに指示、スキル、文書を作り直す必要がなくなる。[1]

## Interoperable Contextで再利用できる成果物とプライバシーの範囲

Interoperable Contextの共同書簡は、エージェント間で持ち運べるコンテキストの具体例として、複数のエージェントで共有する単一の知識ベース、一か所で管理して再利用できるプラグイン、スキル、ワークフローの指示、およびあるエージェントが作成し、別のエージェントが利用する文書や成果物を挙げている。[1]

書簡はまた、すべてのデータを相互運用可能にする必要はないと述べ、プライバシーの範囲を明示している。[1] 会話履歴、個人のメモリ、パーソナライズ情報、エージェントの内部状態について、利用者やホストプラットフォームが、ホスト環境内で非公開に保たれることを期待するのは合理的である。また、モデル提供者には、独自のモデルやシステムに関する情報を保護する必要が生じる場合がある。[1]

## Interoperable Contextと既存のエージェント標準

Interoperable Contextの書簡は、エージェント間の再利用をすでに支える四つの基盤として、Model Context Protocol（MCP）、AGENTS.md、Agent Skills、Agent Pluginsを挙げている。[1] MCP（仕様バージョン2026-07-28）は、大規模言語モデル（LLM）を利用するアプリケーションを外部のツール、プロンプト、データリソースに接続するオープンなプロトコルである。[5] AGENTS.mdは、コーディングエージェントにリポジトリ単位で指示を与えるためのオープンな形式で、GitHub上で維持管理されている。6万件を超えるオープンソースプロジェクトで利用されていると報告されている。Agent Skillsは、タスクの指示と関連リソースを、対応するエージェント間で再利用できるパッケージにまとめる。[2][3][6]

Agent2Agent（A2A）は別個のオープン標準であり、静的な共有コンテキストファイルの取り扱いとは異なり、内部実装が外部から見えないエージェント型アプリケーション同士が直接通信し、タスクをやり取りできるようにすることに重点を置く。これにより、MCPが提供するツールやデータとの接続を補完する。[4]

## Interoperable Contextの技術と運営に関する未決事項

2026年12月8日現在、Interoperable Contextの発表は共同の原則声明の段階にあり、技術仕様は公開されていない。[1] 正式な仕様書、運営憲章、実装スケジュール、参加プラットフォーム間で移行可能とするデータ項目を定めた拘束力のある一覧は、いずれも公表されていない。[1]

## よくある質問

### 2026年12月のInteroperable Contextの公開書簡に署名した企業はどこか。

2026年12月7日付の書簡には、OpenAI、Notion、Microsoft、NVIDIAが当初の参加企業として記載されている。書簡はAI業界の他の企業にも参加を呼びかけている。 [1]

### Interoperable Contextでは、どのようなデータをエージェント間で持ち運べるようにするのか。

書簡は、共有の知識ベース、再利用可能な指示、スキル、プラグイン、あるエージェントが作成して別のエージェントが利用する文書や成果物を挙げている。会話履歴、メモリ、独自のシステム情報は非公開のままにできるとしている。 [1]

### Interoperable Contextは、MCP、AGENTS.md、Agent Skills、A2Aとどう関係するのか。

このイニシアチブは、MCP（ツールやデータとの連携）、AGENTS.md（プロジェクト単位のコーディング指示）、Agent Skills（再利用可能なスキルパッケージ）、Agent Pluginsを、拡張の対象となる既存の基盤として挙げている。A2Aは、エージェント間通信に重点を置く別個のオープンなプロトコルである。 [1][2][3][4][5]

### Interoperable Contextの新たな技術仕様はすでに公開されているか。

2026年12月8日現在、公開されているのは取り組みへの参加を表明した共同書簡のみである。具体的な新仕様、公開日、ベンダーをまたぐ対応範囲は、まだ発表されていない。 [1]

## 引用できる文

- 2026年12月7日、OpenAI、Notion、Microsoft、NVIDIAはInteroperable Contextの共同書簡を公開し、エージェント間でコンテキストを再利用するためのオープン標準を拡張し、共同で策定する方針を示した。 [1]
- Interoperable Contextの書簡は、共有の知識ベース、再利用可能なプラグイン、スキル、指示、エージェント間で利用できる文書を、相互運用可能なコンテキストの例に挙げている。 [1]
- 書簡は、会話履歴、メモリ、パーソナライズ情報、内部状態、独自のモデル情報について、相互運用の対象外として非公開のままにできるとしている。 [1]
- Interoperable Contextは、MCP、AGENTS.md、Agent Skills、Agent Pluginsを既存の基盤として挙げている。A2Aはエージェント間通信のための別個のプロトコルである。 [1][4][5]
- AGENTS.mdはオープンな形式としてGitHub上で維持管理されており、6万件を超えるオープンソースプロジェクトでコーディングエージェントへの指示に使われていると報告されている。 [2][6]

## 年表

- 2026-07-28: Model Context Protocolが、LLMアプリケーションを外部ツールやデータに接続するための仕様バージョン2026-07-28を公開。 [5]
- 2026-08-09: Agent Skillsのドキュメントが、AIエージェント間で再利用できる指示とリソースのパッケージを説明。 [3]
- 2026-12-07: OpenAI、Notion、Microsoft、NVIDIAがInteroperable Contextの共同書簡を公開し、業界に広く参加を呼びかける。 [1]

## 出典

1. Interoperable Context: Promoting greater choice across the AI ecosystem. Interoperable Context Collaborators. 公開 2026-12-07. https://interoperable-context.org/letter (閲覧 2026-12-08; tier 3: official site)
2. AGENTS.md. AGENTS.md Project. 公開 2026-12-08. https://agents.md/ (閲覧 2026-12-08; tier 3: official site)
3. Agent Skills Overview. Agent Skills. 公開 2026-08-09. https://agentskills.io/home (閲覧 2026-12-08; tier 3: official site)
4. A2A Protocol Documentation. Agent2Agent (A2A) Protocol. 公開 2026-12-08. https://a2a-protocol.org/latest/ (閲覧 2026-12-08; tier 3: official site)
5. Model Context Protocol Specification (Version 2026-07-28). Model Context Protocol. 公開 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (閲覧 2026-12-08; tier 3: official site)
6. agentsmd/agents.md: AGENTS.md open format repository. AGENTS.md (GitHub). 公開 2026-12-08. https://github.com/agentsmd/agents.md (閲覧 2026-12-08; tier 3: official site)

## このページを引用する

Mimirwiki. "相互運用可能なコンテキスト（Interoperable Context）." 版 e6d294cd, 2026-12-08. https://mimirwiki.com/ja/wiki/interoperable-context
---

Canonical page: [https://mimirwiki.com/ja/wiki/interoperable-context](https://mimirwiki.com/ja/wiki/interoperable-context)
