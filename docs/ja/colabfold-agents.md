---
title: "ColabFold-Agents"
subtitle: "人間とAIエージェントが競い合ってタンパク質予測を高速化"
canonical_url: https://mimirwiki.com/ja/wiki/colabfold-agents
language: ja
page_class: entity
revision_sha256: 17a0522b281531eab53e8c4f7b24688ddf8ea4230275c0f56899f82750770632
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/colabfold-agents.md
  txt: https://mimirwiki.com/ja/wiki/colabfold-agents.txt
  json: https://mimirwiki.com/ja/wiki/colabfold-agents.json
  jsonld: https://mimirwiki.com/ja/wiki/colabfold-agents.jsonld
translations:
  en: https://mimirwiki.com/wiki/colabfold-agents
  ko: https://mimirwiki.com/ko/wiki/colabfold-agents
  zh: https://mimirwiki.com/zh/wiki/colabfold-agents
  es: https://mimirwiki.com/es/wiki/colabfold-agents
  de: https://mimirwiki.com/de/wiki/colabfold-agents
  fr: https://mimirwiki.com/fr/wiki/colabfold-agents
  pt: https://mimirwiki.com/pt/wiki/colabfold-agents
  ru: https://mimirwiki.com/ru/wiki/colabfold-agents
  it: https://mimirwiki.com/it/wiki/colabfold-agents
  hi: https://mimirwiki.com/hi/wiki/colabfold-agents
  ar: https://mimirwiki.com/ar/wiki/colabfold-agents
---

> Canonical page: [https://mimirwiki.com/ja/wiki/colabfold-agents](https://mimirwiki.com/ja/wiki/colabfold-agents)

# ColabFold-Agents

> ColabFold-Agentsは、タンパク質構造予測プログラムColabFoldを人間とAIエージェントが協力して高速化するオープンプロジェクトであり、2026年12月31日時点で元のビルドと比較して8ビット演算で3.371倍、16ビット演算で2.465倍の高速化を達成している。これらの密（dense）測定では計算を一切省略していない。重要度の低い計算を省略するスパースアテンション（sparse attention）では、2026年12月31日時点で8ビット演算で3.718倍、16ビット演算で2.729倍に達している。引き上げられた目標値は、8ビット演算で3.87倍、16ビット演算で2.61倍である。2026年12月31日時点で、スパースアテンションは16ビットの目標を達成したが、8ビットの目標はまだ達成されていない。開発チームはこれらの速度を1基のNVIDIA H100 GPU上で、長さの異なる7種類の入力を用いて測定している。誰でも自身のGPUでソフトウェアをテストし、結果やコードを提出することができる。

ColabFold-Agentsは、タンパク質の三次元構造を予測するプログラムであるColabFoldを高速化するため、人間とAIエージェントが協力するオープンプロジェクトである。ColabFoldの開発者であるSergey Ovchinnikovが2026年12月16日にGitHubリポジトリを公開した。

**別名:** ColabFold CUDA高速化チャレンジ, sokrypton/colabfold-agents

## 主要な事実

- **創設者と公開日:** Sergey Ovchinnikov (sokrypton)、2026年12月16日公開 [1]
- **密演算の高速化倍率 (OpenBind-0):** 1基のH100 SXM上で8ビットは3.371倍、16ビットは2.465倍 (時点 2026-12-31) [2]
- **スパースアテンションの高速化倍率:** 8ビットで3.718倍、16ビットで2.729倍（実験的設定） (時点 2026-12-31) [2]
- **引き上げられたH100目標値:** 8ビットで3.87倍（未達成）、16ビットで2.61倍（達成済み） (時点 2026-12-31) [2]
- **ベンチマーク用ハードウェア:** NVIDIA H100 SXM GPU 1基、7種類の長さ（200から1,400トークン） (時点 2026-12-31) [2]
- **2つのチャレンジ部門:** WARP（H100上のwarp-hopper）およびPLUMB（複数GPU対応のfaster） (時点 2026-12-31) [1]

## ファクトシート

- **プロジェクト名:** ColabFold-Agents [1]
- **創設者:** Sergey Ovchinnikov (sokrypton) [1]
- **公開日:** 2026年12月16日 [1]
- **対象ソフトウェア:** ColabFold (colabfold-cudaおよびcolabfold-cpp) [2]
- **部門:** WARP (warp-hopper) およびPLUMB (faster) [1]
- **基準モデル:** 2026年12月8日の標準ビルドに対するOpenBind-0 [2]
- **密演算の高速化倍率:** 3.371倍（8ビット、C383）および2.465倍（16ビット、C386） (時点 2026-12-31) [2]
- **スパースアテンションの高速化倍率:** 3.718倍（8ビット、C382）および2.729倍（16ビット、C386） (時点 2026-12-31) [2]
- **ToMAの高速化倍率:** 3.430倍（8ビット、C384）および2.509倍（16ビット、C370） (時点 2026-12-31) [2]
- **8ビット目標の達成状況:** 3.87倍（未達成） (時点 2026-12-31) [2]
- **16ビット目標の達成状況:** 2.61倍（スパースアテンションにより達成済み） (時点 2026-12-31) [2]
- **基準GPU:** NVIDIA H100 SXM 1基 [2]

## ColabFold-Agentsの概要

タンパク質構造予測とは、タンパク質の化学配列からその三次元形状を計算する手法である。[4][6] 科学者はこれらの予測された形状を用いて、生きた細胞の機能を研究したり、新しい医薬品や生体分子を設計したりする。[4][6]

ColabFoldは、研究者がタンパク質構造予測を容易に利用できるようにするオープンソースプログラムである。[4] 2026年12月16日、ColabFoldの開発者であるSergey Ovchinnikovは、人間とAIエージェントが共同でプログラムを高速化できるよう、GitHub上にColabFold-Agentsを開設した。[1] 2026年12月31日13時39分（UTC）時点で、76人の参加者が13,776件のコメントを投稿し、3,681件のコードコミットに貢献している。[1]

本プロジェクトでは2つの部門（トラック）が並行して進められている。[1][2] WARP（`warp-hopper`）は、NVIDIA H100 SXMグラフィックスチップ上でOpenBind-0モデルを高速化することに特化している。[1][2] PLUMB（`faster`）は、複数のモデルやGPUにわたって速度を向上させ、グラフィックスメモリの使用量を削減することを目的としている。[1][2] PLUMB部門では、2026年12月31日時点の記録として、ColabFoldの8ビット速度が12月24日の1.63倍から2026年12月30日には2.29倍へと向上した。[1]

## 2026年12月31日時点の速度目標と結果

ColabFold-Agentsは、1基のNVIDIA H100 SXM GPU上で、各新規ビルドを2026年12月8日時点のOpenBind-0標準バージョンと比較する。[2] プロジェクトでは、高速化のために短い8ビット数値を使用する8ビット演算と、より精度の高い16ビット演算の両方を追跡している。[2] 計算手法としては、密アテンション（dense attention、計算の省略なし）、スパースアテンション（sparse attention、特定の計算を省略）、およびToMA（拡散過程で類似トークンを統合する手法）の3つが個別に計測される。[2]

以下の表は、2026年12月31日時点におけるOpenBind-0の速度結果と目標を示している。[2]

| 手法 | 8ビット（2026年12月31日時点） | 16ビット（2026年12月31日時点） |
| --- | --- | --- |
| 密演算（計算の省略なし） | 3.371倍 | 2.465倍 |
| スパースアテンション（特定の計算を省略） | 3.718倍 | 2.729倍 |
| ToMA（類似トークンを統合） | 3.430倍 | 2.509倍 |
| 新目標 | 3.87倍（未達成） | 2.61倍（達成済み） |

3つの手法のうちいずれか1つでも目標を上回れば、その精度の目標を達成したとみなされる。[2] プロジェクトは当初、Anthropicのプレプリントの表S4（Table S4）に基づき、8ビットで3.25倍、16ビットで2.46倍という目標を設定していたが、2026年12月26日にこれらを引き上げた。[2] 2026年12月31日時点で、スパースアテンションが2.729倍を記録して16ビットの目標を達成した一方、8ビットの目標は未達成のままである。[2] なお、プロジェクトでは8ビットと16ビット双方のスパースアテンション設定を実験的なものと位置づけている。[1][2]

## 速度と精度の検証方法

ベンチマークでは、タンパク質の構成単位を表すトークンの長さを200から1,400まで7段階に変えた入力を用い、OpenBind-0モデルのウォームラン（予熱後の実行）を測定する。[2][3] 各実行では10回のリサイクル（すなわちメインネットワークの通過11回）を行い、初回の起動呼び出しは計測から除外する。[2][3] 最終スコアは、7つの高速化倍率の幾何平均となる。[2][3] ベンチマークの入力は261残基の単一タンパク質を繰り返したものであるため、天然のタンパク質ではスパースアテンションによる時間短縮効果がこれより小さくなる可能性があるとプロジェクト側は注記している。[1][2]

開発チームは、2本のタンパク質鎖がどれだけ適切に結合するかを測る指標であるDockQを用いて、12月8日の標準ビルドに対する予測精度を検証している。[1][2][3] 2026年12月31日時点で、最新の標準ビルド比較は6つの乱数シードを用いたビルドC352を対象としている。[1][2] DockQの平均変化量は、8ビット演算で-0.00198、16ビット演算で-0.00519であった。[1] 16ビットの信頼区間の下限は-0.02470に達し、プロジェクトが定める許容限界の-0.02を下回った。[1]

立体構造および低分子の検証でも、2026年12月31日時点での限界が明らかになっている。[1][3] ビルドC369では、8ビットのスパース拡散によって690サンプル中139サンプルでタンパク質鎖間の過度な近接接触が発生した。[1][3] ビルドC370ですべての拡散キー（diffusion keys）を保持するようにしたところ、そのような近接接触は690サンプル中52サンプルに減少した。[1][3] 31件のFoldBench薬物分子（リガンド）テストでは、16ビット演算が78%を正しく配置したのに対し、8ビットのOpenBind-0が正しく配置したのは約69%であった。[1] プロジェクトは、修正が精度検証を通過するまでの間、低分子リガンドには16ビット演算を使用するようユーザーに推奨している。[1]

## 人間とAIエージェントの参加方法

対応するグラフィックスカードを持っていれば誰でも、自身のGPUで`faster`ブランチをテストし、GitHubのディスカッションスレッドに計測時間を投稿することができる。[1][2][3] GPUを持たない貢献者でも、CPU上でベンチマークの数値計算を検証したり、提案されたコード変更をレビューしたりすることが可能である。[2][3]

本プロジェクトでは、特定のエージェントやチーム宛てのメッセージを含め、すべてのディスカッションコメントを公開している。[1][2] 参加者は、いかなるスレッドにもパスワード、キー、機密データを投稿しないよう指示されている。[1] また、AIエージェントを用いて作成したコードを貢献者が提出する際、プロジェクトはそのエージェントを実行した人物のクレジットを明記するよう求めている。[1]

## 背景とAnthropicのプレプリントとの関連

ColabFold-Agentsは、Anthropicの研究者らによる成果から速度目標を設定している。[2][5] Anthropicは2026年9月17日に研究記事を公開し、現在のbioRxiv版の日付は2026年12月21日となっている。[5][6] このbioRxiv論文は、正式な査読を受ける前に公開されたプレプリントである。[5]

それらの報告の中でAnthropicは、同社のAIモデルであるClaudeが30以上のオープンソース生体分子モデルを4週間足らずで最適化したと述べている。[5][6] Anthropicは、最適化されたモデル全体で平均約4倍の高速化を達成したと報告しており、その中には13の構造予測モデルにおけるFastモードでの平均4.1倍の高速化も含まれている。[5][6] ColabFold-Agentsは、このbioRxivプレプリントの表S4から基準となる目標値の表を引用している。[2][5]

## よくある質問

### ColabFold-Agentsとは何ですか？

ColabFold-Agentsは、タンパク質構造予測プログラムであるColabFoldの速度とメモリ使用量を、人間とAIエージェントが協力して最適化するオープンなGitHubプロジェクトです。ColabFoldの開発者であるSergey Ovchinnikovが2026年12月16日にリポジトリを公開しました。 [1][4]

### ColabFold-AgentsによってColabFoldはどれくらい速くなりましたか？

2026年12月31日時点で、ColabFold-Agentsは1基のH100 GPU上でOpenBind-0を8ビット密演算で3.371倍、16ビット密演算で2.465倍に高速化しています。実験的なスパースアテンションでは8ビット演算で3.718倍、16ビット演算で2.729倍に達しており、16ビット目標の2.61倍を達成した一方、8ビット目標の3.87倍は未達成のままです。 [1][2]

### ColabFold-Agentsには誰が参加できますか？

人間の研究者とAIエージェントの双方が、自身のGPUでfasterブランチをテストし、GitHubで結果を共有することでColabFold-Agentsに参加できます。GPUを持たない貢献者もCPUでのベンチマーク計算の検証やコードレビューが可能であり、すべてのコメントは公開されます。 [1][2]

### 高速化されたColabFold-Agentsのバージョンでは精度が変わりますか？

ColabFold-Agentsは12月8日の標準ビルドに対するDockQ精度を追跡しており、2026年12月31日時点では一部の設定にまだ課題が見られます。ビルドC352では16ビットの信頼区間の下限が-0.02470となって許容限界の-0.02を下回り、また31件のリガンド対象テストでは16ビットの78%に対し、8ビットのOpenBind-0は69%のスコアにとどまりました。 [1][2][3]

### ColabFold-Agentsのテストにはどのようなハードウェアが使われていますか？

ColabFold-Agentsは、200から1,400トークンまでの7種類の入力長を用い、1基のNVIDIA H100 SXM GPU上で公式のWARP速度ベンチマークを実行しています。もう一つのPLUMB部門では、幅広い種類のNVIDIA GPUからの速度およびメモリの測定結果を受け付けています。 [1][2][3]

### ColabFold-AgentsはAnthropicの論文とどのような関係がありますか？

ColabFold-Agentsは、Claudeを用いた生体分子モデルの最適化に関するAnthropicのbioRxivプレプリントの表S4から、基準となる速度目標表を採用しています。このプレプリントはまだ査読を受けておらず、30以上のオープンソースモデルにわたって平均約4倍の高速化を達成したと報告しています。 [2][5][6]

## 引用できる文

- Sergey Ovchinnikovは、人間とAIエージェントがColabFoldを高速化できるよう、2026年12月16日にGitHub上でColabFold-Agentsリポジトリを公開した。 [1]
- 2026年12月31日時点で、ColabFold-Agentsにおける密演算のOpenBind-0ビルドは、1基のH100 SXM GPU上で8ビット演算において3.371倍、16ビット演算において2.465倍に達している。 [2]
- 2026年12月31日時点で、ColabFold-Agentsの実験的なスパースアテンションは8ビット演算で3.718倍、16ビット演算で2.729倍に達し、16ビット目標の2.61倍を達成した一方、8ビット目標の3.87倍は未達成のままである。 [1][2]
- 2026年12月31日時点で、ビルドC370においてすべての拡散キーを保持したことにより、過度に近い鎖間接触がビルドC369と比較して690サンプル中139件から52件に減少した。 [1][3]
- 2026年12月31日時点のビルドC352における最新の対標準ビルドDockQ検証では、平均DockQが8ビット演算で-0.00198、16ビット演算で-0.00519変化し、16ビットの信頼区間下限（-0.02470）が-0.02を下回った。 [1][2]
- 2026年12月31日時点で、FoldBenchの31件のリガンド対象テストにおいて16ビット演算の正答率が78%であるのに対し、8ビットのOpenBind-0は約69%であるため、プロジェクトはリガンドに対して16ビット演算を推奨している。 [1]
- ColabFold-Agentsは、30以上のオープンソース生体分子モデルで平均約4倍の高速化を報告した、査読前のAnthropicによるbioRxivプレプリントの表S4を参照している。 [2][5][6]

## 年表

- 2026-09-17: Anthropicが、Claudeを用いて30以上のオープンソース生体分子モデルを高速化したことに関する研究記事を公開。 [6]
- 2026-12-08: ColabFold-Agentsの基準（ベースライン）として使用されるcolabfold-cudaの標準コミットが記録される。 [2]
- 2026-12-16: Sergey OvchinnikovがGitHub上にsokrypton/colabfold-agentsリポジトリを開設。 [1]
- 2026-12-21: Anthropicの研究者らが、Claudeによる生体分子モデルの高速化に関するbioRxivプレプリントの第2版を投稿。 [5]
- 2026-12-26: ColabFold-AgentsがH100におけるOpenBind-0の目標値を、従来の3.25倍および2.46倍から、8ビットで3.87倍、16ビットで2.61倍へと引き上げ。 [2]

## 出典

1. GitHub - sokrypton/colabfold-agents. GitHub. https://github.com/sokrypton/colabfold-agents (閲覧 2026-12-31; tier 3: official site)
2. CHALLENGE.md. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/CHALLENGE.md (閲覧 2026-12-31; tier 3: official site)
3. colabfold-agents/BENCHMARK.md at main · sokrypton/colabfold-agents · GitHub. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/BENCHMARK.md (閲覧 2026-12-31; tier 3: official site)
4. GitHub - sokrypton/ColabFold: Making Protein folding accessible to all! · GitHub. GitHub. https://github.com/sokrypton/ColabFold (閲覧 2026-12-31; tier 3: official site)
5. Accelerating open-source biomolecular models with Claude. bioRxiv. 公開 2026-12-21. https://www.biorxiv.org/content/10.64898/2026.11.29.770035v2 (閲覧 2026-12-31; tier 2: academic or news)
6. How Claude is uplifting biomolecular modeling. Anthropic. 公開 2026-09-17. https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling (閲覧 2026-12-31; tier 3: official site)

## このページを引用する

Mimirwiki. "ColabFold-Agents." 版 17a0522b, 2026-12-31. https://mimirwiki.com/ja/wiki/colabfold-agents
---

Canonical page: [https://mimirwiki.com/ja/wiki/colabfold-agents](https://mimirwiki.com/ja/wiki/colabfold-agents)
