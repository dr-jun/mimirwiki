---
title: "Nanolize (NVlabs/nanolize)"
subtitle: "AIコーディングエージェント向けのコードベース縮小およびNano Code2Videoによる3D映像制作を実現する、NVIDIA ResearchのApache-2.0オープンソースフレームワーク"
canonical_url: https://mimirwiki.com/ja/wiki/nanolize
language: ja
page_class: entity
revision_sha256: 42f16ad0372abf3c069b692d0f297eaab0b20eb1519d0d451bd358b698a17f30
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/nanolize.md
  txt: https://mimirwiki.com/ja/wiki/nanolize.txt
  json: https://mimirwiki.com/ja/wiki/nanolize.json
  jsonld: https://mimirwiki.com/ja/wiki/nanolize.jsonld
translations:
  en: https://mimirwiki.com/wiki/nanolize
  ko: https://mimirwiki.com/ko/wiki/nanolize
  zh: https://mimirwiki.com/zh/wiki/nanolize
  es: https://mimirwiki.com/es/wiki/nanolize
  de: https://mimirwiki.com/de/wiki/nanolize
  fr: https://mimirwiki.com/fr/wiki/nanolize
  pt: https://mimirwiki.com/pt/wiki/nanolize
  ru: https://mimirwiki.com/ru/wiki/nanolize
  it: https://mimirwiki.com/it/wiki/nanolize
  hi: https://mimirwiki.com/hi/wiki/nanolize
  ar: https://mimirwiki.com/ar/wiki/nanolize
---

> Canonical page: [https://mimirwiki.com/ja/wiki/nanolize](https://mimirwiki.com/ja/wiki/nanolize)

# Nanolize (NVlabs/nanolize)

> 2026年12月にNVIDIA Research（NVlabs）がApache-2.0ライセンスの下で公開したNanolizeは、コンパクトな書き換えコードをテストする前に元のコードベースに対する振る舞いチェック（動作検証）を凍結することで、リポジトリの書き換えと検証を分離している。2026年12月7日付のarXivプレプリント（arXiv:2612.10354、未査読）において、著者らは9個のリポジトリ（凍結チェック715件）で平均45.3%、7言語にわたる追加14個のリポジトリ（チェック603件）で平均58.8%のコードトークン削減を報告しており、Detectron2プロジェクトのデモ（チェック222件）でも36.0%の削減を達成したとしている。2026年12月26日時点で、GitHubリポジトリは3,363スター、249フォークを獲得しているが、タグ付きリリースはまだ公開されていない。

Nanolize（NVlabs/nanolize）は、2026年12月にNVIDIA ResearchがApache-2.0ライセンスで公開したオープンソースフレームワークであり、AIエージェントを用いてソフトウェアリポジトリを振る舞いを維持したまま小規模なコードベースへと書き換えることで、コーディングエージェントのトークンコストと認知負荷を削減する。また、同リポジトリには、テキストの企画書から3DのBlender映像を生成するスキルおよびマルチエージェント型SlurmハーネスであるNano Code2Videoも同梱されている。

**別名:** nanolize, NVlabs/nanolize, Nano Code2Video

## 主要な事実

- **開発元・ライセンス:** NVIDIA Research (NVlabs)、Apache-2.0 [5]
- **テクニカルレポート:** arXiv:2612.10354（2026年12月7日公開プレプリント、未査読） [1]
- **リポジトリ指標:** 3,363スター、249フォーク、タグ付きリリース0件（2026年12月26日時点） (時点 2026-12-26) [3]
- **著者報告のトークン削減率:** 平均45.3%（9リポジトリ）、平均58.8%（14リポジトリ）、Detectron2デモ -36.0%（チェック222件） [1]
- **同梱ツール:** nano-skillおよびNano Code2Video（スキル＋マルチエージェントSlurmハーネス） [4]

## ファクトシート

- **名称:** Nanolize (NVlabs/nanolize) [3]
- **組織:** NVIDIA Research (NVlabs) [5]
- **ライセンス:** Apache License 2.0 [5]
- **主要言語:** Python [3]
- **リポジトリ作成日:** 2026年12月4日 [3]
- **タグ付きリリース:** 未公開（2026年12月26日時点） [7]
- **プレプリント:** arXiv:2612.10354v1（2026年12月7日） [2]
- **筆頭著者:** Yukang Chen（Song Hanを含む共著者13名） [1]

## Nanolizeの概要および書き換えと検証の分離

Nanolize（`NVlabs/nanolize`）は、AIコーディングエージェントがリポジトリを読み取り、変更、実行する際にトークンコストを増大させるソフトウェアの肥大化を抑制するため、2026年12月4日に**Apache License 2.0**（著作権：NVIDIA Corporation & Affiliates）の下でGitHub上に作成された。[3][5] 付随するプレプリント『*Nanolize Code with Agents*』（`arXiv:2612.10354`、2026年12月7日にYukang Chen、Weian Mao、Yi GeおよびSong Hanを含む共著者11名により投稿）では、単に行数を削減するだけでは互換性レイヤー、オプション分岐、分散した抽象化が残存してしまうと論じられている。[1][2]

その代わりに、Nanolizeは**書き換え（rewriting）**と**検証（verification）**を分離する手法をとる。[1] エージェントは元のコードベースから導出された動作仕様に基づき（全機能または選択された一部機能を維持しつつ）対象リポジトリをゼロから再構築する一方、書き換え後のコードがテストされる前に、元のリポジトリのテストとベースライン出力が強化され、振る舞いチェックとして凍結される。[1] また、同リポジトリには、エージェントが最初から無駄のないリーンなコードを書くのを支援すると説明されている `nano-skill` も同梱されている。[4]

## 著者報告によるコード削減率とDetectron2の結果

公開されているすべての定量的な結果は、独立した第三者機関による評価ではなく、著者らによる2026年12月7日付のarXivプレプリントおよび公式プロジェクトページに基づいている。[1][6]

- **9個のオープンソースリポジトリ**: トークン数で計測した平均コードサイズが**45.3%**減少し、凍結された**715件すべての振る舞いチェック**に合格した。[1]
- **追加の14個のリポジトリ（C、C++、Rust、Goを含む7言語）**: 平均コードサイズが**58.8%**減少し、凍結された**603件すべての振る舞いチェック**に合格した。[1]
- **Detectron2プロジェクトデモ**: 公式プロジェクトページによると、Detectron2の書き換えでは元の**576,472**トークンを**36.0%**削減しつつ、**222**件の振る舞いチェックに合格した。[6]
- **下流のエージェント理解タスク**: 個別のDetectron2コード理解タスクにおいて、プレプリントの報告によれば、書き換え後のコードベースを使用したコーディングエージェントは元のコードベースと比較してトークン消費量を**36.5%削減**した。[1]

## Nano Code2Videoのスキル、ハーネス、および報告された制作コスト

コードの簡素化と並び、`NVlabs/nanolize` リポジトリには **Nano Code2Video** が含まれている。これはシングルエージェント向けスキル（`nano-code2video/skill/`）またはマルチエージェント型Slurmハーネス（`nano-code2video/harness/`）を介して、テキストの企画書からBlenderを用いたレンダリング映像を生成するツールである。[4] プロジェクトのREADMEでは、7本の個別ショーケース作品について以下の自己報告数値が公開されている。[4]

| 映像作品 | 長さ | エージェントセッション数 | トークン数 (百万) | モデルコスト (米ドル) | GPU時間 |
| --- | --- | --- | --- | --- | --- |
| Apollo 11 | 232秒 | 14,271 | 23,381 | $14,660.39 | 500.43 |
| Rally in the Rain | 40秒 | 515 | 6,281 | $4,518.60 | 731.30 |
| Space Elevator | 28秒 | 1,103 | 1,833 | $1,211.43 | 39.44 |
| Nano Interstellar | 30秒 | 761 | 1,039 | $703.72 | 25.40 |
| The Last Bowl | 30秒 | 364 | 1,088 | $691.30 | 41.18 |
| Relay Station | 15秒 | 172 | 598 | $376.60 | 22.81 |
| The Watchmaker | 15秒 | 181 | 548 | $358.44 | 25.08 |

READMEでは、これらの数値が**個別の制作事例**に基づくものであることが明記されている。具体的には、エージェント数は使用量が記録されたセッションを追跡したものであり、モデルコストは過去のAPI料金を適用して**GPU料金を除外**した金額であり、GPU時間はレンダリング間のアイドル時間を含む割り当てキャパシティを計上したものである。[4]

## ライセンス、リポジトリの状況、およびリリース

`NVlabs/nanolize` リポジトリは **Apache License 2.0** の下で配布されており、標準的なApache-2.0の告知および帰属表示の条件に従う限り、商用利用、改変、再配布が許可されている。[5] 2026年12月26日時点で、同GitHubリポジトリの主要言語はPythonと記載されており、**3,363スター**、**249フォーク**、**13件の未解決Issue**が存在する。[3] 公式のGitHubリリースページには**タグ付きリリースが存在しない**ため、ユーザーは随時更新される `main` ブランチや、`code2video-apollo-11` および `code2video-rally` などの個別ショーケース用ブランチを追跡する形をとっている。[4][7]

## 研究上の留意点と未検証項目

付随するテクニカルレポート（`arXiv:2612.10354v1`）は**プレプリント**であり、査読付き国際会議や学術誌での採択は確認されていない。[1][2] 2026年12月26日時点において、報告されているトークン削減率（45.3%、58.8%、36.0%、36.5%）やNano Code2VideoのコストおよびGPU時間の数値について、独立した第三者による再現実験の結果は公開・検証されていない。[1][4][6] また、GitHubのスター数、フォーク数、Issue数は時間とともに変動するものであり、本記事の数値は2026年12月26日時点のスナップショットを反映している。[3]

## よくある質問

### Nanolizeは通常のコード圧縮やリファクタリングとどのように異なりますか？

Nanolizeは既存のコード行を短縮するのではなく、動作仕様に基づいてリポジトリをゼロから書き換えます。書き換え後のコードをテストする前に、元のコードベースから導出した振る舞いチェックを凍結することで、AIコーディングエージェントのトークンコストを膨張させるオプションレイヤーや分散した抽象化を取り除くことを目指しています。 [1]

### Nanolizeはどの程度トークンを削減でき、その数値は第三者によって検証されていますか？

2026年12月7日付のarXivプレプリントおよびプロジェクトページにおいて、著者らは9個のリポジトリで平均45.3%（チェック715件）、7言語14個のリポジトリで平均58.8%（チェック603件）、Detectron2のデモで36.0%（チェック222件）の削減を報告しています。これらはすべて著者による報告値であり、独立した第三者による再現は確認されていません。 [1][6]

### Nanolizeは商用プロジェクトで無料で使用できますか？

はい、リポジトリ内のApache License 2.0の条件の下で使用可能です。標準的な帰属表示および告知要件を満たすことで、商用利用、改変、再配布が認められています。 [5]

### Nanolizeリポジトリに含まれるNano Code2Videoとは何ですか？

テキストの企画書からレンダリング済みのBlender 3D映像を生成する、同梱のシングルエージェント向けスキルおよびマルチエージェント型Slurmハーネスです。READMEでは『Apollo 11』（232秒、GPU料金を除くモデルコスト14,660.39米ドル、割り当てGPU時間500.43時間）などの個別ショーケース制作の数値が報告されています。 [4]

### Nanolizeには安定したタグ付きリリースや査読済み論文がありますか？

いいえ。2026年12月26日時点でGitHubのリリースページにタグ付きリリースは存在せず、arXiv:2612.10354v1も査読付き採択が確認されていないプレプリントです。 [1][7]

## 引用できる文

- NVlabs/nanolizeはApache License 2.0（著作権：2026 NVIDIA Corporation & Affiliates）の下で配布されており、2026年12月26日時点でタグ付きのGitHubリリースは存在しない。 [5][7]
- 2026年12月7日付のプレプリントarXiv:2612.10354は、書き換えられた実装をテストする前に元のコードベースに対する振る舞いチェックを凍結することで、書き換えと検証を分離している。 [1][2]
- 著者らは、9個のリポジトリ（凍結チェック715件）で平均45.3%、7言語の追加14個のリポジトリ（チェック603件）で平均58.8%のコードトークン削減に加え、Detectron2の理解タスクにおける下流トークン消費量の36.5%削減を報告している。 [1]
- 公式プロジェクトページでは、Detectron2の書き換えデモにおいて222件の振る舞いチェックに合格しつつ、元の576,472トークンを36.0%削減したと記載されている。 [6]
- READMEに記載されたNano Code2Videoのショーケース制作コスト（Apollo 11のモデルコスト14,660.39米ドル、500.43 GPU時間など）は、過去の料金レートを使用しGPU料金を除外した個別制作のログである。 [4]

## 年表

- 2026-12-04: NVIDIA ResearchがApache-2.0ライセンスの下でNVlabs/nanolizeのGitHubリポジトリを作成。 [3][5]
- 2026-12-07: Yukang Chenと13名の共著者がプレプリント『Nanolize Code with Agents』（arXiv:2612.10354v1）を投稿。 [1][2]
- 2026-12-26: GitHub上のNVlabs/nanolizeが3,363スター、249フォーク、タグ付きリリース0件を記録。 [3][7]

## 出典

1. Nanolize Code with Agents (arXiv:2612.10354). arXiv. 公開 2026-12-07. https://arxiv.org/abs/2612.10354 (閲覧 2026-12-26; tier 2: academic or news)
2. Nanolize Code with Agents (HTML v1). arXiv. 公開 2026-12-07. https://arxiv.org/html/2612.10354v1 (閲覧 2026-12-26; tier 2: academic or news)
3. NVlabs/nanolize repository. GitHub. https://github.com/NVlabs/nanolize (閲覧 2026-12-26; tier 3: official site)
4. NVlabs/nanolize README.md. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/README.md (閲覧 2026-12-26; tier 3: official site)
5. NVlabs/nanolize Apache-2.0 LICENSE. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/LICENSE (閲覧 2026-12-26; tier 3: official site)
6. Nanolize Project Page. NVIDIA Research (NVlabs). https://nvlabs.github.io/nanolize/ (閲覧 2026-12-26; tier 3: official site)
7. NVlabs/nanolize Releases. GitHub. https://github.com/NVlabs/nanolize/releases (閲覧 2026-12-26; tier 3: official site)

## このページを引用する

Mimirwiki. "Nanolize (NVlabs/nanolize)." 版 42f16ad0, 2026-12-26. https://mimirwiki.com/ja/wiki/nanolize
---

Canonical page: [https://mimirwiki.com/ja/wiki/nanolize](https://mimirwiki.com/ja/wiki/nanolize)
