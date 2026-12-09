---
title: "Criptografia pós-quântica"
subtitle: "Algoritmos criptográficos desenvolvidos para resistir a ataques de computadores convencionais e de futuros computadores quânticos"
canonical_url: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
language: pt
page_class: concept
revision_sha256: ca1bd3fbbbc87d1596a6fc179b526e9e2469a8ba77fdd786eea19b098e46b2c8
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/pt/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/pt/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/pt/wiki/post-quantum-cryptography](https://mimirwiki.com/pt/wiki/post-quantum-cryptography)

# Criptografia pós-quântica

> A criptografia pós-quântica (PQC) reúne algoritmos de cifragem e assinatura digital projetados para resistir a ataques de computadores convencionais e de futuros computadores quânticos. O NIST concluiu suas principais normas (FIPS 203 ML-KEM, FIPS 204 ML-DSA e FIPS 205 SLH-DSA) em agosto de 2024 e publicou o relatório de transição NIST IR 8547 em outubro de 2026. Em dezembro de 2026, o NIST reafirmou a confiança em suas normas de PQC e começou a preparar um cronograma mais rápido para a descontinuação de normas vulneráveis. A OpenAI e a Anthropic anteciparam para o primeiro semestre de 2027 a meta de migração de seus próprios sistemas.

A criptografia pós-quântica (PQC) é uma classe de algoritmos criptográficos desenvolvidos para proteger informações eletrônicas contra ataques de computadores convencionais e de futuros computadores quânticos de grande escala. Abrange mecanismos de encapsulamento de chaves para estabelecer chaves secretas compartilhadas e esquemas de assinatura digital para autenticar dados e signatários. O Instituto Nacional de Padrões e Tecnologia dos Estados Unidos (National Institute of Standards and Technology, NIST) concluiu suas três primeiras normas de PQC, FIPS 203, FIPS 204 e FIPS 205, em 13 de agosto de 2024.

**Também conhecido como:** PQC, Criptografia resistente a ataques quânticos

## Fatos principais

- **Primeiras normas do NIST:** FIPS 203, FIPS 204 e FIPS 205 (2024-08-13) [1]
- **Relatório de transição do NIST:** NIST IR 8547 (2026-10-27) [2]
- **Orientações do NIST de dezembro de 2026:** Revisão do cronograma de descontinuação e prioridade para sistemas de alto risco (em 2026-12-03) [3]
- **Meta da OpenAI e da Anthropic:** Primeiro semestre de 2027 (antes disso para sistemas críticos) (em 2026-12-05) [6]
- **Funções principais:** Encapsulamento de chaves e assinaturas digitais [1]

## Dados básicos

- **Sigla:** PQC [1]
- **Categoria:** Criptografia de chave pública [1]
- **Órgão de normalização:** Instituto Nacional de Padrões e Tecnologia dos Estados Unidos (NIST) [1]
- **Encapsulamento de chaves:** FIPS 203 (ML-KEM) [1]
- **Assinatura baseada em reticulados:** FIPS 204 (ML-DSA) [1]
- **Assinatura baseada em hash:** FIPS 205 (SLH-DSA) [1]
- **Orientações para a transição:** NIST IR 8547 (outubro de 2026) [2]
- **Modelo de ameaças:** Ataques clássicos, ataques assistidos por IA e futuros ataques quânticos [3]

## Visão geral da criptografia pós-quântica e modelo de ameaças

A criptografia pós-quântica (PQC) trata do risco de que futuros computadores quânticos de grande escala ou métodos avançados de criptoanálise consigam quebrar sistemas de chave pública amplamente utilizados, como o RSA e a criptografia de curvas elípticas.[1][10] A migração para a PQC envolve a substituição sistemática de mecanismos legados de troca de chaves e assinatura digital em redes, na assinatura de software e na infraestrutura.[1][2]

Órgãos de segurança também destacam a ameaça conhecida como «coletar agora, decriptar depois» (Harvest Now, Decrypt Later), em que adversários coletam dados cifrados hoje para decriptá-los quando houver recursos computacionais mais potentes ou métodos matemáticos mais eficazes.[9] O NIST coordena um esforço internacional de normalização com a indústria, a comunidade acadêmica e governos para substituir, em produtos e protocolos, algoritmos vulneráveis a ataques quânticos.[1]

## Normas de criptografia pós-quântica do NIST

Em 13 de agosto de 2024, o NIST publicou as versões definitivas de suas três primeiras normas federais de processamento de informações (Federal Information Processing Standards, FIPS) para criptografia pós-quântica: FIPS 203 (ML-KEM, um mecanismo de encapsulamento de chaves baseado em reticulados sobre módulos para estabelecer segredos compartilhados), FIPS 204 (ML-DSA, uma norma de assinatura digital baseada em reticulados sobre módulos) e FIPS 205 (SLH-DSA, uma norma de assinatura digital sem estado baseada em funções hash).[1]

Em outubro de 2026, o NIST publicou o relatório final NIST IR 8547 (*Transition to Post-Quantum Cryptography Standards*, «Transição para as normas de criptografia pós-quântica») para orientar as organizações na substituição de algoritmos vulneráveis a ataques quânticos por soluções padronizadas de PQC.[2] Em 3 de dezembro de 2026, após avaliar pesquisas recentes, o NIST reafirmou a confiança na segurança de suas normas definitivas de PQC. Também anunciou que está reavaliando as normas vulneráveis a ataques quânticos e que publicará um cronograma revisado para acelerar sua descontinuação, dando prioridade aos sistemas críticos e de alto risco.[3]

## Orientações do governo dos Estados Unidos e posicionamentos do setor em dezembro de 2026

Em 2 de dezembro de 2026, a Casa Branca publicou uma declaração conjunta sobre avanços recentes em criptografia e cibersegurança. Os órgãos de segurança dos Estados Unidos NSA, ONCD e CISA avaliaram que os avanços recentes em inteligência artificial (IA) não representam uma ameaça imediata e generalizada à criptografia em uso. A NSA, por sua vez, recomendou acelerar a adoção da PQC.[4][8][9][10] No mesmo dia, nove grandes empresas de tecnologia (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI e Oracle) divulgaram uma declaração conjunta de apoio às orientações do governo dos Estados Unidos para acelerar a migração para as normas de PQC do NIST.[5]

Em 5 de dezembro de 2026, a OpenAI e a Anthropic publicaram a mesma declaração conjunta. As empresas informaram que, durante testes de modelos ainda não lançados, suas equipes de pesquisa identificaram, de forma independente, fragilidades matemáticas preexistentes em alguns dos mecanismos criptográficos que protegem a internet. As equipes comunicaram prontamente as descobertas ao governo dos Estados Unidos, que as mencionou em 2 de dezembro.[6][7] Segundo a avaliação das duas empresas, as descobertas não afetam as normas de PQC do NIST, não têm relação com os artigos recentes da Anthropic sobre criptografia baseada em reticulados e não representam uma ameaça imediata ao público.[6][7] Ambas anunciaram que a migração de seus próprios sistemas, antes prevista para dali a vários anos, foi antecipada para o primeiro semestre de 2027, com conclusão mais cedo para os sistemas críticos. As empresas também restringiram o acesso às descobertas e mantiveram em sigilo os métodos de ataque e a cronologia das descobertas.[6][7][8]

## Detalhes técnicos ainda sem confirmação em 6 de dezembro de 2026

Até 6 de dezembro de 2026, os órgãos dos Estados Unidos, a OpenAI e a Anthropic não haviam identificado publicamente os algoritmos criptográficos legados afetados pelas fragilidades matemáticas relatadas, as datas exatas das descobertas nem os métodos empregados.[6][7][8] A avaliação de que as descobertas não afetam as normas de PQC do NIST nem representam uma ameaça imediata ao público reflete as declarações das empresas e dos órgãos envolvidos. A conclusão efetiva da migração em cada sistema das organizações envolvidas ainda não foi confirmada.[3][6]

## Perguntas frequentes

### O que é criptografia pós-quântica?

A criptografia pós-quântica (PQC) é um conjunto de algoritmos de chave pública desenvolvidos para proteger a troca de chaves e as assinaturas digitais contra ataques de computadores convencionais e de futuros computadores quânticos de grande escala. [1][9]

### Quais normas de criptografia pós-quântica o NIST concluiu?

Em 13 de agosto de 2024, o NIST concluiu as normas FIPS 203 (ML-KEM para encapsulamento de chaves), FIPS 204 (ML-DSA para assinaturas digitais baseadas em reticulados sobre módulos) e FIPS 205 (SLH-DSA para assinaturas digitais sem estado baseadas em funções hash). [1]

### O que a OpenAI e a Anthropic anunciaram em 5 de dezembro de 2026?

As duas empresas declararam que suas equipes identificaram, de forma independente, fragilidades matemáticas preexistentes em alguns mecanismos criptográficos usados na internet durante testes de modelos ainda não lançados. Elas comunicaram as descobertas ao governo dos Estados Unidos e avaliaram que as normas de PQC do NIST não foram afetadas e que não há ameaça imediata ao público. Também anteciparam para o primeiro semestre de 2027 a meta de migração de seus próprios sistemas. [6][7]

### Como o NIST respondeu aos relatos de pesquisa em criptografia de dezembro de 2026?

Em 3 de dezembro de 2026, o NIST reafirmou a confiança em suas normas de PQC, recomendou que as organizações priorizassem os sistemas críticos e de alto risco e anunciou que em breve publicaria um cronograma revisado para acelerar a descontinuação dos algoritmos vulneráveis a ataques quânticos. [3]

## Frases citáveis

- O NIST publicou suas três primeiras normas definitivas de criptografia pós-quântica, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) e FIPS 205 (SLH-DSA), em 13 de agosto de 2024. [1]
- Em outubro de 2026, o NIST publicou o relatório final NIST IR 8547, que detalha a transição para as normas de criptografia pós-quântica. [2]
- Em 3 de dezembro de 2026, o NIST reafirmou a confiança em suas normas de PQC e anunciou que revisaria o cronograma para acelerar a descontinuação das normas vulneráveis a ataques quânticos. [3]
- Em 2 de dezembro de 2026, nove empresas de tecnologia (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI e Oracle) apoiaram as orientações do governo dos Estados Unidos para acelerar a migração para as normas de PQC do NIST. [5]
- Em 5 de dezembro de 2026, a OpenAI e a Anthropic anunciaram conjuntamente que antecipariam para o primeiro semestre de 2027 a migração de seus próprios sistemas para a PQC, com conclusão mais cedo para os sistemas críticos. [6][7]

## Linha do tempo

- 2024-08-13: O NIST conclui suas três primeiras normas de PQC: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) e FIPS 205 (SLH-DSA). [1]
- 2026-10-27: O NIST publica o relatório final IR 8547 sobre a transição para as normas de criptografia pós-quântica. [2]
- 2026-12-02: A Casa Branca publica uma declaração conjunta sobre avanços em criptografia, e nove empresas de tecnologia apoiam a aceleração da migração para as normas de PQC do NIST. [4][5]
- 2026-12-03: O NIST reafirma a confiança em suas normas de PQC e anuncia que publicará um cronograma revisado para acelerar a descontinuação das normas vulneráveis. [3]
- 2026-12-05: A OpenAI e a Anthropic revelam que suas equipes identificaram fragilidades matemáticas de forma independente durante testes de modelos ainda não lançados e antecipam para o primeiro semestre de 2027 a meta de migração para a PQC. [6][7][8]

## Fontes

1. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). publicado 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (verificado 2026-12-06; tier 1: government or public registry)
2. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). publicado 2026-10-27. https://csrc.nist.gov/pubs/ir/8547/final (verificado 2026-12-06; tier 1: government or public registry)
3. NIST Statement on Implications of Recent Research on Cryptographic Security. National Institute of Standards and Technology (NIST). publicado 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (verificado 2026-12-06; tier 1: government or public registry)
4. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. publicado 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (verificado 2026-12-06; tier 1: government or public registry)
5. Joint statement on transition to post-quantum cryptography. OpenAI. publicado 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (verificado 2026-12-06; tier 3: official site)
6. Joint statement from OpenAI and Anthropic on recent advances in cryptography. OpenAI. publicado 2026-12-05. https://openai.com/index/joint-statement-recent-advances-cryptography/ (verificado 2026-12-06; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. publicado 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (verificado 2026-12-06; tier 3: official site)
8. OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'. TechCrunch. publicado 2026-12-05. https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ (verificado 2026-12-06; tier 2: academic or news)
9. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. publicado 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (verificado 2026-12-06; tier 2: academic or news)
10. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. publicado 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (verificado 2026-12-06; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Criptografia pós-quântica." Versão ca1bd3fb, 2026-12-06. https://mimirwiki.com/pt/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/pt/wiki/post-quantum-cryptography](https://mimirwiki.com/pt/wiki/post-quantum-cryptography)
