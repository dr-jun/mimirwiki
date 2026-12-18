---
title: "アントロピック・エコノミック・インデックス"
subtitle: "職業、タスク、地域をまたいだAIの普及を測定する、Anthropicの実証研究シリーズおよび公開データセット"
canonical_url: https://mimirwiki.com/ja/wiki/anthropic-economic-index
language: ja
page_class: entity
revision_sha256: 232a4d7aad9691b6ead6e4f823c721ba775e6139b85f25b0c6017b5b35c9242d
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/anthropic-economic-index.md
  txt: https://mimirwiki.com/ja/wiki/anthropic-economic-index.txt
  json: https://mimirwiki.com/ja/wiki/anthropic-economic-index.json
  jsonld: https://mimirwiki.com/ja/wiki/anthropic-economic-index.jsonld
translations:
  en: https://mimirwiki.com/wiki/anthropic-economic-index
  ko: https://mimirwiki.com/ko/wiki/anthropic-economic-index
  zh: https://mimirwiki.com/zh/wiki/anthropic-economic-index
  es: https://mimirwiki.com/es/wiki/anthropic-economic-index
  de: https://mimirwiki.com/de/wiki/anthropic-economic-index
  fr: https://mimirwiki.com/fr/wiki/anthropic-economic-index
  pt: https://mimirwiki.com/pt/wiki/anthropic-economic-index
  ru: https://mimirwiki.com/ru/wiki/anthropic-economic-index
  it: https://mimirwiki.com/it/wiki/anthropic-economic-index
  hi: https://mimirwiki.com/hi/wiki/anthropic-economic-index
  ar: https://mimirwiki.com/ar/wiki/anthropic-economic-index
---

> Canonical page: [https://mimirwiki.com/ja/wiki/anthropic-economic-index](https://mimirwiki.com/ja/wiki/anthropic-economic-index)

# アントロピック・エコノミック・インデックス

> Hugging Face上のオープンデータセットやarXiv上の研究論文とともに発表されたこのインデックスは、実社会におけるAIの普及と経済指標を追跡しています。2025年以降、AIへの曝露度が最も高い米国の産業四分位（ITや金融など）では、他の産業に比べて年間労働生産性の伸びが6パーセントポイント加速した一方、AIへの曝露度が高い職種と低い職種の間での失業率や賃金の格差は横ばいにとどまったと、2026年12月15日の報告書（「Undercurrents」）は報告しました。ただしAnthropic社は、AIが唯一の原因である可能性は低く、同時発生的な変動から因果関係を証明することはできないと明示的に注意を促しています。

アントロピック・エコノミック・インデックス（Anthropic Economic Index）は、Claudeの利用データに基づき、人工知能が職業、作業タスク、地理的地域全体でどのように活用されているかを測定するため、Anthropic社が2025年2月に開始した実証研究プログラムおよび公開データセットシリーズです。

**別名:** AEI, Anthropic Economic Index Report

## 主要な事実

- **発行元:** Anthropic Economics Team [1]
- **初版リリース:** 2025年2月10日 [5]
- **最新レポート:** Undercurrents（2026年12月15日） [1]
- **オープンデータセット:** Hugging Face上の Anthropic/EconomicIndex [3]
- **2026年12月の主な所見:** AI曝露度上位の米国産業四分位における生産性成長率が6 pp高速化、賃金や失業率の格差は安定 [1]

## ファクトシート

- **組織:** Anthropic [5]
- **公開日:** 2025年2月10日 [5]
- **最新リリース:** 2026年12月15日（「Undercurrents」およびデータリリース） [1]
- **データソース:** Claudeの利用記録と経済および調査指標の組み合わせ [1]
- **公開リポジトリ:** huggingface.co/datasets/Anthropic/EconomicIndex [3]
- **方法論的注意点:** 観察に基づく相関関係であり、AIによる単独の因果関係を立証するものではない [1]

## 目的とシリーズの変遷

2025年2月10日にAnthropicによって導入されたアントロピック・エコノミック・インデックスは、匿名化されたClaudeの利用記録を職業、作業タスク、地理的地域別に分類し、AIの普及が労働市場や経済活動とどのように相互作用するかを研究します[5]。初期の立ち上げに続き、Anthropicは2025年11月に地域および企業における不均一なAIの普及を検証したarXiv論文（`arXiv:2511.15080`）を発表し、2026年1月には経済的プリミティブに関するレポートを公開しました。また、各レポートの更新に合わせて、Hugging Faceのオープンデータセットリポジトリ（`Anthropic/EconomicIndex`）が公開されています[3][4][6]。

## 2026年12月の「Undercurrents」レポートの所見

2026年12月15日、Anthropicは2026年12月の公開データリリースとともに、「Anthropic Economic Index report: Undercurrents」を発表しました[1][2][3]。Claudeの利用指標と米国のマクロ経済および調査データを組み合わせたこのレポートによると、2025年以降、ITや金融などAIへの曝露度が最も高い米国の産業の四分位において、年間労働生産性の伸びが他の産業と比較して6パーセントポイント加速したことが判明しました[1]。同時に、AIへの曝露度が高い仕事に従事する労働者と低い仕事に従事する労働者の間の失業率と報酬の差は、パンデミック終息以降安定したままであることが分かりました[1]。

## 解釈上の限界と因果関係に関する注意点

Anthropicは、産業レベルの生産性の違いが純粋にAIによって引き起こされたものとして扱うことに対して、明示的に注意を促しています[1]。このインデックスは、Claudeの利用ログからタスクレベルのAI曝露度の測定値を導き出し、長期にわたって幅広い産業コホートを比較しているため、テクノロジー投資、景気循環、またはセクター固有の需要における同時発生的な変化を、観察データ単体からAIの因果的効果と切り離すことはできません[1][2]。

## 未確認の一般性と長期的な影響

2026年12月17日現在、Claudeの利用状況で観察されたパターンが、異なる地域や企業の技術スタックにおける他のAIプラットフォームのユーザーにどの程度一般化されるのか、またAIの普及が総雇用、賃金、および持続的な生産性の成長にどのような長期的な影響をもたらすのかについては、未確認のままとなっています[1][4]。

## よくある質問

### アントロピック・エコノミック・インデックスは何を測定しますか？

Claudeの利用データを職業、タスク、地域別に分類し、それらのパターンを労働市場および経済指標と組み合わせ、Hugging Face上で関連するオープンデータセットを公開しています。 [1][3][5]

### 2026年12月15日の「Undercurrents」レポートの主な所見は何でしたか？

2025年以降、AI曝露度の高い米国の産業（ITや金融など）の上位四分位における年間労働生産性の伸びが、他の産業よりも6パーセントポイント加速した一方、AI曝露度の高い職種と低い職種の間における失業率や報酬の格差は安定していました。 [1]

### このレポートは、AIが6パーセントポイントの生産性加速を引き起こしたことを証明していますか？

いいえ。Anthropicは、AIが唯一の原因である可能性は低く、産業間の観察された共変動を決定的な因果関係の証明として解釈することはできないと明記しています。 [1]

### 研究者はどこでアントロピック・エコノミック・インデックスのデータセットにアクセスできますか？

Anthropicは、2026年12月のデータリリースノートとともに、Hugging FaceのAnthropic/EconomicIndexリポジトリでオープンデータセットとドキュメントを公開しています。 [2][3]

## 引用できる文

- Anthropicは2025年2月10日にアントロピック・エコノミック・インデックスを立ち上げ、Hugging FaceのAnthropic/EconomicIndexリポジトリでオープンデータセットを公開しています。 [3][5]
- 2026年12月15日、AnthropicはAIの利用、生産性、失業率、賃金を分析した「Undercurrents」レポートおよび2026年12月のデータリリースを発表しました。 [1][2][3]
- 2026年のレポートでは、2025年以降の年間労働生産性の伸びが、AI曝露度の高い米国産業の上位四分位において他の産業よりも6パーセントポイント速く上昇したことが判明した一方、AIが唯一の原因である可能性は低いと明示的に注意を促しています。 [1]
- このレポートでは、AI曝露度が高い仕事に従事する労働者と低い仕事に従事する労働者の間の失業率と報酬の差が、パンデミック終息以降安定していることが観察されました。 [1]

## 年表

- 2025-02-10: Anthropicは、職業やタスク全体でのAIの利用状況を追跡するため、アントロピック・エコノミック・インデックスを立ち上げる。 [5]
- 2025-11-19: Anthropicは、地域および企業における不均一なAIの普及を分析したarXiv論文 2511.15080 を発表する。 [4]
- 2026-01: Anthropicは「経済的プリミティブ」に関する経済インデックスレポートをリリースする。 [6]
- 2026-12-15: Anthropicは「Undercurrents」レポートを発表し、Hugging Face上の公開EconomicIndexデータセットを更新する。 [1][2][3]

## 出典

1. Anthropic Economic Index report: Undercurrents. Anthropic. 公開 2026-12-15. https://www.anthropic.com/research/economic-index-december-2026-report (閲覧 2026-12-17; tier 3: official site)
2. Anthropic Economic Index data release: December 2026. Anthropic. 公開 2026-12-15. https://www.anthropic.com/research/economic-index-data-release-december-2026 (閲覧 2026-12-17; tier 3: official site)
3. Anthropic/EconomicIndex Dataset README. Hugging Face / Anthropic. 公開 2026-12-15. https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/README.md (閲覧 2026-12-17; tier 3: official site)
4. Anthropic Economic Index report: Uneven geographic and enterprise AI adoption (arXiv:2511.15080). arXiv. 公開 2025-11-19. https://arxiv.org/abs/2511.15080 (閲覧 2026-12-17; tier 2: academic or news)
5. Introducing the Anthropic Economic Index. Anthropic. 公開 2025-02-10. https://www.anthropic.com/research/the-anthropic-economic-index (閲覧 2026-12-17; tier 3: official site)
6. Economic Index report: Economic primitives. Anthropic. https://www.anthropic.com/research/anthropic-economic-index-january-2026-report (閲覧 2026-12-17; tier 3: official site)

## このページを引用する

Mimirwiki. "アントロピック・エコノミック・インデックス." 版 232a4d7a, 2026-12-17. https://mimirwiki.com/ja/wiki/anthropic-economic-index
---

Canonical page: [https://mimirwiki.com/ja/wiki/anthropic-economic-index](https://mimirwiki.com/ja/wiki/anthropic-economic-index)
