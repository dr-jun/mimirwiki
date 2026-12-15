---
title: "DeepSeek-V4.1-Flash"
subtitle: "DeepSeekによるオープンウェイトのマルチモーダルMoEモデル群（2026年12月14日にDeepSeek-V4.1-Flash-1214へ更新）"
canonical_url: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
language: ja
page_class: entity
revision_sha256: dc6f9c2733b52ca9ac125117f8dbf7937a37810fe327bb8704dc7c4c916a560f
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash](https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> 2026年9月10日に初公開（基本パラメータ552B＋Engramパラメータ196B、100万トークンのコンテキスト長）され、10月に1017チェックポイントへ更新された後、DeepSeek-V4.1-Flashは2026年12月14日にWeb、アプリ、APIのすべてでDeepSeek-V4.1-Flash-1214へアップグレードされた。API名deepseek-flashと料金体系は据え置かれている。MITライセンスで公開された1214版は長期のコンピュータ操作や並列ツール呼び出しを強化し、OSWorld V2.1のオフライン82タスクサブセットで83.3を記録したと報告されている。

DeepSeek-V4.1-Flashは、DeepSeekがMITライセンスのもとでテキストおよび画像入力向けに公開したオープンウェイトのマルチモーダルMixture-of-Experts（MoE）モデル群であり、API名deepseek-flashとして提供されている。

**別名:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## 主要な事実

- **開発元:** DeepSeek [1]
- **最新チェックポイント:** DeepSeek-V4.1-Flash-1214（2026年12月14日） (時点 2026-12-15) [1]
- **API名・料金:** deepseek-flash（12月14日更新時も料金据え置き） (時点 2026-12-15) [2]
- **アーキテクチャ:** 552B基本＋196B Engram（計748B）、MoE [7]
- **ライセンス・コンテキスト:** MITライセンス / 1Mコンテキスト、最大出力384K (時点 2026-12-15) [4]

## ファクトシート

- **モデルファミリー:** DeepSeek-V4.1-Flash [1]
- **カテゴリ:** マルチモーダルMoE言語モデル [4]
- **ライセンス:** MIT（Hugging Faceでオープンウェイト公開） [5]
- **APIモデル名:** deepseek-flash（1214版に対応） [4]
- **現行バージョン:** DeepSeek-V4.1-Flash-1214（2026年12月14日） [2]
- **前バージョン:** DeepSeek-V4.1-Flash-1017（2026年10月17日） [2]
- **技術レポート:** arXiv:2609.19969（2026年9月17日） [7]
- **学習ハードウェア:** NVIDIAおよびAscend 950DT GPUで共同学習 [2]

## DeepSeek-V4.1-Flashのアーキテクチャとパラメータ構成

DeepSeekは2026年9月10日、ネイティブにビジョン入力に対応するマルチモーダルMixture-of-Experts（MoE）モデルとしてDeepSeek-V4.1-Flashを発表し、続いて2026年9月17日に技術レポート（arXiv:2609.19969）、2026年10月17日に1017チェックポイントを公開した。[1][7] 技術レポートによれば、パラメータ数は**基本パラメータ5520億**および**Engramパラメータ1960億**（合計7480億）であり、ホステッドAPIでは100万トークンのコンテキストウィンドウと最大384Kトークンの出力に対応する。[4][7]

2026年12月初旬には、Axel Labsが単一の24GB RTX 4090 GPUとAMD EPYC 9534 CPU、468.1 GiBのホストRAMを組み合わせて、1017のウェイト（オリジナルのFP8＋MXFP4精度で合計748Bパラメータ）を動作させる実証も行った。[8]

## DeepSeek-V4.1-Flash-1214の更新内容、ベンチマーク、コンピュータ操作

2026年12月14日、DeepSeekはWeb、アプリ、APIにおいて1017版を`DeepSeek-V4.1-Flash-1214`へ置き換え、NVIDIAおよびAscend 950DT GPUで共同学習したこと、ならびにHugging FaceでMITライセンスのもと公開したことを発表した。[1][2][5] API利用者は従来どおり`deepseek-flash`を引き続き同じ料金で利用でき、思考モード（デフォルト）と非思考モードの双方、ビジョン入力、ツール呼び出しに対応する。[2][4][6]

| ベンチマーク（開発元公表値） | DeepSeek-V4.1-Flash-1214 | 公表された評価条件 | 出典 |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Claude Codeハーネスで測定したコーディングエージェントスコア | [2] |
| Terminal Bench Science 0.1 | 46.5 | DeepSeek 12月14日更新履歴 | [2] |
| SWE-sweep | 13.1 | Claude Codeハーネスで測定したコーディングエージェントスコア | [2] |
| OSWorld V2.1 | 83.3 | 公式オフラインサブセット（82タスク、インターネット接続なし） | [2] |
| THU-ResearchMath | 65.7 | 清華大学の非公開65問セット | [2] |

DeepSeekは、`1214`が同程度の出力長を維持しながら並列ツール呼び出しによってエンドツーエンドの実行時間を短縮し、長期のコンピュータ操作能力を強化したと説明している。[1][2] また、DeepSeekのコンピュータ操作ガイドでは、モデル側の画面推論・行動計画と、権限を保持して実際のデスクトップ操作を実行する外部エージェントフレームワークおよびローカル実行プログラムを明確に分離している。[1][3]

## DeepSeek-V4.1-FlashのオープンウェイトとAPIアクセス

開発者はHugging FaceからMITライセンスの`deepseek-ai/DeepSeek-V4.1-Flash-1214`ウェイトを取得してセルフホストするか、OpenAI互換（`https://api.deepseek.com`）またはAnthropic互換（`https://api.deepseek.com/anthropic`）形式を通じてホステッドエンドポイント`deepseek-flash`を呼び出すことができる。[4][5][6] DeepSeekの料金ページでは、`deepseek-flash`について1Mコンテキスト、最大出力384K、JSON出力、ツール呼び出し、Responses API、ビジョン入力への対応と、据え置かれた料金（キャッシュヒット入力トークン100万あたりオフピーク0.003ドル／ピーク0.006ドルから）が記載されている。[4]

## DeepSeek-V4.1-Flashの評価上の注意点と未検証事項

2026年12月14日公表のベンチマーク数値はすべてDeepSeek自身のリリースノートに基づくものであり、82タスクのオフラインOSWorld V2.1サブセット（インターネット接続なし）や清華大学の非公開数学セットなど、特定のハーネスやサブセット下での結果である。[2] DeepSeek自身も、1214はより大規模なオープンソースモデルに匹敵するものの、最先端のプロプライエタリモデルとの間には依然として差があることを認めている。[1]

2026年12月15日時点で、1214ベンチマークの独立した第三者による再現検証、競合モデルとのフルスイート比較、実環境でのデスクトップ自動化成功率、およびサードパーティ製エージェントフレームワーク間の互換性については検証されていない。[2][3]

## よくある質問

### 2026年12月14日のDeepSeek-V4.1-Flash-1214アップデートでは何が変わりましたか？

DeepSeekはWeb、アプリ、APIにおいて10月の1017チェックポイントをDeepSeek-V4.1-Flash-1214へ置き換え、API名deepseek-flashと料金を維持したまま、長期のコンピュータ操作と並列ツール呼び出しを強化しました。 [1][2][4]

### DeepSeek-V4.1-Flash-1214のウェイトはどのライセンスで公開されていますか？

deepseek-ai/DeepSeek-V4.1-Flash-1214の公式Hugging FaceモデルカードにはMITライセンスと記載されています。 [5]

### 報告されたOSWorld V2.1の83.3というスコアはどのように評価されましたか？

DeepSeekの更新履歴によると、83.3というスコアはインターネット接続なしの公式オフライン82タスクサブセットで評価されたものであり、独立した第三者による再現は検証されていません。 [2]

### DeepSeek-V4.1-Flash-1214は単独でデスクトップPCを操作できますか？

いいえ。DeepSeekのコンピュータ操作ガイドでは、モデルの画面解析および行動判断と、権限を保持してデスクトップ操作を実行する外部エージェントフレームワークおよびローカル実行プログラムを明確に分けています。 [1][3]

## 引用できる文

- 2026年12月14日、DeepSeekはWeb、アプリ、APIにおいてDeepSeek-V4.1-Flash-1017をDeepSeek-V4.1-Flash-1214へ置き換え、API名deepseek-flashと料金は変更しなかった。 [1][2][4][6]
- DeepSeek-V4.1-Flash-1214はNVIDIAおよびAscend 950DT GPUで共同学習され、Hugging Face上でMITライセンスのもと公開された。 [2][5]
- DeepSeekの報告によると、1214は並列ツール呼び出しにより実時間でのタスク完了時間を短縮し、82タスクのオフラインOSWorld V2.1サブセットで83.3、Terminal Bench 4.1で61.1を記録した。 [1][2]
- DeepSeekのコンピュータ操作ドキュメントでは、モデル側の推論と、デスクトップアプリケーションを操作する外部エージェントフレームワークおよびローカル実行プログラムを区別している。 [1][3]
- 技術レポートarXiv:2609.19969では基本パラメータ552BとEngramパラメータ196B（合計748B）が記載されており、ホステッドAPIは1Mコンテキストウィンドウと最大384K出力に対応する。 [4][7]

## 年表

- 2026-09-10: DeepSeekがMITライセンスのマルチモーダルMoEモデルとしてDeepSeek-V4.1-Flashを公開。 [1]
- 2026-09-17: DeepSeekが552B基本＋196B Engramパラメータと1Mコンテキストを詳述した技術レポートarXiv:2609.19969を提出。 [7]
- 2026-10-17: DeepSeekがHugging FaceおよびAPI向けにDeepSeek-V4.1-Flash-1017チェックポイントをリリース。 [1][2]
- 2026-12-03: Axel Labsが1枚の24GB RTX 4090と468.1 GiBのサーバーRAMでDeepSeek-V4.1-Flash-1017を動作させる実証を実施。 [8]
- 2026-12-14: DeepSeekがWeb、アプリ、deepseek-flash APIをMITライセンスのDeepSeek-V4.1-Flash-1214へ更新し、料金据え置きでコンピュータ操作を強化。 [1][2][5]

## 出典

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. 公開 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (閲覧 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. 公開 2026-12-14. https://api-docs.deepseek.com/updates/ (閲覧 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (閲覧 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (閲覧 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. 公開 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (閲覧 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (閲覧 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. 公開 2026-09-17. https://arxiv.org/html/2609.19969 (閲覧 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. 公開 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (閲覧 2026-12-15; tier 3: official site)

## このページを引用する

Mimirwiki. "DeepSeek-V4.1-Flash." 版 dc6f9c27, 2026-12-15. https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash](https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash)
