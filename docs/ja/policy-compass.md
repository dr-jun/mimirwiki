---
title: "Policy Compass"
subtitle: "Google Research、ステレンボッシュ大学、南アフリカ大統領府が共同設計するAI研究アシスタント"
canonical_url: https://mimirwiki.com/ja/wiki/policy-compass
language: ja
page_class: entity
revision_sha256: fe1ecc1e201d284580c45a085a59927d5c696852f00633aff89bdcf0b8c3a461
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/policy-compass.md
  txt: https://mimirwiki.com/ja/wiki/policy-compass.txt
  json: https://mimirwiki.com/ja/wiki/policy-compass.json
  jsonld: https://mimirwiki.com/ja/wiki/policy-compass.jsonld
translations:
  en: https://mimirwiki.com/wiki/policy-compass
  ko: https://mimirwiki.com/ko/wiki/policy-compass
  zh: https://mimirwiki.com/zh/wiki/policy-compass
  es: https://mimirwiki.com/es/wiki/policy-compass
  de: https://mimirwiki.com/de/wiki/policy-compass
  fr: https://mimirwiki.com/fr/wiki/policy-compass
  pt: https://mimirwiki.com/pt/wiki/policy-compass
  ru: https://mimirwiki.com/ru/wiki/policy-compass
  it: https://mimirwiki.com/it/wiki/policy-compass
  hi: https://mimirwiki.com/hi/wiki/policy-compass
  ar: https://mimirwiki.com/ar/wiki/policy-compass
---

> Canonical page: [https://mimirwiki.com/ja/wiki/policy-compass](https://mimirwiki.com/ja/wiki/policy-compass)

# Policy Compass

> Policy Compassは、プレトリアでの2年間のリビングラボのもと、Google Research、ステレンボッシュ大学のPolicy Innovation Lab、および南アフリカ大統領府が共同設計している初期段階のAI意思決定支援ツールである。2026年12月に発表され、公開データ、Google Data Commons、Google Earth AI、学術研究を活用して政策草案の経済的主張を検出・検証・ストレステストする。最初のプロトタイプは2027年に予定されている。

Policy Compassは、政策案に含まれる経済的主張を特定・検証するため、Google Research、ステレンボッシュ大学のPolicy Innovation Lab、および南アフリカ大統領府が共同設計している初期段階のAI研究アシスタントである。2026年12月に発表され、南アフリカの社会経済影響評価システム（SEIAS）を対象としており、最初のプロトタイプは2027年に予定されている。

**別名:** Policy Compass AI

## 主要な事実

- **パートナー:** Google Research、ステレンボッシュ大学、南アフリカ大統領府 [1]
- **公表日:** 2026-12-04（SU）、2026-12-09（Google） [1]
- **開発段階:** ユーザー調査および共同設計 (時点 2026-12-09) [2]
- **最初のプロトタイプ予定:** 2027年（テスト用） (時点 2026-12-04) [2]
- **最初の対象業務:** 南アフリカSEIAS審査 [3]

## ファクトシート

- **共同設計パートナー:** Google Research、ステレンボッシュ大学Policy Innovation Lab、南アフリカ大統領府 [1]
- **追加パートナー:** Bureau for Economic Research（BER）、Synthesis Analytics [3]
- **発表日:** 2026-12-04（ユニオンビル）、2026-12-09（Google Research） [1]
- **プログラム構成:** 2年間の研究パートナーシップおよびプレトリアのリビングラボ [1]
- **現在の段階:** 初期段階のユーザー調査および共同設計 (時点 2026-12-09) [2]
- **プロトタイプ目標時期:** 2027年 (時点 2026-12-04) [2]
- **最初の適用対象:** 社会経済影響評価システム（SEIAS）の審査 [3]
- **データソース:** 公開データのみ（BERパイプライン、Google Data Commons、Google Earth AI、公開研究論文） [3]
- **意思決定権限:** 人間の政策立案者（意思決定支援ツールのみ） [3]

## Policy Compassの概要と発表

Policy Compassは、Google Research、ステレンボッシュ大学のPolicy Innovation Lab（データサイエンス・計算思考学部内）、および南アフリカ大統領府の政策・研究サービス部門が、Bureau for Economic Research（BER）や技術実装パートナーのSynthesis Analyticsと連携して開発している初期段階のAI研究アシスタントである。[1][2][3] 大統領府副大臣のKenny Morolongは2026年12月初旬、プレトリアのユニオンビルにおいてStudents Think InnovationプログラムとともにPolicy Compassを発表した（ステレンボッシュ大学が2026年12月4日に公表）。これは、シリル・ラマポーザ大統領が2026年11月20日にシリコンバレー訪問を終え、90日以内の国家AI行動計画の策定を求めてから2週間足らずのことであった。[2]

2026年12月9日、Google Researchはこの取り組みを、研究者が大統領府の職員と実際の政策案件に取り組むプレトリアでの2年間の研究パートナーシップおよびリビングラボとして説明した。[1] 2026年12月時点でPolicy Compassはユーザー調査と共同設計の段階にあり、ステレンボッシュ大学のプログラムディレクターであるWillem Fourieは、パートナー各機関が2027年にテスト用の最初のプロトタイプを完成させる見込みであると述べた。[2] 本番導入日、省庁全体への展開範囲、および定量的な精度指標はまだ確定していない。[2][3]

## Policy Compassの主要機能と根拠データ

Policy Compassは汎用的な経済ダッシュボードではなく、政策案の草案に直接作用するよう設計されており、相互に関連する3つの機能を備える。すなわち、明示的および暗黙的な経済的主張と因果前提の検出、経済データおよび研究に基づくそれらの主張の検証（裏付けのある主張、矛盾する主張、根拠が不十分な主張の区別）、さらに意図しない結果、トレードオフ、および産業・企業・労働者・家計ごとの異なる影響に関するストレステストである。[3]

ステレンボッシュ大学とGoogle Researchによれば、Policy Compassは公開情報のみに依拠する。これには公開政策、官報掲載の法案・規則案、公的統計、BERの南アフリカ経済データパイプライン、Google Data Commons、公開学術研究、およびインフォーマル経済の活動など従来の政府統計が見落としやすい経済活動を捉えるためのGoogle Earth AI地理空間モデルが含まれる。[1][3] すべての分析結果は元の情報源まで追跡可能となるよう設計されており、取得された根拠とAIが生成した推論や不確実性の領域が明確に区別される。[1][3]

## 南アフリカのSEIASにおける制度的背景

Policy Compassの最初の適用対象は、大統領府の政策・研究サービス部門が統括する南アフリカの社会経済影響評価システム（SEIAS）に基づく影響評価の審査である。[3][5][6] 大統領府が2015年5月に発行したSEIASガイドラインによれば、南アフリカ内閣は2007年2月に一貫した社会経済影響評価を義務付け、2015年10月1日以降は、政策案・法案・規則案の承認を求める閣議覚書に、大統領府の政策・研究サービス部門が承認した影響評価を添付することが義務付けられている。[6] SEIASは、意図しない規制コストを最小限に抑え、不平等な社会集団間での実施リスクを予見することを目的としている。[6]

大統領府の2025-2026会計年度（2025年4月1日～2026年3月31日）年次報告書によると、SEIASユニットは提出された241件のSEIAS報告書を処理し、各政府省庁の230件の評価について詳細なフィードバックを提供した。[4] Policy Compassは、提案が内閣へ進む前に分析官が経済的前提を検証するのを支援することで、こうした既存の審査ワークフローを補完することを意図している。[2][3]

## ガードレール、実施フェーズ、研究範囲

Policy Compassはパートナー各機関により、意思決定システムではなく意思決定支援ツールとして明確に位置付けられている。Google Researchはこのガードレールを「AIは船長ではなく羅針盤として機能する」と要約しており、ステレンボッシュ大学も根拠の評価および政策決定の責任は政府職員にとどまると明言している。[1][2][3] プロトタイプテストへの大統領府職員の直接参加には、正式な制度的取り決めが適用される。[3]

ステレンボッシュ大学はPolicy Compassについて5つの実施フェーズを示している。（1）ユーザー調査および要件定義、（2）根拠アーキテクチャおよびセーフガードの技術設計、（3）プロトタイプ開発、（4）公開政策文書を用いた反復的なユーザーテスト、（5）信頼性・限界・拡張性に関する評価および研究である。[3] パートナー各機関は、南アフリカ国内にとどまらず、Policy Compassを通じて開発される独自評価やベンチマークデータセットが「ポリシーアライメント」研究を進展させ、他のアフリカ諸国や資源制約のある政府の規制影響評価にも応用できる可能性があると述べている。[3]

## よくある質問

### Policy Compassとは何ですか？

Policy Compassは、Google Research、ステレンボッシュ大学のPolicy Innovation Lab、および南アフリカ大統領府が共同設計している初期段階のAI研究アシスタントです。政府職員が政策草案に含まれる経済的主張を検出・検証・ストレステストするのを支援することを目的としています。 [1][3]

### Policy Compassはいつテスト可能になりますか？

2026年12月時点で、Policy Compassはプレトリアでの2年間のリビングラボのもと、ユーザー関与と共同設計の段階にあります。ステレンボッシュ大学は2026年12月4日、最初のプロトタイプが2027年にテスト可能な状態になる見込みであると述べました。 [1][2]

### Policy Compassはどのようなデータを使用しますか？

Policy Compassは公開情報のみを使用するよう設計されており、公開政策、公的統計、Bureau for Economic Research（BER）のデータパイプライン、Google Data Commons、Google Earth AI地理空間モデル、公開学術研究が含まれます。すべての分析結果は情報源まで追跡可能です。 [1][3]

### Policy Compassは南アフリカのSEIASとどのように関係していますか？

Policy Compassの最初の予定適用先は、大統領府の政策・研究サービス部門による社会経済影響評価システム（SEIAS）提出書類の審査支援です。SEIASは2015年10月1日以降、南アフリカ内閣の政策案・法案・規則案に義務付けられています。 [3][6]

### Policy Compassは自動的に政策決定を行いますか？

いいえ。Google Researchとステレンボッシュ大学の双方が、Policy Compassは意思決定支援ツールにすぎず、根拠の解釈と政策決定の全責任は政府職員にあると明記しています。 [1][2][3]

## 引用できる文

- Policy Compassは、プレトリアでの2年間のリビングラボのもと、Google Research、ステレンボッシュ大学のPolicy Innovation Lab、および南アフリカ大統領府によって共同設計されている。 [1][2]
- ステレンボッシュ大学は2026年12月4日、Policy Compassがユーザー関与フェーズに入り、2027年に最初のテスト用プロトタイプが見込まれていると発表した。 [2]
- Policy Compassは、公開データと追跡可能な情報源のみを使用して、政策案における明示的および暗黙的な経済的主張を検出・検証・ストレステストするよう設計されている。 [1][3]
- Policy Compassの最初の対象適用先は、南アフリカ大統領府における社会経済影響評価システム（SEIAS）提出書類の審査である。 [3][6]
- 2025-2026会計年度において、南アフリカのSEIASユニットは241件の提出書類を処理し、230件の評価に詳細なフィードバックを提供した。 [4]
- Policy Compassは、インフォーマル経済の活動などのシグナルを捉えるため、BERデータパイプライン、Google Data Commons、公開研究、およびGoogle Earth AI地理空間モデルの組み合わせを検討している。 [1][3]

## 年表

- 2015-10-01: 南アフリカのSEIAS義務化が発効し、閣議の政策案・法案・規則案に対して大統領府が承認した社会経済影響評価が必須となる。 [6]
- 2026-11-20: 南アフリカのシリル・ラマポーザ大統領がシリコンバレー訪問を終え、90日以内の国家AI行動計画の策定を求める。 [2]
- 2026-12-04: 南アフリカ大統領府、Google、ステレンボッシュ大学がユニオンビルでPolicy Compassを公表し、2027年の最初のプロトタイプを目標とする。 [2]
- 2026-12-09: Google Researchが、公開データ限定および人間の監督というガードレールのもとPolicy Compassを共同設計するプレトリアでの2年間のリビングラボの詳細を公表する。 [1]

## 出典

1. Co-designing Policy Compass AI for policymakers. Google Research. 公開 2026-12-09. https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/ (閲覧 2026-12-10; tier 3: official site)
2. From AI ambition to action: Presidency, Google and SU respond to President Ramaphosa's call for AI action. The Policy Innovation Lab, Stellenbosch University. 公開 2026-12-04. https://policyinnovationlab.sun.ac.za/from-ai-ambition-to-action-presidency-google-and-su-respond-to-president-ramaphosas-call-for-ai-action/ (閲覧 2026-12-10; tier 2: academic or news)
3. Policy Compass - The Policy Innovation Lab. The Policy Innovation Lab, Stellenbosch University. 公開 2026-12-02. https://policyinnovationlab.sun.ac.za/artificial-intelligence/policy-compass/ (閲覧 2026-12-10; tier 2: academic or news)
4. The Presidency Annual Report 2025-2026. The Presidency, Republic of South Africa. 公開 2026-10. https://presidency.gov.za/sites/default/files/2026-10/The%20Presidency%20Annual%20Report%202025-2026.pdf (閲覧 2026-12-10; tier 1: government or public registry)
5. SEIAS | The Presidency. The Presidency, Republic of South Africa. https://www.presidency.gov.za/seias (閲覧 2026-12-10; tier 1: government or public registry)
6. Socio-Economic Impact Assessment System (SEIAS) Guidelines (Version: May 2015). The Presidency, Republic of South Africa. 公開 2015-05. https://www.presidency.gov.za/sites/default/files/2022-05/SEIAS%20guidelines%20May%202015.pdf (閲覧 2026-12-10; tier 1: government or public registry)

## このページを引用する

Mimirwiki. "Policy Compass." 版 fe1ecc1e, 2026-12-10. https://mimirwiki.com/ja/wiki/policy-compass
---

Canonical page: [https://mimirwiki.com/ja/wiki/policy-compass](https://mimirwiki.com/ja/wiki/policy-compass)
