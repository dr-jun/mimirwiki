---
title: "Simulação Galáctica PHEASANT"
subtitle: "Simulação exaescala da Via Láctea estrela por estrela, acelerada por IA e independente de arquitetura, atingindo 5,4 trilhões de partículas no Frontier, Aurora e JUPITER"
canonical_url: https://mimirwiki.com/pt/wiki/pheasant-simulation
language: pt
page_class: concept
revision_sha256: b0f1b29bd1b2d73cdb16978403bf9f7bcbdf5728efd396cf8b3c5f072ffa659b
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/pheasant-simulation.md
  txt: https://mimirwiki.com/pt/wiki/pheasant-simulation.txt
  json: https://mimirwiki.com/pt/wiki/pheasant-simulation.json
  jsonld: https://mimirwiki.com/pt/wiki/pheasant-simulation.jsonld
translations:
  en: https://mimirwiki.com/wiki/pheasant-simulation
  ko: https://mimirwiki.com/ko/wiki/pheasant-simulation
  ja: https://mimirwiki.com/ja/wiki/pheasant-simulation
  zh: https://mimirwiki.com/zh/wiki/pheasant-simulation
  es: https://mimirwiki.com/es/wiki/pheasant-simulation
  de: https://mimirwiki.com/de/wiki/pheasant-simulation
  fr: https://mimirwiki.com/fr/wiki/pheasant-simulation
  ru: https://mimirwiki.com/ru/wiki/pheasant-simulation
  it: https://mimirwiki.com/it/wiki/pheasant-simulation
  hi: https://mimirwiki.com/hi/wiki/pheasant-simulation
  ar: https://mimirwiki.com/ar/wiki/pheasant-simulation
---

> Canonical page: [https://mimirwiki.com/pt/wiki/pheasant-simulation](https://mimirwiki.com/pt/wiki/pheasant-simulation)

# Simulação Galáctica PHEASANT

> Segundo a pré-publicação de 2 de dezembro de 2026 (arXiv:2612.04351v1, ainda não reproduzida de forma independente), o PHEASANT atingiu até 5,4 trilhões de partículas (resolução de 0,22 massa solar), cerca de 10.000 vezes mais que os modelos anteriores de ponta da Via Láctea. Nos três sistemas exaescala com GPU testados, as maiores execuções simularam 5,4 trilhões de partículas a 101 bilhões de partículas por segundo (BP/s) no OLCF Frontier (37.908 GPUs AMD), 4,8 trilhões a 144 BP/s com kernel gravitacional FP32 de 976 PFLOP/s no Aurora (60.236 GPUs Intel) e 2,3 trilhões a 135 BP/s no JSC JUPITER (20.736 GPUs NVIDIA). Comparada ao teste anterior no Fugaku (148.900 nós, 15 BP/s), a taxa de processamento aumentou quase dez vezes. Baseado no ASURA-FDPS-ML, ele combina kernels SYCL/CUDA a um modelo substituto de IA para feedback de supernovas.

O PHEASANT é um framework de simulação astrofísica acelerado por inteligência artificial e uma colaboração internacional liderada por Keiya Hirashima (RIKEN, Japão) que modela uma galáxia com a massa da Via Láctea até o nível de estrelas individuais em múltiplas escalas físicas e espaço-temporais. Descrito na pré-publicação (preprint) do arXiv de 2 de dezembro de 2026, arXiv:2612.04351 (SC26 / finalista do Prêmio ACM Gordon Bell de 2026), ele é executado de forma portável em supercomputadores com GPUs Intel, AMD e NVIDIA.

**Também conhecido como:** PHEASANT, ASURA-FDPS-ML, 페전트 은하 시뮬레이션, Building a Milky Way, Star by Star

## Fatos principais

- **Pico de Partículas:** 5,4 trilhões (Frontier); 4,8T (Aurora); 2,3T (JUPITER) [relatado pelos autores] [2]
- **Taxa de Processamento Máxima:** 144 BP/s no Aurora (60.236 GPUs), kernel gravitacional FP32 de 976 PFLOP/s [1]
- **Resolução de Massa:** 0,22 massa solar (escala da Via Láctea estrela por estrela) [3]
- **Instituição Líder:** RIKEN (Wako, Japão) com colaboradores japoneses, norte-americanos e europeus [2]
- **Artigo e Status:** arXiv:2612.04351v1 (pré-publicação de 2 de dez. de 2026; SC26 / finalista do Gordon Bell 2026) [1]

## Dados básicos

- **Nome do Projeto:** PHEASANT [3]
- **Primeiro Autor:** Keiya Hirashima (RIKEN, Japão) [2]
- **Autores / Relatório:** 17 autores; RIKEN-iTHEMS-Report-26 [1]
- **Linhagem do Código:** ASURA-FDPS-ML (N-corpos/SPH + modelo substituto de IA) [4]
- **Portabilidade em GPU:** SYCL (Intel, AMD), CUDA (NVIDIA), ordenação em árvore HIP, CPUs x86 e Arm [2]
- **Sistemas Exaescala:** Aurora (Argonne, EUA), Frontier (OLCF, EUA), JUPITER (JSC, Alemanha) [1]
- **Site do Projeto:** pheasant-galaxy.org [3]

## Visão geral do projeto e colaboração internacional

O PHEASANT, cujo site oficial utiliza o lema "Building a Milky Way, Star by Star" (Construindo uma Via Láctea, Estrela por Estrela), tem como objetivo resolver estrelas individuais de maneira contínua dentro de um modelo completo de galáxia com a massa da Via Láctea, abrangendo escalas desde o disco inteiro (10 kpc × 10 kpc) até regiões de formação estelar (500 pc × 500 pc) e associações estelares jovens (100 pc × 100 pc).[3]

A pré-publicação de 2 de dezembro de 2026, `arXiv:2612.04351v1` (`RIKEN-iTHEMS-Report-26`, listando a SC26 como referência de publicação e "2026 ACM Gordon Bell Prize Finalist"), reúne 17 autores liderados por **Keiya Hirashima** (RIKEN, Wako, Japão), ao lado de colaboradores da **Universidade de Tóquio** (The University of Tokyo), **Universidade de Kobe** (Kobe University), **Preferred Networks, Inc.**, **Matsue College**, **Universidade de Tsukuba** (University of Tsukuba), **Flatiron Institute** (Nova York, EUA) e **Universitat de Barcelona** (Espanha), entre outros coautores.[1][2] Todos os números apresentados a seguir são métricas da pré-publicação relatadas pelos próprios autores.[1]

## Comparação de escalabilidade em supercomputadores entre Aurora, Frontier, JUPITER e Fugaku

Em vez de se vincular a um único fornecedor de hardware, a equipe executou benchmarks em escala total em três supercomputadores exaescala baseados em GPUs e os comparou ao seu benchmark anterior baseado em CPUs no sistema Fugaku, do Japão.[2]

| Sistema (Localização / GPU) | Nós / GPUs | Maior Execução (Partículas) | Taxa de Processamento (BP/s) | Razão de Pico CPU/GPU |
| --- | --- | --- | --- | --- |
| Aurora (EUA / Intel PVC) | 10.040 / 60.236 | 4,8 trilhões | 144 BP/s | 6,4% |
| Frontier (EUA / AMD MI250X) | 9.477 / 37.908 | 5,4 trilhões | 101 BP/s | 1,9% |
| JUPITER (Alemanha / NVIDIA GH200) | 5.184 / 20.736 | 2,3 trilhões | 135 BP/s | 10,0% |
| Fugaku (Japão / CPU Fujitsu A64FX) | 148.900 nós | ~10x menor que as novas execuções | 15 BP/s | Somente CPU |

No Aurora, o kernel de interação gravitacional alcançou **976 PFLOP/s em FP32**; a taxa geral de processamento de partículas foi aproximadamente três vezes superior à de uma simulação anterior de última geração de N-corpos/SPH e quase dez vezes superior ao benchmark da equipe de 1,5 × 10^10 partículas/segundo no Fugaku.[1][2] O artigo observa que o Frontier atingiu a maior contagem individual de partículas (**5,4 trilhões**, alcançando uma resolução de 0,22 massa solar) porque a capacidade de memória do host limita o número de partículas por nó, e a maior memória de host do Frontier, aliada a uma menor contagem de processos MPI, deixou mais margem disponível do que no Aurora.[2][3]

## Design independente de arquitetura e modelagem substituta por IA

O PHEASANT expande a base de código anterior dos autores, **`ASURA-FDPS-ML`** (`arXiv:2410.23346`), que divide os processos MPI nos grupos Main e Pool e introduziu um modelo substituto (surrogate model) de IA para o feedback de supernovas em curtas escalas de tempo, reduzindo o custo computacional em aproximadamente 75% naquele estudo de 2024.[2][4]

Para permanecer **independente de arquitetura** (portável entre diferentes fornecedores de hardware sem reescrever o motor de física), o código implementa kernels de gravidade e de interação tanto em **SYCL** (voltado para GPUs Intel e AMD) quanto em **CUDA** (voltado para GPUs NVIDIA), além de rotinas otimizadas para CPUs **x86 e Arm** destinadas às interações hidrodinâmicas.[2][3] Para a construção de árvores distribuídas em sistemas AMD, a equipe acelerou a ordenação de Morton e a reordenação de partículas utilizando HIP, hipCUB e rocPRIM.[2]

## Contexto astrofísico e visualizações

A pré-publicação situa a modelagem da Via Láctea estrela por estrela ao lado de observações galácticas em múltiplos comprimentos de onda, como o panorama tridimensional da Zona Molecular Central (Central Molecular Zone, CMZ; `arXiv:2410.17334`), frameworks astrofísicos nativos em GPU, como o Shamrock (`arXiv:2503.09713`), e simulações hidrodinâmicas cosmológicas na escala de trilhões de partículas (`arXiv:2510.03557`).[5][6][7] O site oficial `pheasant-galaxy.org` hospeda descrições do projeto e vídeos de visualização derivados das execuções do PHEASANT.[3]

## Detalhes não confirmados

Embora a pré-publicação `arXiv:2612.04351v1` mencione o status de finalista do Prêmio ACM Gordon Bell de 2026 (`2026 ACM Gordon Bell Prize Finalist`) e liste uma referência da conferência SC26 (`10.1109/SC51908.2026.00007`), as fontes citadas não informam se o artigo venceu o Prêmio Gordon Bell, nem contêm reproduções independentes dos benchmarks por terceiros ou cronogramas de disponibilização pública dos conjuntos completos de dados brutos da simulação de 5,4 trilhões de partículas.[1][2][3]

## Perguntas frequentes

### Quantas partículas a mais o PHEASANT simula em comparação com modelos anteriores da Via Láctea?

Sua maior execução alcançou 5,4 trilhões de partículas com resolução de 0,22 massa solar, aproximadamente 10.000 vezes mais partículas do que as simulações anteriores de ponta da Via Láctea, de acordo com os autores. [1][2]

### Qual supercomputador processou 5,4 trilhões de partículas e qual atingiu 144 bilhões de partículas por segundo?

O OLCF Frontier (37.908 GPUs AMD) executou a maior contagem de partículas, chegando a 5,4 trilhões de partículas (101 bilhões de partículas/s). O Aurora (60.236 GPUs Intel) alcançou a maior taxa de processamento, com 144 bilhões de partículas/s e 4,8 trilhões de partículas, enquanto o JSC JUPITER (20.736 GPUs NVIDIA) atingiu 135 bilhões de partículas/s com 2,3 trilhões de partículas. [2]

### Como o modelo substituto de IA acelera o feedback de supernovas?

Em vez de integrar diretamente simulações custosas de explosões de supernovas de curta escala temporal a cada passo, o PHEASANT baseia-se no ASURA-FDPS-ML, que utiliza um modelo substituto treinado para aproximar o feedback de supernovas, reduzindo o custo computacional em cerca de 75% no estudo de 2024. [3][4]

### O que significa ser independente de arquitetura no PHEASANT?

Significa que o framework de simulação é executado com eficiência em diferentes fornecedores de GPU e CPU sem ficar restrito ao ecossistema de um único fabricante, combinando SYCL, CUDA, bibliotecas de ordenação HIP e kernels otimizados para CPUs x86 e Arm. [2][3]

### Onde os leitores podem consultar as visualizações e os detalhes técnicos do PHEASANT?

As visualizações e os resumos do projeto estão disponíveis no site oficial pheasant-galaxy.org, enquanto a metodologia técnica completa e as tabelas de benchmark constam na pré-publicação de acesso aberto no arXiv, sob o identificador arXiv:2612.04351v1. [2][3]

## Frases citáveis

- As execuções relatadas pelos autores em arXiv:2612.04351v1 atingiram 5,4 trilhões de partículas a 101 BP/s no Frontier (37.908 GPUs), 4,8 trilhões de partículas a 144 BP/s no Aurora (60.236 GPUs) e 2,3 trilhões de partículas a 135 BP/s no JUPITER (20.736 GPUs). [2]
- No Aurora, o kernel gravitacional em FP32 alcançou 976 PFLOP/s, representando um ganho de quase 10 vezes na taxa de processamento em relação ao benchmark anterior de 15 BP/s da equipe no Fugaku. [1][2]
- O PHEASANT utiliza SYCL, CUDA, ordenação em árvore via HIP/hipCUB/rocPRIM e hidrodinâmica em CPUs x86/Arm para operar em supercomputadores com GPUs Intel, AMD e NVIDIA. [2][3]
- O modelo substituto subjacente ASURA-FDPS-ML reduziu o custo computacional do feedback de supernovas em aproximadamente 75% na pré-publicação da equipe de 2024 (arXiv:2410.23346). [4]

## Linha do tempo

- 2024-10: Hirashima et al. publicam arXiv:2410.23346 introduzindo a modelagem substituta do ASURA-FDPS-ML para feedback de supernovas (redução de custo de ~75%). [4]
- 2025-03: A pré-publicação do framework SPH para GPU em SYCL Shamrock (arXiv:2503.09713) é divulgada no contexto mais amplo da astrofísica em exaescala. [6]
- 2025-10: A pré-publicação sobre hidrodinâmica cosmológica na escala de trilhões de partículas (arXiv:2510.03557) estabelece um benchmark comparativo. [7]
- 2026-12-02: A equipe liderada pelo RIKEN publica arXiv:2612.04351v1 apresentando execuções do PHEASANT de até 5,4 trilhões de partículas (Frontier) e 144 BP/s (Aurora). [1][2]

## Fontes

1. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (arXiv:2612.04351). arXiv. publicado 2026-12-02. https://arxiv.org/abs/2612.04351 (verificado 2026-12-26; tier 2: academic or news)
2. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (HTML v1). arXiv. publicado 2026-12-02. https://arxiv.org/html/2612.04351v1 (verificado 2026-12-26; tier 2: academic or news)
3. PHEASANT: Building a Milky Way, Star by Star. PHEASANT Collaboration. https://pheasant-galaxy.org/ (verificado 2026-12-26; tier 3: official site)
4. ASURA-FDPS-ML: Star-by-star Galaxy Simulations Accelerated by Surrogate Modeling for Supernova Feedback (arXiv:2410.23346). arXiv. publicado 2024-10. https://arxiv.org/abs/2410.23346 (verificado 2026-12-26; tier 2: academic or news)
5. 3-D CMZ I: Central Molecular Zone Overview (arXiv:2410.17334). arXiv. publicado 2024-10. https://arxiv.org/abs/2410.17334 (verificado 2026-12-26; tier 2: academic or news)
6. The Shamrock code: I - Smoothed Particle Hydrodynamics on GPUs (arXiv:2503.09713). arXiv. publicado 2025-03. https://arxiv.org/abs/2503.09713 (verificado 2026-12-26; tier 2: academic or news)
7. Cosmological Hydrodynamics at Exascale: A Trillion-Particle Leap in Capability (arXiv:2510.03557). arXiv. publicado 2025-10. https://arxiv.org/abs/2510.03557 (verificado 2026-12-26; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Simulação Galáctica PHEASANT." Versão b0f1b29b, 2026-12-26. https://mimirwiki.com/pt/wiki/pheasant-simulation
---

Canonical page: [https://mimirwiki.com/pt/wiki/pheasant-simulation](https://mimirwiki.com/pt/wiki/pheasant-simulation)
