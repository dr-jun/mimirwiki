---
title: "Theta (Weight Space Labs)"
subtitle: "ニューラルネットワークの重みを直接学習したTransformer変分オートエンコーダ群"
canonical_url: https://mimirwiki.com/ja/wiki/weight-space-labs-theta
language: ja
page_class: entity
revision_sha256: 2fb83c50fa719643228f7a10cd377ac34d7df4de21e9deec17cbe493ccdb05eb
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/weight-space-labs-theta.md
  txt: https://mimirwiki.com/ja/wiki/weight-space-labs-theta.txt
  json: https://mimirwiki.com/ja/wiki/weight-space-labs-theta.json
  jsonld: https://mimirwiki.com/ja/wiki/weight-space-labs-theta.jsonld
translations:
  en: https://mimirwiki.com/wiki/weight-space-labs-theta
  ko: https://mimirwiki.com/ko/wiki/weight-space-labs-theta
  zh: https://mimirwiki.com/zh/wiki/weight-space-labs-theta
  es: https://mimirwiki.com/es/wiki/weight-space-labs-theta
  de: https://mimirwiki.com/de/wiki/weight-space-labs-theta
  fr: https://mimirwiki.com/fr/wiki/weight-space-labs-theta
  pt: https://mimirwiki.com/pt/wiki/weight-space-labs-theta
  ru: https://mimirwiki.com/ru/wiki/weight-space-labs-theta
  it: https://mimirwiki.com/it/wiki/weight-space-labs-theta
  hi: https://mimirwiki.com/hi/wiki/weight-space-labs-theta
  ar: https://mimirwiki.com/ar/wiki/weight-space-labs-theta
---

> Canonical page: [https://mimirwiki.com/ja/wiki/weight-space-labs-theta](https://mimirwiki.com/ja/wiki/weight-space-labs-theta)

# Theta (Weight Space Labs)

> Thetaは、Weight Space Labsが2026年12月8日にMIT Licenseで公開したオープンウェイトのTransformerオートエンコーダ群(200M、1B、3Bパラメータ)である。合計約1,700億個の256重みトークンからなる50,000件の精選Hugging Faceニューラルネットワークで学習されており、重みを2倍圧縮して微分可能な潜在空間へ写像し、モデル埋め込み、再構成、潜在空間最適化に利用される。

Thetaは、Weight Space Labsが開発したTransformer変分オートエンコーダ群であり、学習済みニューラルネットワークの重みをコンパクトで微分可能な潜在空間にエンコードし、機能する重みへと再構成する。2026年12月8日にMIT Licenseのもと200M、1B、3Bの3サイズで公開され、Theta-3Bは精選された50,000件のHugging Faceモデルで学習された。

**別名:** Theta-3B, Theta-1B, Theta-200M, Weight Space Labs Theta

## 主要な事実

- **開発元:** Weight Space Labs (ザンクトガレン大学と共同) [1]
- **公開日:** 2026-12-08 [1]
- **モデルサイズ:** Theta-200M、Theta-1B、Theta-3B [3]
- **学習データセット:** 精選Hugging Faceモデル50,000件(約1,700億トークン) [1]
- **ライセンス:** MIT License [2]

## ファクトシート

- **開発元:** Weight Space Labs (共同創業者 Damian Borth、Boris Knyazev) [4]
- **共同研究機関:** ザンクトガレン大学 (University of St.Gallen) [1]
- **公開日:** 2026-12-08 [1]
- **チェックポイント:** Theta-200M、Theta-1B、Theta-3B [3]
- **アーキテクチャ:** LAPEを備えたTransformer変分オートエンコーダ (cVAE) [1]
- **トークン化:** 1トークンあたり256重み、128次元潜在ベクトル(2倍圧縮) [1]
- **学習データ:** 320万件超の候補から精選した50,000モデル(約1,700億重みトークン) [1]
- **ライセンス:** MIT License (コードおよびチェックポイント) [2]
- **配布先:** GitHub (weightspacelabs/theta) および Hugging Face [2]

## Thetaの概要と重み空間学習の背景

Thetaは、CEOのDamian Borth(University of St.Gallen)とCTOのBoris Knyazev(University of Montreal)が2026年に設立したスタートアップであるWeight Space Labsが、University of St.Gallenの研究者と共同で開発し、2026年12月8日に公開したニューラルネットワーク重み向け基盤モデル群である。[1][4] Weight Space LabsはLyceum、DCAI、Nebiusからの計算資源支援とSPRINDのNext Frontier AI Challengeからの資金援助を受けたと報告しており、コード(`wsl-theta`)およびチェックポイント(Theta-200M、Theta-1B、Theta-3B)をMIT LicenseのもとGitHubとHugging Faceで公開した。[2][3][4]

Thetaは、学習済みモデルの重みを一つのデータモダリティとして扱う研究領域である重み空間学習(weight space learning)に基づいている。[1][4] 直接の先行研究としては、ネットワーク重みの逐次トークン型ハイパー表現を導入したSANE(Schurholtら、2024年6月14日にarXivへ投稿、ICML 2024採択)や、研究室生成のモデル群ではなくHugging Faceのような公開モデルハブの異種モデルで重みエンコーダを学習できることを示したFalkらの後続研究(arXiv、2025年10月2日)がある。[1][5][6] これらの先行論文は研究上の系譜を示すものであり、Theta自身のベンチマークに対する独立検証ではない。[1]

## Thetaのアーキテクチャ、重みトークン化、LAPE

Thetaは、2,048個の重みトークン(1ウィンドウあたり524,288重み)のウィンドウ上で動作する対称プレノーム型Transformer変分オートエンコーダ(cVAE)アーキテクチャを採用している。[1] 各重み行列は行ごと(ニューロンごと)に256次元の重みトークンへ分割され、最終トークンに満たない行にはゼロパディングが行われる。この方式では、2,560万パラメータのResNet-50が約100,000トークンに変換される。[1] エンコーダは各256重みトークンを128次元のガウス潜在ベクトルへと圧縮(生重みの2倍圧縮)し、デコーダはその潜在空間から重みを再構成する。[1]

手作業で設計した順列同変層を用いずに学習データ内の2,345種のアーキテクチャクラスを扱うため、Thetaは正弦波の`[row, column]`インデックスと、テキストエンコーダで各テンソルのモジュール名と形状を埋め込む言語拡張位置埋め込み(LAPE)を組み合わせている。[1] また、モデル説明文の512次元テキスト埋め込みが適応的LayerNorm(AdaLN)を通じてすべてのデコーダブロックを変調し、学習サンプルの10%ではこれをドロップすることで無条件デコードにも対応している。[1]

## Thetaの学習データセットと計算規模

Weight Space Labsは、2026年11月11日時点の320万件超のHugging FaceリポジトリのスナップショットからThetaの学習データセットを精選した。[1] パラメータ数メタデータを備えsafetensors形式で重みを保存している934,000モデルを対象に、人気度、独創性、影響力、ドキュメントの4つの等重み基準でスコア付けを行い、重複再アップロード、量子化チェックポイント、200 GB超のチェックポイントを除外した。[1]

こうして構築されたデータセットは、テキスト、ビジョン、ビジョン言語(VLM)、その他(音声、オーディオ、強化学習方策、時系列など)の4つの均衡領域にわたる50,000件の精選モデル(合計約1,700億重みトークン)で構成され、Hugging Face公式パイプラインタスク57種のうち55種を網羅し、モデルサイズ中央値は2億8,200万パラメータ(7B-70BのLLMチェックポイントを除く)である。[1] 共同創業者らが2026年12月9日にNebius Scienceで公開した技術記事によれば、各Thetaバックボーンは単一の8xH100 GPUノード上で1,700億トークンに対し80,000ステップ学習され、Theta-3BはFP8で約9日半を要した。[4]

## Thetaの報告済み評価と明記された制約

Weight Space Labsは事前学習済みThetaチェックポイントを、モデル埋め込み、精錬を伴う2倍圧縮重み再構成、潜在空間最適化の3タスクで評価した。[1][3] 50,000件の学習モデル全体では、ラベルなしでもThetaの潜在空間における最近傍モデルが94%の割合で同一ドメインに属した。[1][4] 元の平均top-1精度が77.7%である6つのビジョン分類器では、Theta-3Bはデコード直後に平均top-1精度55.0%、10ステップの潜在空間精錬後に65.3%を達成した(ImageNet ResNet-50は元76.3%に対しデコード直後60.4%、10ステップ後67.4%。ImageNet ViT-Sは元79.4%に対しデコード直後0.8%、10ステップ後30.6%)。[3]

生の重みの代わりに潜在変数上でAdamを実行する潜在最適化では、Theta-3BはCIFAR-10 CNN(2.11倍、シェル制約付きTheta-200Mでは2.81倍)、CIFAR-10上の小型ViT(1.20倍)、Higgs MLP(1.24倍)の全体でAdamに対し幾何平均1.46倍のステップ高速化を示した。[3] 一方で著者らは、再構成はまだ可逆ではなく、学習高速化もモデルサイズに応じて一様にスケールしていないこと、さらに重み空間評価ベンチマークが断片化していることを明記している。[4] 大規模言語モデルの再構成品質、実運用コスト、第三者による独立再現はいずれも未検証である。[1][3][4]

## よくある質問

### Weight Space LabsのThetaとは何ですか？

Thetaは、2026年12月8日にMIT Licenseで公開されたオープンウェイトのTransformer変分オートエンコーダ群(Theta-200M、Theta-1B、Theta-3B)です。学習済みニューラルネットワークの重みを2倍圧縮された潜在空間へエンコードし、機能する重みへとデコードします。 [1][2][3]

### Theta-3Bはどのようなデータで学習されましたか？

Theta-3Bは、2026年11月11日時点の320万件超のHugging Faceモデルからテキスト、ビジョン、ビジョン言語、その他の領域にわたって精選された50,000件のオープンウェイト・ニューラルネットワーク(合計約1,700億個の256重みトークン)で学習されました。 [1]

### Thetaは精度低下なしでニューラルネットワークを再構成できますか？

いいえ。Weight Space Labsが公開した6つのビジョンモデル(元の平均top-1精度77.7%)での評価では、Theta-3Bはデコード直後で55.0%、10ステップの潜在空間精錬後で65.3%のtop-1精度にとどまり、明確な圧縮損失が生じています。 [3][4]

### Thetaは異なるニューラルネットワークアーキテクチャをどのように扱いますか？

Thetaは重み行列を行ごとに256重みトークンへ分割し、正弦波の行・列インデックスと、テキストエンコーダで各テンソルの名称と形状を埋め込むLAPE(言語拡張位置埋め込み)を組み合わせることで、2,345種のアーキテクチャクラスにわたる層種別を識別します。 [1]

### ThetaはSANEやHuggingSANEとどのような関係にありますか？

Thetaは、逐次重みトークン型ハイパー表現を導入したSANE(2024年)と、Hugging Faceの異種モデル上で重みエンコーダを学習したFalkら(2025年、HuggingSANE)を直接の土台とし、50,000件のマルチドメインモデル、3Bパラメータ、変分潜在空間、テキスト条件付けへと拡張したものです。 [1][5][6]

## 引用できる文

- Weight Space Labsは2026年12月8日、MIT LicenseのもとGitHubとHugging FaceでTheta-200M、Theta-1B、Theta-3Bを公開した。 [1][2][3]
- Theta-3Bは、320万件超のリポジトリから選定された50,000件の精選Hugging Faceモデル(合計約1,700億個の256重みトークン)で学習された。 [1]
- Thetaは、言語拡張位置埋め込み(LAPE)を備えたTransformer変分オートエンコーダを用いて、256次元の重みトークンを128次元のガウス潜在変数へと2倍圧縮する。 [1]
- Weight Space Labsによる6つのビジョン分類器(元の平均top-1精度77.7%)の評価で、Theta-3Bはデコード直後に55.0%、10ステップの潜在精錬後に65.3%のtop-1精度に達した。 [3][4]
- Theta-3Bは単一の8xH100 GPUノード上でFP8を用い、1,700億重みトークンに対して80,000ステップの学習を約9日半で完了した。 [4]
- Weight Space Labsの潜在最適化テストにおいて、Theta-3BはCIFAR-10 CNN、小型ViT、Higgs MLP全体でAdamに対して幾何平均1.46倍のステップ高速化を達成した。 [3]

## 年表

- 2024-06-14: Schurholt、Mahoney、BorthがSANE論文をarXivに投稿し、逐次トークン型の重み空間表現を導入した。 [5]
- 2025-10-02: FalkらがHugging Faceなどの公開ハブにある異種モデルで重み空間表現学習を実証した後続論文をarXivに投稿した。 [6]
- 2026-12-08: Weight Space LabsがMIT LicenseのもとGitHubとHugging FaceでTheta-200M、Theta-1B、Theta-3Bのチェックポイントとコードを公開した。 [1][2][3]
- 2026-12-09: Weight Space Labs共同創業者のDamian BorthとBoris Knyazevが、ThetaのFP8学習と残された制約を詳述した技術解説をNebius Scienceで公開した。 [4]

## 出典

1. Introducing Theta. Weight Space Labs. 公開 2026-12-08. https://weightspacelabs.ai/theta/ (閲覧 2026-12-10; tier 3: official site)
2. GitHub - weightspacelabs/theta: Theta - a foundation model of neural networks. Weight Space Labs (GitHub). https://github.com/weightspacelabs/theta (閲覧 2026-12-10; tier 3: official site)
3. weightspacelabs/theta-3B - Hugging Face. Weight Space Labs (Hugging Face). https://huggingface.co/weightspacelabs/theta-3B (閲覧 2026-12-10; tier 3: official site)
4. Just Weight For It. Nebius Science (Damian Borth and Boris Knyazev). 公開 2026-12-09. https://nebius.science/stories/theta-foundation-model (閲覧 2026-12-10; tier 3: official site)
5. [2406.09997] Towards Scalable and Versatile Weight Space Learning. arXiv (Schurholt, Mahoney, Borth). 公開 2024-06-14. https://arxiv.org/abs/2406.09997 (閲覧 2026-12-10; tier 2: academic or news)
6. [2510.02096] Learning Model Representations Using Publicly Available Model Hubs. arXiv (Falk et al.). 公開 2025-10-02. https://arxiv.org/abs/2510.02096 (閲覧 2026-12-10; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Theta (Weight Space Labs)." 版 2fb83c50, 2026-12-10. https://mimirwiki.com/ja/wiki/weight-space-labs-theta
---

Canonical page: [https://mimirwiki.com/ja/wiki/weight-space-labs-theta](https://mimirwiki.com/ja/wiki/weight-space-labs-theta)
