---
title: "Google GNM Body"
subtitle: "Google の GNM エコシステムに属する、Apache 2.0 ライセンスのプレビュー版 3D パラメトリック全身人体モデル"
canonical_url: https://mimirwiki.com/ja/wiki/google-gnm-body
language: ja
page_class: entity
revision_sha256: e79d8d0722f797b9a8c6cd2ac90b0a33c7e82feeeba1d11923a590b2a4ce6ced
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/google-gnm-body.md
  txt: https://mimirwiki.com/ja/wiki/google-gnm-body.txt
  json: https://mimirwiki.com/ja/wiki/google-gnm-body.json
  jsonld: https://mimirwiki.com/ja/wiki/google-gnm-body.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gnm-body
  ko: https://mimirwiki.com/ko/wiki/google-gnm-body
  zh: https://mimirwiki.com/zh/wiki/google-gnm-body
  es: https://mimirwiki.com/es/wiki/google-gnm-body
  de: https://mimirwiki.com/de/wiki/google-gnm-body
  fr: https://mimirwiki.com/fr/wiki/google-gnm-body
  pt: https://mimirwiki.com/pt/wiki/google-gnm-body
  ru: https://mimirwiki.com/ru/wiki/google-gnm-body
  it: https://mimirwiki.com/it/wiki/google-gnm-body
  hi: https://mimirwiki.com/hi/wiki/google-gnm-body
  ar: https://mimirwiki.com/ar/wiki/google-gnm-body
---

> Canonical page: [https://mimirwiki.com/ja/wiki/google-gnm-body](https://mimirwiki.com/ja/wiki/google-gnm-body)

# Google GNM Body

> GNM エコシステム（発音は「genome」と同じ）の一部である GNM Body は、352 次元の独立した身体アイデンティティ（骨格の軸方向スケール 61 次元と、表面・部位モード 291 次元）と、GNM Head の 383 次元の表情空間を組み合わせています。関節駆動には、88 関節の手続き的 swing-twist 線形ブレンドスキニング（LBS）リグを使用します。NumPy、JAX、PyTorch、TensorFlow をネイティブにサポートし、Python 3.12 以上が必要です（Python 3.13 でテスト済み）。この初回プレビューには学習済みのポーズ補正（pose correctives）は含まれておらず、Google は API を変えずに後日追加する予定です。

Google GNM Body（Generative aNthropometric Model of the Human Body）は、Google が2026年12月21日にプレビュー版として Apache 2.0 ライセンスで公開した、オープンソースの純粋線形・微分可能な3Dパラメトリック全身人体メッシュモデルです。身体、頭部、顔、目、歯、舌、関節のある手を、単一の 37,105 頂点トポロジーに統合しています。

**別名:** GNM Body, Generative aNthropometric Model of the Human Body, google/GNM

## 主要な事実

- **プレビュー公開:** 2026年12月21日（v4.0） [4]
- **ライセンス:** Apache 2.0 [6]
- **メッシュ構造:** 37,105 頂点 / 74,000 三角形 [3]
- **アイデンティティ / 表情次元:** アイデンティティ 352 次元 / 表情 383 次元 [3]
- **バックエンドと Python:** NumPy、JAX、PyTorch、TF（Python 3.12 以上） [3]

## ファクトシート

- **名称:** Google GNM Body（プレビュー版） [1]
- **開発元:** Google [8]
- **エコシステム:** GNM（発音は「genome」） [2]
- **ライセンス:** Apache 2.0（商用・研究利用可） [6]
- **テンプレートの身長:** 1.708 m（床に接地した A ポーズ） [3]
- **頂点 / 面:** 37,105 頂点、37,000 四角形 / 74,000 三角形 [3]
- **リグ:** 制御関節 64 + ツイスト補助関節 24 = LBS 関節 88 [3]
- **GitHub スター数（12月22日時点）:** 8,092 スター / 726 フォーク [8]

## Google GNM Body の概要とエコシステム

**Google GNM Body** は **GNM**（Generative aNthropometric Model、発音は `/ˈdʒiː.noʊm/`、「genome」と同じ）を拡張したモデルです。GNM は Google のオープンソース・エコシステムで、パラメトリックな3D人体モデルと知覚ツールを提供し、`google/GNM` で **Apache 2.0**（商用・非商用を問わず利用可能）のもとに公開されています。[2][4][6] リポジトリ内の以前のマイルストーンには、2026年7月28日の **GNM Head** 技術報告書（`arXiv:2607.23687`）と、2026年12月17日の **GNM Prediction**（単眼による頭部推定とフィッティング）があり、その後 2026年12月21日に **GNM Body** のプレビュー版が公開されました。[4][5]

重みは Hugging Face（`google/gnm-v4`）で配布されており、`GNMVariant.BODY` と `GNMVariant.HEAD` で選択します。[7] 両モデルは同じ API と 383 次元の表情空間を共有しますが、**Head と Body のアイデンティティ係数は互換性がありません**。[1][7] 2026年12月22日時点で、`google/GNM` リポジトリ（2026年3月23日作成）は **8,092 スター**と **726 フォーク**を記録しています。[8]

## Google GNM Body の形状空間とリギング

GNM Body は単一の **37,105 頂点**メッシュ（37,000 四角形 / 74,000 三角形）を用い、全身の皮膚、手、眼球、歯・歯肉、舌を覆います。パラメータをゼロにした場合の、床に接地した A ポーズの身長は **1.708 m** です。[3] 純粋な線形定式化で、ニューラル層は一切含まず、**352 次元のアイデンティティ**と **383 次元の表情**を分離しています。[1][3]

| 部分空間 | 次元数 | 対象 |
| --- | --- | --- |
| 骨格スケール（`skel_*`） | 61 | 骨ごとの軸方向スケール（体幹・首・頭 5、腕・手・指 48、脚・足・つま先 8） |
| 残余の身体アイデンティティ（`body_000..099`） | 100 | 固定骨格上の軟部組織と体格の変形 |
| 頭部アイデンティティ差分 | 183 | 顔・頭部（100）、歯と歯肉（80）、眼球（3） |
| 手のアイデンティティ差分（`hand_000..007`） | 8 | 両手に共通の直交モード |
| 表情（Head と共有） | 383 | 左右の目（各 100）、下顔（150）、舌（32）、瞳孔（1） |

関節駆動（**195 自由度**）では、GNM Body が **64 本の骨に沿った制御関節**と **24 個の手続き的 swing-twist 補助関節**（合計 **88 個の LBS 関節**）を組み合わせ、手足のねじれ時に起きる「キャンディーラッパー現象」（円筒状の崩れ）を抑えています。[1][3] 61 × 61 の `skeletal_pca_mapping` 行列により、開発者は標準正規分布の潜在変数から相関のある人体プロポーションをサンプリングしたり、個々の骨の長さを直接編集したりできます。[3]

## Google GNM Body のプレビュー制限とセットアップ

GNM Body のガイドでは **Python 3.12 以上**が必要とされています（メインのエコシステムページでは **Python 3.13** でのテストに言及）。任意のバッチ次元に対応したネイティブの **NumPy、JAX、PyTorch、TensorFlow** バックエンドを提供しています。[2][3]

Google はプロジェクトページに明示的な **モデルプレビューに関する注意事項**を掲載しています。この初回リリースには**学習済みのポーズ補正が含まれておらず**、88 関節の swing-twist リグによる線形ブレンドスキニング（LBS）のみに依存しています。[1] Google は、学習済みのポーズ補正を今後のリリースで**API を変更せずに**追加すると述べており、早期採用者が円滑にアップグレードできるとしています。[1]

## Google GNM Body の未確認事項

2026年12月22日時点で、公式ドキュメントには、**学習済みポーズ補正の公開日**、GNM Head Prediction に匹敵する**全身の知覚・フィッティングモデル**、そして GNM Body と SMPL-X や MHR などのサードパーティ製パラメトリック人体モデルを比較する**定量的な精度ベンチマーク**の記載がありません。[1][4][5]

## よくある質問

### Google GNM Body とは何ですか？

Google GNM Body は、2026年12月21日にプレビュー版として公開された、オープンソースの微分可能な3Dパラメトリック全身人体モデルです。身体、顔、手、歯、目、舌を単一の 37,105 頂点メッシュにまとめ、Apache 2.0 ライセンスで提供されています。 [3][4]

### GNM Head のアイデンティティ係数を GNM Body でそのまま使えますか？

いいえ。GNM Body は GNM Head と同じ API と 383 次元の表情空間を共有しますが、アイデンティティ空間は独立しており、アイデンティティ係数は互換性がありません。 [1][7]

### GNM Body のプレビュー注意事項は何を警告していますか？

プレビュー版には学習済みのポーズ補正が含まれず（ニューラル層はゼロ）、88 関節の swing-twist リグによる線形ブレンドスキニングを使用します。Google は API を壊さずに、学習済みのポーズ補正を後日追加する予定です。 [1][3]

### どの機械学習フレームワークと Python バージョンがサポートされていますか？

GNM Body は NumPy、JAX、PyTorch、TensorFlow のネイティブバックエンドを提供し、Python 3.12 以上が必要です（Python 3.13 でテスト済み）。 [2][3]

### GNM Body は商用プロジェクトで使用できますか？

はい。google/GNM リポジトリと Hugging Face の v4.0 リリースは、研究用途と商用用途の両方を対象とした寛容な Apache 2.0 ライセンスで提供されています。 [2][6][7]

## 引用できる文

- Google は2026年12月21日、Apache 2.0 の google/GNM リポジトリ内で GNM Body のプレビュー版を公開しました。 [4][6]
- GNM Body は、身体、手、目、歯・歯肉、舌を単一の 37,105 頂点（74,000 三角形）メッシュで表現し、テンプレートの A ポーズは 1.708 m です。 [3]
- このモデルは、352 次元のアイデンティティ（骨格 61、身体 100、頭部 183、手 8）を、GNM Head と共有する 383 次元の表情から分離しています。 [1][3]
- 関節の動きには、64 本の骨に沿った制御関節と 24 個の手続き的 swing-twist 補助関節（LBS 関節 88、195 自由度）を用います。 [3]
- プレビュー版には学習済みのポーズ補正が含まれず、線形ブレンドスキニングに依存しています。Google は API を変えずに、後日ポーズ補正を追加する予定です。 [1]
- GNM Body は Python 3.12 以上で NumPy、JAX、PyTorch、TensorFlow をサポートします（Python 3.13 でテスト済み）。 [2][3]

## 年表

- 2026-03-23: google/GNM の GitHub リポジトリを作成。 [8]
- 2026-07-28: GNM Head の公式技術報告書を公開（arXiv:2607.23687）。 [4]
- 2026-12-17: GNM Head 向けの知覚スタック GNM Prediction を公開。 [4][5]
- 2026-12-21: GNM Body のプレビュー版を Apache 2.0 のもとで公開。v4.0 の重みを Hugging Face で提供。 [4][7]

## 出典

1. GNM Body: A Generative Anthropometric Model of the Human Body. Google. https://google.github.io/GNM/body/index.html (閲覧 2026-12-22; tier 3: official site)
2. GNM: The blueprint of digital humans. Google. https://google.github.io/GNM/ (閲覧 2026-12-22; tier 3: official site)
3. README_BODY.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/shape/README_BODY.md (閲覧 2026-12-22; tier 3: official site)
4. README.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/README.md (閲覧 2026-12-22; tier 3: official site)
5. GNM Prediction README (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/prediction/README.md (閲覧 2026-12-22; tier 3: official site)
6. LICENSE (Apache 2.0, google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/LICENSE (閲覧 2026-12-22; tier 3: official site)
7. google/gnm-v4 model card. Google (Hugging Face). https://huggingface.co/google/gnm-v4 (閲覧 2026-12-22; tier 3: official site)
8. google/GNM Repository Metadata. GitHub API. https://api.github.com/repos/google/GNM (閲覧 2026-12-22; tier 3: official site)

## このページを引用する

Mimirwiki. "Google GNM Body." 版 e79d8d07, 2026-12-22. https://mimirwiki.com/ja/wiki/google-gnm-body
---

Canonical page: [https://mimirwiki.com/ja/wiki/google-gnm-body](https://mimirwiki.com/ja/wiki/google-gnm-body)
