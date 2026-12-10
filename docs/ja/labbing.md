---
title: "Labbing"
subtitle: "共有関係グラフ上に構築されたAI支援の研究室運用プラットフォーム"
canonical_url: https://mimirwiki.com/ja/wiki/labbing
language: ja
page_class: entity
revision_sha256: 61405525d2f58aad75efd683c7e1ba4727061fb9ad93426e7f62f96a9bc2ee9f
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 3
alternates:
  md: https://mimirwiki.com/ja/wiki/labbing.md
  txt: https://mimirwiki.com/ja/wiki/labbing.txt
  json: https://mimirwiki.com/ja/wiki/labbing.json
  jsonld: https://mimirwiki.com/ja/wiki/labbing.jsonld
translations:
  en: https://mimirwiki.com/wiki/labbing
  ko: https://mimirwiki.com/ko/wiki/labbing
  zh: https://mimirwiki.com/zh/wiki/labbing
  es: https://mimirwiki.com/es/wiki/labbing
  de: https://mimirwiki.com/de/wiki/labbing
  fr: https://mimirwiki.com/fr/wiki/labbing
  pt: https://mimirwiki.com/pt/wiki/labbing
  ru: https://mimirwiki.com/ru/wiki/labbing
  it: https://mimirwiki.com/it/wiki/labbing
  hi: https://mimirwiki.com/hi/wiki/labbing
  ar: https://mimirwiki.com/ar/wiki/labbing
---

> Canonical page: [https://mimirwiki.com/ja/wiki/labbing](https://mimirwiki.com/ja/wiki/labbing)

# Labbing

> Labbingは、人・機器・試薬・部屋・実験・論文の共有関係グラフと役割別AIボットを組み合わせ、研究室の運用と研究の調整を支援するlabbing.app上のウェブプラットフォームである。既存の研究室ツールとの連携を前提として設計されており、根拠に基づく回答、サーバー側での役割ベースフィルタリング、影響の大きい操作への人間承認カード、ワンクリック取り消しを適用している。demo.labbing.appでは登録不要の公開デモを利用できる。

Labbingは、labbing.appで提供されるAI支援の研究室運用・研究調整ウェブプラットフォームである。研究室のメンバー、機器、試薬、部屋、実験、論文を単一の共有関係グラフで結び付け、役割別のAIボットによって運用する。根拠に基づく回答、役割に応じた閲覧制限、影響の大きい操作に対する人間による承認、ワンクリックでの取り消し機能を備えている。

**別名:** labbing.app, Labbingプラットフォーム

## 主要な事実

- **ウェブサイト:** https://labbing.app/ [1]
- **公開デモ版:** v0.24.0（24時間ごとにリセット） (時点 2026-12-10) [3]
- **マニュアル版:** v1.0.0 (時点 2026-12-10) [2]
- **デモグラフ構成:** 4カテゴリ、113サブカテゴリ、64種の関係 (時点 2026-12-10) [3]

## ファクトシート

- **名称:** Labbing [1]
- **種別:** ウェブアプリケーション [1]
- **URL:** https://labbing.app/ [1]
- **ドキュメント:** https://labbing.app/guide/ (v1.0.0) (時点 2026-12-10) [2]
- **公開デモ:** https://demo.labbing.app/ (v0.24.0) (時点 2026-12-10) [3]
- **中核モデル:** 共有関係グラフとAIボット [1]
- **入力方式:** 音声およびチャット [1]
- **アクセス制御:** サーバー側での役割ベースフィルタリング [1]

## Labbingの概要とアーキテクチャ

Labbingは、`labbing.app`で提供されているAI支援の研究室運用・研究調整ウェブプラットフォームである。[1] 研究室の人員、機器、試薬、部屋、実験、論文を単一の共有関係グラフ内で結び付ける。[1]

Labbingはこのグラフに役割別のAIボットを組み合わせ、音声またはチャットのインターフェースを通じて、実験準備、在庫管理、機器の状態確認、文献およびプロトコルの比較、日々の研究室記録を支援する。[1] 2026-12-10時点の公開合成デモ環境では、関係グラフは4つの大カテゴリ、113のサブカテゴリ、64種類の関係タイプで構成されている。[3]

## Labbingの運用原則

Labbingは、AI支援による研究室ワークフローのために4つの中核運用原則を定めている。[1][2] 第一に、回答は根拠に基づいており、出典記録を引用し、欠落した事実を捏造せず、曖昧な質問に対しては候補となる選択肢を返す。[1]

第二に、Labbingはサーバー側のフィルタリングによって役割ベースの可視性を強制し、研究責任者（PI）からインターン、管理者に至る各役割が閲覧または変更できる範囲を制限する。[1][2] 第三に、発注や不可逆的な変更など影響の大きい操作は、人間が承認するまで承認用の下書きカードで停止する。[1] 第四に、在庫や機器状態の更新といった日常的な変更にはワンクリックでの取り消し機能を備えている。[1]

## Labbingの位置づけとドキュメント

Labbingは、既存の電子実験ノートや規制対応プラットフォームを置き換えるのではなく、既存の研究室ツールと並行して連携するように位置づけられている。[1]

Labbingは、`labbing.app/guide/`にてユーザーおよび運用マニュアル（2026-12-10時点でv1.0.0）を公開している。[2] マニュアルは第1部（ユーザーガイド）と第2部（運用ガイド）で構成され、第2部では導入、権限設定、プライバシー、分離分析について解説している。[2]

## Labbingの公開インタラクティブデモ

Labbingは、アカウント登録不要で利用できる公開インタラクティブデモを`demo.labbing.app`（2026-12-10時点でv0.24.0）で運用している。[3] 訪問ごとに24時間の合成トライアルセッションが生成され、研究責任者のハン・ソジン（Han Seo-jin）を含む18名の架空の研究室メンバーが配置され、すべての変更は1日後にリセットされる。[3]

2026-12-10時点において、Labbingは商用料金、有料導入研究室数、GLPまたはGxP認証の取得状況、外部の第三者機関による評価結果を公表していない。[1][2]

## よくある質問

### Labbingは研究室で何を管理しますか？

Labbingは研究室の人員、機器、試薬、部屋、実験、論文を共有関係グラフで結び付け、役割別のAIボットを用いて音声またはチャット経由で実験準備、在庫管理、機器状態の確認、文献やプロトコルの比較、日々の研究室記録を支援します。 [1]

### LabbingはAIによる無許可または誤った操作をどのように防ぎますか？

Labbingは4つの原則を適用しています。出典記録を引用する根拠に基づく回答、サーバー側での役割ベース可視性フィルタリング、発注などの影響の大きい操作や不可逆な操作に対する人間承認用の下書きカード、そして日常的な更新に対するワンクリック取り消しです。 [1][2]

### Labbingは電子実験ノートの代替を意図していますか？

いいえ。Labbingは既存の電子実験ノートや規制対応プラットフォームを置き換えるのではなく、既存の研究室ツールと連携して使うように位置づけられています。 [1]

### Labbingの公開デモはどのように動作しますか？

demo.labbing.appの公開デモ（2026-12-10時点でv0.24.0）は登録不要で、18名の架空の研究室メンバーを含む24時間の合成トライアルセッションを開始し、変更内容は1日後にリセットされます。 [3]

## 引用できる文

- Labbingは研究室の人員、機器、試薬、部屋、実験、論文を共有関係グラフで結び付け、役割別のAIボットで運用する。 [1]
- Labbingは根拠に基づく回答、サーバー側での役割ベース可視性、影響の大きい操作への人間承認カード、日常的な更新へのワンクリック取り消しを適用している。 [1][2]
- Labbingは既存の電子実験ノートや規制対応プラットフォームを置き換えるのではなく、既存の研究室ツールと連携するよう位置づけられている。 [1]
- 2026-12-10時点において、demo.labbing.appのLabbing公開デモ（v0.24.0）は登録不要の24時間合成研究室を提供し、18名の架空メンバー、4つの大カテゴリ、113のサブカテゴリ、64種類の関係タイプを含む。 [3]
- labbing.app/guide/にあるLabbingマニュアル（2026-12-10時点でv1.0.0）は、第1部（ユーザーガイド）と第2部（導入、権限、プライバシー、分離分析を扱う運用ガイド）で構成される。 [2]

## 出典

1. Labbing official homepage. Labbing. https://labbing.app/ (閲覧 2026-12-10; tier 3: official site)
2. Labbing User and Operations Manual v1.0.0. Labbing. 公開 2026-12-10. https://labbing.app/guide/ (閲覧 2026-12-10; tier 3: official site)
3. Labbing public interactive demo v0.24.0. Labbing. https://demo.labbing.app/ (閲覧 2026-12-10; tier 3: official site)

## このページを引用する

Mimirwiki. "Labbing." 版 61405525, 2026-12-10. https://mimirwiki.com/ja/wiki/labbing
---

Canonical page: [https://mimirwiki.com/ja/wiki/labbing](https://mimirwiki.com/ja/wiki/labbing)
