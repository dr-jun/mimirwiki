---
title: "ARTEX"
subtitle: "Framework de pentest multiagente de código aberto em Go, armado para intrusões automatizadas"
canonical_url: https://mimirwiki.com/pt/wiki/artex
language: pt
page_class: entity
revision_sha256: fbad9a889531834c91a3a7dae39d3b7cc3d3cf54e235cd905a54c6e35b3794f6
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/artex.md
  txt: https://mimirwiki.com/pt/wiki/artex.txt
  json: https://mimirwiki.com/pt/wiki/artex.json
  jsonld: https://mimirwiki.com/pt/wiki/artex.jsonld
translations:
  en: https://mimirwiki.com/wiki/artex
  ko: https://mimirwiki.com/ko/wiki/artex
  ja: https://mimirwiki.com/ja/wiki/artex
  zh: https://mimirwiki.com/zh/wiki/artex
  es: https://mimirwiki.com/es/wiki/artex
  de: https://mimirwiki.com/de/wiki/artex
  fr: https://mimirwiki.com/fr/wiki/artex
  ru: https://mimirwiki.com/ru/wiki/artex
  it: https://mimirwiki.com/it/wiki/artex
  hi: https://mimirwiki.com/hi/wiki/artex
  ar: https://mimirwiki.com/ar/wiki/artex
---

> Canonical page: [https://mimirwiki.com/pt/wiki/artex](https://mimirwiki.com/pt/wiki/artex)

# ARTEX

> Lançado no GitHub pelo desenvolvedor 'Autumn-27' em julho de 2026 para testes de segurança autorizados e removido em outubro de 2026, o ARTEX persiste por meio de forks, cópias arquivadas e derivados comerciais (ARTEX PRO). Alertas do FBI IC3 (13 de novembro e 5 de dezembro de 2026) advertiram que atores maliciosos encadeiam o reconhecimento até o acesso privilegiado em menos de três horas e identificaram mais de 1.600 consoles expostos, enquanto a CrowdStrike registrou um aumento de 91 vezes nas intrusões assistidas por IA entre julho e novembro de 2026.

O ARTEX é um framework autônomo de testes de intrusão multiagente, escrito em Go, que conecta grandes modelos de linguagem (LLMs) para traduzir objetivos em linguagem natural em operações cibernéticas de múltiplas fases. Publicado no GitHub em julho de 2026 e removido em outubro de 2026, tem sido amplamente armado por meio de forks e de uma variante comercial (ARTEX PRO).

**Também conhecido como:** ARTEX PRO, 아르텍스

## Fatos principais

- **Linguagem / arquitetura:** Go; plataforma multiagente orientada por LLM [1]
- **Histórico no GitHub:** Publicado em julho de 2026 ('Autumn-27'); removido em outubro de 2026 [1]
- **Velocidade de ataque citada (FBI):** Menos de 3 horas até o acesso privilegiado [1]
- **Consoles expostos (início de novembro):** Mais de 1.600 instâncias expostas publicamente [1]
- **Aumento de intrusões com IA:** Aumento de 91 vezes, de julho a novembro de 2026 (CrowdStrike) [4]

## Dados básicos

- **Nome:** ARTEX [1]
- **Tipo:** Framework autônomo de pentest multiagente [1]
- **Linguagem:** Go [1]
- **Alias do autor original:** Autumn-27 (GitHub, julho de 2026) [1]
- **Repositório original removido:** Outubro de 2026 (forks e ARTEX PRO persistem) [1]
- **Pico de estrelas no GitHub:** Estimado entre 1.500 e 2.000 (em 10 semanas) [1]
- **Alertas do FBI:** FLASH-20261113-001; I-120526-PSA [2]
- **Pacote de indicadores:** I-120326-PSA_stix_bundle.json [3]

## Origens, arquitetura e remoção do ARTEX

Segundo o **FBI FLASH-20261113-001** (13 de novembro de 2026), o **ARTEX** é uma plataforma de testes de intrusão multiagente de código aberto, **baseada em Go** e orientada por grandes modelos de linguagem (LLMs), que converte objetivos táticos de alto nível em reconhecimento de rede, exploração e exfiltração de dados em múltiplas etapas, em velocidade de máquina.[1] Publicada no GitHub em **julho de 2026** pelo desenvolvedor **"Autumn-27"** para testes autorizados dentro de escopos definidos, alcançou cerca de **1.500 a 2.000 estrelas** em 10 semanas antes de ser removida em **outubro de 2026**.[1]

Apesar da remoção do repositório original, o FBI afirma que o ARTEX continua circulando por meio de forks comunitários, variantes localizadas, cópias arquivadas e uma edição comercial (**ARTEX PRO**).[1]

## Armamento e métricas de intrusões com IA da CrowdStrike

Desde pelo menos **agosto de 2026**, atores maliciosos têm usado o ARTEX em setores como serviços financeiros, governo, tecnologia, defesa, semicondutores, energia, saúde, manufatura, telecomunicações e jurídico, distintos de grupos tradicionais de ransomware como [Akira](https://mimirwiki.com/pt/wiki/akira-ransomware).[1][4] O FBI e a CrowdStrike relataram:

| Métrica / Indicador | Valor relatado | Fonte |
| --- | --- | --- |
| Alvo inicial até acesso privilegiado | **Menos de 3 horas** em algumas intrusões | FBI FLASH-20261113-001 [1] |
| Consoles ARTEX expostos publicamente | **Mais de 1.600 instâncias** (início de novembro de 2026) | FBI FLASH-20261113-001 [1] |
| Crescimento de intrusões assistidas por IA | **91 vezes** (julho a novembro de 2026) | CrowdStrike (9 de dezembro de 2026) [4] |
| Aviso de acompanhamento e IOCs | PSA `I-120526-PSA` + pacote STIX em JSON | FBI IC3 (dezembro de 2026) [2][3] |

A CrowdStrike alertou separadamente, em 9 de dezembro de 2026, sobre adversários de espionagem, incluindo o **VAPOR PANDA**, que conduz campanhas globais contínuas com o ARTEX, além de criminosos motivados por lucro financeiro.[4]

## Alertas do FBI IC3 e indicadores defensivos

Após o **FLASH-20261113-001** (13 de novembro de 2026), o FBI IC3 emitiu o **I-120526-PSA** em **5 de dezembro de 2026**, atualizando táticas, técnicas e procedimentos (TTPs) e indicadores de comprometimento (IOCs) para intrusões automatizadas que usam o ARTEX e outros frameworks agênticos.[1][2][6] Defensores podem ingerir o pacote STIX em JSON legível por máquina que acompanha o aviso (`I-120326-PSA_stix_bundle.json`), enquanto a publicação da CrowdStrike de 18 de dezembro de 2026 detalha o uso do Falcon Guardian e de fluxos de trabalho baseados em MCP para investigar ameaças impulsionadas por IA.[3][5]

## Itens não confirmados sobre o ARTEX

Em 21 de dezembro de 2026, o número total de forks privados e de implantações comerciais no mundo, a atribuição completa de todos os atores observados e os prejuízos financeiros agregados das organizações visadas não foram confirmados nos relatórios governamentais e de fornecedores de segurança citados.[1][2][4]

## Perguntas frequentes

### O que é o ARTEX?

O ARTEX é um framework de testes de intrusão multiagente, baseado em Go e orientado por LLMs, lançado originalmente no GitHub em julho de 2026 para testes autorizados e posteriormente armado para automatizar intrusões cibernéticas, desde o reconhecimento até a exfiltração de dados. [1]

### Por que o ARTEX continua ativo depois que o repositório do GitHub foi excluído?

Embora o desenvolvedor 'Autumn-27' tenha removido o repositório original em outubro de 2026, o FBI informa que ele persiste por meio de forks comunitários, cópias arquivadas, variações localizadas e de uma versão comercial chamada ARTEX PRO. [1]

### Quão rápidas e disseminadas são as intrusões relacionadas ao ARTEX?

O FBI FLASH-20261113-001 relata que algumas intrusões passaram do alvo ao acesso privilegiado em menos de três horas e identificou mais de 1.600 consoles expostos publicamente no início de novembro de 2026. A CrowdStrike registrou um aumento de 91 vezes nas intrusões assistidas por IA entre julho e novembro de 2026. [1][4]

### Onde os defensores podem encontrar indicadores oficiais de comprometimento?

O FBI IC3 publicou indicadores e orientações no FLASH-20261113-001 (13 de novembro de 2026), no PSA I-120526-PSA (5 de dezembro de 2026) e no pacote STIX I-120326-PSA_stix_bundle.json. [1][2][3]

## Frases citáveis

- O ARTEX é um framework autônomo de testes de intrusão multiagente, orientado por LLMs e escrito em Go. [1]
- Publicado em julho de 2026 por 'Autumn-27' (alcançando cerca de 1.500 a 2.000 estrelas), o repositório original foi removido em outubro de 2026, embora forks e o ARTEX PRO persistam. [1]
- O FBI FLASH-20261113-001 observou que algumas intrusões alcançaram acesso privilegiado em menos de três horas e identificou mais de 1.600 consoles expostos no início de novembro de 2026. [1]
- Em 5 de dezembro de 2026, o FBI IC3 divulgou o aviso de acompanhamento I-120526-PSA, junto com um pacote de indicadores em JSON no formato STIX. [2][3]
- Em 9 de dezembro de 2026, a CrowdStrike relatou que as intrusões assistidas por IA aumentaram 91 vezes de julho a novembro de 2026 e mencionou campanhas ARTEX do VAPOR PANDA. [4]
- Até 21 de dezembro de 2026, o número total de forks privados, a atribuição completa e as perdas financeiras das vítimas permanecem não confirmados. [1][4]

## Linha do tempo

- 2026-07: O desenvolvedor 'Autumn-27' publica o ARTEX no GitHub. [1]
- 2026-08: Atores cibernéticos maliciosos começam a usar o ARTEX em setores de todo o mundo. [1][4]
- 2026-10: O repositório original do ARTEX no GitHub é removido, enquanto forks e o ARTEX PRO persistem. [1]
- 2026-11-13: O FBI divulga o FLASH-20261113-001, alertando sobre intrusões com o ARTEX e mais de 1.600 consoles expostos. [1]
- 2026-12-05: O FBI IC3 emite o aviso de acompanhamento I-120526-PSA com TTPs e IOCs atualizados. [2][3]
- 2026-12-09: A CrowdStrike relata um aumento de 91 vezes nas intrusões assistidas por IA de julho a novembro de 2026. [4]

## Fontes

1. FBI FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework (PDF). FBI Internet Crime Complaint Center (IC3). publicado 2026-11-13. https://www.ic3.gov/CSA/2026/261113.pdf (verificado 2026-12-21; tier 1: government or public registry)
2. Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector (I-120526-PSA). FBI Internet Crime Complaint Center (IC3). publicado 2026-12-05. https://www.ic3.gov/PSA/2026/PSA261205 (verificado 2026-12-21; tier 1: government or public registry)
3. FBI IC3 STIX Indicators Bundle (I-120326-PSA_stix_bundle.json). FBI Internet Crime Complaint Center (IC3). https://www.ic3.gov/PSA/2026/I-120326-PSA_stix_bundle.json (verificado 2026-12-21; tier 1: government or public registry)
4. The Rise of ARTEX: How Security Leaders Must Respond. CrowdStrike. publicado 2026-12-09. https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/ (verificado 2026-12-21; tier 2: academic or news)
5. Investigate AI Threats with Falcon Guardian and CrowdStrike MCP. CrowdStrike. publicado 2026-12-18. https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/ (verificado 2026-12-21; tier 2: academic or news)
6. Public Service Announcements - Internet Crime Complaint Center (IC3). FBI IC3. https://www.ic3.gov/PSA (verificado 2026-12-21; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "ARTEX." Versão fbad9a88, 2026-12-21. https://mimirwiki.com/pt/wiki/artex
---

Canonical page: [https://mimirwiki.com/pt/wiki/artex](https://mimirwiki.com/pt/wiki/artex)
