---
title: "FastAPI"
subtitle: "Framework Python para APIs web, com suporte a MCP desde a versão 0.169.0"
canonical_url: https://mimirwiki.com/pt/wiki/fastapi
language: pt
page_class: entity
revision_sha256: d2646d2c3b7b2bf31a8eabf84ffeb7a9e26eeae423108eb44ea47f8b879131e9
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/fastapi.md
  txt: https://mimirwiki.com/pt/wiki/fastapi.txt
  json: https://mimirwiki.com/pt/wiki/fastapi.json
  jsonld: https://mimirwiki.com/pt/wiki/fastapi.jsonld
translations:
  en: https://mimirwiki.com/wiki/fastapi
  ko: https://mimirwiki.com/ko/wiki/fastapi
  ja: https://mimirwiki.com/ja/wiki/fastapi
  zh: https://mimirwiki.com/zh/wiki/fastapi
  es: https://mimirwiki.com/es/wiki/fastapi
  de: https://mimirwiki.com/de/wiki/fastapi
  fr: https://mimirwiki.com/fr/wiki/fastapi
  ru: https://mimirwiki.com/ru/wiki/fastapi
  it: https://mimirwiki.com/it/wiki/fastapi
  hi: https://mimirwiki.com/hi/wiki/fastapi
  ar: https://mimirwiki.com/ar/wiki/fastapi
---

> Canonical page: [https://mimirwiki.com/pt/wiki/fastapi](https://mimirwiki.com/pt/wiki/fastapi)

# FastAPI

> FastAPI é um framework Python gratuito e de código aberto para criar APIs web, a parte de um serviço online chamada por outros programas. A versão mais recente é a 0.170.1, lançada em 28 de dezembro de 2026, e exige Python 3.11 ou superior. Desde a versão 0.169.0, o FastAPI também pode executar um servidor MCP, permitindo que assistentes de IA como ChatGPT e Claude chamem suas funções. Verificações de login escritas para a API web não protegem essas ferramentas MCP, que precisam de autenticação própria. Em uma pesquisa de 2024, 38% dos desenvolvedores Python disseram usar o FastAPI, superando Django (35%) e Flask (34%).

FastAPI é um framework gratuito e de código aberto para criar APIs web na linguagem de programação Python. Uma API web é a parte de um serviço online que outros programas chamam para solicitar dados ou ações. Sebastián Ramírez criou o FastAPI, e sua primeira versão foi lançada em 8 de dezembro de 2018. Desde a versão 0.169.0, lançada em 27 de dezembro de 2026, o FastAPI também pode oferecer funções Python a assistentes de IA por meio do Protocolo de Contexto de Modelo (Model Context Protocol, MCP).

**Também conhecido como:** Framework FastAPI, fastapi (pacote Python)

## Fatos principais

- **Licença:** MIT, gratuito para uso (em 2026-12-29) [4]
- **Primeira versão:** 0.1.0, 8 de dezembro de 2018 (em 2026-12-29) [5]
- **Versão mais recente:** 0.170.1, 28 de dezembro de 2026 (em 2026-12-29) [2]
- **Suporte a MCP:** Integrado desde a versão 0.169.0, 27 de dezembro de 2026 (em 2026-12-29) [1]
- **Versão do Python necessária:** 3.11 ou superior (em 2026-12-29) [6]
- **Usado por:** 38% dos desenvolvedores Python em uma pesquisa de 2024 (em 2026-12-29) [7]

## Dados básicos

- **Nome:** FastAPI [3]
- **Tipo:** Framework Python de código aberto para APIs web [3]
- **Criador:** Sebastián Ramírez [6]
- **Licença:** MIT [4]
- **Primeiro lançamento:** 0.1.0 (8 de dezembro de 2018) [5]
- **Versão mais recente:** 0.170.1 (28 de dezembro de 2026) [2]
- **Versão do Python necessária:** 3.11 ou superior [6]
- **Construído sobre:** Starlette e Pydantic [3]
- **Suporte a MCP:** Desde a versão 0.169.0, por meio do FastMCP [1]
- **Estrelas no GitHub:** Cerca de 105.900 (em 29 de dezembro de 2026) [4]
- **Site oficial:** fastapi.tiangolo.com [3]

## O que o FastAPI faz

FastAPI é um framework para criar APIs web com Python.[3] Um framework é um conjunto de partes prontas, de modo que os desenvolvedores não precisam escrever tudo sozinhos. No FastAPI, o desenvolvedor escreve funções Python comuns e indica que tipo de valor cada entrada deve ter.[3] Em seguida, o FastAPI verifica as requisições recebidas com base nessas indicações e cria páginas web que documentam a API.[3]

O FastAPI é construído sobre duas outras bibliotecas Python. O Starlette cuida da parte web, e o Pydantic verifica os dados.[3] Sebastián Ramírez criou o FastAPI e o lançou sob a Licença MIT, que permite o uso gratuito.[4][6] A primeira versão, 0.1.0, saiu em 8 de dezembro de 2018.[5] A versão mais recente exige Python 3.11 ou superior.[6]

## Versões recentes do FastAPI

O FastAPI teve cinco lançamentos entre 25 e 28 de dezembro de 2026.[2] O mais recente é o 0.170.1.[2]

| Versão | Data | Mudança principal |
| --- | --- | --- |
| 0.168.5 | 25 de dezembro de 2026 | Processa requisições mais rapidamente em aplicações com muitos endereços |
| 0.169.0 | 27 de dezembro de 2026 | Adiciona suporte a MCP |
| 0.169.1 | 27 de dezembro de 2026 | Corrige como valores únicos de requisição são verificados |
| 0.170.0 | 28 de dezembro de 2026 | Responde a requisições `HEAD` automaticamente para endereços `GET` |
| 0.170.1 | 28 de dezembro de 2026 | Corrige um erro nas respostas `205` |

Os próprios desenvolvedores do FastAPI mediram a versão 0.168.5. Em um teste com 600 endereços, ela processou requisições repetidas de 2 a 9 vezes mais rápido que a versão 0.168.4.[2] Eles observam que o ganho em uma aplicação real depende do que mais a aplicação faz.[2]

O FastAPI ainda não chegou à versão 1.0. Uma alteração no número do meio, como de 0.169 para 0.170, pode trazer mudanças que quebram códigos existentes.[11] Por isso, a documentação oficial aconselha os desenvolvedores a fixarem a versão que utilizam.[11]

## Como adicionar um servidor MCP ao FastAPI

O Protocolo de Contexto de Modelo (Model Context Protocol, MCP) é um padrão que permite que aplicações de IA encontrem e utilizem as funções de outros programas.[1][10] Com o FastAPI, são necessárias três etapas:[1]

- Instalar o FastAPI com o extra MCP: `uv add "fastapi[standard,mcp]"`
- Criar o servidor MCP na aplicação: `mcp = app.mcp()`
- Escrever `@mcp.tool` acima de cada função que as aplicações de IA podem usar

O servidor passa então a funcionar no endereço `/mcp` da aplicação.[1] O FastMCP, um projeto separado de código aberto, realiza o trabalho nos bastidores.[1] A tabela compara as duas maneiras de oferecer uma função.[1]

| Pergunta | API web | Ferramenta MCP |
| --- | --- | --- |
| Quem a chama? | Sites, aplicativos e outros programas | Aplicações de IA como ChatGPT, Codex e Claude |
| Como é marcada no código? | `@app.get` e marcações semelhantes | `@mcp.tool` |
| Onde é listada? | Na página de documentação da API | Na lista de ferramentas do servidor MCP |
| As verificações de login do FastAPI se aplicam? | Sim | Não |

Quando a aplicação possui um endereço público, a configuração `FASTAPI_PUBLIC_URL` deve conter esse endereço. O FastAPI Cloud configura isso automaticamente.[1]

## Verificações de login do FastAPI não protegem ferramentas MCP

Qualquer pessoa que consiga acessar o servidor MCP de uma aplicação FastAPI pode usar suas ferramentas, a menos que o desenvolvedor adicione autenticação.[1] As verificações de login que o FastAPI executa antes de uma função, chamadas de dependências (dependencies), não se aplicam às ferramentas MCP. Isso vale mesmo quando uma verificação é definida para toda a aplicação.[1]

Para proteger as ferramentas, o desenvolvedor passa um provedor de autenticação do FastMCP ao criar o servidor, como em `app.mcp(auth=...)`.[1] A própria documentação do FastMCP descreve um método diferente, que transforma uma aplicação FastAPI existente em ferramentas MCP de uma só vez.[9]

## Quantos desenvolvedores usam o FastAPI e quanto custa a hospedagem

O FastAPI foi o framework web Python mais utilizado em uma pesquisa de 2024 realizada pela Python Software Foundation e pela JetBrains. Mais de 30.000 desenvolvedores Python participaram em outubro e novembro de 2024.[7]

| Ano | FastAPI | Django | Flask |
| --- | --- | --- | --- |
| 2021 | 21% | 40% | 41% |
| 2022 | 25% | 39% | 39% |
| 2023 | 29% | 33% | 33% |
| 2024 | 38% | 35% | 34% |

O pacote FastAPI foi baixado cerca de 582 milhões de vezes no mês anterior a 29 de dezembro de 2026, segundo o PyPI Stats.[12] Naquele dia, ele contava com cerca de 105.900 estrelas no GitHub, uma marcação que os usuários dão aos projetos de que gostam.[4]

O FastAPI é gratuito. A equipe do FastAPI também comercializa um serviço de hospedagem, o FastAPI Cloud. Estes eram os preços em 29 de dezembro de 2026:[8]

| Plano | Preço por mês | Aplicações | Membros da equipe |
| --- | --- | --- | --- |
| Hobby | US$ 0 | 3 | 1 |
| Pro | US$ 20 por equipe, mais uso | 25 | Até 10 |

## Perguntas frequentes

### Para que serve o FastAPI?

O FastAPI é usado para criar APIs web em Python. Uma API web permite que sites, aplicativos e outros programas solicitem dados ou ações a um serviço. Desde a versão 0.169.0, o FastAPI também pode oferecer funções Python a assistentes de IA por meio do MCP. [1][3]

### O FastAPI é gratuito?

Sim. O FastAPI é um software de código aberto sob a Licença MIT e seu uso é gratuito. O serviço de hospedagem da equipe, o FastAPI Cloud, é separado. Em 29 de dezembro de 2026, ele contava com um plano Hobby gratuito e um plano Pro por US$ 20 por equipe ao mês. [6][8]

### Qual é a versão mais recente do FastAPI e de qual versão do Python ela precisa?

A versão mais recente é a 0.170.1, lançada em 28 de dezembro de 2026. Ela exige Python 3.11 ou superior. [2][6]

### Como o FastAPI oferece suporte ao MCP?

A versão 0.169.0, lançada em 27 de dezembro de 2026, adicionou uma forma integrada de executar um servidor MCP. O desenvolvedor instala o FastAPI com o extra mcp, cria o servidor com app.mcp() e marca cada função que as aplicações de IA podem usar. O servidor funciona no endereço /mcp. [1][2]

### As verificações de login do FastAPI protegem as ferramentas MCP?

Não. As dependências do FastAPI, inclusive aquelas definidas para toda a aplicação, não se aplicam às ferramentas MCP. Sem autenticação separada, qualquer pessoa que consiga acessar o servidor MCP pode usar suas ferramentas. O desenvolvedor precisa adicionar um provedor de autenticação do FastMCP. [1]

### O FastAPI é mais utilizado que o Django ou o Flask?

Sim, na Pesquisa de Desenvolvedores Python (Python Developers Survey) de 2024: 38% dos entrevistados usavam FastAPI, 35% usavam Django e 34% usavam Flask. Na pesquisa de 2023, o FastAPI estava atrás de ambos, com 29% contra 33% de cada um. [7]

## Frases citáveis

- FastAPI é um framework Python gratuito e de código aberto para criar APIs web, criado por Sebastián Ramírez. [3][6]
- A primeira versão do FastAPI, 0.1.0, foi lançada em 8 de dezembro de 2018. [5]
- A versão mais recente do FastAPI em 29 de dezembro de 2026 era a 0.170.1. [2][6]
- O FastAPI possui suporte integrado ao Protocolo de Contexto de Modelo (Model Context Protocol, MCP) desde a versão 0.169.0, lançada em 27 de dezembro de 2026. [1][2]
- As verificações de login do FastAPI não se aplicam às ferramentas MCP, que precisam de autenticação própria. [1]
- Na Pesquisa de Desenvolvedores Python (Python Developers Survey) de 2024, 38% dos entrevistados usavam FastAPI, 35% usavam Django e 34% usavam Flask. [7]
- A versão atual do FastAPI exige Python 3.11 ou superior. [6]

## Linha do tempo

- 2018-12-08: FastAPI 0.1.0, a primeira versão, é lançado. [5]
- 2026-12-25: A versão 0.168.5 torna mais rápidas as aplicações com muitos endereços. [2]
- 2026-12-27: A versão 0.169.0 adiciona suporte a MCP. [2]
- 2026-12-28: As versões 0.170.0 e 0.170.1 são lançadas. [2]

## Fontes

1. MCP - Model Context Protocol - FastAPI. FastAPI. https://fastapi.tiangolo.com/tutorial/mcp/ (verificado 2026-12-29; tier 3: official site)
2. Release Notes - FastAPI. FastAPI. publicado 2026-12-28. https://fastapi.tiangolo.com/release-notes/ (verificado 2026-12-29; tier 3: official site)
3. FastAPI - FastAPI. FastAPI. https://fastapi.tiangolo.com/ (verificado 2026-12-29; tier 3: official site)
4. GitHub - fastapi/fastapi: FastAPI framework, high performance, easy to learn, fast to code, ready for production · GitHub. FastAPI. https://github.com/fastapi/fastapi (verificado 2026-12-29; tier 3: official site)
5. fastapi · PyPI. Python Package Index. publicado 2018-12-08. https://pypi.org/project/fastapi/0.1.0/ (verificado 2026-12-29; tier 3: official site)
6. fastapi · PyPI. Python Package Index. publicado 2026-12-28. https://pypi.org/project/fastapi/ (verificado 2026-12-29; tier 3: official site)
7. Python Developers Survey 2024 Results. Python Software Foundation and JetBrains. https://lp.jetbrains.com/python-developers-survey-2024/ (verificado 2026-12-29; tier 2: academic or news)
8. Pricing • FastAPI Cloud. FastAPI Cloud. https://fastapicloud.com/pricing/ (verificado 2026-12-29; tier 3: official site)
9. FastAPI 🤝 FastMCP - FastMCP. FastMCP. https://gofastmcp.com/docs/integrations/fastapi (verificado 2026-12-29; tier 3: official site)
10. Architecture overview - Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture (verificado 2026-12-29; tier 2: academic or news)
11. About FastAPI versions - FastAPI. FastAPI. https://fastapi.tiangolo.com/deployment/versions/ (verificado 2026-12-29; tier 3: official site)
12. PyPI Download Stats. PyPI Stats. https://pypistats.org/packages/fastapi (verificado 2026-12-29; tier 3: official site)

## Citar esta página

Mimirwiki. "FastAPI." Versão d2646d2c, 2026-12-29. https://mimirwiki.com/pt/wiki/fastapi
---

Canonical page: [https://mimirwiki.com/pt/wiki/fastapi](https://mimirwiki.com/pt/wiki/fastapi)
