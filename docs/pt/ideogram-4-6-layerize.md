---
title: "Ideogram 4.6 Layerize"
subtitle: "Modelo e API de decomposição de imagens que divide designs planos em camadas editáveis"
canonical_url: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize
language: pt
page_class: entity
revision_sha256: fdee4848f2095b595c16d63ea5f805d8e51b4c3361148d9c012f438501bdd877
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize.md
  txt: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize.txt
  json: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize.json
  jsonld: https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize.jsonld
translations:
  en: https://mimirwiki.com/wiki/ideogram-4-6-layerize
  ko: https://mimirwiki.com/ko/wiki/ideogram-4-6-layerize
  ja: https://mimirwiki.com/ja/wiki/ideogram-4-6-layerize
  zh: https://mimirwiki.com/zh/wiki/ideogram-4-6-layerize
  es: https://mimirwiki.com/es/wiki/ideogram-4-6-layerize
  de: https://mimirwiki.com/de/wiki/ideogram-4-6-layerize
  fr: https://mimirwiki.com/fr/wiki/ideogram-4-6-layerize
  ru: https://mimirwiki.com/ru/wiki/ideogram-4-6-layerize
  it: https://mimirwiki.com/it/wiki/ideogram-4-6-layerize
  hi: https://mimirwiki.com/hi/wiki/ideogram-4-6-layerize
  ar: https://mimirwiki.com/ar/wiki/ideogram-4-6-layerize
---

> Canonical page: [https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize](https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize)

# Ideogram 4.6 Layerize

> O Ideogram 4.6 Layerize é um modelo e API de decomposição de imagens da Ideogram, lançado em 2026-12-22, que divide uma imagem plana JPEG, PNG ou WebP (até 50 MB) em um fundo preenchido e camadas transparentes de objetos com coordenadas e ordem de empilhamento. A opção `editable_text=true` extrai letras compatíveis como camadas de texto editáveis, embora a saída em SVG do design completo não seja garantida.

Ideogram 4.6 Layerize é um modelo de decomposição de imagens e uma API lançados em 2026-12-22 pela Ideogram, empresa de IA generativa sediada em Toronto. Ele divide uma única imagem rasterizada achatada (JPEG, PNG ou WebP, de até 50 MB) em um plano de fundo reconstruído e camadas separadas e transparentes de objetos em primeiro plano com metadados posicionais. Por padrão, o texto permanece incorporado nas camadas de imagem, enquanto definir `editable_text=true` extrai caracteres reconstruíveis como camadas de texto editáveis. A Ideogram também distribui o modelo por meio de seu aplicativo web e de plataformas de API de terceiros, como a Runware.

**Também conhecido como:** Ideogram Layerize, Ideogram 4.6

## Fatos principais

- **Data de lançamento:** 2026-12-22 [6]
- **Endpoint da API:** POST /v2/design/layerize/ideogram-4-6 [2]
- **Tamanho máximo do arquivo de entrada:** 50 MB (JPEG, PNG ou WebP) [2]
- **Preços da API (tabela api-pricing):** Não listado em /features/api-pricing (até 2026-12-24); a página do modelo informa US$ 0,04 + US$ 0,03 por camada de primeiro plano, limitado a US$ 0,94 (em 2026-12-24) [1]
- **Padrão de texto editável:** false (o texto permanece nas camadas de imagem, a menos que seja ativado) [2]

## Dados básicos

- **Desenvolvedor:** Ideogram, Inc. (Toronto, Canadá) [1]
- **Tipo:** Modelo e API de decomposição de imagens [2]
- **Lançamento:** 2026-12-22 [6]
- **Endpoint da API:** POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6 [2]
- **Formatos e limite de entrada:** JPEG, PNG, WebP (máximo de 50 MB) [2]
- **Endpoint de exportação HTML:** GET /v2/design/html/{layerize_id} [2]
- **Saída em SVG:** svg_url por camada de texto quando disponível; SVG do design completo não garantido [2]
- **Status de preços da API:** Sem linha para o 4.6 Layerize na página api-pricing; a página do modelo lista US$ 0,04/imagem + US$ 0,03/camada de primeiro plano (teto de US$ 0,94) (em 2026-12-24) [4]
- **Disponibilidade em terceiros:** Catálogo de API de modelos da Runware (em 2026-12-24) [5]

## Visão geral do Ideogram 4.6 Layerize e da Ideogram

O Ideogram 4.6 Layerize é um modelo de decomposição de imagens lançado pela Ideogram, Inc. em 2026-12-22 para dividir gráficos planos finalizados em camadas estruturadas sem exigir o arquivo-fonte original em camadas.[1][6] A Ideogram posiciona o modelo para fluxos de trabalho como adaptação de materiais publicitários, tradução de títulos, reorganização de elementos de cartazes e separação de objetos de artes planas.[1] Além da própria aplicação web e API da Ideogram, o modelo figura na documentação de APIs de modelos de terceiros, incluindo a Runware.[1][5]

A Ideogram foi lançada em Toronto em agosto de 2023 por ex-pesquisadores do Google Brain liderados pelo diretor executivo Mohammad Norouzi.[8] Em agosto de 2023, Andreessen Horowitz e Index Ventures lideraram o financiamento semente (seed) da Ideogram, com a participação também da AIX Ventures, Golden Ventures e Two Small Fish Ventures; o escritório de advocacia Osler, Hoskin & Harcourt e o Semiconductor Reports informaram que a rodada semente foi de US$ 22,3 milhões, enquanto a Private Equity International relatou um acordo semente de US$ 16,5 milhões.[7][8][9] Em março de 2024, o Semiconductor Reports informou que a Ideogram fechou uma rodada Série A de US$ 80 milhões liderada pela Andreessen Horowitz ao lado de Index Ventures, Redpoint Ventures, Pear VC e SV Angel.[8]

## Especificação da API e saídas do Ideogram 4.6 Layerize

De acordo com a referência da API v2 da Ideogram, as requisições são enviadas como `multipart/form-data` para `POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6` com um cabeçalho de autenticação `Api-Key`.[2] Os arquivos de origem podem ser fornecidos como imagens JPEG, PNG ou WebP de até 50 MB.[2] Um campo opcional `prompt` instrui o modelo sobre quais objetos ou efeitos separar ou manter agrupados (como manter o rótulo de uma garrafa preso à garrafa ou preservar a sombra de uma bicicleta), e omitir o `prompt` permite que o modelo escolha as camadas automaticamente.[1][2]

A especificação da API documenta os seguintes parâmetros principais e comportamentos de saída:[2]

- **Texto editável (`editable_text`):** Tem como padrão `false`, mantendo todas as letras dentro das camadas de imagem matricial (raster). Definir `editable_text=true` retorna o texto passível de reconstrução como camadas de texto editáveis contendo palavras, detalhes de fonte, layout, cor de preenchimento e coordenadas; letras que não podem ser reconstruídas permanecem dentro de uma camada de imagem.[2]
- **Modos síncrono e assíncrono:** Por padrão, o endpoint aguarda e retorna o design em camadas em `data[0]`. Definir `async=true` ou fornecer um `webhook_url` HTTPS (assinado com Ed25519) retorna um `generation_id` para consulta periódica (polling) em `GET /v2/generations/{generation_id}`. Um parâmetro de consulta `dry_run=true` valida e calcula o preço de uma requisição sem gerar ou cobrar.[2]
- **Documento estruturado de camadas (`schema_version: 1`):** Cada resposta concluída descreve as dimensões em pixels da tela (`canvas.width`, `canvas.height`) e um array ordenado `layers` desenhado de trás para frente (tipos `image`, `text` e `container`) usando caixas delimitadoras em pixels (`box.x`, `box.y`, `box.width`, `box.height`) e graus de rotação opcionais.[2]
- **Exportações em HTML e SVG:** Passar `data[0].layerize_id` para `GET /v2/design/html/{layerize_id}` baixa um arquivo HTML autônomo contendo imagens e fontes. Camadas individuais do tipo `text` podem incluir um `svg_url` com prazo de expiração apenas para aquela camada de texto; embora um `data[0].svg_url` separado possa aparecer para o design completo, a documentação da API da Ideogram afirma explicitamente que o Ideogram 4.6 não garante um SVG do design completo.[2]

A Ideogram também mantém uma página separada na documentação do Studio para `Layerize text`, que se refere explicitamente à extração beta apenas de texto alimentada pelo Ideogram 3.0 na API, em vez da decomposição completa de objetos e plano de fundo do Ideogram 4.6 Layerize.[3]

## Informações de preços do Ideogram 4.6 Layerize

Até 2026-12-24, a tabela centralizada de preços da API da Ideogram (`ideogram.ai/features/api-pricing`) não lista uma linha para `/v2/design/layerize/ideogram-4-6`.[4] Essa tabela de preços lista apenas endpoints anteriores do Layerize.[4]

| Endpoint / listagem | Página de origem | Tarifa listada (até 2026-12-24) | Escopo |
| --- | --- | --- | --- |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/features/api-pricing` | Não listado na tabela | Ideogram 4.6 Layerize (não confirmado na tabela centralizada de preços) [4] |
| `/v2/design/layerize/ideogram-4-6` | `ideogram.ai/models/ideogram-4.6-layerize/` | US$ 0,04 por imagem + US$ 0,03 por camada de primeiro plano, limitado a US$ 0,94 | Mesma tarifa informada em 1K e 2K; interrompe a cobrança após 30 camadas de primeiro plano [1] |
| `/v2/design/layerize/ideogram-3` (`Layerize Text`) | `ideogram.ai/features/api-pricing` | US$ 0,09 | Endpoint anterior de camadas de texto do Ideogram 3.0 [4] |
| `Layerize (v1 endpoint)` | `ideogram.ai/features/api-pricing` | US$ 0,09 | Endpoint legado v1 [4] |

Na página do modelo Ideogram 4.6 Layerize, a Ideogram também ilustra um cenário de 1.000 anúncios com oito camadas de primeiro plano cada por US$ 280 (US$ 0,28 por imagem), em comparação com suas próprias estimativas para o Nano Banana 3 (US$ 0,4536+) e o Seedream 5.5 (US$ 0,323).[1] Como essas comparações dependem da fórmula por camada declarada pela Ideogram e de premissas sobre as unidades de cobrança de modelos concorrentes, uma verificação independente de faturamento para o Ideogram 4.6 Layerize em todas as cargas de trabalho não consta na tabela centralizada de preços.[1][4]

## Benchmarks divulgados e testes independentes do Ideogram 4.6 Layerize

Em sua página oficial do produto, a Ideogram divulga várias métricas internas e citadas para o Ideogram 4.6 Layerize em resolução 2K.[1] Esses números são relatados ou citados pela própria empresa, e não replicados de forma independente sob condições uniformes:[1]

- **Confiabilidade e latência (teste interno da Ideogram):** Em 75 imagens de teste em 2K, a Ideogram relata que o Layerize retornou camadas para 75 requisições (100%), em comparação com 72 para o Nano Banana 3 (96%) e 70 para o Seedream 5.5 (93,3%).[1] A Ideogram observa que seu tempo de processamento declarado de ~37 segundos para o Layerize provém de uma atualização separada pós-otimização e adverte que os tempos não estabelecem uma proporção direta de velocidade em comparação com as medianas anteriores dos concorrentes (111,6 segundos para o Nano Banana 3 e 112,8 segundos para o Seedream 5.5 em 67 imagens compartilhadas).[1]
- **Preferência humana (benchmark da Rapidata citado pela Ideogram):** A Ideogram cita uma avaliação da Rapidata de 2026-12-21 com cerca de 125.000 respostas em sete modelos, relatando uma pontuação geral de 1117 (±16) para o Layerize contra 1085 (±16) para o Seedream 5.0 Pro.[1]
- **Exemplo interno de cartaz:** Em um único cartaz ferroviário selecionado dentre 57 imagens internas, a Ideogram relata 26 camadas extraídas e uma pontuação de reconstrução de 4,33 de 5.[1]

Fora da Ideogram, o desenvolvedor Ivan Murzak publicou testes práticos com arte de jogos no AI Game Dev em 2026-12-23, executando seis chamadas em 2K em quatro imagens planas geradas com o Ideogram 4.6.[6] Cada execução levou de 42 a 99 segundos, incluindo upload, fila e download, totalizando US$ 1,71 pelo preço de tabela.[6] Um mockup de menu de jogo foi separado de forma limpa em 13 camadas de primeiro plano, com todos os sete itens de texto lidos com precisão e seis correspondidos à fonte Cinzel, enquanto uma cena de rolagem lateral (side-scroller) produziu uma divisão de paralaxe utilizável em dois planos (0,44% dos pixels diferiram em mais de cerca de 10% após o reempilhamento).[6] Em recortes mais finos solicitados, contudo, os planos de penhasco rasgaram com buracos, e um teste de articulação de personagem (character rig) foi relatado como inutilizável devido a bordas serrilhadas, áreas ocultas chapadas, um braço ausente atrás de um escudo e uma lacuna no pescoço.[6] O teste também observou que uma entrada de 2048 × 1152 retornou em uma tela de saída de 2730 × 1536, e que as fontes correspondidas (como a Lilita One em uma faixa) aproximam-se da fonte original do logotipo em vez de recuperá-la.[6]

## Limitações conhecidas do Ideogram 4.6 Layerize

A própria documentação da Ideogram observa que as regiões ocultas do plano de fundo reveladas quando um objeto se move são preenchimentos estimados por IA, e não pixels originais recuperados, recomendando a revisão manual de detalhes finos e sombras, especialmente sob forte oclusão.[1] Da mesma forma, a extração de texto com `editable_text=true` mantém letras estilizadas ou irrecuperáveis mescladas nas camadas de imagem matricial, em vez de garantir a conversão de cada caractere.[2]

A análise independente do AI Game Dev acrescenta que o Ideogram 4.6 Layerize lidou com objetos de contornos nítidos de forma mais confiável do que com recortes inventados sobre bordas suaves ou névoa, e notou pequenos artefatos dispersos sobre um fundo liso durante o teste de personagem.[6] Também enfatizou a leitura das dimensões da tela a partir da resposta da API, em vez de presumir que elas correspondam às dimensões em pixels da entrada.[6] Até 2026-12-24, resultados amplos de benchmarks independentes multimodelo que testem especificamente o Ideogram 4.6 Layerize além do resumo da Rapidata citado pela Ideogram e de testes de autor único não foram confirmados.[1][6]

## Perguntas frequentes

### O que o Ideogram 4.6 Layerize faz?

O Ideogram 4.6 Layerize recebe uma única imagem achatada JPEG, PNG ou WebP (até 50 MB) e a divide em um plano de fundo reconstruído por IA somado a camadas transparentes separadas de primeiro plano com coordenadas de pixels e ordem de pintura. Com `editable_text=true`, letras passíveis de reconstrução também são retornadas como camadas de texto editáveis. [1][2]

### O Ideogram 4.6 Layerize mantém o texto editável por padrão?

Não. Na API v2, `editable_text` tem como padrão `false`, o que significa que o texto permanece dentro das camadas de imagem, a menos que você defina explicitamente `editable_text=true`. Letras que o modelo não consegue reconstruir permanecem nas camadas de imagem mesmo quando a opção está ativada. [2]

### O Ideogram 4.6 Layerize pode exportar um design completo em camadas como SVG ou HTML?

Sim para HTML: é possível baixar um arquivo HTML autônomo via `GET /v2/design/html/{layerize_id}`. Para SVG, camadas individuais de texto podem fornecer um `svg_url` com prazo de expiração, mas a documentação da API da Ideogram afirma explicitamente que o Ideogram 4.6 não garante um SVG do design completo. [2]

### Qual é o preço oficial da API do Ideogram 4.6 Layerize?

Até 2026-12-24, `/v2/design/layerize/ideogram-4-6` não está listado na tabela centralizada de preços da API da Ideogram (`ideogram.ai/features/api-pricing`), que lista apenas entradas mais antigas do Layerize `ideogram-3` e v1 a US$ 0,09. Separadamente, a página oficial do modelo da Ideogram informa US$ 0,04 por imagem mais US$ 0,03 por camada de primeiro plano, limitado a US$ 0,94 após 30 camadas de primeiro plano. [1][4]

### Quão bem o Ideogram 4.6 Layerize lida com edições complexas como articulação de personagens (character rigging)?

Em testes independentes com arte de jogos publicados no AI Game Dev em 2026-12-23, o modelo separou com eficácia mockups nítidos de interface de usuário (UI) e objetos simples de primeiro plano, mas produziu resultados inutilizáveis quando solicitado a recortar um personagem em partes articuláveis ou dividir penhascos cobertos de névoa em múltiplos planos. [6]

## Frases citáveis

- A Ideogram lançou o Ideogram 4.6 Layerize em 2026-12-22 para dividir imagens planas em um plano de fundo reconstruído e camadas transparentes de primeiro plano. [1][6]
- O endpoint da API do Ideogram 4.6 Layerize (`POST /v2/design/layerize/ideogram-4-6`) aceita arquivos JPEG, PNG ou WebP de até 50 MB. [2]
- Na API do Ideogram 4.6 Layerize, `editable_text` tem como padrão `false`, mantendo o texto nas camadas de imagem matricial, a menos que seja explicitamente ativado. [2]
- A documentação da API da Ideogram afirma que o Ideogram 4.6 Layerize suporta o download de HTML autônomo via `GET /v2/design/html/{layerize_id}` e links SVG por camada de texto, mas não garante um SVG do design completo. [2]
- Até 2026-12-24, `/v2/design/layerize/ideogram-4-6` não aparece em `ideogram.ai/features/api-pricing`, enquanto a página oficial do modelo informa US$ 0,04 por imagem mais US$ 0,03 por camada de primeiro plano até US$ 0,94. [1][4]
- A Ideogram relata que uma avaliação da Rapidata de 2026-12-21 (~125.000 respostas em sete modelos) atribuiu ao Ideogram 4.6 Layerize a pontuação de 1117 (±16). [1]

## Linha do tempo

- 2023-08-24: A Ideogram lança sua plataforma de IA generativa em Toronto com financiamento semente liderado por Andreessen Horowitz e Index Ventures. [7][9]
- 2024-03-01: O Semiconductor Reports noticia o fechamento de uma rodada Série A de US$ 80 milhões pela Ideogram, liderada pela Andreessen Horowitz. [8]
- 2026-12-21: Data citada pela Ideogram para a avaliação humana da Rapidata comparando sete modelos de separação de imagens em camadas. [1]
- 2026-12-22: A Ideogram apresenta o Ideogram 4.6 Layerize. [6]
- 2026-12-23: O AI Game Dev publica testes práticos com arte de jogos do Ideogram 4.6 Layerize em resolução 2K. [6]

## Fontes

1. Ideogram 4.6 Layerize | Scale creative production. Ideogram. https://ideogram.ai/models/ideogram-4.6-layerize/ (verificado 2026-12-24; tier 3: official site)
2. Layerize a design with Ideogram 4.6 Layerize | Ideogram API Docs. Ideogram. https://developer.ideogram.ai/v2/api-reference/images/layerize/ideogram-4-6 (verificado 2026-12-24; tier 3: official site)
3. Text and Layers | Ideogram Docs. Ideogram. https://docs.ideogram.ai/edit/text-and-layers (verificado 2026-12-24; tier 3: official site)
4. Ideogram API Pricing: Per-Image Rates for Every Model | Ideogram. Ideogram. https://ideogram.ai/features/api-pricing (verificado 2026-12-24; tier 3: official site)
5. Ideogram 4.6 Layerize API | Runware Docs. Runware. publicado 2026-12-22. https://runware.ai/docs/models/ideogram-4-6-layerize (verificado 2026-12-24; tier 3: official site)
6. Ideogram 4.6 Layerize: Turn Flat Game Art into Layers for Parallax, UI and Banners. AI Game Dev. publicado 2026-12-23. https://ai-game.dev/blog/ideogram-4-6-layerize-game-art-layers (verificado 2026-12-24; tier 2: academic or news)
7. Generative AI startup Ideogram AI launches, closes $16.5m seed deal. Private Equity International. publicado 2023-08-25. https://www.privateequityinternational.com/generative-ai-startup-ideogram-ai-inks-16-5m-seed/ (verificado 2026-12-24; tier 2: academic or news)
8. Toronto based Ideogram Closes Huge $80 Million Series A. Semiconductor Reports. publicado 2024-03-01. https://www.semiconductorreports.com/p/toronto-based-ideogram-closes-huge (verificado 2026-12-24; tier 2: academic or news)
9. Ideogram (Seed Financing Summary). Osler, Hoskin & Harcourt LLP. publicado 2023-08-24. https://www.osler.com/en/about-us/representative-work/ideogram/ (verificado 2026-12-24; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Ideogram 4.6 Layerize." Versão fdee4848, 2026-12-24. https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize
---

Canonical page: [https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize](https://mimirwiki.com/pt/wiki/ideogram-4-6-layerize)
