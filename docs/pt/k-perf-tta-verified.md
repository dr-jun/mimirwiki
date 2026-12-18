---
title: "K-Perf TTA Verified"
subtitle: "Serviço de testes e certificação acreditado pela TTA da Coreia do Sul para o desempenho real de semicondutores de IA"
canonical_url: https://mimirwiki.com/pt/wiki/k-perf-tta-verified
language: pt
page_class: entity
revision_sha256: 15d7e2280c0833219c2d232d7ec8cbb3d27c3d470972ab17f3419b12fb30da25
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/k-perf-tta-verified.md
  txt: https://mimirwiki.com/pt/wiki/k-perf-tta-verified.txt
  json: https://mimirwiki.com/pt/wiki/k-perf-tta-verified.json
  jsonld: https://mimirwiki.com/pt/wiki/k-perf-tta-verified.jsonld
translations:
  en: https://mimirwiki.com/wiki/k-perf-tta-verified
  ko: https://mimirwiki.com/ko/wiki/k-perf-tta-verified
  ja: https://mimirwiki.com/ja/wiki/k-perf-tta-verified
  zh: https://mimirwiki.com/zh/wiki/k-perf-tta-verified
  es: https://mimirwiki.com/es/wiki/k-perf-tta-verified
  de: https://mimirwiki.com/de/wiki/k-perf-tta-verified
  fr: https://mimirwiki.com/fr/wiki/k-perf-tta-verified
  ru: https://mimirwiki.com/ru/wiki/k-perf-tta-verified
  it: https://mimirwiki.com/it/wiki/k-perf-tta-verified
  hi: https://mimirwiki.com/hi/wiki/k-perf-tta-verified
  ar: https://mimirwiki.com/ar/wiki/k-perf-tta-verified
---

> Canonical page: [https://mimirwiki.com/pt/wiki/k-perf-tta-verified](https://mimirwiki.com/pt/wiki/k-perf-tta-verified)

# K-Perf TTA Verified

> Apresentado na Conferência Future Technology de Semicondutores de IA 2026, em Seul, em 16 de dezembro de 2026, o K-Perf TTA Verified testa 38 itens que abrangem throughput (taxa de processamento), eficiência energética e precisão, em 12 modelos de IA e 9 tipos de carga de trabalho, exigindo retenção mínima de 99% de precisão em relação aos modelos de referência. Os primeiros resultados de servidores certificados incluíram o Rebel Server, da Rebellions, e um servidor baseado em RNGD, da FuriosaAI, com apoio a compras públicas e à adoção por empresas. O texto do aviso independente da TTA, as tabelas completas de testes por produto e as regras detalhadas de divulgação ainda não foram confirmados.

K-Perf TTA Verified é um serviço acreditado de testes de desempenho e certificação lançado em dezembro de 2026 pela Associação de Tecnologia de Telecomunicações (Telecommunications Technology Association, TTA) da Coreia do Sul para avaliar semicondutores de IA nacionais (unidades de processamento neural, NPUs) sob cargas de trabalho de serviços reais, usando a estrutura de benchmark K-Perf.

**Também conhecido como:** K-Perf, K-Perf TTA Verified, 국산 AI 반도체 성능 인증

## Fatos principais

- **Órgão Responsável:** Associação de Tecnologia de Telecomunicações (TTA), Coreia do Sul [2]
- **Lançamento Oficial:** 16 a 17 de dezembro de 2026 (Conferência Future Technology de Semicondutores de IA 2026, Seul) [2]
- **Escopo da Avaliação:** 38 itens (desempenho, energia e precisão); 12 modelos de IA; 9 tipos de carga de trabalho; limite de precisão ≥99% [2]
- **Primeiros Produtos Verificados:** Rebel Server, da Rebellions, e servidor baseado em RNGD, da FuriosaAI (12 cenários obrigatórios aprovados) [2]
- **Contexto de Política (Distinto):** Separado do orçamento governamental de P&D em semicondutores de IA de 425,6 bilhões de wons sul-coreanos (KRW) para 2027 [1]

## Dados básicos

- **Nome do Programa:** K-Perf TTA Verified [2]
- **Órgão Certificador:** Associação de Tecnologia de Telecomunicações (TTA) [2]
- **País:** Coreia do Sul [2]
- **Estrutura de Referência:** K-Perf (criada em conjunto em dezembro de 2025 pelo governo e pela indústria de chips de IA) [2]
- **Métricas de Teste:** 38 itens em desempenho, eficiência energética e precisão ≥99% [2]
- **Meta da Norma para NPU de Borda:** 1º trimestre de 2027 (piloto com DeepX e Mobilint) [2]

## Contexto do Lançamento e Desenho da Avaliação de NPUs em Cenários Reais

Anunciado em Seul em 16 de dezembro de 2026 e noticiado pela mídia de tecnologia coreana entre 16 e 17 de dezembro, o K-Perf TTA Verified é um serviço acreditado de testes e certificação operado pela Associação de Tecnologia de Telecomunicações (TTA) sobre o K-Perf, uma estrutura de avaliação de desempenho criada em conjunto em dezembro de 2025 pelo governo sul-coreano e por empresas de demanda e oferta de semicondutores de IA.[2][3][4] A TTA observou que os benchmarks tradicionais, centrados em unidades de processamento gráfico (GPUs), dificultavam a avaliação justa de unidades de processamento neural (NPUs).[2] Para refletir as condições de serviços em produção, a TTA entrevistou mais de 12 operadoras de telecomunicações, de nuvem e de modelos de IA e analisou mais de 70 serviços em operação para definir nove perfis de carga de trabalho. Após seu piloto de junho de 2026, a cobertura foi ampliada de 4 para 12 modelos de IA, incluindo modelos de visão e linguagem (VLMs) e IA agêntica.[2][5] Sob ferramentas e condições de teste uniformes, a TTA verifica 38 itens que abrangem desempenho, eficiência energética e precisão, exigindo retenção de pelo menos 99% da precisão em relação às saídas de referência, para que ganhos de velocidade não comprometam a qualidade.[2]

## Resultados Iniciais de Verificação de Servidores e Expansão para NPUs de Borda

No lançamento, a TTA divulgou resultados de verificação de servidores equipados com os aceleradores Rebel Server, da Rebellions, e RNGD, da FuriosaAI.[2][3][5] Segundo a cobertura da conferência, ambos os sistemas concluíram os 12 cenários de teste obrigatórios sem erros em todos os níveis de concorrência, melhorando o desempenho por watt à medida que a carga simultânea aumentava. Em um teste simulado de chatbot de atendimento ao cliente com 128 requisições simultâneas por servidor, as respostas começaram em 1,1 segundo, com cerca de 32.000 requisições por hora.[2] A TTA também planeja finalizar uma especificação de semicondutores de IA para borda no primeiro trimestre de 2027, voltada a cargas de CFTV, robótica e automotivas. Ela cita um piloto com DeepX e Mobilint, no qual as NPUs nacionais tiveram consumo médio de 5,05 W, contra 21,1 W da Jetson Orin Nano, da NVIDIA.[2]

## Papel nas Compras Públicas versus o Orçamento Nacional Mais Amplo para Chips de IA

A TTA afirmou que os certificados do K-Perf TTA Verified serão usados para a designação de produtos inovadores em compras públicas, para a verificação de desempenho de P&D governamental em projetos de demonstração do IITP e da NIPA e para avaliações de adoção por empresas. A agência observou a adoção inicial do K-Perf pela KEPCO, pela Korea Financial Telecommunications and Clearings Institute (KFTC), pela Upstage e pela SK Telecom.[2][4][6] Os resultados de certificação de produtos individuais sob o K-Perf TTA Verified são distintos do amplo plano de investimento de 425,6 bilhões de wons sul-coreanos (KRW) do governo para semicondutores de IA em 2027, anunciado separadamente em 16 de dezembro de 2026.[1]

## Texto do Aviso Não Confirmado e Divulgações Detalhadas de Testes

Até 18 de dezembro de 2026, o boletim oficial independente da TTA sobre o K-Perf TTA Verified não havia sido obtido publicamente, por isso esta visão geral se baseia em relatos corroborados da conferência em vários veículos da imprensa coreana.[2][3][4] Parâmetros granulares de teste, tabelas completas por modelo para todos os 38 itens e políticas públicas de divulgação para produtos futuramente certificados permanecem não confirmados.[2][5]

## Perguntas frequentes

### O que o K-Perf TTA Verified certifica?

Trata-se de um serviço acreditado de testes e certificação da TTA que avalia semicondutores de IA (NPUs) em 38 itens de desempenho, energia e precisão, usando 12 modelos de IA e 9 tipos de carga de trabalho do mundo real, com exigência de retenção de pelo menos 99% da precisão. [2][3]

### Quais produtos nacionais de semicondutores de IA foram verificados no lançamento?

A TTA divulgou resultados de verificação do Rebel Server, da Rebellions, e de um servidor baseado em RNGD, da FuriosaAI, e ambos concluíram os 12 cenários de teste obrigatórios sem erros em todos os níveis de concorrência. [2][5]

### Onde as empresas podem usar os certificados do K-Perf TTA Verified?

Os resultados destinam-se à designação de produtos inovadores em compras públicas, à validação de P&D e de demonstrações governamentais (IITP e NIPA) e às análises de adoção por empresas. [2][4]

### Qual é a relação entre o K-Perf TTA Verified e o orçamento sul-coreano de 425,6 bilhões de wons para chips de IA em 2027?

O K-Perf TTA Verified é um serviço específico de testes de desempenho e certificação operado pela TTA, distinto do plano nacional mais amplo de investimento em semicondutores de IA de 425,6 bilhões de wons para 2027, anunciado em 16 de dezembro de 2026. [1][2]

## Frases citáveis

- A TTA lançou oficialmente o K-Perf TTA Verified em dezembro de 2026, na Conferência Future Technology de Semicondutores de IA 2026, em Seul, com base na estrutura de benchmark K-Perf de dezembro de 2025. [2][3][4]
- O serviço avalia 38 itens de desempenho, eficiência energética e precisão em 12 modelos de IA (incluindo VLM e IA agêntica) e 9 tipos de carga de trabalho de serviços, exigindo retenção de pelo menos 99% da precisão. [2][5]
- Os primeiros resultados divulgados envolveram o Rebel Server, da Rebellions, e um servidor baseado em RNGD, da FuriosaAI, que passaram nos 12 cenários obrigatórios, enquanto a TTA planeja finalizar uma especificação de chip de IA para borda no 1º trimestre de 2027. [2][5][6]
- Os certificados do K-Perf TTA Verified apoiam compras públicas, a verificação de P&D do IITP e da NIPA e avaliações por empresas, distintos do orçamento governamental mais amplo de 425,6 bilhões de wons para semicondutores de IA em 2027. [1][2][4]

## Linha do tempo

- 2025-12: O governo sul-coreano e empresas de demanda e oferta de semicondutores de IA estabelecem em conjunto o padrão de benchmark K-Perf. [2]
- 2026-06: A TTA conduz a verificação piloto inicial do K-Perf com quatro modelos de IA. [2]
- 2026-12-16: A TTA apresenta o K-Perf TTA Verified e os resultados iniciais de verificação da Rebellions e da FuriosaAI em Seul; o governo anuncia o investimento de 425,6 bilhões de wons em chips de IA para 2027. [1][2][5]

## Fontes

1. Government to invest KRW 425.6 billion in AI semiconductors next year. Yonhap News Agency. publicado 2026-12-16. https://www.yna.co.kr/view/AKR20261216042400017 (verificado 2026-12-18; tier 2: academic or news)
2. Verifying Rebellions and FuriosaAI performance: Domestic AI chip certification 'K-Perf' launches. Yonhap Infomax. publicado 2026-12-16. https://news.einfomax.co.kr/news/articleView.html?idxno=4449881 (verificado 2026-12-18; tier 2: academic or news)
3. TTA launches domestic AI semiconductor performance evaluation certification service. DataNet. publicado 2026-12-17. https://www.datanet.co.kr/news/articleView.html?idxno=301405 (verificado 2026-12-18; tier 2: academic or news)
4. TTA begins domestic AI semiconductor performance certification to support public market entry. ETNews. publicado 2026-12-17. https://m.etnews.com/20261217000223 (verificado 2026-12-18; tier 2: academic or news)
5. TTA officially initiates domestic AI semiconductor certification 'K-Perf'. DigitalToday. publicado 2026-12-17. https://www.digitaltoday.co.kr/news/articleView.html?idxno=723285 (verificado 2026-12-18; tier 2: academic or news)
6. TTA launches domestic AI semiconductor performance certification service. IT Chosun. publicado 2026-12-17. https://it.chosun.com/news/articleView.html?idxno=3000000003591 (verificado 2026-12-18; tier 2: academic or news)

## Citar esta página

Mimirwiki. "K-Perf TTA Verified." Versão 15d7e228, 2026-12-18. https://mimirwiki.com/pt/wiki/k-perf-tta-verified
---

Canonical page: [https://mimirwiki.com/pt/wiki/k-perf-tta-verified](https://mimirwiki.com/pt/wiki/k-perf-tta-verified)
