---
title: "Memória de GPU apoiada por SSD"
subtitle: "Como servidores de IA permitem que GPUs leiam dados diretamente de SSDs quando a memória rápida se esgota"
canonical_url: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
language: pt
page_class: concept
revision_sha256: ac0be8bd064b0461f1837538d2326f1a5519ef20adf55bb307bde3abd234c8f2
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

> Canonical page: [https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory)

# Memória de GPU apoiada por SSD

> A memória de GPU apoiada por SSD permite que GPUs em servidores de IA leiam dados diretamente de SSDs quando sua memória rápida (HBM) fica escassa, sem substituí-la. O software SCADA da NVIDIA permite que a GPU busque apenas os dados necessários, 512 bytes por vez, sem enviar cada solicitação pela CPU. Em novembro de 2026, a Kioxia e a NVIDIA demonstraram o conceito com 144 SSDs somando cerca de 1,1 petabyte. O GP1 da Kioxia, um SSD feito para esse uso, está em testes com parceiros selecionados, e amostras de avaliação do GP2, mais rápido, estão previstas até o final de 2027. Nenhuma data de lançamento comercial foi anunciada.

A memória de GPU apoiada por SSD (SSD-backed GPU memory) é um método que permite aos chips gráficos (GPUs) em servidores de IA ler dados diretamente de unidades de estado sólido (SSDs) quando sua própria memória rápida fica escassa. Essa memória rápida, chamada memória de alta largura de banda (HBM), fica localizada bem ao lado da GPU. O método não elimina a HBM, mas amplia o volume de dados que uma GPU pode alcançar. A Kioxia e a NVIDIA demonstraram a tecnologia em novembro de 2026 com um rack de servidores contendo 144 SSDs, totalizando cerca de 1,1 petabyte.

**Também conhecido como:** Expansão de memória de GPU apoiada por SSD, SSD-backed GPU Memory Expansion, Memória de GPU suportada por SSD

## Fatos principais

- **Papel em servidores de IA:** Amplia a memória utilizável da GPU com SSDs; não substitui a HBM (em 2026-12-28) [4]
- **Software da NVIDIA:** SCADA (Scaled Accelerated Data Access), leituras granulares de 512 bytes (em 2026-12-28) [2]
- **Demonstração em rack de nov. de 2026:** 144 SSDs Kioxia XD8 de 7,68 TB (1.105,92 TB calculados, cerca de 1,1 PB) no GB200 NVL72 (em 2026-11-25) [2]
- **Participantes do Storage-Next:** Mais de 40 empresas de armazenamento, memória flash e controladores (em 2026-08-19) [7]
- **Roteiro de SSDs dedicados:** O Kioxia GP1 está em testes com parceiros selecionados; amostras de avaliação do GP2 até o final de 2027 (em 2026-11-27) [4]

## Dados básicos

- **Conceito:** Memória de GPU apoiada por SSD (SSD-backed GPU memory) [2]
- **Memória principal complementada:** Memória de alta largura de banda (High-Bandwidth Memory, HBM) [2]
- **Framework de software principal:** NVIDIA SCADA (Scaled Accelerated Data Access) [2]
- **Iniciativa do setor:** NVIDIA Storage-Next (mais de 40 participantes em agosto de 2026) (em 2026-08-19) [7]
- **Tamanho do bloco de leitura:** 512 bytes (em comparação com as leituras típicas de 4 KB em NVMe) [6]
- **Capacidade da demo de nov. de 2026:** 144 SSDs de 7,68 TB (cerca de 1,1 PB brutos; 1.105,92 TB calculados) (em 2026-11-25) [2]
- **Exemplos de SSDs dedicados:** Kioxia GP1 (até 10 milhões de IOPS), GP2 (>18 milhões de IOPS) (em 2026-11-27) [4]
- **Status comercial:** Prova de conceito e testes com parceiros; nenhuma data de lançamento anunciada (em 2026-12-28) [4]

## O que é a memória de GPU apoiada por SSD e por que os servidores de IA precisam dela

Com a memória de GPU apoiada por SSD, um servidor de IA mantém grandes conjuntos de dados em unidades de estado sólido (SSDs), e suas GPUs leem as pequenas partes de que precisam diretamente dessas unidades.[1][2] Os aceleradores modernos de IA dependem de **memória de alta largura de banda (HBM)**, chips de memória muito rápidos empilhados bem ao lado da GPU, como a próxima geração [HBM4E](https://mimirwiki.com/pt/wiki/hbm4e), enquanto servidores maiores armazenam terabytes de dados em armazenamento mais lento construído com [memória flash NAND 3D](https://mimirwiki.com/pt/wiki/3d-nand-flash).[2][4]

À medida que os modelos de IA processam entradas mais longas e pesquisam bases de conhecimento massivas, os conjuntos de dados frequentemente excedem o que cabe apenas na HBM ou na DRAM do sistema.[2][7] Trabalhar apenas dentro da HBM obriga o software a dividir tarefas em partes menores e mover dados repetidamente entre a memória rápida e o armazenamento mais lento.[2] Segundo a TrendForce, citando o Nikkei, a memória de GPU apoiada por SSD permite que os SSDs assumam parte da carga de capacidade sem eliminar a HBM, pois a HBM continua sendo muito mais rápida do que o armazenamento flash.[4]

## Como o NVIDIA SCADA funciona em comparação com o GPUDirect Storage

Os servidores tradicionais encaminham solicitações de armazenamento da GPU através do processador central (CPU), do sistema de arquivos do sistema operacional e da memória da CPU antes de chegar a um SSD.[7][8] A [NVIDIA](https://mimirwiki.com/pt/wiki/nvidia) usa duas abordagens de software relacionadas para encurtar esse caminho: **GPUDirect Storage (GDS)** e **SCADA (Scaled Accelerated Data Access)**, apresentadas formalmente na conferência Future of Memory and Storage (FMS 2026) em agosto de 2026, juntamente com a abertura do código-fonte do `cuFile`.[7][8]

| Recurso | GPUDirect Storage (GDS) | NVIDIA SCADA | Fonte |
| --- | --- | --- | --- |
| Caminho de dados | Caminho de acesso direto à memória entre o armazenamento e a memória da GPU, ignorando um buffer intermediário (bounce buffer) da CPU | Permite que a GPU inicie e gerencie diretamente as leituras de armazenamento sem enviar cada solicitação pela CPU e pelo sistema de arquivos | [7][8] |
| Granularidade de leitura | Transferências padrão de E/S de arquivos e blocos | Leituras granulares de 512 bytes para que as GPUs busquem apenas as fatias necessárias | [2][6][8] |
| Objetivo principal | Aliviar gargalos de largura de banda e reduzir a carga da CPU durante transferências de armazenamento | Permitir que as GPUs acessem dados residentes em SSD em altas taxas de leitura aleatória como memória estendida | [2][7][8] |

A leitura em unidades de **512 bytes** é relevante porque os SSDs NVMe padrão de data center geralmente leem em blocos de 4 kilobytes, o que desperdiça largura de banda do barramento quando uma tarefa de IA precisa apenas de uma pequena consulta.[6] Na FMS 2026, a Micron demonstrou o SCADA conectando 44 SSDs Micron 9650 PCIe 6.0 (PCIe é a via de dados de alta velocidade dentro de um servidor) a três GPUs NVIDIA H100 por meio de três switches Broadcom, alcançando aproximadamente 230 milhões de **IOPS** (operações de entrada/saída por segundo, uma medida de quantas pequenas leituras uma unidade processa a cada segundo) de leitura aleatória de 512 bytes em um único servidor.[7]

## Demonstração em escala de rack da Kioxia e da NVIDIA em novembro de 2026

Em 25 e 26 de novembro de 2026, a Kioxia e a NVIDIA anunciaram uma demonstração de prova de conceito em escala de rack combinando o software NVIDIA SCADA com SSDs NVMe Kioxia da série XD8 em um rack **NVIDIA GB200 NVL72** (que conecta 36 CPUs Grace e 72 GPUs Blackwell em 18 nós de servidor).[1][2][3]

| Item | Especificação da demonstração | Fonte |
| --- | --- | --- |
| Plataforma de servidor | Rack NVIDIA GB200 NVL72 (18 nós de servidor, 72 GPUs Blackwell) | [2][3] |
| Hardware de SSD | 144 SSDs NVMe E1.S Kioxia XD8 Series de 7,68 TB (8 por nó) | [2] |
| Capacidade bruta de SSD (rack) | Cerca de 1,1 PB anunciado (1.105,92 TB calculados a partir de 144 x 7,68 TB) | [2] |
| Capacidade bruta de SSD (por nó) | Anunciada como quase 60 TB (61,44 TB calculados a partir de 8 x 7,68 TB) | [2] |
| Software e unidade de acesso | Software NVIDIA SCADA, leituras de 512 bytes | [2] |
| Escala-alvo demonstrada | Potencial para suportar 2 trilhões de vetores de 512 bytes em toda a arquitetura | [1][2] |

Ambas as empresas descreveram o trabalho como uma demonstração de prova de conceito que evidencia o potencial técnico, e afirmaram que continuam avaliando a viabilidade técnica e o desempenho do SCADA e da arquitetura Storage-Next.[1][2] O número de 2 trilhões de vetores representa uma escala de capacidade que a arquitetura poderia suportar, e não um teste concluído de velocidade de consulta, e a TrendForce observou que a Kioxia não havia publicado capacidade utilizável por GPU, latência de pesquisa, métricas de taxa de transferência ou um cronograma de lançamento comercial.[2][4]

## Cargas de trabalho de IA adequadas para a memória de GPU apoiada por SSD

A memória de GPU apoiada por SSD visa cargas de trabalho de inferência de IA com uso intensivo de dados que geram enormes quantidades de pequenas consultas aleatórias em conjuntos de dados grandes demais apenas para a HBM.[2][6][7]

- **Bancos de dados vetoriais**: Sistemas de busca de IA armazenam significados de texto ou imagem como **vetores** (listas de números) e recuperam itens correspondentes durante a geração aumentada por recuperação (retrieval-augmented generation); a Kioxia e a NVIDIA citaram bancos de dados com múltiplos trilhões de vetores como um alvo principal.[1][2][7]
- **Redes neurais em grafos (GNNs)**: Modelos de IA que analisam relações representadas como pontos e linhas conectados exigem percorrer grandes conjuntos de dados interligados que podem exceder a memória da GPU.[1][2]
- **Cache KV para contexto longo e IA agêntica**: Durante uma conversa, um modelo de IA mantém valores intermediários de cálculo chamados **cache chave-valor (KV)** para não recalcular palavras anteriores; à medida que as janelas de contexto crescem para milhões de tokens e muitos agentes de IA operam juntos, o cache KV transborda da HBM e da DRAM para camadas de memória flash de alta durabilidade, como o Context Memory Storage (CMX) da NVIDIA e os SSDs CM9 da Kioxia.[5][6][7]

## Iniciativa Storage-Next e SSDs dedicados ao acesso por GPU

Para construir unidades ajustadas para pequenas leituras iniciadas por GPU em vez de armazenamento convencional de servidor, a NVIDIA lidera a colaboração **Storage-Next**, que em agosto de 2026 incluía mais de 40 fabricantes de armazenamento, memória flash e controladores, como DDN, Kioxia e Micron.[5][7] O desenvolvimento relacionado de SSDs corporativos da Kioxia também é acompanhado em [Kioxia Leo SSD](https://mimirwiki.com/pt/wiki/kioxia-leo-ssd).

- **Anúncio da série Kioxia GP (16 de março de 2026)**: A Kioxia anunciou sua série GP de altíssimo IOPS (Super High IOPS) construída com memória de classe de armazenamento (storage-class memory) XL-FLASH para leituras de 512 bytes iniciadas por GPU, informando no lançamento que amostras de avaliação chegariam a clientes selecionados até o final de 2026.[5]
- **GP1 (agosto de 2026)**: Revelado na FMS 2026 usando XL-FLASH de segunda geração e PCIe 6.0, o GP1 oferece até 10 milhões de IOPS de leitura aleatória por SSD.[7] A TrendForce informou em novembro de 2026 que a Kioxia havia começado a fornecer protótipos do GP1 a parceiros selecionados para testes de prova de conceito.[4]
- **GP2 (26 de novembro de 2026)**: Usando XL-FLASH de terceira geração, o GP2 entrega mais de 18 milhões de IOPS de leitura aleatória, quase o dobro do GP1, com amostras de avaliação planejadas para clientes selecionados até o final de 2027.[4]
- **Meta para 2028**: A TrendForce informou que a Kioxia pretende atingir até 100 milhões de IOPS de leitura aleatória em 2028 com um SSD da série GP de próxima geração combinando PCIe 7.0, XL-FLASH de terceira geração e um controlador aprimorado.[4]
- **CM9 para cache KV**: Juntamente com a série GP, a Kioxia apresentou o SSD PCIe 5.0 CM9 (25,6 TB, classificado para 3 gravações completas da unidade por dia) para armazenamento de cache KV, com envio de amostras programado para começar no terceiro trimestre de 2026.[5][6]

## Perguntas frequentes

### O que é memória de GPU apoiada por SSD?

É uma maneira de as GPUs em servidores de IA lerem dados diretamente de unidades de estado sólido, em partes tão pequenas quanto 512 bytes, quando sua própria memória rápida (HBM) está cheia. Ela está sendo desenvolvida para pesquisar bancos de dados vetoriais muito grandes, para redes neurais em grafos e para armazenar o cache KV que os modelos de IA usam durante conversas longas. [1][2][6]

### A memória de GPU apoiada por SSD substitui a HBM?

Não. A HBM permanece ao lado da GPU e continua lidando com o trabalho mais rápido, enquanto os SSDs armazenam os grandes conjuntos de dados que não cabem na HBM. [2][4]

### O que é o NVIDIA SCADA?

O NVIDIA SCADA (Scaled Accelerated Data Access) é um framework de software introduzido em agosto de 2026 que permite às GPUs iniciar e gerenciar diretamente leituras granulares de 512 bytes a partir de SSDs NVMe sem encaminhar cada solicitação por uma CPU e pelo sistema de arquivos. Apesar de compartilhar a sigla, não tem relação com sistemas industriais de controle SCADA. [2][7]

### Qual é a diferença entre o NVIDIA SCADA e o GPUDirect Storage?

O GPUDirect Storage cria um caminho direto de dados entre o armazenamento e a memória da GPU para que as transferências evitem a passagem temporária pela memória da CPU. O SCADA vai além ao permitir que a própria GPU inicie e gerencie diretamente pequenas leituras de armazenamento de 512 bytes, ignorando o processamento de cada solicitação pela CPU e pelo sistema de arquivos. [7][8]

### O que a Kioxia e a NVIDIA demonstraram com a memória de GPU apoiada por SSD?

Em novembro de 2026, a Kioxia e a NVIDIA demonstraram uma prova de conceito combinando um rack NVIDIA GB200 NVL72 (18 nós de servidor) com 144 SSDs Kioxia XD8 de 7,68 TB (cerca de 1,1 petabyte bruto, ou 1.105,92 TB calculados) e o software SCADA. A demonstração mostrou o potencial de suportar 2 trilhões de vetores de 512 bytes, enquanto ambas as empresas continuam avaliando a viabilidade e o desempenho. [1][2][4]

### Quando estarão disponíveis os SSDs feitos para memória de GPU apoiada por SSD?

Em novembro de 2026, a Kioxia já havia começado a fornecer protótipos do GP1 (até 10 milhões de IOPS) a parceiros selecionados para testes, e planeja fornecer amostras de avaliação do GP2 (mais de 18 milhões de IOPS) a clientes selecionados até o final de 2027. Uma unidade da série GP de próxima geração com meta de 100 milhões de IOPS está prevista para 2028, e nenhuma data ampla de lançamento comercial ou no varejo foi publicada. [4][5][7]

## Frases citáveis

- A memória de GPU apoiada por SSD permite que GPUs de servidores de IA leiam dados diretamente de SSDs NVMe em incrementos de 512 bytes para ampliar a capacidade efetiva de memória sem eliminar a HBM. [2][4]
- A NVIDIA apresentou formalmente o SCADA (Scaled Accelerated Data Access) na FMS 2026 em agosto de 2026 para que as GPUs possam iniciar e gerenciar diretamente leituras de armazenamento sem encaminhar cada solicitação por uma CPU e pelo sistema de arquivos. [7]
- Em uma prova de conceito de novembro de 2026, a Kioxia e a NVIDIA equiparam um rack NVIDIA GB200 NVL72 (18 nós de servidor) com 144 SSDs Kioxia XD8 de 7,68 TB, fornecendo cerca de 1,1 PB de capacidade bruta (1.105,92 TB calculados) e mostrando potencial para suportar 2 trilhões de vetores de 512 bytes. [1][2]
- Na FMS 2026, a Micron executou o NVIDIA SCADA em 44 SSDs Micron 9650 PCIe 6.0 e três GPUs NVIDIA H100 para alcançar aproximadamente 230 milhões de IOPS de leitura aleatória de 512 bytes em um único servidor. [7]
- A iniciativa Storage-Next da NVIDIA para SSDs com acesso direto pela GPU incluía mais de 40 empresas de armazenamento, memória flash e controladores em agosto de 2026. [7]
- A Kioxia revelou o SSD PCIe 6.0 GP1 (até 10 milhões de IOPS de leitura aleatória) em agosto de 2026 e o SSD GP2 (mais de 18 milhões de IOPS, com amostras de avaliação planejadas até o final de 2027) em 26 de novembro de 2026. [4][7]
- A TrendForce informou que a Kioxia pretende atingir até 100 milhões de IOPS de leitura aleatória em 2028 com um SSD da série GP PCIe 7.0 e que o teste em rack da Kioxia e da NVIDIA permanece na etapa de validação técnica sem métricas de latência publicadas ou data de comercialização. [4]

## Linha do tempo

- 2026-03-16: A Kioxia anuncia o SSD da série GP Super High IOPS para cargas de trabalho de IA de 512 bytes iniciadas por GPU no âmbito do NVIDIA Storage-Next, prevendo amostras iniciais de avaliação até o final de 2026. [5]
- 2026-08: Na FMS 2026, a NVIDIA apresenta o SCADA e expande o Storage-Next para mais de 40 participantes, a Kioxia revela o SSD GP1 de 10 milhões de IOPS e a Micron demonstra cerca de 230 milhões de IOPS de 512 bytes em um único servidor. [7]
- 2026-11-25: A Kioxia e a NVIDIA anunciam uma prova de conceito em rack GB200 NVL72 com 144 SSDs XD8 (cerca de 1,1 PB) mostrando o potencial de suportar 2 trilhões de vetores. [1][2]
- 2026-11-26: A Kioxia revela o SSD GP2 com mais de 18 milhões de IOPS de leitura aleatória, com amostras de avaliação para clientes selecionados planejadas até o final de 2027. [4]

## Fontes

1. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA Japan. Kioxia Corporation. publicado 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (verificado 2026-12-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth Memory Capacity with SSDs - KIOXIA America. Kioxia America. publicado 2026-11-25. https://americas.kioxia.com/en-us/business/news/2026/ssd-20261125-1.html (verificado 2026-12-28; tier 3: official site)
3. GB200 NVL72 - NVIDIA. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (verificado 2026-12-28; tier 3: official site)
4. [News] Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. publicado 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (verificado 2026-12-28; tier 2: academic or news)
5. KIOXIA Announces New SSD Model Optimized for AI GPU-Initiated Workloads. Kioxia America. publicado 2026-03-16. https://americas.kioxia.com/en-us/business/news/2026/ssd-20260316-1.html (verificado 2026-12-28; tier 3: official site)
6. KIOXIA GP Series and CM9 Launched for the Era of Agentic AI Storage - ServeTheHome. ServeTheHome. publicado 2026-03-18. https://www.servethehome.com/kioxia-gp-series-and-cm9-launched-for-the-era-of-agentic-ai-storage/ (verificado 2026-12-28; tier 2: academic or news)
7. FMS 2026: AI Moving Boundaries Between Memory & Storage - NAND Research. NAND Research. publicado 2026-08-19. https://nand-research.com/fms-2026-ai-moving-boundaries-between-memory-storage/ (verificado 2026-12-28; tier 2: academic or news)
8. Overview Guide - GPUDirect Storage Overview Guide. NVIDIA. publicado 2026-11-17. https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html (verificado 2026-12-28; tier 3: official site)

## Citar esta página

Mimirwiki. "Memória de GPU apoiada por SSD." Versão ac0be8bd, 2026-12-28. https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
---

Canonical page: [https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory](https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory)
