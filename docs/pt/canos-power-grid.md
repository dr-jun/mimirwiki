---
title: "Modelos de redes elétricas CANOS"
subtitle: "Família de redes neurais em grafos da Google DeepMind para fluxo de potência em corrente alternada (CA) rápido e otimização de congestionamento em redes de transmissão"
canonical_url: https://mimirwiki.com/pt/wiki/canos-power-grid
language: pt
page_class: concept
revision_sha256: a2e624f001e451f5563caf643679240bd3c9fa9b8b70579184792bc93381fb52
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/canos-power-grid.md
  txt: https://mimirwiki.com/pt/wiki/canos-power-grid.txt
  json: https://mimirwiki.com/pt/wiki/canos-power-grid.json
  jsonld: https://mimirwiki.com/pt/wiki/canos-power-grid.jsonld
translations:
  en: https://mimirwiki.com/wiki/canos-power-grid
  ko: https://mimirwiki.com/ko/wiki/canos-power-grid
  ja: https://mimirwiki.com/ja/wiki/canos-power-grid
  zh: https://mimirwiki.com/zh/wiki/canos-power-grid
  es: https://mimirwiki.com/es/wiki/canos-power-grid
  de: https://mimirwiki.com/de/wiki/canos-power-grid
  fr: https://mimirwiki.com/fr/wiki/canos-power-grid
  ru: https://mimirwiki.com/ru/wiki/canos-power-grid
  it: https://mimirwiki.com/it/wiki/canos-power-grid
  hi: https://mimirwiki.com/hi/wiki/canos-power-grid
  ar: https://mimirwiki.com/ar/wiki/canos-power-grid
---

> Canonical page: [https://mimirwiki.com/pt/wiki/canos-power-grid](https://mimirwiki.com/pt/wiki/canos-power-grid)

# Modelos de redes elétricas CANOS

> CANOS é a família de redes neurais em grafos da Google DeepMind, com restrições físicas, voltada à otimização de redes elétricas. Publicada originalmente em março de 2024 para o fluxo de potência ótimo em corrente alternada (AC-OPF), foi ampliada em dezembro de 2026 com o CANOS-PST (que controla transformadores defasadores, com redução de 31% das sobrecargas em testes sintéticos) e o CANOS-Switch (que reconfigura chaves de subestação, com redução de 21% das sobrecargas em testes sintéticos), com acelerações na escala de milissegundos.

CANOS é uma família de modelos de pesquisa baseados em redes neurais em grafos, desenvolvida pela Google DeepMind, que resolve a otimização de redes elétricas em corrente alternada respeitando a física da rede. Estendendo o solucionador de fluxo de potência ótimo em corrente alternada (AC-OPF) de 2024, a DeepMind apresentou o CANOS-PST e o CANOS-Switch em 11 de dezembro de 2026, para reduzir o congestionamento de linhas por meio de transformadores defasadores e chaves de subestação.

**Também conhecido como:** CANOS, CANOS-PST, CANOS-Switch

## Fatos principais

- **Artigo original do CANOS:** 2024-03-26 (arXiv:2403.17660) [4]
- **Post no blog sobre CANOS-PST / Switch:** 2026-12-11 (Google DeepMind) [1]
- **Dispositivo de controle do CANOS-PST:** Transformadores defasadores (PSTs) [1]
- **Dispositivo de controle do CANOS-Switch:** Chaves de subestação (topologia) [1]
- **Redução de sobrecargas em testes sintéticos:** 31% (PST) / 21% (Switch) (em 2026-12-11) [1]

## Dados básicos

- **Desenvolvedor:** Google DeepMind [1]
- **Tipo de modelo:** Rede neural em grafos + fluxo de potência diferenciável [1]
- **Modelo base (2024):** CANOS (AC-OPF, até 10.000 barramentos) [4]
- **Artigo do CANOS-PST:** arXiv:2612.08029 (enviado em 2026-10-15) [2]
- **Artigo do CANOS-Switch:** arXiv:2612.11860 (enviado em 2026-12-07) [3]
- **Anúncio da DeepMind:** 11 de dezembro de 2026 [1]
- **Custo de congestionamento nos EUA citado:** Mais de US$ 17 bilhões em 2025 (artigo do CANOS-Switch) [3]
- **Conjuntos de dados de avaliação:** Redes sintéticas modeladas com base nos EUA e dados da competição ARPA-E Grid Optimization (GO) [1]

## Contexto dos modelos de redes elétricas CANOS e base AC-OPF de 2024

O congestionamento na rede de transmissão ocorre quando determinadas linhas atingem sua capacidade enquanto linhas vizinhas ainda têm folga, o que obriga os operadores a recorrer a redespacho de geradores ou a cortes de geração, ambos custosos.[1][3] O preprint do CANOS-Switch observa que os custos de congestionamento na transmissão superaram US$ 17 bilhões somente nos Estados Unidos em 2025.[3]

Em março de 2024, pesquisadores publicaram o modelo **CANOS** original (`arXiv:2403.17660`), uma rede neural em grafos treinada para o fluxo de potência ótimo em corrente alternada (AC-OPF). Ele previu soluções dentro de 1% do custo real do AC-OPF em 33 a 65 milissegundos, em redes com até 10.000 barramentos, inclusive sob perturbações topológicas N-1.[4] Esse trabalho se insere em uma linha mais ampla de pesquisas sobre fluxo de potência com informação física e substitutos neurais sensíveis à topologia.[5][6][7]

## Comparação entre CANOS-PST e CANOS-Switch

Em 11 de dezembro de 2026, a Google DeepMind apresentou conjuntamente dois modelos de gestão de congestionamento que estendem o CANOS com um solucionador diferenciável de fluxo de potência embutido, para que as configurações previstas respeitem a física do balanço de potência em corrente alternada.[1][2]

| Modelo | Equipamento controlado | Classe do problema | Resultado de teste sintético (dez. 2026) |
| --- | --- | --- | --- |
| CANOS (base de 2024) | Despacho de geradores | AC-OPF | Dentro de 1% do custo, 33 a 65 ms, até 10.000 barramentos [4] |
| CANOS-PST (`2612.08029`) | Transformadores defasadores (PSTs) | Controle de fluxo de potência (ajustes de tap em MINLP) | Redução de 31% das sobrecargas (29 PSTs), de 2 a 3 ordens de grandeza mais rápido [1][2] |
| CANOS-Switch (`2612.11860`) | Chaves de subestação | Otimização de topologia (MINLP) | Redução de 21% das sobrecargas (15 chaves), contra 10% de uma aproximação rápida e 20% de um otimizador lento [1][3] |

A DeepMind avaliou os dois novos modelos em redes sintéticas modeladas a partir de sistemas de transmissão dos EUA (incluindo redes de 37, 617 e 2.000 barramentos no artigo do CANOS-Switch, e redes com mais de 1.000 subestações no resumo do blog) e em dados da competição ARPA-E Grid Optimization.[1][3]

## Possíveis funções de planejamento e operação

Como os otimizadores tradicionais de programação não linear inteira mista (MINLP) são lentos em escala real de redes elétricas, a DeepMind observa que inferências na escala de milissegundos poderiam permitir que operadores avaliem milhares de cenários candidatos, tanto no gerenciamento diário do congestionamento quanto no planejamento de longo prazo.[1][2] Por exemplo, planejadores que analisam propostas de parques solares ou eólicos poderiam verificar se as mudanças de tap dos PSTs ou as reconfigurações de chaves liberam a capacidade de transmissão existente, em vez de simplesmente rejeitar os projetos.[1]

## Limitações e itens não confirmados

A Google DeepMind caracteriza explicitamente o CANOS-PST e o CANOS-Switch como modelos de pesquisa avaliados em conjuntos de dados sintéticos, e não em redes elétricas em operação.[1] Atualmente, os dois modelos otimizam separadamente os PSTs e as chaves de subestação, ao passo que as salas de controle reais coordenam vários tipos de equipamento de forma conjunta.[1] Antes de qualquer implantação operacional, a DeepMind afirma que especialistas do domínio devem realizar testes rigorosos offline e comparações com operações reais. A validação de segurança em condições reais, a economia obtida e os prazos de adoção pelas concessionárias permanecem não confirmados em 20 de dezembro de 2026.[1]

## Perguntas frequentes

### Qual é a diferença entre CANOS-PST e CANOS-Switch?

O CANOS-PST otimiza configurações discretas de tap em transformadores defasadores (PSTs) para direcionar o fluxo de potência entre linhas, enquanto o CANOS-Switch otimiza as configurações abertas/fechadas das chaves de subestação para reconfigurar a topologia da rede. [1][2][3]

### Qual foi o desempenho do CANOS-PST e do CANOS-Switch nos testes da DeepMind?

Em redes sintéticas modeladas com base nos EUA, com mais de 1.000 subestações, o CANOS-PST reduziu em 31% as sobrecargas totais nas linhas, igualando a qualidade de um otimizador tradicional e sendo de 2 a 3 ordens de grandeza mais rápido. O CANOS-Switch reduziu as sobrecargas em 21%, contra 10% de um solucionador aproximado rápido e 20% de um otimizador mais lento. [1]

### Quando o modelo CANOS original foi publicado?

O artigo original do solucionador AC-OPF CANOS (arXiv:2403.17660) foi enviado em 26 de março de 2024. O preprint do CANOS-PST (arXiv:2612.08029) indica envio em 15 de outubro de 2026, e o do CANOS-Switch (arXiv:2612.11860), em 7 de dezembro de 2026. [2][3][4]

### O CANOS-PST e o CANOS-Switch estão implantados em redes elétricas comerciais em operação?

Não há implantações confirmadas em redes em operação. A Google DeepMind afirma que ambos foram testados em conjuntos de dados sintéticos e exigem testes rigorosos offline e avaliação por especialistas do domínio antes de uma implantação em salas de controle. [1]

## Frases citáveis

- A Google DeepMind apresentou o CANOS-PST e o CANOS-Switch em 11 de dezembro de 2026, ampliando o solucionador AC-OPF CANOS de março de 2024. [1][4]
- O CANOS-PST prevê configurações discretas de tap de transformadores defasadores, enquanto o CANOS-Switch prevê configurações de chaves de subestação. [1][2][3]
- Ambos os modelos combinam redes neurais em grafos com um solucionador diferenciável de fluxo de potência embutido, que impõe a física do balanço de potência em corrente alternada. [1][2]
- Em redes sintéticas com mais de 1.000 subestações, a DeepMind relatou redução de 31% das sobrecargas para o CANOS-PST (29 PSTs) e de 21% para o CANOS-Switch (15 chaves). [1]
- O preprint do CANOS-Switch cita custos de congestionamento na transmissão dos EUA superiores a US$ 17 bilhões em 2025. [3]
- Em 20 de dezembro de 2026, o CANOS-PST e o CANOS-Switch permanecem modelos de pesquisa avaliados com dados sintéticos, sem cronograma confirmado de implantação em redes reais. [1]

## Linha do tempo

- 2024-03-26: O artigo original do solucionador neural AC-OPF CANOS (arXiv:2403.17660) é enviado. [4]
- 2026-10-15: O artigo do CANOS-PST (arXiv:2612.08029) é enviado ao arXiv. [2]
- 2026-12-07: O artigo do CANOS-Switch (arXiv:2612.11860) é enviado ao arXiv. [3]
- 2026-12-11: A Google DeepMind publica seu post no blog apresentando conjuntamente o CANOS-PST e o CANOS-Switch. [1]

## Fontes

1. Easing Power Grid Congestion with CANOS-PST & CANOS-Switch. Google DeepMind. publicado 2026-12-11. https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (verificado 2026-12-20; tier 3: official site)
2. Fast, Data-driven Congestion Management using Phase-Shifting Transformers (CANOS-PST). arXiv. publicado 2026-10-15. https://arxiv.org/abs/2612.08029 (verificado 2026-12-20; tier 2: academic or news)
3. Neural Switch Optimization in Power Grids (CANOS-Switch). arXiv. publicado 2026-12-07. https://arxiv.org/abs/2612.11860 (verificado 2026-12-20; tier 2: academic or news)
4. CANOS: A Fast and Scalable Neural AC-OPF Solver Robust to N-1 Perturbations. arXiv. publicado 2024-03-26. https://arxiv.org/abs/2403.17660 (verificado 2026-12-20; tier 2: academic or news)
5. PFΔ: A Power Flow Benchmark Dataset (NeurIPS 2025). NeurIPS Proceedings. https://proceedings.neurips.cc/paper_files/paper/2025/file/d000ef564817939774c0db01afd52f1d-Paper-Datasets_and_Benchmarks_Track.pdf (verificado 2026-12-20; tier 2: academic or news)
6. Hierarchical Graph Neural Network for Probabilistic Power Flow under Unseen Contingencies. arXiv. publicado 2026-10-09. https://arxiv.org/abs/2610.13495 (verificado 2026-12-20; tier 2: academic or news)
7. Physics-Informed Neural Networks for AC Optimal Power Flow. arXiv. publicado 2021-10-06. https://arxiv.org/abs/2110.02672 (verificado 2026-12-20; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Modelos de redes elétricas CANOS." Versão a2e624f0, 2026-12-20. https://mimirwiki.com/pt/wiki/canos-power-grid
---

Canonical page: [https://mimirwiki.com/pt/wiki/canos-power-grid](https://mimirwiki.com/pt/wiki/canos-power-grid)
