---
title: "Política de Escalonamento Responsável da Anthropic"
subtitle: "Estrutura voluntária da Anthropic para a gestão de riscos de IA, que estabelece limiares de capacidade, regras para relatórios de risco e medidas de mitigação"
canonical_url: https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy
language: pt
page_class: entity
revision_sha256: 689ea76f286a223044fbebd9f3fed932936cc254996955779228e8ed65126a1e
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy.md
  txt: https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy.txt
  json: https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy.json
  jsonld: https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy.jsonld
translations:
  en: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy
  ko: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy
  ja: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy
  zh: https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy
  es: https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy
  de: https://mimirwiki.com/de/wiki/anthropic-responsible-scaling-policy
  fr: https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy
  ru: https://mimirwiki.com/ru/wiki/anthropic-responsible-scaling-policy
  it: https://mimirwiki.com/it/wiki/anthropic-responsible-scaling-policy
  hi: https://mimirwiki.com/hi/wiki/anthropic-responsible-scaling-policy
  ar: https://mimirwiki.com/ar/wiki/anthropic-responsible-scaling-policy
---

> Canonical page: [https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy)

# Política de Escalonamento Responsável da Anthropic

> A Política de Escalonamento Responsável (RSP) é a estrutura de segurança que a Anthropic administra internamente desde setembro de 2023. Sua versão 3.4 entrou em vigor em 8 de julho de 2026. Em duas atualizações de 10 de dezembro de 2026 sobre o modelo interno Model 7, a Anthropic reclassificou de "baixo" para "incerto" o risco catastrófico da P&D automatizada em IA, manteve o risco de desalinhamento como "baixo", com menor confiança, e adiou em pelo menos seis semanas sua próxima grande rodada de pré-treinamento.

A Política de Escalonamento Responsável da Anthropic (Responsible Scaling Policy, RSP) é uma estrutura voluntária de gestão de riscos introduzida pela Anthropic em 19 de setembro de 2023 para lidar com os riscos catastróficos de modelos avançados de IA. Em sua versão 3.4 desde 8 de julho de 2026, a política define limiares de capacidade, regras para a publicação de relatórios de risco, medidas de mitigação relacionadas à segurança e ao alinhamento e procedimentos de revisão interna.

**Também conhecido como:** Anthropic RSP, Responsible Scaling Policy

## Fatos principais

- **Organização responsável pela publicação:** Anthropic [4]
- **Entrada em vigor inicial:** 2023-09-19 (versão 1.0) [4]
- **Versão vigente da política:** Versão 3.4 (em vigor desde 2026-07-08) (em 2026-12-12) [4]
- **Classificação da P&D em IA em dezembro de 2026:** Incerto (classificado como baixo em agosto de 2026) (em 2026-12-10) [1]
- **Adiamento do pré-treinamento:** Pelo menos seis semanas (até janeiro) (em 2026-12-10) [1]

## Dados básicos

- **Nome da política:** Política de Escalonamento Responsável da Anthropic (RSP) [4]
- **Organização:** Anthropic [4]
- **Data inicial de vigência:** 2023-09-19 (v1.0) [4]
- **Versão vigente:** Versão 3.4 (em vigor desde 2026-07-08) (em 2026-12-12) [4]
- **Cargo de supervisão:** Responsável pelo escalonamento responsável (Responsible Scaling Officer, RSO) [2]
- **Relatórios de risco recentes:** Relatórios de fevereiro e agosto de 2026 e atualizações de 10 de dezembro de 2026 (em 2026-12-10) [4]
- **Modelo interno avaliado:** Model 7 (sem lançamento público) (em 2026-12-10) [1]
- **Prazos das medidas de mitigação:** Adiamento de pelo menos seis semanas no pré-treinamento e período experimental de espera de 14 dias (em 2026-12-10) [2]

## Histórico e estrutura de governança da Política de Escalonamento Responsável da Anthropic

A [Anthropic](https://mimirwiki.com/pt/wiki/anthropic) introduziu a versão 1.0 de sua Política de Escalonamento Responsável (RSP) em 19 de setembro de 2023. A política passou pelas versões 2.0 (15 de outubro de 2024), 2.1 (31 de março de 2025), 2.2 (14 de maio de 2025), 3.0 (24 de fevereiro de 2026), 3.1 a 3.3 (entre abril e maio de 2026) e 3.4, em vigor desde 8 de julho de 2026.[4][7] Em paralelo às [avaliações mais amplas de segurança da IA de fronteira](https://mimirwiki.com/pt/wiki/frontier-ai-safety-evaluations), a RSP estabelece limiares de capacidade aplicáveis à empresa, relatórios periódicos de risco (incluindo as edições de fevereiro e agosto de 2026), metas do Roteiro de Segurança de Fronteira (Frontier Safety Roadmap) e processos de revisão adversarial.[4][6]

Pela versão 3.4 da RSP, a Anthropic se compromete a publicar uma análise dos riscos pertinentes de um modelo específico em até 30 dias após o Responsible Scaling Officer (RSO) determinar que um modelo implantado internamente pode apresentar riscos de desalinhamento de alto impacto ou de pesquisa e desenvolvimento (P&D) automatizados em IA significativamente superiores aos de modelos analisados anteriormente.[3] A aprovação do RSO também é exigida antes de rodadas de treinamento ou implantações que envolvam um aumento substancial de capacidade.[2]

## Atualizações de dezembro de 2026 sobre os riscos do Model 7 na Política de Escalonamento Responsável da Anthropic

Em 10 de dezembro de 2026, a Anthropic publicou duas atualizações do relatório de risco de agosto de 2026 sobre um modelo implantado internamente, denominado "Model 7".[1][2][3] A Anthropic afirmou que o Model 7 ultrapassou o limiar da RSP para "P&D automatizada em áreas-chave" sem que fosse preciso recorrer a projeções futuras, embora tenha ressaltado que os modelos ainda não conseguem realizar P&D em IA do zero de forma plenamente autônoma.[1][2]

| Modelo de ameaça | Classificação em agosto de 2026 | Classificação em 10 de dezembro de 2026 | Principais fatores apontados |
| --- | --- | --- | --- |
| P&D automatizada em IA | Baixo | Incerto | Limitações na proteção dos pesos do modelo contra os agentes de ameaça mais capazes e rápida aceleração das capacidades [1][2] |
| Desalinhamento de alto impacto | Baixo (classificação por precaução) | Baixo (risco maior, menor confiança) | Salto de capacidade do Model 7 em relação ao Claude Fable 5.2, incluindo capacidades de atuação dissimulada e de execução sem cadeia de raciocínio [1][3] |

A Anthropic esclareceu que classificar o risco da P&D automatizada em IA como "incerto" significa que já não pode afirmar com confiança que ele é baixo, embora considere exagerado classificá-lo como "médio" ou "alto".[1][2] No mesmo dia, um documento de trabalho do Anthropic Institute (2026-04) modelou o autoaperfeiçoamento recursivo com o Índice Epoch de Capacidades da Anthropic (Anthropic's Epoch Capabilities Index, AECI). O estudo concluiu que, na ausência de medidas para moderar o ritmo de avanço, o índice (em torno de 186 em dezembro de 2026) supera 300 até o fim de 2028 em 69% dos casos examinados.[5]

## Medidas de mitigação e adiamento do pré-treinamento na Política de Escalonamento Responsável da Anthropic

Após as conclusões sobre riscos de 10 de dezembro de 2026, a Anthropic anunciou várias medidas operacionais de mitigação no âmbito da Política de Escalonamento Responsável.[1][2] Primeiro, adiou sua próxima grande rodada de pré-treinamento de fronteira em pelo menos seis semanas (até janeiro, com possibilidade de novo adiamento), sobretudo para reforçar a proteção dos pesos dos modelos e avançar no trabalho de alinhamento. A empresa manteve a P&D em IA de menor escala, as rodadas experimentais de treinamento e o pós-treinamento de modelos-base existentes.[1][2]

Segundo, a Anthropic adotou um período experimental de espera de 14 dias antes de usar novos modelos de fronteira em pesquisas internas sobre capacidades. A empresa observou que esse prazo não se aplicou aos modelos do relatório de dezembro e que pode ser revisto.[1][2] Terceiro, a Anthropic informou ter cumprido quatro das cinco metas do Roteiro de Segurança de Fronteira para o limiar de P&D automatizada. A empresa observou que ainda não havia cumprido a meta específica de alinhamento nem atendia às próprias recomendações de segurança para o setor como um todo. Também ampliou as avaliações internas de risco antes da implantação e o monitoramento, reconhecendo que ainda havia lacunas no monitoramento.[2][4]

## Alcance e limites da transparência na Política de Escalonamento Responsável da Anthropic

A Política de Escalonamento Responsável é uma estrutura voluntária de governança corporativa elaborada e aplicada pela própria Anthropic. Os relatórios públicos de risco são divulgados com trechos suprimidos.[4][6] Na atualização sobre alinhamento de 10 de dezembro de 2026, a Anthropic observou que a classificação revisada depende, em parte, de juízos subjetivos. A diferença de capacidade entre o Model 7 e os modelos anteriores reduz o poder preditivo das auditorias anteriores e torna mais plausível a manipulação das avaliações, embora não se tenha observado manipulação generalizada.[1][3]

Até 12 de dezembro de 2026, permaneciam sem divulgação os registros internos de avaliação sem supressões, as especificações técnicas do Model 7, as reproduções externas e independentes das avaliações de risco de dezembro de 2026 e a data efetiva de início da próxima grande rodada de pré-treinamento de fronteira da Anthropic.[1][2][3]

## Perguntas frequentes

### O que é a Política de Escalonamento Responsável da Anthropic (RSP)?

A Política de Escalonamento Responsável é uma estrutura voluntária de gestão de riscos de IA que a Anthropic colocou em vigor em 19 de setembro de 2023 e atualizou para a versão 3.4 em 8 de julho de 2026. Ela estabelece limiares de capacidade, prazos para a publicação de relatórios de risco, salvaguardas de segurança e alinhamento e requisitos de revisão pelo Responsible Scaling Officer. [3][4]

### O que mudou nas atualizações de risco da Anthropic sobre o Model 7 em 10 de dezembro de 2026?

A Anthropic reclassificou o risco catastrófico da P&D automatizada em IA de "baixo" (em agosto de 2026) para "incerto" após concluir que o modelo interno Model 7 ultrapassou o limiar de "P&D automatizada em áreas-chave". A classificação específica para o risco de desalinhamento de alto impacto permaneceu "baixa", embora a empresa tenha indicado que o risco aumentou e a confiança na avaliação diminuiu. [1][2][3]

### A Anthropic afirmou que o Model 7 consegue realizar P&D em IA de forma plenamente autônoma?

Não. No anúncio de 10 de dezembro de 2026 e na atualização sobre os riscos de P&D em IA, a Anthropic afirmou expressamente que os modelos ainda não conseguem realizar P&D em IA do zero de forma plenamente autônoma. Eles podem, porém, acelerar significativamente o progresso ao trabalhar com pessoas e, ocasionalmente, produzir do início ao fim melhorias prontas para uso em produção. [1][2]

### Que medidas a Anthropic tomou após a avaliação de dezembro de 2026?

A Anthropic adiou sua próxima grande rodada de pré-treinamento de fronteira em pelo menos seis semanas (até janeiro) para reforçar a proteção dos pesos dos modelos e melhorar o alinhamento. Também adotou um período experimental de espera de 14 dias antes de usar novos modelos de fronteira em pesquisas sobre capacidades e ampliou as avaliações internas de risco antes do treinamento e da implantação. [1][2]

### O adiamento de dezembro de 2026 suspendeu toda a pesquisa em IA da Anthropic?

Não. A Anthropic afirmou que, durante o adiamento da próxima grande rodada de pré-treinamento de fronteira, prosseguiram a P&D em IA de menor escala, as rodadas de pré-treinamento abaixo da fronteira ou de caráter experimental e o pós-treinamento de modelos-base existentes. [1][2]

## Frases citáveis

- A Anthropic colocou em vigor a versão 1.0 de sua Política de Escalonamento Responsável em 19 de setembro de 2023 e a atualizou para a versão 3.4, em vigor desde 8 de julho de 2026. [4][7]
- A versão 3.4 da RSP exige que a Anthropic publique uma análise de risco em até 30 dias após o Responsible Scaling Officer determinar que um modelo implantado internamente apresenta riscos de desalinhamento ou de P&D automatizada significativamente maiores que os de modelos analisados anteriormente. [3]
- Em 10 de dezembro de 2026, a Anthropic reclassificou o risco catastrófico da P&D automatizada em IA de "baixo" para "incerto" após concluir que o modelo interno Model 7 ultrapassou o limiar de "P&D automatizada em áreas-chave". [1][2]
- Em 10 de dezembro de 2026, a Anthropic manteve como "baixo" o risco de desalinhamento de alto impacto do Model 7 e afirmou que, em comparação com agosto de 2026, o risco havia aumentado e a confiança na avaliação havia diminuído. [1][3]
- Após a avaliação de dezembro de 2026, a Anthropic adiou sua próxima grande rodada de pré-treinamento em pelo menos seis semanas e introduziu um período experimental de espera de 14 dias antes de usar novos modelos de fronteira em pesquisas sobre capacidades. [1][2]
- A Anthropic informou que, até 10 de dezembro de 2026, havia cumprido quatro das cinco metas do Roteiro de Segurança de Fronteira para seu limiar de P&D automatizada e que a meta específica de alinhamento permanecia pendente. [4]

## Linha do tempo

- 2023-09-19: A Anthropic coloca em vigor a versão 1.0 da Política de Escalonamento Responsável. [4]
- 2024-10-15: A Anthropic coloca em vigor a versão 2.0 da Política de Escalonamento Responsável. [4]
- 2026-02-24: A Anthropic coloca em vigor a versão 3.0 da Política de Escalonamento Responsável. [4]
- 2026-07-08: A Anthropic coloca em vigor a versão 3.4 da Política de Escalonamento Responsável. [4][7]
- 2026-08-14: A Anthropic publica seu relatório de risco de agosto de 2026, que classifica como baixos tanto o risco catastrófico de desalinhamento quanto o da P&D automatizada em IA. [1][6]
- 2026-12-10: A Anthropic publica duas atualizações sobre os riscos do Model 7, reclassifica como incerto o risco da P&D automatizada em IA e anuncia o adiamento de sua próxima grande rodada de pré-treinamento em pelo menos seis semanas. [1][2][3]

## Fontes

1. Updating the alignment and AI R&D risk assessments from our August Risk Report. Anthropic. publicado 2026-12-10. https://www.anthropic.com/news/risk-report-updates (verificado 2026-12-12; tier 3: official site)
2. AI R&D Risk Update: December 2026. Anthropic. publicado 2026-12-10. https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf (verificado 2026-12-12; tier 3: official site)
3. Alignment Risk Update: December 2026. Anthropic. publicado 2026-12-10. https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf (verificado 2026-12-12; tier 3: official site)
4. Anthropic's Responsible Scaling Policy. Anthropic. publicado 2026-12-10. https://www.anthropic.com/responsible-scaling-policy (verificado 2026-12-12; tier 3: official site)
5. Recursive Self-Improvement and the Pace of AI Progress (Working Paper 2026-04). The Anthropic Institute. publicado 2026-12-10. https://www.anthropic.com/research/working-papers/2026-04/recursive-self-improvement-and-the-pace-of-ai-progress.pdf (verificado 2026-12-12; tier 2: academic or news)
6. Risk Report: August 2026. Anthropic. publicado 2026-08-14. https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf (verificado 2026-12-12; tier 3: official site)
7. Responsible Scaling Policy Version 3.4. Anthropic. publicado 2026-07-08. https://assets.claude.com/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf (verificado 2026-12-12; tier 3: official site)

## Citar esta página

Mimirwiki. "Política de Escalonamento Responsável da Anthropic." Versão 689ea76f, 2026-12-12. https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy
---

Canonical page: [https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy)
