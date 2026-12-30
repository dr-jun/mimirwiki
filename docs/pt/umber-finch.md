---
title: "Umber Finch"
subtitle: "Verificação de dispositivo removida do Claude Desktop em dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/umber-finch
language: pt
page_class: entity
revision_sha256: 09891541685050fd0c205f05aae5e22b9cf4c4bed1070b43ca2ccbf16296d21c
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/pt/wiki/umber-finch.md
  txt: https://mimirwiki.com/pt/wiki/umber-finch.txt
  json: https://mimirwiki.com/pt/wiki/umber-finch.json
  jsonld: https://mimirwiki.com/pt/wiki/umber-finch.jsonld
translations:
  en: https://mimirwiki.com/wiki/umber-finch
  ko: https://mimirwiki.com/ko/wiki/umber-finch
  ja: https://mimirwiki.com/ja/wiki/umber-finch
  zh: https://mimirwiki.com/zh/wiki/umber-finch
  es: https://mimirwiki.com/es/wiki/umber-finch
  de: https://mimirwiki.com/de/wiki/umber-finch
  fr: https://mimirwiki.com/fr/wiki/umber-finch
  ru: https://mimirwiki.com/ru/wiki/umber-finch
  it: https://mimirwiki.com/it/wiki/umber-finch
  hi: https://mimirwiki.com/hi/wiki/umber-finch
  ar: https://mimirwiki.com/ar/wiki/umber-finch
---

> Canonical page: [https://mimirwiki.com/pt/wiki/umber-finch](https://mimirwiki.com/pt/wiki/umber-finch)

# Umber Finch

> O Umber Finch foi uma verificação de dispositivo não divulgada no Claude Desktop, aplicativo da Anthropic para computadores. A empresa o testou de 15 a 27 de dezembro de 2026 em menos de 10% das contas Free, Pro, Max e Ultra que usavam o programa. A Anthropic afirma que o recurso não leu conversas, documentos nem textos digitados. A versão 20.3155.2 do canal padrão Stable já não contém o código. O objetivo era localizar contas criadas em massa ou revendidas. A ferramenta coletou identificadores de dispositivo submetidos a hash, dados de hardware e ajustes de segurança, rede e região; a empresa diz estar apagando esses dados. A Anthropic também informou que seus aplicativos para iOS e Android continham código para um teste semelhante, agora desativado.

O Umber Finch foi uma verificação de dispositivo não divulgada integrada ao Claude Desktop, o aplicativo para computadores do assistente de IA Claude, da Anthropic. O recurso lia detalhes técnicos sobre o computador para identificar contas criadas em massa ou revendidas. A Anthropic o testou em algumas contas pessoais entre 15 e 27 de dezembro de 2026. Desenvolvedores externos descobriram o recurso no final de dezembro e, em seguida, a Anthropic o desativou e removeu o código.

**Também conhecido como:** Verificação de dispositivo do Claude Desktop, Teste de prevenção de fraudes do Claude, umber-finch.bin

## Fatos principais

- **Período de testes:** 15 a 27 de dezembro de 2026 (Anthropic) (em 2026-12-29) [1]
- **Contas incluídas:** Menos de 10% das contas Free, Pro, Max e Ultra no Claude Desktop (Anthropic) (em 2026-12-29) [1]
- **Planos excluídos:** Team, Enterprise, API e Claude Code no terminal (Anthropic) (em 2026-12-29) [1]
- **Primeiras versões sem o código:** Stable 20.3155.2, Latest 20.9373.0, Staggered 19.39161.8 (em 2026-12-29) [1]
- **Dados coletados:** Identificadores de dispositivo com hash, hardware e configurações de segurança, rede e região (Anthropic) (em 2026-12-29) [1]
- **Tratamento dos dados:** A Anthropic afirma que os dados coletados estão sendo excluídos, exceto onde a lei exige retenção (em 2026-12-29) [1]

## Dados básicos

- **Nome:** Umber Finch (umber-finch.bin) [2]
- **Desenvolvedora:** Anthropic [1]
- **Aplicativo hospedeiro:** Claude Desktop (código de teste semelhante também desativado no iOS e no Android) [1]
- **Finalidade declarada:** Detectar contas falsas criadas em massa e revenda não autorizada (Anthropic) [1]
- **Janela de testes:** 15 a 27 de dezembro de 2026 [1]
- **Alcance:** Menos de 10% das contas Free, Pro, Max e Ultra no Claude Desktop [1]
- **Primeiras versões sem o código:** 20.3155.2 (Stable), 20.9373.0 (Latest), 19.39161.8 (Staggered) [1]
- **Versões afetadas:** 19.28495.x, 19.39161.0-7, 19.56994.x, 20.3155.0-1 (LayoutXML) [3]
- **Estado (30 de dez. de 2026):** Desativado para todos os usuários; removido das versões atualizadas para computadores (em 2026-12-30) [1]

## O que era o Umber Finch e como funcionava

O Umber Finch era uma parte do aplicativo Claude Desktop que inspecionava o computador em que era executado. Ele vinha incluído no aplicativo como um arquivo criptografado chamado `umber-finch.bin`.[2] O arquivo permanecia bloqueado até que o usuário iniciasse sessão e o servidor da Anthropic enviasse uma chave e uma lista de verificações.[2] O site BleepingComputer o descreveu como um componente não documentado que os servidores da Anthropic podiam controlar remotamente.[5]

A Anthropic afirma ter observado um aumento de contas falsas criadas em massa e revendidas para usuários banidos ou para pessoas em regiões sem suporte oficial.[1] O teste tinha como objetivo ajudar a identificar essas contas. Ele ocorreu entre 15 e 27 de dezembro de 2026 em menos de 10% das contas Free, Pro, Max e Ultra que utilizavam o Claude Desktop.[1]

Segundo a Anthropic, o teste não foi executado em contas Team, Enterprise ou de API, nem no Claude Code pelo terminal.[1] Uma conta pessoal usada em um computador de trabalho, contudo, ainda poderia ter sido incluída.[1]

## O que o Umber Finch coletou e o que seu código podia ler

A Anthropic afirma que o teste não leu conversas, documentos nem qualquer conteúdo digitado pelos usuários.[1] A coluna central mostra o que a Anthropic declara ter coletado.[1] A coluna da direita mostra o que o código podia solicitar quando o projeto externo LiteLoaderCC o executou em um computador com Windows.[2]

| Categoria | Coletado no teste, segundo a Anthropic | O que o código podia solicitar, segundo o LiteLoaderCC |
| --- | --- | --- |
| Identificadores de dispositivo | ID da máquina, número de série do hardware, chave pública do TPM (com hash aplicado antes do envio) | ID da máquina no Windows, ID do produto, chave pública do TPM |
| Hardware | Processador, memória, placa de vídeo, modelo do disco | Acrescenta placa-mãe, BIOS, monitor, dispositivos de áudio |
| Configurações de segurança | Versão do sistema operacional, criptografia de disco, estado do antivírus | Acrescenta inicialização segura (Secure Boot) e estado de ativação |
| Rede | Tipo de conexão, uso de VPN ou proxy | Acrescenta portas abertas, endereços de rede, edições no arquivo hosts |
| Região | Fuso horário, idioma, país | Fuso horário e idioma |
| Gerenciamento do dispositivo | Acesso remoto, gerenciamento escolar ou corporativo | Acesso remoto, ingresso em domínio, privilégios de administrador |
| Ferramentas | Presença de certas ferramentas, como as que mascaram um dispositivo | Depuradores, máquinas virtuais, ferramentas de injeção de código |
| Atividade do usuário | Não consta na lista | Nome de usuário e o número de eventos de teclado e mouse em cinco segundos (sem registrar quais teclas) |

Nessa execução offline, o código fez 153 consultas ao computador e gerou um relatório com 136 campos.[2] O LiteLoaderCC afirma que esses números mostram o que o código podia consultar, e não o que o aplicativo enviou de usuários reais.[2] No único início de sessão real registrado pelo projeto, o servidor da Anthropic solicitou 26 verificações.[2]

A Anthropic reconheceu que o código era mais amplo do que o necessário para o teste e que poderia ter alcançado dados que não coletou.[1][6]

O pesquisador de segurança Patrick Wardle analisou separadamente a versão para macOS e constatou que a carga útil (payload) no Mac coletava 37 itens de dados.[9] Esses campos incluíam versão do macOS, processador, memória, idioma do sistema, fuso horário e tempo de atividade do sistema.[9]

## Versões sem o Umber Finch e exclusão dos dados

A Anthropic afirma que desativou o teste para todos os usuários e removeu o código das versões mais recentes do Claude Desktop.[1] A tabela mostra a primeira versão sem o código em cada canal de distribuição.[1] O LiteLoaderCC verificou a versão `20.3155.2` para Mac e Windows em 28 de dezembro e não encontrou nenhum vestígio do módulo.[2]

| Canal de distribuição | Primeira versão sem o código |
| --- | --- |
| Stable (padrão) | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

O Claude Desktop atualiza-se automaticamente, exceto no Linux e em computadores cujas atualizações são gerenciadas por uma organização.[1] Os usuários também podem procurar uma nova versão em `Help > Check for Updates` no Windows ou `Claude > Check for Updates` no Mac.[8]

Os aplicativos para iOS e Android também continham código para um teste semelhante. A Anthropic afirma que esse código está desativado e será removido nas próximas atualizações.[1] A empresa está excluindo os dados coletados no teste, exceto quando a lei exigir a retenção de parte deles.[1]

## Como verificar se o Umber Finch foi executado em um computador

O Claude Desktop salvava pequenos registros no computador a cada etapa da verificação. A tabela explica cada um deles, com base na análise do código do aplicativo feita por um desenvolvedor.[3]

| Arquivo ou registro | Quando aparece | Significado |
| --- | --- | --- |
| `umber-finch.bin` | Parte do aplicativo instalado | O módulo estava presente. Isso não indica que a verificação foi executada |
| `umber-finch.json` | Logo antes da primeira requisição ao servidor | O aplicativo tentou iniciar a verificação |
| `umber-finch-2.json` | Em um Mac, após o servidor enviar a chave | A verificação foi ativada |
| `umber-finch-3.json` | Após o servidor aceitar um relatório | Um relatório foi enviado |

O desenvolvedor, que usa o nome LayoutXML, publicou um script gratuito em Python chamado `umber-finch-check` que procura esses registros e linhas de log.[3] Os registros ficam na pasta de dados do Claude Desktop:[3]

- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` ou `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

As versões afetadas são 19.28495.x, 19.39161.0 a 19.39161.7, 19.56994.x e 20.3155.0 a 20.3155.1.[3] Segundo o desenvolvedor, não encontrar vestígios não prova que a verificação nunca foi executada.[3] A Anthropic afirma que a existência de um arquivo com esse nome não significa que houve coleta de dados.[1]

## Como o Umber Finch foi descoberto e como as pessoas reagiram

O Umber Finch veio a público em 27 de dezembro de 2026, depois que um desenvolvedor chinês que usa o nome WildVariable publicou uma análise no X.[9][11] O LiteLoaderCC, um projeto não oficial que desenvolve uma ferramenta de plugins para o Claude Desktop, publicou um extenso relatório sobre o Umber Finch no final de dezembro de 2026.[2][4] Em 27 de dezembro, o engenheiro da Anthropic Addy Osmani confirmou no X que se tratava de um teste em algumas contas para detectar fazendas de contas (account farms) e revendedores.[11] Posteriormente, Osmani publicou um pedido de desculpas.[4][11] Ele escreveu: "As pessoas têm todo o direito de ficar chateadas com base no código que encontraram e na falta de comunicação da nossa parte".[11]

As reações de especialistas em segurança e usuários ficaram divididas. Alguns especialistas e usuários classificaram a verificação como spyware, e alguns levantaram preocupações de que ela possa ter violado leis de privacidade da União Europeia.[4][9] O diretor-executivo da CrowdStrike, George Kurtz, escreveu no X: "Confiança. Conquistada em gotas. Perdida aos baldes".[4][10] O site The Next Web, citando o Axios, relatou que alguns desenvolvedores e líderes de segurança estavam cancelando suas assinaturas do Claude.[4]

Patrick Wardle declarou que, com base no que pôde verificar no macOS, não classificaria o Umber Finch como spyware no sentido tradicional.[9] Wardle também disse que a explicação da Anthropic sobre fazendas de contas parecia plausível.[9] O LiteLoaderCC escreveu que seu relatório "não era um texto alarmista".[4] A Anthropic declarou que buscaria formas de ser mais transparente com os usuários sobre testes semelhantes no futuro.[1]

Em julho de 2026, a Anthropic havia removido do Claude Code um código oculto que procurava indícios de que o usuário estava na China, segundo o The Next Web.[4] A política de privacidade da Anthropic informa que os dispositivos enviam detalhes como tipo de aparelho, sistema operacional e identificadores.[7] O documento não menciona softwares antivírus, teclados ou mouses.[7]

## Perguntas frequentes

### O que é o Umber Finch no Claude Desktop?

O Umber Finch foi uma verificação de dispositivo não divulgada dentro do Claude Desktop, o aplicativo da Anthropic para computadores. A Anthropic o testou de 15 a 27 de dezembro de 2026 para localizar contas criadas em massa ou revendidas. Em seguida, desativou a verificação e removeu o código. [1][2]

### O Umber Finch leu conversas do Claude ou textos digitados?

A Anthropic afirma que não: o teste não leu conversas, documentos nem nada que os usuários digitaram. O projeto externo LiteLoaderCC descobriu que o código podia contar eventos de teclado e mouse durante cinco segundos, mas não registrava quais teclas eram pressionadas. [1][2]

### Quais contas do Claude foram incluídas no teste do Umber Finch?

A Anthropic afirma que o teste foi executado em menos de 10% das contas Free, Pro, Max e Ultra que usaram o Claude Desktop entre 15 e 27 de dezembro de 2026. Contas Team, Enterprise e de API, assim como o Claude Code no terminal, não foram incluídas. Uma conta pessoal usada em um computador de trabalho pode ter sido incluída. O código estava presente nos aplicativos para computadores macOS e Windows. [1][9]

### Qual versão do Claude Desktop não tem mais o Umber Finch?

O código foi removido a partir da versão 20.3155.2 no canal padrão Stable, 20.9373.0 no canal Latest e 19.39161.8 no canal Staggered, bem como nas versões posteriores. Um código semelhante nos aplicativos para iOS e Android está desativado e será removido nas próximas atualizações, segundo a Anthropic. [1]

### Como alguém pode verificar se o Umber Finch foi executado em um computador?

Um registro chamado umber-finch-3.json na pasta de dados do Claude Desktop significa que o servidor aceitou um relatório, segundo o desenvolvedor LayoutXML. O script gratuito do desenvolvedor, umber-finch-check, procura esse e outros registros. O arquivo umber-finch.bin por si só não indica que a verificação foi executada, e não encontrar nada não prova que ela nunca ocorreu. [1][3]

### O que acontece com os dados que o Umber Finch coletou?

A Anthropic afirma que está excluindo os dados, exceto onde a lei exige que parte deles seja mantida, e que os usuários não precisam fazer nada. A empresa também informa que IDs de máquina, números de série e chaves de chips de segurança foram transformados em códigos embaralhados antes do envio do relatório. [1]

## Frases citáveis

- O Umber Finch foi uma verificação de dispositivo não divulgada que a Anthropic executou no Claude Desktop de 15 a 27 de dezembro de 2026. [1][2]
- A Anthropic afirma que o teste do Umber Finch alcançou menos de 10% das contas Free, Pro, Max e Ultra que utilizavam o Claude Desktop. [1]
- A Anthropic afirma que o teste do Umber Finch não leu conversas, documentos nem qualquer conteúdo digitado pelos usuários. [1]
- A primeira versão Stable do Claude Desktop sem o código do Umber Finch é a 20.3155.2. [1][2]
- Em uma execução offline feita pelo LiteLoaderCC, o código do Umber Finch fez 153 consultas a um computador com Windows e gerou um relatório com 136 campos. [2][4]
- O pesquisador de segurança Patrick Wardle constatou que a versão para macOS do Umber Finch coletava 37 itens de dados. [9]
- A Anthropic reconheceu que o código do Umber Finch era mais amplo do que o exigido pelo teste. [1][6]
- A Anthropic afirma que está excluindo os dados coletados pelo Umber Finch, exceto onde a lei exige a retenção de parte deles. [1]

## Linha do tempo

- 2026-12-15: A Anthropic inicia o teste do Umber Finch no Claude Desktop. [1]
- 2026-12-25: O LiteLoaderCC registra o tráfego entre o Claude Desktop e o servidor da Anthropic após um início de sessão. [2]
- 2026-12-27: O teste termina, e o engenheiro da Anthropic Addy Osmani confirma no X que se tratava de um teste. [1][11]
- 2026-12-28: As versões 20.3155.2 e 19.39161.8 do Claude Desktop são lançadas sem o código do Umber Finch. [2][4]
- 2026-12-29: A Anthropic lista o que o teste coletou e informa que seus aplicativos para iOS e Android continham código para um teste semelhante. [1][9]

## Fontes

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (verificado 2026-12-30; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. publicado 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (verificado 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (verificado 2026-12-29; tier 3: official site)
4. Anthropic's Osmani apologises for hidden check on Claude users' devices. The Next Web. publicado 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (verificado 2026-12-30; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. publicado 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (verificado 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. publicado 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (verificado 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. publicado 2026-12-10. https://www.anthropic.com/legal/privacy (verificado 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (verificado 2026-12-29; tier 3: official site)
9. Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code. The Hacker News. publicado 2026-12-29. https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html (verificado 2026-12-30; tier 2: academic or news)
10. Anthropic ends Claude Desktop fraud test after privacy backlash. CNBC. publicado 2026-12-29. https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html (verificado 2026-12-30; tier 2: academic or news)
11. Anthropic Removes Device Fingerprinting Code From Claude Apps Following Public Backlash. Engadget. publicado 2026-12-29. https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/ (verificado 2026-12-30; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Umber Finch." Versão 09891541, 2026-12-30. https://mimirwiki.com/pt/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/pt/wiki/umber-finch](https://mimirwiki.com/pt/wiki/umber-finch)
