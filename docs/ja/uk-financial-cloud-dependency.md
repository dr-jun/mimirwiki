---
title: "英国の金融機関におけるクラウド依存と運用レジリエンス"
subtitle: "英国の金融サービスにおけるクラウドインフラの集中リスクと重要サードパーティ（CTP）監督体制"
canonical_url: https://mimirwiki.com/ja/wiki/uk-financial-cloud-dependency
language: ja
page_class: entity
revision_sha256: 623249241464c92c5f110ede84a0f469b79196f3e11b3e22d905856d25fa5198
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/uk-financial-cloud-dependency.md
  txt: https://mimirwiki.com/ja/wiki/uk-financial-cloud-dependency.txt
  json: https://mimirwiki.com/ja/wiki/uk-financial-cloud-dependency.json
  jsonld: https://mimirwiki.com/ja/wiki/uk-financial-cloud-dependency.jsonld
translations:
  en: https://mimirwiki.com/wiki/uk-financial-cloud-dependency
  ko: https://mimirwiki.com/ko/wiki/uk-financial-cloud-dependency
  zh: https://mimirwiki.com/zh/wiki/uk-financial-cloud-dependency
  es: https://mimirwiki.com/es/wiki/uk-financial-cloud-dependency
  de: https://mimirwiki.com/de/wiki/uk-financial-cloud-dependency
  fr: https://mimirwiki.com/fr/wiki/uk-financial-cloud-dependency
  pt: https://mimirwiki.com/pt/wiki/uk-financial-cloud-dependency
  ru: https://mimirwiki.com/ru/wiki/uk-financial-cloud-dependency
  it: https://mimirwiki.com/it/wiki/uk-financial-cloud-dependency
  hi: https://mimirwiki.com/hi/wiki/uk-financial-cloud-dependency
  ar: https://mimirwiki.com/ar/wiki/uk-financial-cloud-dependency
---

> Canonical page: [https://mimirwiki.com/ja/wiki/uk-financial-cloud-dependency](https://mimirwiki.com/ja/wiki/uk-financial-cloud-dependency)

# 英国の金融機関におけるクラウド依存と運用レジリエンス

> 競争・市場庁（CMA）のデータによると、2024年の英国におけるクラウドインフラおよびプラットフォームの収益の60%から80%をAWSとMicrosoftが占めており、これを受けて英財務省は2026年重要サードパーティ（指定）規則（SI 2026/777）を制定した。これにより、AWS、Microsoft、Google Cloud、Oracleなどの指定プロバイダーは、2026年7月よりFCA、PRA、イングランド銀行による直接的な運用レジリエンスの監督対象となった。2026年11月のGoogle Cloudのサービス障害に関するイングランド銀行の書簡やFCAの重要サードパーティ報告ガイダンス（FG26/4）の後も、監督上の成果や実際の障害発生時のフェイルオーバー能力については未確認のままである。

英国の金融クラウド依存とは、英国の金融機関少数のクラウドサービスプロバイダーへの偏った依存に起因するシステミックな運用リスク、およびそれらのプロバイダーのレジリエンスを監督するために策定された法定の重要サードパーティ（CTP）規制枠組みを指す。

**別名:** 英国重要サードパーティ体制, 英国金融クラウド依存

## 主要な事実

- **主要規制:** 2026年重要サードパーティ（指定）規則（SI 2026/777） [2]
- **監督規制当局:** 金融行動監視機構（FCA）、健全性規制機構（PRA）、イングランド銀行 [3]
- **指定クラウドプロバイダー:** AWS、Microsoft、Google Cloud、Oracle（CTP体制の下で報告） [1]
- **市場集中度（CMA）:** AWSとMicrosoftが2024年の英国クラウドIaaS/PaaS収益の60%から80%を占有 [1]
- **監督ガイダンス:** FCA FG26/4（重要サードパーティ報告）および2026年11月4日付イングランド銀行書簡 [6]

## ファクトシート

- **管轄:** イギリス（英国） [2]
- **法定文書:** SI 2026 No. 777（重要サードパーティ指定規則） [2]
- **指定権者:** 英財務省（HM Treasury） [3]
- **監督機関:** 金融行動監視機構（FCA）、イングランド銀行、健全性規制機構（PRA） [3]
- **監督開始:** 2026年7月（FCA発表：2026年7月9日〜10日） [3]
- **主要ガイダンス:** FCA FG26/4（重要サードパーティ報告） [6]

## 英国金融サービスにおけるクラウド集中リスク

英国の金融機関は、コアバンキング、決済、市場インフラストラクチャの稼働において、ハイパースケールクラウドプロバイダーへの依存を強めている。IT Proが2026年12月16日に引用した競争・市場庁（CMA）の数値によると、Amazon Web Services（AWS）とMicrosoftは、2020年の50%から70%から増加し、2024年の英国におけるクラウドインフラおよびプラットフォームサービスの収益の60%から80%を共同で占めた[1]。単一の支配的なプロバイダーにおける障害は複数の銀行や金融市場インフラストラクチャに同時に影響を与える可能性があるため、規制当局はサードパーティのクラウド集中をシステミックな運用レジリエンス上の懸念事項として扱っている[1][4]。

## 2026年の重要サードパーティ指定および監督体制

システミックなサードパーティリスクに対処するため、英国は2026年重要サードパーティ（指定）規則（英国法定文書 2026年第777号）を制定した[2]。2026年7月9日および7月10日、金融行動監視機構（FCA）は、金融セクターのレジリエンスを強化するため、英財務省が指定した重要サードパーティ（CTP）の監督を英国の金融規制当局が開始すると発表した[3][4]。IT Proの報道によると、この指定により、AWS、Microsoft、Google Cloud、Oracleが提供するシステミックな金融セクター向けサービスが直接的な規制監督の対象となった[1]。

## インシデントの精査と重要サードパーティ報告

クラウドサービスの障害を受け、2026年後半には規制当局による精査が強化された。2026年11月4日、イングランド銀行総裁は、下院財務委員会の委員長であるメグ・ヒリアー（Dame Meg Hillier）宛てに、重要サードパーティ体制およびGoogle Cloudのサービス障害に関する書簡を送付した[5]。CTPの直接監督に加え、FCAは、規制対象企業が重要な外部依存関係を報告する方法を標準化するため、重要サードパーティ報告に関する確定ガイダンス（FG26/4）を公表した[6]。

## 未確認の監督上の成果とフェイルオーバー能力

指定された重要サードパーティの直接監督は2026年に開始されたばかりであるため、正式な監督評価の結果、執行上の成果、および複数リージョンにわたる長期的なクラウドプロバイダーの障害発生時に英国の金融機関がスムーズにフェイルオーバーを実行できる現実的な能力については、2026年12月17日の時点で未確認のままである[1][3][5]。

## よくある質問

### なぜクラウド依存が英国の金融サービスにとって規制上の問題となるのか？

CMAのデータによると、AWSとMicrosoftは2024年の英国のクラウドインフラおよびプラットフォーム収益の60%から80%を占めており、1つのプロバイダーで障害が発生した場合、多くの金融機関に同時に影響が及ぶ可能性があるためである。 [1][4]

### 英国の重要サードパーティ（CTP）体制とは何か？

2026年重要サードパーティ（指定）規則（SI 2026/777）に基づき、英財務省がシステミックなサードパーティプロバイダーを指定し、FCA、PRA、イングランド銀行が金融サービスに対するそれらの運用レジリエンスを直接監督できるようにする仕組みである。 [2][3][4]

### 英国のCTP体制の下で指定されたと報じられたクラウドプロバイダーはどれか？

IT Proの報道によると、英財務省はAWS、Microsoft、Oracleに加え、Google Cloudを重要サードパーティとして指定した。 [1]

### 2026年後半にはどのような最近の監督上の動きがあったか？

2026年11月4日、イングランド銀行総裁がCTP体制とGoogle Cloudの障害に関してメグ・ヒリアー宛てに書簡を送り、またFCAが重要サードパーティ報告に関する確定ガイダンス（FG26/4）を発行した。 [5][6]

## 引用できる文

- The UK enacted The Critical Third Parties (Designation) Regulations 2026 (SI 2026 No. 777), enabling UK financial regulators to oversee HM Treasury-designated Critical Third Parties starting in July 2026. [2][3][4]
- CMA data cited by IT Pro showed AWS and Microsoft accounted for 60% to 80% of UK cloud infrastructure and platform services revenue in 2024, up from 50% to 70% in 2020. [1]
- IT Pro reported that AWS, Microsoft, Google Cloud, and Oracle were designated as Critical Third Parties bringing their systemic financial-sector services under direct UK regulatory oversight. [1]
- On November 4, 2026, the Bank of England Governor wrote to Dame Meg Hillier regarding the CTP regime and Google Cloud service disruptions, while the FCA published FG26/4 on Material Third Party Reporting. [5][6]

## 年表

- 2026-07-09: FCA announces UK financial regulators will begin overseeing HM Treasury-designated Critical Third Parties under SI 2026 No. 777. [2][3][4]
- 2026-11-04: Bank of England Governor sends letter to Dame Meg Hillier addressing the Critical Third Parties regime and Google Cloud service disruptions. [5]
- 2026-12-16: IT Pro publishes analysis examining UK financial cloud dependency and direct oversight of designated hyperscalers. [1]

## 出典

1. Why the UK's cloud dependency is becoming a regulatory problem. IT Pro. 公開 2026-12-16. https://www.itpro.com/it-infrastructure/cloud-services/too-big-to-fail-why-the-uks-cloud-dependency-is-becoming-a-regulatory-problem (閲覧 2026-12-17; tier 2: academic or news)
2. Five further Critical Third Parties designated. HM Treasury (GOV.UK). 公開 2026-11-23. https://www.gov.uk/government/news/five-further-critical-third-parties-designated (閲覧 2026-12-17; tier 1: government or public registry)
3. UK financial regulators to begin overseeing Critical Third Parties announced by Treasury. Financial Conduct Authority (FCA). 公開 2026-07-09. https://www.fca.org.uk/news/statements/uk-financial-regulators-overseeing-critical-third-parties-announced-treasury (閲覧 2026-12-17; tier 2: academic or news)
4. Critical Third Parties: Strengthening UK Financial Services. Financial Conduct Authority (FCA). 公開 2026-07-10. https://www.fca.org.uk/firms/critical-third-parties-strengthening-uk-financial-services (閲覧 2026-12-17; tier 2: academic or news)
5. Letter from the Governor to Dame Meg Hillier on the Critical Third Parties regime and Google Cloud service disruptions. Bank of England. 公開 2026-11-04. https://www.bankofengland.co.uk/-/media/boe/files/letter/2026/letter-from-the-governor-to-dame-meg-hillier-4-november-2026.pdf (閲覧 2026-12-17; tier 2: academic or news)
6. FG26/4: Material Third Party Reporting. Financial Conduct Authority (FCA). https://www.fca.org.uk/publication/finalised-guidance/fg26-4_4.pdf (閲覧 2026-12-17; tier 2: academic or news)

## このページを引用する

Mimirwiki. "英国の金融機関におけるクラウド依存と運用レジリエンス." 版 62324924, 2026-12-17. https://mimirwiki.com/ja/wiki/uk-financial-cloud-dependency
---

Canonical page: [https://mimirwiki.com/ja/wiki/uk-financial-cloud-dependency](https://mimirwiki.com/ja/wiki/uk-financial-cloud-dependency)
