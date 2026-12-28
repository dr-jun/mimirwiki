---
title: "AI暗号解読セーフガード"
subtitle: "Claude、ChatGPT、Geminiが広く使われている暗号の解読を手助けしないようにする規定"
canonical_url: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards
language: ja
page_class: concept
revision_sha256: 986ab8c3ba4d5b8c9bf31d3c9fb9b5368666492c4a067e9b65a1dd70bf7a53ed
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards.md
  txt: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards.txt
  json: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards.json
  jsonld: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards
  ko: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards
  zh: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards
  es: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards
  de: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards
  fr: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards
  pt: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards
  ru: https://mimirwiki.com/ru/wiki/ai-cryptanalysis-safeguards
  it: https://mimirwiki.com/it/wiki/ai-cryptanalysis-safeguards
  hi: https://mimirwiki.com/hi/wiki/ai-cryptanalysis-safeguards
  ar: https://mimirwiki.com/ar/wiki/ai-cryptanalysis-safeguards
---

> Canonical page: [https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards)

# AI暗号解読セーフガード

> 2026年12月、Anthropic（12月8日）、OpenAI（12月17日）、Google（12月27日）はそれぞれ、広く使用されている暗号やその背後にある数学的問題に対する新たな攻撃をAIモデルが支援することを制限した。このセーフガードは、未公開モデルが一部の既存の暗号技術における弱点の発見に役立ったとの開示を受けて導入されたものだが、政府機関および各社は、これらの発見が一般社会に差し迫った脅威をもたらすものではないとしている。

AI暗号解読セーフガード（AI cryptanalysis safeguards）は、銀行取引やメッセージング、その他のオンラインシステムを保護する暗号を破る新たな手法の発見にAIモデルが加担しないよう、Anthropic、OpenAI、Googleが2026年12月に導入した利用規約および自動フィルターである。暗号解読（cryptanalysis）とは、鍵を持たずに暗号を破る方法を研究する分野を指す。これらの規定はそうしたリクエストを禁止し、フィルターによってブロックするか、旧世代のモデルへと転送する。なお、暗号技術に関する学習やその利用は引き続き許可されている。

**別名:** 暗号解読セーフガード, AI暗号技術制限, Gemini暗号解読セーフガード, Claude暗号解読セーフガード

## 主要な事実

- **Anthropic:** 2026年12月8日発効。Claude Opusのセッションの0.006%未満に影響（同社推計） (時点 2026-12-08) [2]
- **OpenAI:** 2026年12月17日より利用規約による禁止措置を発効 (時点 2026-12-17) [5]
- **Google:** 2026年12月27日よりGemini 4 CarbonおよびGemini 4 Neonで展開開始 (時点 2026-12-27) [1]
- **各社自身の耐量子暗号への移行:** 2027年上半期（AnthropicおよびOpenAI） [7]
- **研究者向けアクセスを求める公開書簡:** 338名の署名（2026年12月22日時点） (時点 2026-12-22) [12]

## ファクトシート

- **種別:** AIモデル向けの利用規約および自動フィルター [2]
- **Anthropic開始日:** 2026年12月8日（2026年12月21日拡大） [2]
- **OpenAI開始日:** 2026年12月17日（2026年12月21日にパイロット計画を発表） [5]
- **Google開始日:** 2026年12月27日（初期展開） [1]
- **主な背景事象:** 12月2日の米政府機関通知、12月5日のAnthropic・OpenAI共同声明 [7]
- **適用範囲の限界:** 上記3社の顧客にのみ適用 [12]
- **研究者の公開書簡:** 2026年12月22日時点で338名が署名 [12]

## Anthropic、OpenAI、Googleが導入したAI暗号解読セーフガード

2026年12月、[Anthropic](https://mimirwiki.com/ja/wiki/anthropic)、[OpenAI](https://mimirwiki.com/ja/wiki/openai)、Googleはこの順でAI暗号解読セーフガードを導入した。[1][2][5] 下表は各社が公表した内容を比較したものである。[1][2][5]

| 企業 | 開始日 | 対象モデル | 禁止事項 | 各社が見込む影響 |
| --- | --- | --- | --- | --- |
| Anthropic | 2026-12-08 [2] | Claude Opus 5.5、Fable 5.2、Mythos 5.2 [2] | 古い方式を含め、広く使用されている暗号を破るための新規または改良された手法の開発、あるいは暗号が依拠する数学的問題を解くこと [3] | Opusのセッションの0.006%未満 [2] |
| OpenAI | 2026-12-17 [5] | 利用規約（Usage Policies）の対象となる全モデル [5] | 広く使用されている暗号に対する攻撃の開発または改良（そうした攻撃を直接かつ実質的に進展させる数学的研究を含む） [5] | 規約内に数値の記載なし [5] |
| Google | 2026-12-27 [1] | 当初はGemini 4 Carbonおよび[Gemini 4 Neon](https://mimirwiki.com/ja/wiki/gemini-4-neon) [1] | 広く使用されている暗号の解読、その背後にある困難な数学的問題の弱体化、または暗号に影響を及ぼす計算複雑性理論の研究 [1] | ごく特定の限られた数のリクエスト [1] |

Anthropicは2026年12月21日、[Claude Opus 5.6およびSonnet 5.6](https://mimirwiki.com/ja/wiki/claude-5-6)においてフィルターを強化した。これらのフィルターは、暗号学、数論、計算複雑性理論、量子アルゴリズムに関する大半の研究、および代数幾何学や組合せ論の一部の研究に反応し、それらのリクエストをOpus 5.5またはSonnet 5.5へと転送する。[4] またAnthropicは、社内におけるこの種の作業を、防御目的で暗号のテストと修復を行う少人数のチームに限定した。[4] Googleは、禁止事項をより明確に示すため「生成AI禁止利用ポリシー（Generative AI Prohibited Use Policy）」を更新する予定であると述べた。[1]

これらのセーフガードの対象は上記3社の顧客のみである。他社のモデルや、利用者が自身のサーバーで稼働させるオープンウェイトモデルには適用されない。[12]

## AI暗号解読セーフガードの下で引き続き許可される行為

AI暗号解読セーフガードの下でも、3社すべてが暗号について学ぶことや暗号を利用することを引き続き許可している。[1][3][5]

- **Anthropic:** 学習、教育、公知の研究の解説、暗号技術の利用と実装、新しい暗号方式の設計、および無関係な数学の研究を許可している。[3]
- **OpenAI:** 公知の研究の解説、暗号技術の利用、新しい暗号方式の設計、および広く使用されているシステムへの攻撃とは無関係な数学的研究を許可している。[5]
- **Google:** 利用者は引き続き、[耐量子計算機暗号](https://mimirwiki.com/ja/wiki/post-quantum-cryptography)（量子コンピュータに耐えるよう設計された新しい暗号）へのコード移植、暗号ライブラリを用いたソフトウェアの保護、セキュリティ監査の実施、教科書レベルの暗号学の学習、および数学的証明の作成や検証を行うことができるとしている。[1]

一方で、フィルターが正当な作業を妨げる場合もある。Googleは不要な拒否が時折発生する可能性があると述べ、フィルターの精度向上に取り組んでいるとした。[1] Anthropicは、自社のフィルターが新しい暗号の設計や、数論など暗号と領域が重なる数学研究をブロックする可能性があるとしている。[2]

## 2026年12月にAI暗号解読セーフガードが導入された背景

2026年12月2日、米国国家サイバー長官室（ONCD）、国家安全保障局（NSA）、およびサイバーセキュリティ・社会基盤安全保障庁（CISA）は共同声明を発表し、米国のAI企業が現在使用されている一部の暗号技術に影響を与える発見を開示したことを明らかにした。[8] これらの機関は、最近のAIの進展が該当する暗号技術に対して「差し迫った広範な脅威」をもたらすものではないと評価しつつも、産業界や政府機関に対してデジタルインフラを迅速にアップグレードするよう促した。[8]

3日後の2026年12月5日、AnthropicとOpenAIは共同声明を発表し、両社の研究者が未公開モデルのテスト中に、インターネットを保護している一部の暗号技術に弱点をそれぞれ個別に発見したと報告した。[7] 両社によれば、これらの弱点は基礎となる数学に存在するものであり、以前から常に存在していたという。また、この弱点は米国立標準技術研究所（NIST）の耐量子暗号標準には影響せず、一般社会に対する差し迫った脅威ではないと述べた。[7] 両社および政府機関のいずれも、影響を受ける具体的な暗号の名称は公表しなかった。[8][12] 両社は2027年上半期までに自社のシステムを[耐量子計算機暗号](https://mimirwiki.com/ja/wiki/post-quantum-cryptography)へ移行すると表明した。[7]

## 政府の検討とNISTの耐量子移行スケジュール

2026年12月3日、NISTは自らの耐量子計算機暗号標準に対する信頼に変わりはないと述べ、量子コンピュータに対して脆弱な旧来の暗号を段階的に廃止するための前倒しスケジュールを公表する計画を明らかにした。[9]

これとは別に、The Next Webは2026年12月6日付のReutersの報道（匿名の情報筋2名に基づく）を要約して伝えた。それによると、NSAはAI業界における機微な暗号研究に政府のセキュリティ・クリアランス（適格性評価）を義務付けること、商用のAI利用者が暗号の欠陥を探る範囲を制限すること、および重大な発見を同局が最初に確認できる優先確認権（first look）を設けることなどの案を検討していたという。[10] Reutersは、これらの案が正式な政府規則となるかどうかや、どのように執行されるかは判断できないと付記している。[10]

## 暗号研究者および各社の反応

2026年12月11日、暗号研究者らは公開書簡を発表し、悪用を防ぐための限定的なセーフガードの下で最先端（フロンティア）モデルへのアクセスを提供するようAnthropicとOpenAIに求めた。[11] この書簡は、防御側も攻撃者に先んじて弱点を発見・修正しなければならず、敵対者は他のモデルを利用できるため、防御側に広範な制限を課すことは攻撃者に優位性を与えかねないと主張した。[11] 2026年12月22日までに、公開鍵暗号の共同発明者であるMartin Hellmanや、AESの設計者であるJoan DaemenおよびVincent Rijmenを含む338名が個人の資格で署名した（内訳は大学等の研究者207名、産業界71名、学生または博士研究員60名）。[12]

2026年12月21日、国際暗号学会（IACR）の理事会は、独立した研究に対する政府の監督やセキュリティ・クリアランスに反対を表明し、代わりに研究者への幅広いアクセスと、正当な研究がブロックされた場合の異議申し立て手段を求めた。[12] 同日、Anthropicは、フィルターの回避が一度でも成功すればインターネット全体のプライバシーが脅かされる恐れがあるため、当初は厳格なフィルターから開始しており、後に範囲を絞り込む計画であると説明した。[4] OpenAIは[GPT-6.2 Cyber](https://mimirwiki.com/ja/wiki/gpt-6-cyber)の発表の中で、研究者へのアクセスを段階的に拡大する「Daybreak for Cryptography」というパイロットプログラムを計画していると述べたが、開始時期は示さなかった。[6][12]

## よくある質問

### AI暗号解読セーフガードとは何ですか？

AI暗号解読セーフガードは、Anthropic、OpenAI、Googleが2026年12月に導入した利用規約および自動フィルターです。広く使用されている暗号を破る新しい手法や、その背後にある数学的問題を解く方法をAIモデルが支援することを防ぎます。 [1][2][5]

### ChatGPT、Claude、Geminiは今後も暗号技術に関する質問に答えてくれますか？

はい。ChatGPT、Claude、Geminiは引き続き、公開済みの研究を解説したり、暗号についての学習、ソフトウェアでの暗号利用、耐量子標準へのコード移行を支援したりします。ただし、新たな攻撃手法の探索とみなされるリクエストはブロックされる場合があり、Claude Opus 5.6およびSonnet 5.6では大半の暗号研究リクエストが旧世代の5.5モデルへと転送されます。 [1][3][4][5]

### AIはすでに広く使われている暗号を破ったのですか？

AnthropicとOpenAIは2026年12月5日、自社の未公開モデルがインターネットを保護する一部の暗号に弱点を発見したと発表しました。両社はどの暗号が影響を受けるかを明かさず、攻撃手法も公開しておらず、これらの発見は一般社会に対する差し迫った脅威ではないとしています。 [7][12]

### 銀行アプリやメッセージアプリは安全ですか？

米政府機関および両社は、差し迫った脅威はないとしています。2026年12月2日に政府機関は最近のAIの進展が該当する暗号に対する差し迫った広範な脅威ではないと述べ、12月5日にはAnthropicとOpenAIも一般社会について同様の見解を示しました。いずれも影響を受ける暗号の名称は公表していません。 [7][8][12]

### どのAIモデルが制限の対象ですか？

Anthropicの規定はClaude Opus 5.5、Fable 5.2、Mythos 5.2を対象とし、Opus 5.6およびSonnet 5.6にはより厳格なフィルターが適用されています。OpenAIの禁止措置は同社の利用規約が適用されるすべてのモデルを対象としています。Googleは2026年12月27日にGemini 4 CarbonおよびGemini 4 Neonから適用を開始しました。 [1][2][4][5]

### なぜ暗号研究者はこのセーフガードに反対しているのですか？

暗号研究者らは、弱点を発見して修正するためには防御側にも最高性能のAIモデルが必要であり、攻撃者は他のモデルを利用できると指摘しています。公開書簡には2026年12月22日までに338名の署名が集まり、悪用防止のための限定的なセーフガードの下での研究者向けアクセスを求めています。また、国際暗号学会（IACR）の理事会も、独立した研究に対する政府のクリアランス制度に反対しました。 [11][12]

## 引用できる文

- Anthropic（12月8日）、OpenAI（12月17日）、Google（12月27日）は2026年12月、広く使用されている暗号に対する新たな攻撃の支援を遮断するため、それぞれAI暗号解読セーフガードを導入した。 [1][2][5]
- 2026年12月2日、ONCD、NSA、CISAは、最近のAIによる発見が既存の暗号技術に対して差し迫った広範な脅威をもたらすものではないと述べつつ、インフラの早期アップグレードを促した。 [8]
- 2026年12月5日、AnthropicとOpenAIは、未公開モデルをテストしていた研究者がインターネットを保護する一部の暗号技術に弱点を発見したと発表した。 [7]
- Anthropicは、2026年12月8日の暗号解読セーフガードが影響を与えるのはClaude Opusのセッションの0.006%未満であると推計した。続いて12月21日にはClaude Opus 5.6およびSonnet 5.6でより厳格なフィルターを導入した。 [2][4]
- Googleは2026年12月27日にGemini 4 CarbonおよびGemini 4 Neon向けの暗号解読セーフガードの展開を開始し、不要な拒否が時折発生する可能性があると述べた。 [1]
- 2026年12月3日、NISTは耐量子計算機暗号標準に対する信頼を再確認し、量子コンピュータに脆弱なアルゴリズムを廃止するための前倒しスケジュールの策定計画を発表した。 [9]
- 2026年12月22日までに、Martin Hellman、Joan Daemen、Vincent Rijmenを含む338名が公開書簡に署名し、悪用に対する限定的なセーフガードの下で最高性能モデルへのアクセスを暗号研究者に付与するようAnthropicとOpenAIに求めた。 [11][12]
- Anthropic、OpenAI、Googleが導入したAI暗号解読セーフガードは各社の顧客にのみ適用され、他のAIプロバイダーやローカルで実行されるオープンウェイトモデルを拘束するものではない。 [12]

## 年表

- 2026-12-02: ONCD、NSA、CISAが共同声明を発表し、最近のAIの進展は差し迫った広範な脅威ではないとしつつ、セキュリティアップグレードの迅速化を促す。 [8]
- 2026-12-03: NISTが耐量子標準への信頼を再確認し、量子コンピュータに対して脆弱な暗号の廃止スケジュールを前倒しで公表すると表明。 [9]
- 2026-12-05: AnthropicとOpenAIが共同声明を発表し、未公開モデルで見つかった弱点を開示するとともに、2027年上半期までの耐量子暗号への移行を公約。 [7]
- 2026-12-06: Reuters（12月7日にThe Next Webが要約）が、AIによる暗号研究に対するクリアランス、利用者制限、優先確認ルールをNSAが検討中であると報道。 [10]
- 2026-12-08: Anthropicが利用規約を更新し、Claude Opus 5.5、Fable 5.2、Mythos 5.2に暗号解読セーフガードを導入。 [2][3]
- 2026-12-11: 暗号研究者らが公開書簡を発表し、限定的なセーフガードの下でのモデルアクセスをAnthropicとOpenAIに要請。 [11]
- 2026-12-17: OpenAIが利用規約を更新し、広く使用されている暗号技術に対する攻撃の開発や改良を禁止。 [5]
- 2026-12-21: AnthropicがOpus 5.6とSonnet 5.6により厳格なルーティングフィルターを導入し、OpenAIがパイロット計画「Daybreak for Cryptography」を発表、IACR理事会が政府のクリアランス制度に反対を表明。 [4][6][12]
- 2026-12-27: GoogleがGemini 4 CarbonおよびNeon向けに専用の暗号解読セーフガードの展開を開始。 [1]

## 出典

1. Dedicated cryptanalysis safeguards for Gemini. Google DeepMind. 公開 2026-12-27. https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/ (閲覧 2026-12-28; tier 3: official site)
2. Updates to our Usage Policy and cyber safeguards for cryptanalysis. Anthropic. 公開 2026-12-08. https://claude.com/changelog/cyber-safeguards-cryptanalysis (閲覧 2026-12-28; tier 3: official site)
3. Usage Policy. Anthropic. https://www.anthropic.com/legal/aup (閲覧 2026-12-28; tier 3: official site)
4. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. 公開 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (閲覧 2026-12-28; tier 3: official site)
5. Usage policies. OpenAI. 公開 2026-12-17. https://openai.com/policies/usage-policies/ (閲覧 2026-12-28; tier 3: official site)
6. Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak. OpenAI. 公開 2026-12-21. https://openai.com/index/introducing-gpt-6-2-cyber/ (閲覧 2026-12-28; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. 公開 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (閲覧 2026-12-28; tier 3: official site)
8. Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities. National Security Agency. 公開 2026-12-02. https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/ (閲覧 2026-12-28; tier 1: government or public registry)
9. NIST Statement on Implications of Recent Research on Cryptographic Security. NIST. 公開 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (閲覧 2026-12-28; tier 1: government or public registry)
10. NSA weighs security clearances for AI cryptography work, Reuters reports. The Next Web. 公開 2026-12-07. https://thenextweb.com/news/nsa-ai-cryptography-security-clearances-reuters (閲覧 2026-12-28; tier 2: academic or news)
11. A Statement from Cryptography Researchers. cryptography-letter.ai. 公開 2026-12-11. https://cryptography-letter.ai/ (閲覧 2026-12-28; tier 2: academic or news)
12. AI Cryptanalysis Restricted by Anthropic and OpenAI. PostQuantum.com. 公開 2026-12-21. https://postquantum.com/quantum-policy/ai-cryptanalysis-restrictions-nsa/ (閲覧 2026-12-28; tier 2: academic or news)

## このページを引用する

Mimirwiki. "AI暗号解読セーフガード." 版 986ab8c3, 2026-12-28. https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards
---

Canonical page: [https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards)
