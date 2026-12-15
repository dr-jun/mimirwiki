---
title: "垂直積層3D DRAM"
subtitle: "単一シリコンチップ内部でメモリセルを垂直方向に多層積層する次世代DRAMアーキテクチャ"
canonical_url: https://mimirwiki.com/ja/wiki/vertical-3d-dram
language: ja
page_class: concept
revision_sha256: 036a35d9310a7444d2f12482bff442a3f747b395274d0cbc78b4b4bb37626a80
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/vertical-3d-dram.md
  txt: https://mimirwiki.com/ja/wiki/vertical-3d-dram.txt
  json: https://mimirwiki.com/ja/wiki/vertical-3d-dram.json
  jsonld: https://mimirwiki.com/ja/wiki/vertical-3d-dram.jsonld
translations:
  en: https://mimirwiki.com/wiki/vertical-3d-dram
  ko: https://mimirwiki.com/ko/wiki/vertical-3d-dram
  zh: https://mimirwiki.com/zh/wiki/vertical-3d-dram
  es: https://mimirwiki.com/es/wiki/vertical-3d-dram
  de: https://mimirwiki.com/de/wiki/vertical-3d-dram
  fr: https://mimirwiki.com/fr/wiki/vertical-3d-dram
  pt: https://mimirwiki.com/pt/wiki/vertical-3d-dram
  ru: https://mimirwiki.com/ru/wiki/vertical-3d-dram
  it: https://mimirwiki.com/it/wiki/vertical-3d-dram
  hi: https://mimirwiki.com/hi/wiki/vertical-3d-dram
  ar: https://mimirwiki.com/ar/wiki/vertical-3d-dram
---

> Canonical page: [https://mimirwiki.com/ja/wiki/vertical-3d-dram](https://mimirwiki.com/ja/wiki/vertical-3d-dram)

# 垂直積層3D DRAM

> サンフランシスコで開催された第72回IEEE国際電子デバイス会議（IEDM 2026）において、Samsung Electronicsは2026年12月15日のセッション11で16層垂直積層3D DRAM試作品を公開する発表を予定した。同じ次世代DRAMセッションではSK hynixが別個のキャパシタレス4F2 DRAM試作品を発表し、AIメモリ向けに平面DRAMのスケーリング限界を克服する競合アーキテクチャの方向性が示された。

垂直積層3D DRAM（Vertical 3D DRAM）は、10nm未満の平面微細化が物理的限界に近づく中、単位面積あたりの容量を高めるために前工程のウェハ製造段階でシリコンウェハ上に直接メモリセルを垂直方向へ多層積層するダイナミックランダムアクセスメモリ（DRAM）構造である。完成した別個のDRAMダイをパッケージング工程で積層する広帯域幅メモリ（HBM）とは異なる。

**別名:** Vertical 3D DRAM, 3D DRAM, 垂直3D DRAM

## 主要な事実

- **基本概念:** ウェハ上でDRAMメモリセルを垂直に積層 [3]
- **HBMとの違い:** ウェハ段階でのセル積層 vs. パッケージングでのダイ積層 [3]
- **IEDM 2026の節目:** Samsung 16層3D DRAM論文（2026年12月15日） (時点 2026-12-15) [1]
- **競合アプローチ:** SK hynix キャパシタレス4F2 DRAM（同一セッション） (時点 2026-12-15) [3]
- **成熟段階:** 研究試作段階（量産品ではない） (時点 2026-12-15) [3]

## ファクトシート

- **概念:** 垂直積層3D DRAM（Vertical 3D DRAM） [3]
- **分野:** 半導体メモリアーキテクチャ [1]
- **製造段階:** 前工程ウェハでのセル積層（1ダイ内部） [3]
- **主要学会:** 第72回IEEE IEDM 2026（サンフランシスコ、12月12〜16日） [1]
- **Samsung発表:** 16層垂直積層3D DRAM（セッション11） [1]
- **HBMとの対比:** HBMはパッケージング段階で完成済みダイを積層 [3]
- **商用化状況:** 研究開発・試作段階（量産時期は未定） [3]

## Vertical 3D DRAMのセル積層とHBMのダイ積層の違い

従来の平面DRAMは単一の平坦な層上でトランジスタとキャパシタを微細化してきたが、AIワークロードによりメモリボトルネックが深刻化する中、10ナノメートル未満で物理的限界に直面している（IEDM 2026のアブストラクトでNVIDIAの研究者は、LLMのデコード時の電力の約91%が演算ではなくデータ移動に費やされると指摘している）。[3][4]

垂直積層3D DRAMは、平面寸法の縮小だけに頼るのではなく、ウェハ製造工程において単一チップ内部でメモリセルを垂直方向に複数階層へ積層することで密度の限界に対処する。[2][3] これは後工程のパッケージング段階で複数の完成済みDRAMチップを積み重ねる広帯域幅メモリ（HBM）とは構造的に異なるものであり、Vertical 3D DRAMのダイは将来的にHBM積層と組み合わせてパッケージあたりの容量を拡大する可能性もある。[3]

## IEDM 2026におけるSamsungの16層3D DRAMと次世代DRAMの競合アプローチ

第72回IEEE国際電子デバイス会議（IEDM 2026、12月12〜16日、サンフランシスコ開催）のセッション11において、Samsung Electronicsは2026年12月15日に16層垂直積層3D DRAMの試作品を発表した。[1][2][3] 同プログラムではSK hynixが別個の次世代設計を発表し、IEDM 2026の全体基調講演で統合AIメモリプラットフォームを強調した。[3][6]

| アーキテクチャ（IEDM 2026の文脈） | 構造的アプローチ | 報告された状況・特徴 | 出典 |
| --- | --- | --- | --- |
| Samsung Vertical 3D DRAM | ウェハ製造時に単一ダイ内でメモリセルを16層に垂直積層 | 2026年12月15日のセッション11における研究発表 | [1][2][3] |
| SK hynix キャパシタレス4F2 DRAM | 1T1Cセルからキャパシタを除去しトランジスタボディに電荷を保持（6F2比でセル面積約1/3縮小、85 Cで170秒保持） | セッション11における別個の研究試作品 | [3] |
| 周辺回路およびプラットフォーム研究 | SamsungとSK hynixは周辺回路の革新や統合AIメモリプラットフォームも研究 | セルスケーリングと並行する補完的R&D | [5][6] |

## IEDMの研究試作品と商用DRAMの区別

IEEE IEDMで発表される半導体デバイス論文は、出荷中の商用メモリ製品ではなく、実験的なセル構造と製造上の実現可能性を実証するものである。[1][3][4] 業界報道では、Vertical 3D DRAMとキャパシタレス4F2 DRAMが純粋な平面微細化からの構造的転換を示す一方、商用採用は製造コスト、工程の複雑さ、およびウェハ歩留まりに左右されると指摘されている。[3][5]

## Vertical 3D DRAMの報道範囲と未確認事項

本記事は、IEEE IEDM 2026の技術プログラム、SK hynixのIEDM全体基調講演リリース、および2026年12月14日〜15日の韓国半導体業界報道に基づくものである。[1][2][3][4][5][6]

2026年12月15日時点で、Vertical 3D DRAMの製造歩留まり、商用動作条件下での長期的なセル耐久性およびデータ保持特性、量産スケジュール、ならびに完成品の帯域幅や消費電力のベンチマークは確認されていない。[2][3]

## よくある質問

### Vertical 3D DRAMは広帯域幅メモリ（HBM）とどう違いますか？

HBMはパッケージング工程で複数の完成済みDRAMチップを積層するのに対し、Vertical 3D DRAMはウェハ製造工程で単一チップ内部のメモリセルを垂直方向に多層積層します。 [3]

### Samsung Electronicsは2026年12月15日のIEDM 2026で何を発表しましたか？

IEEE IEDM 2026の技術プログラムおよび韓国の報道によると、Samsung Electronicsはセッション11で16層垂直積層3D DRAMの研究試作品を発表しました。 [1][2][3]

### IEDM 2026におけるSK hynixのDRAM論文はSamsungの3D DRAMとどう異なりますか？

16層の垂直セル積層ではなく、SK hynixは従来のキャパシタを排除してトランジスタボディにデータを蓄え、6F2と比べてセル面積を約3分の1縮小する別個のキャパシタレス4F2 DRAM試作品を発表しました。 [3]

### 16層Vertical 3D DRAMは商用量産の準備が整っていますか？

いいえ。IEDM 2026での発表は研究試作品であり、製造歩留まり、長期耐久性、量産時期、商用製品の性能は未確認のままです。 [2][3]

## 引用できる文

- Vertical 3D DRAMはウェハ製造工程で単一チップ内部のメモリセルを複数層に垂直積層する構造であり、別個のダイをパッケージング段階で積層するHBMとは異なる。 [2][3]
- 2026年12月15日、IEEE IEDM 2026（セッション11）において、Samsung Electronicsは16層垂直積層3D DRAMの研究試作品を発表した。 [1][2][3]
- 同じIEDM 2026のセッションで、SK hynixは6F2より約3分の1小さいセル面積で85 Cにおいて170秒のデータ保持を達成した別個のキャパシタレス4F2 DRAM試作品を発表した。 [3]
- Samsungの16層3D DRAMおよびSK hynixのキャパシタレス4F2 DRAMはともに研究試作品であり、量産歩留まりとスケジュールはまだ確定していない。 [2][3]

## 年表

- 2026-12-12: 第72回IEEE国際電子デバイス会議（IEDM 2026）がサンフランシスコで開幕し、約280件の論文発表とともに12月16日まで開催される。 [1][3][4]
- 2026-12-15: Samsung ElectronicsがIEDM 2026セッション11で16層垂直積層3D DRAM試作品を、SK hynixのキャパシタレス4F2 DRAM論文と並んで発表する。 [1][2][3]

## 出典

1. IEDM 2026 Technical Program. IEEE International Electron Devices Meeting. 公開 2026-11-30. https://ieee-iedm.org/wp-content/uploads/2026/11/2026_IEDM_Program_v3.pdf (閲覧 2026-12-15; tier 2: academic or news)
2. 평면에서 수직으로 … 삼성 '3D D램' 기술 공개. Maeil Business Newspaper. 公開 2026-12-15. https://www.mk.co.kr/news/business/12234871 (閲覧 2026-12-15; tier 2: academic or news)
3. 삼성 '수직 적층' vs SK '무(無)커패시터'…IEDM 2026서 미래 D램 표준 진검승부. Electronic Times. 公開 2026-12-14. https://www.etnews.com/20261214000360 (閲覧 2026-12-15; tier 2: academic or news)
4. IEDM 2026 개막: 소자가 아니라 시스템이 첫날의 메시지였다. VLSI.kr. 公開 2026-12-14. https://www.vlsi.kr/ko/iedm-2026-opening-flash-ko/ (閲覧 2026-12-15; tier 2: academic or news)
5. “D램 미세화 한계 넘자”…삼성·SK, ‘주변회로’서 AI 메모리 해법 찾는다. Herald Business. 公開 2026-12-15. https://mbiz.heraldcorp.com/article/10970311 (閲覧 2026-12-15; tier 2: academic or news)
6. 'Memory performance is AI performance': SK hynix presents vision for integrated AI memory platform in IEDM 2026 plenary keynote. SK hynix Newsroom. https://news.skhynix.com/en/keynote-speech-in-iedm-2026/ (閲覧 2026-12-15; tier 3: official site)

## このページを引用する

Mimirwiki. "垂直積層3D DRAM." 版 036a35d9, 2026-12-15. https://mimirwiki.com/ja/wiki/vertical-3d-dram
---

Canonical page: [https://mimirwiki.com/ja/wiki/vertical-3d-dram](https://mimirwiki.com/ja/wiki/vertical-3d-dram)
