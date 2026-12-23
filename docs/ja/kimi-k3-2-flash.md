---
title: "Kimi K3.2 Flash"
subtitle: "高速性、コスト効率、100万トークンのコンテキストウィンドウを備えたMoonshot AIの軽量マルチモーダルAIモデル"
canonical_url: https://mimirwiki.com/ja/wiki/kimi-k3-2-flash
language: ja
page_class: entity
revision_sha256: 96d687af81198c0364d426795a9afc74067df6e8de701f4de531b9f8d3417d5b
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/kimi-k3-2-flash.md
  txt: https://mimirwiki.com/ja/wiki/kimi-k3-2-flash.txt
  json: https://mimirwiki.com/ja/wiki/kimi-k3-2-flash.json
  jsonld: https://mimirwiki.com/ja/wiki/kimi-k3-2-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/kimi-k3-2-flash
  ko: https://mimirwiki.com/ko/wiki/kimi-k3-2-flash
  zh: https://mimirwiki.com/zh/wiki/kimi-k3-2-flash
  es: https://mimirwiki.com/es/wiki/kimi-k3-2-flash
  de: https://mimirwiki.com/de/wiki/kimi-k3-2-flash
  fr: https://mimirwiki.com/fr/wiki/kimi-k3-2-flash
  pt: https://mimirwiki.com/pt/wiki/kimi-k3-2-flash
  ru: https://mimirwiki.com/ru/wiki/kimi-k3-2-flash
  it: https://mimirwiki.com/it/wiki/kimi-k3-2-flash
  hi: https://mimirwiki.com/hi/wiki/kimi-k3-2-flash
  ar: https://mimirwiki.com/ar/wiki/kimi-k3-2-flash
---

> Canonical page: [https://mimirwiki.com/ja/wiki/kimi-k3-2-flash](https://mimirwiki.com/ja/wiki/kimi-k3-2-flash)

# Kimi K3.2 Flash

> 2026年12月22日にMoonshot AIが発表した初のFlashティアモデルであり、Kimi.com、モバイルアプリ、Kimi Work、Kimi Codeで即時利用可能となった。APIアクセス（入力0.30ドル/100万トークン、出力1.20ドル/100万トークン）およびモデルウェイトは後日公開予定とされている。Moonshot AIはHuaweiおよびAlibaba製チップ上での品質低下のない最適化を主張しており、Artificial Analysisではスコア43を記録する一方、出力トークンの冗長性（1タスクあたり27.7万出力トークン）が計測されている。

Kimi K3.2 Flashは、中国のAI企業であるMoonshot AIが2026年12月22日に発表した軽量ネイティブマルチモーダル大規模言語モデル（LLM）であり、日常業務、コーディング、エージェント型ワークロードにおける高速性とコスト効率に重点を置いている。100万トークンのコンテキストウィンドウ（K3シリーズAPIドキュメント上では1,048,576トークン）を備え、Kimiの各種アプリやツールで提供が開始された一方、APIアクセスとモデルウェイト（重み）は数週間以内に公開予定と発表された。

**別名:** Moonshot AI K3.2 Flash, Kimi Flash, kimi-k3.2-flash

## 主要な事実

- **開発元:** Moonshot AI（中国） [1]
- **発表日:** 2026-12-22 [1]
- **コンテキストウィンドウ:** 100万トークン（K3シリーズ共通で1,048,576トークン） [2]
- **API提供状況（12月23日時点）:** 一般未公開（数週間以内に提供予定と発表、要営業問い合わせ） (時点 2026-12-23) [2]
- **発表済みAPI料金:** 入力 $0.30/MTok、出力 $1.20/MTok、キャッシュヒット $0.006/MTok (時点 2026-12-23) [2]
- **Artificial Analysis指数:** 43（v5.1、Max effort）、1タスクあたり27.7万出力トークン (時点 2026-12-23) [5]

## ファクトシート

- **モデル名:** Kimi K3.2 Flash（API ID: kimi-k3.2-flash） [2]
- **開発元:** Moonshot AI [1]
- **リリース日:** 2026年12月22日（一般向け・アプリ展開） [1]
- **入力モダリティ:** テキスト、画像、動画（Moonshotブログ）、Artificial Analysis上ではテキストおよび画像を記載 [1]
- **コンテキストウィンドウ:** 100万トークン（K3シリーズドキュメントでは1,048,576トークン） [2]
- **利用可能環境:** Kimi.com、モバイルアプリ（iOS/Android/HarmonyOS）、Kimi Work、Kimi Code (時点 2026-12-22) [1]
- **APIおよびウェイト状況:** 公開予定（数週間以内の提供を発表、パブリックAPIでは未提供） (時点 2026-12-23) [3]
- **発表済みAPI料金:** 入力 $0.30/MTok、出力 $1.20/MTok、キャッシュヒット $0.006/MTok (時点 2026-12-23) [2]

## Kimi K3.2 Flashの概要と位置付け

**Kimi K3.2 Flash**は、Moonshot AI初の小型「Flash」モデルであり、日常業務、コーディング、推論、文書処理、情報抽出、ブラウザ自動化における高速性とコスト効率に焦点を当てて**2026年12月22日**に発表された。[1] Moonshot AIによると、同モデルは**100万トークンのコンテキストウィンドウ**（APIドキュメントではK3シリーズモデルとして**1,048,576トークン**と記載）、ツール呼び出し（tool calling）、およびテキストに加えて**ネイティブの画像・動画入力**をサポートする。[1][2][3]（2026年12月23日時点で、Artificial Analysisの概要ページにはテキストと画像の入力モダリティおよびテキスト出力が記載されている。）[5]

Moonshot AIは、高負荷なタスクにおいてKimi K3.2 Flashをフラッグシップモデルである**Kimi K3.1 Pro**の下位に明確に位置付けており、他のフロンティアモデルとの間にも依然として性能差があることを認めている。[1] 同社は、K3.1 Proをオーケストレーター（統括役）とし、K3.2 Flashをコードベース探索、テスト、検証を担う並列サブエージェントとして組み合わせる運用を推奨している。[1] Neurohiveが指摘している通り、Moonshot AIはK3.2 Flashのパラメータ数、アーキテクチャ、および秒間トークン生成速度を公開していない。[8]

## Kimi K3.2 Flashの提供状況と発表済みAPI料金

2026年12月22日、Moonshot AIは**Kimi.com**、Kimiモバイルアプリ（iOS、Android、HarmonyOS）、**Kimi Work**（WindowsおよびmacOS）、**Kimi Code**（`/model`コマンドで選択可能）においてKimi K3.2 Flashの展開を開始し、全ユーザーへの反映には最大12時間かかる場合があるとした。[1] 一方で、**APIの一般提供およびオープンなモデルウェイトは今後の公開予定として発表されるにとどまっている**。Moonshot AIのブログでは双方が「数週間以内（in the coming weeks）」に続くと述べられており、Kimi APIの料金ページとクイックスタートページの双方で`kimi-k3.2-flash`は「Kimi APIプラットフォームではまだ利用できない（isn't available on the Kimi API Platform yet）」と明記され、希望者には営業担当への問い合わせを案内している。[1][2][3] Artificial Analysisも同様に、2026年12月23日時点で同モデルを「公開APIなし（No publicly available API）」かつプロプライエタリ（独自仕様）と分類している。[5]

公開されているKimi APIプラットフォームのドキュメントには、K3.1 Proと並んで`kimi-k3.2-flash`の発表済み料金が以下の通り記載されている（レート制限のクォータはAPI制限ドキュメントに基づきチャージ階層ごとに異なる）。[2][4]

| モデルID | 入力 | 出力 | キャッシュヒット | キャッシュ書き込み（5分） | キャッシュ書き込み（1時間） |
| --- | --- | --- | --- | --- | --- |
| `kimi-k3.2-flash`（発表値） | $0.30 / MTok | $1.20 / MTok | $0.006 / MTok | $0.30 / MTok | $0.60 / MTok [2] |
| `kimi-k3.1-pro` | $2.00 / MTok | $10.00 / MTok | $0.20 / MTok | $2.00 / MTok | $4.00 / MTok [2] |

K3.2 Flashのキャッシュヒット時の入力料金は、キャッシュなし入力と比較して98%の割引が適用されている。[1][5]

## Kimi K3.2 Flashの中国国産チップ最適化に関する主張

Moonshot AIは2026年12月22日の技術ブログおよびAFPや*The Straits Times*が報じたプレス声明において、Kimi K3.2 Flashが**HuaweiのAscend 950DT**や**Alibaba T-Head（平頭哥）のZhenwu M890**を含む多様なアクセラレータ上で動作するよう適合・最適化されたと述べた。[1][6] Moonshot AIは、この最適化により各チップの演算能力を活用し、**「モデル品質を一切損なうことなく（without any loss in model quality）」**効率的にトークンを生成できると**主張している**。[1][6]

この発表は、12月21日に米国議会で可決された[2026年輸出管理近代化法（Export Controls Modernization Act of 2026, S. 6088）](https://mimirwiki.com/ja/wiki/export-controls-modernization-act)（12月22日時点で大統領の署名待ち）を含む、米国の半導体輸出規制強化の動きと時期が重なった。[6] *i-SCOOP*が指摘している通り、2026年12月22日から23日の時点では、国産チップにおける「品質低下なし」という主張を検証した独立した第三者機関による監査結果は公表されていない。[7]

## Kimi K3.2 Flashのベンチマーク、トークン冗長性、および既知の制限事項

公開されている評価は、**Artificial Analysisによる独立テスト**と、テック系メディアが報じた**Moonshot AIによる自己報告ベンチマーク**から構成される。[5][7][8] - **独立機関Artificial Analysis Intelligence Index v5.1（推論エフォートMax）**: Kimi K3.2 Flashはスコア**43**を記録した（ブレンド価格0.15ドルから1ドルクラスの比較対象モデルの中央値26を大きく上回り、*i-SCOOP*やNeurohiveが報じた通りK3.1 Proの43に並び、[DeepSeek-V4.1-Flash](https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash)を5ポイント上回る）。[5][7][8] しかし、Artificial Analysisの計測では**1タスクあたりの出力トークン数が27.7万（277k）**に達している（中央値は13.5万、1タスクあたりの入力トークン数は**4,540万（45.4M）**、加重平均コストは**1タスクあたり1.54ドル**）。[5] *i-SCOOP*の試算によると、K3.1 Proの1タスクあたり81,000出力トークンと比較して、Flashは約**3.4倍の出力トークン**を生成するため、単価ベースでは88%低い出力トークン料金であっても、高難度タスクにおける実際の出力コスト削減幅は約59%に縮小する。[7] - **Moonshot AIの自己報告ベンチマーク主張（Neurohiveおよびi-SCOOPによる報道）**: Moonshot AIは、推論エフォートMax設定においてK3.2 Flashが**33個のベンチマーク中29個**でDeepSeek-V4.1-Flash-1214を上回り（Terminal-Bench 4.1の60.6対61.1、OSWorld v2.1の82.1対83.3を含む4項目で劣後）、MiniMax-M4に対してはHLE-Diamond（39.0対43.7）のみで下回ったとしている。[7][8] 報告されたスコアには、AutomationBench-AAの**76.0**、GDP.pdf v1.1の**49.0**、SWE-Marathon v1.2の**48.3**、APEX-Agentsの**76.2**が含まれる。[8]

また、Moonshot AIは発表ブログにおいて3つの**既知の制限事項**を文書化している。[1] - **過剰な説明（Over-explaining）**: 応答が冗長になる場合がある（「1文を求めたのに小論文が返ってくることがある」と表現されている）。希望する長さや形式を指定することで簡潔な回答を維持しやすくなる。[1] - **過剰思考（Overthinking）**: 推論エフォートをMaxに設定すると過剰に思考する傾向があるため、Moonshotは日常利用には**LowまたはHigh**を推奨し、Maxは最も困難なタスクに限定することを勧めている。[1] - **スコープの逸脱（Scope overreach）**: タスクの範囲外にあるファイルやディレクトリを探索する場合がある。Moonshotはサンドボックス化、ディレクトリ権限、承認制御と併せて、プロンプトや`AGENTS.md`で明示的な境界を設定することを推奨している。[1]

## よくある質問

### Kimi K3.2 FlashのAPIとモデルウェイトは現在利用可能ですか？

いいえ。2026年12月23日時点で、Kimi K3.2 FlashはKimi.com、モバイルアプリ（iOS、Android、HarmonyOS）、Kimi Work、およびKimi Codeで利用可能です。Moonshot AIはAPIアクセスとオープンウェイトを数週間以内に提供予定と発表しており、公式APIドキュメントにもkimi-k3.2-flashはプラットフォーム上でまだ利用できないと明記されています。 [1][2][3]

### Kimi K3.2 Flashの発表済みAPI料金はいくらですか？

Kimi APIプラットフォームのドキュメントによると、発表済みの料金は100万入力トークンあたり0.30ドル、100万出力トークンあたり1.20ドル、キャッシュヒット時の入力が100万トークンあたり0.006ドル（98%割引）です。加えて、キャッシュ書き込み料金は100万トークンあたり0.30ドル（5分）および0.60ドル（1時間）と記載されています。 [1][2]

### Kimi K3.2 FlashがHuaweiやAlibabaのチップ上で「品質低下なし」で動作するという主張は第三者によって検証されていますか？

いいえ。Huawei Ascend 950DTおよびAlibaba T-Head Zhenwu M890向けにモデル品質を損なうことなく最適化されたという内容は、Moonshot AIの技術ブログおよびAFPやThe Straits Timesが報じた声明における同社の主張です。2026年12月23日時点で、独立した第三者機関による検証は公表されていません。 [1][6][7]

### Artificial AnalysisにおけるKimi K3.2 Flashのスコアはどの程度で、なぜトークン量が重要になるのですか？

Artificial AnalysisのIntelligence Index v5.1（Maxエフォート）ではスコア43、1タスクあたりの平均コストは1.54ドルと報告されていますが、1タスクあたり27.7万出力トークン（中央値は13.5万）という高い冗長性が計測されています。i-SCOOPは、これがK3.1 Proの81,000出力トークンの約3.4倍に相当するため、トークン単価の差ほど実際の請求額の差は大きくならないと指摘しています。 [5][7]

### Moonshot AIが開示したKimi K3.2 Flashの制限事項は何ですか？

Moonshot AIは3つの制限事項を開示しています。過剰な説明（冗長な応答）、推論エフォートMax設定時の過剰思考（日常的なタスクにはLowまたはHighを推奨）、およびファイルやディレクトリ調査時のスコープ逸脱（明示的な境界設定とサンドボックス化を推奨）です。 [1]

## 引用できる文

- Moonshot AIは2026年12月22日、100万トークンのコンテキストウィンドウ（K3シリーズのドキュメントでは1,048,576トークン）を備えた初の軽量FlashモデルとしてKimi K3.2 Flashを発表した。 [1][2]
- 2026年12月23日時点で、Kimi K3.2 FlashはKimi.com、モバイルアプリ、Kimi Work、Kimi Codeで稼働しているが、APIアクセスとモデルウェイトは数週間以内の提供予定として発表されており、まだ一般公開されていない。 [1][2][3][5]
- 公式Kimi APIドキュメントには、kimi-k3.2-flashの発表済み料金として入力$0.30/MTok、出力$1.20/MTok、キャッシュヒット入力$0.006/MTokが記載されている。 [2]
- Moonshot AIは、Kimi K3.2 FlashがHuawei Ascend 950DTやAlibaba T-Head Zhenwu M890を含むチップ向けにモデル品質の低下なしで最適化されていると主張しているが、この主張に対する独立した監査は確認されていない。 [1][6][7]
- 独立機関Artificial AnalysisのIntelligence Index v5.1において、Kimi K3.2 Flash（Max）はスコア43を記録する一方、1タスクあたり27.7万出力トークンを生成している（1タスクあたり1.54ドル、入力トークン数4,540万）。 [5]
- Artificial Analysisの指標を比較したi-SCOOPの分析によると、Kimi K3.2 Flashは1タスクあたりKimi K3.1 Proの約3.4倍の出力トークンを生成する（277,000対81,000）。 [7]
- Moonshot AI自身のテスト実行結果を引用したNeurohiveおよびi-SCOOPによると、K3.2 FlashはMaxエフォートにおいて33個のベンチマーク中29個でDeepSeek-V4.1-Flash-1214を上回っている。 [7][8]
- 2026年12月23日時点で、Moonshot AIはK3.2 Flashのパラメータ数、モデルアーキテクチャ、ウェイトの公開日、オープンソースライセンス、およびパブリックAPIの提供開始日を明らかにしていない。 [1][2][8]

## 年表

- 2026-12-22: Moonshot AIがKimi K3.2 Flashを発表し、Kimi.com、モバイルアプリ、Kimi Work、Kimi Codeでの提供を開始するとともに、APIアクセス、料金体系、将来のオープンウェイト公開を予告。 [1][6]
- 2026-12-22: i-SCOOPおよびNeurohiveによる独立したベンチマーク分析が公開され、Artificial AnalysisのスコアとMoonshot AIの33項目ベンチマーク表を引用した比較が報じられる。 [7][8]

## 出典

1. Kimi K3.2 Flash Tech Blog: Cost-Efficient and Fast AI. Moonshot AI / Kimi. 公開 2026-12-22. https://www.kimi.com/en/blog/kimi-k3-2-flash (閲覧 2026-12-23; tier 3: official site)
2. Model Inference Pricing - Kimi API Platform. Moonshot AI / Kimi API Platform. https://platform.kimi.ai/docs/pricing/chat (閲覧 2026-12-23; tier 3: official site)
3. Kimi K3.2 Flash Quickstart - Kimi API Platform. Moonshot AI / Kimi API Platform. https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart (閲覧 2026-12-23; tier 3: official site)
4. Recharge and Rate Limiting - Kimi API Platform. Moonshot AI / Kimi API Platform. https://platform.kimi.ai/docs/pricing/limits (閲覧 2026-12-23; tier 3: official site)
5. Kimi K3.2 Flash - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/kimi-k3-2-flash (閲覧 2026-12-23; tier 2: academic or news)
6. China's Moonshot AI says new model can run on domestic chips. The Straits Times (AFP). 公開 2026-12-22. https://www.straitstimes.com/asia/east-asia/chinas-moonshot-ai-says-new-model-can-run-on-domestic-chips (閲覧 2026-12-23; tier 2: academic or news)
7. Kimi K3.2 Flash matches Kimi K3.1 Pro at a fraction of the price, but it writes 3.4 times as much. i-SCOOP. 公開 2026-12-22. https://www.i-scoop.eu/kimi-k3-2-flash/ (閲覧 2026-12-23; tier 2: academic or news)
8. Kimi K3.2 Flash: Beats DeepSeek V4.1 Flash at the Same Price. Neurohive. 公開 2026-12-22. https://neurohive.io/en/news/kimi-k3-2-flash-moonshot-benchmarks-pricing/ (閲覧 2026-12-23; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Kimi K3.2 Flash." 版 96d687af, 2026-12-23. https://mimirwiki.com/ja/wiki/kimi-k3-2-flash
---

Canonical page: [https://mimirwiki.com/ja/wiki/kimi-k3-2-flash](https://mimirwiki.com/ja/wiki/kimi-k3-2-flash)
