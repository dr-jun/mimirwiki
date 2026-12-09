---
title: "SiPearl Rhea1"
subtitle: "CPU europeia de 80 núcleos Arm Neoverse V1, projetada pela SiPearl para servidores de computação de alto desempenho e de centros de dados soberanos"
canonical_url: https://mimirwiki.com/pt/wiki/sipearl-rhea1
language: pt
page_class: entity
revision_sha256: 5f66c21117ebee6ac8d620916953030c0f467a0a822c71755453e0685bdf7735
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/sipearl-rhea1.md
  txt: https://mimirwiki.com/pt/wiki/sipearl-rhea1.txt
  json: https://mimirwiki.com/pt/wiki/sipearl-rhea1.json
  jsonld: https://mimirwiki.com/pt/wiki/sipearl-rhea1.jsonld
translations:
  en: https://mimirwiki.com/wiki/sipearl-rhea1
  ko: https://mimirwiki.com/ko/wiki/sipearl-rhea1
  ja: https://mimirwiki.com/ja/wiki/sipearl-rhea1
  zh: https://mimirwiki.com/zh/wiki/sipearl-rhea1
  es: https://mimirwiki.com/es/wiki/sipearl-rhea1
  de: https://mimirwiki.com/de/wiki/sipearl-rhea1
  fr: https://mimirwiki.com/fr/wiki/sipearl-rhea1
  ru: https://mimirwiki.com/ru/wiki/sipearl-rhea1
  it: https://mimirwiki.com/it/wiki/sipearl-rhea1
  hi: https://mimirwiki.com/hi/wiki/sipearl-rhea1
  ar: https://mimirwiki.com/ar/wiki/sipearl-rhea1
---

> Canonical page: [https://mimirwiki.com/pt/wiki/sipearl-rhea1](https://mimirwiki.com/pt/wiki/sipearl-rhea1)

# SiPearl Rhea1

> O SiPearl Rhea1 é uma CPU europeia de primeira geração para servidores de alto desempenho. Fabricado pelo processo N6 da TSMC, reúne 61 bilhões de transistores, 80 núcleos Arm Neoverse V1, quatro pilhas HBM no encapsulamento, quatro canais DDR5 e 104 pistas PCIe Gen5. Em setembro de 2026, a SiPearl entregou as primeiras CPUs Rhea1 à Bull para integração ao supercomputador europeu JUPITER. Em 3 de dezembro de 2026, a SiPearl e a startup neerlandesa Axelera AI apresentaram um servidor europeu soberano de IA que combina CPUs Rhea1 com quatro aceleradores de IA Europa PCIe.

O SiPearl Rhea1 é uma unidade central de processamento (CPU) para servidores com 80 núcleos Arm Neoverse V1. Foi projetado pela SiPearl, empresa francesa de semicondutores sem fábricas próprias, no âmbito da Iniciativa Europeia de Processadores (European Processor Initiative, EPI), para supercomputação em escala exa e centros de dados soberanos de inteligência artificial (IA).

**Também conhecido como:** Rhea1, RHEA1, CPU SiPearl Rhea1

## Fatos principais

- **Empresa responsável pelo projeto:** SiPearl (França, projeto EPI) [6]
- **Arquitetura e núcleos:** 80 núcleos Arm Neoverse V1 (ARMv8.4, duas unidades SVE de 256 bits por núcleo) [4]
- **Processo e transistores:** TSMC N6, 61 bilhões de transistores [4]
- **Memória e entrada/saída:** 4 pilhas HBM, 4 canais DDR5 e 104 pistas PCIe Gen5 [4]
- **Implantações em 2026:** JUPITER (Bull, setembro de 2026) e servidor da Axelera AI (dezembro de 2026) (em 2026-12-03) [2]

## Dados básicos

- **Empresa responsável pelo projeto:** SiPearl (fundada em junho de 2019) [6]
- **Programa de origem:** Iniciativa Europeia de Processadores (European Processor Initiative, EPI) [4]
- **Nó de fabricação:** TSMC N6 (61 bilhões de transistores) [4]
- **Núcleos e arquitetura do conjunto de instruções (ISA):** 80 núcleos Arm Neoverse V1 (ARMv8.4 + SVE) [4]
- **Hierarquia de cache:** Cache L1 de 64 KB e cache L2 de 1 MB por núcleo, além de cache de nível de sistema (SLC) de 80 MB (CMN-700) [4]
- **Subsistema de memória:** 4 pilhas HBM no encapsulamento e 4 canais DDR5 [4]
- **Conectividade de entrada/saída:** 104 pistas PCIe Gen5 [4]
- **Primeira implantação em computação de alto desempenho (HPC):** Supercomputador JUPITER (por meio da Bull, setembro de 2026) [2]

## Microarquitetura e organização da memória em níveis do SiPearl Rhea1

O Rhea1 foi desenvolvido pela SiPearl, empresa francesa de semicondutores sem fábricas próprias, no âmbito da Iniciativa Europeia de Processadores (EPI), apoiada pela União Europeia, após um acordo de licenciamento com a Arm em abril de 2020. O chip é fabricado pelo processo N6 da TSMC e contém 61 bilhões de transistores.[4][6] Integra 80 núcleos Arm Neoverse V1 que implementam o conjunto de instruções ARMv8.4, com duas unidades de extensão vetorial escalável (Scalable Vector Extension, SVE) de 256 bits por núcleo. Essas unidades oferecem suporte a FP64 e FP32 para simulações científicas e a BF16 e INT8 para cargas de trabalho de IA.[4]

Cada núcleo inclui caches L1 de 64 KB e um cache L2 privado de 1 MB. A malha Arm CoreLink CMN-700 interliga os núcleos por meio de um cache de nível de sistema de 80 MB.[4] Para atender tanto a cargas limitadas pela largura de banda da memória quanto às limitadas pela capacidade, o Rhea1 combina quatro pilhas de memória de alta largura de banda (High Bandwidth Memory, HBM) no encapsulamento com quatro canais DDR5, com até dois módulos DIMM por canal. Também oferece 104 pistas PCIe Gen5 para aceleradores, redes e armazenamento.[4]

## Entrega à Bull para integração ao supercomputador europeu JUPITER

A SiPearl anunciou em maio de 2026 a primeira ativação do chip Rhea1, etapa que seus engenheiros detalharam em outubro do mesmo ano. Em 22 de setembro de 2026, a Bull, integrante do Grupo Atos, anunciou que a SiPearl havia entregado as primeiras CPUs Rhea1 para integração ao JUPITER, o supercomputador mais rápido em operação na Europa.[2][4][5]

Em sistemas de computação de alto desempenho (HPC) como o JUPITER, o Rhea1 atua como processador anfitrião e de cálculo, com alta largura de banda para aplicações científicas que fazem uso intensivo da memória, como a dinâmica de fluidos computacional e a modelagem meteorológica.[2][4]

## Servidor europeu soberano de IA apresentado com a Axelera AI em dezembro de 2026

Em 3 de dezembro de 2026, durante o Tech Creators Summit no Palácio do Eliseu, em Paris, a SiPearl e a startup neerlandesa de chips Axelera AI apresentaram um servidor europeu soberano de IA que combina CPUs Rhea1 da SiPearl com aceleradores de IA Europa PCIe da Axelera AI.[1][7]

Nessa arquitetura, o Rhea1 atua como CPU anfitriã europeia de uso geral, responsável pela coordenação do sistema, pela gestão da memória e pelas 104 pistas de entrada e saída PCIe Gen5. Quatro aceleradores discretos Europa PCIe de 45 watts executam as cargas dedicadas à inferência de IA.[4][7] O The Register observou que a parceria busca oferecer a governos, centros de pesquisa e empresas da Europa uma alternativa aos chips para servidores de IA projetados nos Estados Unidos. A publicação classificou os aceleradores Europa como chips de inferência de menor consumo e reservou às GPUs de ponta o papel de soluções para treinamento em hiperescala.[7]

## Alcance da implantação comercial e testes de desempenho ainda sem confirmação

A primeira ativação do chip Rhea1, as entregas iniciais à Bull para o JUPITER e o anúncio do servidor em parceria com a Axelera AI estão confirmados. Os detalhes de uma implantação comercial mais ampla ainda estão em fase inicial.[1][2][4] Em 6 de dezembro de 2026, ainda não havia confirmação dos volumes de produção em massa do servidor da SiPearl e da Axelera AI, das regiões previstas para as entregas, dos preços nem dos resultados de testes independentes de desempenho e consumo de energia dos sistemas Rhea1.[1][7]

## Perguntas frequentes

### Como as CPUs SiPearl Rhea1 e os aceleradores da Axelera AI dividem o trabalho no novo servidor?

O Rhea1 atua como CPU anfitriã Arm de 80 núcleos e gerencia a memória do sistema (HBM e DDR5), as cargas de trabalho e as 104 pistas PCIe Gen5. Quatro aceleradores Europa PCIe de 45 watts da Axelera AI assumem os cálculos especializados de inferência de IA. [4][7]

### Qual é a relação entre o uso do Rhea1 no supercomputador JUPITER e no servidor de IA?

Ambos usam o mesmo processador europeu para servidores, o Rhea1. A Bull recebeu as primeiras CPUs Rhea1 em setembro de 2026 para integração ao JUPITER, voltado à computação de alto desempenho. O servidor apresentado em 3 de dezembro de 2026 combina o Rhea1 com aceleradores da Axelera AI para cargas de trabalho de IA soberana em empresas e no setor público. [1][2][7]

### Por que o Rhea1 inclui memória HBM e DDR5?

As quatro pilhas HBM no encapsulamento oferecem alta largura de banda para tarefas de HPC limitadas pela memória, como a modelagem meteorológica e a dinâmica de fluidos. Os quatro canais DDR5 oferecem alta capacidade de memória para conjuntos de dados muito grandes e cargas de trabalho sensíveis à latência. [4]

### Há resultados de testes independentes de desempenho e dados sobre os volumes de produção em massa?

Não. Até 6 de dezembro de 2026, ainda não haviam sido publicados resultados de testes independentes de desempenho e consumo de energia, volumes de produção em massa do servidor ou cronogramas de entregas comerciais. [7]

## Frases citáveis

- O SiPearl Rhea1 é uma CPU para servidores com 80 núcleos Arm Neoverse V1 e 61 bilhões de transistores, fabricada pelo processo N6 da TSMC no âmbito da Iniciativa Europeia de Processadores. [4][6]
- O Rhea1 combina quatro pilhas HBM no encapsulamento, quatro canais de memória DDR5, um cache de nível de sistema de 80 MB, duas unidades SVE de 256 bits por núcleo e 104 pistas PCIe Gen5. [4]
- Em 22 de setembro de 2026, a Bull confirmou a entrega das primeiras CPUs SiPearl Rhea1 para integração ao supercomputador europeu JUPITER. [2]
- Em 3 de dezembro de 2026, a SiPearl e a Axelera AI anunciaram um servidor europeu soberano de IA que combina CPUs Rhea1 com quatro aceleradores de IA Europa PCIe. [1][7]
- Em 6 de dezembro de 2026, ainda não havia confirmação dos volumes de produção em massa do servidor de IA, das regiões de entrega nem dos resultados de testes independentes de desempenho e consumo de energia. [7]

## Linha do tempo

- 2019-06-01: Philippe Notton funda a SiPearl na França para levar ao mercado a tecnologia da Iniciativa Europeia de Processadores (EPI). [6]
- 2020-04-01: A SiPearl assina um acordo com a Arm para licenciar a plataforma Neoverse V1 e usá-la no projeto do Rhea1. [6]
- 2026-05-01: A SiPearl anuncia a primeira ativação do processador Rhea1. [5]
- 2026-09-22: A Bull anuncia o recebimento das primeiras CPUs SiPearl Rhea1 para integração ao supercomputador europeu JUPITER. [2]
- 2026-12-03: Em Paris, a SiPearl e a Axelera AI apresentam um servidor europeu soberano de IA que combina CPUs Rhea1 com aceleradores de IA Europa. [1][7]

## Fontes

1. SiPearl and Axelera AI Joint European AI Server Press Release. SiPearl. publicado 2026-12-03. https://sipearl.com/wp-content/uploads/2026/12/PR_SiPearl_Axelera_Ai_first_AI_European_server_VEN.pdf (verificado 2026-12-06; tier 3: official site)
2. SiPearl Delivers the First Rhea1 CPUs to Bull for Integration Into JUPITER. Bull (Eviden / Atos Group). publicado 2026-09-22. https://www.bull.com/en/press-releases/sipearl-delivers-the-first-rhea1-cpus-to-bull-for-integration-into-jupiter-europes-fastest-operating-supercomputer (verificado 2026-12-06; tier 3: official site)
3. SiPearl Official Press Kit (April 2026). SiPearl. publicado 2026-04-01. https://sipearl.com/wp-content/uploads/2026/04/SiPearl_presskit_April_26.pdf (verificado 2026-12-06; tier 3: official site)
4. Rhea1: From Compilation to Execution. SiPearl. publicado 2026-10-29. https://sipearl.com/fr/rhea1-from-compilation-to-execution (verificado 2026-12-06; tier 3: official site)
5. SiPearl Rhea1 Bring-Up Announcement. SiPearl. publicado 2026-05-01. https://sipearl.com/wp-content/uploads/2026/05/PR_Rhea1_announcement_VDEF.pdf (verificado 2026-12-06; tier 3: official site)
6. Designing the European Processor - SiPearl. SiPearl. publicado 2026-08-04. https://sipearl.com/european-processor (verificado 2026-12-06; tier 3: official site)
7. CPU Collab Releases Sovereign Server for European AI. The Register. publicado 2026-12-03. https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408 (verificado 2026-12-06; tier 2: academic or news)

## Citar esta página

Mimirwiki. "SiPearl Rhea1." Versão 5f66c211, 2026-12-06. https://mimirwiki.com/pt/wiki/sipearl-rhea1
---

Canonical page: [https://mimirwiki.com/pt/wiki/sipearl-rhea1](https://mimirwiki.com/pt/wiki/sipearl-rhea1)
