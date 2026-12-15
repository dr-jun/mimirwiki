---
title: "DRAM 3D vertical"
subtitle: "Arquitetura DRAM de próxima geração que empilha células de memória verticalmente em várias camadas dentro de um único chip de silício"
canonical_url: https://mimirwiki.com/pt/wiki/vertical-3d-dram
language: pt
page_class: concept
revision_sha256: aa74e6dd44a0524f477a6deddc94318b096b98b57b04e43dca3929f1b698701b
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/vertical-3d-dram.md
  txt: https://mimirwiki.com/pt/wiki/vertical-3d-dram.txt
  json: https://mimirwiki.com/pt/wiki/vertical-3d-dram.json
  jsonld: https://mimirwiki.com/pt/wiki/vertical-3d-dram.jsonld
translations:
  en: https://mimirwiki.com/wiki/vertical-3d-dram
  ko: https://mimirwiki.com/ko/wiki/vertical-3d-dram
  ja: https://mimirwiki.com/ja/wiki/vertical-3d-dram
  zh: https://mimirwiki.com/zh/wiki/vertical-3d-dram
  es: https://mimirwiki.com/es/wiki/vertical-3d-dram
  de: https://mimirwiki.com/de/wiki/vertical-3d-dram
  fr: https://mimirwiki.com/fr/wiki/vertical-3d-dram
  ru: https://mimirwiki.com/ru/wiki/vertical-3d-dram
  it: https://mimirwiki.com/it/wiki/vertical-3d-dram
  hi: https://mimirwiki.com/hi/wiki/vertical-3d-dram
  ar: https://mimirwiki.com/ar/wiki/vertical-3d-dram
---

> Canonical page: [https://mimirwiki.com/pt/wiki/vertical-3d-dram](https://mimirwiki.com/pt/wiki/vertical-3d-dram)

# DRAM 3D vertical

> Na 72ª edição do IEEE International Electron Devices Meeting (IEDM 2026), em São Francisco, a Samsung Electronics programou para 15 de dezembro de 2026, na Sessão 11, uma apresentação revelando um protótipo de DRAM 3D empilhada verticalmente de 16 camadas. Na mesma sessão sobre DRAM de próxima geração, a SK hynix apresentou um protótipo separado de DRAM 4F2 sem capacitor, destacando caminhos arquitetônicos concorrentes para superar os limites do escalonamento planar da DRAM em memória para IA.

A DRAM 3D vertical (Vertical 3D DRAM) é uma arquitetura de memória dinâmica de acesso aleatório (DRAM) que empilha células de memória verticalmente em múltiplas camadas diretamente sobre um wafer de silício durante a fabricação front-end para aumentar a capacidade por unidade de área à medida que o escalonamento planar abaixo de 10 nm se aproxima dos limites físicos. Ela difere da High Bandwidth Memory (HBM), que empilha dies DRAM separados e já concluídos durante o encapsulamento.

**Também conhecido como:** Vertical 3D DRAM, 3D DRAM, DRAM 3D empilhada verticalmente

## Fatos principais

- **Conceito central:** Empilhamento vertical de células de memória DRAM no wafer [3]
- **Diferença em relação à HBM:** Empilhamento de células no wafer vs. empilhamento de dies no encapsulamento [3]
- **Marco do IEDM 2026:** Artigo da Samsung sobre DRAM 3D de 16 camadas (15 de dez. de 2026) (em 2026-12-15) [1]
- **Abordagem concorrente:** DRAM 4F2 sem capacitor da SK hynix (mesma sessão) (em 2026-12-15) [3]
- **Estágio de maturidade:** Protótipo de pesquisa (não produção em massa) (em 2026-12-15) [3]

## Dados básicos

- **Conceito:** DRAM 3D vertical (Vertical 3D DRAM) [3]
- **Domínio:** Arquitetura de memória semicondutora [1]
- **Etapa de fabricação:** Empilhamento de células em wafer front-end (dentro de um die) [3]
- **Conferência principal:** 72º IEEE IEDM 2026 (São Francisco, 12 a 16 de dez.) [1]
- **Divulgação da Samsung:** DRAM 3D empilhada verticalmente de 16 camadas (Sessão 11) [1]
- **Contraste com HBM:** HBM empilha dies concluídos separados no encapsulamento [3]
- **Status comercial:** Estágio de P&D / protótipo (produção em massa a definir) [3]

## Empilhamento de células na Vertical 3D DRAM versus empilhamento de dies na HBM

A DRAM planar convencional reduz transistores e capacitores em uma única camada plana, uma abordagem que enfrenta limites físicos abaixo de 10 nanômetros à medida que cargas de trabalho de IA intensificam os gargalos de memória (com pesquisadores da NVIDIA observando em um resumo do IEDM 2026 que cerca de 91% da energia durante a decodificação de LLMs vai para a movimentação de dados em vez de computação).[3][4]

A DRAM 3D vertical enfrenta os limites de densidade empilhando células de memória verticalmente em múltiplos níveis dentro de um único chip durante a fabricação do wafer, em vez de apenas reduzir dimensões planares.[2][3] Isso é estruturalmente distinto da High Bandwidth Memory (HBM), que empilha vários chips DRAM concluídos uns sobre os outros na etapa back-end de encapsulamento; dies de Vertical 3D DRAM poderiam potencialmente ser combinados posteriormente com o empilhamento HBM para expandir a capacidade por pacote.[3]

## DRAM 3D de 16 camadas da Samsung no IEDM 2026 e caminhos concorrentes

Na Sessão 11 do 72º IEEE International Electron Devices Meeting (IEDM 2026, de 12 a 16 de dezembro em São Francisco), a Samsung Electronics apresentou em 15 de dezembro de 2026 um protótipo de DRAM 3D empilhada verticalmente de 16 camadas.[1][2][3] No mesmo programa, a SK hynix apresentou um projeto separado de próxima geração e proferiu uma palestra plenária no IEDM 2026 enfatizando plataformas integradas de memória para IA.[3][6]

| Arquitetura (Contexto IEDM 2026) | Abordagem estrutural | Status relatado / Distinção | Fonte |
| --- | --- | --- | --- |
| Vertical 3D DRAM da Samsung | Empilha células de memória verticalmente em 16 camadas dentro de um único die na fabricação de wafer | Divulgação de pesquisa na Sessão 11 em 15 de dez. de 2026 | [1][2][3] |
| DRAM 4F2 sem capacitor da SK hynix | Remove o capacitor da célula 1T1C, armazenando carga no corpo do transistor (célula ~1/3 menor vs. 6F2, retenção de 170 s a 85 C) | Protótipo de pesquisa separado na Sessão 11 | [3] |
| Trabalhos em circuitos periféricos e plataforma | Samsung e SK hynix também pesquisam inovações em circuitos periféricos e plataformas integradas de memória para IA | P&D complementar ao lado do escalonamento de células | [5][6] |

## Distinção entre protótipos de pesquisa do IEDM e DRAM comercial

Artigos sobre dispositivos semicondutores apresentados no IEEE IEDM demonstram estruturas experimentais de células e viabilidade de fabricação, em vez de produtos de memória comerciais prontos para envio.[1][3][4] A cobertura do setor observou que, embora a Vertical 3D DRAM e a DRAM 4F2 sem capacitor sinalizem uma mudança estrutural para além da redução puramente planar, a adoção comercial depende de custo de fabricação, complexidade de processo e rendimentos de wafer.[3][5]

## Escopo da cobertura sobre Vertical 3D DRAM e itens não verificados

Este artigo reflete o programa técnico do IEEE IEDM 2026, o comunicado da palestra plenária da SK hynix no IEDM e reportagens da imprensa coreana especializada em semicondutores de 14 e 15 de dezembro de 2026.[1][2][3][4][5][6]

Até 15 de dezembro de 2026, não foram estabelecidos os rendimentos de fabricação, a durabilidade e a retenção de células em longo prazo sob condições comerciais de operação, os cronogramas de produção em massa nem os benchmarks de largura de banda ou consumo de energia do produto final para a Vertical 3D DRAM.[2][3]

## Perguntas frequentes

### Como a Vertical 3D DRAM difere da High Bandwidth Memory (HBM)?

A HBM empilha vários chips DRAM concluídos durante o encapsulamento, enquanto a Vertical 3D DRAM empilha células de memória verticalmente em várias camadas dentro de um único chip durante a fabricação do wafer. [3]

### O que a Samsung Electronics apresentou no IEDM 2026 em 15 de dezembro de 2026?

De acordo com o programa técnico do IEEE IEDM 2026 e a cobertura da imprensa coreana, a Samsung Electronics revelou na Sessão 11 um protótipo de pesquisa de DRAM 3D empilhada verticalmente de 16 camadas. [1][2][3]

### Como o artigo sobre DRAM da SK hynix no IEDM 2026 difere da 3D DRAM da Samsung?

Em vez de empilhamento vertical de células de 16 camadas, a SK hynix apresentou um protótipo separado de DRAM 4F2 sem capacitor que remove o capacitor tradicional e armazena dados no corpo do transistor para reduzir a área da célula em cerca de um terço em comparação com a 6F2. [3]

### A Vertical 3D DRAM de 16 camadas está pronta para produção comercial em massa?

Não. A divulgação no IEDM 2026 trata de um protótipo de pesquisa; o rendimento de fabricação, a durabilidade em longo prazo, o cronograma de produção em massa e o desempenho do produto comercial permanecem não confirmados. [2][3]

## Frases citáveis

- A Vertical 3D DRAM empilha células de memória verticalmente em várias camadas dentro de um único chip durante a fabricação do wafer, distinta do empilhamento de dies separados em nível de encapsulamento da HBM. [2][3]
- Em 15 de dezembro de 2026, no IEEE IEDM 2026 (Sessão 11), a Samsung Electronics apresentou um protótipo de pesquisa de DRAM 3D empilhada verticalmente de 16 camadas. [1][2][3]
- Na mesma sessão do IEDM 2026, a SK hynix apresentou um protótipo separado de DRAM 4F2 sem capacitor atingindo 170 segundos de retenção de dados a 85 C com área de célula cerca de um terço menor que a 6F2. [3]
- Tanto a DRAM 3D de 16 camadas da Samsung quanto a DRAM 4F2 sem capacitor da SK hynix são protótipos de pesquisa cujos rendimentos e cronogramas de produção em massa ainda não estão confirmados. [2][3]

## Linha do tempo

- 2026-12-12: Começa em São Francisco o 72º IEEE International Electron Devices Meeting (IEDM 2026), estendendo-se até 16 de dezembro com cerca de 280 artigos. [1][3][4]
- 2026-12-15: A Samsung Electronics apresenta seu protótipo de DRAM 3D empilhada verticalmente de 16 camadas na Sessão 11 do IEDM 2026 ao lado do artigo da SK hynix sobre DRAM 4F2 sem capacitor. [1][2][3]

## Fontes

1. IEDM 2026 Technical Program. IEEE International Electron Devices Meeting. publicado 2026-11-30. https://ieee-iedm.org/wp-content/uploads/2026/11/2026_IEDM_Program_v3.pdf (verificado 2026-12-15; tier 2: academic or news)
2. 평면에서 수직으로 … 삼성 '3D D램' 기술 공개. Maeil Business Newspaper. publicado 2026-12-15. https://www.mk.co.kr/news/business/12234871 (verificado 2026-12-15; tier 2: academic or news)
3. 삼성 '수직 적층' vs SK '무(無)커패시터'…IEDM 2026서 미래 D램 표준 진검승부. Electronic Times. publicado 2026-12-14. https://www.etnews.com/20261214000360 (verificado 2026-12-15; tier 2: academic or news)
4. IEDM 2026 개막: 소자가 아니라 시스템이 첫날의 메시지였다. VLSI.kr. publicado 2026-12-14. https://www.vlsi.kr/ko/iedm-2026-opening-flash-ko/ (verificado 2026-12-15; tier 2: academic or news)
5. “D램 미세화 한계 넘자”…삼성·SK, ‘주변회로’서 AI 메모리 해법 찾는다. Herald Business. publicado 2026-12-15. https://mbiz.heraldcorp.com/article/10970311 (verificado 2026-12-15; tier 2: academic or news)
6. 'Memory performance is AI performance': SK hynix presents vision for integrated AI memory platform in IEDM 2026 plenary keynote. SK hynix Newsroom. https://news.skhynix.com/en/keynote-speech-in-iedm-2026/ (verificado 2026-12-15; tier 3: official site)

## Citar esta página

Mimirwiki. "DRAM 3D vertical." Versão aa74e6dd, 2026-12-15. https://mimirwiki.com/pt/wiki/vertical-3d-dram
---

Canonical page: [https://mimirwiki.com/pt/wiki/vertical-3d-dram](https://mimirwiki.com/pt/wiki/vertical-3d-dram)
