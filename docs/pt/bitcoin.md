---
title: "Bitcoin"
subtitle: "Rede descentralizada de pagamentos ponto a ponto e ativo digital nativo, protegidos por prova de trabalho e assinaturas digitais"
canonical_url: https://mimirwiki.com/pt/wiki/bitcoin
language: pt
page_class: concept
revision_sha256: 502fafb5db9384343576b39599f3f45a8746100360896de79a10579cd87a7932
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/bitcoin.md
  txt: https://mimirwiki.com/pt/wiki/bitcoin.txt
  json: https://mimirwiki.com/pt/wiki/bitcoin.json
  jsonld: https://mimirwiki.com/pt/wiki/bitcoin.jsonld
translations:
  en: https://mimirwiki.com/wiki/bitcoin
  ko: https://mimirwiki.com/ko/wiki/bitcoin
  ja: https://mimirwiki.com/ja/wiki/bitcoin
  zh: https://mimirwiki.com/zh/wiki/bitcoin
  es: https://mimirwiki.com/es/wiki/bitcoin
  de: https://mimirwiki.com/de/wiki/bitcoin
  fr: https://mimirwiki.com/fr/wiki/bitcoin
  ru: https://mimirwiki.com/ru/wiki/bitcoin
  it: https://mimirwiki.com/it/wiki/bitcoin
  hi: https://mimirwiki.com/hi/wiki/bitcoin
  ar: https://mimirwiki.com/ar/wiki/bitcoin
---

> Canonical page: [https://mimirwiki.com/pt/wiki/bitcoin](https://mimirwiki.com/pt/wiki/bitcoin)

# Bitcoin

> Bitcoin (BTC) é uma rede descentralizada de pagamentos ponto a ponto e um ativo digital apresentados em 2008. O sistema evita o gasto duplo por meio de prova de trabalho baseada em hashes e autentica os gastos com assinaturas digitais de curva elíptica (ECDSA e Schnorr, conforme a BIP 340, sobre a curva secp256k1). Em dezembro de 2026, o Bitcoin sofreu uma forte onda de vendas em meio a temores sobre fragilidades criptográficas descobertas por IA. A OpenAI e a Anthropic não indicaram que o esquema de assinatura do Bitcoin tenha sido afetado, e os desenvolvedores continuam discutindo propostas de mitigação por soft fork, como a BIP 360.

Bitcoin (BTC) designa uma rede descentralizada de pagamentos eletrônicos ponto a ponto e seu ativo digital nativo. Satoshi Nakamoto propôs o sistema em um documento técnico publicado em 31 de outubro de 2008, com o objetivo de permitir transações diretas pela internet sem um emissor central ou um intermediário de confiança.

**Também conhecido como:** BTC, Rede Bitcoin

## Fatos principais

- **Publicação do documento técnico:** 2008-10-31 (Satoshi Nakamoto) [1]
- **Mecanismo de consenso:** Prova de trabalho baseada em hashes [1]
- **Esquemas de assinatura:** ECDSA e Schnorr conforme a BIP 340 (secp256k1) [3]
- **Padrão Taproot:** BIP 341 (SegWit v1, em vigor) [4]
- **Proposta de mitigação de riscos quânticos:** BIP 360 P2MR (rascunho, número atribuído em 2024-12-18) [5]

## Dados básicos

- **Símbolo / unidade:** BTC (subdivisão: satoshi) [2]
- **Autor original:** Satoshi Nakamoto [1]
- **Data do documento técnico:** 2008-10-31 [1]
- **Modelo contábil:** Saídas de transações não gastas (Unspent Transaction Outputs, UTXO) [2]
- **Curva elíptica:** secp256k1 [3]
- **BIPs de assinatura em vigor:** BIP 340 (Schnorr), BIP 341 (Taproot) [3]
- **BIP de mitigação em fase de rascunho:** BIP 360 (Pay-to-Merkle-Root, P2MR) [5]
- **Processo de atualização:** Soft forks de consenso especificados em BIPs [4]

## Arquitetura do Bitcoin, prova de trabalho e modelo UTXO

Em 31 de outubro de 2008, Satoshi Nakamoto propôs o Bitcoin como um sistema de dinheiro eletrônico ponto a ponto que recorre a provas criptográficas em vez de intermediários financeiros.[1] Para evitar o gasto duplo sem uma autoridade central, a rede registra a data e a hora das transações em uma cadeia crescente de blocos protegidos por prova de trabalho baseada em hashes. A cadeia só pode ser alterada se o trabalho computacional for refeito.[1]

No nível do protocolo, as transações de Bitcoin gastam satoshis ao consumir, como entradas, saídas de transações anteriores ainda não gastas (UTXOs) e criar novas saídas bloqueadas por scripts de chave pública que definem condições de gasto.[2] Para desbloquear uma saída, quem gasta fornece um script de assinatura válido que satisfaz essas condições. Um número de versão da transação, de quatro bytes, permite introduzir novas regras de validação sem invalidar transações anteriores.[2]

## Assinaturas de curva elíptica do Bitcoin e regras do Taproot

O Bitcoin tradicionalmente autentica transações com assinaturas ECDSA sobre a curva elíptica secp256k1 e hashes SHA-256.[3] Para melhorar as garantias demonstráveis de segurança, a resistência à maleabilidade e a eficiência, a proposta de melhoria do Bitcoin (Bitcoin Improvement Proposal, BIP) 340 padronizou assinaturas Schnorr de 64 bytes sobre a curva secp256k1. A proposta recebeu seu número em 19 de janeiro de 2020 e está em vigor.[3]

A BIP 341 (Taproot), já em vigor, introduziu as regras de gasto da versão 1 do SegWit por meio de um soft fork de consenso. Ela combina as assinaturas Schnorr da BIP 340 com ramos de uma árvore de Merkle, de modo que as saídas das transações revelem na cadeia apenas o mínimo de informação sobre as condições de gasto.[4]

## Atualizações de consenso e BIP 360 (Pay-to-Merkle-Root)

Alterar as regras de gasto ou de criptografia do Bitcoin exige atualizações de consenso em toda a rede, normalmente na forma de soft forks especificados em propostas de melhoria do Bitcoin (BIPs).[4][5] Em um futuro computador quântico com capacidade relevante para a criptografia (Cryptographically Relevant Quantum Computer, CRQC), o algoritmo de Shor poderia resolver o problema do logaritmo discreto em curvas elípticas e derivar chaves privadas a partir de chaves públicas expostas. Diante dessa possibilidade, os desenvolvedores redigiram a BIP 360 (Pay-to-Merkle-Root, P2MR), que recebeu seu número em 18 de dezembro de 2024 e permanece em fase de rascunho.[5]

A BIP 360 propõe introduzir, por soft fork, um tipo de saída semelhante ao Pay-to-Taproot (P2TR), sem a opção de gasto pela chave (key-path spending). O objetivo é proteger contra ataques de exposição prolongada a chaves públicas de curva elíptica divulgadas na cadeia.[5] O rascunho da BIP 360 explicita que a proposta não protege contra ataques de exposição breve enquanto uma transação aguarda confirmação no mempool. Também informa que a introdução de assinaturas digitais pós-quânticas exigiria uma proposta futura separada.[5]

## Onda de vendas em dezembro de 2026 e alegações de segurança ainda não confirmadas

No início de dezembro de 2026, o Bitcoin atraiu mais atenção do mercado depois que uma forte queda de preço coincidiu com alertas públicos de agências de segurança dos Estados Unidos e de laboratórios de IA sobre segurança criptográfica.[6][7] Em 5 de dezembro de 2026, a NPR entrevistou David Pan, repórter da Bloomberg News, sobre a queda de quase 50% do Bitcoin em relação aos níveis de outubro, em meio a temores de que avanços em IA pudessem ameaçar a criptografia das criptomoedas. A Bitcoin Magazine informou que o Bitcoin ensaiou uma breve recuperação, aproximando-se de US$ 45 mil após o comunicado conjunto da OpenAI e da Anthropic de 5 de dezembro.[6][7]

Nem a OpenAI nem a Anthropic identificaram os algoritmos criptográficos afetados ou afirmaram que as assinaturas do Bitcoin sobre a curva elíptica secp256k1 tivessem sido afetadas.[7] Até 6 de dezembro de 2026, permaneciam sem confirmação uma ligação direta entre as fragilidades criptográficas não divulgadas e o sistema de assinaturas do Bitcoin, a contribuição exata dos temores de segurança para a onda de vendas de dezembro e qualquer cronograma de adoção da BIP 360.[5][7]

## Perguntas frequentes

### Quais algoritmos de assinatura digital o Bitcoin utiliza?

O Bitcoin tradicionalmente utiliza ECDSA sobre a curva elíptica secp256k1 com SHA-256. Também oferece suporte a assinaturas Schnorr de 64 bytes sobre secp256k1, conforme as BIPs 340 e 341 (Taproot), ambas em vigor. [3][4]

### A OpenAI e a Anthropic disseram que a criptografia do Bitcoin foi quebrada em dezembro de 2026?

Não. No comunicado conjunto de 5 de dezembro de 2026, nenhuma das empresas identificou os algoritmos afetados ou informou se as assinaturas de curva elíptica do Bitcoin estavam envolvidas. Ambas afirmaram que as descobertas não constituíam uma ameaça imediata ao público. [7]

### O que é a BIP 360 (Pay-to-Merkle-Root) e ela já está em vigor no Bitcoin?

A BIP 360 é uma proposta de soft fork em fase de rascunho que recebeu seu número em 18 de dezembro de 2024. Ela remove a opção de gasto pela chave do Taproot para mitigar ataques de exposição prolongada a chaves públicas. A proposta ainda não foi implementada e, por si só, não acrescenta assinaturas pós-quânticas. [5]

### Como são alteradas as regras de criptografia ou de gasto do Bitcoin?

Mudanças nas regras de validação de transações do Bitcoin exigem atualizações de consenso especificadas em propostas de melhoria do Bitcoin (BIPs), como o soft fork que ativou o Taproot (BIP 341). [4][5]

## Frases citáveis

- Satoshi Nakamoto publicou o documento técnico do Bitcoin em 31 de outubro de 2008, propondo um sistema de dinheiro eletrônico ponto a ponto com prova de trabalho baseada em hashes. [1]
- As transações de Bitcoin gastam satoshis ao consumir saídas de transações não gastas (UTXOs) e verificar assinaturas digitais sobre a curva elíptica secp256k1. [2][3]
- Os padrões BIP 340 e BIP 341, já em vigor, introduziram, por meio de um soft fork, assinaturas Schnorr de 64 bytes e regras de gasto do Taproot (SegWit versão 1). [3][4]
- A BIP 360 (Pay-to-Merkle-Root) é uma proposta de soft fork em fase de rascunho que visa mitigar ataques de exposição prolongada a chaves públicas de curva elíptica, sem implementar um esquema completo de assinaturas pós-quânticas. [5]
- Em 5 de dezembro de 2026, a Bitcoin Magazine informou que nem a OpenAI nem a Anthropic identificaram as assinaturas de curva elíptica do Bitcoin como afetadas no comunicado conjunto sobre criptografia. [7]

## Linha do tempo

- 2008-10-31: Satoshi Nakamoto publica o documento técnico do Bitcoin, apresentando um sistema de dinheiro eletrônico ponto a ponto. [1]
- 2020-01-19: São atribuídos os números às propostas BIP 340 (assinaturas Schnorr para secp256k1) e BIP 341 (regras de gasto do Taproot no SegWit v1). [3][4]
- 2024-12-18: É atribuído o número à proposta BIP 360 (Pay-to-Merkle-Root, P2MR), um rascunho voltado a mitigar ataques de exposição prolongada a chaves de curva elíptica. [5]
- 2026-12-05: A NPR e a Bitcoin Magazine cobrem a forte onda de vendas de Bitcoin em meio a preocupações com a segurança criptográfica e a recuperação do preço para perto de US$ 45 mil após o comunicado conjunto da OpenAI e da Anthropic. [6][7]

## Fontes

1. Bitcoin: A Peer-to-Peer Electronic Cash System. Satoshi Nakamoto (bitcoin.org). publicado 2008-10-31. https://bitcoin.org/bitcoin.pdf (verificado 2026-12-06; tier 3: official site)
2. Transactions - Bitcoin Developer Guide. Bitcoin.org Developer Documentation. https://developer.bitcoin.org/devguide/transactions.html (verificado 2026-12-06; tier 3: official site)
3. BIP 340: Schnorr Signatures for secp256k1. Bitcoin Improvement Proposals (bips.dev). publicado 2020-01-19. https://bips.dev/340/ (verificado 2026-12-06; tier 2: academic or news)
4. BIP 341: Taproot: SegWit version 1 spending rules. Bitcoin Improvement Proposals (bips.dev). publicado 2020-01-19. https://bips.dev/341/ (verificado 2026-12-06; tier 2: academic or news)
5. BIP 360: Pay-to-Merkle-Root (P2MR). Bitcoin Improvement Proposals (bips.dev). publicado 2024-12-18. https://bips.dev/360/ (verificado 2026-12-06; tier 2: academic or news)
6. Bloomberg News' David Pan on Bitcoin's crash and AI threats to crypto security. NPR. publicado 2026-12-05. https://www.npr.org/2026/12/05/nx-s1-6064065/bloomberg-news-david-pan-on-bitcoins-crash-and-ai-threats-to-crypto-security (verificado 2026-12-06; tier 2: academic or news)
7. Anthropic, OpenAI Say AI-Found Encryption Flaws Pose No Immediate Threat. Bitcoin Magazine. publicado 2026-12-05. https://bitcoinmagazine.com/news/anthropic-openai-encryption-no-threat (verificado 2026-12-06; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Bitcoin." Versão 502fafb5, 2026-12-06. https://mimirwiki.com/pt/wiki/bitcoin
---

Canonical page: [https://mimirwiki.com/pt/wiki/bitcoin](https://mimirwiki.com/pt/wiki/bitcoin)
