---
title: "GPTBot"
subtitle: "Rastreador automatizado da OpenAI usado para coletar dados de treinamento de modelos fundacionais de IA generativa"
canonical_url: https://mimirwiki.com/pt/wiki/gptbot
language: pt
page_class: entity
revision_sha256: fec1a87a3980d90c558ce816fb43cd82b55fc0aab206b31da53efe589d9515ca
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/gptbot.md
  txt: https://mimirwiki.com/pt/wiki/gptbot.txt
  json: https://mimirwiki.com/pt/wiki/gptbot.json
  jsonld: https://mimirwiki.com/pt/wiki/gptbot.jsonld
translations:
  en: https://mimirwiki.com/wiki/gptbot
  ko: https://mimirwiki.com/ko/wiki/gptbot
  ja: https://mimirwiki.com/ja/wiki/gptbot
  zh: https://mimirwiki.com/zh/wiki/gptbot
  es: https://mimirwiki.com/es/wiki/gptbot
  de: https://mimirwiki.com/de/wiki/gptbot
  fr: https://mimirwiki.com/fr/wiki/gptbot
  ru: https://mimirwiki.com/ru/wiki/gptbot
  it: https://mimirwiki.com/it/wiki/gptbot
  hi: https://mimirwiki.com/hi/wiki/gptbot
  ar: https://mimirwiki.com/ar/wiki/gptbot
---

> Canonical page: [https://mimirwiki.com/pt/wiki/gptbot](https://mimirwiki.com/pt/wiki/gptbot)

# GPTBot

> No fim de 2026, o GPTBot se identifica pelo token User-Agent GPTBot/1.4 (+https://openai.com/gptbot). A OpenAI publica seus prefixos IPv4 de saída em openai.com/gptbot.json, com 18 blocos CIDR em 22 de setembro de 2026. Pelo robots.txt (RFC 9309), sites podem bloquear o GPTBot para impedir a coleta para treinamento e permitir o OAI-SearchBot (39 blocos IPv4) para continuar aparecendo nas buscas do ChatGPT. Entre os padrões emergentes do IETF estão AI Preferences (aipref) e Web Bot Auth, voltado à autenticação por assinaturas criptográficas.

O GPTBot é o principal rastreador automatizado da OpenAI para localizar e obter conteúdo público da web que pode ser usado no treinamento de modelos fundacionais de inteligência artificial generativa. Ele opera ao lado de três agentes de usuário da OpenAI com funções distintas: OAI-SearchBot (indexação para a busca do ChatGPT), OAI-AdsBot (verificação de páginas de destino de anúncios) e ChatGPT-User (navegação em tempo real iniciada pelo usuário e ações de GPTs personalizados).

**Também conhecido como:** GPTBot/1.4, OAI-SearchBot, OAI-AdsBot, ChatGPT-User

## Fatos principais

- **Operador:** OpenAI (OpenAI OpCo, LLC) [1]
- **Token User-Agent atual:** GPTBot/1.4 (+https://openai.com/gptbot) (em 2026-11-23) [1]
- **Faixas de IP publicadas:** 18 prefixos CIDR IPv4 em openai.com/gptbot.json (atualizado em 2026-09-22) (em 2026-11-23) [2]
- **Outros agentes da OpenAI:** OAI-SearchBot/1.4 (busca), OAI-AdsBot/1.0 (anúncios), ChatGPT-User/1.0 (ações do usuário) (em 2026-11-23) [1]

## Dados básicos

- **Operador:** OpenAI [1]
- **Função principal:** Rastreamento de conteúdo público da web para o treinamento de modelos fundacionais de IA generativa [1]
- **String User-Agent:** Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot) [1]
- **Manifesto para verificação de IP:** https://openai.com/gptbot.json (18 prefixos IPv4 em 2026-09-22) [2]
- **Rastreador de busca:** OAI-SearchBot/1.4 (https://openai.com/searchbot.json, 39 prefixos IPv4) [1]
- **Protocolo de exclusão:** Protocolo de Exclusão de Robôs (IETF RFC 9309 / robots.txt) [5]
- **Padrões emergentes:** AI Preferences (aipref) e Web Bot Auth (webbotauth), ambos do IETF [6]

## Visão geral e classificação dos rastreadores da OpenAI

Lançado pela OpenAI em agosto de 2023 e atualizado até a versão 1.4 em 2026, o **GPTBot** é o rastreador da OpenAI dedicado à coleta de textos e mídias disponíveis publicamente na internet para treinar e aprimorar modelos fundacionais de IA generativa [1]. Como os responsáveis por sites frequentemente querem distinguir a coleta de dados de treinamento, a indexação para mecanismos de busca, a verificação de conformidade de anúncios e o acesso a páginas em tempo real a pedido do usuário, a OpenAI divide seu tráfego HTTP automatizado entre quatro agentes de usuário, com controles independentes em `robots.txt` e manifestos de IP próprios [1]:

| Token User-Agent | Versão atual | Finalidade e política de treinamento de modelos | URL do manifesto de IP |
| --- | --- | --- | --- |
| `GPTBot` | `GPTBot/1.4` | Rastreia conteúdo que pode ser usado para treinar modelos fundacionais de IA generativa da OpenAI. Evita conteúdo com acesso pago, fontes com grande quantidade de informações de identificação pessoal e conteúdo que viole políticas [1]. | `https://openai.com/gptbot.json` (18 prefixos IPv4 em 2026-09-22) [2] |
| `OAI-SearchBot` | `OAI-SearchBot/1.4` | Indexa sites para exibir links e resumos nos recursos de busca do ChatGPT. **Não** é usado para treinar modelos fundacionais da OpenAI [1]. | `https://openai.com/searchbot.json` (39 prefixos IPv4 em 2026-01-02) [3] |
| `OAI-AdsBot` | `OAI-AdsBot/1.0` | Inspeciona as páginas de destino dos anunciantes para verificar sua qualidade, segurança e conformidade com as políticas. **Não** é usado para treinar modelos fundacionais [1]. | Publicado na documentação de rastreadores da OpenAI [1] |
| `ChatGPT-User` | `ChatGPT-User/1.0` | É acionado quando um usuário pede, em tempo real, que o ChatGPT ou um GPT personalizado acesse uma página específica. **Não** é usado para treinamento passivo de modelos fundacionais [1]. | `https://openai.com/chatgpt-user.json` (atualizado em 2026-11-06) [4] |

O cabeçalho HTTP `User-Agent` completo enviado pelo GPTBot no fim de 2026 é `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot)` [1].

## Bloqueio e controle granular de acesso com robots.txt

O GPTBot segue o Protocolo de Exclusão de Robôs, padronizado na **RFC 9309 do IETF** [1][5]. Os administradores de sites podem bloquear a coleta pelo GPTBot em todo o domínio ou restringir seu acesso a caminhos de diretórios específicos, acrescentando regras para `User-agent: GPTBot` ao arquivo `/robots.txt` do site [1][5].

Como a OpenAI usa rastreadores distintos para a coleta de dados de treinamento e a indexação de busca, quem quiser excluir seu site da coleta para treinamento de modelos de IA e continuar aparecendo como fonte na busca do ChatGPT pode bloquear o `GPTBot` e permitir explicitamente o `OAI-SearchBot` [1]:

```text User-agent: GPTBot Disallow: /

User-agent: OAI-SearchBot Allow: / ```

Segundo a OpenAI, após uma alteração nas regras do `robots.txt`, sua rede distribuída de rastreadores pode levar cerca de 24 horas para atualizar as regras armazenadas em cache e interromper as requisições [1].

## Verificação de IP e autenticação criptográfica de bots na web

Como rastreadores de terceiros frequentemente se passam pelo `GPTBot` nos cabeçalhos HTTP, usar apenas o cabeçalho `User-Agent` é insuficiente para aplicar regras de firewall ou analisar o tráfego [1][8]. A OpenAI publica manifestos de prefixos em JSON, legíveis por máquina, para que operadores de redes e redes de distribuição de conteúdo (CDNs) possam verificar a autenticidade do tráfego na camada IP [1][2][3][4]: - **`gptbot.json`** contém 18 blocos CIDR IPv4 (como `20.171.206.0/24`, `52.230.152.0/24`, `20.168.17.192/28`, `172.182.202.0/25`, `172.182.204.0/24` e `172.182.214.0/24`) na data e hora de criação `2026-09-22T00:00:00Z` [2]. - **`searchbot.json`** contém 39 blocos CIDR IPv4 em `2026-01-02T07:01:00.000000Z` [3]. - **`chatgpt-user.json`** contém dezenas de blocos CIDR IPv4 regionais de saída, atualizados em `2026-11-06T00:00:00Z` [4].

Além das listas de IPs autorizados, provedores de segurança de borda como a Cloudflare e o **grupo de trabalho Web Bot Auth (`webbotauth`) do IETF** introduziram assinaturas criptográficas de mensagens HTTP (baseadas na RFC 9421) para agentes automatizados [7][8]. Na autenticação criptográfica de bots, rastreadores e agentes de IA verificados enviam os cabeçalhos `Signature` e `Signature-Input`, com assinaturas que podem ser verificadas por meio de um diretório público de chaves Ed25519 ou RSA. Assim, servidores de origem e firewalls de aplicações web (WAFs) podem verificar matematicamente a identidade do bot sem depender de consultas a faixas de IP, que são menos robustas [7][8].

## AI Preferences (aipref) do IETF e impactos no ecossistema da web

A rápida expansão dos rastreadores que coletam dados para treinar IA gerou um amplo debate sobre a adequação do `robots.txt` para expressar políticas de direitos autorais e de uso em aprendizado de máquina. O arquivo foi criado em 1994 para evitar que rastreadores de busca sobrecarregassem servidores, ao mesmo tempo que permitia que os sites recebessem, em contrapartida, tráfego proveniente das buscas [5][6].

Para preencher essa lacuna, o **grupo de trabalho AI Preferences (`aipref`) do IETF** foi criado para padronizar um vocabulário legível por máquina e mecanismos para associar ao conteúdo digital preferências sobre seu uso por sistemas de IA [6]. As especificações em desenvolvimento incluem `draft-ietf-aipref-vocab` (vocabulário para expressar preferências de uso por IA) e `draft-ietf-aipref-attach` (mecanismos para associar preferências ao conteúdo por meio de extensões do `robots.txt` e cabeçalhos HTTP `Content-Usage`). Elas distinguem o processamento automatizado em geral, o treinamento de modelos fundacionais (`train-ai` / `ai`) e o uso de conteúdo como base para buscas ou inferências [6]. Os dados de telemetria de rede dos relatórios de tráfego de IA da Cloudflare indicam que o `GPTBot` figura regularmente entre os rastreadores de IA com maior volume de tráfego no mundo, ao lado de Bytespider, ClaudeBot e Google-Extended. Esse volume impulsiona a adoção de controles gerenciados de rastreamento por IA e de arquiteturas de cobrança por rastreamento [8].

## Perguntas frequentes

### Qual é a diferença entre o GPTBot e o OAI-SearchBot?

O GPTBot (GPTBot/1.4) rastreia páginas públicas da web para coletar dados de treinamento de modelos fundacionais de IA generativa da OpenAI. O OAI-SearchBot (OAI-SearchBot/1.4) rastreia sites exclusivamente para indexá-los e exibir links para eles nos recursos de busca do ChatGPT, sem ser usado para treinar os modelos fundacionais da OpenAI. [1]

### Como um site pode bloquear o GPTBot e continuar aparecendo na busca do ChatGPT?

O administrador do site pode incluir 'User-agent: GPTBot' seguido de 'Disallow: /' no arquivo /robots.txt da raiz do site e incluir 'User-agent: OAI-SearchBot' seguido de 'Allow: /'. Isso impede que a OpenAI colete conteúdo do site para treinar modelos e permite que suas páginas sejam indexadas e citadas nas respostas de busca do ChatGPT. [1][5]

### Como os administradores de servidores podem verificar se uma requisição do GPTBot realmente vem da OpenAI?

Os administradores podem verificar se o endereço IP de origem da requisição pertence a um dos blocos CIDR oficiais publicados pela OpenAI em https://openai.com/gptbot.json (que lista 18 prefixos IPv4 em setembro de 2026). Também podem recorrer a verificações de bots validados oferecidas por CDNs e às assinaturas de mensagens HTTP padronizadas no âmbito do Web Bot Auth do IETF. [1][2][7][8]

### O que é o ChatGPT-User e por que ele se comporta de forma diferente do GPTBot?

O ChatGPT-User (ChatGPT-User/1.0) é acionado quando uma pessoa pede explicitamente ao ChatGPT ou a uma ação de um GPT personalizado que acesse um URL específico em tempo real. Seus endereços IP de saída são publicados separadamente em https://openai.com/chatgpt-user.json, e suas requisições não são usadas para treinamento passivo de modelos fundacionais. [1][4]

### Quais padrões do IETF se aplicam a rastreadores de IA como o GPTBot?

As regras do robots.txt que o GPTBot segue são definidas na RFC 9309 do IETF (Protocolo de Exclusão de Robôs). O grupo de trabalho AI Preferences (aipref) do IETF desenvolve vocabulários padronizados (draft-ietf-aipref-vocab) e regras para expressar, por HTTP ou robots.txt, que determinado conteúdo não deve ser usado para treinar IA. O grupo de trabalho Web Bot Auth (webbotauth) do IETF padroniza a autenticação criptográfica de bots. [5][6][7]

## Frases citáveis

- A OpenAI distribui seu tráfego na web entre quatro agentes de usuário distintos: GPTBot/1.4 (treinamento de modelos), OAI-SearchBot/1.4 (indexação para busca), OAI-AdsBot/1.0 (verificação de páginas de destino de anúncios) e ChatGPT-User/1.0 (requisições iniciadas pelo usuário). [1]
- O manifesto oficial de IPs da OpenAI para o GPTBot (https://openai.com/gptbot.json) lista 18 prefixos CIDR IPv4 desde a atualização de 22 de setembro de 2026. [2]
- O manifesto oficial de IPs da OpenAI para o OAI-SearchBot (https://openai.com/searchbot.json) lista 39 prefixos CIDR IPv4 desde a atualização de 2 de janeiro de 2026. [3]
- Bloquear o GPTBot no robots.txt impede que a OpenAI rastreie o site para treinar modelos fundacionais. Permitir o OAI-SearchBot mantém a indexação do site para os resultados de busca do ChatGPT. [1][5]
- O grupo de trabalho AI Preferences (aipref) do IETF desenvolve os documentos draft-ietf-aipref-vocab e draft-ietf-aipref-attach para padronizar a expressão, em formato legível por máquina, de preferências sobre treinamento e uso por sistemas de IA. [6]

## Linha do tempo

- 2022-09: O IETF publica a RFC 9309, que formaliza o Protocolo de Exclusão de Robôs (robots.txt). [5]
- 2023-08: A OpenAI lança o GPTBot com controles de bloqueio via robots.txt e publica suas faixas de IP de saída. [1]
- 2024-07: A OpenAI lança o OAI-SearchBot para separar a indexação de busca do rastreamento que o GPTBot realiza para treinar modelos fundacionais. [1]
- 2026-01-02: A OpenAI atualiza o searchbot.json, que passa a listar 39 blocos CIDR IPv4 para o OAI-SearchBot. [3]
- 2026-09-22: A OpenAI atualiza o gptbot.json, que passa a listar 18 prefixos CIDR IPv4, e o GPTBot passa a se identificar como GPTBot/1.4 no User-Agent. [1][2]
- 2026-11-06: A OpenAI atualiza no chatgpt-user.json as faixas IPv4 de saída usadas na navegação em tempo real iniciada por usuários do ChatGPT. [4]

## Fontes

1. Overview of OpenAI Crawlers (GPTBot/1.4, OAI-SearchBot/1.4, OAI-AdsBot/1.0, ChatGPT-User/1.0). OpenAI Platform Documentation. https://platform.openai.com/docs/bots (verificado 2026-11-23; tier 3: official site)
2. OpenAI GPTBot Official IPv4 CIDR Prefix Manifest (gptbot.json). OpenAI. publicado 2026-09-22. https://openai.com/gptbot.json (verificado 2026-11-23; tier 3: official site)
3. OpenAI OAI-SearchBot Official IPv4 CIDR Prefix Manifest (searchbot.json). OpenAI. publicado 2026-01-02. https://openai.com/searchbot.json (verificado 2026-11-23; tier 3: official site)
4. OpenAI ChatGPT-User Official IPv4 CIDR Prefix Manifest (chatgpt-user.json). OpenAI. publicado 2026-11-06. https://openai.com/chatgpt-user.json (verificado 2026-11-23; tier 3: official site)
5. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publicado 2022-09. https://www.rfc-editor.org/rfc/rfc9309 (verificado 2026-11-23; tier 1: government or public registry)
6. IETF AI Preferences (aipref) Working Group Charter and Active Drafts (draft-ietf-aipref-vocab, draft-ietf-aipref-attach). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/aipref/about/ (verificado 2026-11-23; tier 1: government or public registry)
7. IETF Web Bot Auth (webbotauth) Working Group Charter. Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (verificado 2026-11-23; tier 1: government or public registry)
8. From Googlebot to GPTBot: Who's Crawling Your Site and Cryptographic Bot Verification. Cloudflare. publicado 2025-05. https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/ (verificado 2026-11-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "GPTBot." Versão fec1a87a, 2026-11-24. https://mimirwiki.com/pt/wiki/gptbot
---

Canonical page: [https://mimirwiki.com/pt/wiki/gptbot](https://mimirwiki.com/pt/wiki/gptbot)
