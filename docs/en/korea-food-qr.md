---
title: "South Korea Food QR (Real-time Food Information Service)"
subtitle: "Digital food-labeling framework operated by South Korea's Ministry of Food and Drug Safety (MFDS) pairing smartphone QR access with larger on-pack core labels"
canonical_url: https://mimirwiki.com/wiki/korea-food-qr
language: en
page_class: concept
revision_sha256: 49bc81310657eb9a96041beb29a9bfc273b632d5fbdf38aaccc7e131c031e208
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/wiki/korea-food-qr.md
  txt: https://mimirwiki.com/wiki/korea-food-qr.txt
  json: https://mimirwiki.com/wiki/korea-food-qr.json
  jsonld: https://mimirwiki.com/wiki/korea-food-qr.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/korea-food-qr
  ja: https://mimirwiki.com/ja/wiki/korea-food-qr
  zh: https://mimirwiki.com/zh/wiki/korea-food-qr
  es: https://mimirwiki.com/es/wiki/korea-food-qr
  de: https://mimirwiki.com/de/wiki/korea-food-qr
  fr: https://mimirwiki.com/fr/wiki/korea-food-qr
  pt: https://mimirwiki.com/pt/wiki/korea-food-qr
  ru: https://mimirwiki.com/ru/wiki/korea-food-qr
  it: https://mimirwiki.com/it/wiki/korea-food-qr
  hi: https://mimirwiki.com/hi/wiki/korea-food-qr
  ar: https://mimirwiki.com/ar/wiki/korea-food-qr
---

> Canonical page: [https://mimirwiki.com/wiki/korea-food-qr](https://mimirwiki.com/wiki/korea-food-qr)

# South Korea Food QR (Real-time Food Information Service)

> Introduced by MFDS in 2024 with initial products launching on November 26, 2024, Food QR addresses cramped packaging labels by moving selected secondary disclosures to e-labels while enlarging mandatory on-pack text such as product name and use-by date. Under a legislative notice issued on January 3, 2025, MFDS proposed expanding e-label eligibility and increasing core label font size from 10 points to 12 points (keeping 90% character width). By January 2, 2025, 102 domestic products carried Food QR; by late June 2026, adoption reached 1,839 products across 231 companies according to MOIS-cited reporting. On December 21, 2026, the Ministry of the Interior and Safety selected Food QR as one of three top public-sector QR-code services out of 701 submitted cases.

South Korea's Food QR (official name: Real-time Food Information Service, Korean: 실시간 식품정보 확인 서비스) is a digital food-labeling system operated by the Ministry of Food and Drug Safety (MFDS). Consumers scan a government-marked QR code on product packaging with a smartphone camera to inspect detailed nutrition, ingredient, allergen, and recall information, while key safety details stay printed in larger type on the package.

**Also known as:** Food QR, 푸드QR, 실시간 식품정보 확인 서비스, MFDS Food QR, 한국 푸드QR

## Key facts

- **Operating Agency:** Ministry of Food and Drug Safety (MFDS), South Korea [1]
- **Public Launch:** November 26, 2024 (following June 12, 2024 announcement) [2]
- **Adoption Scale:** 102 products (Jan 2, 2025); 1,839 products / 231 companies (late June 2026) (as of 2026-06-30) [7]
- **Labeling Rule Revision:** Jan 3, 2025 legislative notice: key on-pack text 10 pt to 12 pt (90% width) [8]
- **Public Open API:** 11 REST query endpoints (JSON/XML, free, real-time updates) on data.go.kr [6]
- **MOIS Recognition:** Selected among top 3 of 701 public QR cases (Dec 21, 2026) [7]

## Basic facts

- **Official Name:** Real-time Food Information Service (실시간 식품정보 확인 서비스 / 푸드QR) [2]
- **Agency:** Ministry of Food and Drug Safety (MFDS) [1]
- **Initial Announcement:** June 12, 2024 [1]
- **Product Rollout:** November 26, 2024 [2]
- **Products Covered:** 1,839 products across 231 companies (as of June 30, 2026) [7]
- **Core On-Pack Text:** Proposed 12 pt font (up from 10 pt), 90% width (Jan 3, 2025 notice) [8]
- **Open API Registered:** June 5, 2025 (updated August 11, 2026; 715 applications) [6]
- **Accessibility Support:** Zoomable text, avatar sign-language video, braille and TTS summary [9]

## Overview and distinction from marketing QR codes

Food QR, formally called the Real-time Food Information Service (실시간 식품정보 확인 서비스), is a public digital food-labeling initiative run by South Korea's Ministry of Food and Drug Safety (MFDS).[1][2] Scanning the code opens a mobile webpage showing detailed nutrition facts, ingredients, allergen warnings, storage instructions, and safety notices that are hard to read in tiny print on crowded packaging.[7][9]

To prevent confusion with brand promotional QR codes, Food QR labels carry the South Korean government emblem alongside the MFDS name and, on pilot packaging, a notice identifying the product as a QR labeling pilot item.[10][11] According to a policy reporter article published on Korea.kr in April 2025, MFDS plans to expand the service beyond domestic processed foods and health functional foods to cover imported foods, agricultural, forestry, livestock, and fishery products, and prepared foods.[11]

## E-label expansion and 12-point core labeling rule

On January 3, 2025, MFDS issued a legislative notice to amend the Enforcement Rule of the Act on Labeling and Advertising of Foods.[8] Previously, only food type, container or packaging material, and storage instructions could be moved to e-labels; the proposed revision broadened e-label eligibility to include selected nutrition details, secondary ingredient listings, business location, and packaging materials.[8]

Key consumer-facing items remain mandatory in print directly on the container, including calories, sodium, sugars, trans fat, and the top three ingredients by blending ratio.[8] Using the space freed up by e-labels, the draft rule enlarges mandatory core items such as product name, use-by date (소비기한), allergens, and storage instructions from 10 points to 12 points while maintaining a 90% character width.[8] MFDS stated that the change improves readability for consumers while reducing packaging-replacement burdens and waste for manufacturers.[8]

## Accessibility features and Open API data

Food QR is designed to improve access for older adults and people with visual or hearing impairments.[9][10] Users with reduced vision can zoom in on web-rendered label text, while visual and hearing-impaired consumers can receive summary information through avatar sign-language videos, braille conversion, and text-to-speech mobile apps.[9]

MFDS also publishes the "MFDS Food QR Information Service" REST Open API on South Korea's Public Data Portal (data.go.kr), managed by the Data Innovation Planning Team.[6] Registered on June 5, 2025 and updated on August 11, 2026 (recording 715 API usage applications), the free real-time API provides JSON and XML responses across 11 query categories: Food QR list, product manufacturing info, food labeling info, precautions, storage and handling, container/packaging material, ingredients, nutrition facts, allergen info, cooking instructions, and automated cooking methods.[6]

## Rollout timeline and corporate adoption

MFDS formally announced the initiative on June 12, 2024 through its Real-time Food Information Service Construction Task Force, followed by a November 26, 2024 launch of the first Food QR-labeled products.[1][2] By January 2, 2025, 102 domestically manufactured products including ramyeon, dumplings, and snacks carried Food QR codes, according to a Korea.kr policy reporter account.[10]

Corporate adoption expanded into beverages and alcoholic drinks in early 2025. On February 21, 2025, Lotte Chilsung Beverage announced it had applied Food QR to Milkis, Trevi sparkling water, and Saero soju, with plans to expand sequentially to 10 products including 2% Lack of Moisture (이프로 부족할 때) and Kloud Krush beer.[9] MFDS held policy briefings on expanding Food QR adoption on February 21, 2025, promoting Food QR visibility on August 29, 2025 (Food Labeling and Advertising Policy Division), and expanding use-by date applications on October 17, 2025 (Food Safety Certification Division).[3][4][5] By June 30, 2026, adoption had reached 1,839 products from 231 companies.[7]

## December 2026 MOIS public QR-code review

On December 21, 2026, the Ministry of the Interior and Safety (MOIS) announced results from evaluating 701 public-sector QR-code use cases submitted by 291 central government, local government, and public institutions.[7] Civil complaint and administrative guidance accounted for 175 cases, followed by applications, reservations, and intake (143), safety management and facility inspection (96), and policy outreach and citizen participation (89).[7]

After shortlisting 20 initiatives, an expert panel selected three top services for Minister of the Interior and Safety awards and nationwide sharing: MFDS's Food QR, Korea Workers' Compensation & Welfare Service's automated QR insurance-filing forms, and the Korea Occupational Safety and Health Agency's QR-verifiable construction basic safety-education certificates.[7]

## Unconfirmed details

Several underlying MFDS press-release records on mfds.go.kr publish only titles, registration dates (June 12, 2024 through October 17, 2025), and responsible divisions on the HTML page, with detailed statistics, participating-company rosters, and exact regulatory text distributed inside attached .hwpx and .pdf files.[1][2][3][4][5]

As of December 26, 2026, the exact product count after June 30, 2026, the final promulgation and effective dates of every sub-provision from the January 2025 legislative notice, and the detailed schedule for expanding Food QR to imported foods, fresh agricultural goods, and prepared foods remain unconfirmed in HTML sources.[7][8][11]

## Frequently asked questions

### How is South Korea's Food QR different from a regular marketing QR code?

Food QR is an official MFDS public-service label marked with the South Korean government emblem and the agency's name. It connects directly to standardized regulatory product data such as ingredients, nutrition facts, allergens, and storage instructions, rather than brand promotional pages. [10]

### How do the 12-point use-by date rule and Food QR e-labels work together?

Moving selected secondary disclosures to Food QR e-labels frees up limited packaging space so manufacturers can print essential safety items in larger lettering. MFDS's January 3, 2025 legislative notice proposed enlarging product name, use-by date, allergens, and storage instructions from 10 points to 12 points while keeping calories, sodium, sugars, trans fat, and the top three ingredients printed on the package. [8]

### Which South Korean food and beverage products have adopted Food QR?

Early adopters included domestic ramyeon, dumpling, and snack products (102 items as of January 2, 2025), and Lotte Chilsung Beverage introduced Food QR on Milkis, Trevi, and Saero in February 2025 with plans to expand to 10 products including 2% Lack of Moisture and Kloud Krush. By June 30, 2026, 231 companies applied it across 1,839 products. [7]

### How does Food QR support older adults and people with disabilities?

Consumers with low vision can magnify text on the Food QR mobile webpage instead of reading tiny packaging print. For visual and hearing-impaired users, the service provides summary information via avatar sign-language videos, braille conversion, and text-to-speech apps. [9]

### Why was Food QR highlighted in the December 2026 MOIS announcement?

On December 21, 2026, MOIS reviewed 701 public QR-code use cases submitted by 291 government agencies and public institutions and selected Food QR as one of three top awardees for nationwide sharing alongside automated workers' compensation forms and QR-based construction safety certificates. [7]

### Can developers access Food QR data through a public API?

Yes. MFDS provides the free, real-time "MFDS Food QR Information Service" REST Open API (JSON and XML) on data.go.kr covering 11 query categories, including manufacturing data, nutrition, allergens, precautions, and cooking instructions. [6]

## Quotable sentences

- As of June 30, 2026, Food QR covered 1,839 products across 231 companies. [7]
- Under the January 3, 2025 legislative notice, mandatory on-pack core items such as product name and use-by date expand from 10 pt to 12 pt with 90% width. [8]
- Lotte Chilsung Beverage applied Food QR to Milkis, Trevi, and Saero with plans to reach 10 products including Kloud Krush. [9]
- The MFDS Food QR Open API serves 11 query endpoints in JSON and XML at no charge with real-time updates. [6]

## Timeline

- 2024-06-12: MFDS publishes its press release announcing the Food QR initiative (Real-time Food Information Service Construction Task Force). [1]
- 2024-11-26: First Food QR-labeled products launch on the South Korean market. [2]
- 2025-01-03: MFDS issues a legislative notice expanding e-label scope and proposing 12-point core on-pack lettering; 102 products carry Food QR as of January 2. [8]
- 2025-02-21: MFDS holds a policy briefing on expanding Food QR adoption; Lotte Chilsung Beverage announces adoption starting with Milkis, Trevi, and Saero. [9]
- 2025-06-05: MFDS registers the Food QR Information Service REST Open API (11 endpoints) on data.go.kr. [6]
- 2025-08-29: MFDS Food Labeling and Advertising Policy Division issues a press notice on promoting Food QR visibility. [4]
- 2025-10-17: MFDS Food Safety Certification Division holds a policy briefing on expanding Food QR use-by date applications. [5]
- 2026-06-30: Food QR reaches 1,839 products across 231 companies (later cited by MOIS in December 2026). [7]
- 2026-12-21: MOIS selects Food QR among the top 3 public QR-code services out of 701 cases submitted by 291 agencies. [7]

## Sources

1. 푸드QR, 식품안전의 새로운 길을 만든다 (MFDS press release). Ministry of Food and Drug Safety (MFDS). published 2024-06-12. https://www.mfds.go.kr/brd/m_99/view.do?seq=48342 (checked 2026-12-26; tier 1: government or public registry)
2. 푸드QR 표시 제품 출시, 다양한 식품정보를 내 손안에서 확인하세요 (MFDS press release). Ministry of Food and Drug Safety (MFDS). published 2024-11-26. https://www.mfds.go.kr/brd/m_99/view.do?seq=48704 (checked 2026-12-26; tier 1: government or public registry)
3. [보도참고] 식약처, 푸드QR 적용 확대를 위한 정책설명회 개최 (MFDS press note). Ministry of Food and Drug Safety (MFDS). published 2025-02-21. https://www.mfds.go.kr/brd/m_99/view.do?seq=48873 (checked 2026-12-26; tier 1: government or public registry)
4. [보도참고] 식품 표시 더 잘 보이게, 푸드QR 활성화 (MFDS press note). Ministry of Food and Drug Safety (MFDS). published 2025-08-29. https://www.mfds.go.kr/brd/m_99/view.do?seq=49294 (checked 2026-12-26; tier 1: government or public registry)
5. [보도참고] 식약처, 푸드QR 소비기한 적용 확대 정책 설명회 개최 (MFDS press note). Ministry of Food and Drug Safety (MFDS). published 2025-10-17. https://www.mfds.go.kr/brd/m_99/view.do?seq=49399 (checked 2026-12-26; tier 1: government or public registry)
6. 식품의약품안전처_푸드QR 정보 서비스 (Open API). Public Data Portal (data.go.kr). published 2025-06-05. https://www.data.go.kr/data/15143798/openapi.do (checked 2026-12-26; tier 1: government or public registry)
7. 민원 신청부터 식품정보 확인까지…QR코드로 편리해진 공공서비스. ZDNet Korea. published 2026-12-21. https://zdnet.co.kr/view/?no=20261221150840 (checked 2026-12-26; tier 2: academic or news)
8. 소비기한 큰 글씨로…식품표시 기준 개정. ZDNet Korea. published 2025-01-03. https://zdnet.co.kr/view/?no=20250103110250 (checked 2026-12-26; tier 2: academic or news)
9. ‘식품 정보 한눈에’…롯데칠성음료, 푸드 QR 도입. ZDNet Korea. published 2025-02-21. https://zdnet.co.kr/view/?no=20250221095059 (checked 2026-12-26; tier 2: academic or news)
10. 휴대폰으로 쉽게 확인하세요! ‘푸드QR’ 찍어봤어요~. Korea Policy Briefing (korea.kr). published 2025-01-03. https://www.korea.kr/news/reporterView.do?newsId=148938149 (checked 2026-12-26; tier 2: academic or news)
11. 식품 정보를 담은 '푸드QR' 직접 사용해 봤습니다. Korea Policy Briefing (korea.kr). published 2025-04-01. https://www.korea.kr/news/reporterView.do?newsId=148940858 (checked 2026-12-26; tier 2: academic or news)

## Cite this page

Mimirwiki. "South Korea Food QR (Real-time Food Information Service)." Version 49bc8131, 2026-12-26. https://mimirwiki.com/wiki/korea-food-qr
---

Canonical page: [https://mimirwiki.com/wiki/korea-food-qr](https://mimirwiki.com/wiki/korea-food-qr)
