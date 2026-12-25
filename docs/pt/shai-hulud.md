---
title: "Shai-Hulud (Worm de Cadeia de Suprimentos)"
subtitle: "Família de worms autopropagáveis da cadeia de suprimentos de software visando o npm, o GitHub e credenciais de desenvolvedores"
canonical_url: https://mimirwiki.com/pt/wiki/shai-hulud
language: pt
page_class: entity
revision_sha256: 087c0555e9ad0b164919291416552816878be49a1971d6d8026f4fb78290d0e1
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/shai-hulud.md
  txt: https://mimirwiki.com/pt/wiki/shai-hulud.txt
  json: https://mimirwiki.com/pt/wiki/shai-hulud.json
  jsonld: https://mimirwiki.com/pt/wiki/shai-hulud.jsonld
translations:
  en: https://mimirwiki.com/wiki/shai-hulud
  ko: https://mimirwiki.com/ko/wiki/shai-hulud
  ja: https://mimirwiki.com/ja/wiki/shai-hulud
  zh: https://mimirwiki.com/zh/wiki/shai-hulud
  es: https://mimirwiki.com/es/wiki/shai-hulud
  de: https://mimirwiki.com/de/wiki/shai-hulud
  fr: https://mimirwiki.com/fr/wiki/shai-hulud
  ru: https://mimirwiki.com/ru/wiki/shai-hulud
  it: https://mimirwiki.com/it/wiki/shai-hulud
  hi: https://mimirwiki.com/hi/wiki/shai-hulud
  ar: https://mimirwiki.com/ar/wiki/shai-hulud
---

> Canonical page: [https://mimirwiki.com/pt/wiki/shai-hulud](https://mimirwiki.com/pt/wiki/shai-hulud)

# Shai-Hulud (Worm de Cadeia de Suprimentos)

> Shai-Hulud é uma família de worms autopropagáveis de cadeia de suprimentos que surgiu em setembro de 2025, roubando credenciais do npm, GitHub e serviços em nuvem para infectar automaticamente pacotes adicionais. Ondas posteriores incluíram o Shai-Hulud 2.0, o Mini Shai-Hulud (npm e PyPI) e o ChainDrop em agosto de 2026. A atribuição completa dos atores da ameaça permanece não confirmada, e especialistas em defesa enfatizam a desativação de scripts de instalação, a rotação de segredos e o uso de tokens de curta duração.

Shai-Hulud é uma família de worms autopropagáveis de cadeia de suprimentos de software observada pela primeira vez em setembro de 2025, visando o ecossistema de pacotes npm e pipelines de CI/CD de desenvolvedores. Em vez de depender apenas de typosquatting isolado, as variantes coletam credenciais de desenvolvedores, repositórios e nuvem de máquinas infectadas ou executores de compilação e republicam automaticamente versões comprometidas de pacotes dependentes acessíveis por meio desses tokens. Entre o final de 2025 e agosto de 2026, pesquisadores de segurança documentaram múltiplas ondas, incluindo Shai-Hulud 2.0, Mini Shai-Hulud (abrangendo tanto npm quanto PyPI) e a campanha ChainDrop de agosto de 2026. A autoria geral das campanhas permanece não confirmada, embora a Unit 42 da Palo Alto Networks tenha atribuído as ondas do Mini Shai-Hulud de maio de 2026 ao TeamPCP, observando que a atividade de imitadores complica a atribuição.

**Também conhecido como:** Shai-Hulud, Shai-Hulud 2.0, Mini Shai-Hulud, ChainDrop

## Fatos principais

- **Primeira onda observada:** 15 de setembro de 2025 (mais de 180 pacotes npm em 24h) [2]
- **Escala da onda ChainDrop:** Mais de 400 pacotes distintos (Veracode/Unit 42) / mais de 1.300 versões de pacotes (CSA) (em 2026-08-06) [1]
- **Ecossistemas afetados:** npm (todas as ondas); PyPI também atingido no Mini Shai-Hulud de maio de 2026 [3]
- **Status de atribuição:** Não confirmada no geral; a Unit 42 atribuiu as ondas de maio de 2026 ao TeamPCP (em 2026-07-15) [4]

## Dados básicos

- **Categoria:** Família de worms autopropagáveis da cadeia de suprimentos de software [1]
- **Primeira onda documentada:** 2025-09-15 (npm) [2]
- **Ondas nomeadas:** Shai-Hulud, Shai-Hulud 2.0, Shai-Hulud: The Third Coming, Mini Shai-Hulud, ChainDrop [1]
- **Registros visados:** npm (principal), PyPI (onda de maio de 2026) [3]
- **Estágio de execução:** Scripts de ciclo de vida de pacotes (postinstall / preinstall) [2]
- **Alvos principais:** Tokens do npm, tokens do GitHub, credenciais de nuvem/CI/CD, hooks locais de IDE [6]
- **Atribuição:** Não confirmada no geral; imitadores (copycats) observados [4]
- **Principais órgãos notificadores:** CSA Singapore, AWS Security, Microsoft, Unit 42, Veracode [1]

## Variantes do Shai-Hulud e cronologia das campanhas documentadas

Comunicados de segurança distinguem várias ondas entre setembro de 2025 e agosto de 2026, apontando diferenças nas métricas de escala (pacotes distintos em comparação com versões publicadas) e na forma como os pesquisadores classificam as variantes posteriores.[1][3][4]

| Campanha / nome | Período relatado | Escopo relatado pelas fontes | Classificação na fonte |
| --- | --- | --- | --- |
| Shai-Hulud (inicial) | 15 de setembro de 2025 | Mais de 180 pacotes npm em 24 horas (AWS) | Onda inicial de worm autopropagável (após o comprometimento separado de Chalk/Debug em 8 de setembro envolvendo 18 pacotes) |
| Shai-Hulud 2.0 | 24 de nov. a 1 de dez. de 2025 | Centenas de pacotes npm, incluindo contas de mantenedores vinculadas a Zapier, PostHog e Postman (Microsoft) | Segunda grande onda, adicionando execução via `preinstall` e cargas úteis (payloads) baseadas em Bun |
| Shai-Hulud: The Third Coming | Iniciada em 22 de abril de 2026 | Observada pela Unit 42 (contagem de pacotes não informada no resumo) | Campanha separada de abril de 2026 fazendo referência ao nome Shai-Hulud |
| Mini Shai-Hulud | 29 de abril e 11 de maio de 2026 | Mais de 170 pacotes npm e 2 pacotes PyPI em 404 versões (Microsoft) | Ressurgimento rastreado pela Microsoft abrangendo npm e PyPI simultaneamente |
| ChainDrop | Início de agosto de 2026 (comunicado em 6 de ago.) | Mais de 400 pacotes distintos (Veracode, Unit 42) ou mais de 1.300 versões de pacotes / 2 bilhões de downloads mensais (CSA Singapore), incl. `keyv`, `cacheable`, `flat-cache` | A CSA o define como uma "variante da família de malware Shai-Hulud"; a Veracode cita a Microsoft identificando-o como uma "variante do Mini Shai-Hulud" |

A atribuição geral para a onda inicial do Shai-Hulud, o Shai-Hulud 2.0 e o ChainDrop não é confirmada nos comunicados analisados.[1][2][3] A Unit 42 da Palo Alto Networks atribuiu duas ondas do Mini Shai-Hulud de maio de 2026 ao `TeamPCP`, alertando que atividades de imitadores tornam a atribuição subsequente cada vez mais difícil.[4]

## Mecanismo conceitual e evolução do Shai-Hulud

Ao contrário de pacotes isolados de typosquatting, um worm de cadeia de suprimentos transforma fluxos de trabalho padrão de instalação de pacotes e identidades confiáveis de mantenedores em vetores de ataque.[2][5]

- **Gatilho inicial durante a instalação:** As infecções do início de setembro de 2025 exploravam hooks `postinstall`, enquanto o Shai-Hulud 2.0, o Mini Shai-Hulud e o ChainDrop migraram para scripts de ciclo de vida `preinstall` ou dependências opcionais, permitindo que o código fosse executado automaticamente durante a instalação rotineira de dependências, antes da execução de testes ou revisões.[2][3][6]
- **Coleta de credenciais:** Uma vez em execução na estação de trabalho de um desenvolvedor ou em um executor (runner) de CI/CD, as variantes vasculham arquivos, endpoints de metadados em nuvem ou (no ChainDrop, segundo a Unit 42) a memória ativa do executor de compilação em busca de tokens de publicação do npm, tokens do GitHub, credenciais de nuvem, segredos do Kubernetes/Vault e chaves SSH.[3][5][6]
- **Autopropagação e persistência:** Os tokens de publicação recuperados são usados para baixar pacotes downstream legítimos, injetar o carregador (loader) sem interromper visivelmente a funcionalidade esperada, incrementar versões de correção (patch) e republicá-los.[5][6] Variantes posteriores também estabeleceram persistência em ferramentas locais de desenvolvimento, como hooks de configuração do VS Code ou do Claude Code, criaram repositórios alternativos no GitHub para exfiltração (às vezes assumindo nomes de desenvolvedores conhecidos nos metadados de commit ou exibindo descrições com referências ao Shai-Hulud) e, no caso do ChainDrop, consultaram contratos inteligentes da rede Ethereum para localizar dinamicamente a infraestrutura de comando e controle.[1][3][5][6]

A Veracode também destacou que múltiplas ondas do ChainDrop apresentavam assinaturas válidas de proveniência ou SLSA, demonstrando que a simples presença de assinaturas não é suficiente para detectar versões comprometidas publicadas por meio de credenciais roubadas de mantenedores.[5]

## Controles defensivos e recomendações de resposta a incidentes para o Shai-Hulud

Comunicados da CSA Singapore, AWS Security, Microsoft, Palo Alto Networks Unit 42 e Veracode convergem para controles preventivos em camadas e contenção rápida de credenciais, em vez de depender apenas de varreduras pontuais de vulnerabilidades.[1][2][3][4][5][6]

- **Controle de execução e higiene de dependências:** Desativar scripts automáticos de ciclo de vida durante a instalação (`--ignore-scripts`) sempre que viável, exigir arquivos de bloqueio de dependências (lockfiles) fixados em versões verificadas ou hashes SHA de commit, aplicar períodos de espera (cooldown) antes de adotar versões recém-publicadas, manter listas atualizadas de materiais de software e de pipeline (SBOMs e PBOMs) e executar análise contínua de composição de software (SCA) ou firewalls de pacotes em repositórios e pipelines de CI/CD.[1][5][6]
- **Fortalecimento de credenciais:** Eliminar tokens de longa duração de publicação e de nuvem em favor de autenticação de curta duração via OpenID Connect (OIDC) e publicação confiável (trusted publishing) do npm, aplicar escopos de privilégio mínimo às identidades de CI/CD e exigir autenticação multifator resistente a phishing (como WebAuthn em vez de apenas TOTP) e verificação de assinatura de commits.[2][3][6]
- **Contenção e recuperação após exposição:** Tratar qualquer estação de trabalho ou executor de compilação que tenha instalado um pacote afetado como potencialmente comprometido; isolar e reconstruir o ambiente a partir de fontes limpas, revogar e rotacionar imediatamente todos os segredos acessíveis do npm, GitHub, nuvem, SSH, Kubernetes e Vault, além de auditar repositórios do GitHub, fluxos de trabalho do GitHub Actions e hooks de ferramentas de desenvolvimento em busca de adições não autorizadas ou repositórios contendo marcadores do Shai-Hulud.[1][2][3][5]
- **Monitoramento de saída e de tempo de execução:** Restringir o tráfego de saída de rede (egress) nos executores de CI/CD, utilizar agentes de compilação efêmeros e correlacionar telemetria de endpoints, contêineres e tempo de execução para detectar inicializações inesperadas de scripts ou anomalias no acesso a segredos.[3][6]

## Limites dos relatos sobre o Shai-Hulud e detalhes não confirmados

Em 23 de dezembro de 2026, fatos públicos importantes permanecem sem confirmação nos comunicados oficiais.[1][4] Primeiro, nenhuma acusação formal de autoridades policiais ou atribuição conclusiva conjunta de múltiplas agências identifica os operadores por trás do worm Shai-Hulud inicial de setembro de 2025, do Shai-Hulud 2.0 ou da campanha ChainDrop de agosto de 2026, e a Unit 42 destacou especificamente que a atividade de imitadores obscurece a atribuição.[1][4] Segundo, as perdas financeiras totais entre as organizações afetadas em todo o mundo não foram compiladas publicamente nos comunicados analisados.[1][5]

Terceiro, as contagens de pacotes relatadas variam dependendo de os comunicados contabilizarem pacotes distintos (por exemplo, mais de 400 na Veracode e na Unit 42 para o ChainDrop) ou versões individuais publicadas (mais de 1.300 versões de pacotes na CSA Singapore), e as fontes analisadas não anunciam um cronograma definido para o bloqueio totalmente automatizado de pacotes maliciosos no npm e no PyPI.[1][5][6]

## Perguntas frequentes

### O ChainDrop é considerado parte da família Shai-Hulud?

Sim, segundo a formulação dos comunicados oficiais. A CSA Singapore descreve o ChainDrop como uma variante autopropagável da família de malware Shai-Hulud, e a Veracode cita a Microsoft Threat Intelligence identificando-o como uma variante do Mini Shai-Hulud. [1][5]

### Quem está por trás do Shai-Hulud e do ChainDrop?

A atribuição geral para a onda inicial do Shai-Hulud, o Shai-Hulud 2.0 e o ChainDrop permanece não confirmada nos comunicados analisados. A Unit 42 da Palo Alto Networks atribuiu as ondas do Mini Shai-Hulud de maio de 2026 ao TeamPCP, alertando que a atividade de imitadores dificulta atribuições futuras. [1][4]

### Assinaturas de proveniência ou SLSA garantem que um pacote está seguro contra o ChainDrop?

Não. A Veracode relatou que assinaturas válidas de proveniência/SLSA apareceram em múltiplas ondas do ChainDrop porque credenciais legítimas de mantenedores foram usadas para publicar as atualizações maliciosas. [5]

### Quais são as defesas de maior prioridade recomendadas pelas agências de segurança?

As principais recomendações incluem desativar scripts de ciclo de vida na instalação (`--ignore-scripts`), fixar dependências e adotar períodos de espera (cooldowns) para pacotes, migrar para OIDC de curta duração ou publicação confiável (trusted publishing) do npm com autenticação 2FA via WebAuthn, isolar e reconstruir executores de CI/CD comprometidos e rotacionar imediatamente todos os tokens e segredos de nuvem acessíveis. [1][2][3][6]

## Frases citáveis

- O worm inicial Shai-Hulud para npm surgiu em 15 de setembro de 2025, comprometendo mais de 180 pacotes npm em 24 horas, de acordo com a AWS Security. [2]
- A Microsoft documentou o Shai-Hulud 2.0 (24 de novembro a 1 de dezembro de 2025) e o ressurgimento do Mini Shai-Hulud em 11 de maio de 2026, abrangendo mais de 170 pacotes npm e 2 pacotes PyPI em 404 versões maliciosas. [3]
- A CSA Singapore classifica o ChainDrop (agosto de 2026) como uma variante da família Shai-Hulud que afetou mais de 1.300 versões de pacotes npm com um total combinado de 2 bilhões de downloads mensais; a Veracode e a Unit 42 citam mais de 400 pacotes distintos. [1][5][6]
- A autoria geral do Shai-Hulud e do ChainDrop não é confirmada, embora a Unit 42 tenha atribuído as ondas de maio de 2026 do Mini Shai-Hulud ao TeamPCP, observando a ocorrência de atividades de imitadores. [4]
- A Veracode relatou que múltiplas ondas do ChainDrop continham assinaturas válidas de proveniência/SLSA, de modo que apenas a verificação de assinatura não impediu o comprometimento. [5]
- Especialistas em defesa recomendam desativar scripts de ciclo de vida (`--ignore-scripts`), rotacionar credenciais expostas, adotar OIDC de curta duração e publicação confiável (trusted publishing) com autenticação 2FA via WebAuthn, além de impor executores de CI/CD efêmeros e rastreamento via SBOM/PBOM. [1][2][3][6]

## Linha do tempo

- 2025-09-08: Comprometimento separado de mantenedor npm envolvendo Chalk/Debug afeta 18 pacotes (uma semana antes do Shai-Hulud). [2]
- 2025-09-15: Worm inicial autopropagável Shai-Hulud no npm compromete mais de 180 pacotes em 24 horas. [2]
- 2025-11-24: Shai-Hulud 2.0 passa a usar hooks preinstall e cargas úteis (payloads) baseadas em Bun (observado até 1 de dezembro de 2025). [3]
- 2026-04-22: A Unit 42 observa uma campanha usando a string 'Shai-Hulud: The Third Coming', seguida pelo Mini Shai-Hulud em 29 de abril. [4]
- 2026-05-11: A Microsoft documenta o ressurgimento do Mini Shai-Hulud abrangendo tanto o npm quanto o PyPI (404 versões maliciosas). [3]
- 2026-08-06: A CSA Singapore emite o comunicado AD-2026-009 sobre a variante ChainDrop que afeta o keyv e pacotes npm relacionados. [1]

## Fontes

1. Ongoing npm Supply Chain Attack Affecting Keyv and Related Packages ("Shai-Hulud" Worm). Cyber Security Agency of Singapore (CSA). publicado 2026-08-06. https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-009/ (verificado 2026-12-23; tier 1: government or public registry)
2. Defending against supply chain attacks like Chalk/Debug and the Shai-Hulud worm. AWS Security Blog. publicado 2025-10-02. https://aws.amazon.com/blogs/security/defending-against-supply-chain-attacks-like-chalk-debug-and-the-shai-hulud-worm/ (verificado 2026-12-23; tier 2: academic or news)
3. Shai-Hulud 2.0: Guidance for detecting, investigating, and defending against the supply chain attack. Microsoft Security Blog. publicado 2025-12-09. https://www.microsoft.com/en-us/security/blog/2025/12/09/shai-hulud-2-0-guidance-for-detecting-investigating-and-defending-against-the-supply-chain-attack/ (verificado 2026-12-23; tier 2: academic or news)
4. The npm Threat Landscape: Attack Surface and Mitigations (Updated July 15). Palo Alto Networks Unit 42. publicado 2026-07-15. https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/ (verificado 2026-12-23; tier 2: academic or news)
5. What To Do About ChainDrop and Software Supply Chain Security. Veracode Threat Research. publicado 2026-08-07. https://www.veracode.com/blog/chaindrop-npm-supply-chain-worm/ (verificado 2026-12-23; tier 2: academic or news)
6. Connecting the Dots: Securing the Overlooked Corners of the Software Development Lifecycle (SDLC) Supply Chain. Palo Alto Networks Unit 42. publicado 2026-08-21. https://unit42.paloaltonetworks.com/sdlc-supply-chain/ (verificado 2026-12-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Shai-Hulud (Worm de Cadeia de Suprimentos)." Versão 087c0555, 2026-12-23. https://mimirwiki.com/pt/wiki/shai-hulud
---

Canonical page: [https://mimirwiki.com/pt/wiki/shai-hulud](https://mimirwiki.com/pt/wiki/shai-hulud)
