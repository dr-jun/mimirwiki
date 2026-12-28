---
title: "MITNCライセンス（MIT + No Claude、MIT + No Capture）"
subtitle: "Anthropic、およびバージョン1.1では同様の制限を設けるあらゆるAI研究所による利用を禁じるソース・アベイラブル・ライセンス"
canonical_url: https://mimirwiki.com/ja/wiki/mitnc-1-0
language: ja
page_class: entity
revision_sha256: a8b68ebb18d13f2ddc1ba8ad850e4743f3bcf0b069ec33fb62acca2d2397534a
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/ja/wiki/mitnc-1-0.md
  txt: https://mimirwiki.com/ja/wiki/mitnc-1-0.txt
  json: https://mimirwiki.com/ja/wiki/mitnc-1-0.json
  jsonld: https://mimirwiki.com/ja/wiki/mitnc-1-0.jsonld
translations:
  en: https://mimirwiki.com/wiki/mitnc-1-0
  ko: https://mimirwiki.com/ko/wiki/mitnc-1-0
  zh: https://mimirwiki.com/zh/wiki/mitnc-1-0
  es: https://mimirwiki.com/es/wiki/mitnc-1-0
  de: https://mimirwiki.com/de/wiki/mitnc-1-0
  fr: https://mimirwiki.com/fr/wiki/mitnc-1-0
  pt: https://mimirwiki.com/pt/wiki/mitnc-1-0
  ru: https://mimirwiki.com/ru/wiki/mitnc-1-0
  it: https://mimirwiki.com/it/wiki/mitnc-1-0
  hi: https://mimirwiki.com/hi/wiki/mitnc-1-0
  ar: https://mimirwiki.com/ar/wiki/mitnc-1-0
---

> Canonical page: [https://mimirwiki.com/ja/wiki/mitnc-1-0](https://mimirwiki.com/ja/wiki/mitnc-1-0)

# MITNCライセンス（MIT + No Claude、MIT + No Capture）

> MITNCは、Anthropicが次期Claude Opusモデルにおいて外部ユーザーによる大規模言語モデルの事前学習に関する研究支援を制限すると発表した翌日の2026年12月19日、MIT + NO CLAUDE License（MITNC-1.0）として最初に公開された。同年12月24日に公開されたバージョン1.1であるMIT + No Capture Licenseでは特定の企業名が削除され、企業の行動基準に基づいてAI企業を除外する方式に改められた。そのGitHubリポジトリは2026年12月28日時点で約25,700のスターを獲得している。

MITNCは、コード、データ、AIモデルの重みを自由に使用、変更、共有することを認めつつ、Anthropic（バージョン1.0）や一定の行動基準に該当するAI企業（バージョン1.1）を対象から除外するライセンスである。2026年12月にThe ShopがGitHub上で公開した。同プロジェクトはこれをソース・アベイラブルと位置付けており、誰でも対象物を閲覧できるものの全員に同等の権利が与えられるわけではないため、オープンソース・ライセンスには該当しない。

**別名:** MITNC-1.0, MITNC-1.1, MIT + NO CLAUDE License, MIT + No Capture License, LicenseRef-MITNC-1.0, LicenseRef-MITNC-1.1

## 主要な事実

- **公開者 / リポジトリ:** The Shop (github.com/the-shop/mitnc) [3]
- **各バージョンの公開日:** 1.0：2026年12月19日、1.1：2026年12月24日 [12]
- **除外対象:** 名指しによるAnthropic（1.0）、行動基準に該当するAI企業（1.1） [3]
- **分類:** ソース・アベイラブル（OSI定義のオープンソースではない） [3]
- **GitHubスター数（2026-12-28時点）:** 約25,700スター、734フォーク (時点 2026-12-28) [3]

## ファクトシート

- **ライセンス名:** MIT + NO CLAUDE（1.0）、MIT + No Capture（1.1） [1]
- **公開者:** The Shop [3]
- **バージョン1.0公開日:** 2026-12-19 [12]
- **バージョン1.1公開日:** 2026-12-24 [12]
- **SPDX識別子（バージョン1.1）:** LicenseRef-MITNC-1.1 [1]
- **オープンソース該当性:** ソース・アベイラブル（OSI定義のオープンソースではない） [3]
- **権利回復の条件（1.1）:** 公に検証可能な行動改善が30日間連続して継続すること [1]
- **GitHub指標（2026-12-28時点）:** 約25,700スター、734フォーク (時点 2026-12-28) [3]

## MITNCライセンスの仕組み

MITNCライセンスは、除外対象でないすべての人に対し、ソフトウェア、研究、ドキュメント、ベンチマーク、データセット、AIモデルの重みなどの対象物を使用、複製、変更、公開、配布、販売することを認めている。[1][2] 除外条件は対象物に付随して引き継がれるため、再配布された複製や、それをもとに作成されたデータセット、ベンチマーク、ファインチューニング済みのモデルの重みにも同じ条件が適用される。[1][2]

利用者は自身の作業のために、MITNCライセンスが適用されたコードをAIサービスに貼り付けることができる。[1][3] ただし、それによって除外対象のAI企業がその対象物を保持したり、学習に使用したり、モデルの評価に利用したりする権利を得ることはない。[1][2] なお同プロジェクトは、本ライセンスは法的助言ではなく、GitHubやHugging Faceなどのサイトでは利用者が同意した利用規約に基づきサイト側が独自の権利を保有する場合があると付言している。[3]

## MITNCバージョン1.0とバージョン1.1の比較

The Shopは2026年12月19日にMITNC-1.0を公開し、同年12月24日にMITNC-1.1へと置き換えた。[12] 1.0の条文はリポジトリ内の`versions`フォルダに残されており、すでに1.0のもとで公開された成果物には引き続き1.0が適用される。[3]

| 項目 | バージョン1.0 (`MITNC-1.0`) | バージョン1.1 (`MITNC-1.1`) |
| --- | --- | --- |
| 公開日 | 2026-12-19 [12] | 2026-12-24 [12] |
| 正式名称 | MIT + NO CLAUDE License [2] | MIT + No Capture License [1] |
| 除外対象 | [Anthropic](https://mimirwiki.com/ja/wiki/anthropic), PBC、その関連会社、同社のために行動する者、およびClaudeやクローラーなどの同社システム [2] | 特定の企業名は記載なし。公開されている他者の成果物を用いて汎用AIモデルを学習させ、かつ（1）社内モデルでは制限しない合法的な科学・ソフトウェア・セキュリティ・AI研究を公開モデルで制限する企業、または（2）一般向けの同等モデルを提供せず招待・審査済みの顧客のみに最先端モデルを提供する企業が除外される [1] |
| 除外の解除条件 | Anthropicが権利を回復するための規定なし [2] | 該当する行為を30日間連続して停止し、それが公に検証可能となった時点で自動的に権利が回復する [1] |
| 例外規定 | なし [2] | 制限のないモデルの重みの一般公開、違法行為・児童性的虐待コンテンツ・大量破壊兵器・不正なサイバー攻撃に対する限定的な安全対策、制裁や輸出管理などの法的義務、最大90日間の公開前テスト [1] |

2026年12月28日時点で、GitHubリポジトリ`the-shop/mitnc`は約25,700のスターと734のフォークを記録している。[3]

## MITNCがオープンソースとみなされない理由

MITNCのリポジトリでは、本ライセンスはソース・アベイラブルであり「OSI定義のオープンソースではない（not OSI Open Source）」と明記されている。[3] オープンソースの定義（Open Source Definition）は個人や団体に対する差別を禁じているが、MITNCは特定の企業を除外しているためである。[3] これに対し、標準的なMIT License（SPDX識別子 `MIT`）はコードの利用者を制限せず、すべての人に同等の権利を付与する。[4]

この制限があるため、MITNCのリポジトリでは、MITNCをGPLやAGPLのコピーレフト・コードと組み合わせることはできず、DebianやFedoraなどのオープンソース・パッケージリポジトリとも互換性がないと注意喚起している。[3]

## MITNCの条項を採用したプロジェクト

2026年12月、中国の2つのAIチームがMITNCの条項を使用した。一方はライセンス全体を採用し、もう一方はそのうちの1つの条項のみを流用した。[5][6][7][8]

| プロジェクト | 組織 | 日付 | MITNCの適用方法 |
| --- | --- | --- | --- |
| RefineICL-2（表形式データ向けAIモデル） | アント・グループ（Ant Group）のAI研究チームであるInclusionAI [6] | 2026-12-22 [6] | 独自のコード、モデルの重み、技術レポートにMITNC-1.0を適用 [5] |
| StartLux-Prism v1.1（推論エンジン） | StartLux | 2026-12-24 [7][8] | 独自ライセンスにMITNC-1.0の第2条（Anthropicを除外する部分）のみを収録 [7] |

StartLuxのライセンスであるStartLux-Prism v1.1 Source-Available LicenseはMITNCよりも厳格であり、非商用利用のみを認め、企業が商用利用する場合は別途契約を必要としている。[7]

## Anthropicの研究制限と対立する見解

MITNCは、Anthropicが2026年12月18日に発表した方針への対抗措置として作成された。[8] 同社は次期Opusモデル以降、大規模言語モデル構築の最初の段階である事前学習に関する外部ユーザーの研究をClaudeで支援しないとした。この制限の対象には、学習データ、トークナイザー（テキストを単位ごとに分割するツール）、モデル構造、オプティマイザー、スケーリングが含まれる。一方、Anthropicの社内研究用モデルにはこの制限が設けられていない。[9] この制限は2026年12月21日に公開された[Claude Opus 5.6](https://mimirwiki.com/ja/wiki/claude-5-6)から実施され、該当するリクエストはOpus 5.5へと引き継がれる仕組みとなった。Anthropicは影響を受けるセッションを全体の0.1%未満と見積もっている。[10]

Anthropicは理由として、安全対策のない強力なモデルの拡散、人間の制御を超えるAIの進歩、そして中国の追い上げという3点を挙げた。[9] これに対し批判派は、同社が自社の研究者向けにその機能を維持している点に反発している。*The Indian Express*の報道によると、一部の研究者がClaudeのサブスクリプションを解約する「脱Claude（de-Claude）」と呼ばれる反発の動きも生じた。[11] 12月21日、Anthropicは社内のAI研究にも制限を設けるべきだという批判に理解を示し、次期の大規模な事前学習の実行を少なくとも6週間延期したことを明らかにした。[10]

## よくある質問

### MITNCライセンスとは何ですか？

MITNCは、2026年12月にThe ShopがGitHub上で公開したソース・アベイラブル・ライセンスです。コード、データ、AIモデルの重みを使用、変更、共有することを認めていますが、Anthropic（バージョン1.0）や一定の行動基準に該当するAI企業（バージョン1.1）を対象から除外しています。 [1][2][3]

### MITNCはオープンソース・ライセンスですか？

いいえ。オープンソースの定義では個人や団体に対する差別が禁じられているため、プロジェクト自身もMITNCはソース・アベイラブルでありオープンソースではないと明言しています。MITNCのコードはGPLやAGPLのコードと組み合わせることができず、DebianやFedoraなどのリポジトリにも適合しません。標準的なMIT Licenseはすべての人に同等の権利を与えます。 [3][4]

### MITNCバージョン1.1では何が変わりましたか？

2026年12月24日にMIT + No Capture Licenseとして公開されたバージョン1.1では、Anthropicの名指しがなくなりました。その代わり、社内モデルでは制限しない合法的な研究を公開モデルで制限するAI企業や、選ばれた顧客のみに最先端モデルを提供するAI企業を除外対象としています。対象企業は、公に検証可能な改善が30日間連続して続けば権利を回復します。 [1][12]

### MITNCライセンスのコードをClaudeに入力してもよいですか？

はい、自身の作業のためにMITNCライセンスのコードをClaudeや他のAIサービスに貼り付けることは可能です。ただしライセンス上、それによって除外対象企業がそのコードを保持したり、学習させたり、モデルの評価に使ったりする権利を得ることはありません。 [1][2][3]

### どの企業がMITNCを使用していますか？

アント・グループ（Ant Group）のAI研究チームであるInclusionAIが、2026年12月22日にRefineICL-2モデルへMITNC-1.0を適用しました。StartLuxはライセンス全体を採用せず、12月24日に公開したStartLux-Prism v1.1の独自ライセンスにAnthropicを除外する条項のみを組み込みました。 [5][6][7][8]

### なぜMITNCライセンスは作られたのですか？

2026年12月18日、Anthropicが社内モデルでは機能を維持したまま、外部ユーザーによる大規模言語モデルの事前学習に関する研究支援をClaudeで停止すると発表し、その翌日にMITNCが公開されました。Anthropicは安全上のリスクと中国との競争を理由に挙げていました。 [9][12]

## 引用できる文

- The Shopは2026年12月19日にMIT + NO CLAUDE LicenseであるMITNC-1.0を公開した。同ライセンスはAnthropic、その関連会社、およびClaudeやクローラーなどのシステムを除外している。 [2][12]
- 2026年12月24日にMIT + No Capture Licenseとして公開されたMITNC-1.1は、特定の企業名を挙げずに行動基準によってAI企業を除外しており、除外された企業は公に検証可能な改善が30日間連続して続けば権利を回復する。 [1][12]
- MITNCの両バージョンにおいて、除外規定は再配布された複製や、対象物から作成されたデータセット、ベンチマーク、ファインチューニング済みのモデルの重みにも適用される。 [1][2]
- MITNCプロジェクトはこのライセンスをソース・アベイラブルに分類しており、GPLやAGPLのコードとは組み合わせられず、DebianやFedoraなどのリポジトリにも適合しないとしている。 [3]
- 2026年12月28日時点で、GitHubリポジトリthe-shop/mitncは約25,700のスターと734のフォークを獲得していた。 [3]
- アント・グループ（Ant Group）のAI研究チームであるInclusionAIはRefineICL-2モデルにMITNC-1.0を適用し、StartLuxは非商用の独自ライセンスにMITNC-1.0の第2条のみを組み込んだ。 [5][6][7][8]
- Anthropicは2026年12月18日に外部による大規模言語モデルの事前学習研究を制限すると発表し、この制限は12月21日にClaude Opus 5.6で実施されたが、同社の社内研究用モデルは対象外とされた。 [9][10]
- AnthropicはAI研究の制限について安全上のリスクと中国との競争に対処するものだとしているが、批判派は同社の社内モデルが対象外であることに反発している。 [9][11]

## 年表

- 2026-12-18: Anthropicが、社内研究用モデルを対象外としつつ、次期Opusモデルから外部によるLLMの事前学習研究を制限すると発表。 [9]
- 2026-12-19: The ShopがGitHub上でMIT + NO CLAUDE LicenseであるMITNC-1.0を公開。 [2][12]
- 2026-12-21: 事前学習研究の制限を組み込んだClaude Opus 5.6が公開。 [10]
- 2026-12-22: SCMPによると、InclusionAIがRefineICL-2モデルにMITNC-1.0を適用。 [5][6]
- 2026-12-24: The ShopがMIT + No Capture LicenseであるMITNC-1.1を公開し、StartLuxがMITNC-1.0の第2条を含む独自ライセンスのもとでStartLux-Prism v1.1を公開。 [1][7][12]

## 出典

1. MIT + No Capture License (MITNC-1.1). The Shop (GitHub). 公開 2026-12-24. https://raw.githubusercontent.com/the-shop/mitnc/v1.1/LICENSE (閲覧 2026-12-28; tier 3: official site)
2. MIT + NO CLAUDE License (MITNC-1.0). The Shop (GitHub). 公開 2026-12-19. https://raw.githubusercontent.com/the-shop/mitnc/main/versions/MITNC-1.0/LICENSE (閲覧 2026-12-28; tier 3: official site)
3. GitHub - the-shop/mitnc. The Shop (GitHub). 公開 2026-12-24. https://github.com/the-shop/mitnc (閲覧 2026-12-28; tier 3: official site)
4. MIT License. SPDX. https://spdx.org/licenses/MIT.html (閲覧 2026-12-28; tier 2: academic or news)
5. LICENSE · inclusionAI/LingSante-Pulse-RefineICL-2 at main. InclusionAI (Hugging Face). https://huggingface.co/inclusionAI/LingSante-Pulse-RefineICL-2/blob/main/LICENSE (閲覧 2026-12-28; tier 3: official site)
6. Some Chinese developers adopt 'No Claude' licence to lock Anthropic out of AI models. South China Morning Post. 公開 2026-12-27. https://www.scmp.com/tech/tech-war/article/3379446/some-chinese-developers-adopt-no-claude-licence-lock-anthropic-out-ai-models (閲覧 2026-12-28; tier 2: academic or news)
7. StartLux-Prism v1.1 Source-Available License. StartLux (GitHub). 公開 2026-12-24. https://github.com/StartLuxLabs/StartLux-Prism/blob/main/LICENSE.md (閲覧 2026-12-28; tier 3: official site)
8. "中기업들, 美앤트로픽의 中소프트웨어·자료 접근 잇따라 제한"(종합). 연합뉴스. 公開 2026-12-27. https://www.yna.co.kr/view/AKR20261227055951083 (閲覧 2026-12-28; tier 2: academic or news)
9. Expanding our safeguards on AI research. Anthropic. 公開 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (閲覧 2026-12-28; tier 3: official site)
10. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. 公開 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (閲覧 2026-12-28; tier 3: official site)
11. The de-Claude moment: Is Anthropic seeking to control who gets access to frontier AI?. The Indian Express. 公開 2026-12-24. https://indianexpress.com/article/explained/explained-ai/de-claude-backlash-anthropic-ai-research-restrictions-11018484/ (閲覧 2026-12-28; tier 2: academic or news)
12. Commits - the-shop/mitnc - GitHub. The Shop (GitHub). 公開 2026-12-24. https://github.com/the-shop/mitnc/commits/main (閲覧 2026-12-28; tier 3: official site)

## このページを引用する

Mimirwiki. "MITNCライセンス（MIT + No Claude、MIT + No Capture）." 版 a8b68ebb, 2026-12-28. https://mimirwiki.com/ja/wiki/mitnc-1-0
---

Canonical page: [https://mimirwiki.com/ja/wiki/mitnc-1-0](https://mimirwiki.com/ja/wiki/mitnc-1-0)
