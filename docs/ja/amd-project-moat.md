---
title: "AMD Project MOAT"
subtitle: "コーディングエージェントを用いてCUDA GPUリポジトリをHIPおよびROCmへ移植するAMDのオープンソースプロジェクト"
canonical_url: https://mimirwiki.com/ja/wiki/amd-project-moat
language: ja
page_class: entity
revision_sha256: f7e3cec440b92b77d7785b9cc2ef1a4c079325985e89876c436a52c34893d9a6
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/ja/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/ja/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/ja/wiki/amd-project-moat.jsonld
translations:
  en: https://mimirwiki.com/wiki/amd-project-moat
  ko: https://mimirwiki.com/ko/wiki/amd-project-moat
  zh: https://mimirwiki.com/zh/wiki/amd-project-moat
  es: https://mimirwiki.com/es/wiki/amd-project-moat
  de: https://mimirwiki.com/de/wiki/amd-project-moat
  fr: https://mimirwiki.com/fr/wiki/amd-project-moat
  pt: https://mimirwiki.com/pt/wiki/amd-project-moat
  ru: https://mimirwiki.com/ru/wiki/amd-project-moat
  it: https://mimirwiki.com/it/wiki/amd-project-moat
  hi: https://mimirwiki.com/hi/wiki/amd-project-moat
  ar: https://mimirwiki.com/ar/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/ja/wiki/amd-project-moat](https://mimirwiki.com/ja/wiki/amd-project-moat)

# AMD Project MOAT

> 2026年11月30日時点の結果をまとめた2026年12月11日の技術ブログ記事において、AMDはProject MOATが587件の候補リポジトリを審査し、179件をAMD-Ecosystem GitHub組織に採用し、127件でAMD GPU上のビルドとテストスイート通過を達成し、119件のアップストリームプルリクエストを作成し、38件（MetaのFAISSやNVIDIAのbarney、cuBQLを含む）がマージまたは採用されたと報告しました。

AMD Project MOATは、オープンソースのCUDA GPUソフトウェアリポジトリをAMDのHIPおよびROCmスタックへ移植するためにコーディングエージェントをオーケストレーションする、AMD製のオープンソース移植イニシアチブ兼ツールフレームワーク（`AMD-Ecosystem/moat`）です。

**別名:** Project MOAT, AMD-Ecosystem/moat

## 主要な事実

- **開発元:** AMD (ROCm / AMD-Ecosystem) [1]
- **発表日:** 2026年12月11日（11月30日時点のデータ） [1]
- **採用・移植リポジトリ:** 179件採用、127件がGPUテスト通過 [1]
- **アップストリームPR:** 119件作成、38件がマージまたは採用 [1]
- **対象ソフトウェアスタック:** HIPおよびAMD ROCm [2]

## ファクトシート

- **プロジェクト名:** AMD Project MOAT [1]
- **組織:** AMD (AMD-Ecosystem) [1]
- **対象スタック:** HIP / ROCm [2]
- **使用エージェント:** 汎用コーディングエージェント（Claude Code、Codex） [1]
- **GPUテスト通過移植数:** 採用179件中127件（2026年11月30日時点） [1]
- **アップストリームマージPR:** 作成119件中38件（2026年11月30日時点） [1]

## Project MOATにおけるHIP、HIPIFY、コーディングエージェントの活用

AMD Project MOAT（`AMD-Ecosystem/moat`）は、Claude CodeやCodexなどの汎用コーディングエージェントを駆動しながら、リポジトリごとの移植状態を記録して別マシンでも作業を再開できるようにするオープンソースのオーケストレーションツールです。[1] 本ツールは、CUDA向けに書かれたC++ GPUコードをNVIDIAハードウェアと並行してAMD GPUでも実行可能にする、AMDのHeterogeneous-Compute Interface for Portability（HIP）、HIPIFY変換ユーティリティ、およびROCmプログラミングスタックを基盤としています。[2][3][4][5][6]

コード変換にとどまらず、AMDは今後の開発者やエージェントによる移植作業を支援するため、330件以上の記録項目から93個のランタイム障害パターンを抽出し、公開AMD AIスキルとしてまとめたと報告しています。[1]

## 移植完了、ハードウェアテスト、アップストリームマージの区別

2026年12月11日のAMDの報告（2026年11月30日時点の集計）では、GPUソフトウェア移植における各段階を同列に扱わず、明確なマイルストーンとして区別しています。[1] 審査した587件の候補リポジトリのうち、AMDは179件を採用してAMD-Ecosystem GitHub組織へフォークしました。[1]

これら179プロジェクトのうち、127件の移植版がAMD GPU上でビルドおよび各プロジェクト独自のテストスイート通過を達成しました（そのうち105件はAMDの両ウェーブフロント幅およびWindows環境の両方で通過しています）。[1] 続いてAMDは元のメンテナに対して119件のプルリクエストを提出し、報告日時点でMetaのFAISSやNVIDIAのbarney、cuBQLを含む38件がマージまたは採用されました。[1]

## トークン消費量とアップストリームのバグ発見

AMDは、この移植キャンペーンで自動反復処理の過程において約1億1,100万エージェントトークンを消費し、1,992回のビルド失敗が発生したことを明らかにしました。[1] またテスト工程を通じて、移植対象のオープンソースプロジェクトにおける少なくとも70件の潜在バグ、ROCmおよびAMD GPUライブラリに対する45件のイシュー、さらにLLVMの8件のコンパイラバグが発見されました。[1]

## 未確認の長期メンテナンスとワークロード性能

2026年12月14日時点において、外部リポジトリのメンテナによるマージ済み移植版の長期的な保守体制、残りの未マージプルリクエストの採否結果、およびすべての移植リポジトリにわたる個別ワークロードごとの独立した性能・互換性ベンチマークは検証されていません。[1]

## よくある質問

### Project MOATにおける移植の採用、GPUテスト通過、アップストリームマージの違いは何ですか？

採用はリポジトリをAMD-Ecosystemにフォークすること（179件）、ハードウェアテストはAMD GPU上でビルドしテストスイートに合格すること（127件）、アップストリームマージは元のプロジェクトのメンテナがプルリクエストを受け入れること（119件中38件）を意味します。 [1]

### Project MOATはCUDAコードをどのソフトウェアスタックへ移植しますか？

Project MOATは、HIPIFYなどのツールと組み合わせて、CUDAリポジトリをAMDのHIP（Heterogeneous-Compute Interface for Portability）およびROCmソフトウェアスタックへ移植します。 [2][3][4][5]

### AMDはProject MOATでどのコーディングエージェントを使用しましたか？

AMDによれば、MOATはClaude CodeやCodexなどの汎用コーディングエージェントを駆動しながらプロジェクトの状態を記録する、AMD-Ecosystem/moatのオープンソースツールです。 [1]

### AMDのProject MOAT移植作業ではどのようなバグが見つかりましたか？

AMDは、移植対象プロジェクト内で少なくとも70件の潜在バグを発見し、ROCmおよびAMD GPUライブラリに対して45件のイシューを報告し、8件のLLVMコンパイラバグを特定したと報告しています。 [1]

## 引用できる文

- 2026年12月11日、AMDはProject MOATが587件のCUDAリポジトリを審査し、179件をAMD-Ecosystemに採用し、2026年11月30日時点で127件の移植版がAMD GPU上で独自テストスイートを通過したと報告した。 [1]
- AMDはProject MOATを通じて119件のアップストリームプルリクエストを作成し、2026年11月30日時点でMetaのFAISSやNVIDIAのbarney、cuBQLを含む38件がマージまたは採用された。 [1]
- Project MOATは、CUDAコードをAMD HIPおよびROCmへ移植する際に、オープンソースのオーケストレーションツール（AMD-Ecosystem/moat）を用いてClaude CodeやCodexなどのコーディングエージェントを駆動する。 [1][2][5]
- AMDは、Project MOATが約1億1,100万エージェントトークンを使用し、1,992回のビルド失敗を経て、少なくとも70件の潜在プロジェクトバグ、45件のROCm・ライブラリイシュー、8件のLLVMコンパイラバグを発見したと報告した。 [1]

## 年表

- 2026-11-21: AMDがHIP/ROCm GPU開発向けの改訂版ROCmプログラミングガイドを公開。 [6]
- 2026-11-30: Project MOAT指標の集計基準日（179件採用、127件がAMD GPUテスト通過、119件のアップストリームPR作成、38件マージ）。 [1]
- 2026-12-11: AMDが公式ROCmブログにてProject MOATの成果を正式発表。 [1]

## 出典

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. 公開 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (閲覧 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (閲覧 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (閲覧 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (閲覧 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (閲覧 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. 公開 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (閲覧 2026-12-14; tier 3: official site)

## このページを引用する

Mimirwiki. "AMD Project MOAT." 版 f7e3cec4, 2026-12-14. https://mimirwiki.com/ja/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/ja/wiki/amd-project-moat](https://mimirwiki.com/ja/wiki/amd-project-moat)
