---
title: "Qwen-Image-3.5"
subtitle: "Modelo de IA da Alibaba para criar e editar imagens: preço e limites"
canonical_url: https://mimirwiki.com/pt/wiki/qwen-image-3-5
language: pt
page_class: entity
revision_sha256: 0d03e1084a03978ca0d0e977b2e5a54aadd81ee7da9ffb067cdb3c73886be8a6
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/qwen-image-3-5.md
  txt: https://mimirwiki.com/pt/wiki/qwen-image-3-5.txt
  json: https://mimirwiki.com/pt/wiki/qwen-image-3-5.json
  jsonld: https://mimirwiki.com/pt/wiki/qwen-image-3-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen-image-3-5
  ko: https://mimirwiki.com/ko/wiki/qwen-image-3-5
  ja: https://mimirwiki.com/ja/wiki/qwen-image-3-5
  zh: https://mimirwiki.com/zh/wiki/qwen-image-3-5
  es: https://mimirwiki.com/es/wiki/qwen-image-3-5
  de: https://mimirwiki.com/de/wiki/qwen-image-3-5
  fr: https://mimirwiki.com/fr/wiki/qwen-image-3-5
  ru: https://mimirwiki.com/ru/wiki/qwen-image-3-5
  it: https://mimirwiki.com/it/wiki/qwen-image-3-5
  hi: https://mimirwiki.com/hi/wiki/qwen-image-3-5
  ar: https://mimirwiki.com/ar/wiki/qwen-image-3-5
---

> Canonical page: [https://mimirwiki.com/pt/wiki/qwen-image-3-5](https://mimirwiki.com/pt/wiki/qwen-image-3-5)

# Qwen-Image-3.5

> O Qwen-Image-3.5 é um modelo de IA de geração e edição de imagens lançado pela Alibaba em 30 de dezembro de 2026, com preço no nível Internacional de Singapura da Alibaba Cloud de US$ 0,012 por imagem gerada em 1K e US$ 0,008 por foto de entrada. Os usuários podem combinar até 10 fotos em uma solicitação e gerar fundos transparentes. A Alibaba afirma que as regiões não editadas permanecem inalteradas ao longo de mais de 100 edições, o que ainda não possui verificação independente. A Alibaba não liberou os pesos do modelo, portanto os usuários não podem instalá-lo localmente.

O Qwen-Image-3.5 é um modelo de IA lançado pela Alibaba em 30 de dezembro de 2026 para criar e editar imagens. Os usuários descrevem uma cena em texto para criar uma nova imagem ou enviam fotos existentes com instruções escritas para modificá-las. A Alibaba Cloud oferece o Qwen-Image-3.5 como uma API hospedada, em vez de um arquivo para download.

**Também conhecido como:** Qwen Image 3.5, qwen-image-3.5

## Fatos principais

- **Data de lançamento:** 30 de dezembro de 2026 [1]
- **Desenvolvedor:** Alibaba (Alibaba Cloud Model Studio) [1]
- **Preço Internacional de Singapura:** US$ 0,008 entrada, US$ 0,012 por saída 1K, US$ 0,024 por saída 2K (em 2026-12-30) [1]
- **Máximo de entradas de referência:** Até 10 imagens de entrada por solicitação (em 2026-12-30) [1]
- **Pesos abertos:** Apenas API fechada; pesos não divulgados publicamente (em 2026-12-31) [5]
- **Classificação de edição no lançamento:** 5º na Artificial Analysis (Elo 1.197); empatado em 3º na Arena (1.481) (em 2026-12-30) [6]

## Dados básicos

- **Desenvolvedor:** Alibaba (equipe Qwen) [5]
- **Plataforma de serviço:** Alibaba Cloud Model Studio [1]
- **Data de lançamento:** 30 de dezembro de 2026 [1]
- **ID do modelo:** qwen-image-3.5 [1]
- **Distribuição:** Apenas API hospedada (pesos não divulgados) (em 2026-12-31) [5]
- **Preço de entrada (Singapura Internacional):** US$ 0,008 por imagem de entrada (em 2026-12-30) [1]
- **Preço de saída (Singapura Internacional):** US$ 0,012 (1K) / US$ 0,024 (2K) por imagem (em 2026-12-30) [1]
- **Preço de saída (Global e Pequim):** US$ 0,011307 (1K) / US$ 0,022613 (2K) por imagem (em 2026-12-30) [1]
- **Nível máximo de saída:** 2K (cerca de 2.048 pixels) (em 2026-12-30) [2]
- **Imagens de referência por chamada:** 1 a 10 imagens (em 2026-12-30) [2]
- **Fundo transparente:** Compatível via force_rgba (mutuamente exclusivo com consistent_edit) (em 2026-12-30) [2]
- **Comando negativo (negative prompt):** Não suportado (em 2026-12-30) [1]
- **Limites de taxa:** 60 solicitações por minuto; 10 tarefas assíncronas simultâneas (em 2026-12-30) [1]
- **Retenção da URL de saída:** 24 horas (em 2026-12-30) [2]

## O que é o Qwen-Image-3.5

O Qwen-Image-3.5 é um modelo de IA unificado de geração e edição de imagens lançado pela Alibaba em 30 de dezembro de 2026.[1] Os usuários fornecem descrições escritas para gerar uma nova imagem ou enviam fotos existentes com instruções em texto para editá-las.[1][2]

A Alibaba adicionou o Qwen-Image-3.5 à lista de modelos recém-lançados do Alibaba Cloud Model Studio em 30 de dezembro de 2026.[3] Os desenvolvedores acionam o modelo por meio de uma API, que é uma forma de outros softwares enviarem solicitações a um modelo hospedado.[2] A resolução de saída está disponível nos níveis 1K (cerca de 1.024 pixels por lado) e 2K (cerca de 2.048 pixels por lado).[1][2]

## Preços da API do Qwen-Image-3.5 e exemplos de custo

Em 30 de dezembro de 2026, o Alibaba Cloud Model Studio cobra separadamente por cada foto de entrada e cada imagem de saída gerada.[1] A tabela abaixo lista as tarifas oficiais por imagem de acordo com o escopo de implantação.[1]

| Escopo | Foto de entrada (por imagem) | Saída 1K (por imagem) | Saída 2K (por imagem) |
| --- | --- | --- | --- |
| Singapura, Internacional | US$ 0,008 | US$ 0,012 | US$ 0,024 |
| Global (Singapura, Virgínia, Hong Kong, Frankfurt, Tóquio) | US$ 0,007067 | US$ 0,011307 | US$ 0,022613 |
| China (Pequim) | US$ 0,007067 | US$ 0,011307 | US$ 0,022613 |

Como cada rodada de edição envia uma imagem de entrada de volta ao modelo, edições repetidas cobram a taxa de entrada a cada turno.[2][6] A tabela abaixo mostra totais de exemplo calculados pelo OrcaRouter usando as tarifas de Singapura Internacional em 30 de dezembro de 2026.[6]

| Tarefa | Custo estimado |
| --- | --- |
| Gerar uma imagem 1K a partir de texto | US$ 0,012 |
| Editar uma foto para uma saída 1K | US$ 0,020 |
| Combinar 10 fotos em uma saída 2K | US$ 0,104 |
| Editar uma foto 100 vezes em sequência (1K) | Cerca de US$ 2,00 |

Plataformas de terceiros também oferecem o Qwen-Image-3.5 com tarifas próprias.[5] O Venice.ai cobra a partir de US$ 0,02 por uma imagem de saída 1K e US$ 0,03 por uma imagem 2K, adicionando US$ 0,01 por foto de entrada nas edições.[5]

## O que o Qwen-Image-3.5 pode fazer

A documentação da Alibaba Cloud lista cinco recursos principais do Qwen-Image-3.5 na criação e edição de imagens.[1][2]

- **Fusão de múltiplas imagens:** Os usuários podem enviar de 1 a 10 fotos de referência em uma única solicitação para combinar pessoas, produtos, planos de fundo e estilos.[1][2]
- **Controles de edição direcionada:** Os usuários podem especificar as áreas editadas por meio de seleção de região, máscaras e marcações com pincel.[1]
- **Fundos transparentes:** Ativar `force_rgba` produz fundos transparentes, ou seja, planos de fundo vazios para que produtos, logotipos ou ícones se encaixem de forma limpa sobre outros elementos gráficos.[1][2]
- **Edição iterativa:** Ativar `consistent_edit` alterna o modelo para a edição iterativa, voltada para alterar a mesma imagem várias vezes seguidas.[2]
- **Texto multilíngue na imagem:** O modelo renderiza textos dentro das imagens em dezenas de idiomas.[1]

A cobertura de lançamento divulgada pelo OrcaRouter citou dez idiomas para texto dentro da imagem: chinês, inglês, japonês, coreano, espanhol, português, alemão, francês, árabe e hindi.[6] A Alibaba afirma que o Qwen-Image-3.5 preserva a consistência em nível de pixel ao longo de mais de 100 rodadas de edições sequenciais, embora nenhuma verificação independente tenha sido publicada até o momento.[1][6]

Tanto `force_rgba` quanto `consistent_edit` vêm desativados por padrão, e os usuários não podem habilitar ambas as opções na mesma solicitação.[2] As URLs das imagens geradas permanecem ativas por 24 horas, portanto os usuários devem baixar os arquivos rapidamente.[2] As marcas d'água visíveis ficam desativadas por padrão.[2]

## Limites do Qwen-Image-3.5 e como acessá-lo

O Qwen-Image-3.5 apresenta diversos limites técnicos e de acesso documentados pela Alibaba Cloud e por avaliadores independentes até 31 de dezembro de 2026.[1][5][6] O maior nível de saída é 2K, de modo que o modelo não produz imagens em 4K.[1][5][6] O Qwen-Image-3.5 também não oferece suporte a comandos negativos (negative prompts), que são instruções separadas informando à IA o que deixar de fora.[1][2]

A Alibaba Cloud define limites de taxa de 60 solicitações por minuto e 10 tarefas assíncronas simultâneas em todas as regiões listadas.[1] O OrcaRouter observou no dia do lançamento que a Alibaba não divulgou a contagem de parâmetros nem um relatório técnico para o Qwen-Image-3.5.[6]

A Alibaba não liberou os pesos do modelo, os arquivos necessários para executar um modelo localmente, de modo que os usuários não podem baixar o Qwen-Image-3.5 em seus próprios computadores.[5][6] Em contraste, a equipe Qwen da Alibaba liberou anteriormente os pesos do Qwen-Image-2.1 no Hugging Face sob a licença Qwen Research License.[4] Atualmente, os usuários acessam o Qwen-Image-3.5 por meio do Alibaba Cloud Model Studio ou de provedores de API de terceiros, como o Venice.ai.[1][3][5]

## Classificações do Qwen-Image-3.5 no dia do lançamento

Painéis independentes de votação às cegas publicaram classificações iniciais para o Qwen-Image-3.5 em 30 de dezembro de 2026, nos quais os votantes comparavam imagens sem identificação lado a lado.[6] O OrcaRouter, um serviço de roteamento de modelos de IA que declarou não comercializar o Qwen-Image-3.5, divulgou os números do dia de lançamento abaixo em 30 de dezembro de 2026.[6]

| Painel de classificação | Categoria | Posição | Pontuação |
| --- | --- | --- | --- |
| Artificial Analysis | Edição de Imagem (Image Editing) | 5º | 1.197 |
| Artificial Analysis | Edição em Nível de Objeto - adicionar, remover, substituir (Object-Level Edit) | 1º | 1.231 |
| Artificial Analysis | Texto para Imagem (Text-to-Image) | 8º | 1.190 |
| Arena | Edição de Imagem Única (Single-Image Edit) | Empatado em 3º | 1.481 |
| Arena | Edição de Múltiplas Imagens (Multi-Image Edit) | 4º | 1.476 |
| Arena | Texto para Imagem (Text-to-Image) | 8º | - |

As pontuações da Artificial Analysis e da Arena utilizam grupos de votantes e escalas diferentes, portanto os leitores não podem comparar suas pontuações numéricas diretamente.[6] Na Artificial Analysis, a posição em edição de imagem no dia do lançamento baseou-se em aproximadamente 6.000 votos, cerca de um terço da contagem de votos de líderes mais antigos, o que significa que as posições podem mudar à medida que mais votos forem registrados.[6]

## Perguntas frequentes

### O que é o Qwen-Image-3.5?

O Qwen-Image-3.5 é um modelo de IA hospedado lançado pela Alibaba em 30 de dezembro de 2026 para gerar imagens a partir de texto e editar fotos existentes. Os usuários podem enviar até 10 fotos de referência em uma solicitação e gerar imagens com fundos transparentes por meio do Alibaba Cloud Model Studio. [1][2]

### Quanto custa o Qwen-Image-3.5 por imagem?

No escopo Internacional de Singapura da Alibaba Cloud em 30 de dezembro de 2026, o Qwen-Image-3.5 custa US$ 0,012 por imagem de saída 1K, US$ 0,024 por imagem de saída 2K e US$ 0,008 por foto de entrada. Editar uma foto para 1K custa US$ 0,020, e os escopos Global ou Pequim cobram US$ 0,007067 por entrada e US$ 0,011307 por saída 1K. [1][6]

### O Qwen-Image-3.5 consegue criar fundos transparentes?

O Qwen-Image-3.5 pode gerar fundos transparentes ao ativar a opção force_rgba para saída RGBA de quatro canais. Os usuários não podem ativar force_rgba e a opção consistent_edit na mesma solicitação de API, e ambas as opções vêm desativadas por padrão. [1][2]

### Posso baixar o Qwen-Image-3.5 e executá-lo no meu próprio computador?

Os usuários não podem baixar o Qwen-Image-3.5 para executá-lo localmente porque a Alibaba não divulgou publicamente os pesos do modelo até 31 de dezembro de 2026. O modelo está disponível apenas por meio de APIs hospedadas, como o Alibaba Cloud Model Studio e o Venice.ai, diferentemente do modelo anterior Qwen-Image-2.1. [4][5][6]

### O Qwen-Image-3.5 mantém o restante da foto inalterado após muitas edições?

A Alibaba afirma que o Qwen-Image-3.5 mantém as áreas intocadas consistentes ao longo de mais de 100 rodadas de edição sequencial ao usar consistent_edit. Esse número é uma declaração da própria Alibaba baseada em demonstrações de lançamento, e nenhum teste comparativo independente de múltiplas rodadas o verificou até 30 de dezembro de 2026. [1][2][6]

### Como o Qwen-Image-3.5 se classifica em relação a outros editores de imagem?

Em 30 de dezembro de 2026, o Qwen-Image-3.5 ficou em 5º lugar em Edição de Imagem (Image Editing) na Artificial Analysis (1.197) e em 1º lugar em Edição em Nível de Objeto (Object-Level Edit, 1.231). Na Arena, o Qwen-Image-3.5 empatou em 3º lugar em Edição de Imagem Única (Single-Image Edit, 1.481). Essas classificações do dia de lançamento contaram com cerca de 6.000 votos na Artificial Analysis e podem mudar conforme mais votos chegarem. [6]

## Frases citáveis

- A Alibaba lançou o Qwen-Image-3.5 em 30 de dezembro de 2026 no Alibaba Cloud Model Studio como uma API unificada de geração e edição de imagens. [1][3]
- No escopo Internacional de Singapura da Alibaba Cloud em 30 de dezembro de 2026, o Qwen-Image-3.5 cobra US$ 0,008 por imagem de entrada, US$ 0,012 por imagem de saída 1K e US$ 0,024 por imagem de saída 2K. [1]
- O Qwen-Image-3.5 aceita de 1 a 10 imagens de referência por solicitação, limita a saída à resolução 2K, não suporta comandos negativos (negative prompts) e restringe as contas a 60 solicitações por minuto. [1][2]
- O Qwen-Image-3.5 suporta saída RGBA transparente via force_rgba e edição sequencial via consistent_edit, mas os dois parâmetros são mutuamente exclusivos e as URLs geradas expiram após 24 horas. [2]
- A Alibaba afirma que o Qwen-Image-3.5 mantém consistência em nível de pixel ao longo de mais de 100 rodadas de edições sequenciais, uma alegação da fabricante sem verificação independente até 30 de dezembro de 2026. [1][6]
- Até 31 de dezembro de 2026, a Alibaba não havia divulgado os pesos do Qwen-Image-3.5, ao passo que os pesos do modelo anterior Qwen-Image-2.1 foram disponibilizados no Hugging Face sob a licença Qwen Research License. [4][5][6]
- Em 30 de dezembro de 2026, o OrcaRouter reportou o Qwen-Image-3.5 em 5º lugar em Edição de Imagem (Image Editing) na Artificial Analysis (1.197), 1º em Edição em Nível de Objeto (Object-Level Edit, 1.231), empatado em 3º em Edição de Imagem Única (Single-Image Edit) na Arena (1.481) e 8º em texto para imagem em ambos os painéis. [6]

## Linha do tempo

- 2026-12-30: A Alibaba lança o Qwen-Image-3.5 no Alibaba Cloud Model Studio e em APIs de terceiros. [1][3][5]

## Fontes

1. qwen-image-3.5. Alibaba Cloud. publicado 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5 (verificado 2026-12-31; tier 3: official site)
2. Qwen-Image image generation and editing text-to-image image-to-image API calling methods. Alibaba Cloud. publicado 2026-12-30. https://www.alibabacloud.com/help/en/model-studio/qwen-image-generation-and-editing-api-reference (verificado 2026-12-31; tier 3: official site)
3. Explore Qwen3, Wan2.6 & Latest Models on Model Studio. Alibaba Cloud. publicado 2026-12-31. https://www.alibabacloud.com/help/en/model-studio/newly-released-models (verificado 2026-12-31; tier 3: official site)
4. Qwen/Qwen-Image-2.1 · Hugging Face. Qwen. https://huggingface.co/Qwen/Qwen-Image-2.1 (verificado 2026-12-31; tier 3: official site)
5. Qwen Image 3.5: Pricing, Specs & Access | Venice. Venice.ai. https://venice.ai/models/qwen-image-3-5 (verificado 2026-12-31; tier 2: academic or news)
6. Qwen-Image-3.5 Lands at #5 in Image Editing on Artificial Analysis. OrcaRouter. publicado 2026-12-30. https://www.orcarouter.ai/blog/qwen-image-3-5-launch-image-editing-rank (verificado 2026-12-31; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Qwen-Image-3.5." Versão 0d03e108, 2026-12-31. https://mimirwiki.com/pt/wiki/qwen-image-3-5
---

Canonical page: [https://mimirwiki.com/pt/wiki/qwen-image-3-5](https://mimirwiki.com/pt/wiki/qwen-image-3-5)
