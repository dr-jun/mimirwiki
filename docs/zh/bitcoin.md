---
title: "比特币"
subtitle: "由工作量证明和数字签名保障的去中心化点对点支付网络及其原生数字资产"
canonical_url: https://mimirwiki.com/zh/wiki/bitcoin
language: zh
page_class: concept
revision_sha256: f8fc44d9c8b4c559c7218e0b9770dacdf1728ca8416995c123c8b4be4e89f3d7
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/bitcoin.md
  txt: https://mimirwiki.com/zh/wiki/bitcoin.txt
  json: https://mimirwiki.com/zh/wiki/bitcoin.json
  jsonld: https://mimirwiki.com/zh/wiki/bitcoin.jsonld
translations:
  en: https://mimirwiki.com/wiki/bitcoin
  ko: https://mimirwiki.com/ko/wiki/bitcoin
  ja: https://mimirwiki.com/ja/wiki/bitcoin
  es: https://mimirwiki.com/es/wiki/bitcoin
  de: https://mimirwiki.com/de/wiki/bitcoin
  fr: https://mimirwiki.com/fr/wiki/bitcoin
  pt: https://mimirwiki.com/pt/wiki/bitcoin
  ru: https://mimirwiki.com/ru/wiki/bitcoin
  it: https://mimirwiki.com/it/wiki/bitcoin
  hi: https://mimirwiki.com/hi/wiki/bitcoin
  ar: https://mimirwiki.com/ar/wiki/bitcoin
---

> Canonical page: [https://mimirwiki.com/zh/wiki/bitcoin](https://mimirwiki.com/zh/wiki/bitcoin)

# 比特币

> 比特币（BTC）于2008年提出，是一种去中心化的点对点支付网络及其原生数字资产。它通过基于哈希的工作量证明防止双重支付，并用椭圆曲线数字签名验证支出授权，包括基于 secp256k1 的 ECDSA 和 BIP 340 Schnorr 签名。2026年12月，市场担忧人工智能发现的密码学弱点，比特币遭遇大幅抛售。OpenAI 和 Anthropic 均未指出比特币的签名方案受到影响，开发者仍在讨论 BIP 360 等旨在降低风险的软分叉草案。

比特币（BTC）指一种去中心化的点对点电子支付网络及其原生数字资产。中本聪（Satoshi Nakamoto）在2008年10月31日发布的白皮书中提出了这一系统，旨在让用户无需依赖中央发行机构或可信中介即可直接进行在线交易。

**别名:** BTC, 比特币网络

## 关键事实

- **白皮书发布日期:** 2008-10-31（中本聪） [1]
- **共识机制:** 基于哈希的工作量证明 [1]
- **签名方案:** ECDSA 和 BIP 340 Schnorr（secp256k1） [3]
- **Taproot 标准:** BIP 341（隔离见证第 1 版，已部署） [4]
- **量子计算风险缓解草案:** BIP 360 P2MR（草案，2024-12-18 获分配编号） [5]

## 事实摘要

- **交易代码／单位:** BTC（细分单位：聪，satoshi） [2]
- **原作者:** 中本聪 [1]
- **白皮书日期:** 2008-10-31 [1]
- **记账模型:** 未花费交易输出（UTXO） [2]
- **椭圆曲线:** secp256k1 [3]
- **已部署的签名相关比特币改进提案:** BIP 340（Schnorr）、BIP 341（Taproot） [3]
- **风险缓解提案草案:** BIP 360（支付给默克尔根，Pay-to-Merkle-Root，P2MR） [5]
- **升级方式:** 通过比特币改进提案（BIP）规定的软分叉升级共识规则 [4]

## 比特币的架构、工作量证明与 UTXO 模型

2008年10月31日，中本聪提出比特币，将其设计为一种依赖密码学证明而非金融中介的点对点电子现金系统。[1] 为了在没有中央机构的情况下防止双重支付，网络为交易加上时间戳，并将其记入由采用基于哈希的工作量证明的区块组成、不断延长的链中。修改链上的记录需要重新完成相应的计算工作。[1]

在协议层面，比特币交易以先前的未花费交易输出（UTXO）作为输入并将其消耗，以此花费以聪计量的资金，同时创建由设有花费条件的公钥脚本锁定的新输出。[2] 花费者提供满足相应花费条件的有效签名脚本，即可解锁输出。交易的 4 字节版本号允许引入新的验证规则，同时保持旧交易有效。[2]

## 比特币的椭圆曲线签名与 Taproot 规则

比特币传统上使用基于 secp256k1 椭圆曲线的椭圆曲线数字签名算法（ECDSA），并结合 SHA-256 哈希来验证交易。[3] 为了提高可证明的安全性、不可延展性和效率，比特币改进提案（BIP）340 规定了基于 secp256k1 的 64 字节 Schnorr 签名标准。该提案于2020年1月19日获分配编号，现已部署。[3]

BIP 341（Taproot，已部署）通过软分叉在共识层引入隔离见证第 1 版（SegWit v1）的花费规则，将 BIP 340 的 Schnorr 签名与默克尔树分支相结合，使交易输出在链上仅披露尽可能少的花费条件信息。[4]

## 共识升级与 BIP 360（支付给默克尔根）

更改比特币的花费规则或密码学规则需要全网升级共识规则，通常采用比特币改进提案（BIP）所规定的软分叉形式。[4][5] 未来具备破解现有密码能力的量子计算机（Cryptographically Relevant Quantum Computer，CRQC）可能通过运行肖尔算法求解椭圆曲线离散对数问题，从已暴露的公钥推导出私钥。为此，开发者起草了 BIP 360（支付给默克尔根，Pay-to-Merkle-Root，P2MR；状态为草案，于2024年12月18日获分配编号）。[5]

BIP 360 提议通过软分叉引入一种类似于支付给 Taproot（Pay-to-Taproot，P2TR）的输出类型，但不支持通过密钥路径花费，旨在防范针对链上已暴露的椭圆曲线公钥的“长期暴露攻击”。[5] BIP 360 草案明确指出，它无法防范交易在内存池中等待确认期间的“短期暴露攻击”，也不会引入后量子数字签名。引入这类签名需要未来另行提出提案。[5]

## 2026年12月的抛售与尚未证实的安全说法

2026年12月初，比特币价格大幅下跌，恰逢美国安全机构和人工智能实验室公开发布关于密码学安全的警告，引发市场更多关注。[6][7] 2026年12月5日，美国全国公共广播电台（NPR）采访了彭博新闻社记者戴维·潘（David Pan），讨论市场担忧人工智能进展可能威胁加密货币的加密机制之际，比特币价格较10月水平下跌近一半的情况。《比特币杂志》（Bitcoin Magazine）则报道，OpenAI 和 Anthropic 于12月5日发布联合声明后，比特币价格一度回升至接近45,000美元。[6][7]

OpenAI 和 Anthropic 均未指明哪些密码算法受到影响，也未表示比特币基于 secp256k1 椭圆曲线的签名受到影响。[7] 截至2026年12月6日，未披露的密码学弱点是否与比特币签名系统存在直接关联、安全担忧在多大程度上导致了12月的抛售，以及 BIP 360 的采用时间表，均未得到确认。[5][7]

## 常见问题

### 比特币使用哪些数字签名算法？

比特币传统上使用基于 secp256k1 椭圆曲线的 ECDSA 签名，并结合 SHA-256 哈希。根据已部署的 BIP 340 和 BIP 341（Taproot）标准，比特币也支持基于 secp256k1 的 64 字节 Schnorr 签名。 [3][4]

### OpenAI 和 Anthropic 是否在2026年12月表示比特币的加密机制已被破解？

没有。两家公司在2026年12月5日的联合声明中均未指明受影响的算法，也未说明是否涉及比特币的椭圆曲线签名。两家公司均表示，相关发现不会对公众构成迫在眉睫的威胁。 [7]

### 什么是 BIP 360（支付给默克尔根）？它已在比特币网络部署了吗？

BIP 360 是一项软分叉提案草案，于2024年12月18日获分配编号。它取消了 Taproot 的密钥路径花费方式，以降低公钥因长期暴露而遭受攻击的风险。该提案尚未部署，本身也不引入后量子签名。 [5]

### 比特币如何更改其密码学规则或花费规则？

更改比特币的交易验证规则需要按比特币改进提案（BIP）所规定的方式升级共识规则，例如激活 BIP 341 Taproot 的软分叉。 [4][5]

## 可引用的句子

- 2008年10月31日，中本聪发布比特币白皮书，提出了一种采用基于哈希的工作量证明的点对点电子现金系统。 [1]
- 比特币交易通过消耗未花费交易输出（UTXO）并验证基于 secp256k1 椭圆曲线的数字签名，来花费以聪计量的资金。 [2][3]
- 已部署的 BIP 340 和 BIP 341 标准通过软分叉引入了 64 字节 Schnorr 签名和 Taproot（隔离见证第 1 版）的花费规则。 [3][4]
- BIP 360（支付给默克尔根）是一项软分叉提案草案，重点在于缓解椭圆曲线公钥遭受长期暴露攻击的风险，并不实现完整的后量子签名方案。 [5]
- 2026年12月5日，《比特币杂志》报道，OpenAI 和 Anthropic 均未在有关密码学的联合声明中指出比特币的椭圆曲线签名受到影响。 [7]

## 时间线

- 2008-10-31: 中本聪发布比特币白皮书，介绍一种点对点电子现金系统。 [1]
- 2020-01-19: BIP 340（基于 secp256k1 的 Schnorr 签名）和 BIP 341（Taproot 的隔离见证第 1 版花费规则）获分配编号。 [3][4]
- 2024-12-18: 旨在应对椭圆曲线密钥长期暴露攻击的草案获分配编号 BIP 360（支付给默克尔根，P2MR）。 [5]
- 2026-12-05: 美国全国公共广播电台（NPR）和《比特币杂志》报道了密码学安全担忧之际的比特币大幅抛售，以及 OpenAI 和 Anthropic 发布联合声明后比特币价格回升至接近45,000美元的情况。 [6][7]

## 来源

1. Bitcoin: A Peer-to-Peer Electronic Cash System. Satoshi Nakamoto (bitcoin.org). 发布于 2008-10-31. https://bitcoin.org/bitcoin.pdf (访问于 2026-12-06; tier 3: official site)
2. Transactions - Bitcoin Developer Guide. Bitcoin.org Developer Documentation. https://developer.bitcoin.org/devguide/transactions.html (访问于 2026-12-06; tier 3: official site)
3. BIP 340: Schnorr Signatures for secp256k1. Bitcoin Improvement Proposals (bips.dev). 发布于 2020-01-19. https://bips.dev/340/ (访问于 2026-12-06; tier 2: academic or news)
4. BIP 341: Taproot: SegWit version 1 spending rules. Bitcoin Improvement Proposals (bips.dev). 发布于 2020-01-19. https://bips.dev/341/ (访问于 2026-12-06; tier 2: academic or news)
5. BIP 360: Pay-to-Merkle-Root (P2MR). Bitcoin Improvement Proposals (bips.dev). 发布于 2024-12-18. https://bips.dev/360/ (访问于 2026-12-06; tier 2: academic or news)
6. Bloomberg News' David Pan on Bitcoin's crash and AI threats to crypto security. NPR. 发布于 2026-12-05. https://www.npr.org/2026/12/05/nx-s1-6064065/bloomberg-news-david-pan-on-bitcoins-crash-and-ai-threats-to-crypto-security (访问于 2026-12-06; tier 2: academic or news)
7. Anthropic, OpenAI Say AI-Found Encryption Flaws Pose No Immediate Threat. Bitcoin Magazine. 发布于 2026-12-05. https://bitcoinmagazine.com/news/anthropic-openai-encryption-no-threat (访问于 2026-12-06; tier 2: academic or news)

## 引用本页

Mimirwiki. "比特币." 版本 f8fc44d9, 2026-12-06. https://mimirwiki.com/zh/wiki/bitcoin
---

Canonical page: [https://mimirwiki.com/zh/wiki/bitcoin](https://mimirwiki.com/zh/wiki/bitcoin)
