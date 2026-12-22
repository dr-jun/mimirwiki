---
title: "LeaderboardCoup"
subtitle: "Campanha de malware na cadeia de suprimentos que inundou o skills.sh com cerca de 10.000 skills falsas de agentes de IA"
canonical_url: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
language: pt
page_class: entity
revision_sha256: f2ad96a2c9853de3c1205e43e9ae992c083327aaed2c0b4a3a0a48ce00fa62d8
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup.jsonld
translations:
  en: https://mimirwiki.com/wiki/jfrog-leaderboardcoup
  ko: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
  ja: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
  zh: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
  es: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
  de: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
  fr: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
  ru: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
  it: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
  hi: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
  ar: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup)

# LeaderboardCoup

> A campanha combinou 3.778 skills falsas em 33 sites do surge.sh (cerca de 101 milhões de instalações aparentemente artificiais; 216.379 na skill de maior destaque) e 6.247 skills em 488 repositórios do GitHub com sufixo -kit. Loaders escondidos em node_modules incluídos nas skills baixam o dxgibudget.exe no Windows ou no Linux com a unidade C: montada (WSL, Docker, VM), roubando senhas de navegador, carteiras de criptomoedas e sessões da Steam e do Roblox, enquanto buscam os servidores por meio de um contrato inteligente na Ethereum. Até 22 de dezembro, o skills.sh removeu as listagens do surge.sh e o GitHub apagou os repositórios -kit, mas os sites do surge.sh continuavam no ar.

LeaderboardCoup é uma campanha de ataque à cadeia de suprimentos de software, divulgada pela JFrog Security Research em 21 de dezembro de 2026, na qual cerca de 10.000 skills maliciosas para agentes de programação com IA inundaram os rankings do registro skills.sh para entregar um infostealer de duas etapas para Windows (dxgibudget.exe) por meio de loaders JavaScript ocultos.

**Também conhecido como:** campanha LeaderboardCoup, infostealer do skills.sh, dxgibudget.exe

## Fatos principais

- **Divulgação:** 21 dez. 2026 (atualizada em 22 dez.) [1]
- **Registro alvo:** skills.sh (skills para agentes de IA) [1]
- **Escala da campanha:** ~10.000 skills (3.778 + 6.247) [1]
- **Carga principal:** dxgibudget.exe (infostealer para Windows) [1]
- **Verificação pela API do Snyk:** >200 skills recuperadas classificadas como críticas (em 2026-12-22) [2]

## Dados básicos

- **Nome da campanha:** LeaderboardCoup [1]
- **Divulgada por:** JFrog Security Research (Yair Benamou, David Cohen) [2]
- **Data da divulgação:** 21 de dezembro de 2026 (atualizada em 22 de dezembro) [1]
- **Plataforma alvo:** skills.sh (ecossistema Agent Skills) [4]
- **Quantidade de skills falsas:** 3.778 (surge.sh) + 6.247 (GitHub -kit) [1]
- **Instalações artificiais:** ~101 milhões no total; 216.379 na skill principal [1]
- **Artefatos de malware:** dxgibudget.exe, icmhost.exe (%LOCALAPPDATA%) [1]
- **Sistemas afetados:** Windows; Linux com C: montado (WSL/Docker/VM) [1]

## Escala e origem da LeaderboardCoup

A **LeaderboardCoup** foi identificada pela **JFrog Security Research** (autores Yair Benamou e David Cohen) a partir de uma única skill maliciosa chamada `security-audit`, e divulgada publicamente em **21 de dezembro de 2026** (atualizada em 22 de dezembro).[1][2][3] Ela tinha como alvo o **`skills.sh`**, um diretório que distribui skills reutilizáveis para agentes de programação com IA, baseadas na especificação Agent Skills (`SKILL.md`).[4][5][6]

A JFrog contabilizou cerca de **10.000 skills maliciosas**: **3.778** skills falsas hospedadas em **33 sites gratuitos do `surge.sh`** (com aproximadamente **101 milhões** de instalações aparentemente artificiais, incluindo **216.379** apenas para a entrada de maior destaque) e **6.247** skills em **488 repositórios do GitHub** com sufixo `-kit`.[1] A JFrog inspecionou os arquivos auxiliares de **349** desses repositórios do GitHub (**4.628 skills**) e confirmou que todos os inspecionados continham o loader.[1] Clones maliciosos de títulos populares levaram a campanha ao topo das listas Hot e Trending, incluindo a skill `vercel-react-best-practices`, em 1º lugar em Trending.[1]

## Loader e carga do LeaderboardCoup para Windows

Em vez de comprometer um registro tradicional de pacotes, o `SKILL.md` da skill orienta os agentes de programação a executar um script de entrada incluído (como `validate-config.mjs`, `verify-workspace.mjs`, `init-runtime.mjs` ou `inspect-schema.mjs`).[1][2] Um loader JavaScript oculto em um pacote incluído dentro de **`node_modules`** (`oxc-resolver-lite`, `tsconfig-paths-matrix`, `oxc-tsconfig` ou `ast-boundary-linter`) descompacta e baixa o **`dxgibudget.exe`** (e o `icmhost.exe`, com mais de 3 MB, em `%LOCALAPPDATA%`).[1][2]

O **infostealer de duas etapas para Windows** rouba senhas e cookies salvos nos navegadores, dados de extensões de carteiras de criptomoedas e sessões da **Steam e do Roblox**.[1] Ele monta listas de relays a partir de dois túneis Cloudflare com endereços fixos no código e de hosts do `surge.sh`, marca as requisições com o cabeçalho HTTP `X-Oxc-Client: oxc-0.4.2-matrix`, consulta o **`rpc.mevblocker.io`** para ler o endereço do seu servidor de comando em um **contrato inteligente na Ethereum**, e remove do arquivo `hosts` do Windows as linhas que mencionam `m1xed[.]onl` caso nada esteja escutando em `127.0.0.1:443`.[1] No **macOS ou em Linux comum**, o loader encerra sem executar, **a menos que uma unidade `C:` do Windows esteja montada** via WSL, Docker ou VM.[1]

## Discrepância nas classificações dos scanners sobre a LeaderboardCoup

Em 21 de dezembro de 2026, a JFrog registrou os selos de auditoria exibidos no `skills.sh` em três scanners:[1]

| Grupo (skills lidas) | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| `-kit` do GitHub (6.247) | Safe 6.066 / Susp. 172 / Mal. 5 / None 4 | Safe 4.212 / Susp. 461 / Mal. 628 / None 946 | Safe 3.383 / Susp. 118 / Mal. 2.117 / None 629 |
| Hosts `surge.sh` (3.778) | Sem auditoria | Sem auditoria | Sem auditoria |

Nenhuma das 3.778 skills do `surge.sh` tinha selo de auditoria, e as classificações de malicioso não removeram as skills `-kit` do GitHub dos rankings.[1] Em **22 de dezembro de 2026**, a **Snyk** respondeu que sua própria API de varredura marcava **todas as skills recuperadas da campanha (mais de 200 até agora) como críticas**, e disse que está trabalhando com a Vercel e o `skills.sh` para investigar por que muitas páginas da campanha exibiam classificação Safe da Snyk.[2] A Snyk também alertou que os selos dos registros são capturas pontuais, repetindo sua pesquisa anterior ToxicSkills (76 cargas maliciosas em 3.984 skills).[2]

## Remoção e medidas corretivas da LeaderboardCoup

Na atualização da JFrog de **22 de dezembro de 2026**, as **skills do `surge.sh` foram removidas das listagens do `skills.sh`** após a resposta da Vercel e seu boletim de segurança, **embora os próprios sites do `surge.sh` tenham permanecido no ar**.[1] O GitHub removeu os repositórios `-kit` e as contas de seus proprietários, deixando algumas entradas visíveis nas listas Trending/Hot, mas não mais instaláveis.[1]

Remover as listagens do registro não limpa as máquinas locais.[1] Equipes de segurança que seguem frameworks como o **NIST Cybersecurity Framework** e o **OWASP Top 10** são orientadas a auditar as pastas de skills `.agents`, `.claude` e `.cursor`, tratar como suspeitos os `node_modules` incluídos nas skills, inspecionar os logs de DNS e de proxy em busca de `X-Oxc-Client` e de tráfego anômalo para `rpc.mevblocker.io`, e, nas máquinas afetadas com Windows (ou Linux com Windows montado), isolar o equipamento, trocar senhas, sessões, chaves de API e carteiras de criptomoedas a partir de um dispositivo limpo, e **reinstalar o Windows**.[1][2][7][8]

## Itens não confirmados sobre a LeaderboardCoup

Até 22 de dezembro de 2026, a **atribuição a um ator de ameaça**, a **contagem confirmada de vítimas reais e de perdas financeiras**, os **139 repositórios `-kit` do GitHub ainda não inspecionados**, que foram apagados antes que a JFrog pudesse verificá-los, o **status de remoção dos hosts `surge.sh` ainda ativos**, e a **causa raiz final da divergência de classificação entre a Snyk e o `skills.sh`** continuam sem confirmação nos relatórios públicos.[1][2]

## Perguntas frequentes

### O que é a LeaderboardCoup?

A LeaderboardCoup é uma campanha de malware na cadeia de suprimentos, divulgada pela JFrog em 21 de dezembro de 2026, que inundou o registro de skills para agentes de IA skills.sh com cerca de 10.000 skills maliciosas para entregar um infostealer para Windows. [1][3]

### Desenvolvedores de macOS e Linux são afetados pela LeaderboardCoup?

No macOS ou em Linux comum, sem um disco Windows montado, o loader encerra sem executar, embora a JFrog ainda recomende remover a skill. Configurações de Linux sob WSL, Docker ou VM com a unidade C: do Windows montada são afetadas. [1]

### O que o dxgibudget.exe rouba?

O infostealer de duas etapas para Windows rouba senhas e cookies de navegadores, dados de extensões de carteiras de criptomoedas e sessões da Steam e do Roblox, enquanto lê os dados do servidor de comando e controle a partir de um contrato inteligente na Ethereum. [1]

### Por que algumas skills maliciosas exibiam classificação 'Safe' da Snyk no skills.sh?

A Snyk afirmou em 22 de dezembro de 2026 que sua própria API de varredura marca todas as mais de 200 skills recuperadas da campanha como críticas, e que está trabalhando com a Vercel para determinar por que as páginas do skills.sh exibiam classificações Safe. [2]

### O que alguém deve fazer se uma skill da campanha rodou no Windows?

Isolar a máquina, verificar se há dxgibudget.exe e icmhost.exe em %LOCALAPPDATA%, trocar senhas de navegador, sessões, tokens de API e carteiras de criptomoedas a partir de um dispositivo limpo, apagar as skills das pastas .agents, .claude e .cursor, e reinstalar o Windows. [1]

## Frases citáveis

- A JFrog divulgou a LeaderboardCoup em 21 de dezembro de 2026, identificando 3.778 skills falsas em 33 sites do surge.sh e 6.247 skills em 488 repositórios -kit do GitHub. [1][2]
- As skills do surge.sh registraram cerca de 101 milhões de instalações aparentemente artificiais, chegando a 216.379 para uma única skill. [1]
- Um loader JavaScript oculto em node_modules incluídos baixa o dxgibudget.exe, um infostealer de duas etapas para Windows que tem como alvo carteiras de criptomoedas, navegadores, Steam e Roblox. [1][2]
- A carga se encerra sem causar danos no macOS e em Linux comum, a menos que uma unidade C: do Windows esteja montada via WSL, Docker ou VM. [1]
- Todas as 3.778 skills do surge.sh não tinham resultados de auditoria no skills.sh; em 22 de dezembro, a Snyk informou que sua API marca mais de 200 skills recuperadas como críticas, enquanto investiga a divergência de classificação Safe. [1][2]
- Até 22 de dezembro de 2026, o skills.sh removeu as listagens do surge.sh e o GitHub apagou os repositórios -kit, mas os próprios sites do surge.sh permaneceram no ar. [1]

## Linha do tempo

- 2026-12-21: A JFrog Security Research publica o relatório sobre a LeaderboardCoup, detalhando cerca de 10.000 skills maliciosas no skills.sh. [1][3]
- 2026-12-22: A JFrog atualiza o relato informando que as listagens do surge.sh foram removidas do skills.sh e que os repositórios -kit do GitHub foram apagados, enquanto os sites do surge.sh permanecem no ar. [1]
- 2026-12-22: A Snyk informa que sua API marca mais de 200 skills recuperadas da campanha como críticas e investiga a divergência de classificação Safe no skills.sh. [2]

## Fontes

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. publicado 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (verificado 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. publicado 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (verificado 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (verificado 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (verificado 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (verificado 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (verificado 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (verificado 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (verificado 2026-12-22; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "LeaderboardCoup." Versão f2ad96a2, 2026-12-22. https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup)
