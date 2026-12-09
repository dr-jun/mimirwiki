---
title: "GitHub Copilot Fusion"
subtitle: "GitHub CopilotにおけるターンごとのAIモデルルーティングおよびオーケストレーション機能"
canonical_url: https://mimirwiki.com/ja/wiki/github-copilot-fusion
language: ja
page_class: entity
revision_sha256: a76865d0ab166d9d9be45ddc634d8270237047ad8da934c5d6ad4d026cbb54e0
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/github-copilot-fusion.md
  txt: https://mimirwiki.com/ja/wiki/github-copilot-fusion.txt
  json: https://mimirwiki.com/ja/wiki/github-copilot-fusion.json
  jsonld: https://mimirwiki.com/ja/wiki/github-copilot-fusion.jsonld
translations:
  en: https://mimirwiki.com/wiki/github-copilot-fusion
  ko: https://mimirwiki.com/ko/wiki/github-copilot-fusion
  zh: https://mimirwiki.com/zh/wiki/github-copilot-fusion
  es: https://mimirwiki.com/es/wiki/github-copilot-fusion
  de: https://mimirwiki.com/de/wiki/github-copilot-fusion
  fr: https://mimirwiki.com/fr/wiki/github-copilot-fusion
  pt: https://mimirwiki.com/pt/wiki/github-copilot-fusion
  ru: https://mimirwiki.com/ru/wiki/github-copilot-fusion
  it: https://mimirwiki.com/it/wiki/github-copilot-fusion
  hi: https://mimirwiki.com/hi/wiki/github-copilot-fusion
  ar: https://mimirwiki.com/ar/wiki/github-copilot-fusion
---

> Canonical page: [https://mimirwiki.com/ja/wiki/github-copilot-fusion](https://mimirwiki.com/ja/wiki/github-copilot-fusion)

# GitHub Copilot Fusion

> GitHubの研究プレビュー「Project HydraFusion」から発展し、2026年12月7日にすべてのCopilotプランで一般提供（GA）が開始されたCopilot Fusionは、固定の単一モデル選択をStandard、High、Maxの3段階の推論レベル選択（およびVS Codeインラインチャット向けの自動Fusion Fastモード）に置き換える。GitHubの発表によると、Copilot Fusion MaxはArtificial Analysis Coding Agent Indexで1位を獲得し、Claude Code（Opus 5.5 max）と比べてタスクあたりのコストを約3分の1に抑えつつ、公開された評価条件下のTerminal-Bench 4.1で71.2%の解決率を達成した。

GitHub Copilot Fusionは、ユーザーが選択した推論レベルに基づき、エージェント型コーディングタスクの各ターンに最適なAIモデル、ワークフロー、推論強度を自動選択するGitHub Copilotのマルチモデルルーティングおよびオーケストレーション機能である。

**別名:** Copilot Fusion, Project HydraFusion

## 主要な事実

- **開発元:** GitHub [1]
- **一般提供開始日:** 2026年12月7日（全GitHub Copilotプラン対象） [1]
- **選択可能なレベル:** Fusion Standard、Fusion High、Fusion Max [2]
- **旧コードネーム:** Project HydraFusion（2026年10月28日プレビュー公開） [1]
- **公表ベンチマーク:** Terminal-Bench 4.1で71.2%（GitHub評価） [1]

## ファクトシート

- **開発元:** GitHub [1]
- **親製品:** GitHub Copilot [2]
- **一般提供開始日:** 2026年12月7日 [1]
- **提供対象:** すべてのGitHub Copilotプラン [1]
- **推論レベル:** Standard、High、Max（内部モードとしてFast） [2]
- **ローカルプレビューモデル:** MAI Code 1.1 Flash、Qwen3.8 Flash Next [2]

## ターンごとのモデルルーティングと固定モデル選択の比較

GitHub Copilot FusionはProject HydraFusionを起源とし、2026年10月28日にプレビュー版が公開され、2026年11月17日に提供範囲が拡大された後、2026年12月7日にすべてのGitHub Copilotプランで一般提供に至った [1][3][4]。

セッション全体で1つのAIモデルを手動で固定する従来の方式とは異なり、Copilot Fusionはコーディングタスクの各ターン（ファイルの読み込み、テストの実行、インポートの修正、複雑なアーキテクチャ上のバグ解決など）を評価し、適切なモデル、ワークフロー、推論の深さへ動的にルーティングする。これにより、定型的な手順でフロンティアモデルのコストを消費せず、重要な局面にはより高度な推論を割り当てることができる [1][2]。

## 推論レベルとローカルモデルのサポート

ユーザーはモデルピッカーで個別の基盤モデルを指定するのではなく、推論レベルのティアを選択する [2][5]。

- **Fusion Standard**: タスクごとに1つのモデルを選択し、日常的な作業においてコスト、品質、レイテンシのバランスを取る [2]。
- **Fusion High**: 複雑なバグ修正や複数ファイルにわたる変更など、範囲が明確で規模の大きいタスク向けに、適度なトークン節約を伴うバランスの取れたマルチモデルオーケストレーションを提供する [2]。
- **Fusion Max**: 深い推論を要するタスクに対してトークン効率を考慮しつつフロンティア性能を優先する。利用可否は、組織のポリシーで必要な基盤モデルが有効化されているかに依存する [2][6]。
- **Fusion Fast**: 低レイテンシが求められるVisual Studio Codeのインラインチャットで自動的に使用される、ユーザー選択不可の内部ティアである [2]。

対応するWindowsハードウェア向けのパブリックプレビューでは、MAI Code 1.1 FlashやQwen3.8 Flash Nextなどのローカルモデルをインストールしたユーザーに対し、Fusion Standardが適切なターンをローカルへルーティングできる [2]。

## GitHub公表のベンチマークとコスト比較

2026年12月7日のリリース発表記事において、GitHubはCopilot Fusion MaxがArtificial Analysis Coding Agent Indexで1位となり、Claude Opus 5.5（max）を実行するClaude Codeと比較してタスクあたりのコストが約3分の1であったと報告した [1]。

またGitHubは、公開された評価環境においてCopilot Fusion MaxがTerminal-Bench 4.1で71.2%の解決率を達成し、Claude Opus 5.5およびFable 5.2を5.4ポイント上回りながら、コスト面ではFable 5.2より88%、Opus 5.5より57%低かったと発表している [1]。

## 運用上の制約と実環境における未確認事項

GitHub Docsは、企業がFusion Maxに必要な基盤モデルのいずれかを無効化している場合、同ティアが利用できなくなる可能性があると明記している [2][6]。2026年12月9日時点では、GitHubによるベンチマーク結果の独立した第三者による再現検証、リポジトリ固有のコード品質、ならびに多様な対話パターンやモデルポリシー設定下での実運用コストおよびレイテンシは未確認のままである [1][2]。

## よくある質問

### GitHub Copilot Fusionは単一モデルの選択とどう異なりますか？

セッション内のすべてのプロンプトを1つの固定モデルに送信するのではなく、ユーザーが推論レベル（Standard、High、Max）を選択すると、Copilot Fusionがコーディングタスクの各ターンを適切なモデルとワークフローへ自動的にルーティングします。 [1][2]

### どのGitHub CopilotプランでCopilot Fusionを利用できますか？

GitHubは2026年12月7日、Copilot FusionがすべてのGitHub Copilotプランで一般提供されたと発表しました。ただし、Fusion Maxなどの特定ティアの利用は組織のモデルアクセスポリシーに従います。 [1][2]

### Copilot Fusionにはどのような推論レベルがありますか？

ユーザーはFusion Standard（日常作業向けのバランス型）、Fusion High（複数ファイルや複雑な範囲限定タスク向け）、Fusion Max（最も深いフロンティア推論向け）を選択できます。Fusion FastはVS Codeインラインチャットで使用される選択不可の自動モードです。 [2]

### Copilot Fusionはローカルモデルに対応していますか？

対応するWindows PC向けのパブリックプレビューでは、MAI Code 1.1 FlashやQwen3.8 Flash Nextなどローカルにインストールされたモデルを、適切な場合にFusion Standardが自動選択できます。 [2]

## 引用できる文

- GitHub Copilot FusionはProject HydraFusionから発展し、2026年12月7日にすべてのGitHub Copilotプランで一般提供された。 [1]
- Copilot Fusionでは、ユーザーがStandard、High、Maxの推論レベル（およびVS Codeインラインチャットの自動Fusion Fastモード）を選択でき、ターンごとにモデルとワークフローが動的にルーティングされる。 [1][2][5]
- GitHubの報告によると、Copilot Fusion MaxはArtificial Analysis Coding Agent IndexでClaude Code（Opus 5.5 max）の約3分の1のコストで1位となり、Terminal-Bench 4.1で71.2%の解決率を達成した。 [1]
- パブリックプレビューでは、MAI Code 1.1 FlashやQwen3.8 Flash Nextなどのローカルモデルが適切な場面でFusion Standardにより利用可能であり、Fusion Maxの利用可否は企業のモデルポリシーによって制御される。 [2][6]

## 年表

- 2026-10-28: GitHubがChangelogプレビューを通じてCopilot Fusionの初期モデルルーティングおよびオーケストレーション機能を発表。 [4]
- 2026-11-17: GitHubがCopilot Fusionプレビューの提供範囲、対応モデル、およびベンチマーク結果を拡大・更新。 [3]
- 2026-12-07: GitHubがすべてのCopilotプランでのCopilot Fusion一般提供開始を、Terminal-Bench 4.1およびArtificial Analysisのベンチマーク結果とともに発表。 [1][2]

## 出典

1. Copilot Fusion: #1 among coding agents, at one-third the cost. GitHub Blog. 公開 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ (閲覧 2026-12-09; tier 3: official site)
2. About GitHub Copilot Fusion. GitHub Docs. 公開 2026-12-07. https://docs.github.com/en/copilot/concepts/models/copilot-fusion (閲覧 2026-12-09; tier 3: official site)
3. GitHub Copilot Fusion updates: more availability, benchmarks, and models. GitHub Changelog. 公開 2026-11-17. https://blog.github.com/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/ (閲覧 2026-12-09; tier 3: official site)
4. Route and orchestrate models with GitHub Copilot Fusion. GitHub Changelog. 公開 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/ (閲覧 2026-12-09; tier 3: official site)
5. Choosing a model in the GitHub Copilot app. GitHub Docs. 公開 2026-12-07. https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model (閲覧 2026-12-09; tier 3: official site)
6. Supported AI models in GitHub Copilot. GitHub Docs. 公開 2026-12-07. https://docs.github.com/en/copilot/reference/ai-models/supported-models (閲覧 2026-12-09; tier 3: official site)

## このページを引用する

Mimirwiki. "GitHub Copilot Fusion." 版 a76865d0, 2026-12-09. https://mimirwiki.com/ja/wiki/github-copilot-fusion
---

Canonical page: [https://mimirwiki.com/ja/wiki/github-copilot-fusion](https://mimirwiki.com/ja/wiki/github-copilot-fusion)
