---
title: "Litografia ultravioleta extrema (EUV)"
subtitle: "Processo de impressão de chips que utiliza luz de 13,5 nm"
canonical_url: https://mimirwiki.com/pt/wiki/euv-lithography
language: pt
page_class: concept
revision_sha256: 1900447f478929fb8fd9b0bc945faf634e4369d156cf6d9a013b7173ab011a3a
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/pt/wiki/euv-lithography.md
  txt: https://mimirwiki.com/pt/wiki/euv-lithography.txt
  json: https://mimirwiki.com/pt/wiki/euv-lithography.json
  jsonld: https://mimirwiki.com/pt/wiki/euv-lithography.jsonld
translations:
  en: https://mimirwiki.com/wiki/euv-lithography
  ko: https://mimirwiki.com/ko/wiki/euv-lithography
  ja: https://mimirwiki.com/ja/wiki/euv-lithography
  zh: https://mimirwiki.com/zh/wiki/euv-lithography
  es: https://mimirwiki.com/es/wiki/euv-lithography
  de: https://mimirwiki.com/de/wiki/euv-lithography
  fr: https://mimirwiki.com/fr/wiki/euv-lithography
  ru: https://mimirwiki.com/ru/wiki/euv-lithography
  it: https://mimirwiki.com/it/wiki/euv-lithography
  hi: https://mimirwiki.com/hi/wiki/euv-lithography
  ar: https://mimirwiki.com/ar/wiki/euv-lithography
---

> Canonical page: [https://mimirwiki.com/pt/wiki/euv-lithography](https://mimirwiki.com/pt/wiki/euv-lithography)

# Litografia ultravioleta extrema (EUV)

> A litografia ultravioleta extrema (EUV) imprime as camadas mais complexas de chips avançados com luz de 13,5 nm. Apenas a ASML fabrica as máquinas, que custam cerca de US$ 180 milhões cada, ou cerca de US$ 380 milhões para o modelo mais recente de alta abertura numérica (High-NA), segundo o Tom's Hardware. Elas nunca foram vendidas para a China. O grupo de pesquisa Epoch AI estima que a fabricação dos chips de IA da Nvidia consumiu de 5,8% a 8,9% da capacidade mundial de EUV em 2026.

A litografia ultravioleta extrema (EUV) é um processo de fabricação de chips que imprime padrões de circuitos em wafers de silício com luz de comprimento de onda muito curto, de 13,5 nanômetros. Os fabricantes de semicondutores utilizam esse método para obter as linhas mais finas em chips avançados de IA e smartphones. Como até mesmo o ar absorve essa luz, as máquinas operam no vácuo e usam espelhos em vez de lentes. A empresa neerlandesa ASML é a única fabricante de máquinas EUV.

**Também conhecido como:** EUV, EUVL, Litografia EUV, EUV de alta abertura numérica (High-NA EUV)

## Fatos principais

- **Comprimento de onda:** 13,5 nm, mais de 14 vezes menor que a luz de 193 nm das máquinas mais antigas [2]
- **Fabricante:** Apenas a ASML; 48 sistemas EUV enviados em 2025 [7]
- **Preço (Tom's Hardware):** Cerca de US$ 180 milhões (NXE:3800E); cerca de US$ 380 milhões (EXE:5200B, High-NA) (em 2026-05-01) [7]
- **Resolução:** 13 nm (EUV padrão); 8 nm (High-NA EUV) [3]
- **Parcela usada para chips de IA da Nvidia (estimativa do Epoch AI):** 5,8-8,9% da capacidade mundial de EUV em 2026 (em 2026-12-22) [1]

## Dados básicos

- **Comprimento de onda:** 13,5 nm [2]
- **Fonte de luz:** Plasma a laser em gotículas de estanho (50.000 vezes por segundo) [2]
- **Óptica:** Caminho no vácuo, espelhos multicamadas, retículo refletivo [3]
- **EUV padrão (NXE):** 0,33 NA, resolução de 13 nm [3]
- **High-NA EUV (EXE):** 0,55 NA, resolução de 8 nm [3]
- **Fabricante:** ASML (a única) [1]
- **Remessas em 2025:** 48 máquinas EUV (Tom's Hardware) [7]
- **Preços divulgados:** Cerca de US$ 180 milhões (NXE:3800E); cerca de US$ 380 milhões (EXE:5200B) (em 2026-05-01) [7]

## Como a litografia ultravioleta extrema cria luz e imprime circuitos

Para gerar luz de 13,5 nm, a litografia EUV comercial dispara gotículas de estanho fundido com cerca de 25 micrômetros de largura a 70 metros por segundo, de acordo com a [ASML](https://mimirwiki.com/pt/wiki/asml).[2] Um primeiro pulso de laser, mais fraco, achata cada gotícula, e um segundo pulso, mais forte, a vaporiza em um plasma que emite luz ultravioleta extrema; isso ocorre 50.000 vezes por segundo.[2]

Como o ar absorve a luz de 13,5 nm, todo o caminho óptico fica dentro do vácuo.[3] Em vez de lentes de vidro, os sistemas EUV refletem a luz em espelhos multicamadas para reduzir em quatro vezes o padrão do circuito a partir de um retículo refletivo (a máscara-mestre do padrão) sobre o wafer de silício.[3] Os fabricantes de chips não imprimem todas as camadas com EUV: apenas as camadas mais complexas usam EUV, enquanto as camadas mais simples ainda utilizam equipamentos mais antigos de ultravioleta profundo (DUV).[3]

## Comparação entre DUV, EUV e High-NA EUV

Um comprimento de onda mais curto permite linhas mais finas. As máquinas mais antigas de ultravioleta profundo (DUV) com laser de fluoreto de argônio usam luz de 193 nm, e a luz EUV é mais de 14 vezes mais curta.[2] A abertura numérica (NA) descreve quanta luz o sistema óptico consegue captar, e uma NA maior também permite linhas mais finas.[3][6]

| Método | Comprimento de onda | NA | Menor estrutura | Máquina de exemplo |
| --- | --- | --- | --- | --- |
| DUV (fluoreto de argônio) | 193 nm [2] | 1,35 (imersão NXT:2100i) [7] | 38 nm (ASML) [2] | TWINSCAN NXT:2100i [7] |
| EUV (baixa NA) | 13,5 nm [2] | 0,33 [3] | 13 nm [3] | NXE:3800E [7] |
| High-NA EUV | 13,5 nm [2] | 0,55 [3] | 8 nm [3] | EXE:5200B [7] |

A tecnologia High-NA EUV traz novas dificuldades, segundo a *Semiconductor Engineering*. A imagem permanece nítida em uma faixa menor de alturas, e a área impressa em um único disparo é menor em uma direção, de modo que projetos grandes podem precisar ser unidos a partir de dois disparos (costura óptica, ou stitching).[6]

## História da litografia EUV do laboratório à fábrica

De acordo com o relato histórico da ASML, o pesquisador japonês Hiroo Kinoshita projetou as primeiras imagens EUV em meados da década de 1980 e apresentou o resultado em uma conferência em 1986.[4] A ASML começou a desenvolver sistemas EUV em 1997 e enviou suas primeiras máquinas protótipo para o centro de pesquisa imec, na Bélgica, e para a Universidade Estadual de Nova York em Albany (State University of New York at Albany) em 2006.[4]

Em 2010, a ASML enviou seu primeiro equipamento de pré-produção, o `NXE:3100`, para um laboratório de pesquisa da Samsung. Levaram mais nove anos até que os clientes lançassem produtos fabricados com EUV.[4] A ASML afirma ter investido mais de 6 bilhões de euros ao longo de 17 anos para levar a EUV à produção industrial.[3]

## Fabricante de máquinas EUV, preços, usuários e regras de exportação para a China

A ASML, dos Países Baixos, é a única empresa que fabrica máquinas EUV.[1][7] De acordo com o *Tom's Hardware* (1 de maio de 2026), a ASML enviou 48 sistemas EUV em 2025, com preços de aproximadamente US$ 180 milhões para um `NXE:3800E` e cerca de US$ 380 milhões para um `EXE:5200B` High-NA.[7] A TrendForce informou em 17 de julho de 2025 que a ASML confirmou sua primeira remessa do sistema High-NA `EXE:5200`, supostamente vinculada aos preparativos do processo `14A` da Intel.[9]

- **Intel:** Planeja usar High-NA EUV em seu processo `14A`, visando a produção de risco (risk production) em 2027 (*Tom's Hardware*).[7]
- **SK hynix:** Instalou um sistema comercial High-NA em sua fábrica (fab) M16 em Icheon, Coreia do Sul, em setembro de 2025 (*Tom's Hardware*).[7]
- **[Samsung Electronics](https://mimirwiki.com/pt/wiki/samsung-foundry):** Recebeu seu primeiro `EXE:5200B` em outubro de 2025 (*Tom's Hardware*).[7]
- **TSMC:** Afirmou que não usará High-NA EUV em seus nós `A16` ou `A14` (*Tom's Hardware*).[7]
- **imec:** Anunciou a chegada de um sistema ASML `EXE:5200` High-NA em 18 de março de 2026.[5]

Máquinas EUV nunca foram vendidas para a China. As vendas estão bloqueadas desde 2019 sob pressão dos EUA, embora clientes chineses tivessem feito encomendas, informou o *Tom's Hardware*.[7] A Lei de Modernização de Controles de Exportação ([Export Controls Modernization Act](https://mimirwiki.com/pt/wiki/export-controls-modernization-act)) dos EUA, aprovada pelo Congresso em dezembro de 2026, também poderá afetar máquinas menos avançadas e serviços de manutenção caso se torne lei, segundo a BBC News.[8]

## Capacidade estimada de EUV utilizada por chips de IA da Nvidia

Em 22 de dezembro de 2026, o grupo de pesquisa Epoch AI publicou uma estimativa baseada em modelos sobre quanto da capacidade global de impressão de wafers por EUV é usada para fabricar chips de IA da [Nvidia](https://mimirwiki.com/pt/wiki/nvidia).[1] Uma exposição significa a passagem de um wafer de silício por uma máquina EUV uma única vez para imprimir uma camada de circuito.[1]

| Ano | Parcela da capacidade mundial de EUV (faixa estimada) | Exposições (estimativa) |
| --- | --- | --- |
| 2023 | 0,6-1,2% [1] | 0,73 milhão [1] |
| 2025 | 4,1-6,6% [1] | 7,4 milhões [1] |
| 2026 | 5,8-8,9% [1] | 12,6 milhões [1] |

Cerca de 60% do crescimento veio da [memória de alta largura de banda (HBM)](https://mimirwiki.com/pt/wiki/hbm4e) acoplada aos chips, de acordo com o Epoch AI.[1] Em 2026, as exposições para os chips da Nvidia cresceram estimados 72%, enquanto a capacidade mundial de EUV cresceu de 24% a 25%.[1] As estimativas assumem que os chips são impressos dois trimestres antes de serem vendidos, de modo que os números a partir do segundo trimestre de 2026 baseiam-se parcialmente em previsões de vendas.[1] A Nvidia e seus fornecedores divulgam poucos dos números por trás dessas estimativas.[1]

## Perguntas frequentes

### O que é litografia ultravioleta extrema (EUV)?

A litografia ultravioleta extrema (EUV) é um processo de fabricação de chips que imprime circuitos em wafers de silício com luz de 13,5 nanômetros. Os fabricantes de chips a utilizam para as camadas mais complexas de chips avançados e usam máquinas mais antigas de ultravioleta profundo (DUV) para o restante. [2][3]

### Quem fabrica máquinas de litografia EUV?

A ASML, dos Países Baixos, é a única empresa que fabrica máquinas EUV. Ela enviou 48 unidades em 2025, segundo o Tom's Hardware. [1][7]

### Quanto custa uma máquina EUV?

Uma máquina EUV custa cerca de US$ 180 milhões (modelo NXE:3800E da ASML), e o modelo High-NA mais recente, EXE:5200B, custa cerca de US$ 380 milhões, de acordo com o Tom's Hardware em maio de 2026. [7]

### Qual é a diferença entre a High-NA EUV e a EUV padrão?

A High-NA EUV usa a mesma luz de 13,5 nm, mas capta uma quantidade maior dela: a abertura numérica (NA) sobe de 0,33 para 0,55. Isso permite imprimir estruturas de 8 nm, em comparação com 13 nm na EUV padrão. Em contrapartida, a área impressa em um único disparo é menor em uma direção. [3][6]

### A China pode comprar máquinas de litografia EUV?

Não. Máquinas EUV nunca foram vendidas para a China, e as vendas estão bloqueadas desde 2019 sob pressão dos EUA, de acordo com o Tom's Hardware. A Lei de Modernização de Controles de Exportação dos EUA (Export Controls Modernization Act), aprovada pelo Congresso em dezembro de 2026, também poderá afetar máquinas menos avançadas e a manutenção caso se torne lei. [7][8]

### Quanto da capacidade mundial de EUV os chips de IA da Nvidia utilizam?

A fabricação dos chips de IA da Nvidia consumiu uma parcela estimada de 5,8% a 8,9% da capacidade mundial de EUV em 2026, acima dos 0,6% a 1,2% registrados em 2023, segundo o Epoch AI. Cerca de 60% desse crescimento veio da memória de alta largura de banda acoplada aos chips. [1]

## Frases citáveis

- A litografia ultravioleta extrema (EUV) imprime circuitos de chips usando luz de 13,5 nm, um comprimento de onda mais de 14 vezes menor que os 193 nm do DUV de fluoreto de argônio. [2]
- De acordo com a ASML, a luz EUV é gerada 50.000 vezes por segundo ao atingir gotículas de estanho fundido (com cerca de 25 micrômetros de largura, viajando a 70 m/s) com dois pulsos de laser no vácuo. [2][3]
- A ASML produz duas categorias de EUV: sistemas NXE de 0,33 NA (resolução de 13 nm) e sistemas EXE High-NA de 0,55 NA (resolução de 8 nm). [3]
- A ASML iniciou seu programa de EUV em 1997, enviou seus primeiros protótipos em 2006 e entregou a máquina de pré-produção NXE:3100 à Samsung em 2010. [4]
- A ASML é a única fabricante de máquinas EUV; ela enviou 48 unidades em 2025, com custo aproximado de US$ 180 milhões (NXE:3800E) ou US$ 380 milhões (High-NA EXE:5200B), segundo o Tom's Hardware. [1][7]
- A Intel planeja usar High-NA EUV em seu processo 14A, a SK hynix e a Samsung Electronics receberam máquinas High-NA em 2025, e a TSMC afirmou que não usará High-NA em seus processos A16 e A14. [7]
- O Epoch AI estima que a fabricação dos chips de IA da Nvidia consumiu de 5,8% a 8,9% da capacidade mundial de EUV em 2026, em comparação com 0,6% a 1,2% em 2023. [1]
- Máquinas EUV nunca foram vendidas para a China; as vendas estão bloqueadas desde 2019 sob pressão dos EUA, de acordo com o Tom's Hardware. [7]

## Linha do tempo

- 1986: Hiroo Kinoshita apresenta as primeiras imagens EUV projetadas em uma conferência. [4]
- 1997: A ASML inicia o desenvolvimento comercial da litografia EUV. [4]
- 2006: A ASML envia suas primeiras máquinas protótipo de EUV para o imec, na Bélgica, e para a Universidade Estadual de Nova York em Albany. [4]
- 2010: A ASML envia seu primeiro equipamento EUV de pré-produção, o NXE:3100, para um laboratório de pesquisa da Samsung. [4]
- 2025-07-17: A TrendForce informa que a ASML confirmou sua primeira remessa do sistema High-NA EUV EXE:5200, supostamente vinculada aos preparativos do processo 14A da Intel. [9]
- 2025-09: A SK hynix instala um sistema comercial High-NA EUV em sua fábrica M16 em Icheon (Tom's Hardware). [7]
- 2025-10: A Samsung Electronics recebe seu primeiro sistema High-NA EUV EXE:5200B (Tom's Hardware). [7]
- 2026-03-18: O imec anuncia a chegada de um sistema High-NA EUV ASML EXE:5200. [5]
- 2026-12-22: O Epoch AI estima que a fabricação dos chips de IA da Nvidia consumiu de 5,8% a 8,9% da capacidade mundial de EUV em 2026. [1]

## Fontes

1. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. publicado 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (verificado 2026-12-28; tier 2: academic or news)
2. Light & lasers - Lithography principles. ASML. https://www.asml.com/en/technology/lithography-principles/light-and-lasers (verificado 2026-12-28; tier 3: official site)
3. EUV lithography systems - Products. ASML. https://www.asml.com/en/products/euv-lithography-systems (verificado 2026-12-28; tier 3: official site)
4. Making EUV: from lab to fab. ASML. publicado 2022-03-30. https://www.asml.com/en/company/stories/2022/making-euv-lab-to-fab (verificado 2026-12-28; tier 3: official site)
5. Imec receives the world's most advanced High NA EUV system. imec. publicado 2026-03-18. https://www.imec-int.com/en/press/imec-receives-worlds-most-advanced-high-na-euv-system (verificado 2026-12-28; tier 3: official site)
6. EUV: Extreme Ultraviolet Lithography. Semiconductor Engineering. https://semiengineering.com/knowledge_centers/manufacturing/lithography/euv/ (verificado 2026-12-28; tier 2: academic or news)
7. ASML's roadmap for chipmaking lithography tools examined - from DUV to Low-NA, High-NA, Hyper-NA, and beyond. Tom's Hardware. publicado 2026-05-01. https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na (verificado 2026-12-28; tier 2: academic or news)
8. China warns of global economic chaos over US chip law. BBC News. publicado 2026-12-25. https://www.bbc.co.uk/news/articles/c9x22ny8pjpno (verificado 2026-12-28; tier 2: academic or news)
9. [News] ASML Confirms First High-NA EUV EXE:5200 Shipment, Reportedly Prepping for Intel's 14A in 2027. TrendForce. publicado 2025-07-17. https://www.trendforce.com/news/2025/07/17/news-asml-confirms-first-high-na-euv-exe5200-shipment-reportedly-prepping-for-intels-14a-in-2027/ (verificado 2026-12-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Litografia ultravioleta extrema (EUV)." Versão 1900447f, 2026-12-28. https://mimirwiki.com/pt/wiki/euv-lithography
---

Canonical page: [https://mimirwiki.com/pt/wiki/euv-lithography](https://mimirwiki.com/pt/wiki/euv-lithography)
