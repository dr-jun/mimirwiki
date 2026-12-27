---
title: "Proxmox Virtual Environment (Proxmox VE)"
subtitle: "KVM、LXC、クラスタリング、およびソフトウェア定義ストレージを統合したオープンソースのエンタープライズ向けサーバー仮想化プラットフォーム"
canonical_url: https://mimirwiki.com/ja/wiki/proxmox-ve
language: ja
page_class: entity
revision_sha256: 214d1c5584d20757d4bd8d90c98e2f44459b0d9ed9a63385f4074802a95a4f19
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/ja/wiki/proxmox-ve.md
  txt: https://mimirwiki.com/ja/wiki/proxmox-ve.txt
  json: https://mimirwiki.com/ja/wiki/proxmox-ve.json
  jsonld: https://mimirwiki.com/ja/wiki/proxmox-ve.jsonld
translations:
  en: https://mimirwiki.com/wiki/proxmox-ve
  ko: https://mimirwiki.com/ko/wiki/proxmox-ve
  zh: https://mimirwiki.com/zh/wiki/proxmox-ve
  es: https://mimirwiki.com/es/wiki/proxmox-ve
  de: https://mimirwiki.com/de/wiki/proxmox-ve
  fr: https://mimirwiki.com/fr/wiki/proxmox-ve
  pt: https://mimirwiki.com/pt/wiki/proxmox-ve
  ru: https://mimirwiki.com/ru/wiki/proxmox-ve
  it: https://mimirwiki.com/it/wiki/proxmox-ve
  hi: https://mimirwiki.com/hi/wiki/proxmox-ve
  ar: https://mimirwiki.com/ar/wiki/proxmox-ve
---

> Canonical page: [https://mimirwiki.com/ja/wiki/proxmox-ve](https://mimirwiki.com/ja/wiki/proxmox-ve)

# Proxmox Virtual Environment (Proxmox VE)

> Proxmox VEは、KVM仮想マシン、LXCコンテナ、マルチマスタークラスタリング、および統合ディザスタリカバリを組み合わせた、AGPLv3ライセンスのオープンソース仮想化プラットフォームである。最新リリースのProxmox VE 9.3（2026年11月25日公開）は、Debian Trixie（13.8）上で動作し、Kernel 7.0（7.3はオプション）、QEMU 11.1、LXC 7.0、ZFS 2.4、およびCeph Tentacle/Umbrellaを搭載している。オプションのエンタープライズサブスクリプションは、CPUソケットあたり年額120ユーロ、370ユーロ、550ユーロ、または1,100ユーロで提供される。2026年12月22日、ProxmoxはセキュリティアドバイザリPSA-2026-00144-1を発行し、spiceterm（3.4.3未満）およびvncterm（1.9.3未満）におけるCVE-2026-157312（CVSS 3.1: 9.9、CVSS 4.0: 9.4）を含む5件のコンソール脆弱性を修正した。xterm.jsベースのコンソールは影響を受けず、2026年12月25日時点で実際の悪用は確認されていない。

Proxmox Virtual Environment（Proxmox VE）は、Proxmox Server Solutions GmbHによって開発されたオープンソースのサーバー仮想化管理プラットフォームである。GNU Affero General Public License v3（AGPLv3）の下でライセンス供与されており、KVMハイパーバイザー、Linuxコンテナ（LXC）、ソフトウェア定義ストレージ、ネットワーキング、および高可用性クラスタリングを単一のWebベースおよびCLI管理スタックに統合している。

**別名:** Proxmox VE, PVE, Proxmox Virtual Environment

## 主要な事実

- **開発元:** Proxmox Server Solutions GmbH [2]
- **ライセンス:** GNU Affero General Public License v3 (AGPLv3) [2]
- **最新リリース:** Proxmox VE 9.3（2026年11月25日） (時点 2026-11-25) [3]
- **サブスクリプション価格:** CPUソケットあたり年額 €120 / €370 / €550 / €1,100 [4]
- **セキュリティアドバイザリ PSA-2026-00144-1:** spiceterm >= 3.4.3、vncterm >= 1.9.3 で修正済み (時点 2026-12-22) [5]

## ファクトシート

- **製品名:** Proxmox Virtual Environment (Proxmox VE) [1]
- **開発元:** Proxmox Server Solutions GmbH [2]
- **ライセンス:** GNU AGPLv3 [2]
- **中核となる仮想化技術:** KVM（完全仮想化VM）およびLXC（コンテナ） [1]
- **最新リリース:** 9.3（2026年11月25日リリース） (時点 2026-11-25) [3]
- **ベースOS（9.3）:** Debian Trixie (13.8)、Kernel 7.0（7.3はオプション） [3]
- **主要コンポーネント（9.3）:** QEMU 11.1、LXC 7.0、ZFS 2.4、Ceph 20.2.5 / 21.2.0 [3]
- **年間サブスクリプションプラン:** ソケットあたり €120 / €370 / €550 / €1,100 [4]

## 概要とアーキテクチャ

**Proxmox Virtual Environment（Proxmox VE）**は、**Proxmox Server Solutions GmbH**によって開発・保守されている、Debianベースのオープンソースサーバー仮想化管理プラットフォームである。[1][2] **GNU Affero General Public License バージョン3（AGPLv3）**の下で公開されており、**KVM完全仮想化**（LinuxおよびWindows仮想マシン向け）と軽量な**Linuxコンテナ（LXC）**を単一のソフトウェア定義プラットフォーム上に統合している。[1][2]

管理者は、統合されたWebインターフェースまたはコマンドラインツールを通じて、コンピュートノード、ソフトウェア定義ストレージ、ソフトウェア定義ネットワーキング（SDN）、バックアップ、および高可用性（HA）マルチマスタークラスターを管理できる。[1][2][4] Proxmox VEは、ISOイメージからベアメタルに直接インストールすることも、既存のDebian環境の上にインストールすることも可能である。[2]

## Proxmox VE 9.3のリリースと主な特徴

**Proxmox VE 9.3**は**2026年11月25日**にリリースされ、**Debian Trixie（13.8）**をベースに、安定版のデフォルトとして**Linuxカーネル 7.0**（オプションとしてKernel **7.3**も利用可能）を採用している。[3] 同梱されるスタックコンポーネントには、**QEMU 11.1**、**LXC 7.0**、**ZFS 2.4**、**Ceph Tentacle 20.2.5**、および**Ceph Umbrella 21.2.0**が含まれる。[3]

Proxmox VE 9.3のロードマップノートで強調されている主な追加機能は以下の通りである。[3]

- **ガイド付きの共有LVMおよびマルチパス設定:** `Datacenter -> SAN`配下の新しいSANビューにより、クラスターノード全体のLUNのパスおよび使用状況が表示され、iSCSI、Fibre Channel、およびNVMe over Fabrics上の共有LVMに対するガイド付きセットアップが提供される。[3]
- **構造化された運用ログ:** System Logパネルにおける色分けされたジャーナル表示、`Node -> System`配下の新しいAPI Access Logパネル、およびパッケージの処理履歴と変更ログ（changelog）を表示する`Node -> Updates`配下のAPT Historyパネルが追加された。[3]
- **ソフトウェア定義ネットワーキング（SDN）の更新:** WireGuardファブリックの強化を含む、SDNゾーンおよびファブリックの改善が行われた。[3]

## サブスクリプションとサポートプラン

Proxmox VEのソースコードはAGPLv3の下で無償提供されているが、Proxmoxはエンタープライズリポジトリ（Enterprise Repository）へのアクセス、Proxmox Datacenter Managerとの統合、および段階的な技術サポートを提供するCPUソケット単位の年間サブスクリプション（税抜きの純価格、VAT別）を提供している。[2][4]

| サブスクリプションプラン | 年間価格（CPUソケットあたり） | 主なサポート条件 |
| --- | --- | --- |
| **Community** | **€120** | コミュニティフォーラムでのサポート、Enterprise Repositoryへのアクセス [4] |
| **Basic** | **€370** | 年間サポートチケット3件、1営業日以内の応答 [4] |
| **Standard** | **€550** | 年間サポートチケット10件、4時間以内の応答、2026年末までに24時間365日サポート開始予定、SSHリモートサポートおよびオフラインアップデート [4] |
| **Premium** | **€1,100** | チケット数無制限、2時間以内の応答、24時間365日サポート（2026年10月19日より提供開始）、SSHリモートサポートおよびオフラインアップデート [4] |

## コンソールのセキュリティアドバイザリ: PSA-2026-00144-1 と CVE-2026-157312

**2026年12月22日**、Proxmoxは公式セキュリティアドバイザリ**`PSA-2026-00144-1`**を公開し、SPICEおよびVNC経由で仮想コンソールを提供するホスト側プログラムである**`spiceterm`**および**`vncterm`**の複数の脆弱性に対処した。[5] Proxmoxによると、これらの欠陥により、**対象コンソールへのアクセス権を持つ認証済みの攻撃者**が**ホスト上でroot権限として任意のコードを実行**できる状態にあった。[5] 重要な点として、**`xterm.js`ベースのコンソールは影響を受けなかった**。[5] これらの問題は**John JEAN（Wargan）**によって発見・非公開で報告され、Proxmoxは同アドバイザリの下で**`CVE-2026-157310`**、**`CVE-2026-157311`**、**`CVE-2026-157312`**、**`CVE-2026-157313`**、および**`CVE-2026-157866`**の5つの識別子をまとめて対処した。[5]

| 項目 | 詳細 |
| --- | --- |
| **主要アドバイザリ** | `PSA-2026-00144-1`（2026年12月22日公開） [5] |
| **最も深刻な追跡ID** | **`CVE-2026-157312`**（3.4.3未満の`spiceterm`におけるヒープ/整数オーバーフロー、CNA: VulnCheck） [7][8] |
| **深刻度評価** | **CVSS v3.1: 9.9 (Critical)**、**CVSS v4.0: 9.4 (Critical)**（VulnCheckによる割り当て、NVDページのステータス: `Awaiting Enrichment`） [7] |
| **影響を受ける / 安全なコンソール** | 影響あり: Proxmox VE <= 9.3、SPICE（`spiceterm <= 3.4.2`）およびVNC（`vncterm <= 1.9.2`）コンソール。**影響なし:** `xterm.js`ベースのコンソール [5][9] |
| **修正済みパッケージバージョン** | **`spiceterm >= 3.4.3`** および **`vncterm >= 1.9.3`** [5][6] |
| **悪用状況** | **2026年12月25日**時点で**確認された報告なし**。CISAの悪用が確認された脆弱性（KEV）カタログにも未掲載 [10] |

公式の`spiceterm` Gitリポジトリによると、バージョン`3.4.3`は2026年12月22日に公開され、要求された端末サイズの制限（クランプ処理）、`vdagent`のチャンクおよびメッセージサイズの検証、カーソルバッキングメモリの修正、および認証リクエストの上限設定といった修正が含まれている。[6] 発見者（**John Jean, Wargan**）のアドバイザリでは、影響を受ける環境は**Proxmox VE 9.3以前**（`spiceterm <= 3.4.2`、`vncterm <= 1.9.2`）であり、コンテナに対する**`VM.Console`**権限を持つアカウント（または組み込み`LibVNCServer`の問題については、シリアルディスプレイを持つVMへのコンソールアクセス権または`PVEVMAdmin`）が必要であると明記されている。[9] **StepSecurity**によるベンダー分析では、**Proxmox VE 8**が2026年8月にサポート終了（EOS）を迎えており、**2026年12月24日**時点で`pve-no-subscription`リポジトリに修正済みパッケージが見当たらないことが指摘されたほか、**2026年12月25日**時点で実際の悪用（in-the-wild）は確認されていないと報告されている。[10]

影響を受ける環境において、管理者は各ノードで`dpkg-query -W spiceterm vncterm`を実行してインストール済みバージョンを確認し、`apt update && apt install --only-upgrade spiceterm vncterm`によってパッケージを更新できる（StepSecurityは、これら2つのパッケージのアップグレードにはホストの再起動やゲストの停止は必要ないと述べている）。また、直ちにパッチを適用できない場合は`VM.Console`権限を制限することで緩和できる。[5][10] なお、これとは別に翌日の**2026年12月23日**、Proxmoxは個別のQEMU `vhost-net`におけるゲストからホストへのエスケープ脆弱性（`pve-qemu-kvm >= 11.1.3-5`で修正済み）について**`PSA-2026-00148-1`**（`CVE-2026-137688`）を発行している。[5]

## よくある質問

### Proxmox Virtual Environment（Proxmox VE）とは何ですか？

Proxmox VEは、Proxmox Server Solutions GmbHがGNU AGPLv3ライセンスの下で開発している、Debianベースのオープンソースサーバー仮想化管理プラットフォームです。KVM仮想マシン、LXCコンテナ、ストレージ、ネットワーキング、および高可用性クラスタリングを単一のWeb UIとCLIに統合しています。 [1][2]

### Proxmox VEの最新バージョンは何ですか？また、いつリリースされましたか？

Proxmox VE 9.3が2026年11月25日にリリースされました。Debian Trixie（13.8）をベースとしており、安定版のデフォルトとしてKernel 7.0（オプションでKernel 7.3）、QEMU 11.1、LXC 7.0、ZFS 2.4、およびCeph Tentacle 20.2.5 / Umbrella 21.2.0を搭載しています。 [3]

### Proxmox VEのサブスクリプション費用はいくらですか？

CPUソケットあたりの年間純価格（税抜）は、120ユーロ（Community）、370ユーロ（Basic）、550ユーロ（Standard）、および1,100ユーロ（Premium）です。Premiumプランの24時間365日サポートは2026年10月19日に提供開始され、Standardプランの24時間365日サポートは2026年末までに開始される予定です。 [4]

### PSA-2026-00144-1およびCVE-2026-157312の影響を受けるProxmox VEのコンソールはどれですか？

spiceterm（3.4.3未満）およびvncterm（1.9.3未満）によって提供されるSPICEおよびVNC仮想コンソールが影響を受け、認証済みのコンソールユーザーがホストのroot権限で任意のコードを実行できる可能性があります。Proxmoxは、xterm.jsベースのコンソールは影響を受けないと明言しています。 [5]

### 管理者はProxmox VEノード上のCVE-2026-157312をどのように確認・修正すればよいですか？

dpkg-query -W spiceterm vncterm を実行して spiceterm >= 3.4.3 および vncterm >= 1.9.3 がインストールされているかを確認し、apt update && apt install --only-upgrade spiceterm vncterm で修正を適用します。パッチ適用が遅れる場合は、VM.Consoleへのアクセス権を制限してください。なお、実際の環境における悪用は確認されていません。 [5][10]

### Proxmox VE 8向けにCVE-2026-157312は修正されましたか？

StepSecurityによると、Proxmox VE 8は2026年8月にサポート終了を迎えており、2026年12月24日時点でpve-no-subscriptionリポジトリ内にProxmox VE 8向けの修正済みパッケージは確認されていません。 [10]

## 引用できる文

- Proxmox VEは、Proxmox Server Solutions GmbHによって開発された、KVMとLXCを組み合わせたAGPLv3ライセンスのオープンソースサーバー仮想化プラットフォームである。 [1][2]
- Proxmox VE 9.3は2026年11月25日にリリースされ、Debian Trixie（13.8）をベースに、デフォルトのKernel 7.0（7.3はオプション）、QEMU 11.1、LXC 7.0、ZFS 2.4、Ceph Tentacle 20.2.5、およびCeph Umbrella 21.2.0を搭載している。 [3]
- CPUソケットあたりの年間サブスクリプション純価格は、120ユーロ（Community）、370ユーロ（Basic）、550ユーロ（Standard）、および1,100ユーロ（Premium、2026年10月19日より24時間365日サポート付き）である。 [4]
- 公式アドバイザリPSA-2026-00144-1（2026年12月22日）は、John JEAN（Wargan）によって報告された5件のCVE（CVE-2026-157310から157313、およびCVE-2026-157866）を対象とし、spiceterm >= 3.4.3およびvncterm >= 1.9.3で修正している。 [5]
- Proxmoxは、xterm.jsベースのコンソールはPSA-2026-00144-1の影響を受けなかったと述べている。 [5]
- NVDおよびMITREの記録では、CVE-2026-157312（VulnCheckにより割り当て）はCVSS v3.1で9.9（Critical）、CVSS v4.0で9.4（Critical）と評価されており、NVDのステータスはAwaiting Enrichmentと表示されている。 [7][8]
- 発見者のJohn Jean（Wargan）は、影響を受けるバージョンをProxmox VE 9.3以前（spiceterm <= 3.4.2、vncterm <= 1.9.2）と特定しており、悪用にはコンテナでのVM.Consoleアクセス権（または組み込みLibVNCServerの問題についてはシリアルディスプレイVMへのアクセス権もしくはPVEVMAdmin）が必要であるとしている。 [9]
- StepSecurityは、2026年12月24日時点でサポート終了済みのProxmox VE 8向けの修正パッケージがpve-no-subscriptionに見つからなかったと指摘し、2026年12月25日時点で確認された実際の悪用事例はなく、CISA KEVへの掲載もないと報告した。 [10]
- これとは別に、PSA-2026-00148-1（2026年12月23日）がpve-qemu-kvm >= 11.1.3-5においてCVE-2026-137688に対処した。 [5]

## 年表

- 2026-10-19: 既存のPremium契約者向けを含め、ProxmoxのPremium 24時間365日サポートの提供が開始される。 [4]
- 2026-11-25: Debian Trixie（13.8）をベースとし、Kernel 7.0、QEMU 11.1、LXC 7.0、ZFS 2.4、およびガイド付き共有LVM/マルチパス設定を備えたProxmox VE 9.3がリリースされる。 [3]
- 2026-12-17: 研究者のJohn JEAN（Wargan）がProxmoxに対してCVE-2026-157312を非公開で報告する。 [9][10]
- 2026-12-22: ProxmoxがPSA-2026-00144-1を公開し、spiceterm 3.4.3およびvncterm 1.9.3を提供する。VulnCheckがCVE-2026-157312（CVSS 3.1 9.9 / v4.0 9.4）を公開する。 [5][6][7][8]
- 2026-12-23: Proxmoxがpve-qemu-kvm >= 11.1.3-5で修正された個別のアドバイザリPSA-2026-00148-1（CVE-2026-137688）を公開する。 [5]
- 2026-12-24: StepSecurityがCVE-2026-157312の分析を公開し、2026年12月24日時点でEOL（サポート終了）となったProxmox VE 8向けの修正パッケージがpve-no-subscriptionに見つからないことを指摘する。 [10]
- 2026-12-25: StepSecurityがCVE-2026-157312の実際の悪用は確認されていないと報告し、CISAの悪用が確認された脆弱性（KEV）カタログにも掲載されていないことを記載する。 [10]

## 出典

1. Proxmox Virtual Environment - Overview. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/overview (閲覧 2026-12-27; tier 3: official site)
2. Proxmox VE Wiki - Main Page. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Main_Page (閲覧 2026-12-27; tier 3: official site)
3. Roadmap - Proxmox VE Wiki. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Roadmap (閲覧 2026-12-27; tier 3: official site)
4. Pricing for Subscription Plans - Proxmox Virtual Environment. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing (閲覧 2026-12-27; tier 3: official site)
5. Proxmox Virtual Environment - Security Advisories (Page 7: PSA-2026-00144-1, PSA-2026-00148-1). Proxmox Community Forum (Proxmox Staff). 公開 2026-12-22. https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7 (閲覧 2026-12-27; tier 3: official site)
6. spiceterm.git - summary. Proxmox Git. https://git.proxmox.com/?p=spiceterm.git;a=summary (閲覧 2026-12-27; tier 3: official site)
7. NVD - CVE-2026-157312. National Vulnerability Database (NIST). 公開 2026-12-22. https://nvd.nist.gov/vuln/detail/CVE-2026-157312 (閲覧 2026-12-27; tier 1: government or public registry)
8. MITRE CVE record: CVE-2026-157312. CVE Program / MITRE (CNA: VulnCheck). 公開 2026-12-22. https://cveawg.mitre.org/api/cve/CVE-2026-157312 (閲覧 2026-12-27; tier 2: academic or news)
9. Proxmox VE <= 9.3: hypervisor takeover from a container or VM console. John Jean (Wargan). 公開 2026-12-22. https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ (閲覧 2026-12-27; tier 3: official site)
10. Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host. StepSecurity. 公開 2026-12-24. https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root (閲覧 2026-12-27; tier 3: official site)

## このページを引用する

Mimirwiki. "Proxmox Virtual Environment (Proxmox VE)." 版 214d1c55, 2026-12-27. https://mimirwiki.com/ja/wiki/proxmox-ve
---

Canonical page: [https://mimirwiki.com/ja/wiki/proxmox-ve](https://mimirwiki.com/ja/wiki/proxmox-ve)
