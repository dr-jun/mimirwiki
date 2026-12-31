---
title: "耐量子計算機暗号"
subtitle: "どの暗号方式がいつ廃止され、何に置き換わるのか"
canonical_url: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
language: ja
page_class: concept
revision_sha256: 4c0a94cd9f6f065af98a64cf131b9848e8f614ea2ab7d28b668db56338cccef6
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/ja/wiki/post-quantum-cryptography](https://mimirwiki.com/ja/wiki/post-quantum-cryptography)

# 耐量子計算機暗号

> 耐量子計算機暗号（PQC）は量子コンピュータへの耐性を持つよう設計された暗号であり、2026年12月30日のNISTのスケジュールでは、広く使われている楕円曲線P-256およびEd25519の新規利用が認められるのは2027年12月31日までとされている。NISTは2028年12月31日より後にRSAを非推奨とし、2032年12月31日より後に量子コンピュータに対して脆弱な公開鍵暗号を使用禁止にする計画である。代替となる標準規格はML-KEM、ML-DSA、SLH-DSAの3つである。このスケジュールは、2026年10月時点で示されていた2030年および2035年という期限を置き換えるものである。なお、各組織はAESを引き続き使用できる。

耐量子計算機暗号（PQC）は、現在のコンピュータと将来の量子コンピュータの両方による攻撃に耐えるよう設計された、暗号化およびデジタル署名の方式群である。公開鍵暗号は2台のコンピュータ間で共通の秘密鍵を共有したり互いを検証したりすることを可能にするが、PQCは将来の量子コンピュータによって解読される恐れのある従来の公開鍵暗号方式を置き換えるものである。米国の連邦標準化機関であるアメリカ国立標準技術研究所（NIST）は、2024年8月に最初の3つのPQC最終標準を公開した。

**別名:** PQC, 耐量子暗号, NIST PQC

## 主要な事実

- **最初のNIST PQC標準:** ML-KEM（FIPS 203）、ML-DSA（FIPS 204）、SLH-DSA（FIPS 205）、2024年8月13日公開 [4]
- **P-256およびEd25519の新規利用期限:** 2027年12月31日より後は使用禁止（2026年12月に非推奨化） (時点 2026-12-30) [1]
- **RSAの非推奨化時期:** 2028年12月31日より後に非推奨（2048ビット以上） (時点 2026-12-30) [2]
- **完全廃止の目標時期:** 2032年12月31日より後に使用禁止の予定 (時点 2026-12-30) [1]
- **AESおよびSHA-2の扱い:** AESならびにSHA-256、SHA-384、SHA-512は引き続き使用可能 (時点 2026-12-30) [10]
- **連邦政府の優先移行期限:** 鍵交換は2030年12月31日まで、署名は2031年12月31日まで（大統領令14412号） [6]

## ファクトシート

- **略称:** PQC [1]
- **標準化機関:** アメリカ国立標準技術研究所（NIST） [4]
- **鍵交換標準:** ML-KEM（FIPS 203） [1]
- **格子ベース署名標準:** ML-DSA（FIPS 204） [1]
- **ハッシュベース署名標準:** SLH-DSA（FIPS 205） [1]
- **最初の標準公開日:** 2024年8月13日 [4]
- **NISTスケジュール改定日:** 2026年12月30日 [1]
- **即時非推奨:** 384ビット未満の楕円曲線（P-256およびEd25519を含む） (時点 2026-12-30) [1]
- **即時使用禁止:** DSA署名、FIPS 186形式のパラメータを用いる有限体ディフィー・ヘルマン (時点 2026-12-30) [10]
- **P-256およびEd25519の使用禁止:** 2027年12月31日より後（レガシー検証の例外あり） (時点 2026-12-30) [1]
- **RSAおよびP-384以上の非推奨化:** 2028年12月31日より後 (時点 2026-12-30) [1]
- **全面使用禁止の予定:** 2032年12月31日より後 (時点 2026-12-30) [1]
- **変更のない暗号方式:** AES（FIPS 197）は全用途で引き続き使用可能 (時点 2026-12-30) [2]
- **ブラウザの鍵交換対応:** Chrome 131+、Edge 131+、Firefox 132+（デスクトップ版）、Safari 26+ (時点 2026-06-24) [11]

## 耐量子計算機暗号とは何か

耐量子計算機暗号（PQC）は、現在のコンピュータと将来の量子コンピュータの両方による攻撃からデジタルメッセージやアカウントを保護する技術である。[5] 日常的なオンラインセキュリティは公開鍵暗号に依存している。[5] 公開鍵暗号により、2台のコンピュータは最初の接続時に共通の秘密鍵を合意したり、互いの身元を確認したりすることができる。[5]

代表的な公開鍵暗号方式には、RSAや楕円曲線暗号（広く利用されている曲線であるP-256やEd25519を含む）がある。[1] また、ウェブサイトやアプリではデジタル署名も利用されている。デジタル署名とは、データの送信者を証明し、内容が改ざんされていないことを示す値である。[5]

研究者らは、将来の量子コンピュータがRSAや楕円曲線暗号の基盤となる数学的問題を通常のコンピュータよりもはるかに高速に解く可能性があると警告している。[1][5] セキュリティ機関は、攻撃者が現在暗号化されているデータを保存しておき、将来量子コンピュータを使って復号する「今収集し、後で復号する（harvest now, decrypt later）」攻撃の危険性も指摘している。[5][6] 事前の備えとして、米国の連邦標準化機関であるアメリカ国立標準技術研究所（NIST）は2024年8月13日に最初の3つのPQC最終標準を公開した。[4]

## NISTの耐量子計算機暗号スケジュール

2026年12月30日、NISTは暗号アルゴリズム移行（Cryptographic Algorithm Transitions）のページを更新し、量子コンピュータに対して脆弱な公開鍵暗号を廃止するための前倒しスケジュールを公開した。[1][2] 下の表は、2026年12月30日時点におけるNISTのステータス移行時期をまとめたものである。[1][2][10]

| 時期 | アルゴリズム | ステータス |
| --- | --- | --- |
| 現在（2026年12月） | 384ビット未満の楕円曲線暗号（P-256およびEd25519を含む） | 非推奨（Deprecated） |
| 現在（2026年12月） | DSAデジタル署名 | 使用禁止（Disallowed） |
| 現在（2026年12月） | FIPS 186形式のパラメータを用いる有限体ディフィー・ヘルマン | 使用禁止（Disallowed） |
| 2027年12月31日より後 | 384ビット未満の楕円曲線暗号 | 使用禁止（レガシー検証および過去に保護されたデータの読み取りを除く） |
| 2028年12月31日より後 | RSA（2048ビット以上）および384ビット以上の楕円曲線（P-384以上） | 非推奨（Deprecated） |
| 2032年12月31日より後 | 量子コンピュータに脆弱なすべての公開鍵暗号 | 使用禁止の予定 |

NISTは移行ガイドの中で各ステータスを厳密に定義している。[2] 「非推奨（Deprecated）」は、組織がそのアルゴリズムを引き続き使用することはできるものの、利用者が評価すべきセキュリティリスクを伴うことを意味する。[2] 「使用禁止（Disallowed）」は、組織がその目的で当該アルゴリズムをもはや使用できないことを意味する。[2] 「レガシー利用（Legacy use）」では、過去にシステムが保護したデータに対してのみ、古い署名の検証や鍵の再計算が認められる。[2]

この12月30日のスケジュールは、2026年10月27日付のNIST内部報告書（NIST Internal Report、IR）8547で示されていた旧計画を置き換えるものである。[1][9] 10月の同報告書では、RSAおよび楕円曲線暗号の非推奨化を2030年以降、使用禁止を2035年以降に設定していた。[9] NISTは2026年12月30日、同移行ページに記載されたステータスおよび日程がSP 800-131AおよびNIST IR 8547のガイドラインに優先すると明言した。[1]

## 耐量子計算機暗号における従来型暗号の代替方式

NISTは2024年8月13日、量子コンピュータに脆弱な鍵交換およびデジタル署名を置き換えるため、3つの耐量子最終標準を公開した。[4] 下の表は、一般的なセキュリティ処理について、従来のアルゴリズムとNISTの代替標準を対応させたものである。[1][2][4]

| 処理内容 | 現行アルゴリズム | 代替標準 |
| --- | --- | --- |
| 共通秘密鍵の確立 | 楕円曲線ディフィー・ヘルマン（ECDH）、RSA | ML-KEM（FIPS 203） |
| デジタル署名 | ECDSA、Ed25519、RSA | ML-DSA（FIPS 204） |
| ハッシュベースのデジタル署名 | ECDSA、Ed25519、RSA | SLH-DSA（FIPS 205） |
| 共通鍵によるデータ暗号化 | AES | AESを継続使用 |

ML-KEM（FIPS 203）とML-DSA（FIPS 204）は格子上の数学的問題に依拠しているのに対し、SLH-DSA（FIPS 205）はハッシュ関数に依拠している。[4][5] いずれの数学的系統も、古典コンピュータと量子コンピュータの双方にとって解読が困難であり続けるよう設計されている。[5]

保存データやネットワーク通信を共通鍵で保護する共通鍵暗号については、置き換える必要はない。[2] NISTは2026年12月30日時点でも、AES（FIPS 197）をすべての用途で引き続き使用可能としている。[2] また、ハッシュ関数であるSHA-256、SHA-384、SHA-512についても、すべての用途で引き続き使用可能としている。[10]

## 米国政府機関が耐量子計算機暗号への優先移行を勧告する対象

2026年12月30日、米国政府の5機関は耐量子計算機暗号に関するフォローアップ共同声明を発表した。[3] 同声明には以下の5機関が名を連ねている。[3]

- **ODNI:** 国家情報長官室（Office of the Director of National Intelligence）。米国の情報機関を統括する。[3]
- **ONCD:** 国家サイバー長官室（Office of the National Cyber Director）。ホワイトハウスのサイバー政策担当機関。[3]
- **NSA:** 国家安全保障局（National Security Agency）。米国の国防情報機関。[3]
- **CISA:** サイバーセキュリティ・社会基盤安全保障庁（Cybersecurity and Infrastructure Security Agency）。連邦政府のサイバー防衛機関。[3]
- **NIST:** アメリカ国立標準技術研究所（National Institute of Standards and Technology）。連邦標準化機関。[3]

共同声明では、機密性の高いシステムについて2段階の緊急度が示された。[3]

- **即時緩和（最も脆弱）:** DSA、非推奨のディフィー・ヘルマン群（IKEグループ22、23、24など）、および楕円曲線ペアリング暗号。[3]
- **迅速な移行:** P-384およびP-521以外の素体上の楕円曲線暗号（ECDH P-256、ECDSA P-256、Ed25519を含む）。[3]

各機関は組織に対し、高価値資産や長年にわたり機密性を維持しなければならないデータを優先するよう勧告した。[3] また、認証や信頼システムに使用される鍵、およびインターネットに公開されているシステムも重点対象として挙げた。[3] この声明は民間部門に対する助言であり、各機関が移行を勧告し強く奨励するものであると述べられている。[3]

米国の連邦政府機関には、2026年6月22日に署名された大統領令14412号に基づく正式な期限がすでに課されている。[6] 同大統領令は連邦政府機関に対し、高価値資産および影響度の大きいシステムを2030年12月31日までにPQC鍵交換へ移行するよう義務付けている。[6] さらに各機関は、同じシステムを2031年12月31日までにPQCデジタル署名へ移行しなければならない。[6] 国家安全保障システムについては、NSAの商用国家安全保障アルゴリズム（Commercial National Security Algorithm、CNSA）2.0スイートに従い、CNSA 2.0の準備が整うまではCNSA 1.0を使用する。[3]

## 耐量子計算機暗号の移行時期が前倒しされた理由と一般ユーザーの対応

2026年、米国の最先端AI研究所が従来の公開鍵暗号の一部に数学的弱点があることを明らかにし、これを受けて同年12月2日にホワイトハウスの共同声明が出された。[1][3][7] 2026年12月5日にはOpenAIとAnthropicが、未公開AIモデルのテスト中に一部のインターネット暗号に既存の数学的弱点が見つかったと発表した。[8] 両社はこの調査結果を米国政府に報告した。[8] 両社とも、攻撃手法や発見時期は非公表としつつ、この結果が一般社会に直ちに脅威を与えるものではなく、NISTのPQC標準にも影響しないことを明らかにした。[8]

NISTはこの研究を評価した上で、2026年12月30日に、確定済みのPQC標準に対する信頼は揺らいでいないと表明した。[1] 同時に米国の各政府機関は、より高い緊急性と明確な優先順位付けをもってPQCへ移行するよう各組織に促した。[3] NISTは、現在の暗号を破ることができる量子コンピュータがいつ登場するかは誰にも分からないと指摘している。[5] 専門家の予測は数年後から数十年後まで幅がある。[5]

一般のインターネットユーザー向けには、主要なブラウザやオペレーティングシステムがすでにデフォルトで耐量子鍵交換を搭載しており、接続先のウェブサイトもPQCに対応していれば自動的に機能する。[9][11] 2026年6月24日に更新されたCloudflareのドキュメントには、主要ブラウザにおけるデフォルトの耐量子鍵交換サポート状況が記載されている。[11]

- **Chrome:** バージョン131以降。[11]
- **Edge:** バージョン131以降。[11]
- **Firefox:** デスクトップ版のバージョン132以降。[11]
- **Safari:** バージョン26以降（iOS 26およびmacOS 26を含む）。[11]

耐量子デジタル署名については、Chromeでは計画段階にあり、Safari、Edge、Firefoxではまだ導入されていない。[11] 上記以降のバージョンのブラウザを利用しているユーザーは、設定を一切変更することなく耐量子鍵交換を利用できる。[11]

## よくある質問

### 耐量子計算機暗号とは何ですか？

耐量子計算機暗号（PQC）とは、現在のコンピュータと将来の量子コンピュータの両方による攻撃に耐えるよう構築された、暗号化およびデジタル署名のアルゴリズム群です。NISTはRSAや楕円曲線暗号などの従来の公開鍵暗号を置き換えるため、2024年8月に最初の3つのPQC最終標準を公開しました。 [1][4][5]

### NISTの耐量子スケジュールでは、P-256とEd25519はいつ使用できなくなりますか？

2026年12月30日に公開されたNISTの耐量子スケジュールでは、P-256およびEd25519は2027年12月31日より後、新規の署名および鍵交換での使用が禁止されます。NISTはすでに2026年12月時点で384ビット未満の楕円曲線を非推奨としており、2027年より後に認められるのはレガシー検証と過去に保護されたデータへのアクセスのみとなります。 [1][2]

### NISTは耐量子計算機暗号への移行に伴い、いつRSAを廃止しますか？

NISTは2028年12月31日より後に2048ビット以上のRSA鍵を非推奨とし、2032年12月31日より後に量子コンピュータに脆弱なすべての公開鍵暗号を使用禁止にする計画です。この2026年12月30日のスケジュールは、2030年以降に非推奨化、2035年以降に使用禁止としていた2026年10月のNIST計画を置き換えるものです。 [1][2][9]

### 耐量子計算機暗号では、RSAや楕円曲線は何に置き換わりますか？

NISTは、RSAおよび楕円曲線による鍵交換をML-KEM（FIPS 203）に置き換え、RSAおよび楕円曲線によるデジタル署名をML-DSA（FIPS 204）またはSLH-DSA（FIPS 205）に置き換えます。NISTはこれら3つの標準すべてを2024年8月13日に最終確定しました。 [1][4]

### 耐量子計算機暗号はAESも置き換えますか？

AESは公開鍵の数学ではなく共有された共通鍵を使ってデータを暗号化するため、耐量子計算機暗号によって置き換えられることはありません。NISTは2026年12月30日時点において、ハッシュ関数のSHA-256、SHA-384、SHA-512とともに、AES（FIPS 197）をすべての用途で使用可能としています。 [2][10]

### 一般のインターネットユーザーは耐量子計算機暗号について何か対応が必要ですか？

最新のブラウザを使用している一般のインターネットユーザーは、設定を変更することなくすでに耐量子計算機暗号の保護を受けています。Chrome 131+、Edge 131+、デスクトップ版Firefox 132+、Safari 26+では耐量子鍵交換がデフォルトで有効になっており、ウェブサイト側のサーバーも対応していれば自動的に機能します。 [9][11]

## 引用できる文

- NISTは2024年8月13日、最初の3つの耐量子計算機暗号標準であるML-KEM（FIPS 203）、ML-DSA（FIPS 204）、SLH-DSA（FIPS 205）を最終確定した。 [4]
- 2026年12月30日、NISTはP-256およびEd25519を含む384ビット未満の楕円曲線暗号を非推奨とし、2027年12月31日より後の新規利用を禁止と定めた。 [1][2]
- NISTの2026年12月30日のスケジュールでは、RSA（2048ビット以上）および384ビット以上の楕円曲線は2028年12月31日より後に非推奨となり、量子コンピュータに脆弱な公開鍵アルゴリズムは2032年12月31日より後に使用禁止となる予定である。 [1][2]
- NISTは2026年12月30日、更新された暗号アルゴリズム移行スケジュールがNIST IR 8547およびSP 800-131Aにおける2030年および2035年の移行ガイドラインに優先すると表明した。 [1][9]
- NISTは2026年12月30日時点で、AES（FIPS 197）ならびにハッシュ関数のSHA-256、SHA-384、SHA-512をすべての用途で使用可能としている。 [2][10]
- 2026年12月30日、ODNI、ONCD、NSA、CISA、NISTは、DSA、非推奨のディフィー・ヘルマン群、およびペアリングベースの楕円曲線暗号に対する即時緩和を勧告した。 [3]
- 2026年6月22日に署名された大統領令14412号は、米国の連邦政府機関に対し、高価値資産および影響度の大きいシステムを2030年12月31日までに耐量子鍵交換へ、2031年12月31日までにデジタル署名へ移行するよう指示している。 [6]
- 2026年12月5日、OpenAIとAnthropicは、未公開モデルのテスト中に発見された数学的弱点がNISTの耐量子標準には影響せず、一般社会に対する差し迫った脅威ももたらさないと共同で発表した。 [8]

## 年表

- 2024-08-13: NISTが最初の3つの耐量子計算機暗号の最終標準であるML-KEM（FIPS 203）、ML-DSA（FIPS 204）、SLH-DSA（FIPS 205）を公開。 [4]
- 2026-06-22: ホワイトハウスが大統領令14412号を発令し、米国連邦政府の優先システムに対する2030年および2031年の耐量子移行期限を設定。 [6]
- 2026-10-27: NISTが最終報告書IR 8547を公開し、量子コンピュータに脆弱な公開鍵暗号について当初2030年以降の非推奨化と2035年以降の使用禁止を設定。 [9]
- 2026-12-02: ホワイトハウスが暗号およびサイバーセキュリティ能力の最近の進展に関する共同声明を発表。 [7]
- 2026-12-05: AnthropicとOpenAIが、未公開モデルのテスト中に一部のインターネット暗号で数学的弱点を発見したと共同報告し、同時にNISTのPQC標準は影響を受けないと表明。 [8]
- 2026-12-30: NISTが2027年、2028年、2032年を期限とする前倒しのアルゴリズム移行スケジュールを公開し、米国5機関がフォローアップの移行優先順位を発表。 [1][2][3]

## 出典

1. Cryptographic Algorithm Transitions. National Institute of Standards and Technology (NIST). 公開 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions (閲覧 2026-12-31; tier 1: government or public registry)
2. Cryptographic Algorithm Transitions - Transition Timelines. National Institute of Standards and Technology (NIST). 公開 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions/timelines (閲覧 2026-12-31; tier 1: government or public registry)
3. USG Follow-Up Joint Statement on Post Quantum Cryptography. National Institute of Standards and Technology (NIST). 公開 2026-12-30. https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography (閲覧 2026-12-31; tier 1: government or public registry)
4. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). 公開 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (閲覧 2026-12-31; tier 1: government or public registry)
5. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (閲覧 2026-12-31; tier 1: government or public registry)
6. Securing the Nation Against Advanced Cryptographic Attacks. The White House. 公開 2026-06-22. https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/ (閲覧 2026-12-31; tier 1: government or public registry)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. 公開 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (閲覧 2026-12-31; tier 1: government or public registry)
8. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. 公開 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (閲覧 2026-12-31; tier 3: official site)
9. NIST Finalizes Its Post-Quantum Transition Plan, Deprecating RSA and ECC at All Approved Key Sizes After 2030. PostQuantum.com. 公開 2026-10-28. https://postquantum.com/security-pqc/nist-ir-8547-final/ (閲覧 2026-12-31; tier 2: academic or news)
10. U.S. Government Issues Accelerated PQC Migration Timelines and Specific Algorithm Warnings Following Frontier SI Lab Disclosures. Quantum Computing Report. 公開 2026-12-30. https://quantumcomputingreport.com/u-s-government-issues-accelerated-pqc-migration-timelines-and-specific-algorithm-warnings-following-frontier-si-lab-disclosures/ (閲覧 2026-12-31; tier 2: academic or news)
11. PQC support. Cloudflare. 公開 2026-06-24. https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/ (閲覧 2026-12-31; tier 3: official site)

## このページを引用する

Mimirwiki. "耐量子計算機暗号." 版 4c0a94cd, 2026-12-31. https://mimirwiki.com/ja/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/ja/wiki/post-quantum-cryptography](https://mimirwiki.com/ja/wiki/post-quantum-cryptography)
