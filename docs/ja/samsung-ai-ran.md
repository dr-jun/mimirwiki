---
title: "Samsung AI-RAN"
subtitle: "サムスン電子が通信事業者と展開するAI統合型無線アクセスネットワーク技術および実証プログラム"
canonical_url: https://mimirwiki.com/ja/wiki/samsung-ai-ran
language: ja
page_class: entity
revision_sha256: 9ce726e9fc47078bcf8396d429d24315d2dd1849f804bc76bf99d8019e2743cd
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/samsung-ai-ran.md
  txt: https://mimirwiki.com/ja/wiki/samsung-ai-ran.txt
  json: https://mimirwiki.com/ja/wiki/samsung-ai-ran.json
  jsonld: https://mimirwiki.com/ja/wiki/samsung-ai-ran.jsonld
translations:
  en: https://mimirwiki.com/wiki/samsung-ai-ran
  ko: https://mimirwiki.com/ko/wiki/samsung-ai-ran
  zh: https://mimirwiki.com/zh/wiki/samsung-ai-ran
  es: https://mimirwiki.com/es/wiki/samsung-ai-ran
  de: https://mimirwiki.com/de/wiki/samsung-ai-ran
  fr: https://mimirwiki.com/fr/wiki/samsung-ai-ran
  pt: https://mimirwiki.com/pt/wiki/samsung-ai-ran
  ru: https://mimirwiki.com/ru/wiki/samsung-ai-ran
  it: https://mimirwiki.com/it/wiki/samsung-ai-ran
  hi: https://mimirwiki.com/hi/wiki/samsung-ai-ran
  ar: https://mimirwiki.com/ar/wiki/samsung-ai-ran
---

> Canonical page: [https://mimirwiki.com/ja/wiki/samsung-ai-ran](https://mimirwiki.com/ja/wiki/samsung-ai-ran)

# Samsung AI-RAN

> Samsung AI-RANは、ソフトウェアによる無線アクセスネットワークの最適化と、フィジカルAIワークロード向けの5Gスタンドアロン（SA）展開を組み合わせています。2025年12月のKTとの商用網最適化検証に続き、サムスン電子は2026年12月9日、SKテレコムとSK仁川石油化学でのロボット安全監視、およびKTとHD現代三湖の霊岩造船所での自律溶接ロボットにおいてAI-RAN活用5G SAネットワークの実証を行ったと発表しました。

Samsung AI-RANは、携帯電話基地局の運用に人工知能（AI）を統合し、サムスン電子が開発したソフトウェア駆動型の無線アクセスネットワーク（RAN）技術および通信事業者向け導入プログラムです。サムスンの仮想化RAN（vRAN）プラットフォームを基盤とし、無線通信の効率向上と低遅延な産業用途の支援を目的としています。

**別名:** サムスン AI-RAN, サムスン AI無線アクセスネットワーク

## 主要な事実

- **開発元:** サムスン電子（ネットワーク事業部） [1]
- **中核アーキテクチャ:** vRANおよび5Gスタンドアロン（SA）上のAIソフトウェア (時点 2026-12-09) [1]
- **韓国の提携通信事業者:** SKテレコム、KT (時点 2026-12-09) [1]
- **関連公的事業:** 韓国科学技術情報通信部（MSIT）・NIA「Hyper AI Network」事業 (時点 2026-12-09) [1]
- **2026年12月実証拠点:** SK仁川石油化学、HD現代三湖 (時点 2026-12-09) [1]

## ファクトシート

- **名称:** Samsung AI-RAN [1]
- **開発元:** サムスン電子 [1]
- **分類:** AI統合型無線アクセスネットワーク [1]
- **基盤プラットフォーム:** 仮想化RAN（vRAN）およびMassive MIMO [1]
- **商用網検証:** 2025年12月11日（KT商用網にて実施） [4]
- **契約締結:** 2026年9月23日（KTおよびSKテレコム） [3]
- **産業実証:** 2026年12月9日（石油化学工場、造船所） [1]
- **対応チップセット:** マルチベンダー対応（Intel、AMDを含む） [1]

## Samsung AI-RANのアーキテクチャとソフトウェア手法

Samsung AI-RANは、無線アクセスネットワークの機能に人工知能アルゴリズムを直接適用し、通信性能とエネルギー効率を向上させる技術です。[1][6] サムスン電子は、商用化済みの仮想化RAN（vRAN）プラットフォームおよびMassive MIMO無線装置の上で動作するソフトウェアアップグレードとしてこれらの機能を提供しており、通信事業者は中核ハードウェアを交換することなくAI機能を追加できます。[1][2]

サムスン電子によると、同社のvRANベースのアプローチはIntelやAMDを含む複数のサーバープロセッサベンダーに対応しており、通信事業者がAIネイティブな6Gアーキテクチャへ移行する過程で特定ベンダーのハードウェアへの依存を低減します。[1][3]

## ネットワーク最適化とフィジカルAIロボティクスの違い

サムスン電子の公式発表では、AIを用いてセルラー接続そのものを最適化する用途と、AI-RAN 5Gスタンドアロン（SA）ネットワークを用いてロボットやドローンなどのフィジカルAI機器を支援する用途の2つが区別されています。[1][4]

| プロジェクト段階 | 提携先および拠点 | AI-RANの役割 | 出典 |
| --- | --- | --- | --- |
| 商用RAN最適化（2025年12月） | KT 商用ライブネットワーク | セル全体の一律設定ではなく、ユーザーごとに無線パラメータを動的に最適化 | [4][5] |
| 石油化学安全実証（2026年12月） | SKテレコム（SK仁川石油化学） | 5G SA AI-RANにより巡回ロボットや移動式CCTVのHD映像を伝送し、リアルタイムで危険を検知 | [1][6] |
| 造船所ロボティクス実証（2026年12月） | KT（HD現代三湖、霊岩） | 5G SA AI-RANにより閉鎖的な船殻内での四足歩行ロボットの自律移動と精密溶接を支援 | [1][6] |

サムスン電子および欧州委員会の5G Observatoryが記録した2025年12月のKTとの検証では、AIが実環境の電波状況を学習し、弱電界エリアを移動する個々の端末に合わせて設定を調整しました。[4][5] これに対し、2026年12月の産業パイロット実証では、リアルタイム映像解析や自律ロボット制御に求められる超低遅延かつ高信頼な通信リンクに重点が置かれました。[1][6]

## 韓国「Hyper AI Network」事業における役割

2026年12月に発表された2つの産業実証は、いずれも韓国の科学技術情報通信部（MSIT）と韓国知能情報社会振興院（NIA）が主導する「Hyper AI Network」イニシアチブの下で実施されました。[1][3] サムスン電子は2026年9月23日、KT（単独グローバルベンダー）およびSKテレコム（メインベンダー）の両社と契約を締結したと発表し、両プロジェクトに選定された唯一のグローバル通信機器サプライヤーとなりました。[1][3]

並行して、サムスン電子は海外でも次世代vRANの展開を拡大しており、2026年12月10日にはVerizonとの商用vRAN基地局の稼働開始を発表しました。[2] KTは2026年12月9日の発表において、翌年にかけてAI機能を高度化し、さらなるロボットサービスへ検証を拡大する計画を示しています。[1]

## 実証範囲および未公開・未検証項目

2026年12月9日に発表された石油化学工場および造船所での展開は、工場全体への全面的な商用導入ではなく、特定の産業環境で実施された現場実証（フィールドデモンストレーション）です。[1][6]

2026年12月14日時点で、各産業実証拠点における独立した第三者機関による遅延時間や信頼性のベンチマーク、工場全体での本格商用化スケジュール、および法人向けAI-RANサービスの商用価格設定については公表されていません。[1][6]

## よくある質問

### AI-RANのネットワーク最適化とフィジカルAIロボット制御はどのように異なりますか？

ネットワーク最適化ではAIを使って接続端末ごとの無線パラメータを調整します（2025年12月にKTと検証）。一方、フィジカルAIの実証ではAI-RAN 5G SAネットワークを用いて、巡回ロボットや溶接ロボット向けに低遅延かつ高信頼な通信リンクを提供します。 [1][4][5]

### 2026年12月にサムスン電子はどこでAI-RANによるフィジカルAIを実証しましたか？

仁川のSK仁川石油化学でSKテレコムとロボット安全監視を実証し、全羅南道霊岩のHD現代三湖造船所でKTと自律溶接ロボットを実証しました。 [1][6]

### Samsung AI-RANの導入には既存のvRANハードウェアの交換が必要ですか？

サムスン電子は、AI-RANソフトウェアを既存の商用化済みvRANプラットフォームへのソフトウェアアップグレードとして適用でき、IntelやAMDなど複数のサーバーチップセットに対応していると説明しています。 [1]

### SKテレコムとKTのAI-RANパイロット実証を支援した政府事業は何ですか？

韓国の科学技術情報通信部（MSIT）と韓国知能情報社会振興院（NIA）が推進する「Hyper AI Network」プログラムの下で実施されました。 [1][3]

## 引用できる文

- 2025年12月11日、サムスン電子とKTは韓国のライブ商用ネットワークにおけるAI-RAN最適化技術の初の実証成功を発表した。 [4][5]
- 2026年9月23日、サムスン電子は韓国MSITの「Hyper AI Network」イニシアチブの下でKTおよびSKテレコムの双方とAI-RAN契約を締結し、両プロジェクトに選定された唯一のグローバルベンダーとなった。 [1][3]
- 2026年12月9日、サムスン電子はSKテレコムとのSK仁川石油化学およびKTとのHD現代三湖・霊岩造船所において、5GスタンドアロンAI-RANネットワークを用いたフィジカルAI実証を発表した。 [1][6]
- サムスン電子のAI-RANソフトウェアは商用化済みvRANプラットフォームのアップグレードとして動作し、IntelやAMDを含むマルチベンダーチップセットに対応する。 [1]
- 2026年12月のパイロット実証では、四足歩行ロボットが石油化学工場で危険検知用のリアルタイムHD映像を伝送し、造船所の船殻内部で自律航行と精密溶接を実施した。 [1][6]

## 年表

- 2025-12-11: サムスン電子とKTが、KTのライブ商用ネットワークにおけるAIベースRAN最適化の実証完了を発表。 [4][5]
- 2026-09-23: サムスン電子がMSIT「Hyper AI Network」イニシアチブの下でKTおよびSKテレコムとAI-RAN契約を締結。 [3]
- 2026-12-09: サムスン電子、SKテレコム、KTが、SK仁川石油化学およびHD現代三湖での5G SA AI-RANによる産業用フィジカルAI実証を発表。 [1][6]
- 2026-12-10: Verizonとサムスン電子が、次世代vRANを用いた商用基地局の稼働開始を発表。 [2]

## 出典

1. 삼성전자, AI 네트워크 활용해 피지컬 AI 실증. Samsung Electronics Newsroom Korea. 公開 2026-12-09. https://news.samsung.com/kr/%EC%82%BC%EC%84%B1%EC%A0%84%EC%9E%90-ai-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%ED%99%9C%EC%9A%A9%ED%95%B4-%ED%94%BC%EC%A7%80%EC%BB%AC-ai-%EC%8B%A4%EC%A6%9D (閲覧 2026-12-14; tier 3: official site)
2. Verizon and Samsung Launch Sites With Next-Generation vRAN. Samsung Global Newsroom. 公開 2026-12-10. https://news.samsung.com/global/verizon-and-samsung-launch-sites-with-next-generation-vran (閲覧 2026-12-14; tier 3: official site)
3. Samsung at the Forefront of Korea's AI RAN Projects with KT and SK Telecom. Samsung Global Newsroom. 公開 2026-09-23. https://news.samsung.com/global/samsung-at-the-forefront-of-koreas-ai-ran-projects-with-kt-and-sk-telecom (閲覧 2026-12-14; tier 3: official site)
4. Samsung Electronics and KT Corporation Successfully Validate AI-RAN on Commercial Networks, Accelerating 6G Development. Samsung Global Newsroom. 公開 2025-12-11. https://news.samsung.com/global/samsung-electronics-and-kt-corporation-successfully-validate-ai-ran-on-commercial-networks-accelerating-6g-development (閲覧 2026-12-14; tier 3: official site)
5. South Korea: Samsung and KT validate artificial intelligence-based radio access network optimisation on commercial networks. European Commission (5G Observatory). 公開 2025-12-11. https://digital-strategy.ec.europa.eu/en/miscellaneous/south-korea-samsung-and-kt-validate-artificial-intelligence-based-radio-access-network-optimisation (閲覧 2026-12-14; tier 1: government or public registry)
6. Samsung Advances AI RAN in Korea on the Road to 6G. Samsung Electronics Networks Business. 公開 2026-12-09. https://www.samsung.com/global/business/networks/insights/press-release/1209-samsung-advances-ai-ran-in-korea-on-the-road-to-6g/ (閲覧 2026-12-14; tier 3: official site)

## このページを引用する

Mimirwiki. "Samsung AI-RAN." 版 9ce726e9, 2026-12-14. https://mimirwiki.com/ja/wiki/samsung-ai-ran
---

Canonical page: [https://mimirwiki.com/ja/wiki/samsung-ai-ran](https://mimirwiki.com/ja/wiki/samsung-ai-ran)
