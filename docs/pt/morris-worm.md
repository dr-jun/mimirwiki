---
title: "Worm Morris"
subtitle: "O worm de internet de 1988 e seu código-fonte original, divulgado em 2026"
canonical_url: https://mimirwiki.com/pt/wiki/morris-worm
language: pt
page_class: concept
revision_sha256: feac6fcda9e376eb87153c1d7c1ebe0cb575843d2735e614a2e211b97d8d1a99
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/morris-worm.md
  txt: https://mimirwiki.com/pt/wiki/morris-worm.txt
  json: https://mimirwiki.com/pt/wiki/morris-worm.json
  jsonld: https://mimirwiki.com/pt/wiki/morris-worm.jsonld
translations:
  en: https://mimirwiki.com/wiki/morris-worm
  ko: https://mimirwiki.com/ko/wiki/morris-worm
  ja: https://mimirwiki.com/ja/wiki/morris-worm
  zh: https://mimirwiki.com/zh/wiki/morris-worm
  es: https://mimirwiki.com/es/wiki/morris-worm
  de: https://mimirwiki.com/de/wiki/morris-worm
  fr: https://mimirwiki.com/fr/wiki/morris-worm
  ru: https://mimirwiki.com/ru/wiki/morris-worm
  it: https://mimirwiki.com/it/wiki/morris-worm
  hi: https://mimirwiki.com/hi/wiki/morris-worm
  ar: https://mimirwiki.com/ar/wiki/morris-worm
---

> Canonical page: [https://mimirwiki.com/pt/wiki/morris-worm](https://mimirwiki.com/pt/wiki/morris-worm)

# Worm Morris

> O worm Morris foi um programa que copiava a si mesmo nos primórdios da internet em 2 de novembro de 1988. Ele foi escrito por Robert Tappan Morris, estudante de pós-graduação da Universidade Cornell. O FBI estima que o programa atingiu cerca de 6.000 dos 60.000 computadores online na época em 24 horas. Ele não excluiu arquivos, mas deixou os computadores lentos até muitos pararem de funcionar. Morris foi condenado a três anos de liberdade condicional, 400 horas de serviço comunitário e multa de US$ 10.050, sem ir para a prisão. O código-fonte original foi divulgado em 28 de dezembro de 2026 e pode ser lido no Internet Archive.

O worm Morris (Morris worm) foi um programa que copiava a si mesmo entre computadores e paralisou os primórdios da internet em novembro de 1988. Ele foi escrito por Robert Tappan Morris, um estudante de pós-graduação da Universidade Cornell (Cornell University). O FBI estima que o programa atingiu cerca de 6.000 dos aproximadamente 60.000 computadores conectados na época em 24 horas. Seu código-fonte original permaneceu inédito por 38 anos até sua divulgação em 28 de dezembro de 2026.

**Também conhecido como:** Worm da internet de 1988, Morris worm, Verme de Morris

## Fatos principais

- **Lançamento:** 2 de novembro de 1988, à noite [2]
- **Computadores atingidos:** Cerca de 6.000 dos aproximadamente 60.000 conectados (estimativa do FBI) [2]
- **Custo de limpeza:** De US$ 200 a mais de US$ 53.000 em cada local [4]
- **Sentença:** Três anos de liberdade condicional, 400 horas de serviço comunitário, multa de US$ 10.050 [4]
- **Consequência:** A primeira equipe de resposta a emergências de computação nos Estados Unidos [2]
- **Código-fonte divulgado:** 28 de dezembro de 2026, no Internet Archive [1]

## Dados básicos

- **Nome:** Worm Morris (Morris worm) [2]
- **Tipo:** Worm de computador autorreplicante [10]
- **Autor:** Robert Tappan Morris [2]
- **Lançamento:** 2 de novembro de 1988, à noite [2]
- **Lançado a partir de:** Um computador no Instituto de Tecnologia de Massachusetts (Massachusetts Institute of Technology) [4]
- **Sistemas-alvo:** Computadores VAX e Sun-3 que executavam versões do Berkeley Unix [7]
- **Computadores atingidos:** Cerca de 6.000 (estimativa do FBI) [2]
- **Custo de limpeza:** De US$ 200 a mais de US$ 53.000 em cada local [4]
- **Lei:** Lei sobre Fraudes e Abusos de Computadores de 1986 (Computer Fraud and Abuse Act of 1986) [2]
- **Sentença:** Três anos de liberdade condicional, 400 horas de serviço comunitário, multa de US$ 10.050 [4]
- **Código-fonte divulgado:** 28 de dezembro de 2026, 17 arquivos de 1988 no Internet Archive [6]

## O que o worm Morris fez em novembro de 1988

O worm Morris começou a se espalhar a partir de um computador no Instituto de Tecnologia de Massachusetts (Massachusetts Institute of Technology, MIT) na noite de 2 de novembro de 1988.[2][4] O FBI estima que ele atingiu cerca de 6.000 dos aproximadamente 60.000 computadores na internet em 24 horas.[2] Um worm (verme de computador) é um programa que se espalha por conta própria, sem se anexar a outro programa.[2][10]

O worm alcançou Harvard, Princeton, Stanford, Johns Hopkins, a NASA e o Laboratório Nacional Lawrence Livermore (Lawrence Livermore National Laboratory).[2] Ele não danificou nem excluiu arquivos. Deixou os computadores lentos até que muitos pararam de funcionar, e o e-mail sofreu atrasos por dias.[2][4]

A maioria dos computadores ficou livre do worm em 48 a 72 horas.[7] Um tribunal calculou posteriormente o custo entre US$ 200 e mais de US$ 53.000 para cada local.[4] As estimativas do prejuízo total partiram de US$ 100.000 e chegaram à casa dos milhões, segundo o FBI.[2]

## Como o worm Morris se espalhou

O worm Morris atacou dois tipos de computadores, o VAX e o Sun-3, quando executavam versões do sistema operacional Berkeley Unix.[6][7] Um tribunal federal de recursos dos Estados Unidos descreveu quatro maneiras pelas quais ele conseguia invadir um computador.[4]

| Método | Explicação simples |
| --- | --- |
| Programa de e-mail (`sendmail`) | Usava uma falha no programa que envia e recebe e-mails |
| Programa de consulta de usuários (`finger`) | Usava uma falha no programa que mostra informações sobre os usuários |
| Computadores confiáveis | Usava um recurso que permite a alguns usuários passar para outro computador sem senha |
| Adivinhação de senhas | Tentava senhas prováveis, uma após a outra |

O FBI afirma que o worm se espalhou amplamente porque dispunha de vários modos de ataque.[2]

## Por que o worm Morris fez os computadores pararem

A explicação habitual para os danos causados pelo worm Morris é uma regra que o fazia copiar a si mesmo com frequência excessiva. O worm perguntava a cada computador se este já possuía uma cópia. Mesmo quando a resposta era sim, ele se copiava novamente uma vez a cada sete.[4] Morris havia subestimado a frequência com que um computador seria consultado, escreveu o tribunal de recursos, e muitas cópias se acumularam nas mesmas máquinas.[4]

O pesquisador Sebastian Garcia apresentou uma explicação diferente em dezembro de 2026, com base em sua própria simulação de 60.000 computadores.[1] A rede simulada continuou falhando mesmo quando cada worm verificava a existência de uma cópia anterior. Um worm instruído a parar levava cerca de 23 minutos para fazê-lo, afirma ele, e novas cópias continuavam chegando nesse intervalo.[1]

Uma análise de 1989 feita por Donn Seeley já havia apontado ambos os problemas. Ela observou que um worm ainda podia realizar muito trabalho depois de decidir encerrar sua execução.[9]

## Julgamento de Robert Tappan Morris e outras consequências

Robert Tappan Morris tornou-se a primeira pessoa condenada sob a Lei sobre Fraudes e Abusos de Computadores de 1986 (Computer Fraud and Abuse Act of 1986), de acordo com o FBI.[2] Ele foi sentenciado a três anos de liberdade condicional, 400 horas de serviço comunitário, multa de US$ 10.050 e pagamento dos custos de sua supervisão.[4] Ele não foi para a prisão.[2]

| Data | Evento |
| --- | --- |
| 1989 | Promotores acusam formalmente Morris |
| Janeiro de 1990 | Um júri o considera culpado |
| 16 de maio de 1990 | O tribunal distrital profere sua sentença |
| 7 de março de 1991 | Um tribunal de recursos confirma a condenação |

As datas provêm do FBI, do tribunal de recursos e do Internet Archive.[2][4][6]

Dias após o ataque, a primeira equipe de resposta a emergências de computação nos Estados Unidos foi criada em Pittsburgh por determinação do Departamento de Defesa.[2] Seus alertas de 1988 continuam disponíveis online na Universidade Carnegie Mellon (Carnegie Mellon University).[8] Em 1989, o Escritório de Prestação de Contas do Governo dos EUA (U.S. Government Accountability Office) recomendou a criação de um grupo federal para coordenar a segurança da internet.[3]

## O código-fonte original do worm Morris, divulgado em 2026

O código-fonte original do worm Morris não esteve disponível ao público durante 38 anos. Os pesquisadores conheciam apenas versões que haviam sido reconstruídas a partir do programa finalizado.[1] Sebastian Garcia, fundador do Stratosphere Laboratory na Universidade Técnica Tcheca em Praga (Czech Technical University in Prague), propôs-se a encontrá-lo.[1][5]

Uma instituição que guarda materiais do julgamento enviou-lhe uma cópia de antigas fitas magnéticas. Ele não revelou o nome da instituição.[1] A cópia continha cerca de 300 arquivos e seis versões do worm, datadas de 15 de outubro a 2 de novembro de 1988.[1] Garcia apresentou a descoberta na conferência de hackers 40C3, em Hamburgo, em 28 de dezembro de 2026, e o código foi divulgado no Internet Archive.[1][5][6]

O registro no Internet Archive contém 17 arquivos de 1988:[6]

- 13 arquivos de código-fonte na linguagem C, entre eles `dumb.c`, `hit.c` e `crack.c`
- 1 arquivo de compilação (build file), `Makefile`
- 3 arquivos compilados: `don.oo`, `mkwds` e `zs`

Garcia também procurou indícios de um segundo autor. Uma parte do código está escrita em um estilo diferente, mas ele classifica o resultado como inconclusivo.[1]

## Perguntas frequentes

### O que foi o worm Morris?

O worm Morris foi um programa que copiava a si mesmo de computador para computador e paralisou os primórdios da internet em novembro de 1988. Ao contrário de um vírus, um worm se espalha por conta própria e não se anexa a outro programa. [2][10]

### Quem criou o worm Morris e o que aconteceu com ele?

Robert Tappan Morris, um estudante de pós-graduação de 23 anos da Universidade Cornell (Cornell University), escreveu o worm. Ele foi condenado sob a Lei sobre Fraudes e Abusos de Computadores (Computer Fraud and Abuse Act) e sentenciado a três anos de liberdade condicional, 400 horas de serviço comunitário e uma multa de US$ 10.050. Ele não foi para a prisão. [2][4]

### Quantos computadores o worm Morris infectou?

Cerca de 6.000 computadores foram atingidos em 24 horas, segundo uma estimativa do FBI. Isso representava cerca de um em cada dez dos aproximadamente 60.000 computadores conectados à internet em novembro de 1988. [2]

### O worm Morris excluiu arquivos?

Não. O worm Morris não danificou nem excluiu arquivos, de acordo com o FBI. Ele deixou os computadores lentos até que muitos pararam de funcionar e atrasou o e-mail por dias. [2][4]

### Por que o worm Morris deixou os computadores lentos?

Muitas cópias do worm eram executadas no mesmo computador ao mesmo tempo. A explicação habitual é que ele se copiava novamente uma vez a cada sete, mesmo onde uma cópia já estava em execução. Uma simulação publicada em dezembro de 2026 aponta para outra causa: os worms instruídos a parar levavam cerca de 23 minutos para encerrar suas atividades. [1][4]

### Onde o código-fonte original do worm Morris pode ser lido?

O Internet Archive o disponibiliza desde 28 de dezembro de 2026, em um registro chamado Morris Worm Source Code. O registro contém 17 arquivos de 1988: 13 arquivos de código-fonte, um arquivo de compilação e três arquivos compilados. [1][6]

## Frases citáveis

- O worm Morris começou a se espalhar a partir de um computador no MIT na noite de 2 de novembro de 1988. [2][4]
- O FBI estima que o worm Morris atingiu cerca de 6.000 dos aproximadamente 60.000 computadores na internet em 24 horas. [2]
- O worm Morris não danificou nem excluiu arquivos. [2]
- Robert Tappan Morris foi sentenciado a três anos de liberdade condicional, 400 horas de serviço comunitário e uma multa de US$ 10.050. [4]
- A primeira equipe de resposta a emergências de computação nos Estados Unidos foi criada dias após o worm Morris. [2]
- O código-fonte original do worm Morris foi divulgado no Internet Archive em 28 de dezembro de 2026. [1][6]
- Em uma simulação de 2026 feita por Sebastian Garcia, a rede falhou mesmo quando cada cópia do worm Morris verificava a existência de uma infecção anterior. [1]

## Linha do tempo

- 1988-10-15: Data da versão mais antiga do worm que foi recuperada. [1]
- 1988-11-02: O worm é lançado a partir de um computador no MIT. [2][4]
- 1989: Promotores acusam formalmente Robert Tappan Morris. [2]
- 1990-01: Um júri considera Morris culpado. [6]
- 1991-03-07: Um tribunal de recursos confirma a condenação. [4]
- 2026-12-28: O código-fonte original é apresentado na 40C3 e divulgado no Internet Archive. [1][5][6]

## Fontes

1. The recovery of the Morris Worm's original source code, after 38 years - Stratosphere Laboratory. Stratosphere Laboratory, Czech Technical University in Prague. publicado 2026-12-28. https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm (verificado 2026-12-29; tier 2: academic or news)
2. Morris Worm - FBI. Federal Bureau of Investigation. https://www.fbi.gov/history/cases-and-criminals/morris-worm (verificado 2026-12-29; tier 1: government or public registry)
3. Computer Security: Virus Highlights Need for Improved Internet Management. U.S. Government Accountability Office. publicado 1989-06-12. https://www.gao.gov/products/imtec-89-57 (verificado 2026-12-29; tier 1: government or public registry)
4. 928 F.2d 504 (United States v. Morris). Public.Resource.Org. publicado 1991-03-07. https://law.resource.org/pub/us/case/reporter/F2/928/928.F2d.504.90-1336.774.html (verificado 2026-12-29; tier 2: academic or news)
5. Hunting for the Worm: The Recovery of the Morris Worm's Original Source Code After 38 Years - 40C3. Chaos Computer Club. publicado 2026-12-28. https://events.ccc.de/congress/2026/hub/en/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/ (verificado 2026-12-29; tier 2: academic or news)
6. Morris Worm Source Code : Robert Tappan Morris : Free Download, Borrow, and Streaming : Internet Archive. Internet Archive. https://archive.org/details/morris_worm_source_code_release (verificado 2026-12-29; tier 2: academic or news)
7. RFC 1135: Helminthiasis of the Internet. RFC Editor. publicado 1989-12. https://www.rfc-editor.org/info/rfc1135/ (verificado 2026-12-29; tier 1: government or public registry)
8. 1988 CERT Advisories. CMU Software Engineering Institute. publicado 1988-12-31. https://www.sei.cmu.edu/library/1988-cert-advisories/ (verificado 2026-12-29; tier 2: academic or news)
9. A Tour of the Worm. Donn Seeley (University of North Carolina copy). publicado 1989. http://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html (verificado 2026-12-29; tier 2: academic or news)
10. worm - Glossary | CSRC. NIST. https://csrc.nist.gov/glossary/term/worm (verificado 2026-12-29; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "Worm Morris." Versão feac6fcd, 2026-12-29. https://mimirwiki.com/pt/wiki/morris-worm
---

Canonical page: [https://mimirwiki.com/pt/wiki/morris-worm](https://mimirwiki.com/pt/wiki/morris-worm)
