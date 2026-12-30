---
title: "Amazon Bedrock Managed Agents for OpenAI"
subtitle: "AWS runs OpenAI's Codex agent loop (preview)"
canonical_url: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
language: en
page_class: entity
revision_sha256: 41d7778b4967190af21db2b40db1aa2ed69141dce01e8c5f008b3038da588321
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
  ja: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
  zh: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
  es: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
  de: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
  fr: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
  pt: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
  ru: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
  it: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
  hi: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
  ar: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
---

> Canonical page: [https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai)

# Amazon Bedrock Managed Agents for OpenAI

> Amazon Bedrock Managed Agents for OpenAI (BMA) is a preview AWS service launched on December 28, 2026, that runs OpenAI's Codex agent loop with no separate BMA fee during preview. Customers pay only for OpenAI model inference on Bedrock and the AWS resources their agents consume. Conversation state and model calls stay inside Amazon Bedrock, while commands and tools execute on compute the customer controls. Developers authenticate with AWS IAM credentials and SigV4 signing instead of an OpenAI API key.

Amazon Bedrock Managed Agents for OpenAI (BMA) is an AWS cloud service launched in preview on December 28, 2026, that operates OpenAI-powered AI agents on Amazon Bedrock. An AI agent is a program that decides its next step and runs tools in a loop until a task finishes.

**Also known as:** BMA, Bedrock Managed Agents OpenAI, Amazon Bedrock Managed Agents for OpenAI (BMA)

## Key facts

- **Launch and status:** Released in preview by AWS on December 28, 2026 [1]
- **Managed engine:** Runs OpenAI's Codex agent loop via OpenAI Agents API paths [1]
- **Preview pricing:** No extra BMA fee; pay for OpenAI model usage and AWS resources [2]
- **Authentication:** AWS IAM roles and SigV4 signing; no OpenAI API key needed [2]
- **Supported Regions:** us-east-1, us-east-2, us-west-2, and ap-south-1 (Mumbai) [2]
- **Preview isolation limit:** No per-user isolation inside the same AWS account and Region [4]

## Basic facts

- **Service name:** Amazon Bedrock Managed Agents for OpenAI (BMA) [2]
- **Provider:** Amazon Web Services (AWS) with OpenAI third-party models and harness [2]
- **Release status:** Preview (launched December 28, 2026) [1]
- **Agent harness:** OpenAI Codex agent loop [1]
- **API format:** OpenAI Agents API under /openai/v1/ [2]
- **Authentication:** AWS IAM credentials and Signature Version 4 (SigV4) [2]
- **Preview Regions:** us-east-1, us-east-2, us-west-2, ap-south-1 [2]
- **Preview charges:** No additional BMA fee; standard Bedrock model and AWS resource charges [2]
- **Data sharing with OpenAI:** None; OpenAI models run inside Amazon Bedrock [4]
- **Session erasure:** Inaccessible immediately on delete; erased within 31 days [4]
- **Self-hosted requirement:** codex 0.154.0 or later (exec server) [3]
- **Reference repository:** github.com/openai-on-aws/bedrock-managed-agents [5]

## What Amazon Bedrock Managed Agents for OpenAI does

Amazon Bedrock Managed Agents for OpenAI (BMA) is a cloud service that AWS introduced in preview on December 28, 2026.[1] It runs AI agents built on OpenAI models, so teams do not have to write their own agent loop or store conversations themselves.[1][2]

BMA runs OpenAI's Codex harness behind endpoints modeled on OpenAI's Agents API under /openai/v1/.[1][2] In AWS's sample workflow, a finance agent checks a $18,400 supplier invoice against a $16,000 purchase order for 400 monitor arms.[1] When the agent spots the $2,400 overcharge, it places a payment hold and notifies staff.[1] AWS also publishes working reference templates and examples in the openai-on-aws/bedrock-managed-agents GitHub repository.[2][5]

Two other Bedrock services have similar names. Claude Managed Agents for Amazon Bedrock, in preview since December 1, 2026, runs Anthropic's Claude models.[6][8] Amazon Bedrock AgentCore can run the agent's commands and connect its tools.[1][2]

## Capabilities managed by AWS inside BMA

AWS operates the agent loop, model calls, and session history on Amazon Bedrock so customer applications can focus on tools and business rules.[1][2] The table lists the six core functions that AWS manages inside BMA.[1]

| Capability | What BMA handles |
| --- | --- |
| Agent loop | Calls the model, runs requested tools, and feeds results back until the task ends |
| Session storage | Saves conversation history so work can pause and resume hours or days later |
| Context compaction | Condenses growing conversations to stay within the model's context window |
| Subagent orchestration | Splits independent work across parallel subagents when enabled |
| Tool coordination | Routes tool calls to customer compute, MCP servers, or AgentCore Gateway |
| Steering | Accepts new user instructions mid-turn or cancels an active run |

Teams can either save reusable agent configurations in BMA or define an agent inline when opening a session.[2] Reusable instructions called skills and Model Context Protocol (MCP) tool servers can also be attached to each agent.[1][2]

## Three options for running commands and tools

BMA runs the model and the agent loop.[2] Commands and local tools run in the customer's own AWS account or on a machine the customer controls.[2] Customers choose one of three options.[1][2]

| Option | What you prepare | Best fit |
| --- | --- | --- |
| None | No extra compute setup | Conversation-only tasks or remote tools only |
| Self-hosted | Machine, workspace, network, and Codex exec server | Teams using existing developer machines or containers |
| AgentCore Runtime | AgentCore Runtime container running the exec server | Teams wanting AWS-managed compute in their own account |

When using a self-hosted machine or container, customers need codex version 0.154.0 or later, which provides the codex exec-server connector.[3] The exec server opens an outbound connection to BMA and accepts no inbound connections from the service.[2]

## Security, data residency, and preview access limits

Applications authenticate to BMA with AWS IAM role credentials and Signature Version 4 (SigV4) signing instead of an OpenAI API key.[1][2] Because AWS hosts the OpenAI models inside Amazon Bedrock, BMA sends no session data or prompts to OpenAI.[4]

BMA stores conversation items and events encrypted at rest inside the session's AWS Region until the customer deletes the session.[4] AWS encrypts stored records with an AWS-owned key by default and lets accounts supply a customer-managed AWS KMS key instead.[1][4] Deleting a session blocks access immediately, with full erasure beginning at 28 days and finishing within 31 days.[4] AWS CloudTrail records BMA management API calls automatically, while logging session data events requires an advanced event selector and incurs separate CloudTrail data-event charges.[1][4]

The preview has one important limit: BMA does not separate users within an account and Region.[4] Anyone with IAM permission for BMA sessions and agents there can view, use, and delete every session and saved agent, including those that other people created.[4]

## Pricing, supported Regions, and prerequisites

During the preview, AWS charges no additional fee for BMA itself.[2] Customers pay standard Amazon Bedrock rates for OpenAI model inference.[2][7] Accounts also pay for AWS resources their agents use, including AgentCore Runtime, Amazon ECR, Amazon S3, CloudWatch Logs, and networking.[2] AWS states that BMA pricing is subject to change at general availability.[2]

AWS offers the BMA preview in four Regions:[2]

- US East (N. Virginia, us-east-1)[2]
- US East (Ohio, us-east-2)[2]
- US West (Oregon, us-west-2)[2]
- Asia Pacific (Mumbai, ap-south-1)[2]

The Asia Pacific (Seoul) Region is not on the preview Region list.[2] Getting started requires an AWS account in a supported Region, Bedrock access to OpenAI models, and two IAM roles.[1][3] Customers name models with a geography-prefixed inference profile ID, such as us.openai.gpt-5.4 (US only) or global.openai.gpt-5.6-luna (any commercial Region).[1][3] In the Mumbai Region, BMA accepts only global and in inference profile prefixes.[3]

## Frequently asked questions

### What is Amazon Bedrock Managed Agents for OpenAI?

Amazon Bedrock Managed Agents for OpenAI (BMA) is an AWS preview service launched on December 28, 2026, that runs OpenAI's Codex agent loop on Amazon Bedrock. AWS manages conversation storage, tool routing, and model calls while commands run in compute controlled by the customer. [1][2]

### How much does Amazon Bedrock Managed Agents for OpenAI cost?

AWS charges no separate fee for BMA during the preview period. Customers pay for OpenAI model usage at Amazon Bedrock pricing plus AWS resources such as AgentCore Runtime, S3, CloudWatch Logs, and networking. AWS notes that BMA pricing may change at general availability. [2][7]

### Do I need an OpenAI API key to use Amazon Bedrock Managed Agents?

No, developers do not need an OpenAI API key to use BMA. Applications sign requests with AWS IAM role credentials and SigV4, and AWS runs the OpenAI models inside Amazon Bedrock without sharing session data with OpenAI. [2][4]

### Where does Amazon Bedrock Managed Agents run commands and tools?

Commands and local tools run outside Bedrock's managed loop in an execution environment the customer controls. Teams can choose no local environment for remote-only tasks, a self-hosted machine running codex 0.154.0 or later, or an Amazon Bedrock AgentCore Runtime container. [1][2][3]

### Is Amazon Bedrock Managed Agents for OpenAI generally available?

No, BMA is in preview rather than general availability as of December 2026. AWS offers the preview in four Regions: US East (N. Virginia, us-east-1), US East (Ohio, us-east-2), US West (Oregon, us-west-2), and Asia Pacific (Mumbai, ap-south-1), and Seoul is not listed. [1][2]

### How does Bedrock Managed Agents for OpenAI differ from Claude Managed Agents on Bedrock?

Amazon Bedrock Managed Agents for OpenAI runs OpenAI models with OpenAI's Codex agent loop. Claude Managed Agents for Amazon Bedrock, in preview since December 1, 2026, runs Anthropic's Claude models. [1][6][8]

## Quotable sentences

- AWS launched Amazon Bedrock Managed Agents for OpenAI (BMA) in preview on December 28, 2026, running OpenAI's Codex agent loop on Amazon Bedrock. [1]
- BMA exposes endpoints following OpenAI's Agents API under /openai/v1/ and authenticates calls with AWS IAM and SigV4 rather than an OpenAI API key. [2]
- AWS charges no separate BMA fee during preview, billing customers only for OpenAI model inference on Bedrock and AWS resources such as AgentCore Runtime, ECR, S3, CloudWatch Logs, and networking. [2][7]
- The BMA preview is available in four AWS Regions: us-east-1, us-east-2, us-west-2, and ap-south-1 (Mumbai). [2]
- BMA keeps conversation data encrypted in the session's AWS Region without sending it to OpenAI, makes deleted sessions inaccessible immediately, and completes erasure within 31 days. [4]
- In the preview, BMA has no per-user isolation, meaning anyone with IAM access to BMA sessions and agents in the same account and Region can view, use, and delete all of them. [4]
- BMA requires geography-prefixed inference profile IDs (with Mumbai accepting only global. and in. prefixes) and requires codex 0.154.0 or later for self-hosted execution environments. [3]

## Timeline

- 2026-12-01: AWS announced the preview of Claude Managed Agents for Amazon Bedrock, a similar service for Anthropic's Claude models. [8]
- 2026-12-28: AWS launched Amazon Bedrock Managed Agents for OpenAI (BMA) in preview across four AWS Regions. [1][2]

## Sources

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. published 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (checked 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (checked 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (checked 2026-12-29; tier 3: official site)
4. Security and IAM. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (checked 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (checked 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. published 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (checked 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (checked 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). published 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (checked 2026-12-29; tier 3: official site)

## Cite this page

Mimirwiki. "Amazon Bedrock Managed Agents for OpenAI." Version 41d7778b, 2026-12-29. https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai)
