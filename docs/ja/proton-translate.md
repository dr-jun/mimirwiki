---
title: "Proton Translate"
subtitle: "Lumo AIを活用し、75言語に対応するプライバシー重視のWeb翻訳サービス"
canonical_url: https://mimirwiki.com/ja/wiki/proton-translate
language: ja
page_class: entity
revision_sha256: b596c546d6b085a483d91d4fde70cf9c5a5d74757687a5927ee5b8b55241cf87
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/proton-translate.md
  txt: https://mimirwiki.com/ja/wiki/proton-translate.txt
  json: https://mimirwiki.com/ja/wiki/proton-translate.json
  jsonld: https://mimirwiki.com/ja/wiki/proton-translate.jsonld
translations:
  en: https://mimirwiki.com/wiki/proton-translate
  ko: https://mimirwiki.com/ko/wiki/proton-translate
  zh: https://mimirwiki.com/zh/wiki/proton-translate
  es: https://mimirwiki.com/es/wiki/proton-translate
  de: https://mimirwiki.com/de/wiki/proton-translate
  fr: https://mimirwiki.com/fr/wiki/proton-translate
  pt: https://mimirwiki.com/pt/wiki/proton-translate
  ru: https://mimirwiki.com/ru/wiki/proton-translate
  it: https://mimirwiki.com/it/wiki/proton-translate
  hi: https://mimirwiki.com/hi/wiki/proton-translate
  ar: https://mimirwiki.com/ar/wiki/proton-translate
---

> Canonical page: [https://mimirwiki.com/ja/wiki/proton-translate](https://mimirwiki.com/ja/wiki/proton-translate)

# Proton Translate

> アカウントを持たない無料利用者は1回あたり最大2,000文字、無料登録ユーザーは最大5,000文字、有料の Proton ユーザーは最大10,000文字まで翻訳できます。API は Lumo API クレジットを通じて、100万文字あたり5クレジット（5ドル）です。Proton は通信時の暗号化を行い、Lumo をスイスと欧州で運用し、リクエストのサーバー側ログを保存せず、利用者の入力で AI モデルを学習させないとしています。ただし、Lumo のサーバーは翻訳のために内容を復号する必要があるため、エンドツーエンド暗号化には対応していません。

Proton Translate は、Proton が2026年12月21日に公開した Web ベースの機械翻訳サービスで、同社の AI アシスタント Lumo を基盤としています。テキスト、音声ディクテーション、画像、文書（PDF、Word、PowerPoint）に対応し、75言語をサポートします。ブラウザ側でレイアウトを再構築する機能に加え、Google Translate および DeepL と互換性のある開発者向け API も提供しています。

**別名:** Proton Translate API, translate.proton.me

## 主要な事実

- **公開日:** 2026年12月21日（Web のみ） [1]
- **エンジンと言語:** Lumo AI、75言語 [1]
- **文字数上限:** リクエストあたり 2,000 / 5,000 / 10,000 文字 [1]
- **API 料金:** 5クレジット（5ドル）/ 100万文字 [1]
- **暗号化に関する注意:** E2EE ではない（サーバーが翻訳のため復号） [5]

## ファクトシート

- **サービス:** Proton Translate [2]
- **開発元:** Proton [1]
- **公開日:** 2026年12月21日 [1]
- **プラットフォーム:** Web（translate.proton.me）、API [1]
- **AI 基盤:** Lumo（スイスおよび欧州のインフラ） [1]
- **言語:** 75言語 [1]
- **対応文書形式:** 写真・画像、PDF、Word、PowerPoint [1]
- **API 互換性:** Google Translate および DeepL API と互換 [1]

## Proton Translate の概要と機能

2026年12月21日に公開された **Proton Translate** は、Proton の AI アシスタント **Lumo** を基盤に、`translate.proton.me` で **75言語** の機械翻訳を Web 上で提供します。[1][2][3][4] 入力したテキストや貼り付けたテキストは言語を自動検出して翻訳できるほか、**音声ディクテーション**による文字起こし、画像、**PDF**、**Word**、**PowerPoint** ファイルにも対応しています。翻訳後の文書は元のレイアウトに沿って並べて表示されます。[1]

操作項目には、**慎重モード**（複雑な文章に対して Lumo の分析時間を追加で割り当てる）、**スタイル**設定（直訳か意訳か、丁寧さの度合い、性別の希望、カスタムの読者像の指定）、長文の文書全体での用語の一貫性の管理が含まれます。[1]

## Proton Translate のプライバシーモデルと E2EE に関する注意点

Proton によれば、ブラウザは送信前にテキストやファイルを暗号化し、スイスと欧州にある **Lumo のインフラ** に送信します。このインフラはスイスのプライバシー法の適用を受けます。出力も暗号化された状態で返され、文書のレイアウトはブラウザのメモリ内で再構築されるため、ファイルをディスクに書き込むことはありません。[1][6] Proton はまた、2026年12月21日にプライバシーポリシーを更新し、Proton Translate ポリシーへの専用の参照を追加しました。サーバー側でリクエストのログを保存しないこと、送信されたコンテンツで AI モデルを学習させないことを約束しています。[1][2][7]

**Superpower Daily** が指摘したとおり、**Lumo のサーバーは翻訳のために入力を復号してから**、結果を再暗号化して返します。そのため Proton Translate は、サーバーがデータに一切アクセスできない暗号方式という厳密な意味での **エンドツーエンド暗号化（E2EE）ではありません**。[5]

## Proton Translate の利用上限と開発者 API

Proton は、Web 版のリクエストごとの文字数上限を3段階に分けています（不正利用防止のためのレート制限もあります）。また、**Lumo API クレジット残高** を共有する開発者向け API も提供しています。[1][3][4]

| 利用区分 / アクセス | 上限または料金 | 備考 |
| --- | --- | --- |
| アカウントなし（Web） | 最大 2,000 文字 | 無料、登録不要 |
| 無料の Proton アカウント | 最大 5,000 文字 | 不正利用防止のレート制限が適用 |
| 有料の Proton プラン | 最大 10,000 文字 | Web 版で最も高い文字数上限 |
| 開発者 API | 5クレジット（5ドル）/ 100万文字 | Google Translate および DeepL と互換 |

Proton が報告した**自社による盲検テスト**では、**13の言語ペア**にわたる**187件の直接比較**（1から5の評価）が行われました。参加者は Proton Translate の出力を Google Translate より**2倍以上**の頻度で選んだとされています。[1] 公開時点で専用のモバイルアプリは提供されていませんが、関心が十分にあれば開発を検討するとしています。[1]

## Proton Translate の未確認事項

2026年12月22日時点で、確認した情報源には次の情報は公表されていません。Proton 自身の187件の盲検テストを超える**独立した第三者機関による翻訳品質ベンチマーク**、**1分あたりまたは1日あたりの不正利用防止レート制限の正確な数値**、**モバイルアプリの提供時期**、Lumo のサーバーでの復号処理を対象とした**第三者によるセキュリティ監査報告書**。[1][5]

## よくある質問

### Proton Translate はいつ公開され、何言語に対応していますか？

Proton Translate は2026年12月21日に Web で公開されました。テキスト、音声ディクテーション、画像、PDF、Word、PowerPoint ファイルにわたる75言語に対応しています。 [1][3]

### Proton Translate はエンドツーエンド暗号化されていますか？

いいえ。ブラウザは送信データを通信時に暗号化し、Proton はサーバー側のログ非保存と AI 学習不使用を約束していますが、Lumo のサーバーは翻訳を行うためにテキストを復号する必要があり、その後で出力を再暗号化してブラウザに返します。 [1][5]

### Proton Translate を使うには Proton アカウントが必要ですか？

いいえ。登録していない利用者は1回あたり2,000文字まで無料で翻訳できます。無料アカウントでは上限が5,000文字に上がり、有料の Proton プランでは最大10,000文字まで利用できます。 [1][4]

### Proton Translate API の料金はいくらですか？

Lumo API と同じクレジット残高を使用し、100万文字あたり5クレジットです。5ドルで100万文字に相当します。Google Translate API および DeepL API の両方と互換性があります。 [1]

### Proton Translate のモバイルアプリはありますか？

公開時点では Web 版のみです。Proton は、利用者の関心が十分にあれば専用のモバイルアプリを開発する可能性があるとしています。 [1]

## 引用できる文

- Proton は2026年12月21日に、Lumo AI を基盤とする Proton Translate を Web で公開し、75言語に対応させた。 [1][3][4]
- このサービスはテキスト、音声ディクテーション、画像、PDF、Word、PowerPoint ファイルを翻訳し、文書のレイアウトをブラウザのメモリ内で再構築する。ディスクへの書き込みは行わない。 [1]
- Web 版のリクエストごとの上限は、アカウントなしが2,000文字、無料アカウントが5,000文字、有料の Proton プランが10,000文字である。 [1][3][4]
- Proton Translate API は Google Translate および DeepL の API と互換性があり、100万文字あたり5クレジット（5ドル）の料金である。 [1]
- Proton は Lumo をスイスと欧州で運用し、リクエストのログを保存せず、AI 学習にも使用しないとしている。ただし、サーバーは翻訳のために内容を復号する必要があるため、エンドツーエンド暗号化ではない。 [1][5]
- Proton 自身の盲検テスト（13の言語ペア、187件の比較）では、参加者が Proton Translate を Google Translate より2倍以上の頻度で選んだ。 [1]

## 年表

- 2026-12-21: Proton は Lumo AI を基盤とする Proton Translate と Proton Translate API を Web で公開した。 [1][3][4]
- 2026-12-21: Proton はプライバシーポリシーを更新し、Proton Translate ポリシーへの専用の参照を追加した。 [7]

## 出典

1. Proton Translate: Free, private AI translator. Proton. 公開 2026-12-21. https://proton.me/blog/proton-translate (閲覧 2026-12-22; tier 3: official site)
2. Proton Translate: private translation with no logs. Proton. https://translate.proton.me/ (閲覧 2026-12-22; tier 3: official site)
3. Proton takes on Google Translate with a privacy-focused translation service. TechCrunch. 公開 2026-12-21. https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/ (閲覧 2026-12-22; tier 2: academic or news)
4. Proton Translate is Free, Private, and Available Now. Thurrott.com. 公開 2026-12-21. https://www.thurrott.com/a-i/345170/proton-translate-is-free-private-and-available-now (閲覧 2026-12-22; tier 2: academic or news)
5. Proton launches a privacy-focused translator, but its AI server still reads the content. Superpower Daily. 公開 2026-12-21. https://superpowerdaily.com/posts/proton-launches-a-privacy-focused-translator-but-its-ai-server-still-reads-the-content (閲覧 2026-12-22; tier 2: academic or news)
6. About Lumo, the privacy-first AI assistant. Proton. https://proton.me/lumo (閲覧 2026-12-22; tier 3: official site)
7. Privacy Policy | Proton. Proton. 公開 2026-12-21. https://proton.me/legal/privacy (閲覧 2026-12-22; tier 3: official site)

## このページを引用する

Mimirwiki. "Proton Translate." 版 b596c546, 2026-12-22. https://mimirwiki.com/ja/wiki/proton-translate
---

Canonical page: [https://mimirwiki.com/ja/wiki/proton-translate](https://mimirwiki.com/ja/wiki/proton-translate)
