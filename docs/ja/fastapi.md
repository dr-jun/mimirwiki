---
title: "FastAPI"
subtitle: "Web API構築用のPythonフレームワーク。バージョン0.169.0以降はMCPを標準サポート"
canonical_url: https://mimirwiki.com/ja/wiki/fastapi
language: ja
page_class: entity
revision_sha256: 9591d9df25b353024cf9f5ceab57f07e90ed79f8515504a9ec7d0f2aefd04676
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/ja/wiki/fastapi.md
  txt: https://mimirwiki.com/ja/wiki/fastapi.txt
  json: https://mimirwiki.com/ja/wiki/fastapi.json
  jsonld: https://mimirwiki.com/ja/wiki/fastapi.jsonld
translations:
  en: https://mimirwiki.com/wiki/fastapi
  ko: https://mimirwiki.com/ko/wiki/fastapi
  zh: https://mimirwiki.com/zh/wiki/fastapi
  es: https://mimirwiki.com/es/wiki/fastapi
  de: https://mimirwiki.com/de/wiki/fastapi
  fr: https://mimirwiki.com/fr/wiki/fastapi
  pt: https://mimirwiki.com/pt/wiki/fastapi
  ru: https://mimirwiki.com/ru/wiki/fastapi
  it: https://mimirwiki.com/it/wiki/fastapi
  hi: https://mimirwiki.com/hi/wiki/fastapi
  ar: https://mimirwiki.com/ar/wiki/fastapi
---

> Canonical page: [https://mimirwiki.com/ja/wiki/fastapi](https://mimirwiki.com/ja/wiki/fastapi)

# FastAPI

> FastAPIは、他のプログラムが呼び出すオンラインサービスの窓口であるWeb APIを構築するための無料かつオープンソースのPythonフレームワークである。最新バージョンは2026年12月28日に公開された0.170.1であり、Python 3.11以降を必要とする。バージョン0.169.0以降ではMCPサーバーの実行にも対応しており、ChatGPTやClaudeなどのAIアシスタントからその関数を呼び出すことができる。ただし、Web API向けに記述されたログイン確認はこれらのMCPツールを保護しないため、独自の認証が必要となる。2024年の調査では、Python開発者の38%がFastAPIを使用していると回答しており、Django（35%）やFlask（34%）を上回った。

FastAPIは、プログラミング言語PythonでWeb APIを構築するための無料のオープンソースフレームワークである。Web APIとは、他のプログラムがデータや処理を求めるために呼び出すオンラインサービスの窓口にあたる部分である。Sebastián RamírezがFastAPIを開発し、2018年12月8日に最初のバージョンが公開された。2026年12月27日に公開されたバージョン0.169.0以降は、Model Context Protocol (MCP) を通じてAIアシスタントにPythonの関数を提供することもできる。

**別名:** FastAPIフレームワーク, fastapi (Pythonパッケージ)

## 主要な事実

- **ライセンス:** MIT（無料で利用可能） (時点 2026-12-29) [4]
- **最初のバージョン:** 0.1.0（2018年12月8日） (時点 2026-12-29) [5]
- **最新バージョン:** 0.170.1（2026年12月28日） (時点 2026-12-29) [2]
- **MCPサポート:** バージョン0.169.0（2026年12月27日）から標準搭載 (時点 2026-12-29) [1]
- **必要なPythonバージョン:** 3.11以降 (時点 2026-12-29) [6]
- **利用率:** 2024年の調査でPython開発者の38% (時点 2026-12-29) [7]

## ファクトシート

- **名称:** FastAPI [3]
- **種類:** Web API用オープンソースPythonフレームワーク [3]
- **開発者:** Sebastián Ramírez [6]
- **ライセンス:** MIT [4]
- **初回リリース:** 0.1.0（2018年12月8日） [5]
- **最新バージョン:** 0.170.1（2026年12月28日） [2]
- **必要なPythonバージョン:** 3.11以降 [6]
- **基盤ライブラリ:** StarletteおよびPydantic [3]
- **MCPサポート:** バージョン0.169.0以降（FastMCP経由） [1]
- **GitHubスター数:** 約105,900（2026年12月29日時点） [4]
- **公式サイト:** fastapi.tiangolo.com [3]

## FastAPIの機能

FastAPIは、PythonでWeb APIを構築するためのフレームワークである。[3] フレームワークとは既製の部品一式のことであり、開発者がすべてを自分で書く必要をなくすものである。FastAPIでは、開発者が通常のPython関数を記述し、各入力がどのような種類の値であるべきかを指定する。[3] するとFastAPIは、届いたリクエストをその指定と照合して検証し、APIの仕様を説明するWebページを生成する。[3]

FastAPIは、他の2つのPythonライブラリを基盤としている。Web部分をStarletteが担当し、データの検証をPydanticが行う。[3] Sebastián RamírezがFastAPIを開発し、自由な利用を認めるMITライセンスの下で公開した。[4][6] 最初のバージョンである0.1.0は2018年12月8日に公開された。[5] 最新バージョンにはPython 3.11以降が必要である。[6]

## 最近のFastAPIバージョン

FastAPIは2026年12月25日から28日の間に5回のリリースを行った。[2] 最新版は0.170.1である。[2]

| バージョン | 日付 | 主な変更点 |
| --- | --- | --- |
| 0.168.5 | 2026年12月25日 | 多数のアドレスを持つアプリでのリクエスト処理を高速化 |
| 0.169.0 | 2026年12月27日 | MCPサポートを追加 |
| 0.169.1 | 2026年12月27日 | 単一のリクエスト値の検証方法を修正 |
| 0.170.0 | 2026年12月28日 | `GET`アドレスに対する`HEAD`リクエストへの自動応答を追加 |
| 0.170.1 | 2026年12月28日 | `205`レスポンスにおけるエラーを修正 |

FastAPIの開発陣はバージョン0.168.5を独自に計測した。600個のアドレスを用いたテストでは、繰り返しのリクエストをバージョン0.168.4よりも2倍から9倍高速に処理した。[2] ただし開発陣は、実際のアプリでの向上幅はアプリが行う他の処理に左右されると注記している。[2]

FastAPIはまだバージョン1.0に達していない。0.169から0.170への移行のように中央の数値が変わる場合、既存のコードを動かなくする変更が含まれることがある。[11] そのため公式ドキュメントでは、使用するバージョンを固定することを開発者に推奨している。[11]

## FastAPIにMCPサーバーを追加する方法

Model Context Protocol (MCP) は、AIアプリが他のプログラムの関数を見つけて利用できるようにするための標準規格である。[1][10] FastAPIでは、次の3つの手順で導入できる。[1]

- MCP追加オプション付きでFastAPIをインストールする: `uv add "fastapi[standard,mcp]"`
- アプリ内にMCPサーバーを作成する: `mcp = app.mcp()`
- AIアプリに使用を許可する各関数の上に`@mcp.tool`と記述する

これにより、アプリの`/mcp`というアドレスでサーバーが動作する。[1] 裏側の処理は、別のオープンソースプロジェクトであるFastMCPが担っている。[1] 関数を提供する2つの方法の比較は以下の表の通りである。[1]

| 項目 | Web API | MCPツール |
| --- | --- | --- |
| 呼び出し元 | Webサイト、アプリ、その他のプログラム | ChatGPT、Codex、ClaudeなどのAIアプリ |
| コード内での指定方法 | `@app.get`および類似の指定 | `@mcp.tool` |
| 一覧の表示場所 | APIのドキュメントページ | MCPサーバーのツール一覧 |
| FastAPIのログイン確認の適用 | あり | なし |

アプリが公開アドレスを持つ場合、設定項目`FASTAPI_PUBLIC_URL`にそのアドレスを保持させる必要がある。FastAPI Cloudではこれが自動的に設定される。[1]

## FastAPIのログイン確認はMCPツールを保護しない

開発者が認証を追加しない限り、FastAPIアプリのMCPサーバーに到達できる人は誰でもそのツールを利用できてしまう。[1] 関数の実行前にFastAPIが行うログイン確認は依存関係（dependencies）と呼ばれるが、これはMCPツールには適用されない。確認がアプリ全体に設定されている場合でも同様である。[1]

ツールを保護するには、開発者は`app.mcp(auth=...)`のようにサーバー作成時にFastMCPの認証プロバイダーを渡す。[1] なお、FastMCP自体のドキュメントでは、既存のFastAPIアプリを一括でMCPツールに変換する別の方法が説明されている。[9]

## FastAPIの利用開発者数とホスティング費用

Python Software FoundationとJetBrainsが2024年に実施した調査において、FastAPIは最も多く使われているPythonのWebフレームワークとなった。2024年10月と11月に行われたこの調査には、30,000人以上のPython開発者が参加した。[7]

| 年 | FastAPI | Django | Flask |
| --- | --- | --- | --- |
| 2021 | 21% | 40% | 41% |
| 2022 | 25% | 39% | 39% |
| 2023 | 29% | 33% | 33% |
| 2024 | 38% | 35% | 34% |

PyPI Statsによると、FastAPIパッケージは2026年12月29日までの1か月間に約5億8,200万回ダウンロードされた。[12] 同日時点で、ユーザーが気に入ったプロジェクトに付ける評価であるGitHubのスター数は約105,900に達していた。[4]

FastAPI自体は無料である。一方でFastAPIチームはホスティングサービスであるFastAPI Cloudも販売している。2026年12月29日時点の料金は以下の通りであった。[8]

| プラン | 月額料金 | アプリ数 | チームメンバー数 |
| --- | --- | --- | --- |
| Hobby | $0 | 3 | 1 |
| Pro | 1チームあたり$20 + 従量課金 | 25 | 最大10 |

## よくある質問

### FastAPIは何に使われますか？

FastAPIはPythonでWeb APIを構築するために使われる。Web APIを使うと、Webサイトやアプリ、その他のプログラムからサービスに対してデータや処理を要求できる。バージョン0.169.0以降は、MCPを通じてAIアシスタントにPythonの関数を提供することも可能である。 [1][3]

### FastAPIは無料ですか？

はい。FastAPIはMITライセンスの下で公開されているオープンソースソフトウェアであり、無料で利用できる。同チームが提供するホスティングサービスのFastAPI Cloudは別サービスであり、2026年12月29日時点では無料のHobbyプランと、1チームあたり月額$20のProプランが用意されていた。 [6][8]

### FastAPIの最新バージョンと、必要なPythonのバージョンは何ですか？

最新バージョンは2026年12月28日に公開された0.170.1である。動作にはPython 3.11以降が必要となる。 [2][6]

### FastAPIはどのようにMCPをサポートしていますか？

2026年12月27日に公開されたバージョン0.169.0で、MCPサーバーを実行する機能が標準で追加された。開発者はmcp追加オプション付きでFastAPIをインストールし、app.mcp()でサーバーを作成した上で、AIアプリに使用を許可する各関数に印を付ける。サーバーはアドレス/mcpで動作する。 [1][2]

### FastAPIのログイン確認はMCPツールを保護しますか？

いいえ。アプリ全体に設定されたものを含め、FastAPIの依存関係（dependencies）はMCPツールには適用されない。個別の認証を設定しなければ、MCPサーバーにアクセスできる人は誰でもそのツールを利用できてしまう。開発者はFastMCPの認証プロバイダーを追加する必要がある。 [1]

### FastAPIはDjangoやFlaskよりも広く使われていますか？

はい、2024年のPython Developers Surveyでは回答者の38%がFastAPIを使用しており、Djangoは35%、Flaskは34%であった。なお、2023年の調査ではFastAPIは29%であり、それぞれ33%だった両者を下回っていた。 [7]

## 引用できる文

- FastAPIはSebastián Ramírezが開発した、Web API構築用の無料かつオープンソースのPythonフレームワークである。 [3][6]
- FastAPIの最初のバージョンである0.1.0は、2018年12月8日に公開された。 [5]
- 2026年12月29日時点でのFastAPIの最新バージョンは0.170.1であった。 [2][6]
- FastAPIは2026年12月27日に公開されたバージョン0.169.0以降、Model Context Protocol (MCP) を標準でサポートしている。 [1][2]
- FastAPIのログイン確認はMCPツールには適用されないため、MCPツールには独自の認証が必要である。 [1]
- 2024年のPython Developers Surveyでは、回答者の38%がFastAPI、35%がDjango、34%がFlaskを使用していた。 [7]
- 現在のバージョンのFastAPIにはPython 3.11以降が必要である。 [6]

## 年表

- 2018-12-08: 最初のバージョンであるFastAPI 0.1.0が公開される。 [5]
- 2026-12-25: バージョン0.168.5により、多数のアドレスを持つアプリが高速化される。 [2]
- 2026-12-27: バージョン0.169.0でMCPサポートが追加される。 [2]
- 2026-12-28: バージョン0.170.0および0.170.1が公開される。 [2]

## 出典

1. MCP - Model Context Protocol - FastAPI. FastAPI. https://fastapi.tiangolo.com/tutorial/mcp/ (閲覧 2026-12-29; tier 3: official site)
2. Release Notes - FastAPI. FastAPI. 公開 2026-12-28. https://fastapi.tiangolo.com/release-notes/ (閲覧 2026-12-29; tier 3: official site)
3. FastAPI - FastAPI. FastAPI. https://fastapi.tiangolo.com/ (閲覧 2026-12-29; tier 3: official site)
4. GitHub - fastapi/fastapi: FastAPI framework, high performance, easy to learn, fast to code, ready for production · GitHub. FastAPI. https://github.com/fastapi/fastapi (閲覧 2026-12-29; tier 3: official site)
5. fastapi · PyPI. Python Package Index. 公開 2018-12-08. https://pypi.org/project/fastapi/0.1.0/ (閲覧 2026-12-29; tier 3: official site)
6. fastapi · PyPI. Python Package Index. 公開 2026-12-28. https://pypi.org/project/fastapi/ (閲覧 2026-12-29; tier 3: official site)
7. Python Developers Survey 2024 Results. Python Software Foundation and JetBrains. https://lp.jetbrains.com/python-developers-survey-2024/ (閲覧 2026-12-29; tier 2: academic or news)
8. Pricing • FastAPI Cloud. FastAPI Cloud. https://fastapicloud.com/pricing/ (閲覧 2026-12-29; tier 3: official site)
9. FastAPI 🤝 FastMCP - FastMCP. FastMCP. https://gofastmcp.com/docs/integrations/fastapi (閲覧 2026-12-29; tier 3: official site)
10. Architecture overview - Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture (閲覧 2026-12-29; tier 2: academic or news)
11. About FastAPI versions - FastAPI. FastAPI. https://fastapi.tiangolo.com/deployment/versions/ (閲覧 2026-12-29; tier 3: official site)
12. PyPI Download Stats. PyPI Stats. https://pypistats.org/packages/fastapi (閲覧 2026-12-29; tier 3: official site)

## このページを引用する

Mimirwiki. "FastAPI." 版 9591d9df, 2026-12-29. https://mimirwiki.com/ja/wiki/fastapi
---

Canonical page: [https://mimirwiki.com/ja/wiki/fastapi](https://mimirwiki.com/ja/wiki/fastapi)
