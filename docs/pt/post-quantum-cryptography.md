---
title: "Criptografia Pós-Quântica"
subtitle: "cifras que saem de uso, datas e substitutos"
canonical_url: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
language: pt
page_class: concept
revision_sha256: 97e2e4c7eb997c1197b31574b1699a5a09e407e88588130aff096358fb0a4546
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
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

# Criptografia Pós-Quântica

> A criptografia pós-quântica (PQC) é uma criptografia projetada para resistir a computadores quânticos e, pelo cronograma do NIST de 30 de dezembro de 2026, as curvas amplamente usadas P-256 e Ed25519 são permitidas para novos usos somente até 31 de dezembro de 2027. O NIST planeja considerar o RSA obsoleto após 31 de dezembro de 2028 e proibir a criptografia de chave pública vulnerável à computação quântica após 31 de dezembro de 2032. Os padrões substitutos são ML-KEM, ML-DSA e SLH-DSA. Este cronograma substitui as datas de outubro de 2026 previstas para 2030 e 2035. As organizações podem continuar usando o AES.

A criptografia pós-quântica (PQC, do inglês post-quantum cryptography) é um conjunto de métodos de criptografia e assinatura digital projetados para resistir a ataques tanto de computadores atuais quanto de futuros computadores quânticos. A criptografia de chave pública permite que dois computadores concordem com uma chave secreta compartilhada ou verifiquem a identidade um do outro, e a PQC substitui os métodos mais antigos de chave pública que futuros computadores quânticos poderiam quebrar. O Instituto Nacional de Padrões e Tecnologia dos EUA (NIST, National Institute of Standards and Technology), a agência federal de padronização, publicou seus três primeiros padrões finais de PQC em agosto de 2024.

**Também conhecido como:** PQC, Criptografia resistente à computação quântica, NIST PQC

## Fatos principais

- **Primeiros padrões PQC do NIST:** ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205), 13 de agosto de 2024 [4]
- **Limite para novo uso de P-256 e Ed25519:** Proibidas após 31 de dezembro de 2027 (obsoletas em dezembro de 2026) (em 2026-12-30) [1]
- **Data de obsolescência do RSA:** Obsoleto após 31 de dezembro de 2028 (2048 bits ou maior) (em 2026-12-30) [2]
- **Meta de desativação completa:** Proibição planejada após 31 de dezembro de 2032 (em 2026-12-30) [1]
- **Status do AES e SHA-2:** AES e SHA-256, SHA-384 e SHA-512 continuam aceitáveis (em 2026-12-30) [10]
- **Prazos prioritários federais:** Troca de chaves até 31 de dez. de 2030; assinaturas até 31 de dez. de 2031 (EO 14412) [6]

## Dados básicos

- **Abreviação:** PQC [1]
- **Órgão de padronização:** Instituto Nacional de Padrões e Tecnologia (National Institute of Standards and Technology, NIST) [4]
- **Padrão de troca de chaves:** ML-KEM (FIPS 203) [1]
- **Padrão de assinatura baseado em reticulados:** ML-DSA (FIPS 204) [1]
- **Padrão de assinatura baseado em hash:** SLH-DSA (FIPS 205) [1]
- **Primeiros padrões lançados:** 13 de agosto de 2024 [4]
- **Cronograma revisado do NIST:** 30 de dezembro de 2026 [1]
- **Obsoletas imediatamente:** Curvas elípticas abaixo de 384 bits (incluindo P-256 e Ed25519) (em 2026-12-30) [1]
- **Proibidos imediatamente:** Assinatura DSA; Diffie-Hellman de corpo finito com parâmetros do tipo FIPS 186 (em 2026-12-30) [10]
- **P-256 e Ed25519 proibidas:** Após 31 de dezembro de 2027 (exceção para verificação legada) (em 2026-12-30) [1]
- **RSA e P-384+ obsoletos:** Após 31 de dezembro de 2028 (em 2026-12-30) [1]
- **Proibição geral planejada:** Após 31 de dezembro de 2032 (em 2026-12-30) [1]
- **Criptografia inalterada:** AES (FIPS 197) continua aceitável para todos os usos (em 2026-12-30) [2]
- **Suporte a troca de chaves em navegadores:** Chrome 131+, Edge 131+, Firefox 132+ (desktop), Safari 26+ (em 2026-06-24) [11]

## O que é a criptografia pós-quântica

A criptografia pós-quântica (PQC) protege mensagens e contas digitais contra ataques tanto dos computadores atuais quanto de futuros computadores quânticos.[5] A segurança online cotidiana depende da criptografia de chave pública.[5] A criptografia de chave pública permite que dois computadores concordem com uma chave secreta compartilhada ou confirmem a identidade um do outro ao se conectarem pela primeira vez.[5]

Os métodos comuns de chave pública incluem o RSA e a criptografia de curvas elípticas, que abrange curvas amplamente utilizadas chamadas P-256 e Ed25519.[1] Sites e aplicativos também utilizam assinaturas digitais, que são valores que comprovam quem enviou os dados e demonstram que o conteúdo permaneceu intacto.[5]

Pesquisadores alertam que um futuro computador quântico poderia resolver os problemas matemáticos por trás da criptografia RSA e de curvas elípticas muito mais rápido do que os computadores comuns.[1][5] Agências de segurança também citam ataques do tipo coletar agora, descriptografar depois (harvest now, decrypt later), nos quais invasores salvam dados criptografados hoje para desbloqueá-los mais tarde com um computador quântico.[5][6] Para se preparar com antecedência, o Instituto Nacional de Padrões e Tecnologia dos EUA (NIST), a agência federal de padronização, publicou seus três primeiros padrões finais de PQC em 13 de agosto de 2024.[4]

## Cronograma de criptografia pós-quântica do NIST

Em 30 de dezembro de 2026, o NIST atualizou suas páginas de Transições de Algoritmos Criptográficos (Cryptographic Algorithm Transitions) com um cronograma acelerado para desativar a criptografia de chave pública vulnerável à computação quântica.[1][2] A tabela abaixo resume as datas de status do NIST em 30 de dezembro de 2026.[1][2][10]

| Quando | Algoritmo | Status |
| --- | --- | --- |
| Agora (dezembro de 2026) | Criptografia de curvas elípticas abaixo de 384 bits (incluindo P-256 e Ed25519) | Obsoleto (Deprecated) |
| Agora (dezembro de 2026) | Assinaturas digitais DSA | Proibido (Disallowed) |
| Agora (dezembro de 2026) | Diffie-Hellman de corpo finito com parâmetros do tipo FIPS 186 | Proibido |
| Após 31 de dezembro de 2027 | Criptografia de curvas elípticas abaixo de 384 bits | Proibido (exceto para verificação legada e leitura de dados protegidos mais antigos) |
| Após 31 de dezembro de 2028 | RSA (2048 bits ou maior) e curvas elípticas de 384 bits ou maiores (P-384 e superiores) | Obsoleto |
| Após 31 de dezembro de 2032 | Toda criptografia de chave pública vulnerável à computação quântica | Proibição planejada |

O NIST define cada status cuidadosamente em seu guia de transição.[2] Obsoleto significa que uma organização ainda pode usar o algoritmo, mas ele apresenta riscos de segurança que o usuário deve avaliar.[2] Proibido significa que uma organização não pode mais usar o algoritmo para aquela finalidade.[2] O uso legado permite verificar assinaturas mais antigas ou recalcular chaves apenas para dados que os sistemas protegeram anteriormente.[2]

Este cronograma de 30 de dezembro substitui o plano anterior presente no Relatório Interno (IR) 8547 do NIST, de 27 de outubro de 2026.[1][9] Aquele relatório de outubro havia definido a obsolescência do RSA e da criptografia de curvas elípticas para depois de 2030 e a proibição para depois de 2035.[9] O NIST declarou em 30 de dezembro de 2026 que os status e datas em sua página de transições substituem as diretrizes presentes na SP 800-131A e no NIST IR 8547.[1]

## O que substitui a criptografia legada na criptografia pós-quântica

O NIST publicou três padrões pós-quânticos finais em 13 de agosto de 2024 para substituir a troca de chaves e as assinaturas digitais vulneráveis à computação quântica.[4] A tabela abaixo relaciona tarefas comuns de segurança aos algoritmos mais antigos e seus substitutos do NIST.[1][2][4]

| Tarefa | Algoritmo atual | Padrão substituto |
| --- | --- | --- |
| Estabelecer uma chave secreta compartilhada | Diffie-Hellman de curvas elípticas (ECDH), RSA | ML-KEM (FIPS 203) |
| Assinaturas digitais | ECDSA, Ed25519, RSA | ML-DSA (FIPS 204) |
| Assinaturas digitais baseadas em hash | ECDSA, Ed25519, RSA | SLH-DSA (FIPS 205) |
| Criptografar dados com uma chave compartilhada | AES | Continuar usando AES |

O ML-KEM (FIPS 203) e o ML-DSA (FIPS 204) baseiam-se em problemas matemáticos de reticulados, enquanto o SLH-DSA (FIPS 205) baseia-se em funções de hash.[4][5] Ambas as famílias matemáticas são projetadas para permanecerem difíceis tanto para computadores clássicos quanto para computadores quânticos.[5]

As organizações não precisam substituir a criptografia simétrica que protege dados armazenados ou o tráfego de rede com uma chave compartilhada.[2] O NIST mantém o AES (FIPS 197) aceitável para todos os usos em 30 de dezembro de 2026.[2] O NIST também mantém as funções de hash SHA-256, SHA-384 e SHA-512 aceitáveis para todos os usos.[10]

## O que as agências dos EUA recomendam migrar primeiro para a criptografia pós-quântica

Em 30 de dezembro de 2026, cinco agências do governo dos EUA emitiram uma declaração conjunta complementar sobre criptografia pós-quântica.[3] A declaração lista essas cinco agências.[3]

- **ODNI:** Gabinete do Diretor de Inteligência Nacional (Office of the Director of National Intelligence), que coordena a inteligência dos EUA.[3]
- **ONCD:** Gabinete do Diretor Cibernético Nacional (Office of the National Cyber Director), o escritório de políticas cibernéticas da Casa Branca.[3]
- **NSA:** Agência de Segurança Nacional (National Security Agency), a agência de inteligência de defesa dos EUA.[3]
- **CISA:** Agência de Segurança Cibernética e de Infraestrutura (Cybersecurity and Infrastructure Security Agency), a agência federal de defesa cibernética.[3]
- **NIST:** Instituto Nacional de Padrões e Tecnologia (National Institute of Standards and Technology), a agência federal de padronização.[3]

A declaração conjunta identificou dois níveis de urgência para sistemas sensíveis.[3]

- **Mitigação imediata (mais vulneráveis):** DSA, grupos Diffie-Hellman obsoletos, como os grupos IKE 22, 23 e 24, e criptografia baseada em emparelhamento de curvas elípticas.[3]
- **Transição rápida:** Criptografia de curvas elípticas sobre corpos primos diferente de P-384 ou P-521, incluindo ECDH P-256, ECDSA P-256 e Ed25519.[3]

As agências recomendaram que as organizações priorizem ativos de alto valor e dados que devem permanecer secretos por muitos anos.[3] Também destacaram chaves usadas em sistemas de autenticação e confiança e sistemas expostos à internet.[3] A declaração constitui uma recomendação ao setor privado: o texto afirma que as agências estão aconselhando e incentivando fortemente a migração.[3]

As agências federais dos EUA já enfrentam prazos formais sob a Ordem Executiva 14412 (Executive Order 14412), assinada em 22 de junho de 2026.[6] A ordem exige que as agências federais migrem ativos de alto valor e sistemas de alto impacto para a troca de chaves PQC até 31 de dezembro de 2030.[6] As agências devem migrar esses mesmos sistemas para assinaturas digitais PQC até 31 de dezembro de 2031.[6] Os sistemas de segurança nacional seguem o conjunto de Algoritmos Comerciais de Segurança Nacional 2.0 (Commercial National Security Algorithm, CNSA 2.0) da NSA, utilizando o CNSA 1.0 até que o CNSA 2.0 esteja pronto.[3]

## Por que os prazos da criptografia pós-quântica foram antecipados e o que fazem os usuários comuns

Em 2026, laboratórios de IA de fronteira dos EUA divulgaram fragilidades matemáticas em certas criptografias tradicionais de chave pública, motivando uma declaração conjunta da Casa Branca em 2 de dezembro de 2026.[1][3][7] Em 5 de dezembro de 2026, a OpenAI e a Anthropic declararam que testes em modelos de IA não lançados revelaram fragilidades matemáticas preexistentes em parte da criptografia usada na internet.[8] Ambas as empresas relataram essas descobertas ao governo dos EUA.[8] Ambas afirmaram que as descobertas não representam ameaça imediata ao público e não afetam os padrões PQC do NIST, mantendo em sigilo os métodos de ataque e as datas de descoberta.[8]

O NIST avaliou a pesquisa e declarou em 30 de dezembro de 2026 que mantém a confiança em seus padrões PQC finalizados.[1] Ao mesmo tempo, agências dos EUA instaram as organizações a migrarem para a PQC com maior urgência e priorização clara.[3] O NIST observa que ninguém sabe quando surgirá um computador quântico capaz de quebrar a criptografia atual.[5] As estimativas de especialistas variam de alguns anos a algumas décadas.[5]

Para os usuários comuns da internet, os principais navegadores e sistemas operacionais já incluem a troca de chaves pós-quântica por padrão quando o site de destino também oferece suporte a PQC.[9][11] A documentação da Cloudflare, atualizada em 24 de junho de 2026, lista o suporte padrão à troca de chaves pós-quântica nos principais navegadores.[11]

- **Chrome:** Versão 131 e posteriores.[11]
- **Edge:** Versão 131 e posteriores.[11]
- **Firefox:** Versão 132 e posteriores no desktop.[11]
- **Safari:** Versão 26 e posteriores, incluindo iOS 26 e macOS 26.[11]

As assinaturas digitais pós-quânticas seguem em planejamento para o Chrome e ainda não foram implementadas no Safari, Edge ou Firefox.[11] Pessoas que utilizam essas versões de navegadores ou posteriores obtêm a troca de chaves pós-quântica sem alterar nenhuma configuração.[11]

## Perguntas frequentes

### O que é criptografia pós-quântica?

A criptografia pós-quântica (PQC) é um conjunto de algoritmos de criptografia e assinatura digital desenvolvidos para resistir a ataques tanto de computadores atuais quanto de futuros computadores quânticos. O NIST publicou seus três primeiros padrões finais de PQC em agosto de 2024 para substituir métodos mais antigos de criptografia de chave pública, como o RSA e a criptografia de curvas elípticas. [1][4][5]

### Quando P-256 e Ed25519 deixarão de ser permitidas pelo cronograma pós-quântico do NIST?

Pelo cronograma pós-quântico do NIST de 30 de dezembro de 2026, P-256 e Ed25519 serão proibidas para novas assinaturas e troca de chaves após 31 de dezembro de 2027. O NIST já classificou curvas elípticas menores que 384 bits como obsoletas em dezembro de 2026, permitindo apenas a verificação legada e o acesso a dados protegidos mais antigos após 2027. [1][2]

### Quando o NIST desativará o RSA em favor da criptografia pós-quântica?

O NIST planeja classificar chaves RSA de 2048 bits ou maiores como obsoletas após 31 de dezembro de 2028 e proibir toda criptografia de chave pública vulnerável à computação quântica após 31 de dezembro de 2032. Este cronograma de 30 de dezembro de 2026 substitui o plano do NIST de outubro de 2026, que previa a obsolescência após 2030 e a proibição após 2035. [1][2][9]

### O que substitui o RSA e as curvas elípticas na criptografia pós-quântica?

O NIST substitui a troca de chaves por RSA e curvas elípticas pelo ML-KEM (FIPS 203) e substitui as assinaturas digitais por RSA e curvas elípticas pelo ML-DSA (FIPS 204) ou SLH-DSA (FIPS 205). O NIST finalizou todos os três padrões em 13 de agosto de 2024. [1][4]

### A criptografia pós-quântica substitui o AES?

A criptografia pós-quântica não substitui o AES porque o AES criptografa dados com uma chave simétrica compartilhada, e não com matemática de chave pública. O NIST classifica o AES (FIPS 197) como aceitável para todos os usos em 30 de dezembro de 2026, juntamente com as funções de hash SHA-256, SHA-384 e SHA-512. [2][10]

### Usuários comuns da internet precisam fazer algo em relação à criptografia pós-quântica?

Usuários comuns da internet que utilizam um navegador recente já contam com criptografia pós-quântica sem alterar nenhuma configuração. O Chrome 131+, o Edge 131+, o Firefox 132+ para desktop e o Safari 26+ ativam a troca de chaves pós-quântica por padrão, e ela funciona quando o servidor do site também oferece suporte. [9][11]

## Frases citáveis

- O NIST finalizou seus três primeiros padrões de criptografia pós-quântica, ML-KEM (FIPS 203), ML-DSA (FIPS 204) e SLH-DSA (FIPS 205), em 13 de agosto de 2024. [4]
- Em 30 de dezembro de 2026, o NIST classificou como obsoleta a criptografia de curvas elípticas menor que 384 bits, incluindo P-256 e Ed25519, e definiu a proibição para novos usos após 31 de dezembro de 2027. [1][2]
- Pelo cronograma do NIST de 30 de dezembro de 2026, o RSA (2048 bits ou maior) e as curvas elípticas de 384 bits ou maiores tornam-se obsoletos após 31 de dezembro de 2028, e os algoritmos de chave pública vulneráveis à computação quântica têm proibição planejada após 31 de dezembro de 2032. [1][2]
- O NIST declarou em 30 de dezembro de 2026 que seu cronograma atualizado de Transições de Algoritmos Criptográficos substitui as diretrizes de transição de 2030 e 2035 presentes no NIST IR 8547 e na SP 800-131A. [1][9]
- O NIST classifica o AES (FIPS 197) e as funções de hash SHA-256, SHA-384 e SHA-512 como aceitáveis para todos os usos em 30 de dezembro de 2026. [2][10]
- Em 30 de dezembro de 2026, ODNI, ONCD, NSA, CISA e NIST recomendaram a mitigação imediata do DSA, de grupos Diffie-Hellman obsoletos e da criptografia de curvas elípticas baseada em emparelhamento. [3]
- A Ordem Executiva 14412, assinada em 22 de junho de 2026, determina que as agências federais dos EUA migrem ativos de alto valor e sistemas de alto impacto para a troca de chaves pós-quântica até 31 de dezembro de 2030 e para assinaturas digitais até 31 de dezembro de 2031. [6]
- Em 5 de dezembro de 2026, a OpenAI e a Anthropic declararam conjuntamente que as fragilidades matemáticas encontradas durante testes de modelos não lançados não afetam os padrões pós-quânticos do NIST e não representam ameaça imediata ao público. [8]

## Linha do tempo

- 2024-08-13: O NIST publica seus três primeiros padrões finais de criptografia pós-quântica: ML-KEM (FIPS 203), ML-DSA (FIPS 204) e SLH-DSA (FIPS 205). [4]
- 2026-06-22: A Casa Branca emite a Ordem Executiva 14412, estabelecendo prazos de migração pós-quântica em 2030 e 2031 para sistemas prioritários federais dos EUA. [6]
- 2026-10-27: O NIST publica o relatório final IR 8547, definindo inicialmente a obsolescência após 2030 e a proibição após 2035 para criptografia de chave pública vulnerável à computação quântica. [9]
- 2026-12-02: A Casa Branca emite uma declaração conjunta sobre avanços recentes nas capacidades criptográficas e de segurança cibernética. [7]
- 2026-12-05: A Anthropic e a OpenAI relatam conjuntamente a descoberta de fragilidades matemáticas em parte da criptografia da internet durante testes de modelos não lançados, afirmando que os padrões PQC do NIST permanecem inalterados. [8]
- 2026-12-30: O NIST divulga seu cronograma acelerado de transição de algoritmos para 2027, 2028 e 2032, e cinco agências dos EUA publicam prioridades complementares de migração. [1][2][3]

## Fontes

1. Cryptographic Algorithm Transitions. National Institute of Standards and Technology (NIST). publicado 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions (verificado 2026-12-31; tier 1: government or public registry)
2. Cryptographic Algorithm Transitions - Transition Timelines. National Institute of Standards and Technology (NIST). publicado 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions/timelines (verificado 2026-12-31; tier 1: government or public registry)
3. USG Follow-Up Joint Statement on Post Quantum Cryptography. National Institute of Standards and Technology (NIST). publicado 2026-12-30. https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography (verificado 2026-12-31; tier 1: government or public registry)
4. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). publicado 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (verificado 2026-12-31; tier 1: government or public registry)
5. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (verificado 2026-12-31; tier 1: government or public registry)
6. Securing the Nation Against Advanced Cryptographic Attacks. The White House. publicado 2026-06-22. https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/ (verificado 2026-12-31; tier 1: government or public registry)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. publicado 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (verificado 2026-12-31; tier 1: government or public registry)
8. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. publicado 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (verificado 2026-12-31; tier 3: official site)
9. NIST Finalizes Its Post-Quantum Transition Plan, Deprecating RSA and ECC at All Approved Key Sizes After 2030. PostQuantum.com. publicado 2026-10-28. https://postquantum.com/security-pqc/nist-ir-8547-final/ (verificado 2026-12-31; tier 2: academic or news)
10. U.S. Government Issues Accelerated PQC Migration Timelines and Specific Algorithm Warnings Following Frontier SI Lab Disclosures. Quantum Computing Report. publicado 2026-12-30. https://quantumcomputingreport.com/u-s-government-issues-accelerated-pqc-migration-timelines-and-specific-algorithm-warnings-following-frontier-si-lab-disclosures/ (verificado 2026-12-31; tier 2: academic or news)
11. PQC support. Cloudflare. publicado 2026-06-24. https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/ (verificado 2026-12-31; tier 3: official site)

## Citar esta página

Mimirwiki. "Criptografia Pós-Quântica." Versão 97e2e4c7, 2026-12-31. https://mimirwiki.com/pt/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/pt/wiki/post-quantum-cryptography](https://mimirwiki.com/pt/wiki/post-quantum-cryptography)
