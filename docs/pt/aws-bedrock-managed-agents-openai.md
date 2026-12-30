---
title: "Amazon Bedrock Managed Agents for OpenAI"
subtitle: "A AWS executa o ciclo de agente Codex da OpenAI (versão prévia)"
canonical_url: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
language: pt
page_class: entity
revision_sha256: 68d17b261ab6df87432195f7087bbc48267a6eda55cf591e3f662114af0ac905
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
  ko: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
  ja: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
  zh: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
  es: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
  de: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
  fr: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
  ru: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
  it: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
  hi: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
  ar: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
---

> Canonical page: [https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai)

# Amazon Bedrock Managed Agents for OpenAI

> O Amazon Bedrock Managed Agents for OpenAI (BMA) é um serviço da AWS em versão prévia, lançado em 28 de dezembro de 2026, que executa o ciclo de agente Codex da OpenAI sem taxa adicional do BMA durante o período de avaliação. Os clientes pagam apenas pela inferência dos modelos da OpenAI no Bedrock e pelos recursos da AWS consumidos por seus agentes. O estado das conversas e as chamadas de modelo permanecem dentro do Amazon Bedrock, enquanto os comandos e ferramentas são executados em infraestrutura computacional controlada pelo cliente. Os desenvolvedores autenticam-se com credenciais do AWS IAM e assinatura SigV4 em vez de uma chave de API da OpenAI.

O Amazon Bedrock Managed Agents for OpenAI (BMA) é um serviço em nuvem da AWS lançado em versão prévia em 28 de dezembro de 2026, que opera agentes de IA baseados em modelos da OpenAI no Amazon Bedrock. Um agente de IA é um programa que decide sua próxima etapa e executa ferramentas em um ciclo contínuo até que uma tarefa seja concluída.

**Também conhecido como:** BMA, Bedrock Managed Agents OpenAI, Amazon Bedrock Managed Agents for OpenAI (BMA)

## Fatos principais

- **Lançamento e status:** Lançado em versão prévia pela AWS em 28 de dezembro de 2026 [1]
- **Motor gerenciado:** Executa o ciclo de agente Codex da OpenAI via rotas da OpenAI Agents API [1]
- **Preços na versão prévia:** Sem taxa extra do BMA; pagamento pelo uso dos modelos OpenAI e recursos da AWS [2]
- **Autenticação:** Perfis do AWS IAM e assinatura SigV4; sem necessidade de chave de API da OpenAI [2]
- **Regiões compatíveis:** us-east-1, us-east-2, us-west-2 e ap-south-1 (Mumbai) [2]
- **Limite de isolamento na prévia:** Sem isolamento por usuário dentro da mesma conta e Região da AWS [4]

## Dados básicos

- **Nome do serviço:** Amazon Bedrock Managed Agents for OpenAI (BMA) [2]
- **Provedor:** Amazon Web Services (AWS) com modelos de terceiros e estrutura de execução (harness) da OpenAI [2]
- **Status de lançamento:** Versão prévia (lançada em 28 de dezembro de 2026) [1]
- **Estrutura de execução do agente:** Ciclo de agente OpenAI Codex [1]
- **Formato da API:** OpenAI Agents API sob /openai/v1/ [2]
- **Autenticação:** Credenciais do AWS IAM e Signature Version 4 (SigV4) [2]
- **Regiões na versão prévia:** us-east-1, us-east-2, us-west-2, ap-south-1 [2]
- **Cobranças na versão prévia:** Sem taxa adicional do BMA; cobranças padrão de modelos do Bedrock e recursos da AWS [2]
- **Compartilhamento de dados com a OpenAI:** Nenhum; os modelos da OpenAI são executados dentro do Amazon Bedrock [4]
- **Exclusão de sessão:** Inacessível imediatamente após a exclusão; apagada definitivamente em até 31 dias [4]
- **Requisito para auto-hospedagem:** codex 0.154.0 ou superior (servidor de execução) [3]
- **Repositório de referência:** github.com/openai-on-aws/bedrock-managed-agents [5]

## O que faz o Amazon Bedrock Managed Agents for OpenAI

O Amazon Bedrock Managed Agents for OpenAI (BMA) é um serviço em nuvem que a AWS apresentou em versão prévia em 28 de dezembro de 2026.[1] Ele executa agentes de IA construídos sobre modelos da OpenAI, permitindo que as equipes não precisem programar seu próprio ciclo de agente (agent loop) nem armazenar conversas por conta própria.[1][2]

O BMA executa a estrutura de execução (harness) Codex da OpenAI por trás de endpoints modelados na Agents API da OpenAI sob o caminho /openai/v1/.[1][2] No fluxo de trabalho de exemplo da AWS, um agente financeiro verifica uma fatura de fornecedor de US$ 18.400 contra um pedido de compra de US$ 16.000 referente a 400 suportes articulados para monitor.[1] Quando o agente identifica a cobrança excedente de US$ 2.400, ele aplica uma retenção de pagamento e notifica a equipe.[1] A AWS também publica modelos de referência funcionais e exemplos no repositório openai-on-aws/bedrock-managed-agents no GitHub.[2][5]

Outros dois serviços do Bedrock possuem nomes semelhantes. O Claude Managed Agents for Amazon Bedrock, em versão prévia desde 1º de dezembro de 2026, executa os modelos Claude da Anthropic.[6][8] Já o Amazon Bedrock AgentCore pode executar os comandos do agente e conectar suas ferramentas.[1][2]

## Recursos gerenciados pela AWS dentro do BMA

A AWS opera o ciclo de agente, as chamadas de modelo e o histórico de sessões no Amazon Bedrock para que as aplicações dos clientes possam se concentrar nas ferramentas e regras de negócio.[1][2] A tabela lista as seis funções principais que a AWS gerencia dentro do BMA.[1]

| Recurso | O que o BMA gerencia |
| --- | --- |
| Ciclo de agente | Chama o modelo, executa as ferramentas solicitadas e devolve os resultados até o término da tarefa |
| Armazenamento de sessão | Salva o histórico da conversa para que o trabalho possa ser pausado e retomado horas ou dias depois |
| Compactação de contexto | Condensa conversas extensas para mantê-las dentro da janela de contexto do modelo |
| Orquestração de subagentes | Divide tarefas independentes entre subagentes paralelos quando ativado |
| Coordenação de ferramentas | Direciona chamadas de ferramentas para a computação do cliente, servidores MCP ou AgentCore Gateway |
| Direcionamento (Steering) | Aceita novas instruções do usuário no meio de um turno ou cancela uma execução ativa |

As equipes podem salvar configurações reutilizáveis de agentes no BMA ou definir um agente diretamente na requisição (inline) ao abrir uma sessão.[2] Instruções reutilizáveis chamadas habilidades (skills) e servidores de ferramentas do Model Context Protocol (MCP) também podem ser anexados a cada agente.[1][2]

## Três opções para executar comandos e ferramentas

O BMA executa o modelo e o ciclo de agente.[2] Os comandos e as ferramentas locais são executados na própria conta da AWS do cliente ou em uma máquina controlada por ele.[2] Os clientes escolhem uma entre três opções.[1][2]

| Opção | O que você prepara | Melhor indicação |
| --- | --- | --- |
| Nenhuma | Nenhuma configuração extra de computação | Tarefas apenas de conversação ou uso exclusivo de ferramentas remotas |
| Auto-hospedado (Self-hosted) | Máquina, espaço de trabalho, rede e servidor de execução Codex | Equipes que utilizam máquinas de desenvolvedores ou contêineres já existentes |
| AgentCore Runtime | Contêiner do AgentCore Runtime executando o servidor de execução | Equipes que desejam computação gerenciada pela AWS em sua própria conta |

Ao usar uma máquina ou contêiner auto-hospedado, os clientes precisam do codex na versão 0.154.0 ou superior, que fornece o conector codex exec-server.[3] O servidor de execução abre uma conexão de saída para o BMA e não aceita conexões de entrada vindas do serviço.[2]

## Segurança, residência de dados e limites de acesso na versão prévia

As aplicações autenticam-se no BMA utilizando credenciais de perfil do AWS IAM e assinatura Signature Version 4 (SigV4), em vez de uma chave de API da OpenAI.[1][2] Como a AWS hospeda os modelos da OpenAI dentro do Amazon Bedrock, o BMA não envia dados de sessão nem prompts para a OpenAI.[4]

O BMA armazena itens de conversação e eventos criptografados em repouso dentro da Região da AWS da sessão até que o cliente exclua a sessão.[4] Por padrão, a AWS criptografa os registros armazenados com uma chave de propriedade da AWS e permite que as contas forneçam, opcionalmente, uma chave do AWS KMS gerenciada pelo cliente.[1][4] A exclusão de uma sessão bloqueia o acesso imediatamente, com a remoção definitiva começando aos 28 dias e terminando em até 31 dias.[4] O AWS CloudTrail registra chamadas de API de gerenciamento do BMA automaticamente, enquanto o registro de eventos de dados de sessão exige um seletor avançado de eventos e gera cobranças separadas de eventos de dados no CloudTrail.[1][4]

A versão prévia apresenta uma limitação importante: o BMA não separa usuários dentro de uma mesma conta e Região.[4] Qualquer pessoa com permissão do IAM para sessões e agentes do BMA naquele local pode visualizar, usar e excluir todas as sessões e agentes salvos, inclusive aqueles criados por outras pessoas.[4]

## Preços, Regiões compatíveis e pré-requisitos

Durante a versão prévia, a AWS não cobra nenhuma taxa adicional pelo BMA em si.[2] Os clientes pagam as tarifas padrão do Amazon Bedrock pela inferência dos modelos da OpenAI.[2][7] As contas também pagam pelos recursos da AWS utilizados por seus agentes, incluindo AgentCore Runtime, Amazon ECR, Amazon S3, CloudWatch Logs e rede.[2] A AWS informa que os preços do BMA estão sujeitos a alterações no lançamento de disponibilidade geral.[2]

A AWS oferece a versão prévia do BMA em quatro Regiões:[2]

- Leste dos EUA (Norte da Virgínia, us-east-1)[2]
- Leste dos EUA (Ohio, us-east-2)[2]
- Oeste dos EUA (Oregon, us-west-2)[2]
- Ásia-Pacífico (Mumbai, ap-south-1)[2]

A Região Ásia-Pacífico (Seul) não consta na lista de Regiões da versão prévia.[2] Para começar, é necessário ter uma conta da AWS em uma Região compatível, acesso no Bedrock aos modelos da OpenAI e dois perfis do IAM.[1][3] Os clientes identificam os modelos usando um ID de perfil de inferência com prefixo geográfico, como us.openai.gpt-5.4 (apenas EUA) ou global.openai.gpt-5.6-luna (qualquer Região comercial).[1][3] Na Região de Mumbai, o BMA aceita apenas os prefixos de perfil de inferência global e in.[3]

## Perguntas frequentes

### O que é o Amazon Bedrock Managed Agents for OpenAI?

O Amazon Bedrock Managed Agents for OpenAI (BMA) é um serviço da AWS em versão prévia lançado em 28 de dezembro de 2026, que executa o ciclo de agente Codex da OpenAI no Amazon Bedrock. A AWS gerencia o armazenamento de conversas, o roteamento de ferramentas e as chamadas de modelo, enquanto os comandos são executados em computação controlada pelo cliente. [1][2]

### Quanto custa o Amazon Bedrock Managed Agents for OpenAI?

A AWS não cobra taxa separada pelo BMA durante o período de versão prévia. Os clientes pagam pelo uso dos modelos da OpenAI conforme a tabela de preços do Amazon Bedrock, além dos recursos da AWS utilizados, como AgentCore Runtime, S3, CloudWatch Logs e rede. A AWS ressalta que o preço do BMA poderá mudar na disponibilidade geral. [2][7]

### Preciso de uma chave de API da OpenAI para usar o Amazon Bedrock Managed Agents?

Não, os desenvolvedores não precisam de uma chave de API da OpenAI para usar o BMA. As aplicações assinam as requisições com credenciais de perfil do AWS IAM e SigV4, e a AWS executa os modelos da OpenAI dentro do Amazon Bedrock sem compartilhar dados de sessão com a OpenAI. [2][4]

### Onde o Amazon Bedrock Managed Agents executa comandos e ferramentas?

Os comandos e as ferramentas locais são executados fora do ciclo gerenciado do Bedrock, em um ambiente de execução controlado pelo cliente. As equipes podem optar por nenhum ambiente local para tarefas exclusivamente remotas, uma máquina auto-hospedada executando o codex 0.154.0 ou superior, ou um contêiner do Amazon Bedrock AgentCore Runtime. [1][2][3]

### O Amazon Bedrock Managed Agents for OpenAI está em disponibilidade geral?

Não, em dezembro de 2026 o BMA encontra-se em versão prévia, e não em disponibilidade geral. A AWS oferece a versão prévia em quatro Regiões: Leste dos EUA (Norte da Virgínia, us-east-1), Leste dos EUA (Ohio, us-east-2), Oeste dos EUA (Oregon, us-west-2) e Ásia-Pacífico (Mumbai, ap-south-1), e Seul não está listada. [1][2]

### Qual é a diferença entre o Bedrock Managed Agents for OpenAI e o Claude Managed Agents no Bedrock?

O Amazon Bedrock Managed Agents for OpenAI executa modelos da OpenAI com o ciclo de agente Codex da OpenAI. Já o Claude Managed Agents for Amazon Bedrock, em versão prévia desde 1º de dezembro de 2026, executa os modelos Claude da Anthropic. [1][6][8]

## Frases citáveis

- A AWS lançou o Amazon Bedrock Managed Agents for OpenAI (BMA) em versão prévia em 28 de dezembro de 2026, executando o ciclo de agente Codex da OpenAI no Amazon Bedrock. [1]
- O BMA disponibiliza endpoints que seguem a Agents API da OpenAI sob /openai/v1/ e autentica chamadas com AWS IAM e SigV4 em vez de uma chave de API da OpenAI. [2]
- A AWS não cobra taxa separada pelo BMA durante a versão prévia, faturando os clientes apenas pela inferência de modelos da OpenAI no Bedrock e por recursos da AWS como AgentCore Runtime, ECR, S3, CloudWatch Logs e rede. [2][7]
- A versão prévia do BMA está disponível em quatro Regiões da AWS: us-east-1, us-east-2, us-west-2 e ap-south-1 (Mumbai). [2]
- O BMA mantém os dados de conversas criptografados na Região da AWS da sessão sem enviá-los à OpenAI, torna sessões excluídas inacessíveis imediatamente e conclui a remoção definitiva em até 31 dias. [4]
- Na versão prévia, o BMA não possui isolamento por usuário, o que significa que qualquer pessoa com acesso do IAM a sessões e agentes do BMA na mesma conta e Região pode visualizar, usar e excluir todos eles. [4]
- O BMA exige IDs de perfil de inferência com prefixo geográfico (sendo que Mumbai aceita apenas os prefixos global. e in.) e requer o codex 0.154.0 ou superior para ambientes de execução auto-hospedados. [3]

## Linha do tempo

- 2026-12-01: A AWS anunciou a versão prévia do Claude Managed Agents for Amazon Bedrock, um serviço semelhante voltado aos modelos Claude da Anthropic. [8]
- 2026-12-28: A AWS lançou o Amazon Bedrock Managed Agents for OpenAI (BMA) em versão prévia em quatro Regiões da AWS. [1][2]

## Fontes

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. publicado 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (verificado 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (verificado 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (verificado 2026-12-29; tier 3: official site)
4. Security and IAM. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (verificado 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (verificado 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. publicado 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (verificado 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (verificado 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). publicado 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (verificado 2026-12-29; tier 3: official site)

## Citar esta página

Mimirwiki. "Amazon Bedrock Managed Agents for OpenAI." Versão 68d17b26, 2026-12-29. https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai)
