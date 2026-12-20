---
title: "Lumo Code"
subtitle: "Agente de IA para programação no terminal, de código aberto e voltado à privacidade, desenvolvido pela Proton, sediada na Suíça"
canonical_url: https://mimirwiki.com/pt/wiki/lumo-code
language: pt
page_class: entity
revision_sha256: 3baa0e8e87a8795b372b1a72e11d390721c0266a3431310b8810255f91f9b0a8
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/lumo-code.md
  txt: https://mimirwiki.com/pt/wiki/lumo-code.txt
  json: https://mimirwiki.com/pt/wiki/lumo-code.json
  jsonld: https://mimirwiki.com/pt/wiki/lumo-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/lumo-code
  ko: https://mimirwiki.com/ko/wiki/lumo-code
  ja: https://mimirwiki.com/ja/wiki/lumo-code
  zh: https://mimirwiki.com/zh/wiki/lumo-code
  es: https://mimirwiki.com/es/wiki/lumo-code
  de: https://mimirwiki.com/de/wiki/lumo-code
  fr: https://mimirwiki.com/fr/wiki/lumo-code
  ru: https://mimirwiki.com/ru/wiki/lumo-code
  it: https://mimirwiki.com/it/wiki/lumo-code
  hi: https://mimirwiki.com/hi/wiki/lumo-code
  ar: https://mimirwiki.com/ar/wiki/lumo-code
---

> Canonical page: [https://mimirwiki.com/pt/wiki/lumo-code](https://mimirwiki.com/pt/wiki/lumo-code)

# Lumo Code

> Apresentado pela Proton em 10 de dezembro de 2026, o Lumo Code é um agente de IA de código aberto para programação no terminal, com infraestrutura voltada à privacidade na Suíça e na União Europeia, sincronização de sessões com criptografia de acesso zero e controles rigorosos de permissões. Aceita o modelo padrão Lumo 2.0 Max da Proton (com US$ 50 mensais em créditos de API no Lumo Ultra), chaves de APIs externas (OpenAI e OpenRouter) e servidores locais (Ollama e LM Studio).

Lumo Code é um agente de IA de código aberto para programação no terminal, apresentado pela Proton, sediada na Suíça, em 10 de dezembro de 2026, junto com a API do Lumo, compatível com a da OpenAI. No macOS, Windows e Linux, ele lê, edita e testa o código do projeto e oferece modos de aprovação, verificação de sessões por assinatura e sincronização criptografada com a conta.

**Também conhecido como:** Proton Lumo Code, 루모 코드

## Fatos principais

- **Desenvolvedor:** Proton AG (Suíça) [1]
- **Data do anúncio:** 2026-12-10 [1]
- **Plataformas:** macOS, Windows e Linux (terminal e editores compatíveis com ACP) [1]
- **Modelo padrão:** Lumo 2.0 Max (também aceita chaves de API próprias e servidores locais) [1]
- **Modos de permissão:** ask (padrão), auto-edit, plan, yolo [5]

## Dados básicos

- **Nome do produto:** Lumo Code [2]
- **Desenvolvedor:** Proton AG (Suíça) [1]
- **Data de lançamento:** 10 de dezembro de 2026 [1]
- **Distribuição:** Código aberto (instalador por linha de comando) [2]
- **Infraestrutura (modelos Lumo):** Suíça e União Europeia [1]
- **Provedores integrados:** lumo, openai, openrouter, ollama, lmstudio, mock [3]
- **Créditos de API incluídos:** US$ 50 por mês no Lumo Ultra [1]
- **Verificação de sessões:** Registro encadeado por hashes e assinado com Ed25519 (lumo verify) [7]

## Visão geral do Lumo Code e lançamento em dezembro de 2026

A Proton, empresa suíça voltada à privacidade, lançou o **Lumo Code** e a **API do Lumo** em 10 de dezembro de 2026, disponibilizando ferramentas internas de desenvolvimento como software de código aberto para macOS, Windows e Linux.[1] No diretório de um projeto, inclusive em editores compatíveis com o Agent Client Protocol (ACP), como o Zed, o Lumo Code lê arquivos, edita código, executa comandos e testes, lê instruções do projeto em `AGENTS.md` ou `CLAUDE.md` e conecta ferramentas externas como GitHub, Slack, Jira, Sentry e Proton Mail por meio de servidores do Model Context Protocol (MCP).[1] O Lumo Code integra a mesma categoria de agentes como [OpenAI Codex](https://mimirwiki.com/pt/wiki/openai-codex), [Cursor](https://mimirwiki.com/pt/wiki/cursor) e [Sakana Code](https://mimirwiki.com/pt/wiki/sakana-code).

A Proton oferece o Lumo Code em conjunto com a API do Lumo, compatível com a da OpenAI, e informa que o **Lumo Ultra** inclui **US$ 50 mensais em créditos de API**, compartilhados entre o Lumo Code e aplicativos personalizados.[1][2]

## Provedores de modelos, planos e criptografia do Lumo Code

A Proton afirma que as solicitações processadas pelos modelos Lumo, cujo padrão é o `Lumo 2.0 Max`, são processadas em infraestrutura na Suíça e na União Europeia, nunca são usadas para treinar modelos e utilizam a criptografia de ponta a ponta U2L da Proton entre o cliente e o Lumo.[1][3] O acesso direto com uma conta Proton está disponível nos planos compatíveis (Lumo Ultra, planos empresariais do Lumo ou Proton Visionary). Todos os planos do Lumo permitem configurar chaves próprias de provedores ou servidores locais, com opções como `openai`, `openrouter`, `ollama`, `lmstudio` e o modo offline `mock`.[3]

As solicitações enviadas a provedores externos **não** usam criptografia U2L e estão sujeitas aos termos de privacidade do respectivo provedor.[3] Um **modo de privacidade** opcional substitui localmente dados sensíveis, como endereços de e-mail, números de cartão e chaves, por marcadores antes do envio das solicitações e restaura os valores originais quando as respostas chegam.[2][3]

## Modos de permissão e requisitos de aprovação do Lumo Code

O Lumo Code restringe a leitura e a gravação de arquivos à pasta do projeto em que foi iniciado e oferece quatro modos de permissão, alternados com `Shift+Tab`.[1][5]

| Modo | Lê arquivos | Edita arquivos | Executa comandos |
| --- | --- | --- | --- |
| `ask` (padrão) | Sim | Pede aprovação antes | Pede aprovação antes |
| `auto-edit` | Sim | Sim | Pede aprovação antes |
| `plan` | Sim | Não | Não |
| `yolo` | Sim | Sim | Sim |

Segundo a documentação da Proton, até no modo `yolo` ou após pressionar `a` (permitir durante a sessão), comandos de alto risco como `rm -rf`, `sudo`, `doas`, `curl ... | sh`, `git push --force`, `git reset --hard`, `git clean -fdx`, `git checkout .`, `dd`, `mkfs` e `chmod 777` sempre exigem aprovação.[5] Quando uma sessão lê conteúdo externo (uma página da web, um resultado de MCP, uma busca na web ou a saída de um comando de rede), o Lumo Code passa a pedir aprovação antes de executar comandos do shell, acessar URLs, fazer chamadas MCP que não sejam apenas de leitura ou editar arquivos. A exigência vale pelo restante da sessão para reduzir o risco de injeção de instruções (prompt injection), com exceção de até 20 repetições de links reproduzidos exatamente como aparecem em uma página recuperada.[5] A Proton recomenda executar o Lumo Code em um contêiner, em uma máquina virtual ou em um ambiente isolado de contêiner de desenvolvimento.[5]

## Sessões, revisão de código e verificação por assinatura no Lumo Code

Os registros locais das sessões são armazenados em **texto simples** em `~/.lumo/sessions/<project>/`, de modo que qualquer pessoa com acesso de leitura à pasta pessoal do usuário pode consultá-los.[6] Quando o usuário está conectado a uma conta Lumo, as mensagens concluídas são criptografadas no computador com uma chave do projeto antes de serem sincronizadas com a conta para acesso nos aplicativos do Lumo. A sincronização é desativada quando se usa `--no-sync`, `LUMO_NO_SYNC=1` ou `LUMO_API_KEY`. Saídas de ferramentas com mais de 8 KB são truncadas nas cópias sincronizadas e mantidas na íntegra localmente.[6] É possível retomar sessões (`lumo -c`, `lumo -r`), criar ramificações (`/fork`, `/rewind`) e trocar mensagens entre sessões locais ativas (`/peers`).[6]

Pressionar `Ctrl+R` ou usar `/review` abre uma comparação das alterações feitas pelo agente em formato unificado ou lado a lado, com comentários em linha e controles para reverter alterações.[7] Cada sessão mantém um registro encadeado por hashes e assinado com uma chave Ed25519 local (`~/.lumo/keys/device.ed25519`), que pode ser verificado com `lumo verify` ou `/verify`. A verificação inclui os registros vinculados de subagentes e confere se os arquivos gravados ainda correspondem ao que o agente escreveu.[7]

## Informações ainda não confirmadas sobre o Lumo Code

Até 20 de dezembro de 2026, todas as informações citadas sobre aspectos técnicos, criptografia e planos provinham exclusivamente do blog oficial, das páginas de suporte e dos guias para desenvolvedores da Proton.[1][2][3] Permanecem sem confirmação a existência de auditorias independentes de segurança ou privacidade que verifiquem as afirmações da Proton sobre criptografia, a existência de avaliações comparativas da qualidade do código em condições reais frente a agentes concorrentes e eventuais mudanças futuras nos critérios de elegibilidade para assinaturas ou nas faixas de créditos de API.[1][3]

## Perguntas frequentes

### O que é o Lumo Code?

O Lumo Code é um agente de IA de código aberto para programação no terminal, lançado pela Proton, sediada na Suíça, em 10 de dezembro de 2026, junto com a API do Lumo, compatível com a da OpenAI. Ele funciona no macOS, Windows e Linux. [1]

### Como o Lumo Code armazena as sessões localmente e como as sincroniza?

Os registros locais das sessões ficam em texto simples em ~/.lumo/sessions/<project>/. As cópias sincronizadas com a conta são criptografadas localmente com uma chave do projeto antes do envio, e as saídas de ferramentas com mais de 8 KB são truncadas nessas cópias. Usar --no-sync, LUMO_NO_SYNC=1 ou LUMO_API_KEY desativa a sincronização com a conta. [6]

### O que acontece depois que o Lumo Code lê uma página da web ou um resultado externo de MCP?

Para reduzir o risco de injeção de instruções, o Lumo Code pede confirmação ao usuário antes de executar comandos, acessar URLs, chamar ferramentas MCP que não sejam apenas de leitura ou editar arquivos durante o restante da sessão, mesmo nos modos auto-edit e yolo. A exceção permite repetir até 20 vezes links reproduzidos exatamente como foram recuperados. [5]

### Como funciona o comando lumo verify?

Cada sessão mantém entradas encadeadas por hashes e assinadas com uma chave Ed25519 local (~/.lumo/keys/device.ed25519). O comando lumo verify confere se as entradas foram alteradas ou reordenadas, verifica os registros vinculados de subagentes e verifica se os arquivos editados ainda correspondem ao que o agente escreveu. [7]

## Frases citáveis

- A Proton apresentou o Lumo Code e a API do Lumo, compatível com a da OpenAI, em 10 de dezembro de 2026 como ferramentas de código aberto para macOS, Windows e Linux. [1]
- O Lumo Ultra inclui US$ 50 mensais em créditos de API compartilhados entre o Lumo Code e aplicativos personalizados. Os planos compatíveis permitem acesso direto com uma conta Proton. [1][3]
- A Proton afirma que as solicitações aos modelos Lumo são processadas na Suíça e na União Europeia, não são usadas para treinar modelos e utilizam criptografia U2L. As chamadas a provedores externos seguem as políticas desses provedores. [1][3]
- O Lumo Code oferece quatro modos de permissão (ask, auto-edit, plan e yolo) e sempre pede aprovação para comandos destrutivos como rm -rf, sudo e git push --force. [5]
- Os registros locais das sessões em ~/.lumo/sessions/<project>/ ficam em texto simples. As cópias sincronizadas com a conta são criptografadas localmente e têm as saídas de ferramentas limitadas a 8 KB. [6]
- Cada sessão mantém um registro encadeado por hashes e assinado com uma chave Ed25519 local do dispositivo, verificável com lumo verify. [7]
- Até 20 de dezembro de 2026, permaneciam sem confirmação auditorias independentes de privacidade, avaliações comparativas de desempenho em tarefas de programação e mudanças futuras nos planos. [1][3]

## Linha do tempo

- 2026-12-10: A Proton anuncia o Lumo Code e a API do Lumo como produtos de código aberto, junto com o Lumo Ultra (US$ 50 mensais em créditos de API). [1]

## Fontes

1. Lumo Code and API: Private AI for coding and building. Proton. publicado 2026-12-10. https://proton.me/blog/lumo-code-api (verificado 2026-12-20; tier 3: official site)
2. Lumo Code: Private AI coding for your terminal. Proton. https://proton.me/lumo/code (verificado 2026-12-20; tier 3: official site)
3. Lumo Code: Signing in, plans, and API keys. Proton Support. https://proton.me/support/lumo-code-signing-in-plans-and-api-keys (verificado 2026-12-20; tier 3: official site)
4. Get started with Lumo Code. Proton for Developers. https://developer.proton.me/lumo-code/guides/get-started (verificado 2026-12-20; tier 3: official site)
5. Permission modes and approvals | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/permissions (verificado 2026-12-20; tier 3: official site)
6. Resume, branch and sync sessions | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/sessions (verificado 2026-12-20; tier 3: official site)
7. Review and verify what the agent did | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/review-and-verify (verificado 2026-12-20; tier 3: official site)

## Citar esta página

Mimirwiki. "Lumo Code." Versão 3baa0e8e, 2026-12-20. https://mimirwiki.com/pt/wiki/lumo-code
---

Canonical page: [https://mimirwiki.com/pt/wiki/lumo-code](https://mimirwiki.com/pt/wiki/lumo-code)
