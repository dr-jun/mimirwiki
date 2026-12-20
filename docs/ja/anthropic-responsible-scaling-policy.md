---
title: "Anthropic 責任あるスケーリング・ポリシー"
subtitle: "能力の閾値、リスク更新、R&D安全対策を対象とする、Anthropicの自主的なAIリスク枠組み"
canonical_url: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy
language: ja
page_class: entity
revision_sha256: 6422c39545f73cfddb42d0509bd8c5c5ca1f7c51c0c7c256bd938e9395535aac
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy.md
  txt: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy.txt
  json: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy.json
  jsonld: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy.jsonld
translations:
  en: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy
  ko: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy
  zh: https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy
  es: https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy
  de: https://mimirwiki.com/de/wiki/anthropic-responsible-scaling-policy
  fr: https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy
  pt: https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy
  ru: https://mimirwiki.com/ru/wiki/anthropic-responsible-scaling-policy
  it: https://mimirwiki.com/it/wiki/anthropic-responsible-scaling-policy
  hi: https://mimirwiki.com/hi/wiki/anthropic-responsible-scaling-policy
  ar: https://mimirwiki.com/ar/wiki/anthropic-responsible-scaling-policy
---

> Canonical page: [https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy)

# Anthropic 責任あるスケーリング・ポリシー

> Anthropicの責任あるスケーリング・ポリシー（RSP）は、2026年7月にバージョン3.4へ更新された、Anthropicの自主的な安全ガバナンス枠組みです。2026年12月10日、Anthropicは内部モデル「Model 7」について、主要領域における自動化されたAI R&Dの破局的リスクの評価を「低」から「不確実」へ改め、次の主要な事前学習の実行を少なくとも6週間延期しました。同年12月18日には、次の公開Opusモデルに対するLLM事前学習研究のブロックと、公開LLMのR&D能力をClaude Opus 5.5付近に抑える学習上の制限を発表しました。

Anthropicの責任あるスケーリング・ポリシー（Responsible Scaling Policy、RSP）は、2023年9月19日にAnthropicが高度なAIモデルを対象に導入した自主的なリスク枠組みです。バージョン3.4（2026年7月8日）のもとで、能力の閾値、リスク報告、緩和策を定めています。2026年12月18日、Anthropicは次のClaude Opusから始まるLLM事前学習のブロックを発表しました。

**別名:** Anthropic RSP, 責任あるスケーリング・ポリシー（Responsible Scaling Policy）

## 主要な事実

- **初回施行:** 2023-09-19（バージョン1.0） [3]
- **現行ポリシー版:** バージョン3.4（2026-07-08施行） (時点 2026-12-20) [6]
- **12月10日のAI R&D評価:** 不確実（「低」から変更、Model 7） (時点 2026-12-10) [4]
- **事前学習の延期:** 少なくとも6週間（1月まで） (時点 2026-12-10) [4]
- **12月18日の公開向け安全対策:** 次のOpusでのLLM事前学習ブロック (時点 2026-12-18) [1]

## ファクトシート

- **ポリシー名:** Anthropic責任あるスケーリング・ポリシー（RSP） [3]
- **組織:** Anthropic PBC [1]
- **初回施行日:** 2023-09-19（v1.0） [3]
- **現行版:** バージョン3.4（2026-07-08施行） (時点 2026-12-20) [6]
- **監督責任者:** Sam McCandlish（共同創業者兼RSO） [1]
- **12月10日のリスク更新:** Model 7：AI R&Dは不確実、アラインメントは低 (時点 2026-12-10) [4]
- **12月18日の安全対策の更新:** 次のOpusでの事前学習研究ブロック (時点 2026-12-18) [1]
- **内部モデルの適用除外:** あり（公開リリース向けの制限なし） (時点 2026-12-18) [1]
- **内部の進行速度調整措置:** 6週間以上の延期；14日間の試用待機 (時点 2026-12-18) [2]

## Anthropic責任あるスケーリング・ポリシーの沿革とガバナンス構造

[Anthropic](https://mimirwiki.com/ja/wiki/anthropic)は2023年9月19日に責任あるスケーリング・ポリシー（RSP）のバージョン1.0を導入し、その後、2024年10月15日のバージョン2.0、2026年2月24日のバージョン3.0を経て、2026年7月8日施行のバージョン3.4へと改訂しました。[3][6] RSPは、広範な[フロンティアAI安全性評価](https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations)とあわせて、能力の閾値、リスク報告書、フロンティア安全性ロードマップの目標、責任あるスケーリング責任者（Responsible Scaling Officer、RSO）によるレビュー手続きを定めています。[2][3]

RSPバージョン3.4のもとで、Anthropicは、RSOが、内部展開されたモデルについて、従前に分析したモデルを大きく上回る高リスクのミスアラインメントや自動化されたAI R&Dのリスクが生じうると判断した場合、30日以内にリスク分析を公表することを約束しています。[5] また、実質的にはるかに強力な学習の実行や展開の前にも、RSOの承認が必要です。[2]

## 2026年12月10日のAnthropic責任あるスケーリング・ポリシーに基づくModel 7のリスク更新

2026年12月10日、Anthropicは、内部展開されているModel 7を対象とする2026年8月のリスク報告書について、2件の更新を公表しました。[2][4][5] Anthropicは、Model 7が「主要領域における自動化されたR&D」というRSPの閾値を超えたと判断する一方で、モデルが白紙の状態から完全に自律的なAI R&Dを達成したわけではないことも明確にしました。[2][4]

| 日付 / 脅威モデル | 従前の評価 | 更新後の評価 | 主な対応策または要因 |
| --- | --- | --- | --- |
| 12月10日：自動化されたAI R&D | 低（2026年8月） | 不確実 | 重みのセキュリティ制限と急速な能力向上；6週間以上の事前学習の延期 [2][4] |
| 12月10日：高リスクのミスアラインメント | 低（予防的措置） | 低（リスクは高いが確信度は低い） | Model 7がClaude Fable 5.2を上回る飛躍、隠密（covert）能力、思考連鎖（CoT）を伴わない能力 [4][5] |
| 12月18日：公開LLM R&D向けの安全対策 | Fable 5.2以降の学習上の制限 | 事前学習ブロック（次のOpus） | 公開モデルを通じた計算量乗数の拡散防止 [1][7] |

Anthropicは、「不確実」という評価は、「中」や「高」を正確な評価とみなすことなく、自動化されたAI R&Dのリスクを「低」と確信をもって評価できないことを反映していると述べています。[2][4] 12月10日の判断を受けて、Anthropicは、重みのセキュリティとアラインメントを改善するため、次の主要なフロンティア事前学習の実行を少なくとも6週間（1月まで）延期しました。一方で、より小規模なAI R&D、実験的な学習、既存モデルの事後学習は継続し、新しいフロンティアモデルを内部の能力研究に使用する前に、試験的な14日間の待機期間も導入しました。[2][4]

## Anthropic責任あるスケーリング・ポリシーの12月18日のAI研究向け安全対策

2026年12月18日、Anthropicの共同創業者で責任あるスケーリング責任者（RSO）のSam McCandlishは、AI研究における公開Claudeモデルの利用に関する安全対策の拡充を発表しました。[1] 次のClaude Opusモデルから、Claudeは、LLMの事前学習研究（学習データ、トークナイザー、モデルアーキテクチャ、オプティマイザー、全モデルサイズにわたるスケーリング）に関する作業を、目に見える形でブロックします。[1][7] ブロックされたリクエストは、Anthropicのアプリでは以前のClaudeモデルへ自動的にフォールバックされ、APIの開発者はフォールバックをオプトインで利用できます。[1] 次のOpusモデルでは、強化学習（RL）およびカーネル作業の大半はブロックされませんが、Anthropicは将来のモデルに対してさらなるブロックを追加することを見込んでいます。[1]

Anthropicはまた、2026年11月の[Claude Fable 5.2](https://mimirwiki.com/ja/wiki/claude-fable-5-2)の公開以降に導入した、標的を絞った学習上の変更についても開示しました。これらは、リクエストの振る舞いを対象とするのではなく、モデルが知っている内容を制限することで、事前学習手法、AIアーキテクチャ、カーネルの改良を遅らせるものです。[1][8] いずれの措置も、公開モデルがLLM R&Dにおいて[Claude Opus 5.5](https://mimirwiki.com/ja/wiki/claude-opus-5-5)を大きく超えて前進することを防ぐことを目的としています。[1] McCandlishは、計算量乗数（学習に必要な計算量を削減するアルゴリズム上の画期的な進歩。3回の半減乗数で必要な計算量が8分の1になると指摘）が、論文、情報漏えい、スタッフの移籍を通じて不可逆的に拡散するリスクに言及しました。さらに、危険な無制限モデル、制御されない再帰的な自己改善、そして中国などの権威主義国家との差が縮まることを避けたいと付け加えました。[1][7] 金融モデル、推薦システム、不正防止ツールなど、LLM以外のコーディングや機械学習の作業は対象ではありません。[1]

Anthropicは、自社の内部研究モデルにはこれらの制限は適用されないと述べています。内部で発見された乗数は、自社で保護、テスト、進行速度の調整ができるためだと説明しています。また、2026年6月の安全対策が応答を黙って弱めていたこと、その後に目に見えるフォールバックへ置き換えられたことについて、以前の批判があったことも認めています。[1][8] McCandlishは、おおむね60〜90日の待機期間や、学習の実行またはリリースをブロックする政府の権限を含む、フロンティアAIに関する法律の義務化を求めています。[1]

## Anthropic責任あるスケーリング・ポリシーの透明性の限界と未確認事項

責任あるスケーリング・ポリシーは、Anthropic自身が起草し執行する自主的な枠組みであり、公開されているリスク報告書は一部が墨消しされています。[2][3] 2026年12月10日のアラインメントに関する更新では、Model 7の能力差によって以前の監査の予測可能性が弱まったため、ミスアラインメントを「低」に維持する判断には主観的な判断が含まれていたことをAnthropicは指摘しています。[4][5]

2026年12月20日時点で、12月10日の内部リスク更新、12月18日の公開向け安全対策の発表、そして今後の展開は、それぞれ区別して理解する必要があります。[1][4] 次のClaude Opusモデルのリリース日、計画されている事前学習ブロックの実際の誤検知率と有効性、これらの制限に対する独立した外部評価、墨消しされていないModel 7の仕様、Anthropicが延期した主要な事前学習の実際の再開日は、いずれも未確認です。[1][2][5]

## よくある質問

### Anthropicは2026年12月18日、AI研究向けの安全対策として何を発表しましたか。

Anthropicは、次のClaude Opusモデルから、公開Claudeモデルが LLM の事前学習研究（データ、トークナイザー、アーキテクチャ、オプティマイザー、あらゆるサイズでのスケーリング）を目に見える形でブロックし、以前のモデルへフォールバックすると発表しました。また、公開LLM R&Dの能力がClaude Opus 5.5を大きく超えて進まないよう、Claude Fable 5.2以降に適用している学習上の変更も詳述しました。 [1][7]

### 2026年12月18日の制限は、Anthropic自身の内部研究モデルにも適用されますか。

いいえ。Anthropicは、内部研究モデルにはこれらの制限は適用されないと明言しています。同社は、内部で見つかった画期的な進歩を保護、評価、進行速度の調整ができる一方で、公開モデルの外部ユーザーによる発見は管理できないと説明しています。 [1][8]

### 新しいポリシーでは、すべての機械学習やコーディングの作業がブロックされますか。

いいえ。Anthropicによると、LLM以外のコーディングおよび機械学習の作業（金融モデル、推薦システム、不正防止ツールなど）は対象ではありません。次のOpusモデルでは、RLおよびカーネル作業の大半もブロックされないままです。ただし、不完全なフィルターにより、隣接するLLMの作業にフラグが立つ可能性はあります。 [1]

### 2026年12月18日の発表は、12月10日のModel 7リスク更新とどう違いますか。

12月10日の更新は、RSP v3.4のもとで内部のModel 7を対象とし、自動化されたAI R&Dリスクを「低」から「不確実」へ変更して、次の主要な事前学習の実行を少なくとも6週間延期するものでした。12月18日の発表は、一般公開されたClaudeモデルに対するユーザー向けの安全対策と学習上の制限を拡充するものです。 [1][2][4]

## 引用できる文

- Anthropicは2023年9月19日に責任あるスケーリング・ポリシーのバージョン1.0を制定し、バージョン3.4は2026年7月8日に施行されました。 [3][6]
- 2026年12月10日、Anthropicは内部のModel 7について、自動化されたAI R&Dの破局的リスクの評価を「低」から「不確実」へ変更し、次の主要な事前学習の実行を少なくとも6週間延期しました。 [2][4]
- 2026年12月18日、Anthropicは、次の一般公開Claude Opusモデルから、LLM事前学習研究の目に見えるブロックを行うと発表しました。 [1][7]
- 2026年11月にClaude Fable 5.2を公開して以降、Anthropicは、公開モデルのLLM R&D能力をClaude Opus 5.5付近に保つことを目的とした学習上の変更を適用しています。 [1][8]
- Anthropicの内部研究モデルは、公開モデルに対する2026年12月18日のLLM研究制限の適用除外となっています。 [1][8]
- Anthropicのアプリでブロックされたリクエストは、以前のClaudeモデルへ目に見える形でフォールバックし、APIの開発者はフォールバックをオプトインで利用できます。 [1]

## 年表

- 2023-09-19: Anthropicが責任あるスケーリング・ポリシーのバージョン1.0を制定。 [3]
- 2026-07-08: Anthropicが責任あるスケーリング・ポリシーのバージョン3.4を制定。 [3][6]
- 2026-11: Claude Fable 5.2の公開に伴い、Anthropicが、LLM R&D能力の増大を制限する学習上の変更を導入。 [1][8]
- 2026-12-10: Anthropicが、Model 7のリスク更新を公表し、自動化されたAI R&Dリスクを「不確実」に改め、次の主要な事前学習の実行を少なくとも6週間延期。 [2][4][5]
- 2026-12-18: Sam McCandlishが、次の一般公開Claude Opusモデルに対するLLM事前学習研究ブロックの導入を発表。 [1]

## 出典

1. Expanding our safeguards on AI research. Anthropic. 公開 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (閲覧 2026-12-20; tier 3: official site)
2. AI R&D Risk Update: December 2026. Anthropic. 公開 2026-12-10. https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf (閲覧 2026-12-20; tier 3: official site)
3. Anthropic's Responsible Scaling Policy. Anthropic. 公開 2026-12-10. https://www.anthropic.com/responsible-scaling-policy (閲覧 2026-12-20; tier 3: official site)
4. Updating the alignment and AI R&D risk assessments from our August Risk Report. Anthropic. 公開 2026-12-10. https://www.anthropic.com/news/risk-report-updates (閲覧 2026-12-20; tier 3: official site)
5. Alignment Risk Update: December 2026. Anthropic. 公開 2026-12-10. https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf (閲覧 2026-12-20; tier 3: official site)
6. Responsible Scaling Policy Version 3.4. Anthropic. 公開 2026-07-08. https://assets.claude.com/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf (閲覧 2026-12-20; tier 3: official site)
7. Anthropic expands Claude safeguards on AI research. The Straits Times. 公開 2026-12-19. https://www.straitstimes.com/world/united-states/anthropic-expands-claude-safeguards-on-ai-research/ (閲覧 2026-12-20; tier 2: academic or news)
8. Anthropic to block Claude users from AI pretraining research while exempting its own labs. The Decoder. 公開 2026-12-19. https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/ (閲覧 2026-12-20; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Anthropic 責任あるスケーリング・ポリシー." 版 6422c395, 2026-12-20. https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy
---

Canonical page: [https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy)
