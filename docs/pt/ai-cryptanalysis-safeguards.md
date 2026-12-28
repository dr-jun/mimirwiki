---
title: "Salvaguardas de criptoanálise em IA"
subtitle: "Regras que impedem o Claude, o ChatGPT e o Gemini de ajudar a quebrar criptografias amplamente utilizadas"
canonical_url: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards
language: pt
page_class: concept
revision_sha256: 22cd79fb219eac972b23bc06ae5b4988feb732d8e3c896734235e05df9c8e4a9
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards.md
  txt: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards.txt
  json: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards.json
  jsonld: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards
  ko: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards
  ja: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards
  zh: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards
  es: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards
  de: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards
  fr: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards
  ru: https://mimirwiki.com/ru/wiki/ai-cryptanalysis-safeguards
  it: https://mimirwiki.com/it/wiki/ai-cryptanalysis-safeguards
  hi: https://mimirwiki.com/hi/wiki/ai-cryptanalysis-safeguards
  ar: https://mimirwiki.com/ar/wiki/ai-cryptanalysis-safeguards
---

> Canonical page: [https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards)

# Salvaguardas de criptoanálise em IA

> Em dezembro de 2026, a Anthropic (8 de dezembro), a OpenAI (17 de dezembro) e o Google (27 de dezembro) restringiram separadamente seus modelos de IA de auxiliar em novos ataques contra criptografias amplamente utilizadas ou na matemática por trás delas. As salvaguardas seguiram-se a revelações de que modelos não lançados ajudaram a encontrar vulnerabilidades em algumas criptografias existentes, enquanto agências governamentais e as empresas afirmaram que as descobertas não representavam uma ameaça imediata ao público.

As salvaguardas de criptoanálise em IA são regras de uso e filtros automatizados que a Anthropic, a OpenAI e o Google introduziram em dezembro de 2026 para que seus modelos de inteligência artificial (IA) não ajudem ninguém a encontrar novas formas de quebrar a criptografia que protege serviços bancários, aplicativos de mensagens e outros sistemas on-line. A criptoanálise é o estudo de como quebrar a criptografia sem a chave. As regras proíbem esse tipo de solicitação, e os filtros a bloqueiam ou a encaminham para um modelo anterior. Aprender sobre criptografia e utilizá-la continuam permitidos.

**Também conhecido como:** salvaguardas de criptoanálise, restrições de criptografia em IA, salvaguardas de criptoanálise do Gemini, salvaguardas de criptoanálise do Claude

## Fatos principais

- **Anthropic:** Em vigor desde 8 de dezembro de 2026; menos de 0,006% das sessões do Claude Opus afetadas (estimativa da empresa) (em 2026-12-08) [2]
- **OpenAI:** Proibição na política de uso em vigor desde 17 de dezembro de 2026 (em 2026-12-17) [5]
- **Google:** Implantação iniciada em 27 de dezembro de 2026 no Gemini 4 Carbon e no Gemini 4 Neon (em 2026-12-27) [1]
- **Migração das próprias empresas para criptografia pós-quântica:** Primeiro semestre de 2027 (Anthropic e OpenAI) [7]
- **Carta aberta pedindo acesso para pesquisadores:** 338 assinaturas (22 de dezembro de 2026) (em 2026-12-22) [12]

## Dados básicos

- **Tipo:** Regras de política de uso e filtros automatizados para modelos de IA [2]
- **Data de início na Anthropic:** 2026-12-08 (expandida em 2026-12-21) [2]
- **Data de início na OpenAI:** 2026-12-17 (programa-piloto anunciado em 2026-12-21) [5]
- **Data de início no Google:** 2026-12-27 (implantação inicial) [1]
- **Evento-chave de contexto:** Comunicado de agências dos EUA em 2 de dez.; declaração conjunta Anthropic-OpenAI em 5 de dez. [7]
- **Limite de escopo:** Aplica-se apenas aos clientes das três empresas [12]
- **Carta de pesquisadores:** 338 assinaturas até 22 de dezembro de 2026 [12]

## Salvaguardas de criptoanálise em IA introduzidas pela Anthropic, OpenAI e Google

A [Anthropic](https://mimirwiki.com/pt/wiki/anthropic), a [OpenAI](https://mimirwiki.com/pt/wiki/openai) e o Google introduziram salvaguardas de criptoanálise em IA nessa ordem durante dezembro de 2026.[1][2][5] A tabela compara o que cada empresa publicou.[1][2][5]

| Empresa | Início | Modelos | O que é proibido | Efeito esperado, segundo a empresa |
| --- | --- | --- | --- | --- |
| Anthropic | 2026-12-08 [2] | Claude Opus 5.5, Fable 5.2 e Mythos 5.2 [2] | Desenvolver maneiras novas ou melhores de quebrar criptografias amplamente utilizadas, incluindo esquemas mais antigos, ou de resolver os problemas matemáticos dos quais elas dependem [3] | Menos de 0,006% das sessões do Opus [2] |
| OpenAI | 2026-12-17 [5] | Todos os modelos cobertos por suas Políticas de Uso (Usage Policies) [5] | Desenvolver ou aprimorar ataques a criptografias amplamente utilizadas, incluindo trabalho matemático que avance direta e materialmente um ataque desse tipo [5] | Nenhum número informado na política [5] |
| Google | 2026-12-27 [1] | Gemini 4 Carbon e [Gemini 4 Neon](https://mimirwiki.com/pt/wiki/gemini-4-neon) inicialmente [1] | Quebrar criptografias amplamente utilizadas, enfraquecer os problemas matemáticos difíceis por trás delas ou realizar trabalhos de teoria da complexidade que afetem a criptografia [1] | Um número limitado de solicitações muito específicas [1] |

A Anthropic tornou seus filtros mais rigorosos em 21 de dezembro de 2026 com o [Claude Opus 5.6 e o Sonnet 5.6](https://mimirwiki.com/pt/wiki/claude-5-6). Eles reagem à maior parte das pesquisas em criptografia, teoria dos números, teoria da complexidade e algoritmos quânticos, bem como a algumas em geometria algébrica e combinatória, encaminhando essas solicitações para o Opus 5.5 ou o Sonnet 5.5.[4] A Anthropic também limitou esse tipo de trabalho dentro da empresa a uma pequena equipe que testa e repara criptografias para fins de defesa.[4] O Google afirmou que atualizará sua Política de Uso Proibido de IA Generativa (Generative AI Prohibited Use Policy) para declarar a proibição de forma mais clara.[1]

As salvaguardas cobrem apenas os clientes dessas três empresas. Elas não se aplicam aos modelos de outras empresas nem a modelos de pesos abertos (open-weight models) que as pessoas executam em seus próprios servidores.[12]

## O que as pessoas ainda podem fazer sob as salvaguardas de criptoanálise em IA

Sob as salvaguardas de criptoanálise em IA, todas as três empresas continuam permitindo que as pessoas aprendam sobre criptografia e a utilizem.[1][3][5]

- **Anthropic:** Permite aprender, ensinar, explicar pesquisas publicamente conhecidas, usar e implementar criptografia, projetar novos esquemas criptográficos e trabalhar em áreas da matemática não relacionadas.[3]
- **OpenAI:** Permite explicar pesquisas publicamente conhecidas, usar criptografia, projetar novos esquemas criptográficos e realizar pesquisas matemáticas não relacionadas a ataques contra sistemas amplamente utilizados.[5]
- **Google:** Afirma que os usuários ainda podem migrar códigos para [criptografia pós-quântica](https://mimirwiki.com/pt/wiki/post-quantum-cryptography) (nova criptografia projetada para resistir a computadores quânticos), proteger softwares com bibliotecas criptográficas, conduzir auditorias de segurança, estudar criptografia acadêmica tradicional e redigir ou verificar demonstrações matemáticas.[1]

Os filtros também podem interromper trabalhos legítimos. O Google afirmou que recusas desnecessárias podem ocorrer ocasionalmente e que está refinando seus filtros.[1] A Anthropic disse que seus filtros podem bloquear a criação de novas criptografias e pesquisas matemáticas que se sobreponham a esse campo, como a teoria dos números.[2]

## Por que as salvaguardas de criptoanálise em IA foram introduzidas em dezembro de 2026

Em 2 de dezembro de 2026, o Gabinete do Diretor Cibernético Nacional dos EUA (Office of the National Cyber Director, ONCD), a Agência de Segurança Nacional (National Security Agency, NSA) e a Agência de Segurança Cibernética e de Infraestrutura (Cybersecurity and Infrastructure Security Agency, CISA) emitiram uma declaração conjunta observando que empresas de IA dos EUA haviam revelado descobertas que afetavam parte da criptografia atualmente em uso.[8] As agências avaliaram que esses avanços recentes de IA não representavam uma "ameaça imediata e generalizada" a essa criptografia, ao mesmo tempo em que instaram a indústria e o governo a atualizar rapidamente a infraestrutura digital.[8]

Três dias depois, em 5 de dezembro de 2026, a Anthropic e a OpenAI publicaram uma declaração conjunta informando que pesquisadores de ambas as empresas, ao testar modelos ainda não lançados, haviam encontrado separadamente vulnerabilidades em parte da criptografia que protege a internet.[7] De acordo com as duas empresas, as vulnerabilidades estão na matemática subjacente e sempre existiram. Elas afirmaram que as falhas não afetam os padrões pós-quânticos do Instituto Nacional de Padrões e Tecnologia (National Institute of Standards and Technology, NIST) e não representam uma ameaça imediata ao público.[7] Nem as empresas nem as agências revelaram qual criptografia foi afetada.[8][12] Ambas as empresas declararam que migrariam seus próprios sistemas para a [criptografia pós-quântica](https://mimirwiki.com/pt/wiki/post-quantum-cryptography) até o primeiro semestre de 2027.[7]

## Revisão governamental e cronograma pós-quântico do NIST

Em 3 de dezembro de 2026, o NIST declarou que mantém a confiança em seus padrões de criptografia pós-quântica e que planeja divulgar um cronograma acelerado para descontinuar gradualmente criptografias mais antigas vulneráveis a computadores quânticos.[9]

Separadamente, o site The Next Web resumiu uma reportagem da Reuters de 6 de dezembro de 2026, baseada em duas fontes não identificadas, afirmando que a NSA estava avaliando propostas para exigir credenciais de segurança governamentais para trabalhos sensíveis de criptografia no setor de IA, limitar até que ponto usuários comerciais de IA podem sondar criptografias em busca de falhas e dar à agência acesso prioritário a descobertas significativas.[10] A Reuters observou que não pôde determinar se essas propostas se tornariam regras governamentais formais ou como seriam aplicadas.[10]

## Respostas de pesquisadores de criptografia e das empresas

Em 11 de dezembro de 2026, pesquisadores de criptografia publicaram uma carta aberta pedindo à Anthropic e à OpenAI que fornecessem acesso a modelos de fronteira sob salvaguardas restritas contra o uso indevido.[11] A carta argumentava que os defensores também precisam encontrar e corrigir vulnerabilidades antes que os invasores o façam e que, como os adversários podem usar outros modelos, restrições amplas aos defensores podem dar vantagem aos invasores.[11] Até 22 de dezembro de 2026, 338 pessoas haviam assinado em caráter pessoal (207 acadêmicos, 71 profissionais da indústria e 60 estudantes ou pesquisadores de pós-doutorado), incluindo o coinventor da criptografia de chave pública Martin Hellman e os criadores do AES Joan Daemen e Vincent Rijmen.[12]

Em 21 de dezembro de 2026, o conselho da Associação Internacional para Pesquisa Criptológica (International Association for Cryptologic Research, IACR) opôs-se à supervisão governamental e à exigência de credenciais de segurança para pesquisas independentes, defendendo, em vez disso, amplo acesso para pesquisadores e um mecanismo de recurso para trabalhos legítimos bloqueados.[12] No mesmo dia, a Anthropic afirmou que estava começando com filtros rigorosos porque uma única tentativa bem-sucedida de contorná-los poderia comprometer a privacidade em toda a internet, e que planeja torná-los mais específicos posteriormente.[4] A OpenAI, em seu anúncio do [GPT-6.2 Cyber](https://mimirwiki.com/pt/wiki/gpt-6-cyber), disse que planeja um programa-piloto chamado Daybreak for Cryptography para ampliar gradualmente o acesso de pesquisadores, sem informar uma data de início.[6][12]

## Perguntas frequentes

### O que são as salvaguardas de criptoanálise em IA?

As salvaguardas de criptoanálise em IA são regras de uso e filtros automatizados que a Anthropic, a OpenAI e o Google introduziram em dezembro de 2026. Elas impedem que os modelos de IA das empresas ajudem a encontrar novas maneiras de quebrar criptografias amplamente utilizadas ou de resolver os problemas matemáticos por trás delas. [1][2][5]

### O ChatGPT, o Claude ou o Gemini ainda responderão a perguntas sobre criptografia?

Sim. O ChatGPT, o Claude e o Gemini continuam explicando pesquisas publicadas e ajudando as pessoas a aprender sobre criptografia, usá-la em softwares e migrar códigos para padrões pós-quânticos. Solicitações que pareçam uma busca por novos ataques podem ser bloqueadas, e o Claude Opus 5.6 e o Sonnet 5.6 encaminham a maior parte das pesquisas em criptografia para modelos 5.5 anteriores. [1][3][4][5]

### A IA já quebrou criptografias amplamente utilizadas?

A Anthropic e a OpenAI afirmaram em 5 de dezembro de 2026 que seus modelos ainda não lançados encontraram vulnerabilidades em parte da criptografia que protege a internet. Elas não disseram qual criptografia foi afetada nem publicaram um ataque, e declararam que as descobertas não representam uma ameaça imediata ao público. [7][12]

### Os aplicativos bancários e de mensagens são seguros?

Agências dos EUA e as duas empresas afirmaram que não há ameaça imediata. Em 2 de dezembro de 2026, as agências declararam que os recentes avanços em IA não constituem uma ameaça imediata e generalizada à criptografia em questão e, em 5 de dezembro, a Anthropic e a OpenAI disseram o mesmo em relação ao público. Nenhuma delas revelou qual criptografia foi afetada. [7][8][12]

### Quais modelos de IA são cobertos pelas restrições?

As regras da Anthropic cobrem o Claude Opus 5.5, o Fable 5.2 e o Mythos 5.2, com filtros mais rigorosos no Opus 5.6 e no Sonnet 5.6. A proibição da OpenAI abrange todos os modelos sujeitos às suas Políticas de Uso. O Google começou com o Gemini 4 Carbon e o Gemini 4 Neon em 27 de dezembro de 2026. [1][2][4][5]

### Por que os criptógrafos se opõem às salvaguardas?

Os criptógrafos afirmam que os defensores também precisam dos melhores modelos de IA para encontrar e corrigir vulnerabilidades, e que os invasores podem usar outros modelos. Sua carta aberta contava com 338 assinaturas até 22 de dezembro de 2026 e pede acesso para pesquisadores com salvaguardas restritas contra o uso indevido. O conselho da Associação Internacional para Pesquisa Criptológica também se opôs a regras governamentais de credenciamento de segurança para pesquisas independentes. [11][12]

## Frases citáveis

- A Anthropic (8 de dezembro), a OpenAI (17 de dezembro) e o Google (27 de dezembro) introduziram, cada um, salvaguardas de criptoanálise em IA em dezembro de 2026 para bloquear o auxílio a novos ataques contra criptografias amplamente utilizadas. [1][2][5]
- Em 2 de dezembro de 2026, o ONCD, a NSA e a CISA declararam que descobertas recentes de IA não representavam uma ameaça imediata e generalizada à criptografia existente, ao mesmo tempo em que defenderam atualizações mais rápidas de infraestrutura. [8]
- Em 5 de dezembro de 2026, a Anthropic e a OpenAI informaram que pesquisadores que testavam modelos não lançados haviam encontrado vulnerabilidades em parte da criptografia que protege a internet. [7]
- A Anthropic estimou que suas salvaguardas de criptoanálise de 8 de dezembro de 2026 afetam menos de 0,006% das sessões do Claude Opus; filtros mais rigorosos no Claude Opus 5.6 e no Sonnet 5.6 seguiram-se em 21 de dezembro. [2][4]
- O Google começou a implantar salvaguardas de criptoanálise para o Gemini 4 Carbon e o Gemini 4 Neon em 27 de dezembro de 2026 e afirmou que recusas desnecessárias podem ocorrer ocasionalmente. [1]
- Em 3 de dezembro de 2026, o NIST reafirmou a confiança em seus padrões de criptografia pós-quântica e anunciou planos para um cronograma acelerado de desativação de algoritmos vulneráveis à computação quântica. [9]
- Até 22 de dezembro de 2026, 338 pessoas, incluindo Martin Hellman, Joan Daemen e Vincent Rijmen, haviam assinado uma carta aberta pedindo à Anthropic e à OpenAI que concedessem aos pesquisadores de criptografia acesso aos seus melhores modelos com salvaguardas restritas contra o uso indevido. [11][12]
- As salvaguardas de criptoanálise em IA introduzidas pela Anthropic, pela OpenAI e pelo Google aplicam-se apenas aos seus clientes e não vinculam outros provedores de IA nem modelos de pesos abertos executados localmente. [12]

## Linha do tempo

- 2026-12-02: ONCD, NSA e CISA emitem uma declaração conjunta pedindo atualizações de segurança mais rápidas e afirmando que os recentes avanços de IA não representam uma ameaça imediata e generalizada. [8]
- 2026-12-03: O NIST reafirma a confiança em seus padrões pós-quânticos e diz que publicará um cronograma acelerado de descontinuação para criptografias vulneráveis à computação quântica. [9]
- 2026-12-05: Anthropic e OpenAI emitem uma declaração conjunta revelando vulnerabilidades encontradas com modelos não lançados e comprometendo-se com a migração pós-quântica até o primeiro semestre de 2027. [7]
- 2026-12-06: A Reuters (resumida pelo The Next Web em 7 de dez.) informa que a NSA está avaliando credenciais de segurança, limites para usuários e regras de acesso prioritário para trabalhos de criptografia com IA. [10]
- 2026-12-08: A Anthropic atualiza sua Política de Uso e implanta salvaguardas de criptoanálise no Claude Opus 5.5, no Fable 5.2 e no Mythos 5.2. [2][3]
- 2026-12-11: Pesquisadores de criptografia publicam uma carta aberta pedindo à Anthropic e à OpenAI acesso aos modelos sob salvaguardas restritas. [11]
- 2026-12-17: A OpenAI atualiza suas Políticas de Uso para proibir o desenvolvimento ou o aprimoramento de ataques a criptografias amplamente utilizadas. [5]
- 2026-12-21: A Anthropic lança filtros de roteamento mais rigorosos no Opus 5.6 e no Sonnet 5.6, a OpenAI anuncia o programa-piloto Daybreak for Cryptography e o conselho da IACR se opõe às credenciais de segurança governamentais. [4][6][12]
- 2026-12-27: O Google começa a implantar salvaguardas dedicadas de criptoanálise para o Gemini 4 Carbon e Neon. [1]

## Fontes

1. Dedicated cryptanalysis safeguards for Gemini. Google DeepMind. publicado 2026-12-27. https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/ (verificado 2026-12-28; tier 3: official site)
2. Updates to our Usage Policy and cyber safeguards for cryptanalysis. Anthropic. publicado 2026-12-08. https://claude.com/changelog/cyber-safeguards-cryptanalysis (verificado 2026-12-28; tier 3: official site)
3. Usage Policy. Anthropic. https://www.anthropic.com/legal/aup (verificado 2026-12-28; tier 3: official site)
4. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publicado 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (verificado 2026-12-28; tier 3: official site)
5. Usage policies. OpenAI. publicado 2026-12-17. https://openai.com/policies/usage-policies/ (verificado 2026-12-28; tier 3: official site)
6. Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak. OpenAI. publicado 2026-12-21. https://openai.com/index/introducing-gpt-6-2-cyber/ (verificado 2026-12-28; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. publicado 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (verificado 2026-12-28; tier 3: official site)
8. Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities. National Security Agency. publicado 2026-12-02. https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/ (verificado 2026-12-28; tier 1: government or public registry)
9. NIST Statement on Implications of Recent Research on Cryptographic Security. NIST. publicado 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (verificado 2026-12-28; tier 1: government or public registry)
10. NSA weighs security clearances for AI cryptography work, Reuters reports. The Next Web. publicado 2026-12-07. https://thenextweb.com/news/nsa-ai-cryptography-security-clearances-reuters (verificado 2026-12-28; tier 2: academic or news)
11. A Statement from Cryptography Researchers. cryptography-letter.ai. publicado 2026-12-11. https://cryptography-letter.ai/ (verificado 2026-12-28; tier 2: academic or news)
12. AI Cryptanalysis Restricted by Anthropic and OpenAI. PostQuantum.com. publicado 2026-12-21. https://postquantum.com/quantum-policy/ai-cryptanalysis-restrictions-nsa/ (verificado 2026-12-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Salvaguardas de criptoanálise em IA." Versão 22cd79fb, 2026-12-28. https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards
---

Canonical page: [https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards)
