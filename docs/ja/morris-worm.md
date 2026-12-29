---
title: "モリスワーム"
subtitle: "1988年のインターネットワームと、2026年に公開されたオリジナルのソースコード"
canonical_url: https://mimirwiki.com/ja/wiki/morris-worm
language: ja
page_class: concept
revision_sha256: f9424f21d60d7f555941c1c9ac23ea87e858e52b113a3eb155be7b03d02f1c4e
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/ja/wiki/morris-worm.md
  txt: https://mimirwiki.com/ja/wiki/morris-worm.txt
  json: https://mimirwiki.com/ja/wiki/morris-worm.json
  jsonld: https://mimirwiki.com/ja/wiki/morris-worm.jsonld
translations:
  en: https://mimirwiki.com/wiki/morris-worm
  ko: https://mimirwiki.com/ko/wiki/morris-worm
  zh: https://mimirwiki.com/zh/wiki/morris-worm
  es: https://mimirwiki.com/es/wiki/morris-worm
  de: https://mimirwiki.com/de/wiki/morris-worm
  fr: https://mimirwiki.com/fr/wiki/morris-worm
  pt: https://mimirwiki.com/pt/wiki/morris-worm
  ru: https://mimirwiki.com/ru/wiki/morris-worm
  it: https://mimirwiki.com/it/wiki/morris-worm
  hi: https://mimirwiki.com/hi/wiki/morris-worm
  ar: https://mimirwiki.com/ar/wiki/morris-worm
---

> Canonical page: [https://mimirwiki.com/ja/wiki/morris-worm](https://mimirwiki.com/ja/wiki/morris-worm)

# モリスワーム

> モリスワームは、1988年11月2日に初期のインターネット上で自己複製して拡散したプログラムである。コーネル大学の大学院生であったロバート・タッパン・モリスが作成した。FBIの推計によると、当時オンラインであった6万台のコンピュータのうち約6,000台が24時間以内に被害を受けた。ファイルの削除は行わなかったものの、コンピュータの動作を低下させ、多くを機能停止に追い込んだ。モリスには保護観察3年、社会奉仕活動400時間、罰金10,050ドルの判決が言い渡されたが、収監はされなかった。オリジナルのソースコードは2026年12月28日に公開され、インターネットアーカイブ（Internet Archive）で閲覧できる。

モリスワーム（Morris worm）は、1988年11月にコンピュータ間で自己複製して拡散し、初期のインターネットを麻痺させたプログラムである。コーネル大学の大学院生であったロバート・タッパン・モリス（Robert Tappan Morris）が作成した。FBIの推計によると、当時オンラインであった約6万台のコンピュータのうち約6,000台が24時間以内に感染した。オリジナルのソースコードは38年間にわたり未公開のままであったが、2026年12月28日に公開された。

**別名:** 1988年のインターネットワーム, モリス・インターネットワーム

## 主要な事実

- **拡散開始日時:** 1988年11月2日夕方 [2]
- **感染台数:** オンラインの約6万台のうち約6,000台（FBI推計） [2]
- **復旧費用:** 1拠点あたり200ドルから53,000ドル超 [4]
- **量刑:** 保護観察3年、社会奉仕活動400時間、罰金10,050ドル [4]
- **影響:** 米国初のコンピュータ緊急対応チームの設立 [2]
- **ソースコード公開:** 2026年12月28日、インターネットアーカイブにて公開 [1]

## ファクトシート

- **名称:** モリスワーム（Morris worm） [2]
- **種類:** 自己複製型コンピュータワーム [10]
- **作成者:** ロバート・タッパン・モリス（Robert Tappan Morris） [2]
- **拡散開始日時:** 1988年11月2日夕方 [2]
- **発信元:** マサチューセッツ工科大学のコンピュータ [4]
- **標的システム:** Berkeley Unix系OSが稼働するVAXおよびSun-3コンピュータ [7]
- **感染台数:** 約6,000台（FBI推計） [2]
- **復旧費用:** 1拠点あたり200ドルから53,000ドル超 [4]
- **適用法:** 1986年コンピュータ詐欺および濫用法 [2]
- **量刑:** 保護観察3年、社会奉仕活動400時間、罰金10,050ドル [4]
- **ソースコード公開:** 2026年12月28日、インターネットアーカイブにて1988年当時の17ファイルを公開 [6]

## 1988年11月にモリスワームが引き起こした事態

モリスワームは1988年11月2日の夕方、マサチューセッツ工科大学（MIT）のコンピュータから拡散を開始した。[2][4] FBIの推計によると、インターネット上の約6万台のコンピュータのうち約6,000台が24時間以内に被害を受けた。[2] ワームとは、他のプログラムに寄生することなく単独で拡散するプログラムである。[2][10]

このワームはハーバード大学、プリンストン大学、スタンフォード大学、ジョンズ・ホプキンス大学、NASA、およびローレンス・リバモア国立研究所にまで到達した。[2] ファイルの破損や削除は行わなかったが、コンピュータの動作を著しく低下させて多くを機能停止に追い込み、電子メールは数日間にわたって遅延した。[2][4]

大半のコンピュータは48時間から72時間以内にワームを駆除した。[7] 後に裁判所は、各拠点の復旧費用を200ドルから53,000ドル超と算定した。[4] FBIによると、被害総額の推計は10万ドルから数百万ドルに及んだ。[2]

## モリスワームの拡散経路

モリスワームは、オペレーティングシステムであるBerkeley Unixの各バージョンが稼働するVAXおよびSun-3という2種類のコンピュータを標的とした。[6][7] 米国の控訴裁判所は、このワームがコンピュータに侵入する4つの手法について記録している。[4]

| 手法 | 概要 |
| --- | --- |
| 電子メールプログラム（`sendmail`） | 電子メールを送受信するプログラムの不具合を悪用した |
| ユーザー検索プログラム（`finger`） | ユーザー情報を表示するプログラムの不具合を悪用した |
| 信頼関係にあるコンピュータ | 一部のユーザーがパスワードなしで別のコンピュータへ移動できる機能を悪用した |
| パスワード推測 | 推測されやすいパスワードを次々と試行した |

FBIは、複数の攻撃手法を備えていたことがワームの広範な拡散につながったとしている。[2]

## モリスワームがコンピュータを停止させた原因

モリスワームが被害をもたらした原因として一般的な説明は、過剰な自己複製を引き起こす設定ルールにあったというものである。ワームは各コンピュータに対し、すでに複製が存在するかどうかを確認していた。しかし、すでに存在するという応答があった場合でも、7回に1回の割合で再度自己複製を行った。[4] 控訴裁判所の記録によれば、モリスは1台のコンピュータが確認を受ける頻度を見誤っており、その結果、同一のマシン上に多数の複製が蓄積した。[4]

一方、研究者のSebastian Garciaは2026年12月、6万台のコンピュータを再現した独自のシミュレーションに基づき、異なる見解を示した。[1] シミュレーション上のネットワークでは、すべてのワームが既存の複製を確認するように設定した場合でもシステム障害が発生した。同氏によれば、停止を指示されたワームが実際に停止するまでには約23分を要し、その間にも新たな複製が次々と到着し続けたという。[1]

1989年にDonn Seeleyが行った分析では、すでにこれら両方の問題が指摘されていた。この分析では、ワームが終了を決定した後も多くの処理を実行し続ける可能性があると記されていた。[9]

## ロバート・タッパン・モリスの裁判とその他の影響

FBIによると、ロバート・タッパン・モリスは1986年コンピュータ詐欺および濫用法（Computer Fraud and Abuse Act of 1986）の下で有罪判決を受けた最初の人物となった。[2] モリスには保護観察3年、社会奉仕活動400時間、罰金10,050ドル、および保護観察費用の負担が言い渡された。[4] 刑務所への収監はなかった。[2]

| 時期 | 出来事 |
| --- | --- |
| 1989年 | 検察当局がモリスを起訴 |
| 1990年1月 | 陪審員団が有罪評決を下す |
| 1990年5月16日 | 地方裁判所が判決を言い渡す |
| 1991年3月7日 | 控訴裁判所が有罪判決を支持 |

これらの日付はFBI、控訴裁判所、およびインターネットアーカイブの記録に基づく。[2][4][6]

この攻撃の数日後、米国防総省の指示により、米国初となるコンピュータ緊急対応チームがピッツバーグに設立された。[2] 1988年当時の警告文書は、現在もカーネギーメロン大学のウェブサイト上で公開されている。[8] また1989年には、米国会計検査院（Government Accountability Office）がインターネットのセキュリティを統括する連邦組織の設置を勧告した。[3]

## 2026年に公開されたモリスワームのオリジナルソースコード

モリスワームのオリジナルのソースコードは、38年間にわたり非公開であった。研究者らが知っていたのは、完成したプログラムから復元されたバージョンのみであった。[1] プラハのチェコ工科大学（Czech Technical University in Prague）でStratosphere Laboratoryを創設したSebastian Garciaは、オリジナルの探索に乗り出した。[1][5]

裁判の資料を保管しているある機関が、古い磁気テープの複製を同氏に送付した。同氏はその機関名を公表していない。[1] その複製には、1988年10月15日から11月2日までの日付が記された約300個のファイルと6つのバージョンのワームが収められていた。[1] Garciaは2026年12月28日にハンブルクで開催されたハッカー会議「40C3」でこの発見を発表し、コードはインターネットアーカイブ（Internet Archive）で公開された。[1][5][6]

インターネットアーカイブの登録項目には、1988年当時の17個のファイルが収録されている。[6]

- C言語で記述された13個のソースファイル（`dumb.c`、`hit.c`、`crack.c`などを含む）
- 1個のビルドファイル（`Makefile`）
- 3個のコンパイル済みファイル（`don.oo`、`mkwds`、`zs`）

Garciaはさらに、2人目の作成者が存在した痕跡についても調査した。コードの一部は異なるスタイルで記述されているものの、同氏は結論が出ないとしている。[1]

## よくある質問

### モリスワームとは何ですか？

モリスワームは、1988年11月にコンピュータからコンピュータへと自己複製して拡散し、初期のインターネットを麻痺させたプログラムです。ウイルスとは異なり、ワームは他のプログラムに寄生することなく単独で拡散します。 [2][10]

### モリスワームを作成したのは誰で、その後どうなりましたか？

コーネル大学の23歳の大学院生であったロバート・タッパン・モリスがこのワームを作成しました。モリスはコンピュータ詐欺および濫用法の下で有罪となり、保護観察3年、社会奉仕活動400時間、罰金10,050ドルの判決を受けましたが、収監はされませんでした。 [2][4]

### モリスワームはいくつのコンピュータに感染しましたか？

FBIの推計によると、24時間以内に約6,000台のコンピュータが被害を受けました。これは1988年11月当時インターネットに接続されていた約6万台のコンピュータの約10分の1に相当します。 [2]

### モリスワームはファイルを削除しましたか？

いいえ。FBIによると、モリスワームはファイルの破損や削除は行いませんでした。しかし、コンピュータの動作を低下させて多くを機能停止に追い込み、電子メールを数日間にわたって遅延させました。 [2][4]

### なぜモリスワームはコンピュータの動作を遅くしたのですか？

同一のコンピュータ上でワームの多数の複製が同時に実行されたためです。一般的な説明では、すでに複製が稼働している環境であっても7回に1回の割合で再度自己複製を行ったことが原因とされています。また、2026年12月に発表されたシミュレーションでは、停止を指示されたワームが実際に停止するまでに約23分を要したという別の原因も指摘されています。 [1][4]

### モリスワームのオリジナルのソースコードはどこで閲覧できますか？

2026年12月28日以降、インターネットアーカイブの「Morris Worm Source Code」という項目で公開されています。この項目には13個のソースファイル、1個のビルドファイル、3個のコンパイル済みファイルからなる1988年当時の17個のファイルが収録されています。 [1][6]

## 引用できる文

- モリスワームは1988年11月2日の夕方、MITのコンピュータから拡散を開始した。 [2][4]
- FBIの推計によると、モリスワームは24時間以内にインターネット上の約6万台のコンピュータのうち約6,000台に被害を与えた。 [2]
- モリスワームはファイルの破損や削除を行わなかった。 [2]
- ロバート・タッパン・モリスには保護観察3年、社会奉仕活動400時間、罰金10,050ドルの判決が言い渡された。 [4]
- 米国初のコンピュータ緊急対応チームは、モリスワームの数日後に設立された。 [2]
- モリスワームのオリジナルのソースコードは、2026年12月28日にインターネットアーカイブで公開された。 [1][6]
- Sebastian Garciaが2026年に行ったシミュレーションでは、モリスワームのすべての複製が事前の感染を確認した場合でもネットワーク障害が発生した。 [1]

## 年表

- 1988-10-15: 回収されたワームのうち最古のバージョンの日付。 [1]
- 1988-11-02: MITのコンピュータからワームが拡散される。 [2][4]
- 1989: 検察当局がロバート・タッパン・モリスを起訴。 [2]
- 1990-01: 陪審員団がモリスに有罪評決を下す。 [6]
- 1991-03-07: 控訴裁判所が有罪判決を支持。 [4]
- 2026-12-28: オリジナルのソースコードが40C3で発表され、インターネットアーカイブで公開される。 [1][5][6]

## 出典

1. The recovery of the Morris Worm's original source code, after 38 years - Stratosphere Laboratory. Stratosphere Laboratory, Czech Technical University in Prague. 公開 2026-12-28. https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm (閲覧 2026-12-29; tier 2: academic or news)
2. Morris Worm - FBI. Federal Bureau of Investigation. https://www.fbi.gov/history/cases-and-criminals/morris-worm (閲覧 2026-12-29; tier 1: government or public registry)
3. Computer Security: Virus Highlights Need for Improved Internet Management. U.S. Government Accountability Office. 公開 1989-06-12. https://www.gao.gov/products/imtec-89-57 (閲覧 2026-12-29; tier 1: government or public registry)
4. 928 F.2d 504 (United States v. Morris). Public.Resource.Org. 公開 1991-03-07. https://law.resource.org/pub/us/case/reporter/F2/928/928.F2d.504.90-1336.774.html (閲覧 2026-12-29; tier 2: academic or news)
5. Hunting for the Worm: The Recovery of the Morris Worm's Original Source Code After 38 Years - 40C3. Chaos Computer Club. 公開 2026-12-28. https://events.ccc.de/congress/2026/hub/en/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/ (閲覧 2026-12-29; tier 2: academic or news)
6. Morris Worm Source Code : Robert Tappan Morris : Free Download, Borrow, and Streaming : Internet Archive. Internet Archive. https://archive.org/details/morris_worm_source_code_release (閲覧 2026-12-29; tier 2: academic or news)
7. RFC 1135: Helminthiasis of the Internet. RFC Editor. 公開 1989-12. https://www.rfc-editor.org/info/rfc1135/ (閲覧 2026-12-29; tier 1: government or public registry)
8. 1988 CERT Advisories. CMU Software Engineering Institute. 公開 1988-12-31. https://www.sei.cmu.edu/library/1988-cert-advisories/ (閲覧 2026-12-29; tier 2: academic or news)
9. A Tour of the Worm. Donn Seeley (University of North Carolina copy). 公開 1989. http://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html (閲覧 2026-12-29; tier 2: academic or news)
10. worm - Glossary | CSRC. NIST. https://csrc.nist.gov/glossary/term/worm (閲覧 2026-12-29; tier 1: government or public registry)

## このページを引用する

Mimirwiki. "モリスワーム." 版 f9424f21, 2026-12-29. https://mimirwiki.com/ja/wiki/morris-worm
---

Canonical page: [https://mimirwiki.com/ja/wiki/morris-worm](https://mimirwiki.com/ja/wiki/morris-worm)
