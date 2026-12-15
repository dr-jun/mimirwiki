---
title: "Perplexity Computer"
subtitle: "クラウド連携とローカル実行型の Portable Computer を備えた Perplexity の多段階 AI エージェント製品群"
canonical_url: https://mimirwiki.com/ja/wiki/perplexity-computer
language: ja
page_class: entity
revision_sha256: 258e06b34b645917438f59bf651f2c34d4bee5bc2ca8023ecf4976017b3566ad
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/perplexity-computer.md
  txt: https://mimirwiki.com/ja/wiki/perplexity-computer.txt
  json: https://mimirwiki.com/ja/wiki/perplexity-computer.json
  jsonld: https://mimirwiki.com/ja/wiki/perplexity-computer.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-computer
  ko: https://mimirwiki.com/ko/wiki/perplexity-computer
  zh: https://mimirwiki.com/zh/wiki/perplexity-computer
  es: https://mimirwiki.com/es/wiki/perplexity-computer
  de: https://mimirwiki.com/de/wiki/perplexity-computer
  fr: https://mimirwiki.com/fr/wiki/perplexity-computer
  pt: https://mimirwiki.com/pt/wiki/perplexity-computer
  ru: https://mimirwiki.com/ru/wiki/perplexity-computer
  it: https://mimirwiki.com/it/wiki/perplexity-computer
  hi: https://mimirwiki.com/hi/wiki/perplexity-computer
  ar: https://mimirwiki.com/ar/wiki/perplexity-computer
---

> Canonical page: [https://mimirwiki.com/ja/wiki/perplexity-computer](https://mimirwiki.com/ja/wiki/perplexity-computer)

# Perplexity Computer

> 2026年12月、NVIDIA は公式企業ブログで NVIDIA アクセラレーテッドコンピューティングと Nemotron オープンモデル上での Perplexity Computer の社内導入の詳細を公表し、4日間で数千人の社員登録があったと報告した。クラウド版 Perplexity Computer がデータセンター内で複数モデルに複雑なクエリをルーティングする一方、Portable Computer(2026年9月14日に Windows 版をリリース)はローカルで動作し、ユーザー承認を経て15以上のクラウドモデルや Web 検索へエスカレーションする。

Perplexity Computer は、Web 調査、ファイル処理、外部アプリ連携のワークフローを組み合わせて実行する、Perplexity 開発の多段階 AI タスクエージェント製品群である。クラウドホスト型の Perplexity Computer と、対応する Windows および Linux マシン上でモデルとオーケストレーションを実行するローカルファーストのデスクトップエージェントである Portable Computer で構成される。

**別名:** Perplexity Portable Computer, Portable Computer

## 主要な事実

- **開発元:** Perplexity [1]
- **製品エディション:** Perplexity Computer (クラウド)、Portable Computer (ローカル) [1]
- **ローカル対応 OS:** Windows および Linux (Windows は2026年9月14日提供開始) [2]
- **ハードウェア基盤:** NVIDIA クラウド GPU、DGX Spark、RTX Spark、RTX GPU (時点 2026-12-15) [5]
- **ローカルモデル:** PPLX 27B、Qwen 27B をローカル実行、Nemotron 連携 (時点 2026-12-15) [2]

## ファクトシート

- **製品スイート:** Perplexity Computer [1]
- **開発元:** Perplexity [1]
- **分類:** 多段階 AI タスクエージェント [1]
- **ローカル版:** Portable Computer (Windows、Linux) [2]
- **Windows リリース:** 2026年9月14日 [3]
- **クラウド拡張:** 承認制による15以上のクラウドモデルへのルーティング [2]
- **計算基盤パートナー:** NVIDIA (Dynamo、FlashInfer、CuTeDSL、Nemotron) [5]

## Perplexity Computer クラウドモードと Portable Computer ローカルファースト設計の違い

Perplexity Computer は、[Perplexity](https://mimirwiki.com/ja/wiki/perplexity) を単発の検索から、Web 調査、ローカルファイル、連携アプリ、スケジュール実行ワークフローを統合調整できる多段階タスクエージェントへと拡張した製品群である。[1][2] そのアーキテクチャは、クラウドホスト型実行とローカルファーストの **Portable Computer** エディション(Linux 対応とともに2026年9月14日に Windows 版を提供開始)の間でデータ処理を分割している。[2][3][6]

| 項目 | Perplexity Computer (クラウド) | Portable Computer (ローカルファースト) | 出典 |
| --- | --- | --- | --- |
| 実行環境 | NVIDIA GPU 上の Perplexity クラウド (Dynamo、FlashInfer、CuTeDSL) | 対応 Windows または Linux マシン (DGX Spark、RTX Spark、RTX GPU など) | [2][5][6] |
| モデル実行 | クラウドモデル間のマルチモデルルーティング | エージェントハーネス、オーケストレーター、プランナー、PPLX 27B または Qwen 27B をローカル実行 | [2][5] |
| データ保護と拡張 | クラウド管理型の企業向けアクセス制御 | ファイルと手順を既定でローカルに保持し、Web 検索や15以上のクラウドモデルへのルーティング前にユーザー承認を要求 | [2][5] |
| 定期自動化 | クラウド上のタスクオーケストレーション | ユーザー端末上でスケジュールされた定期ローカルタスクに対応 | [2] |

## NVIDIA 社内導入とアクセラレーテッドコンピューティング基盤

2026年12月の企業ブログ記事で、NVIDIA は Perplexity Computer がクラウドとデスクトップの双方で NVIDIA アクセラレーテッドコンピューティングおよび NVIDIA Nemotron オープンモデル上でどのように動作するかを詳述し、フィールド業務、経営戦略、コンプライアンス、自動化ワークフローにわたって社内導入したことを明らかにした。[5] NVIDIA は、グローバルな社内キックオフにより4日間で数千人の社員が登録したと報告している。[5]

機密性の高いワークロードをオンプレミスで扱うローカルファーストのチーム向けに、NVIDIA は DGX Spark および RTX Spark ハードウェア上で Portable Computer を実行することで、限界費用ゼロのローカル推論と、より広範な調査が必要な際のクラウドモデルへのハイブリッドなエスカレーションが可能になると指摘した。[5][6]

## Perplexity Computer のモデルルーティングと Skills Marketplace の更新

Perplexity の2026年9月21日の更新履歴(changelog)では、継続的なエージェント改善と合わせて Effort Mode、GPT-6 Astra 対応、および Skills Marketplace が導入された。[4] Portable Computer 内では、Slack への要約投稿やリアルタイム Web 検索のように単一のステップが端末外へ通信する必要があるたびに、ローカルオーケストレーターがユーザーに明示的な承認(`Allow` または `Deny`)を求め、結果を証跡とともにローカル実行へ返す仕組みになっている。[2]

## Perplexity Computer の記述範囲と未確認事項

本記事は、Perplexity の公式製品ドキュメントおよび更新履歴、ならびに NVIDIA の2026年9月・12月の公式企業ブログ記事に基づいている。[1][2][3][4][5][6]

2026年12月15日時点で、NVIDIA の社内生産性向上に関する主張の独立した第三者による再現検証、地域別のアカウント単位の提供条件や料金体系、および各種コンシューマー向け GPU 構成における独立したローカル推論ベンチマークは確認されていない。[2][5]

## よくある質問

### Perplexity Computer と Portable Computer ではデータ処理がどう異なりますか？

クラウド版 Perplexity Computer は NVIDIA を基盤とする Perplexity のクラウドインフラ上でマルチモデル推論を実行します。一方、Portable Computer は Windows または Linux 上でエージェントハーネス、オーケストレーター、27B クラスのモデルをローカル実行し、外部 Web 検索やクラウドモデルを呼び出す前にユーザーの承認を求めます。 [2][5]

### Portable Computer はどのローカルモデルと OS に対応していますか？

Perplexity の製品ページには Windows(2026年9月14日提供開始)と Linux への対応が記載されており、Nemotron 連携のもとで PPLX 27B または Qwen 27B モデルをローカル実行し、必要に応じて15以上のクラウドモデルへエスカレーションできます。 [2][3][6]

### NVIDIA は社内で Perplexity Computer をどのように利用していますか？

2026年12月、NVIDIA は運用、戦略、コンプライアンス、自動化チームにわたって NVIDIA クラウド GPU とローカルの DGX Spark/RTX Spark システム上で Perplexity Computer を社内導入し、4日間で数千人の社員登録を記録したと報告しました。 [5]

### Portable Computer は Web や Slack などの外部アプリにアクセスできますか？

はい、承認ゲート方式でアクセス可能です。ローカルオーケストレーターが一時停止し、外部アプリへのデータ送信やリアルタイム Web 検索を行う個々のステップについてユーザーに許可または拒否を確認し、それ以外のステップはローカル端末上に保持します。 [2]

## 引用できる文

- Perplexity Computer は、クラウドホスト型実行とローカルファーストのデスクトップエージェント Portable Computer で構成される Perplexity の多段階 AI タスクエージェント製品群である。 [1][2]
- Portable Computer は Linux 対応とともに2026年9月14日に Windows で提供開始され、ローカルの 27B モデルとオーケストレーションを実行し、承認制で15以上のクラウドモデルへエスカレーションできる。 [2][3][6]
- NVIDIA は2026年12月、Perplexity Computer が NVIDIA アクセラレーテッドコンピューティングと Nemotron オープンモデル上で動作し、4日間で数千人の NVIDIA 社員が社内登録したと報告した。 [5]
- Perplexity の2026年9月21日の更新履歴により、Effort Mode、GPT-6 Astra 対応、および Skills Marketplace が追加された。 [4]

## 年表

- 2026-09-14: Perplexity と NVIDIA が NVIDIA RTX 搭載 Windows PC 向け Portable Computer の提供開始を発表する。 [3][6]
- 2026-09-21: Perplexity が製品更新履歴にて Effort Mode、GPT-6 Astra 連携、Skills Marketplace を公開する。 [4]
- 2026-12-08: NVIDIA が Perplexity Computer の NVIDIA アクセラレーテッドコンピューティング基盤と社内導入の詳細を公式ブログに公開する。 [5]

## 出典

1. Perplexity Computer: The AI agent that handles any task. Perplexity. https://www.perplexity.ai/hub/products/computer (閲覧 2026-12-15; tier 3: official site)
2. Portable Computer: Local-First AI. Perplexity. https://www.perplexity.ai/en-GB/hub/products/portable-computer (閲覧 2026-12-15; tier 3: official site)
3. Portable Computer for Windows is here. Perplexity. 公開 2026-09-14. https://www.perplexity.ai/en-GB/hub/blog/portable-computer-for-windows-is-here (閲覧 2026-12-15; tier 3: official site)
4. Effort Mode, GPT-6 Astra & Skills Marketplace. Perplexity. 公開 2026-09-21. https://www.perplexity.ai/changelog/effort-mode-gpt-6-astra-and-skills-marketplace (閲覧 2026-12-15; tier 3: official site)
5. Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA. NVIDIA Blog. 公開 2026-12-08. https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/ (閲覧 2026-12-15; tier 3: official site)
6. Perplexity Portable Computer Is Now Available on Windows, Powered by NVIDIA RTX. NVIDIA Blog. 公開 2026-09-14. https://blogs.nvidia.com/blog/local-ai-perplexity-windows-pcs/ (閲覧 2026-12-15; tier 3: official site)

## このページを引用する

Mimirwiki. "Perplexity Computer." 版 258e06b3, 2026-12-15. https://mimirwiki.com/ja/wiki/perplexity-computer
---

Canonical page: [https://mimirwiki.com/ja/wiki/perplexity-computer](https://mimirwiki.com/ja/wiki/perplexity-computer)
