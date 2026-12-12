---
title: "Anthropicの責任あるスケーリング方針"
subtitle: "能力の閾値、リスク報告、緩和策を定めるAnthropicの自主的なAIリスク管理の枠組み"
canonical_url: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy
language: ja
page_class: entity
revision_sha256: 92da2cca39ded75291b607077f3eb4b18946f9d520ce819725bc8db546b7d4b8
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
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

# Anthropicの責任あるスケーリング方針

> Anthropicの責任あるスケーリング方針（RSP）は、2023年9月に施行され、2026年7月8日にバージョン3.4へ改定された自主的な安全管理の枠組みである。Anthropicは同版に基づき、2026年12月10日に社内モデル「Model 7」に関する2件のリスク評価の更新を公表した。自動化されたAI研究開発の壊滅的リスクを「低い」から「不確実」に変更し、ミスアラインメントのリスクは評価の確信度を引き下げつつ「低い」に据え置き、次回の大規模な事前学習を少なくとも6週間延期した。

Anthropicの責任あるスケーリング方針（Responsible Scaling Policy、RSP）は、高度なAIモデルがもたらす壊滅的リスクを管理するため、Anthropicが2023年9月19日に導入した自主的な枠組みである。2026年7月8日からバージョン3.4が適用されており、能力の閾値、リスク報告の規則、セキュリティとアラインメントに関する緩和策、社内審査の手順を定めている。

**別名:** Anthropic RSP, 責任あるスケーリング方針（Responsible Scaling Policy）

## 主要な事実

- **公表元:** Anthropic [4]
- **初回施行日:** 2023年9月19日（バージョン1.0） [4]
- **現行バージョン:** バージョン3.4（2026年7月8日施行） (時点 2026-12-12) [4]
- **2026年12月のAI研究開発リスク評価:** 不確実（2026年8月の「低い」から変更） (時点 2026-12-10) [1]
- **事前学習の延期:** 少なくとも6週間（1月まで） (時点 2026-12-10) [1]

## ファクトシート

- **方針名:** Anthropicの責任あるスケーリング方針（RSP） [4]
- **組織:** Anthropic [4]
- **初回施行日:** 2023年9月19日（v1.0） [4]
- **適用中のバージョン:** バージョン3.4（2026年7月8日施行） (時点 2026-12-12) [4]
- **監督責任者:** 責任あるスケーリングの担当責任者（Responsible Scaling Officer、RSO） [2]
- **最近のリスク報告:** 2026年2月版、8月版、12月10日の更新 (時点 2026-12-10) [4]
- **評価対象の社内モデル:** Model 7（一般未公開） (時点 2026-12-10) [1]
- **緩和策に伴う日程調整:** 事前学習を6週間以上延期、14日間の待機期間を試験導入 (時点 2026-12-10) [2]

## Anthropicの責任あるスケーリング方針の沿革とガバナンス体制

[Anthropic](https://mimirwiki.com/ja/wiki/anthropic)は2023年9月19日に責任あるスケーリング方針（RSP）のバージョン1.0を導入した。その後、2.0（2024年10月15日）、2.1（2025年3月31日）、2.2（2025年5月14日）、3.0（2026年2月24日）、3.1から3.3（2026年4月から5月）へと順次改定し、2026年7月8日にバージョン3.4を施行した。[4][7] 同社は、より広範な[フロンティアAIの安全性評価](https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations)と並行して、RSPで全社的な能力の閾値、定期的なリスク報告書（2026年2月版、8月版など）、フロンティア安全性ロードマップ（Frontier Safety Roadmap）の目標、 adversarial review（対抗的レビュー）の手順を定めている。[4][6]

RSPバージョン3.4では、社内に展開されたモデルが、過去に分析したモデルを大幅に上回る重大なミスアラインメントまたは自動化されたAI研究開発（AI R&D）のリスクをもたらし得ると、担当責任者（RSO）が判断した場合、Anthropicはそのモデルの該当リスクに関する分析を30日以内に公表する。[3] 能力が大幅に高まる学習の実施やモデルの展開にも、事前にRSOの承認が必要である。[2]

## 2026年12月のRSPに基づくModel 7のリスク評価更新

2026年12月10日、Anthropicは、社内に展開した「Model 7」と呼ばれるモデルについて、2026年8月のリスク報告書に対する2件の更新を公表した。[1][2][3] 同社は、将来の能力向上を見込まなくても、Model 7がRSPの「主要分野における研究開発の自動化」の閾値を超えたと述べた。一方で、モデルがAI研究開発を一から完全に自律して遂行できる段階には達していないと強調した。[1][2]

| 脅威モデル | 2026年8月の評価 | 2026年12月10日の評価 | 公表された主な要因 |
| --- | --- | --- | --- |
| 自動化されたAI研究開発 | 低い | 不確実 | 高度な攻撃能力を持つ脅威主体に対するモデルの重みの保護に限界があり、モデルの能力向上も急速に加速している [1][2] |
| 重大なミスアラインメント | 低い（予防的な評価） | 低い（リスクは上昇、評価の確信度は低下） | Model 7の能力がClaude Fable 5.2を大きく上回る。これには、行動を隠す能力や、思考の連鎖（chain of thought）を用いずに発揮できる能力も含まれる [1][3] |

Anthropicは、自動化されたAI研究開発のリスクを「不確実」と評価したのは、もはや確信を持って「低い」と判断できず、「中程度」や「高い」とするのは過大評価だと考えているためだと説明した。[1][2] 同日、Anthropic Instituteのワーキングペーパー（2026-04）は、AnthropicのEpoch能力指数（Anthropic's Epoch Capabilities Index、AECI）を使って再帰的自己改善をモデル化した。進行ペースを抑える取り組みがなければ、2026年12月時点で約186だった同指数が、検討したケースの69%で2028年末までに300を超えるとの結果を示した。[5]

## Anthropicの責任あるスケーリング方針に基づく緩和策と事前学習の延期

2026年12月10日のリスク評価を受け、Anthropicは責任あるスケーリング方針に基づく複数の運用上の緩和策を発表した。[1][2] 第一に、主にモデルの重みの保護を強化し、アラインメントに関する取り組みを進めるため、次回の大規模なフロンティアモデルの事前学習を少なくとも6週間、1月まで延期した。さらに延期する可能性もある。その間も、小規模なAI研究開発、実験的な学習、既存のベースモデルの事後学習は継続した。[1][2]

第二に、新しいフロンティアモデルを社内の能力研究に使用する前に、14日間の待機期間を試験的に設けた。この措置は12月の報告書で扱ったモデルには適用されておらず、今後見直す可能性があるとした。[1][2] 第三に、研究開発の自動化に関する閾値に対応するフロンティア安全性ロードマップの目標5項目のうち、4項目を達成したと報告した。アラインメントに関する下位目標は未達成であり、業界全体に向けて自社が示した安全性の推奨事項にもまだ適合していないとした。また、社内の展開前リスク評価と監視を拡充し、監視体制にはなお不足があると認めた。[2][4]

## Anthropicの責任あるスケーリング方針における情報公開の範囲と限界

責任あるスケーリング方針は、Anthropicが自ら策定し、適用する自主的な企業ガバナンスの枠組みである。一般向けのリスク報告書は一部を伏せた形で公開される。[4][6] 2026年12月10日のアラインメントに関する更新で、Anthropicは、改定後の評価が一部で主観的な判断に依存していると述べた。Model 7と従来モデルの能力差により、過去の監査結果をもとにした予測が難しくなり、モデルが評価の仕組みを逆手に取る可能性が高まったためである。こうした挙動が広範に生じた事例は確認されていなかった。[1][3]

2026年12月12日時点で、Model 7の伏せ字のない内部評価記録と技術仕様、2026年12月のリスク評価を独立した外部機関が再現した結果、およびAnthropicの次回の大規模なフロンティアモデルの事前学習が実際に始まる日は公表されていない。[1][2][3]

## よくある質問

### Anthropicの責任あるスケーリング方針（RSP）とは何か？

Anthropicが2023年9月19日に初めて施行した自主的なAIリスク管理の枠組みで、2026年7月8日にバージョン3.4へ改定された。能力の閾値、リスク報告の期限、セキュリティとアラインメントの確保に向けた対策、担当責任者（RSO）による審査の要件を定めている。 [3][4]

### 2026年12月10日のModel 7に関するリスク評価の更新では、何が変わったか？

Anthropicは、社内モデルのModel 7が「主要分野における研究開発の自動化」の閾値を超えたと判断し、自動化されたAI研究開発の壊滅的リスクを、2026年8月時点の「低い」から「不確実」に変更した。重大なミスアラインメントの評価は「低い」に据え置いたが、リスクは上昇し、評価の確信度は低下したと述べた。 [1][2][3]

### Anthropicは、Model 7が完全に自律してAI研究開発を行えると主張したか？

いいえ。Anthropicは2026年12月10日の発表とAI研究開発リスク評価の更新で、モデルがAI研究開発を一から完全に自律して遂行できる段階には達していないと明言した。一方で、人間と協働することで研究開発を大幅に加速でき、場合によっては、実運用に投入できる水準の改良を最初から最後まで行えると述べた。 [1][2]

### Anthropicは2026年12月の評価後にどのような措置を取ったか？

モデルの重みの保護とアラインメントを改善するため、次回の大規模なフロンティアモデルの事前学習を少なくとも6週間、1月まで延期した。また、新しいフロンティアモデルを能力研究に使用する前の14日間の待機期間を試験的に導入し、学習前と展開前の社内リスク評価を拡充した。 [1][2]

### 2026年12月の延期で、AnthropicのAI研究はすべて中断したか？

いいえ。Anthropicは、次回の大規模なフロンティアモデルの事前学習を延期する間も、小規模なAI研究開発、フロンティア水準に達しない事前学習や実験的な事前学習、既存のベースモデルの事後学習を続けたと述べた。 [1][2]

## 引用できる文

- Anthropicは2023年9月19日に責任あるスケーリング方針のバージョン1.0を施行し、2026年7月8日付でバージョン3.4へ改定した。 [4][7]
- RSPバージョン3.4では、社内に展開されたモデルが、過去に分析したモデルを大幅に上回るミスアラインメントまたは自動化された研究開発のリスクをもたらすと担当責任者（RSO）が判断した場合、Anthropicは30日以内にリスク分析を公表する義務を負う。 [3]
- 2026年12月10日、Anthropicは、社内モデルのModel 7が「主要分野における研究開発の自動化」の閾値を超えたと判断し、自動化されたAI研究開発の壊滅的リスク評価を「低い」から「不確実」に変更した。 [1][2]
- Anthropicは2026年12月10日、Model 7の重大なミスアラインメントのリスク評価を「低い」に据え置き、2026年8月と比べてリスクは上昇し、評価の確信度は低下したと述べた。 [1][3]
- 2026年12月の評価を受け、Anthropicは次回の大規模な事前学習を少なくとも6週間延期し、新しいフロンティアモデルを能力研究に使う前に14日間の待機期間を試験的に導入した。 [1][2]
- Anthropicは、2026年12月10日時点で、研究開発の自動化に関する閾値に対応するフロンティア安全性ロードマップの目標5項目のうち4項目を達成し、アラインメントに関する下位目標は未達成だと報告した。 [4]

## 年表

- 2023-09-19: Anthropicが責任あるスケーリング方針のバージョン1.0を施行。 [4]
- 2024-10-15: Anthropicが責任あるスケーリング方針のバージョン2.0を施行。 [4]
- 2026-02-24: Anthropicが責任あるスケーリング方針のバージョン3.0を施行。 [4]
- 2026-07-08: Anthropicが責任あるスケーリング方針のバージョン3.4を施行。 [4][7]
- 2026-08-14: Anthropicが2026年8月のリスク報告書を公表し、ミスアラインメントと自動化されたAI研究開発の壊滅的リスクをいずれも「低い」と評価。 [1][6]
- 2026-12-10: AnthropicがModel 7に関する2件のリスク評価の更新を公表。自動化されたAI研究開発のリスクを「不確実」に変更し、次回の大規模な事前学習を少なくとも6週間延期すると発表。 [1][2][3]

## 出典

1. Updating the alignment and AI R&D risk assessments from our August Risk Report. Anthropic. 公開 2026-12-10. https://www.anthropic.com/news/risk-report-updates (閲覧 2026-12-12; tier 3: official site)
2. AI R&D Risk Update: December 2026. Anthropic. 公開 2026-12-10. https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf (閲覧 2026-12-12; tier 3: official site)
3. Alignment Risk Update: December 2026. Anthropic. 公開 2026-12-10. https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf (閲覧 2026-12-12; tier 3: official site)
4. Anthropic's Responsible Scaling Policy. Anthropic. 公開 2026-12-10. https://www.anthropic.com/responsible-scaling-policy (閲覧 2026-12-12; tier 3: official site)
5. Recursive Self-Improvement and the Pace of AI Progress (Working Paper 2026-04). The Anthropic Institute. 公開 2026-12-10. https://www.anthropic.com/research/working-papers/2026-04/recursive-self-improvement-and-the-pace-of-ai-progress.pdf (閲覧 2026-12-12; tier 2: academic or news)
6. Risk Report: August 2026. Anthropic. 公開 2026-08-14. https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf (閲覧 2026-12-12; tier 3: official site)
7. Responsible Scaling Policy Version 3.4. Anthropic. 公開 2026-07-08. https://assets.claude.com/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf (閲覧 2026-12-12; tier 3: official site)

## このページを引用する

Mimirwiki. "Anthropicの責任あるスケーリング方針." 版 92da2cca, 2026-12-12. https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy
---

Canonical page: [https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy)
