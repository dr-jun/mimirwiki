---
title: "MiniMax M4"
subtitle: "MiniMaxが2026年12月に公開した、設計段階からマルチモーダルに対応する混合専門家（MoE）基盤モデル"
canonical_url: https://mimirwiki.com/ja/wiki/minimax-m4
language: ja
page_class: entity
revision_sha256: d5419a9775f88b045c063d86b2e4931d30974b3d48fe3b9c49596a1b039f2ad0
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/minimax-m4.md
  txt: https://mimirwiki.com/ja/wiki/minimax-m4.txt
  json: https://mimirwiki.com/ja/wiki/minimax-m4.json
  jsonld: https://mimirwiki.com/ja/wiki/minimax-m4.jsonld
translations:
  en: https://mimirwiki.com/wiki/minimax-m4
  ko: https://mimirwiki.com/ko/wiki/minimax-m4
  zh: https://mimirwiki.com/zh/wiki/minimax-m4
  es: https://mimirwiki.com/es/wiki/minimax-m4
  de: https://mimirwiki.com/de/wiki/minimax-m4
  fr: https://mimirwiki.com/fr/wiki/minimax-m4
  pt: https://mimirwiki.com/pt/wiki/minimax-m4
  ru: https://mimirwiki.com/ru/wiki/minimax-m4
  it: https://mimirwiki.com/it/wiki/minimax-m4
  hi: https://mimirwiki.com/hi/wiki/minimax-m4
  ar: https://mimirwiki.com/ar/wiki/minimax-m4
---

> Canonical page: [https://mimirwiki.com/ja/wiki/minimax-m4](https://mimirwiki.com/ja/wiki/minimax-m4)

# MiniMax M4

> MiniMax M4は、MiniMaxが2026年12月3日に発表した、設計段階からマルチモーダルに対応する混合専門家（MoE）型の旗艦モデルである。総パラメータ数は2兆7,400億、トークンあたりの活性パラメータ数は660億で、コンテキストウィンドウは100万トークン。計算資源に制約がある中で、異なる種類のチップを用いる環境で動作するよう設計された。2026年12月6日時点では、MiniMax API（100万トークンあたり入力0.80米ドル、出力3.10米ドル）、M Plan、MiniMax Codeで利用でき、モデルの重みは今後公開される予定である。

MiniMax M4（モデルID：MiniMax-M4）は、中国・上海に拠点を置くMiniMaxが開発した、設計段階からマルチモーダルに対応する混合専門家（Mixture-of-Experts、MoE）型の人工知能モデルである。総パラメータ数は2兆7,400億、トークンあたりの活性パラメータ数は660億で、100万トークンのコンテキストウィンドウを備える。

**別名:** MiniMax-M4

## 主要な事実

- **開発元:** MiniMax（中国・上海） [7]
- **公開日:** 2026年12月3日（APIおよびプラットフォームで提供開始） [3]
- **パラメータ数:** 総数2兆7,400億、トークンあたり660億が活性化（MoE） [1]
- **コンテキストウィンドウ:** 100万トークン [5]
- **API料金:** 100万トークンあたり入力0.80米ドル、出力3.10米ドル (時点 2026-12-03) [4]

## ファクトシート

- **開発元:** MiniMax [1]
- **モデルID:** MiniMax-M4 [5]
- **アーキテクチャ:** 設計段階からマルチモーダルに対応する混合専門家（MoE） [1]
- **総パラメータ数:** 2兆7,400億 [1]
- **活性パラメータ数:** トークンあたり660億 [1]
- **コンテキストウィンドウ:** 100万トークン [5]
- **API互換性:** Anthropic互換およびOpenAI互換 [5]
- **モデルの重みの公開状況:** 今後公開すると発表済み (時点 2026-12-06) [5]

## MiniMax M4のアーキテクチャと計算資源の制約を考慮した設計

MiniMax M4は、設計段階からマルチモーダルに対応する混合専門家（MoE）モデルである。総パラメータ数は2兆7,400億で、トークンごとに660億のパラメータを活性化する。これにより、各トークンの推論で全パラメータを使う場合の計算コストを抑えながら、大規模なモデル容量を確保している。[1][5][7] コンテキストウィンドウは100万トークンで、`effort`パラメータを使って推論の深さを調整できる。[5]

MiniMaxは2026年12月4日の研究ブログ記事で、異なる系統のチップを対象にハードウェアとソフトウェアを協調設計してM4を開発したと説明した。研究開発全体の計算量の30～40％を強化学習と評価が占めていたことを踏まえ、MSA2やMFlashKVなどの構成要素を導入し、広帯域メモリ（High Bandwidth Memory、HBM）の容量への依存を抑えつつ、学習と推論の効率のバランスを取ったという。[1]

## MiniMax M4のAPI利用方法、料金、モデルの重みの公開状況

MiniMaxは2026年12月3日、MiniMax API、サブスクリプションサービスのM Plan、MiniMax CodeでMiniMax M4の提供を開始した。APIはAnthropic互換（`https://api.minimax.io/anthropic`）とOpenAI互換（`https://api.minimax.io/v1`）の両方のエンドポイントに対応する。[3][5]

MiniMaxの2026年12月3日付の料金資料によると、MiniMax-M4の料金は100万トークンあたり入力0.80米ドル、出力3.10米ドル、プロンプトキャッシュの読み取り0.05米ドルである（MiniMax-M3.1-Flashは入力0.15米ドル、出力0.60米ドル）。[4] MiniMaxはM4を重みを公開する旗艦モデルと位置づけ、技術報告書を収録したGitHubリポジトリを公開している。公式ドキュメントによると、ダウンロード可能なモデルの重みは今後公開される予定である。[2][5][6]

## 開発元が報告した評価結果と対象分野

MiniMaxによると、M4は、コーディング、再帰的自己改善（Recursive Self-Improvement、RSI）、チップ設計とアナログ回路設計、金融とビジネス、コンピューター操作、3Dモデリング、ゲーム、映像制作の各分野で、ツールを使う複数段階の作業を対象としている。[1][5][7] VentureBeatによると、MiniMaxは78ページの技術報告書に掲載した30件の評価のうち、27件のベンチマークで重みを公開するモデルの中で最高スコアを記録したと報告した。スコアにはFrontierCode-AA 2.0の33.0、SWE-Marathon v1.2の44.0、OSWorld v2.1の80.0が含まれる。[7] これらの数値は開発元による評価結果であり、独立した第三者による再現結果ではない。[1][7]

## 2026年12月6日時点で未確認の公開情報

2026年12月6日時点で、ダウンロード可能なMiniMax M4のモデルの重みの正確な公開日、重みの公開に適用される最終的なライセンス条件、独立した第三者によるベンチマーク結果の再現は、いずれも確認されていない。[2][5][7]

## よくある質問

### MiniMax M4の総パラメータ数と活性パラメータ数が異なるのはなぜか？

MiniMax M4は混合専門家（MoE）アーキテクチャを採用している。モデル容量と推論効率のバランスを取るため、総数2兆7,400億のパラメータのうち、各トークンで活性化するのは660億に限られる。 [1][7]

### 開発者は現在、MiniMax M4をどのように利用できるか？

2026年12月6日時点で、MiniMax M4は有料のMiniMax API（Anthropic互換およびOpenAI互換のエンドポイント）、M Plan、MiniMax Codeで利用できる。ダウンロード可能なモデルの重みは今後公開される予定である。 [5][7]

### MiniMax-M4のAPI料金はいくらか？

2026年12月3日時点のMiniMax APIの料金表によると、MiniMax-M4は100万トークンあたり入力0.80米ドル、出力3.10米ドル、プロンプトキャッシュの読み取り0.05米ドルである。 [4]

### MiniMax M4のベンチマークスコアは独立した第三者によって検証されているか？

独立した第三者による検証は確認されていない。30件の評価で報告されたスコアはMiniMax自身の技術報告書とブログ記事に基づく。2026年12月6日時点で、第三者による結果の再現は確認されていない。 [1][7]

## 引用できる文

- MiniMax M4は、設計段階からマルチモーダルに対応する混合専門家モデルで、総パラメータ数は2兆7,400億、トークンあたりの活性パラメータ数は660億、コンテキストウィンドウは100万トークンである。 [1][5]
- MiniMaxは2026年12月3日、MiniMax API、M Plan、MiniMax CodeでMiniMax M4の提供を開始し、ダウンロード可能なモデルの重みは今後公開すると発表した。 [3][5]
- 2026年12月3日時点で、MiniMax-M4のAPI料金は100万トークンあたり入力0.80米ドル、出力3.10米ドル、キャッシュの読み取り0.05米ドルである。 [4]
- MiniMaxによると、M4の開発では、強化学習と評価が研究開発全体の計算量の30～40％を占めた。 [1]
- MiniMaxの技術報告書は30件のベンチマークでM4を評価しており、開発元が報告したスコアにはOSWorld v2.1の80.0、SWE-Marathon v1.2の44.0が含まれる。 [7]

## 年表

- 2026-06-01: MiniMaxが、エージェント型の推論、コーディング、長いコンテキストを扱う作業向けにMiniMax M3を公開。 [3]
- 2026-10-19: MiniMaxが、重みを公開したマルチモーダル対応のコーディングモデルとしてMiniMax M3.1 Flashを公開。 [3]
- 2026-12-03: MiniMaxがAPIプラットフォーム、M Plan、MiniMax CodeでMiniMax M4の提供を開始。API料金は100万トークンあたり入力0.80米ドル、出力3.10米ドル。 [3][4][5]
- 2026-12-04: MiniMax ResearchがMiniMax M4の技術ブログ記事を公開し、異なる種類のチップを対象としたハードウェアとソフトウェアの協調設計について詳述。 [1]

## 出典

1. MiniMax M4: The Intelligence Frontier Under Compute Constraints. MiniMax Research. 公開 2026-12-04. https://www.minimax.io/blog/m4 (閲覧 2026-12-06; tier 3: official site)
2. MiniMax-AI/MiniMax-M4 Official Repository. MiniMax (GitHub). https://github.com/MiniMax-AI/MiniMax-M4 (閲覧 2026-12-06; tier 3: official site)
3. Models Release Notes - MiniMax API Docs. MiniMax. 公開 2026-12-03. https://platform.minimax.io/docs/release-notes/models (閲覧 2026-12-06; tier 3: official site)
4. Pricing Overview - MiniMax API Docs. MiniMax. 公開 2026-12-03. https://platform.minimax.io/docs/pricing/overview (閲覧 2026-12-06; tier 3: official site)
5. Model Invocation - MiniMax API Docs. MiniMax. 公開 2026-12-03. https://platform.minimax.io/docs/guides/text-generation (閲覧 2026-12-06; tier 3: official site)
6. MiniMax M4 Technical Report (PDF). MiniMax Research. https://github.com/MiniMax-AI/MiniMax-M4/raw/refs/heads/main/docs/MiniMax_M4_Technical_Report.pdf (閲覧 2026-12-06; tier 3: official site)
7. MiniMax M4 is here: a new frontier model optimized for non-Nvidia chips with open weights to come. VentureBeat. 公開 2026-12-03. https://venturebeat.com/ai/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come (閲覧 2026-12-06; tier 2: academic or news)

## このページを引用する

Mimirwiki. "MiniMax M4." 版 d5419a97, 2026-12-06. https://mimirwiki.com/ja/wiki/minimax-m4
---

Canonical page: [https://mimirwiki.com/ja/wiki/minimax-m4](https://mimirwiki.com/ja/wiki/minimax-m4)
