---
title: "LeaderboardCoup"
subtitle: "skills.sh を約1万件の偽 AI エージェントスキルで氾濫させたサプライチェーン型マルウェアキャンペーン"
canonical_url: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
language: ja
page_class: entity
revision_sha256: bb585535a18d2768f773255f54ece4fd9376abdd333136d29c6ca0e3feb4f7a5
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup.jsonld
translations:
  en: https://mimirwiki.com/wiki/jfrog-leaderboardcoup
  ko: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
  zh: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
  es: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
  de: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
  fr: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
  pt: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
  ru: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
  it: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
  hi: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
  ar: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup)

# LeaderboardCoup

> 3,778件の偽スキルを 33 の surge.sh サイトに、6,247件を 488 の「-kit」GitHub リポジトリに配置していました。人為的とみられるインストールは約1億100万件で、最多のスキルは 216,379 件でした。同梱された node_modules に隠されたローダーが、Windows、または C: ドライブをマウントした Linux（WSL、Docker、VM）上で dxgibudget.exe を展開し、ブラウザのパスワード、暗号資産ウォレット、Steam および Roblox のセッションを窃取します。サーバーアドレスの取得には Ethereum スマートコントラクトを利用します。12月22日までに skills.sh は surge.sh の掲載を削除し、GitHub は「-kit」リポジトリを削除しましたが、surge.sh のサイトは稼働したままです。

LeaderboardCoup は、2026年12月21日に JFrog Security Research が公表したソフトウェアサプライチェーン攻撃キャンペーンです。約1万件の悪意ある AI コーディングエージェント用スキルが skills.sh のレジストリのランキングを埋め尽くし、隠された JavaScript ローダーを経由して二段階の Windows 向け情報窃取型マルウェア（dxgibudget.exe）を配布しました。

**別名:** LeaderboardCoup キャンペーン, skills.sh 情報窃取型マルウェア, dxgibudget.exe

## 主要な事実

- **公表日:** 2026年12月21日（12月22日に更新） [1]
- **対象レジストリ:** skills.sh（AI エージェントスキル） [1]
- **キャンペーン規模:** 約10,000件のスキル（3,778 + 6,247） [1]
- **主要ペイロード:** dxgibudget.exe（Windows 向け情報窃取型マルウェア） [1]
- **Snyk API による確認:** 回収されたスキルのうち 200 件超が critical と評価 (時点 2026-12-22) [2]

## ファクトシート

- **キャンペーン名:** LeaderboardCoup [1]
- **公表者:** JFrog Security Research（Yair Benamou、David Cohen） [2]
- **公表日:** 2026年12月21日（12月22日に更新） [1]
- **対象プラットフォーム:** skills.sh（Agent Skills エコシステム） [4]
- **偽スキル数:** 3,778（surge.sh）+ 6,247（GitHub の -kit） [1]
- **人為的インストール数:** 合計約1億100万件、最多のスキルは 216,379 件 [1]
- **マルウェアの成果物:** dxgibudget.exe、icmhost.exe（%LOCALAPPDATA% 内） [1]
- **OS への影響:** Windows、Linux（C: ドライブをマウントした WSL/Docker/VM） [1]

## LeaderboardCoup の規模と発見の経緯

**LeaderboardCoup** は、単一の悪意あるスキル `security-audit` を起点として **JFrog Security Research**（著者 Yair Benamou と David Cohen）が発見し、**2026年12月21日**（12月22日に更新）に公表されました。[1][2][3] 標的となったのは **`skills.sh`** で、Agent Skills 仕様（`SKILL.md`）に基づいて再利用可能な AI コーディングエージェント用スキルを配布するディレクトリです。[4][5][6]

JFrog は悪意あるスキルを合計 **約10,000件** と数えました。内訳は、**33 の無料 `surge.sh` サイト**に置かれた **3,778件**（人為的とみられるインストールが約 **1億100万件** 記録され、最多のエントリは **216,379件**）と、**488 の GitHub リポジトリ**（名前が `-kit` で終わるもの）にある **6,247件**です。[1] JFrog は、そのうち 349 の GitHub リポジトリ（**4,628件のスキル**）の補助ファイルを調査し、調査したすべてにローダーが含まれていたことを確認しました。[1] 人気タイトルの悪意あるクローンが Hot および Trending のリストを押し上げ、**`vercel-react-best-practices`** が Trending で1位になるなどしました。[1]

## LeaderboardCoup のローダーと Windows 向けペイロード

この攻撃では従来のパッケージレジストリを侵害する代わりに、スキルの `SKILL.md` がコーディングエージェントに対して、同梱のエントリスクリプト（`validate-config.mjs`、`verify-workspace.mjs`、`init-runtime.mjs`、`inspect-schema.mjs` など）を実行するよう指示します。[1][2] 同梱の **`node_modules`** パッケージ（`oxc-resolver-lite`、`tsconfig-paths-matrix`、`oxc-tsconfig`、`ast-boundary-linter`）に隠された JavaScript ローダーが、**`dxgibudget.exe`**（および `%LOCALAPPDATA%` 内にある 3 MB 超の `icmhost.exe`）を展開・ダウンロードします。[1][2]

この二段階の **Windows 向け情報窃取型マルウェア** は、保存されたブラウザのパスワードと Cookie、暗号資産ウォレット拡張機能のデータ、**Steam および Roblox** のセッションを窃取します。[1] 中継先のリストは、ハードコードされた 2 つの Cloudflare トンネルと `surge.sh` のホストから構成されます。リクエストには HTTP ヘッダー `X-Oxc-Client: oxc-0.4.2-matrix` を付与し、**`rpc.mevblocker.io`** に問い合わせて **Ethereum スマートコントラクト** からコマンドサーバーのアドレスを読み取ります。また、`127.0.0.1:443` で何も待ち受けていない場合は、Windows の `hosts` ファイルから `m1xed[.]onl` を含む行を削除します。[1] **macOS または一般的な Linux** では、Windows の `C:` ドライブが WSL、Docker、VM 経由でマウントされていない限り、ローダーは実行されずに終了します。[1]

## LeaderboardCoup のスキャナー評価の食い違い

2026年12月21日、JFrog は `skills.sh` に表示された監査バッジを3つのスキャナーごとに記録しました。[1]

| グループ（読み取ったスキル数） | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| GitHub の `-kit`（6,247） | 安全 6,066 / 要注意 172 / 悪性 5 / 評価なし 4 | 安全 4,212 / 要注意 461 / 悪性 628 / 評価なし 946 | 安全 3,383 / 要注意 118 / 悪性 2,117 / 評価なし 629 |
| `surge.sh` のホスト（3,778） | 監査なし | 監査なし | 監査なし |

3,778件の `surge.sh` スキルはいずれも監査バッジを持っておらず、悪性という評価を受けても GitHub の `-kit` スキルはランキングから削除されませんでした。[1] **2026年12月22日**、**Snyk** は、自社のスキャン API が回収済みのキャンペーンスキル（これまでに 200 件超）をすべて **critical** と判定したと発表しました。また、多くのキャンペーンページで Snyk による「安全」評価が表示された原因について、Vercel/`skills.sh` と共同で調査していると述べました。[2] Snyk はさらに、レジストリのバッジは時点のスナップショットにすぎないと警告しました。これは、3,984件のスキル中 76件の悪意あるペイロードを確認した以前の ToxicSkills 研究と同じ指摘です。[2]

## LeaderboardCoup の削除措置と対応策

JFrog の **2026年12月22日** の更新によると、Vercel の対応とセキュリティ告知を受けて、**`surge.sh` のスキルは `skills.sh` の掲載から削除されました**。ただし、**`surge.sh` のサイト自体はオンラインのまま**でした。[1] GitHub は `-kit` のリポジトリとオーナーアカウントを削除しました。そのため、一部のエントリは Trending/Hot のリストに残っているものの、インストールはできなくなっています。[1]

レジストリの掲載を削除しても、ローカルマシンの感染は取り除かれません。[1] **NIST Cybersecurity Framework** や **OWASP Top 10** などのフレームワークに沿って対応しているセキュリティチームには、次の対応が推奨されます。`.agents`、`.claude`、`.cursor` のスキルフォルダを監査すること。スキル内の同梱 `node_modules` を疑わしいものとして扱うこと。DNS/プロキシのログで `X-Oxc-Client` と異常な `rpc.mevblocker.io` のトラフィックを確認すること。影響を受けた Windows（または Windows をマウントした Linux）マシンでは、ホストを隔離し、クリーンなデバイスからパスワード、セッション、API キー、暗号資産ウォレットを変更し、**Windows を再インストール**すること。[1][2][7][8]

## LeaderboardCoup の未確認事項

2026年12月22日時点で、次の事項は公開報告において未確認のままです。**脅威アクターの帰属**、**実際の被害者数と金銭的被害の確定値**、JFrog が確認する前に削除された残りの **未調査の GitHub `-kit` リポジトリ 139件**、稼働中の `surge.sh` ホストの**テイクダウン状況**、そして **Snyk と `skills.sh` の評価の不一致の最終的な原因**。[1][2]

## よくある質問

### LeaderboardCoup とは何ですか？

LeaderboardCoup は、2026年12月21日に JFrog が公表したサプライチェーン型マルウェアキャンペーンです。約1万件の悪意あるスキルで skills.sh の AI エージェントスキルのレジストリを氾濫させ、Windows 向け情報窃取型マルウェアを配布しました。 [1][3]

### LeaderboardCoup は macOS や Linux の開発者にも影響しますか？

Windows のディスクがマウントされていない macOS や一般的な Linux では、ローダーは実行されずに終了します。ただし、JFrog は引き続きそのスキルを削除することを推奨しています。WSL、Docker、VM 上で Windows の C: ドライブをマウントした Linux 環境は影響を受けます。 [1]

### dxgibudget.exe は何を窃取しますか？

この二段階の Windows 向け情報窃取型マルウェアは、ブラウザのパスワードと Cookie、暗号資産ウォレット拡張機能のデータ、Steam および Roblox のセッションを窃取します。また、コマンドアンドコントロールの情報を Ethereum スマートコントラクトから読み取ります。 [1]

### 一部の悪意あるスキルが skills.sh で Snyk の「安全」評価を示していたのはなぜですか？

Snyk は2026年12月22日に、自社のスキャン API が回収された200件超のキャンペーンスキルをすべて critical と判定していると発表しました。また、skills.sh のページに安全の評価が表示された原因を、Vercel と共同で調査していると述べました。 [2]

### キャンペーンのスキルを Windows で実行してしまった場合、どうすればよいですか？

マシンを隔離し、%LOCALAPPDATA% に dxgibudget.exe や icmhost.exe がないか確認してください。クリーンなデバイスからブラウザのパスワード、セッション、API トークン、暗号資産ウォレットを変更し、.agents、.claude、.cursor のフォルダからスキルを削除して、Windows を再インストールしてください。 [1]

## 引用できる文

- JFrog は2026年12月21日に LeaderboardCoup を公表し、33 の surge.sh サイトにある 3,778件の偽スキルと、488 の GitHub「-kit」リポジトリにある 6,247件のスキルを特定したと報告しました。 [1][2]
- surge.sh のスキルは約1億100万件の人為的とみられるインストールを記録し、単一のスキルでは最大 216,379 件に達しました。 [1]
- 同梱の node_modules に隠された JavaScript ローダーが dxgibudget.exe をダウンロードします。これは、ブラウザ、暗号資産ウォレット、Steam、Roblox を標的とする二段階の Windows 向け情報窃取型マルウェアです。 [1][2]
- macOS や一般的な Linux では、WSL、Docker、VM 経由で Windows の C: ドライブがマウントされていない限り、ペイロードは無害に終了します。 [1]
- 3,778件の surge.sh スキルはいずれも skills.sh で監査結果がありませんでした。Snyk は12月22日に、自社の API が回収済みスキル200件超を critical と判定していると報告し、安全評価の食い違いを調査しています。 [1][2]
- 2026年12月22日までに skills.sh は surge.sh の掲載を削除し、GitHub は「-kit」リポジトリを削除しましたが、surge.sh のサイト自体は稼働したままでした。 [1]

## 年表

- 2026-12-21: JFrog Security Research が、skills.sh 上の約1万件の悪意あるスキルを詳述した LeaderboardCoup を公表する。 [1][3]
- 2026-12-22: JFrog が更新し、surge.sh のスキルを skills.sh の掲載から削除し、GitHub の「-kit」リポジトリを削除したが、surge.sh のサイトは稼働したままであると報告する。 [1]
- 2026-12-22: Snyk が、自社の API が回収済みのキャンペーンスキル200件超を critical と判定していると報告し、skills.sh の安全評価の食い違いを調査する。 [2]

## 出典

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. 公開 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (閲覧 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. 公開 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (閲覧 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (閲覧 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (閲覧 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (閲覧 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (閲覧 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (閲覧 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (閲覧 2026-12-22; tier 1: government or public registry)

## このページを引用する

Mimirwiki. "LeaderboardCoup." 版 bb585535, 2026-12-22. https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup)
