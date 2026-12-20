---
title: "CANOS 電力系統モデル"
subtitle: "高速な交流潮流計算と送電網の混雑最適化のための、Google DeepMind のグラフニューラルネットワーク・モデル群"
canonical_url: https://mimirwiki.com/ja/wiki/canos-power-grid
language: ja
page_class: concept
revision_sha256: 4192b0cce478dd1039f48411a704c14e23148c68a6fcd4d4b827df2a87235eaf
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/canos-power-grid.md
  txt: https://mimirwiki.com/ja/wiki/canos-power-grid.txt
  json: https://mimirwiki.com/ja/wiki/canos-power-grid.json
  jsonld: https://mimirwiki.com/ja/wiki/canos-power-grid.jsonld
translations:
  en: https://mimirwiki.com/wiki/canos-power-grid
  ko: https://mimirwiki.com/ko/wiki/canos-power-grid
  zh: https://mimirwiki.com/zh/wiki/canos-power-grid
  es: https://mimirwiki.com/es/wiki/canos-power-grid
  de: https://mimirwiki.com/de/wiki/canos-power-grid
  fr: https://mimirwiki.com/fr/wiki/canos-power-grid
  pt: https://mimirwiki.com/pt/wiki/canos-power-grid
  ru: https://mimirwiki.com/ru/wiki/canos-power-grid
  it: https://mimirwiki.com/it/wiki/canos-power-grid
  hi: https://mimirwiki.com/hi/wiki/canos-power-grid
  ar: https://mimirwiki.com/ar/wiki/canos-power-grid
---

> Canonical page: [https://mimirwiki.com/ja/wiki/canos-power-grid](https://mimirwiki.com/ja/wiki/canos-power-grid)

# CANOS 電力系統モデル

> CANOS は、Google DeepMind が開発した、電力系統最適化のための物理制約付きグラフニューラルネットワーク・モデル群です。2024年3月に交流最適潮流（AC-OPF）向けの研究として発表され、2026年12月には CANOS-PST（移相変圧器を制御し、合成データでの試験で過負荷を31%削減）と CANOS-Switch（変電所スイッチの構成を変更し、合成データでの試験で過負荷を21%削減）が加わりました。いずれもミリ秒単位の高速な推論をうたっています。

CANOS は、電力系統の物理法則を満たしながら交流電力系統の最適化を解く、Google DeepMind のグラフニューラルネットワーク研究モデル群です。2024年に発表された交流最適潮流（AC-OPF）ソルバーを拡張する形で、DeepMind は2026年12月11日に CANOS-PST と CANOS-Switch を発表しました。両モデルは、それぞれ移相変圧器と変電所スイッチを用いて送電線の混雑を抑制することを目指しています。

**別名:** CANOS, CANOS-PST, CANOS-Switch

## 主要な事実

- **元の CANOS 論文:** 2024年3月26日（arXiv:2403.17660） [4]
- **CANOS-PST / Switch のブログ記事:** 2026年12月11日（Google DeepMind） [1]
- **CANOS-PST の制御機器:** 移相変圧器（PST） [1]
- **CANOS-Switch の制御機器:** 変電所スイッチ（系統トポロジー） [1]
- **合成データでの過負荷削減率:** 31%（PST）/ 21%（Switch） (時点 2026-12-11) [1]

## ファクトシート

- **開発者:** Google DeepMind [1]
- **モデルの種類:** グラフニューラルネットワーク + 微分可能な潮流計算 [1]
- **基盤モデル（2024年）:** CANOS（AC-OPF、最大10,000母線） [4]
- **CANOS-PST 論文:** arXiv:2612.08029（投稿日 2026年10月15日） [2]
- **CANOS-Switch 論文:** arXiv:2612.11860（投稿日 2026年12月7日） [3]
- **DeepMind による発表:** 2026年12月11日 [1]
- **引用された米国の混雑コスト:** 2025年に170億ドル超（Switch 論文） [3]
- **評価データセット:** 米国の送電網をモデルにした合成系統および ARPA-E Grid Optimization（GO）コンペティションのデータ [1]

## CANOS 電力系統モデルの背景と2024年の AC-OPF 基盤

送電系統の混雑は、特定の送電線が容量の上限に達している一方で、隣接する送電線にはまだ余裕がある状態で発生します。その結果、オペレーターはコストの高い発電機の再配分（リディスパッチ）や出力抑制に頼らざるを得なくなります。[1][3] CANOS-Switch のプレプリント（査読前論文）は、米国だけで2025年の送電混雑コストが170億ドルを超えたと指摘しています。[3]

2024年3月、研究者らはオリジナルの **CANOS** モデル（`arXiv:2403.17660`）を発表しました。これは交流最適潮流（AC-OPF）向けに学習させたグラフニューラルネットワークで、最大10,000母線の系統において、N-1 のトポロジー摂動下でも真の AC-OPF コストの1%以内の解を、33〜65ミリ秒で予測しました。[4] この研究は、より広い物理情報付き潮流計算の研究や、トポロジーを考慮したニューラル代理モデルの研究と並行して進められています。[5][6][7]

## CANOS-PST と CANOS-Switch の比較

2026年12月11日、Google DeepMind は、CANOS を拡張した2つの混雑管理モデルを共同で発表しました。どちらも微分可能な潮流計算ソルバーを組み込んでおり、予測された設定値が交流の電力平衡の物理法則に従うようにしています。[1][2]

| モデル | 制御対象の機器 | 問題の種類 | 合成試験の結果（2026年12月） |
| --- | --- | --- | --- |
| CANOS（2024年の基盤） | 発電機の出力配分 | AC-OPF | コストの1%以内、33〜65ミリ秒、最大10,000母線 [4] |
| CANOS-PST（`2612.08029`） | 移相変圧器（PST） | 潮流制御（MINLP によるタップ設定） | 過負荷を31%削減（PST 29基）、2〜3桁速い [1][2] |
| CANOS-Switch（`2612.11860`） | 変電所スイッチ | トポロジー最適化（MINLP） | 過負荷を21%削減（スイッチ15基）。高速近似法の10%、低速な最適化手法の20%と比較 [1][3] |

DeepMind は、両モデルを米国の送電系統をモデルにした合成系統で評価しました。CANOS-Switch 論文では37、617、2,000母線の系統を用い、ブログの要約では1,000変電所を超える系統を用いています。また、ARPA-E Grid Optimization コンペティションのデータも使用しました。[1][3]

## CANOS 電力系統モデルの想定される計画・運用上の役割

従来の混合整数非線形計画法（MINLP）による最適化手法は、実際の系統規模では低速です。そのため DeepMind は、ミリ秒単位の推論が可能になれば、オペレーターが日常的な混雑管理と長期的な系統計画の両方で、数千の候補シナリオを評価できるようになると述べています。[1][2] 例えば、新規の太陽光発電所や風力発電所の導入を検討する計画担当者は、事業を却下する前に、PST のタップ変更や変電所スイッチの構成変更によって既存の送電容量の余裕を活用できるかどうかを確認できる、という例が挙げられています。[1]

## CANOS 電力系統モデルの制約と未確認事項

Google DeepMind は、CANOS-PST と CANOS-Switch を、実際の電力系統ではなく合成データセットで評価した研究モデルであると明記しています。[1] 現時点では、この2モデルは PST と変電所スイッチを個別に最適化しています。一方、実際の制御室では、複数の種類の機器を協調させて制御しています。[1] DeepMind は、運用に導入する前に、領域の専門家が実際の運用との厳密なオフライン試験と比較を行う必要があると述べています。2026年12月20日時点で、実系統における安全性の検証、経済的効果、電力会社による導入時期は未確認です。[1]

## よくある質問

### CANOS-PST と CANOS-Switch の違いは何ですか？

CANOS-PST は、移相変圧器（PST）の離散的なタップ設定を最適化して線路間の潮流を誘導します。一方、CANOS-Switch は、変電所スイッチの開閉の組み合わせを最適化して、系統のトポロジーを再構成します。 [1][2][3]

### DeepMind の試験で CANOS-PST と CANOS-Switch はどのような性能を示しましたか？

1,000変電所を超える、米国の系統をモデルにした合成ネットワークにおいて、CANOS-PST は線路の総過負荷を31%削減しました。これは従来の最適化手法と同等の結果を2〜3桁速く達成したものです。CANOS-Switch は過負荷を21%削減しました。比較対象は、高速な近似ソルバーの10%、低速な最適化手法の20%です。 [1]

### 元の CANOS モデルはいつ発表されましたか？

元の CANOS の AC-OPF 論文（arXiv:2403.17660）は2024年3月26日に投稿されました。CANOS-PST の プレプリント（arXiv:2612.08029）の投稿日は2026年10月15日、CANOS-Switch（arXiv:2612.11860）の投稿日は2026年12月7日とされています。 [2][3][4]

### CANOS-PST と CANOS-Switch は、実際の商用電力系統に導入されていますか？

確認された実系統への導入の報告はありません。Google DeepMind は、両モデルが合成データセットで試験されたこと、また制御室への導入前には厳密なオフライン試験と領域の専門家による評価が必要であることを明記しています。 [1]

## 引用できる文

- Google DeepMind は、2024年3月の CANOS の AC-OPF ソルバーを拡張する CANOS-PST と CANOS-Switch を、2026年12月11日に発表しました。 [1][4]
- CANOS-PST は移相変圧器の離散的なタップ設定を予測し、CANOS-Switch は変電所スイッチの構成を予測します。 [1][2][3]
- 両モデルは、グラフニューラルネットワークと、交流の電力平衡の物理法則を強制する組み込みの微分可能な潮流計算ソルバーを組み合わせています。 [1][2]
- 1,000変電所を超える合成系統において、DeepMind は CANOS-PST（PST 29基）で31%、CANOS-Switch（スイッチ15基）で21%の過負荷削減を報告しました。 [1]
- CANOS-Switch のプレプリントは、2025年の米国の送電混雑コストが170億ドルを超えたと引用しています。 [3]
- 2026年12月20日時点で、CANOS-PST と CANOS-Switch は合成データで評価された研究モデルのままであり、実系統への導入時期は確認されていません。 [1]

## 年表

- 2024-03-26: 元の CANOS のニューラル AC-OPF ソルバーの論文（arXiv:2403.17660）が投稿されました。 [4]
- 2026-10-15: CANOS-PST の論文（arXiv:2612.08029）が arXiv に投稿されました。 [2]
- 2026-12-07: CANOS-Switch の論文（arXiv:2612.11860）が arXiv に投稿されました。 [3]
- 2026-12-11: Google DeepMind が、CANOS-PST と CANOS-Switch を併せて紹介するブログ記事を公開しました。 [1]

## 出典

1. Easing Power Grid Congestion with CANOS-PST & CANOS-Switch. Google DeepMind. 公開 2026-12-11. https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (閲覧 2026-12-20; tier 3: official site)
2. Fast, Data-driven Congestion Management using Phase-Shifting Transformers (CANOS-PST). arXiv. 公開 2026-10-15. https://arxiv.org/abs/2612.08029 (閲覧 2026-12-20; tier 2: academic or news)
3. Neural Switch Optimization in Power Grids (CANOS-Switch). arXiv. 公開 2026-12-07. https://arxiv.org/abs/2612.11860 (閲覧 2026-12-20; tier 2: academic or news)
4. CANOS: A Fast and Scalable Neural AC-OPF Solver Robust to N-1 Perturbations. arXiv. 公開 2024-03-26. https://arxiv.org/abs/2403.17660 (閲覧 2026-12-20; tier 2: academic or news)
5. PFΔ: A Power Flow Benchmark Dataset (NeurIPS 2025). NeurIPS Proceedings. https://proceedings.neurips.cc/paper_files/paper/2025/file/d000ef564817939774c0db01afd52f1d-Paper-Datasets_and_Benchmarks_Track.pdf (閲覧 2026-12-20; tier 2: academic or news)
6. Hierarchical Graph Neural Network for Probabilistic Power Flow under Unseen Contingencies. arXiv. 公開 2026-10-09. https://arxiv.org/abs/2610.13495 (閲覧 2026-12-20; tier 2: academic or news)
7. Physics-Informed Neural Networks for AC Optimal Power Flow. arXiv. 公開 2021-10-06. https://arxiv.org/abs/2110.02672 (閲覧 2026-12-20; tier 2: academic or news)

## このページを引用する

Mimirwiki. "CANOS 電力系統モデル." 版 4192b0cc, 2026-12-20. https://mimirwiki.com/ja/wiki/canos-power-grid
---

Canonical page: [https://mimirwiki.com/ja/wiki/canos-power-grid](https://mimirwiki.com/ja/wiki/canos-power-grid)
