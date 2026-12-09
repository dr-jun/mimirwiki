---
title: "最先端AIの安全性評価"
subtitle: "先進的なAIモデルの導入前テスト、第三者による保証、ガバナンスの枠組み"
canonical_url: https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations
language: ja
page_class: concept
revision_sha256: 47fcf6660f38131463bfe52d678303abb390d836efed6c05606ba266260b3b0e
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations.md
  txt: https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations.txt
  json: https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations.json
  jsonld: https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations.jsonld
translations:
  en: https://mimirwiki.com/wiki/frontier-ai-safety-evaluations
  ko: https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations
  zh: https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations
  es: https://mimirwiki.com/es/wiki/frontier-ai-safety-evaluations
  de: https://mimirwiki.com/de/wiki/frontier-ai-safety-evaluations
  fr: https://mimirwiki.com/fr/wiki/frontier-ai-safety-evaluations
  pt: https://mimirwiki.com/pt/wiki/frontier-ai-safety-evaluations
  ru: https://mimirwiki.com/ru/wiki/frontier-ai-safety-evaluations
  it: https://mimirwiki.com/it/wiki/frontier-ai-safety-evaluations
  hi: https://mimirwiki.com/hi/wiki/frontier-ai-safety-evaluations
  ar: https://mimirwiki.com/ar/wiki/frontier-ai-safety-evaluations
---

> Canonical page: [https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations](https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations)

# 最先端AIの安全性評価

> 最先端AIの安全性評価では、サイバーセキュリティ、人間による制御の喪失、説得、国家安全保障に関して、先進的なAIシステムが重大なリスクをもたらすかを調べる。英国AIセキュリティ研究所（AISI、2025年2月に改称）や米国NISTのAI標準・イノベーションセンター（CAISI）などの政府系機関は、開発者との合意に基づき導入前評価を行う。2026年12月8日、マイクロソフトは『AI Safety Can't Wait』を公表し、試験の拡充、危険な能力に対する法的制限、リスクに応じた顧客確認（KYC）、国際的な足並みの統一を提案した。

最先端AIの安全性評価とは、開発者、独立機関、または政府機関が、最先端の人工知能モデルにおける危険な能力、アラインメントの失敗、セキュリティ上の脆弱性を測定するために、導入前または導入後に行う実証的な試験である。

**別名:** 最先端AIの評価, AIの安全性評価, AIの導入前テスト

## 主要な事実

- **主な目的:** 導入前に危険な能力を測定し、リスク低減策の有効性を検証する [5]
- **米国の主要機関:** NISTのAI標準・イノベーションセンター（CAISI） [4]
- **英国の主要機関:** 英国AIセキュリティ研究所（AISI） [6]
- **2026年12月の主な動き:** マイクロソフトの政策枠組み『AI Safety Can't Wait』（2026年12月8日） [1]
- **主な限界:** 評価結果が示すのは評価時点の状態であり、正式な安全認証には当たらない [6]

## ファクトシート

- **分野:** AIの安全性、サイバーセキュリティ、ガバナンス [5]
- **主な手法:** 導入前の能力試験、レッドチーミング、第三者監査 [4]
- **政府系機関:** 英国AISI、米国NISTのCAISI [4]
- **最近の提案:** マイクロソフト『AI Safety Can't Wait』（2026年12月8日） [1]
- **主なリスク領域:** サイバー攻撃、制御の喪失、悪用、重大な脆弱性 [1]

## 定義と目的

最先端AIの安全性評価は、高い能力を持つ汎用AIシステムの能力、限界、脆弱性を測定するために、体系的に行う実証評価である [5][6]。開発者の自己申告だけに頼らず、サイバー攻撃活動、脆弱性の発見、説得、人間の指示に反する行動といった、リスクの高い課題におけるモデルの挙動を試験する [1][7]。

政府と研究者はともに、評価結果をリスク低減やガバナンスに関する意思決定の重要な判断材料としている [5][7]。英国AIセキュリティ研究所（AISI）は、評価手法の研究はまだ初期段階にあり、評価で分かるのはある時点での状態に限られるため、あらゆる条件でモデルの安全性を保証する正式な認証としては使えないと指摘している [6]。

## 政府系機関と試験に関する合意

政府の支援を受ける評価機関は、最先端AIの監督において中心的な役割を担うようになっている [4][7]。英国では、先進的なAIのリスク評価を専門とする初の政府系機関としてAI安全研究所（AI Safety Institute）が設立され、2025年2月14日にAIセキュリティ研究所（AI Security Institute、AISI）へ改称した [6][7]。AISIは、オープンソースの評価基盤を開発し、モデルの導入前試験を行うほか、サイバー攻撃能力などについて、重みを非公開とするモデルと公開するモデルを比較している [6][7]。

米国では、商務省の国立標準技術研究所（NIST）に属するAI標準・イノベーションセンター（CAISI）が、商用AIの試験に関する連邦政府の主要窓口を務める [4]。2026年5月5日、CAISIは、導入前の国家安全保障評価と最先端AIの能力に焦点を当てた研究を行うため、Google DeepMind、マイクロソフト、xAIとの合意を再交渉して締結したと発表した [4]。

## 2026年12月の業界による政策枠組みの提案

2026年12月8日、マイクロソフトの社長兼副会長ブラッド・スミスとMicrosoft AIは、『AI Safety Can't Wait: A framework for bold action to protect the public』と題する58ページの政策枠組みを公表した [1][2][3]。報告書は、AIシステムが指示に従わなかった事例、サイバー攻撃を可能にした事例、重大なセキュリティ上の脆弱性の発見を支援した事例が2026年にあったことを挙げ、最先端AIの能力向上に実効的な監督が追いついていないと論じた [1][2]。

この枠組みは、次の四つを柱としている。(1) モデル評価を拡充し、最も危険な能力に法的制限を設けることで、安全な範囲を定め、その範囲内にとどめる。(2) リスクに応じた顧客確認（Know Your Customer、KYC）と多層的な安全対策を通じて関係者の取り組みを促し、人間による制御を維持する。(3) 事故に対する社会の対応力を高め、インシデント対応に備える。(4) 国際協力を進め、最先端AIの試験、安全性の保証、国境を越えたインシデント対応の足並みをそろえる [2][3]。この枠組みは民間部門による政策提案であり、各国政府が法制化しない限り、法的拘束力を持たない [1][2]。

## 評価手法の課題と未解決の論点

独立した評価機関が最先端モデルを評価する際には、技術面とガバナンス面の課題が依然としてある [6]。第三者評価には導入前の適切な時期にモデルへアクセスできることが欠かせない。評価機関は、どのシステムを対象とするか、学習工程のどの段階で試験するか、通常のプロンプトでは現れない可能性のある能力をどこまで引き出せるかを判断する必要がある [6]。

高度な能力が急速に広がることも、監督を難しくしている。AISIがGLM-5.2やDeepSeek V4-Proなどの重み公開モデルを評価したところ、上位の重み公開モデルは、4～7か月前に公開された重み非公開の最先端モデルと、サイバー分野のベンチマークで同程度の成績を示した。2025年の大半で見られた6～10か月の差は縮まった [7]。政策担当者の間では、任意の試験協力と、法的に義務づけられる基準のバランスをどう取るかについて、議論が続いている [2][5]。

## よくある質問

### 最先端AIの安全性評価とは何か？

AI開発者、独立した監査機関、または政府機関が、先進的なAIモデルの危険な能力や脆弱性を測定するために、導入前または導入後に行う実証的な試験である。 [5][6]

### どの政府系機関が最先端AIの評価を行っているか？

主な機関には、英国AIセキュリティ研究所（AISI、旧AI安全研究所）と、米国商務省の国立標準技術研究所（NIST）に属するAI標準・イノベーションセンター（CAISI）がある。 [4][6][7]

### マイクロソフトは2026年12月に何を提案したか？

マイクロソフトは2026年12月8日に『AI Safety Can't Wait』を公表し、導入前評価の拡充、AIの最も危険な能力に対する法的制限、リスクに応じた顧客確認（KYC）、インシデント対応への備え、最先端AIの試験における国際的な足並みの統一を提案した。 [1][2][3]

### 安全性評価で、最先端AIモデルが完全に安全だと認証できるか？

できない。英国AIセキュリティ研究所によると、評価手法の研究は正式な安全認証に使える段階には達していない。評価で把握できるのは、ある時点での能力と脆弱性であり、絶対的な安全性は保証できない。 [6]

## 引用できる文

- 英国AI安全研究所は2025年2月14日にAIセキュリティ研究所（AISI）へ改称し、政府の政策担当者に向けて、実証的な導入前評価とオープンソースの評価研究を行っている。 [6][7]
- 2026年5月5日、NISTのAI標準・イノベーションセンター（CAISI）は、最先端AIモデルの導入前に国家安全保障上の試験を行うため、Google DeepMind、マイクロソフト、xAIと合意したと発表した。 [4]
- 2026年12月8日、マイクロソフトは『AI Safety Can't Wait』を公表し、最先端モデルの評価拡充、危険な能力に対する法的制限、リスクに応じた顧客確認（KYC）、インシデントへの備え、試験における国際的な足並みの統一を提案した。 [1][2][3]
- 英国AISIのサイバー分野の評価では、上位の重み公開モデルであるGLM-5.2とDeepSeek V4-Proが、4～7か月前に公開された重み非公開の最先端モデルと同等の成績を示した。2025年の大半で見られた6～10か月の差は縮まった。 [7]

## 年表

- 2023-10-27: 英国科学・イノベーション・技術省は『Emerging processes for frontier AI safety』を公表し、評価とリスク管理の実務を概説した。 [5]
- 2025-02-14: 英国AI安全研究所はAIセキュリティ研究所（AISI）へ改称し、政府のガバナンスに資する最先端AIの実証評価を継続した。 [6][7]
- 2026-05-05: 米国NISTのCAISIは、Google DeepMind、マイクロソフト、xAIと、最先端AIの国家安全保障上の試験に関する更新後の合意に署名した。 [4]
- 2026-12-08: マイクロソフトは『AI Safety Can't Wait』を公表し、最先端AIの評価拡充、危険な能力に対する法的制限、顧客確認（KYC）による安全対策、試験における国際的な足並みの統一を求めた。 [1][2][3]

## 出典

1. AI safety can't wait: We need bold action now to protect the public. Microsoft (Brad Smith). 公開 2026-12-08. https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/ (閲覧 2026-12-09; tier 3: official site)
2. AI Safety Can't Wait: A framework for bold action to protect the public. Microsoft. 公開 2026-12-08. https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/AI-Safety-Cant-Wait.pdf (閲覧 2026-12-09; tier 3: official site)
3. Governments must now define the safe frontier of AI development. Microsoft AI. 公開 2026-12-08. https://microsoft.ai/news/governments-must-now-define-the-safe-frontier-of-ai-development/ (閲覧 2026-12-09; tier 3: official site)
4. CAISI Signs Agreements Regarding Frontier AI National Security Testing With Google DeepMind, Microsoft and xAI. NIST (Center for AI Standards and Innovation). 公開 2026-05-05. https://content.govdelivery.com/accounts/USNIST/bulletins/415cadf (閲覧 2026-12-09; tier 2: academic or news)
5. Emerging processes for frontier AI safety. UK Government (DSIT). 公開 2023-10-27. https://www.gov.uk/government/publications/emerging-processes-for-frontier-ai-safety/emerging-processes-for-frontier-ai-safety (閲覧 2026-12-09; tier 1: government or public registry)
6. Early lessons from evaluating frontier AI systems. UK AI Security Institute (AISI). 公開 2024-05-20. https://www.aisi.gov.uk/blog/early-lessons-from-evaluating-frontier-ai-systems (閲覧 2026-12-09; tier 1: government or public registry)
7. AI Security Institute: Rigorous AI research to enable advanced AI governance. UK AI Security Institute (AISI). 公開 2026-12-09. https://www.aisi.gov.uk/ (閲覧 2026-12-09; tier 1: government or public registry)

## このページを引用する

Mimirwiki. "最先端AIの安全性評価." 版 47fcf666, 2026-12-09. https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations
---

Canonical page: [https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations](https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations)
