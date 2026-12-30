---
title: "MiniCPM-o 5.5"
subtitle: "同時に聴き、見て、話すオープンAIモデル"
canonical_url: https://mimirwiki.com/ja/wiki/minicpm-o-5-5
language: ja
page_class: entity
revision_sha256: a9e9d996f5076eca19d533b61f7b5ee4bca7c3686cfd048048a65fa9573be3e9
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/minicpm-o-5-5.md
  txt: https://mimirwiki.com/ja/wiki/minicpm-o-5-5.txt
  json: https://mimirwiki.com/ja/wiki/minicpm-o-5-5.json
  jsonld: https://mimirwiki.com/ja/wiki/minicpm-o-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/minicpm-o-5-5
  ko: https://mimirwiki.com/ko/wiki/minicpm-o-5-5
  zh: https://mimirwiki.com/zh/wiki/minicpm-o-5-5
  es: https://mimirwiki.com/es/wiki/minicpm-o-5-5
  de: https://mimirwiki.com/de/wiki/minicpm-o-5-5
  fr: https://mimirwiki.com/fr/wiki/minicpm-o-5-5
  pt: https://mimirwiki.com/pt/wiki/minicpm-o-5-5
  ru: https://mimirwiki.com/ru/wiki/minicpm-o-5-5
  it: https://mimirwiki.com/it/wiki/minicpm-o-5-5
  hi: https://mimirwiki.com/hi/wiki/minicpm-o-5-5
  ar: https://mimirwiki.com/ar/wiki/minicpm-o-5-5
---

> Canonical page: [https://mimirwiki.com/ja/wiki/minicpm-o-5-5](https://mimirwiki.com/ja/wiki/minicpm-o-5-5)

# MiniCPM-o 5.5

> MiniCPM-o 5.5は、聞くことと話すことを同時に行うオープンAIモデルであり、2026年12月29日にApache 2.0の下で無料のモデルの重みが公開された。MiniCPM-o 5.5は、ユーザーが途中で遮ったり要求を変更したりすると即座に反応し、発話中であっても検索などのツールを呼び出すことができる。総パラメータ（学習された内部数値）は350億個で、一度に約30億個を活性化する。開発元は、MiniCPM-o 5.5がM4搭載iPad上でローカル動作可能であるとしている。公式の言語タグに記載されているのは英語と中国語のみである。

MiniCPM-o 5.5は、発話や外部ツールの利用を行いながら、リアルタイムのカメラ映像と音声を継続的に処理するオープンAIモデルである。清華大学のTHUNLPグループの研究者と中国のAI企業ModelBestが、MiniCPM-oシリーズの新版としてMiniCPM-o 5.5を開発した。まずModelBestが2026年12月23日にAPIアクセスを公開し、続いてOpenBMBが2026年12月29日にApache License 2.0の下でダウンロード可能なモデルの重みを公開した。

**別名:** MiniCPM-o-5_5, OpenBMB MiniCPM-o, ModelBest MiniCPM-o 5.5, 미니CPM-o 5.5

## 主要な事実

- **API公開:** 2026年12月23日 [1]
- **モデルの重み公開:** 2026年12月29日（Hugging FaceおよびModelScope） [1]
- **ライセンス:** Apache License 2.0（コードおよびモデルの重みが無料） [2]
- **モデル規模:** 総パラメータ数350億、ステップあたり約30億を活性化（35B-A3B MoE） [6]
- **公式言語タグ:** 英語および中国語のみ (時点 2026-12-30) [2]
- **重みの形式:** BF16、GGUF、GPTQ、AWQ、およびINT4 [2]

## ファクトシート

- **開発元:** 清華大学 THUNLPおよびModelBest（OpenBMB） [6]
- **API公開日:** 2026-12-23 [1]
- **モデルの重み公開日:** 2026-12-29 [1]
- **ライセンス:** Apache License 2.0 [2]
- **アーキテクチャ:** 35B-A3B 混合エキスパート（Mixture-of-Experts、MoE） [1]
- **総パラメータ数:** 350億 [6]
- **アクティブパラメータ数:** 推論ステップあたり約30億 [6]
- **コンテキストウィンドウ:** 256Kトークン（Sinaによる報道） [7]
- **公式言語タグ:** 英語、中国語 [2]
- **公開形式:** BF16、GGUF、GPTQ、AWQ、INT4 [2]
- **オンデバイスメモリ目標値:** 最適化後7.58 GiB（42.4 GiBから削減、開発元発表値） [1]
- **連携デスクトップアプリ:** CPM-o Desktop（Apache 2.0） [5]

## MiniCPM-o 5.5の概要

MiniCPM-o 5.5は、ライブ映像の視聴、音声の聴取、発話、および外部ツールの呼び出しを同時に行うオープンなマルチモーダルAIモデルである。[1][2] 清華大学の自然言語処理研究室（THUNLP）と中国のAI企業ModelBestが、OpenBMBプロジェクトの下でこのモデルを構築した。[1][6] 開発元はMiniCPM-o 5.5について、世界初のネイティブな全二重オムニモーダルエージェントモデル（native full-duplex omni-modal agent model）と表現している。[1][6]

ModelBestは2026年12月23日に開催したTechDayイベントでMiniCPM-o 5.5を発表し、開発者向けにオンラインデモとAPIを公開した。[1][6] その6日後の2026年12月29日、OpenBMBはダウンロード可能なモデルの重み、ドキュメント、およびデプロイメントガイドをオープンソース公開した。[1] これに先立ち、12月24日付のPandailyおよびSina（新浪）の報道では、ダウンロード用ファイルが一般公開される前のAPI公開が取り上げられていた。[6][7] 以下の表は、2026年12月30日時点でOpenBMBのGitHub、Hugging Face、および報道各社で公開されている主な仕様をまとめたものである。[1][2][6]

| 項目 | 詳細 |
| --- | --- |
| API公開 | 2026年12月23日 |
| モデルの重み公開 | 2026年12月29日 |
| ライセンス | Apache 2.0 |
| 規模 | 総パラメータ数350億、一度に約30億を活性化 |
| 記載言語 | 英語、中国語 |
| ファイル形式 | BF16、GGUF、GPTQ、AWQ、INT4 |

パラメータとは、AIモデルが入力を理解し応答を生成するために使用する、学習された内部数値のことである。[6] MiniCPM-o 5.5は混合エキスパート（Mixture-of-Experts、MoE）設計を採用しており、合計350億個のパラメータを保持しながら、各ステップでは約30億個のみを活性化する。[6][7] Sinaの報道によると、MiniCPM-o 5.5はモデルがアクティブに保持できる会話履歴の量を定めるコンテキストウィンドウとして、256Kトークンに対応している。[7]

## MiniCPM-o 5.5における聴取・発話・動作の仕組み

MiniCPM-o 5.5は、電話のように双方が同時に話したり聞いたりできる双方向通信方式である全二重対話（full-duplex interaction）を採用している。[1][2] 従来の音声システムは通常、ユーザーが話し終えるのを待ってから応答の処理を開始していた。[2][7] MiniCPM-o 5.5は、自身が発話している最中や外部ツールを実行している間も、カメラのライブフレームやマイク音声の読み取りを継続する。[1][2]

OpenBMBの説明によると、MiniCPM-o 5.5はOmniAgent-Flowと呼ばれるフレームワーク上で動作する。[1][2] OmniAgent-Flowは、1秒間を映像、音声、発話、推論、ツール呼び出しのための高速なスロットに分割するスケジューリング技術である時分割多重化（time-division multiplexing、TDM）を使用している。[1][2] すべてのストリームが単一のタイムラインを共有しているため、ユーザーが途中で遮ったり指示を変更したりすると、モデルは即座に調整を行う。[1][2] Pandailyは、前モデルのMiniCPM-o 4.5も視聴・聴取・発話を同時に行えたものの、MiniCPM-o 5.5ではリアルタイムの推論と会話途中のツール利用が追加されたと指摘している。[6]

また、開発者はDuFlexと呼ばれるレイヤーを通じてMiniCPM-o 5.5をカスタマイズできる。[1][2] DuFlexを使用すると、映像や画面フィード内でモデルに何を監視させるか、いつ待機して沈黙を保つか、応答を音声と視覚的カードのどちらで提示するかを設定できる。[2][6] 長時間を要するタスク向けに、OpenBMBはCPM-o Desktopというオープンソースアプリを公開した。[5] CPM-o Desktopは、フォアグラウンドでMiniCPM-o 5.5にリアルタイムの会話を処理させつつ、時間のかかるタスクをバックグラウンドへ送る。[1][5] このアプリはAgentBusと呼ばれるメッセージバスを通じて、CodexやClaude Codeといったバックグラウンドのコーディングツールを連携させる。[1][5]

## デバイスおよびサーバー上でのMiniCPM-o 5.5の実行

OpenBMBは、ローカルデバイスとサーバー推論エンジンの両方で動作するようにMiniCPM-o 5.5を設計した。[1][2] 量子化とは、モデルの数値をより低い精度で保存することで、少ないメモリに収めて高速に動作させる圧縮手法である。[2][3] OpenBMBによると、独自の先読みエキスパートスケジューリングソフトウェアであるLookahead Expert Scheduling 2.0（LES 2.0）と量子化の最適化により、オンデバイスのメモリ使用量を42.4 GiBから7.58 GiBへと82パーセント削減したとしている。[1][2]

OpenBMBの報告では、これらの最適化によって、最も遅い上位5パーセントのフレーム判断にかかる時間であるP95判断レイテンシ（P95 decision latency）が、2.28秒から0.88秒に短縮された。[1][2] これらの改良に基づき、OpenBMBはMiniCPM-o 5.5がM4搭載iPad上でリアルタイムの全二重対話をローカル実行できるとしている。[1][2] Apple Silicon搭載Mac向けには、CPM-o DesktopのリポジトリにワンクリックのローカルQ4_K_Mセットアップが記載されており、32 GBのユニファイドメモリとダウンロード用に約23 GiBの容量が推奨されている。[5] Hugging FaceのGGUFリポジトリには、4ビットのQ4_K_M（21.2 GB）や8ビットのQ8_0（36.9 GB）などの圧縮ファイルが掲載されている。[3] 非圧縮の16ビットF16ファイルは69.4 GBである。[3]

ローカルまたはクラウドサーバーを運用する開発者向けに、OpenBMBはvLLM、vLLM-Omni、SGLang-Omni、llama.cpp、llama.cpp-omni、およびHugging Face Transformersへの対応を挙げている。[1][2] vLLMの公式対応モデル（Supported Models）ページでは、openbmb/MiniCPM-o-5_5がMiniCPMOアーキテクチャの下に掲載されており、テキスト出力に関する注記が付されている。[4] またOpenBMBによると、公開初日からHuawei Ascend、Intel、AMD、MetaX、Houmo AI、およびCalculetのチップ上で動作が確認されており、FlagOSを通じてさらに多くのチップに対応するとしている。[1]

## 開発元が報告したMiniCPM-o 5.5のテストスコア

OpenBMBは、GitHubおよびHugging FaceのページでMiniCPM-o 5.5のベンチマークスコアを公開した。[1][2] 以下の表にあるすべてのスコアは開発元が直接測定・報告したものであり、OpenBMBはこの結果について、1000億パラメータ未満のオムニモーダルモデルの中で最高水準（state-of-the-art）であるとしている。[1][2]

| テスト | MiniCPM-o 5.5 | 比較対象モデル |
| --- | --- | --- |
| Omni-StreamingEval | 76.6 | Doubao-Seed-Realtime-1.0 61.5 |
| FDB v1.5 | 86.4 | GPT-Live-1 80.1 |
| FDB v3 | 60.0 | Gemini 4 Live 59.0 |

これに先立ち12月23日のModelBestのTechDayイベントで発表されたスコアは、2つのベンチマークで数値がわずかに異なっていた。[6][7] PandailyとSinaは、TechDayでの発表値として、FDB v3の60パーセントに加え、Omni-StreamingEvalで75.1、FDB v1.5で88.3であったと報じている。[6][7] またPandailyは、ライブストリーム中のツール利用を測るModelBest独自のテストであるOmniLiveActで37、音声エージェントテストのtau-Voiceで87.7という開発元スコアも報じた。[6]

Sinaはさらに、MiniCPM-o 5.5と視覚言語モデルのMiniCPM-V 4.7 35B-A3Bを比較したModelBestの追加評価数値を報じた。[7] それらの開発元テストにおいて、MiniCPM-o 5.5は視覚理解で平均70.8、言語タスクで平均79.4を記録した。[7] ModelBestはこれらの結果を、リアルタイム音声機能を追加しても中核となるテキストおよび画像処理能力が維持されている証拠として提示した。[7]

## MiniCPM-o 5.5のライセンス、ダウンロード、および対応言語

OpenBMBは、MiniCPM-o 5.5のコードとモデルの重みをApache License 2.0の下で配布している。[1][2] ソフトウェアライセンスはコードやモデルファイルを利用する際の法的条件を定めるものであり、Apache 2.0では著作権表示を行うことで個人利用、研究利用、商用利用を問わず無料で利用できる。[1][2] OpenBMBの連携アプリケーションであるCPM-o Desktopも、Apache License 2.0の下で公開されている。[5]

ユーザーはHugging FaceおよびModelScopeからMiniCPM-o 5.5のファイルをダウンロードでき、ドキュメントとセットアップ用コードはGitHubで公開されている。[1][2] OpenBMBはHugging FaceとModelScopeにおいて、フル精度用のBF16に加え、量子化版のGGUF、GPTQ、AWQ、INT4を合わせた5種類の重み形式を提供している。[2][3] またOpenBMBは、テキストおよび視覚デコードを高速化するためのオプションのドラフトモデル（draft model）としてDSparkをBF16形式で公開しているが、DSparkは全二重モードには対応していないと注記している。[2]

openbmb/MiniCPM-o-5_5の公式Hugging Faceモデルカードにおいて、言語メタデータに記載されているのは英語と中国語のみである。[2] モデルの公式言語タグに韓国語は含まれていない。[2] これとは別に、CPM-o Desktopのユーザーインターフェースには、簡体字中国語、英語、フランス語、ロシア語、日本語、韓国語の6つのメニュー言語が標準搭載されている。[5]

## よくある質問

### MiniCPM-o 5.5とは何ですか？

MiniCPM-o 5.5は、清華大学のTHUNLPグループとModelBestが開発した、視聴・聴取・発話・ツール呼び出しを同時に行うオープンAIモデルです。総パラメータ数350億の混合エキスパート（Mixture-of-Experts）アーキテクチャを採用しており、ステップあたり約30億のパラメータを活性化します。 [1][6]

### MiniCPM-o 5.5は無料で利用できますか？

MiniCPM-o 5.5のモデルの重みとコードは、個人利用と商用利用の両方を認めるApache License 2.0の下で無料でダウンロードおよび利用が可能です。ModelBestによる12月23日のAPI公開に続き、OpenBMBが2026年12月29日にモデルファイルをオープンソース公開しました。 [1][2]

### MiniCPM-o 5.5はどこからダウンロードできますか？

MiniCPM-o 5.5のモデルの重みは、Hugging Faceのopenbmb/MiniCPM-o-5_5およびopenbmb/MiniCPM-o-5_5-gguf、またはModelScopeからダウンロードできます。ソースコード、セットアップガイド、APIリンクはGitHubリポジトリのOpenBMB/MiniCPM-oで公開されており、デスクトップアプリはOpenBMB/CPM-o-Desktopでホストされています。 [1][2][3][5]

### MiniCPM-o 5.5はiPadやノートパソコンで動作しますか？

OpenBMBによると、LES 2.0と量子化によってメモリ使用量を7.58 GiBに削減することで、M4搭載iPad上でリアルタイムにローカル動作するとされています。Apple Silicon搭載Macについては、CPM-o DesktopのリポジトリでローカルQ4_K_Mセットアップ向けに32 GBのユニファイドメモリが推奨されています。 [1][2][5]

### MiniCPM-o 5.5はGPT-Live-1やGemini 4 Liveと比較してどうですか？

OpenBMBが公開した開発元テストでは、FDB v1.5においてGPT-Live-1の80.1に対し、MiniCPM-o 5.5は86.4を記録しました。同じOpenBMBのテストにおいて、MiniCPM-o 5.5はFDB v3でGemini 4 Liveの59.0に対して60.0、Omni-StreamingEvalでDoubao-Seed-Realtime-1.0の61.5に対して76.6を記録しています。 [1][2]

### MiniCPM-o 5.5は韓国語に対応していますか？

MiniCPM-o 5.5の公式Hugging Faceモデルカードの言語タグに記載されているのは英語と中国語のみで、韓国語は記載されていません。別途提供されている連携アプリのCPM-o Desktopには、標準搭載されている6つのインターフェース言語の1つとして韓国語が含まれています。 [2][5]

## 引用できる文

- ModelBestは2026年12月23日にMiniCPM-o 5.5のAPIを公開し、OpenBMBは2026年12月29日にダウンロード可能なモデルの重みをオープンソース公開した。 [1][6]
- MiniCPM-o 5.5は清華大学のTHUNLPグループとModelBestによって開発され、Apache License 2.0の下で公開されている。 [1][2][6]
- MiniCPM-o 5.5は、総パラメータ数350億、推論時のアクティブパラメータ数約30億の35B-A3B混合エキスパート（Mixture-of-Experts）アーキテクチャを採用している。 [1][6]
- OpenBMBによると、LES 2.0を用いたオンデバイス最適化により、MiniCPM-o 5.5のメモリ使用量が42.4 GiBから7.58 GiBへ、P95判断レイテンシが2.28秒から0.88秒へと削減され、M4搭載iPadでのローカル実行が可能になるとしている。 [1][2]
- GitHubおよびHugging Faceで開発元が自己報告したベンチマークにおいて、MiniCPM-o 5.5はOmni-StreamingEvalで76.6、FDB v1.5で86.4、FDB v3で60.0を記録した。 [1][2]
- OpenBMBは、Hugging FaceとModelScopeにおいてBF16、GGUF、GPTQ、AWQ、およびINT4形式でMiniCPM-o 5.5の重みを公開している。 [2][3]
- vLLMの公式対応モデル（Supported Models）ページには、MiniCPMOアーキテクチャの下にテキスト出力対応としてopenbmb/MiniCPM-o-5_5が掲載されている。 [4]
- openbmb/MiniCPM-o-5_5のHugging Faceモデルカードには、公式言語メタデータとして英語と中国語のみが記載されている。 [2]

## 年表

- 2026-12-23: ModelBestがTechDayイベントでMiniCPM-o 5.5を発表し、APIとオンラインデモへのアクセスを公開。 [1][6][7]
- 2026-12-24: PandailyとSinaが、MiniCPM-o 5.5のTechDayでの発表および開発元による自己報告ベンチマークスコアに関する記事を掲載。 [6][7]
- 2026-12-29: OpenBMBがHugging FaceとModelScopeにおいて、Apache License 2.0の下でMiniCPM-o 5.5のモデルの重みをオープンソース公開。 [1][2][5]
- 2026-12-30: CPM-o Desktopに、Apple Silicon搭載Mac向けのワンクリックローカルQ4_K_MセットアップおよびLivePilotによるmacOSコンピュータ操作機能が追加される。 [5]

## 出典

1. GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting.. OpenBMB. https://github.com/OpenBMB/MiniCPM-o (閲覧 2026-12-30; tier 3: official site)
2. openbmb/MiniCPM-o-5_5. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5 (閲覧 2026-12-30; tier 3: official site)
3. openbmb/MiniCPM-o-5_5-gguf. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (閲覧 2026-12-30; tier 3: official site)
4. Supported Models. vLLM. https://docs.vllm.ai/en/latest/models/supported_models/ (閲覧 2026-12-30; tier 3: official site)
5. GitHub - OpenBMB/CPM-o-Desktop: CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5 and other omni models.. OpenBMB. https://github.com/OpenBMB/CPM-o-Desktop (閲覧 2026-12-30; tier 3: official site)
6. ModelBest Unveils MiniCPM-o 5.5, a Native Full-Duplex Omnimodal Agent With Mid-Conversation Tool Use. Pandaily. 公開 2026-12-24. https://pandaily.com/modelbest-minicpm-o-5-5-native-full-duplex-omnimodal-agent (閲覧 2026-12-30; tier 2: academic or news)
7. 面壁智能MiniCPM-o 5.5亮相，全双工AI迈入原生智能体时代. Sina. 公開 2026-12-24. https://cj.sina.com.cn/articles/view/3996876140/ee3b7d6c001018dck (閲覧 2026-12-30; tier 2: academic or news)

## このページを引用する

Mimirwiki. "MiniCPM-o 5.5." 版 a9e9d996, 2026-12-30. https://mimirwiki.com/ja/wiki/minicpm-o-5-5
---

Canonical page: [https://mimirwiki.com/ja/wiki/minicpm-o-5-5](https://mimirwiki.com/ja/wiki/minicpm-o-5-5)
