---
title: "Etched"
subtitle: "特化型推論用ASICとラックスケール・クラスターを設計する米国のAIチップ・スタートアップ"
canonical_url: https://mimirwiki.com/ja/wiki/etched
language: ja
page_class: entity
revision_sha256: 061aa09b929ff188b7d162ac0779dd3f90d6275725d18666bab85b1435de6271
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/etched.md
  txt: https://mimirwiki.com/ja/wiki/etched.txt
  json: https://mimirwiki.com/ja/wiki/etched.json
  jsonld: https://mimirwiki.com/ja/wiki/etched.jsonld
translations:
  en: https://mimirwiki.com/wiki/etched
  ko: https://mimirwiki.com/ko/wiki/etched
  zh: https://mimirwiki.com/zh/wiki/etched
  es: https://mimirwiki.com/es/wiki/etched
  de: https://mimirwiki.com/de/wiki/etched
  fr: https://mimirwiki.com/fr/wiki/etched
  pt: https://mimirwiki.com/pt/wiki/etched
  ru: https://mimirwiki.com/ru/wiki/etched
  it: https://mimirwiki.com/it/wiki/etched
  hi: https://mimirwiki.com/hi/wiki/etched
  ar: https://mimirwiki.com/ar/wiki/etched
---

> Canonical page: [https://mimirwiki.com/ja/wiki/etched](https://mimirwiki.com/ja/wiki/etched)

# Etched

> Etchedは米国カリフォルニア州サンノゼに本社を置くAIチップ企業で、TSMC N4P (4nm) 製の推論用シリコン「Sohu」と、ラックスケールのフロンティア推論クラスターを開発しています。Jane Street、Sequoia、SK hynixなどの支援を受け、2026年8月の資金調達で評価額は210億ドルに達しました。2026年12月18日には、OpenAIがKimi-K3のGated MLAカーネルをEtchedのハードウェア上で調整し、28時間でルーフラインの97%に到達したと報告し、注目を集めました。

Etchedは2022年に設立された、カリフォルニア州サンノゼに本社を置くAI半導体企業で、特化型の推論チップとラックスケール・システムを設計しています。2026年8月には、初のラックをJane Streetに出荷したと発表するとともに、評価額210億ドルで7億ドルの資金調達ラウンドを発表しました。2026年12月18日、OpenAIはEtchedのハードウェア上での自動カーネル最適化の結果を報告しました。

**別名:** Etched.ai, Sohu

## 主要な事実

- **設立 / 本社所在地:** 2022年 / カリフォルニア州サンノゼ [4]
- **初のラック出荷:** 2026-08-18 (Jane Street) [4]
- **直近で公表された評価額:** 210億ドル（7億ドルの調達、2026年8月） (時点 2026-08-18) [4]
- **シリコンの製造プロセス:** TSMC N4P (4nm) [5]
- **12月18日のKimi-K3カーネルの結果:** 28時間でルーフラインの97% (時点 2026-12-18) [1]

## ファクトシート

- **会社名:** Etched [5]
- **設立:** 2022年 [6]
- **創業者:** Gavin Uberti、Chris Zhu、Robert Wachen [7]
- **本社所在地:** 3155 Olsen Dr, San Jose, CA [4]
- **主力製品:** フロンティア推論クラスターおよびASIC（Sohu） [5]
- **製造プロセス:** TSMC N4P (4nm) [5]
- **従業員規模:** 400名以上のエンジニア (時点 2026-12-20) [5]
- **評価額（2026年8月）:** 210億ドル（Jane Street主導による7億ドル） (時点 2026-08-18) [4]
- **主要顧客・投資家:** Jane Street、Sequoia、a16z、SK hynix [6]

## Etchedの概要と推論ハードウェアへの注力

Etchedは2022年に、Gavin Uberti、Chris Zhu、Robert Wachenの3名によって創業されました（元Cypress Semiconductor CTOのMark Rossも参加）。本社は米国カリフォルニア州サンノゼのOlsen Drive 3155に置かれています。[4][6][7] 同社の主力ASICであるSohuは、当初TSMCの4nmプロセス（N4P）を用いたTransformer推論を対象としていました。[5][7]

2026年7月、共同創業者兼COOのRobert Wachenは、TechCrunchに対し、Etchedは単体チップではなくラックスケール・システムを販売しており、そのシステムはDeepSeekやQwenなどのMixture of Experts（MoE）モデルや、Mambaのような非Transformer設計のモデルも稼働できると語りました。[6] 公式サイトによると、Etchedは2026年初頭にTSMC N4Pで製造されたA0シリコンを受け取ったこと、[NVIDIA](https://mimirwiki.com/ja/wiki/nvidia)、Google TPU、ブロードコム、[SK hynix](https://mimirwiki.com/ja/wiki/sk-hynix)、TSMCなどの出身者を含む400名以上のエンジニアを擁していること、そして10億ドル相当の顧客需要に応えるためラックスケール製品を検証していることを明らかにしています。[5]

## Etchedの資金調達ラウンドと初のラック出荷

Etchedは2024年から2026年にかけて、公表された複数の資金調達ラウンドを通じて急速に規模を拡大しました。[4][6][7]

| 日付 | 公表されたマイルストーン | 調達額 / 評価額 | リード投資家・主な投資家 |
| --- | --- | --- | --- |
| 2024-06-25 | シリーズA | 1億2000万ドル（累計調達額1億2536万ドル） | Primary Venture Partners、Positive Sum [7] |
| 2025-12 | その後の資金調達 | 5億ドル / 評価額50億ドル | TechCrunchによる報道 [6] |
| 2026-07-23 | シリーズC | 3億ドル / 評価額103億ドル | Sequoia（a16z、SK hynix、Jane Streetも参加） [6] |
| 2026-08-18 | Jane Streetへの初のラック出荷 | 7億ドル / 評価額210億ドル | Jane Street（Kleiner Perkins、Sequoia、a16z、Blackstoneも参加） [4] |

このほか、Etchedのホームページには、戦略的投資者VentureTech Allianceによる出資を含む、非公表の4回の資金調達で合計8億ドルを調達したことも記載されています。[5]

## EtchedとOpenAIによる2026年12月のカーネル最適化の結果

2026年12月18日、[OpenAI](https://mimirwiki.com/ja/wiki/openai)とEtchedは共同の取り組みを発表しました。この取り組みでは、OpenAIのモデルがEtchedのアーキテクチャとプログラミング・モデルに関するドキュメントのみを用いて、低レベルの推論カーネルを自動的に記述・調整しました。これらのドキュメントはモデルの学習データには含まれていませんでした。[1][2]

| ワークロード / カーネル（2026年12月18日） | 報告された結果 | 所要時間 / 数値精度 |
| --- | --- | --- |
| Kimi-K3 Gated MLAカーネル（ゼロから作成） | ルーフラインの97% | 28時間、コサイン類似度0.999超 [1] |
| Kimi-K3 2.8Tのプレフィル・スループット（チップあたり） | エンジニアが最適化した版と比べて+14.21% | 30時間、コサイン類似度0.999超 [1] |
| [DeepSeek](https://mimirwiki.com/ja/wiki/deepseek)-V3.1 671Bのデコード | +27%（C=1）、+49%（C=16）、+116%（C=256） | KLダイバージェンス0.015以下 [1] |
| Kimi KDAデコード・カーネル（C=8） | エンジニアのベースラインと比べて+21.25% | エンジニアのベースラインとの相対値 [1] |

ルーフライン（Roofline）とは、チップの演算性能とメモリ帯域幅の制約を前提に、特定のワークロードで理論上達成可能な性能の上限を見積もる指標です。[1][2] TokenPostは、Moonshot AIのKimi-K3（2026年7月公開）のパラメータ数が2.8兆であることに言及したうえで、97%という数値は1つのカーネル、1つのモデル、1つのチップ・アーキテクチャに関するものだと強調しています。[2]

## Etchedの実験の限界と未確認事項

2026年12月18日のOpenAIとEtchedの公表内容は、初期の第1世代ハードウェア上でのカーネル最適化について、ベンダー自身が計測した結果を報告したものです。モデル全体のエンドツーエンドのスループットを測定したベンチマークではありません。[1][2] 2026年12月20日時点では、第三者による独立した再現、報告された以外のオペレーターへの一般化、量産段階における商用性能は、いずれも確認されていません。[1][2][3]

## よくある質問

### Etchedは何を製造していますか？

Etchedは、特化型AI推論ASIC（当初の名称はSohu、TSMC N4P上に構築）と、フロンティア推論向けのラックスケール・クラスター一式を設計しています。初期の報道ではTransformerに焦点が当てられていましたが、同社はそのシステムがMixture of Experts（MoE）モデルや、Mambaのような非Transformerアーキテクチャのモデルも稼働できると説明しています。 [5][6][7]

### 2026年12月18日にOpenAIとEtchedは何を発表しましたか？

OpenAIは、モデルがEtchedのドキュメント（学習データには含まれていないもの）を読み込んで、Kimi-K3 Gated MLAカーネルを記述したところ、28時間でルーフラインの97%に到達したと報告しました。また、Kimi-K3 2.8Tのプレフィル・スループットを30時間で14.21%向上させ、DeepSeek-V3.1 671Bのデコードを同時実行数に応じて27%から116%高速化したとしています。 [1][2]

### ルーフラインの97%は、モデル全体の速度がピーク性能の97%であることを意味しますか？

いいえ。ルーフラインとは、演算性能とメモリ帯域幅の制約を前提とした、特定の演算に対する理論上の上限です。報告された97%という数値は、Etchedのハードウェア上でのKimi-K3のGated MLAカーネル1つに関するものであり、モデル全体のエンドツーエンドのスループットを示すものではありません。 [1][2]

### Etchedの最新の公表された資金調達とラック出荷のマイルストーンは何ですか？

2026年8月18日、Etchedは初のラックをJane Streetに出荷したと発表し、Jane Street主導で評価額210億ドル、7億ドルの資金調達を行ったことを明らかにしました。これは、2026年7月に報じられた、評価額103億ドルでの3億ドルのシリーズCに続くものです。 [4][6]

## 引用できる文

- Etchedは2022年に設立され、カリフォルニア州サンノゼに本社を置いています。TSMC N4Pの推論チップとラックスケール・クラスターを開発しています。 [4][5][6]
- 2026年8月18日、Etchedは初のラックをJane Streetに出荷し、評価額210億ドルで7億ドルを調達しました。 [4]
- 2026年7月、TechCrunchは、Etchedが評価額103億ドルでSequoia主導の3億ドルのシリーズCを完了し、SK hynixとJane Streetも参加したと報じました。 [6]
- 2026年12月18日、OpenAIは、モデルがEtchedのハードウェア向けにKimi-K3 Gated MLAカーネルを作成し、28時間でルーフラインの97%に到達したと報告しました。 [1][2]
- OpenAIは、エンジニアが最適化したKimi-K3 2.8Tに対して30時間でプレフィル・スループットを14.21%向上させたと報告しました。また、DeepSeek-V3.1 671Bのデコードは、27%（C=1）、49%（C=16）、116%（C=256）向上したと報告しています。 [1]
- ルーフラインの97%という結果は、単一のGated MLAカーネルの実験に当てはまるものであり、独立した再現性や、量産段階のモデル全体のスループットを立証するものではありません。 [1][2]

## 年表

- 2022: Etchedは、特化型AI推論チップを開発するために設立される。 [6][7]
- 2024-06-25: Etchedは、TSMC 4nm上でSohu Transformer ASICを開発するため、1億2000万ドルのシリーズAを完了する。 [7]
- 2026-07-23: Etchedは、Sequoia主導で評価額103億ドルの3億ドルのシリーズCを完了する。 [6]
- 2026-08-18: Etchedは、Jane Streetへの初のラック出荷を行い、評価額210億ドルで7億ドルを調達する。 [4]
- 2026-12-18: OpenAIとEtchedは、Kimi-K3 Gated MLAカーネルでルーフラインの97%に到達した自動カーネル最適化の結果を報告する。 [1][2]

## 出典

1. From better models to faster inference with Etched. OpenAI. 公開 2026-12-18. https://openai.com/index/faster-inference-with-etched/ (閲覧 2026-12-20; tier 3: official site)
2. OpenAI Says Models Tuned Kimi-K3 Kernel to 97% of Roofline. TokenPost. 公開 2026-12-18. https://www.tokenpost.com/news/technology/78607 (閲覧 2026-12-20; tier 2: academic or news)
3. OpenAI models tune an Etched chip kernel to 97% of peak in 28 hours. Dealroom News. 公開 2026-12-19. https://dealroom.co/news/183494-openai-models-tune-an-etched-chip-kernel-to-97-of-peak-in-28-hours/ (閲覧 2026-12-20; tier 2: academic or news)
4. From Zero to One. Etched. 公開 2026-08-18. https://www.etched.com/progress/from-zero-to-one (閲覧 2026-12-20; tier 3: official site)
5. Etched. Etched. https://www.etched.com/ (閲覧 2026-12-20; tier 3: official site)
6. AI chip startup Etched defies skeptics, hits $10.3B valuation from big-name investors. TechCrunch. 公開 2026-07-23. https://techcrunch.com/2026/07/23/ai-chip-startup-etched-defies-skeptics-hits-10-3b-valuation-from-big-name-investors/ (閲覧 2026-12-20; tier 2: academic or news)
7. Etched is building an AI chip that only runs one type of model. TechCrunch. 公開 2024-06-25. https://techcrunch.com/2024/06/25/etched-is-building-an-ai-chip-that-only-runs-transformer-models/ (閲覧 2026-12-20; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Etched." 版 061aa09b, 2026-12-20. https://mimirwiki.com/ja/wiki/etched
---

Canonical page: [https://mimirwiki.com/ja/wiki/etched](https://mimirwiki.com/ja/wiki/etched)
