---
title: "SVT-AV2 (Scalable Video Technology for AV2)"
subtitle: "2026年12月に初の公式リリースv0.1を公開した、AOMedia AV2動画フォーマット向けのオープンソース（BSD-3-Clause-Clear）ソフトウェアエンコーダー"
canonical_url: https://mimirwiki.com/ja/wiki/svt-av2
language: ja
page_class: entity
revision_sha256: 3e4c9d2eb4f8c541041f24454e8e83f4194fe9df27d1108963b1a03156290482
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/ja/wiki/svt-av2.md
  txt: https://mimirwiki.com/ja/wiki/svt-av2.txt
  json: https://mimirwiki.com/ja/wiki/svt-av2.json
  jsonld: https://mimirwiki.com/ja/wiki/svt-av2.jsonld
translations:
  en: https://mimirwiki.com/wiki/svt-av2
  ko: https://mimirwiki.com/ko/wiki/svt-av2
  zh: https://mimirwiki.com/zh/wiki/svt-av2
  es: https://mimirwiki.com/es/wiki/svt-av2
  de: https://mimirwiki.com/de/wiki/svt-av2
  fr: https://mimirwiki.com/fr/wiki/svt-av2
  pt: https://mimirwiki.com/pt/wiki/svt-av2
  ru: https://mimirwiki.com/ru/wiki/svt-av2
  it: https://mimirwiki.com/it/wiki/svt-av2
  hi: https://mimirwiki.com/hi/wiki/svt-av2
  ar: https://mimirwiki.com/ar/wiki/svt-av2
---

> Canonical page: [https://mimirwiki.com/ja/wiki/svt-av2](https://mimirwiki.com/ja/wiki/svt-av2)

# SVT-AV2 (Scalable Video Technology for AV2)

> 2026年5月28日にAOMediaがAV2 v1.0.0仕様およびリファレンスコードlibavmを公開したことを受け、SVT-AV2リポジトリ（2026年3月26日作成）は2026年12月に公開テストが可能となり、初の公式リリースであるv0.1（コミット3864e44）が2026年12月22日付でタグ付けされ、2026年12月25日（01:19 UTC）にGitHub上で公開された。SVT-AV2 v0.1は、8ビットおよび10ビットのYUV/Y4M入力によるランダムアクセス（VOD）エンコード、MRS（-2）からM5までのプリセット（デフォルトはM5）、およびマルチビュー符号化（2〜4ビュー）をサポートし、libavm v1.0.0に対してビット完全（bit-exact）で検証されたIVFまたは生OBU出力を生成する。2026年12月26日時点でGitHubスター数250、フォーク数18、未解決イシュー数27を記録しており、フィルムグレイン合成、HDRメタデータ、リアルタイムモード、ロスレス符号化などの機能はまだサポートされていない。第三者によるBDレートおよび速度ベンチマークは未確認のままである。

SVT-AV2（Scalable Video Technology for AV2）は、Alliance for Open Media（AOMedia）のAV2動画符号化仕様に対応するオープンソースのソフトウェア動画エンコーダーであり、AOMediaソフトウェア実装ワーキンググループ（SIWG: Software Implementation Working Group）の下で開発されている。BSD 3-Clause Clear Licenseで配布され、SVT-AV1のアーキテクチャを基盤として、svtav2という名称のエンコーダーライブラリとコマンドラインツールの双方を提供する。

**別名:** Scalable Video Technology for AV2, svtav2, AOMediaCodec/SVT-AV2, AV2エンコーダー

## 主要な事実

- **ワーキンググループ:** AOMediaソフトウェア実装ワーキンググループ (SIWG) [5]
- **ライセンス:** BSD 3-Clause Clear License + AOMedia Patent License 1.0 [6]
- **初回公式リリース:** v0.1（2026年12月22日タグ付け、2026年12月25日 01:19 UTC公開、コミット 3864e44） [3]
- **バイナリ／ライブラリ名:** svtav2（CLIおよびエンコーダーライブラリ） [1]
- **GitHub指標:** スター250、フォーク18、未解決イシュー27（2026年12月26日時点） (時点 2026-12-26) [2]
- **準拠コーデック仕様:** AV2 v1.0.0（2026年5月28日にAOMediaが公開） [8]

## ファクトシート

- **名称:** SVT-AV2 (svtav2) [5]
- **組織:** Alliance for Open Media (SIWG) [5]
- **主要言語:** C言語（x86-64およびAArch64 SIMDを含む） [2]
- **ライセンス:** BSD 3-Clause Clear License [6]
- **リポジトリ作成日:** 2026年3月26日 [2]
- **最新リリース:** v0.1（タグ 2026-12-22、公開 2026-12-25） [4]
- **ビットストリームリファレンス:** libavm v1.0.0（AV2仕様） [5]
- **対応プラットフォーム (CI):** Linux、macOS、Windows（64ビット x86-64およびAArch64） [7]

## SVT-AV1およびAV2仕様との関係

SVT-AV2は、SVT-AV1（IntelがNetflixとともに創設し、2020年8月にAOMedia SIWGに採択）から継承したマルチスレッド・プロセスベースのScalable Video Technology（SVT）アーキテクチャ上に、AOMediaの次世代動画符号化フォーマットである**AV2**を実装したものである。[5] AOMediaは**2026年5月28日**に**AV2ビットストリームおよびデコードプロセス仕様 v1.0.0（AV2 Bitstream & Decoding Process Specification v1.0.0）**とリファレンスソフトウェア`avm`を公開し、圧縮効率の向上、ストリーミング、放送、ビデオ会議、AR/VR、画面分割配信、およびスクリーンコンテンツ処理の改善を主要目標として掲げた。[8][9]

商用VOD、リアルタイム通信（RTC）、ライブストリーミング、および静止画をターゲットとするSVT-AV2は、エンコーダーライブラリとコマンドラインアプリケーションの双方を`svtav2`という名称で提供している。[5] 技術系メディアPhoronixによる独自報道では、Intelとパートナー組織がAOMediaの正式プロジェクトとして開発を主導しており、SVT-AV1の後継路線として位置付けられていると報じられた。[10][11]

## 2026年12月のv0.1リリースと現在の機能範囲

2026年12月19日に報じられた`v0.1-rc2`などのリリース候補版を経て、`AOMediaCodec/SVT-AV2`は初の公式リリースとなる**`v0.1`**を公開した。同バージョンは2026年12月22日にタグ付けされ（コミット`3864e44`、Christopher DegawaによるGPG署名検証済み）、2026年12月25日01:19 UTCにGitHub上でリリースされた。[3][4][11] `v0.1`の変更履歴（changelog）の全項目は以下の通りである。

- **エンコーダー**: 1パスVBRにおいて、大きなフレームオーバーシュートのサイズに応じて最大q範囲を拡大（#609）。U/V係数相関を用いたクロスコンポーネント変換（CCTX: Cross-component transform）およびインター二次変換（IST: Inter Secondary Transform）の最適化（#612）。[4]
- **Arm**: オプティカルフロー精緻化のための高ビット深度バイキュービック勾配補間のNeon実装を追加（#611）。[4]
- **ビルドおよびCI**: `avm`から`PATENTS`を再インポートし、`PATENTS.md`を`PATENTS`へ改名（#610）。フォークからのプルリクエストのビルドにおいて、正確なPRヘッドコミットをチェックアウトし、コーンモード（cone mode）でコンパイルアクションを特定するよう修正（#613）。[4]

リポジトリのREADMEによれば、`v0.1`は`libavm v1.0.0`に対してビット完全（bit-exact）な再構成を検証済みであり、プリセット**MRS（-2）、MR（-1）、M0〜M5**（デフォルトはM5）を用いた**ランダムアクセス（VOD）**エンコード、CRF（デフォルト）・CQP・上限付きCRF（capped CRF）・1/2パスVBRによるレート制御（CBRは実験的な低遅延モードのみ）、**8ビット／10ビット**の生YUVまたはY4M入力（4:2:0、4:2:2、4:4:4）、**2〜4のマルチビューストリーム**、およびIVFまたは生OBU出力をサポートしている。[5] 一方、**まだサポートされていない**機能には、フィルムグレイン合成、HDRメタデータ、色記述シグナリング、リサイズ／参照スケーリング、スイッチフレーム、ロスレス符号化、セグメンテーション（`--aq-mode 1`、ROIマップ）、およびリアルタイム（`--rtc`）モードが含まれる。また、上流（upstream）のFFmpeg、GStreamer、HandBrake、およびlibavifにはまだSVT-AV2が統合されていない（FFmpeg n9.0向けのパッチシリーズは`ffmpeg_plugin/`内に存在する）。[5][11]

## ビルド要件、SIMDサポート、およびライセンス

SVT-AV2は64ビットプラットフォーム専用としてCMakeでビルドされ（32ビットターゲットは非対応）、x86-64ビルドではNASMも必要となる。[5][7] 継続的インテグレーション（CI）は、**Linux x86-64**（GCC、Clang）、Apple Siliconおよびx86-64上の**macOS**（Apple Clang）、ならびに**Windows x86-64**（Visual Studio 2019、MinGW-w64 GCC）をカバーしている。[7]

実行時のCPUディスパッチにより、サポートされている最速のSIMD実装が自動的に選択される。x86-64では**SSE2、SSSE3、SSE4.1、AVX2、およびAVX-512**、AArch64では**Neon**（RDM、DotProd、I8MMを含む）、**SVE**、および**SVE2**に対応する。[7] ドキュメントではメニーコア環境とAVX2またはNeonの組み合わせが推奨されており、解像度、先読み（lookahead）、および並列度レベル（`--lp`、0〜6）によっては、短いクリップであってもプリセットMRSからM0で1 GBを超えるメモリを消費する可能性があると記載されている。[7]

本エンコーダーは**BSD 3-Clause Clear License**（著作権表示 2021, Alliance for Open Media）の下でライセンスされている。このライセンスは表示義務を条件に商用再配布を許可する一方、BSDライセンス文書自体は**明示的または黙示的な特許ライセンスを一切付与しない**ことを明記している。なお、リポジトリのREADMEでは**Alliance for Open Media Patent License 1.0**と組み合わせて提供される旨が記されている。[5][6]

## リポジトリの活動状況と未確認事項

2026年12月26日時点の`AOMediaCodec/SVT-AV2`のGitHub APIスナップショットでは、**スター数250**、**フォーク数18**、**ウォッチャー数14**、**未解決イシュー数27**が記録されている（2026年3月26日作成、主要言語はC言語）。[2] また、`README.md`には、プロジェクトが現在オープンなプルリクエストを最大10件までに制限していること、およびAOMediaのポリシーに基づき注意深くレビューされたAI支援によるコントリビューションを歓迎していることが記載されている。[5]

2026年12月26日時点では、SVT-AV2 `v0.1`をSVT-AV1や`libavm`と比較した**第三者によるBDレート圧縮効率やエンコード速度のベンチマーク**はまだ公開されておらず（Phoronixは12月25日に予備的なCPUテストを開始したばかりであると報じた）、引用元の情報源において**商用ハードウェアAV2デコーダーの展開時期**も未確認のままである。[5][10]

## よくある質問

### SVT-AV2はSVT-AV1とどう違い、AV2仕様はいつ公開されましたか？

SVT-AV2は、SVT-AV1で導入されたマルチスレッドのSVTアーキテクチャを再利用しつつ、AOMediaの新しいAV2動画コーデックをターゲットとしています。AOMediaは2026年5月28日にAV2 v1.0.0仕様およびリファレンスソフトウェアを公開しました。 [5][8]

### 初の公式リリースであるSVT-AV2 v0.1では何が変更されましたか？

SVT-AV2 v0.1（2026年12月22日タグ付け）では、大きなオーバーシュートに対する1パスVBRの最大q範囲の拡大（#609）、CCTXおよびIST変換の最適化（#612）、Arm Neon向け高ビット深度バイキュービック勾配補間の追加（#611）、avmからのPATENTS取り込みに伴うPATENTS.mdからPATENTSへの改名（#610）、およびフォークPRにおけるCIチェックアウトの修正（#613）が行われました。 [4]

### SVT-AV2を商用のストリーミングソフトウェアに組み込むことはできますか？

はい。著作権表示および免責事項の表示を保持することを条件に、BSD 3-Clause Clear Licenseの条項（およびREADMEに記載されているAOMedia Patent License 1.0）の下で利用可能です。ただし、v0.1は初期リリースであり、CLIオプション、出力、およびAPIはコミット間で変更される可能性がある点に留意してください。 [5][6]

### SVT-AV2のライブラリ名とコマンドラインツール名は何ですか？

エンコーダーライブラリとコマンドライン実行ファイルのどちらもsvtav2という名称です。 [1][5]

### v0.1ではどのプラットフォーム、CPU、機能がサポートされ、何が未対応ですか？

SVT-AV2は64ビットのLinux、macOS、Windows上でビルドでき、x86-64（最大AVX-512、NASMが必要）およびAArch64（Neon、SVE、SVE2）のSIMDをサポートします。ランダムアクセス（VOD）の8/10ビットエンコードおよび2〜4ビューのマルチビューストリームが動作する一方、フィルムグレイン合成、HDRメタデータ、ロスレス符号化、セグメンテーション、リアルタイムモード、および上流のFFmpegやHandBrakeでのサポートはまだ含まれていません。 [5][7]

## 引用できる文

- SVT-AV2 v0.1（コミット3864e44、2026年12月22日タグ付け、2026年12月25日公開）は、AOMedia SIWGによるソフトウェアAV2エンコーダーの初の公式リリースである。 [3][4]
- AOMediaは2026年5月28日にAV2 v1.0.0仕様およびリファレンスコードlibavmを公開した。 [8]
- SVT-AV2は、READMEで参照されているAOMedia Patent License 1.0とともに、BSD 3-Clause Clear License（特許権の付与を否認するライセンス）の下で配布されている。 [5][6]
- 2026年12月26日時点で、AOMediaCodec/SVT-AV2はGitHub上で250スター、18フォーク、27件の未解決イシューを記録しており、第三者によるBDレートおよび速度ベンチマークは未確認のままである。 [2][10]

## 年表

- 2020-08: 前身となるSVT-AV1がAOMediaソフトウェア実装ワーキンググループ（SIWG）に採択される。 [5]
- 2026-03-26: GitHubリポジトリAOMediaCodec/SVT-AV2が作成される。 [2]
- 2026-05-28: AOMediaがAV2ビットストリームおよびデコードプロセス仕様 v1.0.0とAVMリファレンスコードを公開する。 [8]
- 2026-12-19: Phoronixがリリース候補版v0.1-rc2におけるSVT-AV2の初期一般公開を報じる。 [11]
- 2026-12-22: SVT-AV2 v0.1（コミット3864e44）が初の公式リリースとしてタグ付けされる。 [3]
- 2026-12-25: SVT-AV2 v0.1がGitHub Releases（01:19 UTC）で公開され、Phoronixで報じられる。 [4][10]

## 出典

1. AOMediaCodec/SVT-AV2 GitHub Repository. GitHub / Alliance for Open Media. https://github.com/AOMediaCodec/SVT-AV2 (閲覧 2026-12-26; tier 3: official site)
2. AOMediaCodec/SVT-AV2 GitHub REST API Metadata. GitHub. https://api.github.com/repos/AOMediaCodec/SVT-AV2 (閲覧 2026-12-26; tier 3: official site)
3. SVT-AV2 Release [v0.1] - 2026-12-22. GitHub / Alliance for Open Media. 公開 2026-12-22. https://github.com/AOMediaCodec/SVT-AV2/releases/tag/v0.1 (閲覧 2026-12-26; tier 3: official site)
4. SVT-AV2 v0.1 Release JSON (GitHub API). GitHub. 公開 2026-12-25. https://api.github.com/repos/AOMediaCodec/SVT-AV2/releases/tags/v0.1 (閲覧 2026-12-26; tier 3: official site)
5. SVT-AV2 README.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/README.md (閲覧 2026-12-26; tier 3: official site)
6. SVT-AV2 LICENSE.md (BSD 3-Clause Clear License). GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/LICENSE.md (閲覧 2026-12-26; tier 3: official site)
7. SVT-AV2 System-Requirements.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/Docs/System-Requirements.md (閲覧 2026-12-26; tier 3: official site)
8. AV2 Specification v1.0.0. Alliance for Open Media. 公開 2026-05-28. https://av2.aomedia.org/ (閲覧 2026-12-26; tier 3: official site)
9. Alliance for Open Media Official Website. Alliance for Open Media. https://aomedia.org/ (閲覧 2026-12-26; tier 3: official site)
10. SVT-AV2 v0.1 Tagged As First Official Release. Phoronix. 公開 2026-12-25. https://www.phoronix.com/news/SVT-AV2-0.1 (閲覧 2026-12-26; tier 2: academic or news)
11. SVT-AV2 Available For Testing As First Open-Source AV2 Encoder. Phoronix. 公開 2026-12-19. https://www.phoronix.com/news/SVT-AV2-Available (閲覧 2026-12-26; tier 2: academic or news)

## このページを引用する

Mimirwiki. "SVT-AV2 (Scalable Video Technology for AV2)." 版 3e4c9d2e, 2026-12-26. https://mimirwiki.com/ja/wiki/svt-av2
---

Canonical page: [https://mimirwiki.com/ja/wiki/svt-av2](https://mimirwiki.com/ja/wiki/svt-av2)
