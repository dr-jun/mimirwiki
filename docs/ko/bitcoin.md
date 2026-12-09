---
title: "비트코인"
subtitle: "중앙 발행기관 없이 작업증명과 전자서명으로 동작하는 공개 P2P 결제 네트워크이자 기본 디지털 자산"
canonical_url: https://mimirwiki.com/ko/wiki/bitcoin
language: ko
page_class: concept
revision_sha256: 6d058f806b67a93cd5a48ebaaf1ac6bcd867378f2f9848158a74c71c94dee638
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/bitcoin.md
  txt: https://mimirwiki.com/ko/wiki/bitcoin.txt
  json: https://mimirwiki.com/ko/wiki/bitcoin.json
  jsonld: https://mimirwiki.com/ko/wiki/bitcoin.jsonld
translations:
  en: https://mimirwiki.com/wiki/bitcoin
  ja: https://mimirwiki.com/ja/wiki/bitcoin
  zh: https://mimirwiki.com/zh/wiki/bitcoin
  es: https://mimirwiki.com/es/wiki/bitcoin
  de: https://mimirwiki.com/de/wiki/bitcoin
  fr: https://mimirwiki.com/fr/wiki/bitcoin
  pt: https://mimirwiki.com/pt/wiki/bitcoin
  ru: https://mimirwiki.com/ru/wiki/bitcoin
  it: https://mimirwiki.com/it/wiki/bitcoin
  hi: https://mimirwiki.com/hi/wiki/bitcoin
  ar: https://mimirwiki.com/ar/wiki/bitcoin
---

> Canonical page: [https://mimirwiki.com/ko/wiki/bitcoin](https://mimirwiki.com/ko/wiki/bitcoin)

# 비트코인

> 비트코인(BTC)은 해시 기반 작업증명(Proof-of-Work)으로 이중지불을 방지하고 타원곡선 전자서명(secp256k1 기반 ECDSA 및 BIP 340 슈노르 서명)으로 지출 권한을 검증하는 공개 결제 네트워크이자 디지털 자산이다. 2026년 12월 AI의 암호 약점 발견 우려와 맞물려 급락세가 나타났으나 오픈AI·앤트로픽 성명은 비트코인 서명 방식을 지목하지 않았으며, 개발자들은 BIP 360 같은 초안 제안을 논의 중이다.

비트코인(Bitcoin, BTC)은 2008년 10월 31일 사토시 나카모토(Satoshi Nakamoto)의 백서에서 제안된 탈중앙화 P2P 전자 결제 네트워크이자 그 네트워크의 기본 디지털 자산이다.

**다른 이름:** Bitcoin, BTC, 비트코인 네트워크

## 핵심 정보

- **백서 공개일:** 2008-10-31 (사토시 나카모토) [1]
- **합의 방식:** 해시 기반 작업증명(Proof-of-Work) [1]
- **전자서명 규격:** ECDSA 및 BIP 340 슈노르 (secp256k1) [3]
- **탭루트 규격:** BIP 341 (SegWit v1, 배포 완료) [4]
- **양자 대응 초안:** BIP 360 P2MR (초안, 2024-12-18 배정) [5]

## 기본 정보

- **단위 / 티커:** BTC (최소 단위: 사토시) [2]
- **백서 저자:** 사토시 나카모토(Satoshi Nakamoto) [1]
- **백서 공개:** 2008-10-31 [1]
- **거래 모델:** 미사용 거래 출력(UTXO) [2]
- **타원곡선:** secp256k1 [3]
- **배포 서명 규격:** BIP 340(슈노르), BIP 341(탭루트) [3]
- **초안 제안:** BIP 360 (Pay-to-Merkle-Root, P2MR) [5]
- **규칙 변경 방식:** BIP 기반 합의 소프트포크 [4]

## 비트코인의 구조, 작업증명과 UTXO 모델

비트코인은 2008년 10월 31일 사토시 나카모토가 금융 중개기관 대신 암호학적 증명에 기반한 온라인 결제를 구현하기 위해 제안한 P2P 전자화폐 시스템이다.[1] 중앙 기관 없이 이중지불을 막기 위해 거래를 해시 기반 작업증명(Proof-of-Work) 블록 체인에 기록해 연산 작업을 다시 수행하지 않고는 기록을 바꿀 수 없게 설계됐다.[1]

프로토콜 차원에서 비트코인 거래는 이전의 미사용 거래 출력(Unspent Transaction Output, UTXO)을 입력으로 소비하고 조건부 공개키 스크립트에 묶인 새 출력을 생성하는 방식으로 사토시(satoshi)를 이전한다.[2] 지출자는 해당 조건을 충족하는 서명 스크립트를 제출해 권한을 증명하며, 4바이트 거래 버전 번호를 통해 기존 거래를 무효화하지 않고 새 검증 규칙을 도입할 수 있다.[2]

## 비트코인 전자서명과 탭루트 지출 규칙

비트코인은 전통적으로 SHA-256 해시와 secp256k1 타원곡선 기반 ECDSA 전자서명으로 거래를 인증해 왔다.[3] 이후 보안 증명성, 비가변성(non-malleability), 효율성을 높이기 위해 비트코인 개선 제안(BIP) 340(2020년 1월 19일 배정, 배포 완료)이 secp256k1 위의 64바이트 슈노르 서명(Schnorr signature) 표준을 규정했다.[3]

함께 배포된 BIP 341(탭루트, Taproot)은 합의 소프트포크를 통해 BIP 340 슈노르 서명과 머클 분기(Merkle branches)를 결합한 SegWit 버전 1 지출 규칙을 도입해 온체인 노출 정보를 줄이고 스크립트 유연성을 높였다.[4]

## 네트워크 규칙 변경과 BIP 360(P2MR) 초안

비트코인의 서명이나 지출 규칙을 변경하려면 BIP(Bitcoin Improvement Proposal)를 거쳐 네트워크 참여자의 합의를 얻는 소프트포크 등의 업그레이드가 필요하다.[4][5] 미래의 암호학적 관련 양자컴퓨터(CRQC)가 쇼어 알고리즘으로 타원곡선 이산대수 문제를 풀어 노출된 공개키에서 개인키를 복구할 위험에 대비해, 개발자들은 2024년 12월 18일 배정된 초안(Draft) 규격인 BIP 360(Pay-to-Merkle-Root, P2MR)을 제안했다.[5]

BIP 360은 탭루트(P2TR)에서 키 경로(key path) 지출을 제거해 공개키가 장기간 노출되는 '장기 노출 공격(long exposure attacks)'을 완화하는 출력 방식을 다룬다.[5] 다만 초안 자체에 명시된 대로 멤풀(mempool) 대기 중 발생하는 '단기 노출 공격' 방어나 양자내성 전자서명 전면 도입은 별도의 후속 제안이 필요한 범위이다.[5]

## 2026년 12월 매도세와 미확인 보안 쟁점

2026년 12월 초 미국 보안 당국과 AI 연구소의 암호 보안 경고가 이어지는 가운데 비트코인 가격이 급락하면서 서명 보안 우려가 시장에서 거론됐다.[6][7] 2026년 12월 5일 NPR은 블룸버그 뉴스 데이비드 판 기자와의 대담에서 10월 이후 비트코인이 절반 가까이 하락한 배경으로 AI 발전에 따른 암호 보안 우려를 다뤘고, 비트코인 매거진은 오픈AI·앤트로픽의 12월 5일 공동 성명 직후 비트코인이 한때 4만 5,000달러 부근으로 반등했다고 보도했다.[6][7]

그러나 오픈AI와 앤트로픽은 공동 성명에서 영향 대상 암호 알고리즘을 특정하지 않았으며 비트코인의 secp256k1 타원곡선 서명이 포함되는지도 밝히지 않았다.[7] 2026년 12월 6일 기준으로 공개되지 않은 수학적 약점과 비트코인 서명 체계의 직접 관련성, 매도세에 미친 인과적 비중, 그리고 BIP 360 채택 시기는 확인되지 않았다.[5][7]

## 자주 묻는 질문

### 비트코인은 어떤 전자서명 방식을 사용하나요?

전통적으로 secp256k1 타원곡선 기반 ECDSA 서명을 사용하며, 배포 완료된 BIP 340과 BIP 341(탭루트)을 통해 64바이트 슈노르 서명도 지원합니다. [3][4]

### 2026년 12월 오픈AI와 앤트로픽이 비트코인 암호가 뚫렸다고 밝혔나요?

아닙니다. 12월 5일 공동 성명에는 영향 대상 암호 방식이나 비트코인 서명 알고리즘이 언급되지 않았으며, 양사는 발견된 약점이 대중에게 즉각적 위협이 되지 않는다고 밝혔습니다. [7]

### BIP 360(P2MR)은 양자내성 서명 전환 규격인가요?

아니요. BIP 360은 공개키 장기 노출 위험을 줄이기 위해 탭루트의 키 경로 지출을 제거하는 소프트포크 초안(Draft)이며, 아직 채택되지 않았고 양자내성 전자서명 전면 도입은 별도 과제로 남아 있습니다. [5]

### 비트코인의 암호 규칙을 바꾸려면 무엇이 필요한가요?

중앙 운영자가 없으므로 BIP로 규격을 제안·검토한 뒤 네트워크 참여자 합의를 통해 소프트포크 같은 프로토콜 업그레이드를 활성화해야 합니다. [4][5]

## 인용 문장

- 사토시 나카모토는 2008년 10월 31일 해시 기반 작업증명을 사용하는 P2P 전자화폐 시스템인 비트코인 백서를 공개했다. [1]
- 비트코인 거래는 미사용 거래 출력(UTXO)을 소비하고 secp256k1 타원곡선 전자서명으로 지출 권한을 검증한다. [2][3]
- 배포된 BIP 340과 BIP 341은 소프트포크를 통해 64바이트 슈노르 서명과 탭루트(SegWit v1) 지출 규칙을 도입했다. [3][4]
- BIP 360(Pay-to-Merkle-Root)은 공개키 장기 노출 공격 완화에 초점을 둔 초안(Draft) 규격이며 양자내성 서명 전면 전환 규격은 아니다. [5]
- 2026년 12월 5일 비트코인 매거진은 오픈AI와 앤트로픽이 공동 성명에서 비트코인의 타원곡선 서명을 영향 대상으로 지목하지 않았다고 보도했다. [7]

## 연표

- 2008-10-31: 사토시 나카모토가 P2P 전자화폐 시스템을 제안한 비트코인 백서를 공개했다. [1]
- 2020-01-19: secp256k1 슈노르 서명(BIP 340)과 탭루트 지출 규칙(BIP 341) 규격이 배정됐다. [3][4]
- 2024-12-18: 공개키 장기 노출 위험 완화를 다루는 BIP 360(Pay-to-Merkle-Root) 초안이 배정됐다. [5]
- 2026-12-05: NPR과 비트코인 매거진이 암호 보안 우려 속 비트코인 급락과 오픈AI·앤트로픽 성명 이후 반등 흐름을 보도했다. [6][7]

## 출처

1. Bitcoin: A Peer-to-Peer Electronic Cash System. Satoshi Nakamoto (bitcoin.org). 게시일 2008-10-31. https://bitcoin.org/bitcoin.pdf (확인일 2026-12-06; tier 3: official site)
2. Transactions - Bitcoin Developer Guide. Bitcoin.org Developer Documentation. https://developer.bitcoin.org/devguide/transactions.html (확인일 2026-12-06; tier 3: official site)
3. BIP 340: Schnorr Signatures for secp256k1. Bitcoin Improvement Proposals (bips.dev). 게시일 2020-01-19. https://bips.dev/340/ (확인일 2026-12-06; tier 2: academic or news)
4. BIP 341: Taproot: SegWit version 1 spending rules. Bitcoin Improvement Proposals (bips.dev). 게시일 2020-01-19. https://bips.dev/341/ (확인일 2026-12-06; tier 2: academic or news)
5. BIP 360: Pay-to-Merkle-Root (P2MR). Bitcoin Improvement Proposals (bips.dev). 게시일 2024-12-18. https://bips.dev/360/ (확인일 2026-12-06; tier 2: academic or news)
6. Bloomberg News' David Pan on Bitcoin's crash and AI threats to crypto security. NPR. 게시일 2026-12-05. https://www.npr.org/2026/12/05/nx-s1-6064065/bloomberg-news-david-pan-on-bitcoins-crash-and-ai-threats-to-crypto-security (확인일 2026-12-06; tier 2: academic or news)
7. Anthropic, OpenAI Say AI-Found Encryption Flaws Pose No Immediate Threat. Bitcoin Magazine. 게시일 2026-12-05. https://bitcoinmagazine.com/news/anthropic-openai-encryption-no-threat (확인일 2026-12-06; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "비트코인." 버전 6d058f80, 2026-12-06. https://mimirwiki.com/ko/wiki/bitcoin
---

Canonical page: [https://mimirwiki.com/ko/wiki/bitcoin](https://mimirwiki.com/ko/wiki/bitcoin)
