---
title: "HBM4E"
subtitle: "Memória de alta largura de banda de sétima geração para processadores de IA"
canonical_url: https://mimirwiki.com/pt/wiki/hbm4e
language: pt
page_class: concept
revision_sha256: 587abad0bc36cc145c5f11c0ccf5a338ff3ddf1019a136b056663ce3b7705c8b
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/hbm4e.md
  txt: https://mimirwiki.com/pt/wiki/hbm4e.txt
  json: https://mimirwiki.com/pt/wiki/hbm4e.json
  jsonld: https://mimirwiki.com/pt/wiki/hbm4e.jsonld
translations:
  en: https://mimirwiki.com/wiki/hbm4e
  ko: https://mimirwiki.com/ko/wiki/hbm4e
  ja: https://mimirwiki.com/ja/wiki/hbm4e
  zh: https://mimirwiki.com/zh/wiki/hbm4e
  es: https://mimirwiki.com/es/wiki/hbm4e
  de: https://mimirwiki.com/de/wiki/hbm4e
  fr: https://mimirwiki.com/fr/wiki/hbm4e
  ru: https://mimirwiki.com/ru/wiki/hbm4e
  it: https://mimirwiki.com/it/wiki/hbm4e
  hi: https://mimirwiki.com/hi/wiki/hbm4e
  ar: https://mimirwiki.com/ar/wiki/hbm4e
---

> Canonical page: [https://mimirwiki.com/pt/wiki/hbm4e](https://mimirwiki.com/pt/wiki/hbm4e)

# HBM4E

> A HBM4E é a memória de alta largura de banda de sétima geração para processadores de IA. A empresa de tecnologia de memória Rambus indica uma taxa de 16 Gbps por pino e cerca de 4,1 TB/s por pilha, o dobro da taxa padrão da HBM4. A Samsung Electronics enviou as primeiras amostras em 29 de maio de 2026. A SK hynix anunciou em 27 de dezembro de 2026 que havia iniciado a produção em massa de uma versão de 8 camadas e 32 GB.

A HBM4E é a sétima geração de memória de alta largura de banda (HBM), um tipo de memória que empilha chips DRAM uns sobre os outros e fica posicionada exatamente ao lado de um processador de IA. Ela fornece dados ao processador mais rapidamente do que a geração anterior, a HBM4. Na base de cada pilha encontra-se uma pastilha de base (base die), um chip que controla o tráfego entre a memória e o processador. A SK hynix, a Samsung Electronics e a Micron estão desenvolvendo ou fabricando a HBM4E para processadores de IA previstos a partir de 2027.

**Também conhecido como:** High Bandwidth Memory 4E, HBM de 7.ª geração

## Fatos principais

- **Velocidade (comparação da Rambus):** 16 Gbps por pino; 4.096 GB/s por pilha [7]
- **Primeiras amostras:** Samsung Electronics, 12 camadas e 48 GB, 29 de maio de 2026 (em 2026-05-29) [5]
- **Amostras da SK hynix:** 12 camadas e 48 GB, 18 de junho de 2026 (em 2026-06-18) [2]
- **Produção em massa da SK hynix:** 8 camadas e 32 GB, anunciada em 27 de dezembro de 2026 (em 2026-12-27) [1]
- **Padrão da geração anterior:** HBM4, padrão JEDEC JESD270-4A (dezembro de 2025) [6]

## Dados básicos

- **Geração:** HBM de 7.ª geração (sucede à HBM4) [11]
- **Tipo de memória:** Chips DRAM empilhados sobre uma pastilha de base [1]
- **Largura da interface:** 2.048 bits, a mesma da HBM4 [7]
- **Velocidade (comparação da Rambus):** 16 Gbps por pino; 4.096 GB/s por pilha [7]
- **Capacidades anunciadas:** 8 camadas e 32 GB, 12 camadas e 48 GB, 16 camadas e 64 GB (planejada) [5]
- **Padrão da geração anterior:** JEDEC JESD270-4A, versão 1.1 (dezembro de 2025) [6]
- **Principais fabricantes:** SK hynix, Samsung Electronics, Micron [9]
- **Marco mais recente:** SK hynix inicia a produção em massa da versão de 8 camadas e 32 GB (2026-12-27) (em 2026-12-27) [1]

## Como a HBM4E funciona e por que os chips de IA a utilizam

A HBM4E, assim como as memórias de alta largura de banda anteriores, empilha chips DRAM uns sobre os outros e posiciona a pilha exatamente ao lado do processador.[6][7] Os dois componentes são conectados por um caminho muito amplo de 2.048 linhas de dados, permitindo a transferência simultânea de uma grande quantidade de dados.[7] Os processadores de IA precisam disso porque a largura de banda da memória tornou-se um grande gargalo para as cargas de trabalho de IA.[7]

A pastilha de base (base die) na parte inferior da pilha controla a movimentação de dados entre os chips DRAM empilhados e o sistema externo.[1] Os espaços entre os chips são preenchidos para proteger os circuitos. A SK hynix chama o seu método de Advanced MR-MUF: um material líquido protetor é injetado entre os chips e endurecido.[1]

## Como a HBM4E se compara com a HBM3E e a HBM4

A HBM4 dobrou a largura de interface da HBM3E, e a HBM4E dobra a velocidade padrão por pino da HBM4, de acordo com a Rambus, uma empresa que comercializa projetos de controladores de memória.[7] O padrão da HBM4 publicado pela entidade do setor JEDEC é o JESD270-4A (versão 1.1, dezembro de 2025).[6]

| Geração | Velocidade por pino | Largura da interface | Largura de banda por pilha |
| --- | --- | --- | --- |
| HBM3E | 9,6 Gbps [7] | 1.024 bits [7] | 1.229 GB/s [7] |
| HBM4 | 8,0 Gbps [7] | 2.048 bits [7] | 2.048 GB/s [7] |
| HBM4E | 16,0 Gbps [7] | 2.048 bits [7] | 4.096 GB/s [7] |

Gbps significa gigabits por segundo. Os produtos reais diferem dessas velocidades de referência. A Samsung Electronics, por exemplo, relatou 11,7 Gbps para a sua HBM4 em testes.[5]

## Desenvolvimento da HBM4E na SK hynix, Samsung Electronics e Micron

Até dezembro de 2026, a SK hynix, a Samsung Electronics e a Micron anunciaram produtos ou planos para a HBM4E.[1][5][9]

| Empresa | Camadas e capacidade | Velocidade, segundo a empresa | Pastilha de base | Situação |
| --- | --- | --- | --- | --- |
| [SK hynix](https://mimirwiki.com/pt/wiki/sk-hynix) | 8 camadas de 32 GB e 12 camadas de 48 GB [1] | Mais de 16 Gbps por pino (8 camadas) [1] | Processo de 12 nm [1] | Amostras de 12 camadas em junho de 2026; 8 camadas em produção em massa, anunciada em 27 de dezembro de 2026 [1][2] |
| [Samsung Electronics](https://mimirwiki.com/pt/wiki/samsung-foundry) | 12 camadas de 48 GB; 8 camadas de 32 GB e 16 camadas de 64 GB planejadas [5] | 14 Gbps por pino, até 16 Gbps; até 3,6 TB/s por pilha [5] | Processo de 4 nm, fabricada pela Samsung Foundry [5] | Amostras de 12 camadas em maio de 2026; produção em massa planejada para o primeiro semestre de 2027, possivelmente em março, informou o SamMobile [5][8] |
| [Micron Technology](https://mimirwiki.com/pt/wiki/micron-technology) | Não anunciado | Não anunciado | Versões personalizadas a serem fabricadas pela TSMC [10] | Produção em massa planejada para 2027 [9] |

Tanto a SK hynix quanto a Samsung fabricam os chips DRAM com o processo da classe de 10 nm de sexta geração, conhecido como 1c.[1][5] A Samsung afirma que a sua HBM4E de 12 camadas é 16% mais eficiente em termos energéticos do que a HBM4 e apresenta resistência térmica mais de 14% superior.[5]

## Anúncio de produção em massa da HBM4E de 8 camadas pela SK hynix

A SK hynix anunciou em 27 de dezembro de 2026 que havia concluído o desenvolvimento da HBM4E e iniciado a produção em massa da versão de 8 camadas. Cada pilha comporta oito chips DRAM de 32 gigabits, totalizando 32 GB.[1] A Yonhap News Agency informou que nenhuma outra empresa havia produzido em massa a HBM4E de 8 camadas anteriormente.[11] Segundo a SK hynix, o produto opera a mais de 16 Gbps por pino e tem eficiência energética mais de 20% superior à da HBM4. Esse número compara os dois produtos de memória entre si.[1]

A SK hynix havia enviado amostras de uma versão de 12 camadas e 48 GB em junho de 2026.[2] A empresa escolheu a versão de 8 camadas para entrar primeiro em produção em massa porque os clientes desejam mais pilhas de HBM à medida que constroem mais aceleradores de IA, e a demanda deslocou-se para pilhas de 8 camadas e 32 GB, informou a companhia.[1] O jornal *The Hankyoreh* noticiou que o primeiro lote de produção destina-se majoritariamente a testes pelos clientes.[3] O fornecimento em larga escala acompanhará os cronogramas de lançamento dos produtos dos clientes, de acordo com a SK hynix.[1]

## Aceleradores de IA planejados e perspectivas de fornecimento da HBM4E

A HBM4E destina-se a aceleradores de IA, os processadores que treinam e executam modelos de IA. O *The Korea Times* informou em junho de 2026 que o Vera Rubin Ultra da [Nvidia](https://mimirwiki.com/pt/wiki/nvidia), previsto para 2027, provavelmente utilizará 12 pilhas de HBM4E por GPU, em comparação com oito pilhas de HBM4 no Vera Rubin.[4]

A expansão da HBM também afeta os equipamentos de fabricação de chips. O grupo de pesquisa Epoch AI estimou em dezembro de 2026 que a HBM respondeu por cerca de 60% do crescimento, entre 2023 e 2026, no uso da [litografia ultravioleta extrema (EUV)](https://mimirwiki.com/pt/wiki/euv-lithography) para os chips de IA da Nvidia.[12]

## Perguntas frequentes

### O que é a HBM4E?

A HBM4E é a sétima geração de memória de alta largura de banda. Ela empilha chips DRAM uns sobre os outros e fica posicionada ao lado de um processador de IA, para que os dados cheguem ao processador mais rapidamente do que na geração anterior, a HBM4. [1][7][11]

### Qual é a diferença entre a HBM4E e a HBM4?

A HBM4E transmite dados mais rapidamente pela mesma interface de 2.048 bits da HBM4. Em uma comparação feita pela Rambus, a HBM4E opera a 16 Gbps por pino e 4.096 GB/s por pilha, o dobro da velocidade padrão da HBM4, que é de 8 Gbps e 2.048 GB/s. Os produtos reais variam: a HBM4 da Samsung atingiu 11,7 Gbps em testes. [5][7]

### Qual é a velocidade da HBM4E?

A HBM4E é classificada em 16 Gbps por pino, ou 4.096 GB/s por pilha, em uma comparação da Rambus. A SK hynix afirma que o seu produto de 8 camadas opera a mais de 16 Gbps por pino. A Samsung Electronics diz que as suas amostras de 12 camadas operam a 14 Gbps e podem chegar a 16 Gbps. [1][5][7]

### Quando a SK hynix iniciou a produção em massa da HBM4E?

A SK hynix anunciou o início da produção em massa da HBM4E em 27 de dezembro de 2026, com a versão de 8 camadas e 32 GB. A Yonhap News Agency informou que foi a primeira HBM4E de 8 camadas em produção em massa. O fornecimento em larga escala acompanhará os cronogramas de lançamento dos produtos dos clientes. [1][11]

### Por que a SK hynix produziu em massa a HBM4E de 8 camadas antes da de 12 camadas?

A SK hynix informou que a demanda dos clientes se deslocou para a versão de 8 camadas e 32 GB porque a fabricação de mais aceleradores de IA exige um número maior de pilhas de HBM. Ela havia enviado amostras de 12 camadas e 48 GB em junho de 2026. O jornal The Hankyoreh relatou que a primeira produção de 8 camadas destina-se principalmente a testes pelos clientes. [1][2][3]

### Quando a Samsung Electronics e a Micron produzirão a HBM4E em massa?

A Samsung Electronics planejou a produção em massa para o primeiro semestre de 2027, e o SamMobile noticiou em 14 de dezembro de 2026, citando um jornal sul-coreano, que a data havia sido antecipada para março de 2027. A Micron planeja produzir a HBM4E em massa em 2027, segundo a TrendForce. [8][9]

## Frases citáveis

- A HBM4E é a sétima geração de memória de alta largura de banda, que empilha chips DRAM sobre uma pastilha de base ao lado de um processador de IA. [1][11]
- Em uma comparação da Rambus, a HBM4E opera a 16 Gbps por pino em uma interface de 2.048 bits, atingindo 4.096 GB/s por pilha, o dobro da taxa padrão da HBM4. [7]
- A JEDEC publicou o padrão JESD270-4A (versão 1.1) da geração anterior, HBM4, em dezembro de 2025. [6]
- A SK hynix anunciou em 27 de dezembro de 2026 o início da produção em massa da HBM4E de 8 camadas e 32 GB, o que a Yonhap News Agency relatou como um marco inédito na indústria. [1][11]
- De acordo com a SK hynix, a sua HBM4E de 8 camadas opera a mais de 16 Gbps por pino e tem eficiência energética mais de 20% superior à da HBM4. [1]
- A Samsung Electronics começou a enviar amostras da HBM4E de 12 camadas e 48 GB em 29 de maio de 2026 e indica sua velocidade como 14 Gbps por pino, podendo atingir até 16 Gbps. [5]
- A Micron planeja produzir a HBM4E em massa em 2027, e a TSMC fabricará suas pastilhas de base personalizadas. [9][10]
- O The Korea Times noticiou em junho de 2026 que o Vera Rubin Ultra da Nvidia, previsto para 2027, provavelmente usará 12 pilhas de HBM4E por GPU. [4]

## Linha do tempo

- 2024-12-20: O Tom's Hardware informa que a TSMC fabricará pastilhas de base personalizadas de HBM4E para a Micron. [10]
- 2025-12-01: A JEDEC publica o padrão HBM4 JESD270-4A (versão 1.1, datado de dez. de 2025). [6]
- 2026-05-29: A Samsung Electronics envia amostras de HBM4E de 12 camadas e 48 GB aos clientes. [5]
- 2026-06-18: A SK hynix envia amostras de HBM4E de 12 camadas e 48 GB aos clientes. [2]
- 2026-12-14: O SamMobile informa que a Samsung Electronics antecipou a produção em massa da HBM4E para março de 2027. [8]
- 2026-12-27: A SK hynix anuncia o início da produção em massa da HBM4E de 8 camadas e 32 GB. [1][11]

## Fontes

1. SK hynix Completes Development and Begins Mass Production of 'HBM4E'. SK hynix. publicado 2026-12-27. https://news.skhynix.com/en/mass-production-hbm4e/ (verificado 2026-12-28; tier 3: official site)
2. SK hynix Ships Samples of 12-Layer Next-Gen 'HBM4E'. SK hynix. publicado 2026-06-18. https://news.skhynix.com/en/sk-hynix-ships-samples-of-12-layer-next-gen-hbm4e-2/ (verificado 2026-12-28; tier 3: official site)
3. SK하이닉스, 차세대 메모리 'HBM4E' 8단 양산 개시. 한겨레. publicado 2026-12-27. https://www.hani.co.kr/arti/economy/marketing/1293787.html (verificado 2026-12-28; tier 2: academic or news)
4. SK hynix ships 12-high HBM4E samples to customers. The Korea Times. publicado 2026-06-18. https://www.koreatimes.co.kr/business/tech-science/20260618/sk-hynix-ships-12-high-hbm4e-samples-to-customers (verificado 2026-12-28; tier 2: academic or news)
5. Samsung Electronics Begins Shipment of Industry-First HBM4E Samples. Samsung Electronics. publicado 2026-05-29. https://news.samsung.com/global/samsung-electronics-begins-shipment-of-industry-first-hbm4e-samples (verificado 2026-12-28; tier 3: official site)
6. High Bandwidth Memory (HBM4) DRAM. JEDEC. publicado 2025-12-01. https://www.jedec.org/standards-documents/docs/jesd270-4a (verificado 2026-12-28; tier 2: academic or news)
7. High Bandwidth Memory (HBM): Everything You Need to Know. Rambus. publicado 2026-03-04. https://www.rambus.com/blogs/hbm3-everything-you-need-to-know/ (verificado 2026-12-28; tier 3: official site)
8. Samsung could become the world's first company to mass-produce HBM4E chips. SamMobile. publicado 2026-12-14. https://www.sammobile.com/news/samsung-become-world-first-company-make-hbm4e-chips/ (verificado 2026-12-28; tier 2: academic or news)
9. [News] Samsung Starts Shipping Industry-First HBM4E Samples 3 Months After HBM4 Ramp; Performance Up 20%+. TrendForce. publicado 2026-05-29. https://www.trendforce.com/news/2026/05/29/news-samsung-starts-shipping-industry-first-hbm4e-samples-three-months-after-hbm4-mass-production-performance-up-over-20/ (verificado 2026-12-28; tier 2: academic or news)
10. Micron's HBM4E heralds a new era of customized memory for AI GPUs and beyond. Tom's Hardware. publicado 2024-12-20. https://www.tomshardware.com/pc-components/gpus/microns-hbm4e-heralds-a-new-era-of-customized-memory-for-ai-gpus-and-beyond (verificado 2026-12-28; tier 2: academic or news)
11. SK하이닉스, 7세대 HBM4E 개발 완료…세계 최초 8단 양산 개시(종합). 연합뉴스. publicado 2026-12-27. https://www.yna.co.kr/view/AKR20261227012800003 (verificado 2026-12-28; tier 2: academic or news)
12. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. publicado 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (verificado 2026-12-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "HBM4E." Versão 587abad0, 2026-12-28. https://mimirwiki.com/pt/wiki/hbm4e
---

Canonical page: [https://mimirwiki.com/pt/wiki/hbm4e](https://mimirwiki.com/pt/wiki/hbm4e)
