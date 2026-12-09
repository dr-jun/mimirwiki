---
title: "Niantic Spatial Vega"
subtitle: "3Dシーン再構築・ローカライゼーション・空間理解のための空間AI基盤モデル"
canonical_url: https://mimirwiki.com/ja/wiki/niantic-spatial-vega
language: ja
page_class: entity
revision_sha256: 30352297a6d20e9ad5bf7038fa32c8a128260c1e4ba7ba95643bfb9f0a1f2297
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/niantic-spatial-vega.md
  txt: https://mimirwiki.com/ja/wiki/niantic-spatial-vega.txt
  json: https://mimirwiki.com/ja/wiki/niantic-spatial-vega.json
  jsonld: https://mimirwiki.com/ja/wiki/niantic-spatial-vega.jsonld
translations:
  en: https://mimirwiki.com/wiki/niantic-spatial-vega
  ko: https://mimirwiki.com/ko/wiki/niantic-spatial-vega
  zh: https://mimirwiki.com/zh/wiki/niantic-spatial-vega
  es: https://mimirwiki.com/es/wiki/niantic-spatial-vega
  de: https://mimirwiki.com/de/wiki/niantic-spatial-vega
  fr: https://mimirwiki.com/fr/wiki/niantic-spatial-vega
  pt: https://mimirwiki.com/pt/wiki/niantic-spatial-vega
  ru: https://mimirwiki.com/ru/wiki/niantic-spatial-vega
  it: https://mimirwiki.com/it/wiki/niantic-spatial-vega
  hi: https://mimirwiki.com/hi/wiki/niantic-spatial-vega
  ar: https://mimirwiki.com/ar/wiki/niantic-spatial-vega
---

> Canonical page: [https://mimirwiki.com/ja/wiki/niantic-spatial-vega](https://mimirwiki.com/ja/wiki/niantic-spatial-vega)

# Niantic Spatial Vega

> 2026年12月8日に発表され、12月9日に日本向け発表も行われたVegaは、3つの主要モジュールで構成される。部屋規模から都市規模まで実寸スケールのガウシアンスプラットと整合済み3Dメッシュを生成する「Vega for Reconstruction」、GPSが利用できない環境でも視覚のみで位置推定を行う「Vega for Localization」、オブジェクト単位の3D意味推論や経時変化の追跡を行う「Vega for Understanding」である。現在Niantic Spatialは、公開セルフサービスAPIではなく、アーリーアクセスおよび企業向けカスタム統合を通じてVegaを提供している。

Niantic Spatial Vegaは、Niantic Spatial, Inc.が2026年12月8日に発表した空間基盤モデルである。実世界の視覚観測データで学習され、実寸スケールの3Dシーン再構築、カメラ位置・姿勢の推定、およびフィジカルAIアプリケーションの支援を目的としている。

**別名:** Vega, Niantic Spatial Vegaモデル, ナイアンティック・スペーシャル Vega

## 主要な事実

- **開発元:** Niantic Spatial, Inc. [1]
- **発表日:** 2026年12月8日（日本発表：2026年12月9日） [1]
- **主要モジュール:** Reconstruction、Localization、Understanding [1]
- **対応入力:** スマートフォン、360度カメラ、LiDAR、ドローン、衛星アーカイブ [1]
- **提供形態:** アーリーアクセス／企業向けカスタム統合 [3]

## ファクトシート

- **開発元:** Niantic Spatial, Inc. [1]
- **発表日:** 2026年12月8日 [1]
- **モデル区分:** 空間AI基盤モデル [1]
- **出力形式:** 実寸スケールのスプラット、整合済みメッシュ、6DoF姿勢 [1]
- **対象分野:** ロボティクス、物流、防衛、フィジカルAI [1]
- **提供状況:** アーリーアクセス（公開API・価格は未発表） [3]

## 概要とフィジカルAIにおける位置づけ

Niantic Spatial Vegaは、Niantic Spatial, Inc.が2026年12月8日に発表し、2026年12月9日に日本でも発表した空間基盤モデルである [1][4]。Niantic SpatialはVegaを、実世界の空間データで学習された基盤モデルと位置づけており、フィジカルAI、ロボティクス、自律物流、公共分野や防衛分野の運用に向けた幾何学的なグラウンドトゥルースを提供することを目的としている [1]。

3D再構築、ビジュアルポジショニング、および実世界オブジェクトとのインタラクション（2026年11月10日発表）に関する同社のこれまでの研究成果を基盤として、Vegaはスマートフォン、360度カメラ、LiDAR、ドローン、衛星からの視覚データおよびセンサーデータを取り込むことができる [1][5][6]。

## シーン再構築・ローカライゼーション・3D理解

Niantic Spatialは、Vegaの機能を連携する3つの空間機能に整理している [1][2]。

- **Vega for Reconstruction**：単一の部屋から都市規模に至る実環境の実寸スケール・スプラットおよび整合済み3Dメッシュを生成する [1]。
- **Vega for Localization**：GPSが利用できない環境を含め、視覚情報のみを用いて再構築済みシーン内におけるカメラの精密な位置と姿勢を推定する [1][2]。
- **Vega for Understanding**：オブジェクトを識別し、時間の経過に伴う変化を追跡するとともに、物理空間内の3D座標に紐づけたクエリに応答する [1]。

## アーリーアクセスと統合範囲

発表時点において、Niantic Spatialは一般公開のセルフサービスAPIを提供するのではなく、導入を検討する企業や開発者に対し、Vega製品ポータルを通じてアーリーアクセスおよびカスタム統合を申し込むよう案内している [3]。また、より広いエコシステムでは、実環境のキャプチャ手段としてScaniverseとも連携している [1]。

## 製品発表内容と未確認の独立評価

2026年12月9日現在、公開されている資料はNiantic Spatialの初期製品発表および技術ブログの説明に基づいている [1][2]。公開APIの提供時期、商用価格体系、独立した第三者機関によるベンチマーク評価、ならびに多様な環境下における分野別の精度指標は未確認のままである [1][3]。

## よくある質問

### Niantic Spatial Vegaは何ができるのか？

Vegaは、実環境を実寸スケールの3Dスプラットおよびメッシュとして再構築し、GPSがない環境を含めて視覚によりカメラの位置と姿勢を推定するとともに、3Dオブジェクトおよび変化の理解を支援する空間基盤モデルである。 [1][2]

### Vegaはどのようなセンサー入力に対応しているか？

Niantic Spatialは、スマートフォン、360度カメラ、LiDAR、ドローン、衛星、および既存の顧客アーカイブからのキャプチャを挙げている。 [1]

### 開発者や企業はどのようにVegaを利用できるか？

2026年12月9日現在、VegaはNiantic Spatialのウェブサイトを通じたアーリーアクセスプログラムおよび企業向けカスタム統合として提供されており、公開セルフサービスAPIの日程や価格は未公開である。 [3]

### 独立したベンチマークでVegaのローカライゼーション精度は検証されているか？

検証されていない。現在の説明は2026年12月のNiantic Spatialの発表および研究ブログによるものであり、独立した第三者による現場評価は未確認である。 [1][2][5]

## 引用できる文

- Niantic Spatial, Inc.は2026年12月8日にVegaを発表し（12月9日に日本向けプレスリリースを公開）、フィジカルAI向けの実世界空間基盤モデルとして位置づけている。 [1][4]
- Vegaは、実寸スケールの3D再構築（スプラットと整合済みメッシュ）、GPS非対応環境での視覚ベース・ローカライゼーション、3Dシーン理解の3つの機能で構成される。 [1][2]
- Niantic Spatialによると、Vegaはスマートフォン、360度カメラ、LiDAR、ドローン、衛星からのキャプチャを取り込むことができ、初期段階ではアーリーアクセスおよびカスタム統合で提供される。 [1][3]
- 2026年12月9日時点で、公開APIの提供スケジュール、価格、独立した第三者による精度評価は公表されていない。 [1][3]

## 年表

- 2026-11-10: Niantic Spatialが、実世界オブジェクトとのインタラクションおよび空間シミュレーション環境に関する技術研究を公開した。 [6]
- 2026-12-08: Niantic Spatialが、3D再構築、視覚ベースのローカライゼーション、空間理解のモジュールを備えたVegaを発表した。 [1][2][3]
- 2026-12-09: Niantic Spatial JapanがPR TIMESを通じてVegaに関する日本語プレスリリースを発表した。 [4]

## 出典

1. Introducing Vega. Niantic Spatial, Inc.. 公開 2026-12-08. https://www.nianticspatial.com/blog/vega (閲覧 2026-12-09; tier 3: official site)
2. Vega for Localization. Niantic Spatial, Inc.. 公開 2026-12-08. https://nianticspatial.com/blog/vega-localization (閲覧 2026-12-09; tier 3: official site)
3. Vega Product Overview and Early Access. Niantic Spatial, Inc.. 公開 2026-12-08. https://nianticspatial.com/vega (閲覧 2026-12-09; tier 3: official site)
4. Niantic Spatial Japan Press Release on Vega. PR TIMES (Niantic Spatial Japan). 公開 2026-12-09. https://prtimes.jp/main/html/rd/p/000000009.000161046.html/ (閲覧 2026-12-09; tier 2: academic or news)
5. Niantic Spatial Research. Niantic Spatial, Inc.. 公開 2026-12-09. https://www.nianticspatial.com/en/research (閲覧 2026-12-09; tier 3: official site)
6. Introducing Object Interaction. Niantic Spatial, Inc.. 公開 2026-11-10. https://www.nianticspatial.com/blog/introducing-object-interaction (閲覧 2026-12-09; tier 3: official site)

## このページを引用する

Mimirwiki. "Niantic Spatial Vega." 版 30352297, 2026-12-09. https://mimirwiki.com/ja/wiki/niantic-spatial-vega
---

Canonical page: [https://mimirwiki.com/ja/wiki/niantic-spatial-vega](https://mimirwiki.com/ja/wiki/niantic-spatial-vega)
