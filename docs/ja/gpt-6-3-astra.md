---
title: "GPT-6.3 Astra"
subtitle: "動画と音声を直接理解する機能と、ベータ版の持続的推論を追加したOpenAIの汎用AIモデル"
canonical_url: https://mimirwiki.com/ja/wiki/gpt-6-3-astra
language: ja
page_class: entity
revision_sha256: 9d99c1052f37c69fc448a17a48f18f1c4843bdf1a4c317fb5556ed7521ccf938
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/gpt-6-3-astra.md
  txt: https://mimirwiki.com/ja/wiki/gpt-6-3-astra.txt
  json: https://mimirwiki.com/ja/wiki/gpt-6-3-astra.json
  jsonld: https://mimirwiki.com/ja/wiki/gpt-6-3-astra.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-6-3-astra
  ko: https://mimirwiki.com/ko/wiki/gpt-6-3-astra
  zh: https://mimirwiki.com/zh/wiki/gpt-6-3-astra
  es: https://mimirwiki.com/es/wiki/gpt-6-3-astra
  de: https://mimirwiki.com/de/wiki/gpt-6-3-astra
  fr: https://mimirwiki.com/fr/wiki/gpt-6-3-astra
  pt: https://mimirwiki.com/pt/wiki/gpt-6-3-astra
  ru: https://mimirwiki.com/ru/wiki/gpt-6-3-astra
  it: https://mimirwiki.com/it/wiki/gpt-6-3-astra
  hi: https://mimirwiki.com/hi/wiki/gpt-6-3-astra
  ar: https://mimirwiki.com/ar/wiki/gpt-6-3-astra
---

> Canonical page: [https://mimirwiki.com/ja/wiki/gpt-6-3-astra](https://mimirwiki.com/ja/wiki/gpt-6-3-astra)

# GPT-6.3 Astra

> GPT-6.3 Astraは、OpenAIが2026年12月11日にChatGPT、Codex、OpenAI APIで公開した主力AIモデルで、APIでの識別子はgpt-6.3-astraである。動画と音声を直接理解する機能を備え、Plus、Pro、Businessの利用上限はGPT-6.2 Astraの3倍になった。Responses APIでは、実行期限が24時間の持続的推論をベータ版として利用できる。入力が27万2,000トークン未満の場合、APIの基本料金は100万トークン当たり入力8米ドル、出力40米ドルで据え置かれた。

GPT-6.3 Astraは、OpenAIが2026年12月11日に公開した、コーディング、ビジュアルデザイン、専門業務向けの汎用人工知能モデルである。アップロードされた動画や音声ファイルから動きや音を直接認識する機能に加え、APIでタスクの実行期限を最大24時間に設定できるベータ版の持続的推論モードを導入した。

**別名:** gpt-6.3-astra, OpenAI GPT-6.3 Astra

## 主要な事実

- **開発元:** OpenAI [1]
- **公開日:** 2026-12-11 [1]
- **APIモデルID:** gpt-6.3-astra [1]
- **API料金（入力27万2,000トークン未満）:** 100万トークン当たり入力8米ドル、キャッシュ済み入力0.40米ドル、出力40米ドル (時点 2026-12-12) [1]
- **持続的推論モードの実行期限:** 24時間（ベータ版、Responses API） (時点 2026-12-12) [4]

## ファクトシート

- **モデル名:** GPT-6.3 Astra [1]
- **開発元:** OpenAI [1]
- **公開日:** 2026-12-11 [1]
- **前世代モデル:** GPT-6.2 Astra [1]
- **API識別子:** gpt-6.3-astra [1]
- **ChatGPT・Codexの対象プラン:** Plus、Pro、Business、Edu、Enterprise (時点 2026-12-11) [1]
- **メディア分析:** 動画（MP4またはWebM、最大512 MB）と音声 (時点 2026-12-12) [5]
- **長時間タスク向けモード:** 持続的推論（ベータ版、実行期限24時間） (時点 2026-12-12) [4]
- **入力長に応じたAPI料金:** 100万トークン当たり、入力27万2,000トークン未満では入力8米ドル・出力40米ドル、27万2,000トークン超では入力16米ドル・出力60米ドル (時点 2026-12-11) [7]

## GPT-6.3 Astraの公開、提供状況、API料金

OpenAIは2026年12月11日にGPT-6.3 Astraを発表し、ChatGPTとCodexのPlus、Pro、Business、Edu、Enterpriseプランで順次提供を開始した。APIでも識別子`gpt-6.3-astra`で利用できるようになった。[1][2][8] OpenAIによると、同等のプランで[GPT-6.2](https://mimirwiki.com/ja/wiki/gpt-6-2) Astraと比較した場合、ChatGPT Plus、Pro、Businessの利用上限は3倍になり、APIの処理速度は標準モードと高速モードの両方で25%向上した。[1]

OpenAI APIでは、入力が27万2,000トークン未満のリクエストに対するGPT-6.3 Astraの基本料金はGPT-6.2 Astraと同じで、100万トークン当たり入力8米ドル、キャッシュ済み入力0.40米ドル、出力40米ドルである。[1][7] Artificial Analysisによると、GPT-6.3 Astraには長いコンテキスト向けの段階制料金が適用される。入力が27万2,000トークンを超える場合、リクエスト全体に対し、100万トークン当たり入力16米ドル、出力60米ドルで課金される。[7]

## GPT-6.3 Astraの動画・音声理解

GPT-6.3 Astraは、動きと音を直接認識できるAstraシリーズ初のモデルである。文字起こしや静止フレームだけに頼らず、発話、背景音、映像内の動きをまとめて分析できる。[1] 開発者はResponses APIとAgents APIから動画・音声理解を利用でき、エンドユーザーはChatGPT WorkとCodexで両機能を利用できる。[1][5][6]

OpenAIヘルプセンターの文書によると、動画理解（Video Understanding）と音声理解（Audio Understanding）は、ChatGPT WorkとCodexのPlus、Pro、Business、Enterpriseユーザー向けに提供される。同じアカウントでもWorkとCodexで利用可否が異なる場合があり、管理対象のワークスペースでは設定にも左右される。[5][6] 動画理解では最大512 MBのMP4またはWebMファイルをアップロードできる。一時チャット（Temporary Chat）やロックダウンモード（Lockdown Mode）が有効な場合は利用できない。[5] OpenAIは、タイムスタンプ、音声認識、小さな音や重なり合う音の認識、話者の特定に漏れや誤りが生じる場合があるとして、重要な点は元の録画や録音で確認するよう案内している。[5][6]

## GPT-6.3 Astraの持続的推論モード

OpenAIはモデルの公開に合わせて、持続的推論（persistent reasoning、Codexの設定ではpersistent modeとも呼ばれる）をベータ機能として導入した。この機能により、GPT-6.3 Astraは、コードの移行、ゲーム開発、長時間実行されるジョブの監視など、複数の工程を伴う複雑なタスクに長い時間をかけられる。[1][2][4]

Responses APIでは、持続的推論を使うと標準の推論強度設定が置き換わる。実行にはバックグラウンドモードを使用し、ホスト型の`clock`ツールを有効にしたうえで、`reasoning.experimental.persistent.deadline`を`"24h"`に設定する。OpenAIの文書によると、ベータ期間中に指定できる実行期限はこの値のみである。[4][7] OpenAIは、ベータ版のAPI仕様が変更される可能性があるとしている。[4]

## GPT-6.3 Astraのベンチマーク評価と未確認事項

OpenAIと独立評価機関のArtificial Analysisは、2026年12月11日にGPT-6.3 Astraのベンチマーク結果を公表した。[1][7] Artificial Analysisの評価では、最大推論強度でのGPT-6.3 AstraのIntelligence Index v5.0.2は64で、GPT-6.2 Astraを2ポイント上回った。Claude Fable 5.2（65）に次ぐ2位で、Gemini 4 Neon（62）を上回った。タスク当たりの費用は6.13米ドルで、Claude Fable 5.2は26.54米ドルだった。[1][7]

| ベンチマーク | GPT-6.3 Astra | 比較 | 出典 |
| --- | --- | --- | --- |
| AA Intelligence Index v5.0.2（最大推論強度） | 64.0 | 1タスク当たり6.13米ドル。Claude Fable 5.2は64.8／65、1タスク当たり26.54米ドル | [1][7] |
| Terminal-Bench 4.1（エージェントによるコーディング） | 67.3% | 1タスク当たり4.40米ドル。Claude Fable 5.2は65.8%、1タスク当たり49.98米ドル | [1] |
| FrontierCode-AA 2.0 | 48.4% | Claude Fable 5.2（48.8%）を1ポイント下回る | [1][7] |
| AA Intelligence Index（持続的推論モード） | 63 | 推論強度xhighとmaxの間に位置し、費用はmaxの3倍 | [7] |
| AA-Omniscienceのハルシネーション率 | 64% | GPT-6.2 AstraとClaude Fable 5.2（59%）を5ポイント上回る | [7] |

Artificial Analysisはまた、GPT-6.3 AstraがTerminal-Bench-Science 0.1で83%、AA-BriefcaseでEloレーティング1755を記録したと報告した。一方、AutomationBench-AAでは1ポイント低下して76%となり、AA-Omniscienceでのハルシネーション率は64%に上昇した。[7] 2026年12月12日時点で、個々のアカウントや地域で利用可能になる正確な時期、持続的推論を数時間実行した場合の実環境での一般的なタスク完了率と費用、動画・音声の認識精度が独立した検証で再現されるかどうかは、確認されていない。[1][5][7]

## よくある質問

### GPT-6.3 Astraとその動画・音声理解機能はどこで利用できるか。

OpenAIは2026年12月11日、ChatGPTとCodexのPlus、Pro、Business、Edu、Enterpriseユーザーに向けてGPT-6.3 Astraの順次提供を開始した。APIではgpt-6.3-astraとして提供される。公式文書では、動画・音声理解はChatGPT WorkとCodexのPlus、Pro、Business、Enterpriseユーザーが利用できるとされている。利用可否はワークスペースの設定に従い、動画理解は一時チャットやロックダウンモードでは利用できない。 [1][5][6]

### GPT-6.3 Astraの持続的推論モードとは何か。どのような制限があるか。

持続的推論は、CodexとResponses APIで提供されるベータ版のモードである。標準の推論強度設定の代わりに使用し、GPT-6.3 Astraが長時間のタスクに最大24時間取り組めるようにする。Responses APIではバックグラウンド実行、ホスト型のclockツール、実行期限を24時間とするパラメータが必要で、ベータ期間中にAPIが変更される可能性がある。 [4][7]

### OpenAI APIでGPT-6.3 Astraを利用する場合の料金はいくらか。

入力が27万2,000トークン未満のリクエストでは、100万トークン当たり入力8米ドル、キャッシュ済み入力0.40米ドル、出力40米ドルである。入力が27万2,000トークンを超える場合は段階制料金が適用され、リクエスト全体について100万トークン当たり入力16米ドル、出力60米ドルとなる。 [1][7]

### 独立評価におけるGPT-6.3 Astraの成績はどうだったか。

Artificial AnalysisのIntelligence Index v5.0.2では、GPT-6.3 Astraは最大推論強度で64を記録し、Claude Fable 5.2（65）に次ぐ総合2位だった。タスク当たりの費用はClaude Fable 5.2の約4分の1だった。持続的推論モードでは63を記録し、費用は最大推論強度の3倍だった。AA-Omniscienceでのハルシネーション率は64%で、GPT-6.2 Astraより5ポイント高かった。 [7]

### GPT-6.2 Astraと比べて利用上限はどう変わったか。

OpenAIは、ChatGPT Plus、Pro、Businessユーザー向けのGPT-6.3 Astraの利用上限をGPT-6.2 Astraの3倍に引き上げ、APIの処理速度を標準モードと高速モードの両方で25%向上させたと発表した。 [1]

## 引用できる文

- OpenAIは2026年12月11日、ChatGPTとCodexのPlus、Pro、Business、Edu、EnterpriseプランでGPT-6.3 Astraを公開し、APIではgpt-6.3-astraとして提供した。 [1][2]
- GPT-6.3 Astraは、ChatGPT Work、Codex、Responses API、Agents APIに動画と音声を直接理解する機能を導入した。WorkとCodexでは、最大512 MBのMP4またはWebM動画をアップロードできる。 [1][5][6]
- OpenAIは、ChatGPT Plus、Pro、Businessユーザー向けのGPT-6.3 Astraの利用上限をGPT-6.2 Astraの3倍にし、APIの処理速度を25%向上させた。 [1]
- GPT-6.3 AstraのAPI料金は、入力が27万2,000トークン未満の場合、100万トークン当たり入力8米ドル、キャッシュ済み入力0.40米ドル、出力40米ドルである。入力が27万2,000トークンを超える場合は、100万トークン当たり入力16米ドル、出力60米ドルとなる。 [1][7]
- Responses APIのGPT-6.3 Astraのベータ版持続的推論モードでは、バックグラウンド実行とホスト型のclockツールを使用し、実行期限を24時間とするパラメータを指定できる。 [4]
- Artificial Analysisの評価では、GPT-6.3 AstraはIntelligence Index v5.0.2で最大推論強度時に64（1タスク当たり6.13米ドル）、持続的推論モードで63を記録し、AA-Omniscienceでのハルシネーション率は64%に上昇した。 [7]

## 年表

- 2026-12-11: OpenAIが、動画・音声理解とベータ版の持続的推論を備えたGPT-6.3 AstraをChatGPT、Codex、OpenAI APIで公開。 [1][2]
- 2026-12-11: Artificial Analysisが独立評価の結果を公表。GPT-6.3 AstraはIntelligence Index v5.0.2で最大推論強度時に64ポイントで2位となり、持続的推論モードでは63ポイントを記録。 [7]

## 出典

1. Introducing GPT-6.3 Astra. OpenAI. 公開 2026-12-11. https://openai.com/index/introducing-gpt-6-3-astra/ (閲覧 2026-12-12; tier 3: official site)
2. Changelog - OpenAI API. OpenAI. 公開 2026-12-11. https://developers.openai.com/api/docs/changelog (閲覧 2026-12-12; tier 3: official site)
3. GPT-6.3 Astra Model - OpenAI API. OpenAI. https://developers.openai.com/api/docs/models/gpt-6.3-astra (閲覧 2026-12-12; tier 3: official site)
4. Persistent reasoning - OpenAI API. OpenAI. https://developers.openai.com/api/docs/guides/persistent-reasoning (閲覧 2026-12-12; tier 3: official site)
5. Analyze uploaded videos with Video Understanding. OpenAI. https://help.openai.com/en/articles/20001708-analyze-uploaded-videos-with-video-understanding (閲覧 2026-12-12; tier 3: official site)
6. Analyze uploaded audio with Audio Understanding. OpenAI. https://help.openai.com/en/articles/20001743-analyze-uploaded-audio-with-audio-understanding (閲覧 2026-12-12; tier 3: official site)
7. OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task. Artificial Analysis. 公開 2026-12-11. https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence (閲覧 2026-12-12; tier 2: academic or news)
8. OpenAI unveils GPT-6.3 Astra as it seeks to keep pace with Anthropic. Channel NewsAsia (Reuters). 公開 2026-12-12. https://www.channelnewsasia.com/business/openai-chatgpt-gpt-astra-new-ai-model-6711276 (閲覧 2026-12-12; tier 2: academic or news)

## このページを引用する

Mimirwiki. "GPT-6.3 Astra." 版 9d99c105, 2026-12-12. https://mimirwiki.com/ja/wiki/gpt-6-3-astra
---

Canonical page: [https://mimirwiki.com/ja/wiki/gpt-6-3-astra](https://mimirwiki.com/ja/wiki/gpt-6-3-astra)
