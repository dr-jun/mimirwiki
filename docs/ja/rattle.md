---
title: "Rattle"
subtitle: "Anthropic研究プレビュー版、形式検証済みx86-64 Linuxバイナリ向けのプログラミング言語"
canonical_url: https://mimirwiki.com/ja/wiki/rattle
language: ja
page_class: entity
revision_sha256: d79febad0e1fbb192099d909e8345b4c7d48752c14b8cbb889366d000d6cf869
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/rattle.md
  txt: https://mimirwiki.com/ja/wiki/rattle.txt
  json: https://mimirwiki.com/ja/wiki/rattle.json
  jsonld: https://mimirwiki.com/ja/wiki/rattle.jsonld
translations:
  en: https://mimirwiki.com/wiki/rattle
  ko: https://mimirwiki.com/ko/wiki/rattle
  zh: https://mimirwiki.com/zh/wiki/rattle
  es: https://mimirwiki.com/es/wiki/rattle
  de: https://mimirwiki.com/de/wiki/rattle
  fr: https://mimirwiki.com/fr/wiki/rattle
  pt: https://mimirwiki.com/pt/wiki/rattle
  ru: https://mimirwiki.com/ru/wiki/rattle
  it: https://mimirwiki.com/it/wiki/rattle
  hi: https://mimirwiki.com/hi/wiki/rattle
  ar: https://mimirwiki.com/ar/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/ja/wiki/rattle](https://mimirwiki.com/ja/wiki/rattle)

# Rattle

> RattleはAnthropicのApache 2.0ライセンスの研究プレビュー版言語および検証ツールチェーンで、2026年12月17日にGitHubで公開されました。Rust風の構文、AnTTによる数学的証明、形式的なx86/Linuxモデルを組み合わせています。検証済みバックエンドは中間表現（MIR）からx86-64 Linuxバイナリへの意味保存を証明しますが、ソースからMIRへのフロントエンドは依然として信頼されており、本プロジェクトは本番利用に向けた監査を受けていません。

Rattleは、2026年12月にAnthropicが研究プレビュー版として公開した、x86-64 Linuxバイナリを検証するためのオープンソースの依存型（dependently typed）言語で、Rust風の構文を持ちます。Rattleコンパイラ、AnTT証明支援系、形式的なx86およびLinuxプロセスモデルを同梱しています。Anthropicは、Rattleはメンテナンスされておらず、セキュリティ監査も受けていないと警告しています。

**別名:** anthropics/rattle, AnTT

## 主要な事実

- **リポジトリ公開日:** 2026年12月17日（Apache-2.0） (時点 2026-12-19) [1]
- **リリース状況:** 研究プレビュー版、メンテナンスなし、監査なし [1]
- **対応ターゲット:** x86-64 Linuxのみ [2]
- **証明支援系:** AnTT（デカルト・キュービカル型理論） [3]
- **検証の境界:** MIRからx86-64バイナリまで（フロントエンドは信頼） [1]

## ファクトシート

- **開発者:** Anthropic PBC [1]
- **リポジトリ:** github.com/anthropics/rattle [1]
- **GitHub公開日:** 2026年12月17日 [8]
- **ライセンス:** Apache License 2.0 [1]
- **ステータス:** 研究プレビュー版（メンテナンスなし） [1]
- **対象プラットフォーム:** x86-64 Linux（glibcなし） [1]
- **構文の系譜:** Rust風の構文、Polonius方式のボローチェッカー [1]
- **証明システム:** AnTT（デカルト・キュービカル型理論） [3]
- **マシンモデル:** x86およびLinuxプロセス（LeanおよびAnTT） [4]
- **GitHubスター数:** 約2.01万スター、約1.4千フォーク（2026年12月19日時点） (時点 2026-12-19) [1]
- **セキュリティ監査:** なし（本番利用不可） [1]

## Rattleの概要と研究の背景

Rattleは、2026年12月17日に `anthropics/rattle` GitHubリポジトリでApache License 2.0のもとに公開された実験的なシステムプログラミング言語です。[1][8] Anthropicは、大規模言語モデルがコードの大部分を書くようになると、形式検証がソフトウェアの正しさとセキュリティの中心になるため、より高性能なモデルが複雑化するプログラムの証明を機械的に行えるようにするためにRattleを開発したと説明しています。[1]

2か月前の2026年10月22日、Anthropicの Frontier Red Team と Theorem は、Claudeが100を超えるオープンソースライブラリに対してアセンブリレベルのRISC-Vセキュリティ証明を生成し、それまで検出されていなかったバグを発見したとする研究を発表しました。[6] その以前のRISC-Vライブラリの研究とは対照的に、Rattleはメンテナンスされず、コントリビューションも受け付けず、セキュリティ監査も受けていないと明記された、完全な研究用ツールチェーンをパッケージ化しています。[1] また、このリポジトリにはAgent Skills形式のAIエージェント用スキルファイルが2つ含まれています。[1]

## Rattleのアーキテクチャ：コンパイラ、AnTT、x86モデル

`anthropics/rattle` リポジトリは、プロジェクトを3つの主要な成果物に分けています。[1]

| フォルダ | 役割 | 主な詳細 |
| --- | --- | --- |
| `rattle/` | 言語、コンパイラ、標準ライブラリ、例 | Rust風の構文、`requires`/`ensures`契約、セルフホスト型O3バックエンド [1][2] |
| `antt/` | 証明支援系（AnTT） | 述語的（predicative）なデカルト・キュービカル型理論、並列キャッシュ付きチェック、Rustライブラリ [3] |
| `x86-model/` | プロセッサおよびLinuxプロセスのモデル | LeanおよびAnTTで記述されたx86とLinuxプロセスの操作的意味論 [4] |

Rattleの関数は、AnTTで記述された `requires` および `ensures` 節を使って事前条件と事後条件を注釈します。[1] たとえば `Vec::at` アクセサは、呼び出し元がコンパイル時にインデックスの範囲内であることを証明しなければならないため、実行時の境界チェックを省略します。[1] `unsafe` ブロックも、安全なコードと一緒に検証されます。[2] セルフホスト型Rattleコンパイラをソースからビルドする場合、Cargoが（Rustで書かれた）AnTTをビルドし、AnTTがAnTTで書かれた小規模な参照用Rattleコンパイラを実行し、そのコンパイラが自分自身を再ビルドします。最後に、バイト単位で一致しなければならない2つのO3ビルドで終わります。[2] Anthropicは、デバッグビルドがRustより10倍速いこと、そして100ミリ秒未満のインクリメンタル再ビルドを設計目標として挙げています。[1][8]

## Rattleのデモとリポジトリの成果物

リポジトリのREADMEは、3つのコンポーネントすべてにわたるデモを紹介しています。[1]

- **検証済み `zlib`:** 手書きのインラインAVX-512アセンブリを含む3つの実装が、同じ500行の仕様を満たします。[1] Anthropicは、予備的なベンチマークでファイル全体の展開が `libdeflate` よりおよそ1.5倍速いと報告しています。TokenPostは、これが単一のAMDチップ向けに調整された初期の自己テストによるものだと指摘しています。[1][7]
- **検証済みの式コンパイラとレイトレーサー:** インタプリタに対してエンドツーエンドで証明された小規模な式言語コンパイラと、実数の物理学から浮動小数点SIMDおよびスレッドまで検証されたレイトレーサーを含みます。[1]
- **AnTTの大規模な証明:** Anthropicは、Leanの Mathlib から23万件を超える定理を変換して検査したと報告しています。また、Leanで書かれた一般化リーマン予想の証明を、1.4 GBのAnTT翻訳として含めています。ただし、この証明はまだ査読を受けていないことを明記しています。[1]
- **実行可能なx86プロセッサモデル:** Leanで構築された形式モデル（`x86-run`）は、リセットからシェルまでのLinuxを4つの仮想プロセッサで起動します。さらに、GCC、Python、JIT付きJava、nginx、Doomを含むユーザー空間のソフトウェアを実行します。[1][4]

## Rattleの検証の境界、脅威モデル、未確認事項

Rattleは中間表現（MIR）上で形式的意味論を定義しており、その検証済みバックエンドは、MIRをx86-64 Linux実行ファイルへ下げる処理がプログラムの意味を保存することを証明しています。[1][2] ただし、表層言語にはまだ形式的意味論がないため、Rattleソースからの MIR へのフロントエンドのコンパイルは **検証されたものではなく信頼されている** ものです。[1][5] TokenPostが指摘したように、この最初のコンパイル段階のバグがあると、証明が開発者の意図したものとは異なるプログラムに適用される可能性があります。[7]

脅威モデルは、ほかに信頼される構成要素と既知の制限を挙げています。AnTTの高速カーネルとエラボレータは人間による1行ずつのレビューを受けていないこと、ブートストラップは未検証のRustビルドのAnTTを信頼し、AnTTとmuslを `rattle` 実行ファイルに静的リンクすること（ただし、バックエンドの証明はAnTT単独で再検査されます）、そしてx86およびLinuxモデルは、物理プロセッサやカーネルと等価であると証明されているのではなく、ハードウェアに対してテストされていることです。[1][2][5] Rattleは、デバッガが接続されていないこと、悪意のあるビルドファイルや共有キャッシュがないこと、`/proc` の自己メモリが変更されないことを前提とします。また、スタックやヒープの異常終了、タイミングサイドチャネル、証明なしで実行されたビルドに対する保証はありません。[1][5] 表層ソースコードからマシンバイトまでのエンドツーエンド検証、独立したセキュリティ監査、Linux以外またはx86-64以外のターゲット、そして製品化のロードマップは、2026年12月19日時点で未確認です。[1][2][5]

## よくある質問

### Rattleとは何ですか？

Rattleは、2026年12月にAnthropicが研究プレビュー版として公開した、オープンソースでRust風の依存型システムプログラミング言語です。コードと、AnTTによる数学的な契約および証明を組み合わせ、x86およびLinuxの形式モデルに対してバイナリを検証することを目指しています。 [1][3][4]

### Rattleは、ソースから実行ファイルまでのコードを形式的に検証しますか？

いいえ。Rattleの検証済みバックエンドは、中間表現（MIR）からx86-64 Linux実行ファイルまでの意味保存を証明します。しかし、表層のRattleソースコードをMIRに変換するフロントエンドの段階は信頼されており、検証されていません。 [1][5][7]

### Rattleは現時点で本番環境で使えますか？

いいえ。Anthropicは、Rattleはメンテナンスされていない研究プレビュー版であり、RattleとAnTTの両方に既知の穴があること、セキュリティ監査を受けていないこと、本番環境や信頼されていないコードには使うべきではないことを明確に警告しています。 [1][5]

### Rattleリポジトリ内のAnTTとは何ですか？

AnTTは、Anthropicの証明支援系で、Cubical AgdaやcooltteにインスパイアされたPredicative（述語的）デカルト・キュービカル型理論を実装しています。Rattleの契約と証明を検査し、リポジトリでは23万件を超える変換済みLean Mathlib定理の検査にも使われました。 [1][3]

## 引用できる文

- Anthropicは、2026年12月17日にanthropics/rattleリポジトリをApache License 2.0のもとでGitHubに公開しました。 [1][8]
- Rattleは3つの主要なディレクトリを同梱しています。rattleコンパイラと標準ライブラリ、AnTT証明支援系、そしてx86およびLinuxプロセスのためのx86-modelです。 [1]
- Rattleの検証済みバックエンドはMIRからx86-64 Linux実行ファイルへの保存性を証明しますが、ソースからMIRへのフロントエンドは信頼されており、検証されていません。 [1][2][7]
- Anthropicは、Rattleをメンテナンスされず、監査も受けておらず、既知の穴がある研究プレビュー版と位置づけ、本番利用を控えるよう勧告しています。 [1][5]
- リポジトリのデモには、予備的な自己テストでlibdeflateより約1.5倍速いと報告された検証済みzlibと、AnTTで検査された23万件を超えるMathlib定理が含まれます。 [1][7]
- Rattleは現在、glibcを使わないx86-64 Linuxのみを対象としています。 [1][2]

## 年表

- 2026-10-22: Anthropicの Frontier Red Team が、100を超えるオープンソースライブラリに対してアセンブリレベルのRISC-Vの形式検証にClaudeを使用した研究を発表しました。 [6]
- 2026-12-17: Anthropicは、研究プレビュー版のanthropics/rattleリポジトリをApache License 2.0のもとでGitHubに公開しました。 [1][8]

## 出典

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (閲覧 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (閲覧 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (閲覧 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (閲覧 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (閲覧 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. 公開 2026-10-22. https://www.anthropic.com/research/formal-verification (閲覧 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. 公開 2026-12-19. https://www.tokenpost.com/news/technology/78715 (閲覧 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. 公開 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (閲覧 2026-12-19; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Rattle." 版 d79febad, 2026-12-19. https://mimirwiki.com/ja/wiki/rattle
---

Canonical page: [https://mimirwiki.com/ja/wiki/rattle](https://mimirwiki.com/ja/wiki/rattle)
