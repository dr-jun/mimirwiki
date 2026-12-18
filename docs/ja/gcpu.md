---
title: "GCPU"
subtitle: "NVIDIA GPUのVRAM内でAIエージェントのスケジューリング、仮想ファイルシステム、ツールを実行するオープンソースのランタイム"
canonical_url: https://mimirwiki.com/ja/wiki/gcpu
language: ja
page_class: entity
revision_sha256: a2661aa615b01ed570b727068d66f3820db3268ee4a527baa59f50768d049303
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/gcpu.md
  txt: https://mimirwiki.com/ja/wiki/gcpu.txt
  json: https://mimirwiki.com/ja/wiki/gcpu.json
  jsonld: https://mimirwiki.com/ja/wiki/gcpu.jsonld
translations:
  en: https://mimirwiki.com/wiki/gcpu
  ko: https://mimirwiki.com/ko/wiki/gcpu
  zh: https://mimirwiki.com/zh/wiki/gcpu
  es: https://mimirwiki.com/es/wiki/gcpu
  de: https://mimirwiki.com/de/wiki/gcpu
  fr: https://mimirwiki.com/fr/wiki/gcpu
  pt: https://mimirwiki.com/pt/wiki/gcpu
  ru: https://mimirwiki.com/ru/wiki/gcpu
  it: https://mimirwiki.com/it/wiki/gcpu
  hi: https://mimirwiki.com/hi/wiki/gcpu
  ar: https://mimirwiki.com/ar/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/ja/wiki/gcpu](https://mimirwiki.com/ja/wiki/gcpu)

# GCPU

> 2026年12月中旬に技術メディアで広く報じられたGCPUは、エージェントのワークスペースとツールをVRAM内に保持し、ホストCPUとの往復を避けます。A100でのベンチマークでは、16ユーザー時のTTFT（最初のトークンまでの時間）が80ミリ秒（vLLMは193ミリ秒）、1,000回の逐次ツールターンが0.72秒（94.0秒）と報告されています。独立した分析では、「130倍高速」という主張は、永続的なVRAMサンドボックスと、ターンごとに新しいLinux bwrapサンドボックスを起動する方式との比較であり、Pythonタスクでは約3.5倍に縮まると指摘されています。また、A100 GPUにはハードウェアによるメモリ暗号化機能がないことも指摘されています。開発者の所在地と一般的な高速化効果は未確認です。

GCPUは、Generated Computersが開発したApache 2.0ライセンスの実験的なオープンソースランタイムです。AIモデル、エージェントスケジューラー、仮想ファイルシステム、開発者ツール（bash、git、python3、sqlite3）を、NVIDIA GPU上の単一の永続的なCUDAグラフ内で実行するよう設計されており、起動後はCPU上のブートプロセスを凍結します。

**別名:** Generated Computers GCPU, GCPU GPUエージェントOS

## 主要な事実

- **プロジェクト / ライセンス:** Generated Computers / Apache 2.0（Python、CUDA、C++） [1]
- **中核となる仕組み:** モデル、スケジューラー、VRAM VFS、ツール（bash/git/python3/sqlite3）を保持する永続的なCUDAグラフ [1]
- **検証済みハードウェア:** NVIDIA A100-SXM4-80GB（CUDA 12.8。CPUのブートプロセスはSIGSTOPで停止） [2]
- **報告されているA100ベンチマーク:** TTFT 80ミリ秒対193ミリ秒（16ユーザー）、0.72秒対94.0秒（1,000回のツールターン） [1]
- **セキュリティ上の注意:** ホストのrootユーザーがA100上のワークスペースを読み取り可能。ハードウェアのMIGおよびCCは未検証 [3]

## ファクトシート

- **名称:** GCPU [1]
- **開発元:** Generated Computers [1]
- **ライセンス:** Apache 2.0 [1]
- **主な言語:** Python、CUDA、C++ [6]
- **対象プラットフォーム:** NVIDIA GPU（主にA100-SXM4-80GBでテスト） [1]
- **メモリ負荷:** エージェントごとに約160 MiB（モデルの重みを除く） [2]

## GPU常駐アーキテクチャと実行ループ

従来のAIエージェントの構成では、モデルはGPU上で推論を行い、その後、シェルコマンドの実行、ファイルの確認、テストの実行などのために、結果をホストメモリ経由でCPUに戻し、出力を再びGPUに転送します。[1][4] GCPUは、スケジューラー、エージェントごとのメモリ、VRAM仮想ファイルシステム（sbx_vfs.h）、GPU常駐版のbash、git、python3、sqlite3を、NVIDIA GPU上の単一の永続的なCUDAグラフ内に配置します。[1][2][6] システムを起動しモデルの重みを読み込んだ後（vLLM 0.32のワークフローを基に構築され、デフォルトでエージェントごとに約160 MiBを必要とします）、ホストのブートプロセスはSIGSTOPで停止され、GPUがエージェントのスケジューリング、デコード、ツールターンを内部で実行します。[1][2]

## 報告されているベンチマークと独立した検証

NVIDIA A100-SXM4-80GB上で、GCPUのREADMEは、16の同時ユーザーでのTTFTが80ミリ秒（vLLMは193ミリ秒）、マルチターンの再開が37.5ミリ秒（58.0ミリ秒）、提供中のCPU使用量が0.00コア（2,471トークン/秒時）、1,000回の逐次ツールターンが0.72秒（94.0秒）と報告しており、これを約130倍の高速化としています。[1] 2026年12月16日から17日にかけてTokenstromとTechMeasuredが公開した独立した分析は、「130倍高速」という見出しの数値がサンドボックスの起動オーバーヘッドを測定したものであることを明らかにしました。GCPUは既に開いているVRAMサンドボックスを再利用する一方、ベースラインはコマンドごとに新しいLinux bwrapサンドボックスを起動します。[5][6] Tokenstromは、より負荷の高いPythonワークロードでは、8つのCPUコアで優位性が3.5倍に縮まること、純粋なデコードはvLLMと約1%以内に収まること、そしてH100でのQwen4-35B-A3Bのテストでは、バッチサイズ1でGCPUがvLLMより14.9%遅く、バッチサイズ64では27.1%速かったことを指摘しています。[5]

## 分離境界とハードウェアの制約

GCPU自身のセキュリティドキュメントは、ソフトウェアによるチェックがVRAMファイルシステム内でエージェントのワークスペースを字句的に分離し、外部実行が有効な場合はbwrap/seccompによるホストのジェイル（隔離環境）を使用する一方で、NVIDIA A100 GPUにはハードウェアのConfidential Computing（CC）モードがなく、MIGを無効にした状態でテストされたと記しています。[3] その結果、暗号化ソフトウェアモードであっても、ホストマシンのrootユーザーは全エージェントのワークスペースを読み取ることができます。[3][5][6] A100以外のGPUで実行するにはARCH設定の上書きが必要で、一般向けGPUは公式にはテストされておらず、トークンIDによるツール呼び出しは、GPU内で完全なエージェントモードを動かすために、Qwen3.5およびQwen4のトークナイザー形式に依存しています。[2][5]

## 未確認の組織情報と一般化可能性

2026年12月18日時点で、Generated Computersの所在地と企業構造、管理された実行スクリプト以外の一般的なコーディングや企業ワークロードにおける本番規模の性能、そしてNVIDIA MIGまたはConfidential Computingを用いたハードウェアによる分離は、いずれも未確認です。[3][5][6]

## よくある質問

### GCPUは標準的なAIエージェント構成と何が異なりますか？

GCPUは、モデル、スケジューラー、仮想ファイルシステム、およびbash、git、python3、sqlite3の各バージョンを、NVIDIA GPUのVRAM内の永続的なCUDAグラフに配置します。起動後はCPUのブートプロセスを凍結し、ツールターン中のホストとの往復を避けます。 [1][2]

### GCPUの「130倍高速」というベンチマークは実際に何を測定していますか？

独立したファクトチェックによると、これは、既に開いているVRAMサンドボックスを再利用する1,000回の逐次ツールターン（0.72秒）と、ターンごとに新しいLinux bwrapサンドボックスを起動する場合（94.0秒）を比較したものです。実際のPythonタスクでは、8つのCPUコアで約3.5倍に低下します。 [1][5][6]

### GCPUで公式にテストされているGPUとモデルはどれですか？

主に完全にテストされているカードはNVIDIA A100-SXM4-80GBです（一般向けGPUは公式にはテストされていません）。GPU常駐の完全なツールモードはQwen3.5およびQwen4のトークナイザー／ツール呼び出し形式に依存し、他のモデルはチャットAPI専用モードで動作します。 [1][2][5]

### GCPUは侵害されたホストマシンに対してハードウェアで分離されていますか？

いいえ。GCPUのセキュリティドキュメントは、ハードウェアのConfidential Computingがないため、テスト済みのA100 GPUではホストのrootユーザーが全エージェントのワークスペースを読み取れること、またMIGおよびCCのハードウェアモードは未検証であることを明記しています。 [3][5][6]

## 引用できる文

- GCPUは、Generated Computersによる Apache 2.0ライセンスのオープンソースプロジェクトであり、NVIDIA GPU上の永続的なCUDAグラフ内で、モデルのデコード、スケジューリング、VRAM仮想ファイルシステム、bash/git/python3/sqlite3ツールを実行します。 [1][2][6]
- A100-SXM4-80GB上で、GCPUは16ユーザー時のTTFTが80ミリ秒（vLLMは193ミリ秒）、1,000回の逐次ツールターンが0.72秒（94.0秒）と報告しています。 [1][4]
- 独立した分析により、130倍という数値は永続的なサンドボックスの再利用と、新しいbwrapの起動との比較であることが明らかになりました。Pythonタスクでは約3.5倍に縮まり、H100でのQwen4-35B-A3Bの結果は、バッチサイズ1ではvLLMに14.9%遅れ、バッチサイズ64ではvLLMを27.1%上回りました。 [5][6]
- GCPUのセキュリティドキュメントは、ハードウェアのMIGおよびConfidential Computingは未検証であり、A100 GPU上ではホストのrootユーザーがエージェントのワークスペースを読み取れることを記しています。 [3][5][6]

## 年表

- 2026-12-14: 技術解説記事で、コーディングエージェント向けのGCPUのGPU常駐型ツールターンのアーキテクチャが取り上げられる。 [7]
- 2026-12-16: Tom's HardwareとTokenstromが、GCPUの「130倍」というサンドボックスに関する主張を検証する報道とベンチマークのファクトチェックを公開する。 [4][5]
- 2026-12-18: TechMeasuredが、GCPUのA100ベンチマークの方法論とホストrootによるセキュリティ上の制約をレビューする。 [6]

## 出典

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (閲覧 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (閲覧 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (閲覧 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. 公開 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (閲覧 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. 公開 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (閲覧 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. 公開 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (閲覧 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. 公開 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (閲覧 2026-12-18; tier 2: academic or news)

## このページを引用する

Mimirwiki. "GCPU." 版 a2661aa6, 2026-12-18. https://mimirwiki.com/ja/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/ja/wiki/gcpu](https://mimirwiki.com/ja/wiki/gcpu)
