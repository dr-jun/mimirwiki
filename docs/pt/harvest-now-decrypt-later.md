---
title: "Colher agora, decifrar depois (Harvest now, decrypt later)"
subtitle: "Modelo de ameaça de cibersegurança de longo prazo que impulsiona a migração imediata para a criptografia pós-quântica"
canonical_url: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later
language: pt
page_class: concept
revision_sha256: c06b09c9fe30175e5edfcffc2a7dce2c50574fde0f460e4df02679997cb38d44
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later.md
  txt: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later.txt
  json: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later.json
  jsonld: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later.jsonld
translations:
  en: https://mimirwiki.com/wiki/harvest-now-decrypt-later
  ko: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later
  ja: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later
  zh: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later
  es: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later
  de: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later
  fr: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later
  ru: https://mimirwiki.com/ru/wiki/harvest-now-decrypt-later
  it: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later
  hi: https://mimirwiki.com/hi/wiki/harvest-now-decrypt-later
  ar: https://mimirwiki.com/ar/wiki/harvest-now-decrypt-later
---

> Canonical page: [https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later](https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later)

# Colher agora, decifrar depois (Harvest now, decrypt later)

> Diferentemente de ataques que exigem quebrar a criptografia imediatamente, o HNDL requer apenas interceptação ou roubo de dados, armazenamento barato e paciência, tornando segredos de longa duração, como prontuários de saúde, segredos de Estado e propriedade intelectual, vulneráveis já hoje. O NIST IR 8547 (outubro de 2026) cita o HNDL como uma razão central para que agências federais dos EUA enfrentem prazos rigorosos de migração pós-quântica (31 de dezembro de 2030 para estabelecimento de chaves; 31 de dezembro de 2031 para assinaturas digitais), enquanto os rumores de violação da Cloudflare de dezembro de 2026 permaneceram não comprovados.

Colher agora, decifrar depois (HNDL, Harvest now, decrypt later), também chamada de armazenar agora, decifrar depois (SNDL, Store now, decrypt later) ou descriptografia retrospectiva, é um modelo de ameaça de cibersegurança em que adversários coletam dados criptografados hoje e os retêm para decifrá-los quando surgir uma tecnologia de decifração suficientemente capaz, como um computador quântico criptoanaliticamente relevante.

**Também conhecido como:** HNDL, Armazenar agora, decifrar depois (Store now, decrypt later), SNDL, Descriptografia retrospectiva

## Fatos principais

- **Nomes alternativos:** Armazenar agora, decifrar depois (SNDL, Store now, decrypt later), descriptografia retrospectiva [1]
- **Padrões PQC do NIST:** FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA) [6]
- **Prazos federais dos EUA:** Estabelecimento de chaves: 31 dez. 2030; assinaturas: 31 dez. 2031; geral: 2035 [6]
- **Meta da concessionária em NY:** Plano de PQC para sistemas críticos com meta em 15 de março de 2027 [2]
- **Status da Cloudflare (dez. 2026):** 73% do tráfego humano criptografado com PQ; meta de conjunto completo em 2027; violação negada [5]

## Dados básicos

- **Categoria:** Modelo de ameaça criptográfica de longo prazo [1]
- **Pseudônimos:** HNDL, SNDL, descriptografia retrospectiva [1]
- **Alvo principal:** Tráfego criptografado com chave pública que protege segredos de longa duração [1]
- **Defesa principal:** Acordo de chaves com criptografia pós-quântica (PQC) [4]
- **Orientação-chave dos EUA:** NIST IR 8547 (out. 2026); Aviso da NSA (2 dez. 2026) [6]
- **Não confirmado:** Momento da decifração quântica prática [1]

## Como funciona o modelo de ameaça

Um ataque HNDL não exige um computador quântico hoje. Um adversário precisa apenas de acesso a tráfego de rede criptografado ou a textos cifrados roubados, de armazenamento de baixo custo e de paciência para aguardar avanços futuros em decifração (frequentemente chamados de Q-Day, dia Q).[1] A questão central de risco, portanto, não é estritamente quando a decifração quântica chegará, mas se os dados transmitidos ou arquivados hoje ainda serão sensíveis quando isso acontecer.[1]

O NIST IR 8547 explica que algoritmos de chave pública usados para estabelecer chaves secretas compartilhadas em redes públicas são vulneráveis ao algoritmo de Shor em um futuro computador quântico criptoanaliticamente relevante.[6] Como prontuários médicos, segredos de Estado, propriedade intelectual e credenciais de longa duração podem permanecer valiosos por décadas, protegê-los exige migrar para a criptografia pós-quântica (PQC) antes que adversários consigam decifrar as capturas armazenadas.[1][6]

## Padrões de transição e prazos regulatórios

Em 2024, o NIST finalizou seus três primeiros padrões de PQC: FIPS 203 (ML-KEM, para encapsulamento de chaves), FIPS 204 (ML-DSA, para assinaturas digitais) e FIPS 205 (SLH-DSA, para assinaturas baseadas em hash sem estado).[3][6] Como transições criptográficas históricas levam de 10 a 20 anos para ser concluídas, o NIST IR 8547 (outubro de 2026) insta a inventários criptográficos imediatos e à implantação antecipada.[6]

| Autoridade / diretiva | Marco / prazo | Escopo |
| --- | --- | --- |
| NSM-10 (federal dos EUA) | 2035 | Migração federal geral para PQC [6] |
| EO 14412 / OMB M-26-15 | 31 dez. 2030 | Estabelecimento de chaves em sistemas mais sensíveis [6] |
| EO 14412 / OMB M-26-15 | 31 dez. 2031 | Assinaturas digitais em sistemas mais sensíveis [6] |
| Ordem da NY PSC (11 dez. 2026) | 15 mar. 2027 | Meta para os sistemas mais críticos de concessionárias de eletricidade, gás e vapor de NY [2] |
| Roteiro da Cloudflare | 2027 (antecipado de 2029) | Cobertura pós-quântica completa em todo o conjunto de produtos [4][5] |

## Desenvolvimentos de dezembro de 2026 versus rumores não verificados

O interesse público disparou em dezembro de 2026, após um conjunto de anúncios de pesquisa, avisos governamentais e alegações virais em redes sociais.[2][5][7] Distinguir o status verificado da criptografia de especulações é essencial:

- **Pesquisa teórica sobre reticulados (30 nov. 2026):** A Anthropic publicou quatro artigos matemáticos com formalizações em Lean propondo estratégias quânticas teóricas relacionadas a Module-LWE e Module-SIS. A revisão de criptografia da Cloudflare, de 1º de dezembro, enfatizou que o trabalho é puramente teórico e não compromete os sistemas ML-KEM ou ML-DSA implantados.[5]
- **Avisos governamentais (2 e 11 dez. 2026):** A NSA orientou os operadores e fornecedores de sistemas de segurança nacional a acelerar imediatamente a migração para PQC, enquanto a CISA e o Escritório do Diretor Nacional de Cibersegurança observaram que os avanços em IA não representaram uma quebra operacional imediata.[1][2][7] Em 11 de dezembro, a Comissão de Serviços Públicos de Nova York (New York Public Service Commission) ordenou que concessionárias críticas revisassem o aviso da NSA e elaborassem planos de PQC com referência ao NIST IR 8547.[2]
- **Rumores de invasão à Cloudflare (8 e 9 dez. 2026):** Contas de criptomoedas no X afirmaram que a Cloudflare havia sido invadida, após uma sátira direcionada aos alertas do CEO Matthew Prince sobre IA e criptografia. A Cloudflare negou qualquer violação ("Estamos operando normalmente"; o CFO Thomas Seifert disse "Não fomos comprometidos"), embora suas ações tenham caído 7% em 9 de dezembro.[7]

## Defesas práticas implantadas hoje

A principal defesa técnica contra o HNDL é a implantação de acordo de chaves pós-quântico, frequentemente em modo híbrido que combina algoritmos clássicos e pós-quânticos, em conexões TLS antes que dados sensíveis atravessem redes não confiáveis.[1][4] A Cloudflare informou em 1º de dezembro de 2026 que 73% do tráfego humano para sua rede já estava criptografado com PQ, e atualizou sua documentação de TLS pós-quântico em 18 de dezembro de 2026.[4][5]

Organizações que gerenciam registros de longa duração geralmente começam com inventários criptográficos, planos de migração priorizados por risco e controles compensatórios onde equipamentos legados não podem ser atualizados imediatamente, conforme orientado tanto pelo NIST IR 8547 quanto pela ordem da NY PSC para concessionárias.[2][6] Os prazos da decifração quântica prática permanecem incertos, e o gatilho exato para o pico de visualizações da Wikipédia em 17 de dezembro não está estabelecido por essas fontes técnicas.

## Perguntas frequentes

### Como o HNDL é diferente da criptografia pós-quântica (PQC) em geral?

O HNDL é o modelo de ameaça de roubar dados criptografados agora para decifrá-los no futuro; a PQC é a família de algoritmos resistentes a computadores quânticos (como ML-KEM e ML-DSA) projetada para se defender disso e de futuros ataques quânticos. [1][6]

### Os artigos da Anthropic de 30 de novembro de 2026 quebraram a criptografia implantada?

Não. A revisão de criptografia da Cloudflare de 1º de dezembro afirmou que os artigos são pesquisa teórica pura sobre problemas de reticulados (Module-LWE e Module-SIS) e não afetam a segurança dos criptossistemas implantados. [5]

### A Cloudflare foi invadida em dezembro de 2026?

Nenhuma violação crível foi comprovada. A Cloudflare negou publicamente os rumores virais no X em 8 de dezembro, e o CFO Thomas Seifert reiterou na conferência do Barclays, em 9 de dezembro, que a empresa não havia sido comprometida. [7]

### Por que focar nos prazos de 2030 e 2031 se a decifração quântica prática não tem data confirmada?

Porque transições criptográficas históricas levam de 10 a 20 anos, e dados criptografados de longa duração coletados hoje podem ainda ser sensíveis quando a decifração amadurecer. [1][6]

## Frases citáveis

- Colher agora, decifrar depois (HNDL), também conhecida como armazenar agora, decifrar depois (SNDL) ou descriptografia retrospectiva, envolve armazenar dados criptografados hoje para decifrá-los quando as capacidades futuras de decifração amadurecerem. [1]
- O NIST IR 8547 (outubro de 2026) identifica o HNDL como um grande motivador da migração para PQC e lista FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) e FIPS 205 (SLH-DSA) como os três primeiros padrões de PQC. [6]
- Segundo a EO 14412 e a OMB M-26-15, os sistemas federais dos EUA mais sensíveis devem adotar PQC para estabelecimento de chaves até 31 de dezembro de 2030, e para assinaturas digitais até 31 de dezembro de 2031, enquanto a NSM-10 mantém 2035 como a meta geral. [6]
- Em 1º de dezembro de 2026, a Cloudflare descreveu os artigos de criptografia baseada em reticulados da Anthropic, de 30 de novembro, como puramente teóricos e informou que 73% do tráfego humano na Cloudflare era criptografado com pós-quântica. [5]
- Em 3 de dezembro de 2026, a Cloudflare antecipou a meta do seu roteiro pós-quântico completo de 2029 para 2027. [4][5]
- Em 11 de dezembro de 2026, a Comissão de Serviços Públicos de Nova York (NY PSC) orientou concessionárias críticas de eletricidade, gás e vapor a revisar o aviso da NSA de 2 de dezembro e a mirar a adoção de PQC em seus sistemas mais críticos até 15 de março de 2027. [2]
- A Cloudflare negou rumores virais de redes sociais, de 8 de dezembro de 2026, que alegavam que havia sido invadida, afirmando que operava normalmente e não havia sido comprometida. [7]

## Linha do tempo

- 2024-08-13: O NIST publicou uma visão geral de seus primeiros padrões finalizados de criptografia pós-quântica. [3]
- 2026-10-21: O NIST IR 8547 foi publicado, delineando os prazos federais de transição para PQC (2030, 2031, 2035). [6]
- 2026-11-30: A Anthropic publicou quatro artigos matemáticos teóricos sobre criptografia baseada em reticulados. [5]
- 2026-12-01: A Cloudflare publicou uma avaliação afirmando que a PQC implantada continua segura (73% do tráfego humano criptografado com PQ). [5]
- 2026-12-02: A NSA emitiu um aviso instando a aceleração imediata da transição para PQC. [2][7]
- 2026-12-03: A Cloudflare antecipou sua meta de conjunto completo pós-quântico de 2029 para 2027. [5]
- 2026-12-08: Contas de criptomoedas espalharam rumores não verificados de invasão à Cloudflare, que a empresa negou. [7]
- 2026-12-11: A NY PSC emitiu uma ordem de PQC com meta de 15 de março de 2027 para sistemas críticos de concessionárias. [2]

## Fontes

1. What Is A Harvest Now Decrypt Later Attack?. IBM Think. publicado 2026-12-10. https://www.ibm.com/think/topics/harvest-now-decrypt-later (verificado 2026-12-18; tier 3: official site)
2. Order Directing Critical Utilities to Take Appropriate Actions in Response to Recent and Ongoing Developments in Cryptography. New York State Public Service Commission. publicado 2026-12-11. https://content.govdelivery.com/attachments/NYSDPSPO/2026/12/11/file_attachments/3894671/pr%2026115%20PSC%20Order%20Regarding%20Cybersecurity%20and%20AI%20Developments%20in%20Cryptography.pdf (verificado 2026-12-18; tier 2: academic or news)
3. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). publicado 2024-08-13. https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (verificado 2026-12-18; tier 1: government or public registry)
4. Post-quantum cryptography (PQC) - Cloudflare SSL/TLS docs. Cloudflare. publicado 2026-12-18. https://developers.cloudflare.com/ssl/post-quantum-cryptography/ (verificado 2026-12-18; tier 3: official site)
5. Post-quantum cryptography is still safe. Cloudflare Blog. publicado 2026-12-01. https://blog.cloudflare.com/pq-is-still-safe/ (verificado 2026-12-18; tier 3: official site)
6. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). publicado 2026-10-21. https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf (verificado 2026-12-18; tier 1: government or public registry)
7. Cloudflare denies it has been hacked after cryptobros spread rumors online. TechRadar. publicado 2026-12-11. https://www.techradar.com/pro/ai-has-many-scaremongers-and-naysayers-but-i-didnt-have-cryptobros-spreading-cloudflare-hack-rumors-on-my-bingo-card-for-2026 (verificado 2026-12-18; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Colher agora, decifrar depois (Harvest now, decrypt later)." Versão c06b09c9, 2026-12-18. https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later
---

Canonical page: [https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later](https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later)
