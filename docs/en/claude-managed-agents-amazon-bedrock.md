---
title: "Claude Managed Agents for Amazon Bedrock"
subtitle: "Amazon Bedrock preview service managing Claude agent loops, sessions, and customer-account tool execution"
canonical_url: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
language: en
page_class: entity
revision_sha256: 022ea811acc8e8d39f13b7cfd281e9bb01c8dad685c1ee4f56d75ba159aec804
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
  ja: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
  zh: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
  es: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
  de: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
  fr: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
  pt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
  ru: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
  it: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
  hi: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
  ar: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock)

# Claude Managed Agents for Amazon Bedrock

> Announced in preview on December 1, 2026, and detailed by AWS on December 11, Claude Managed Agents for Amazon Bedrock runs a Claude-tuned agent harness and session lifecycle across 14 AWS Regions in North America, South America, Europe, and Asia Pacific. While Amazon Bedrock orchestrates turns, retries, memory stores, and event streams, built-in tools such as bash and file tools execute inside a tool runner in the customer's AWS account (via AgentCore Runtime or self-hosted) using IAM roles, Amazon S3, and AgentCore Gateways.

Claude Managed Agents for Amazon Bedrock is a public preview service from Amazon Web Services (AWS) and Anthropic that manages the agent loop, sessions, events, and model calls for Claude-based autonomous agents inside Amazon Bedrock while running built-in tools in a customer-controlled tool runner.

**Also known as:** Claude Managed Agents on Bedrock, Bedrock Claude Managed Agents

## Key facts

- **Providers:** Amazon Web Services (AWS) and Anthropic [1]
- **Preview Launch:** December 1, 2026 (public preview) [1]
- **Supported Regions:** 14 AWS Regions across 4 continents (as of 2026-12-12) [5]
- **Tool Execution:** AgentCore Runtime or self-hosted runner [7]
- **Release Stage:** Public preview (GA date unannounced) (as of 2026-12-12) [5]

## Basic facts

- **Service Name:** Claude Managed Agents for Amazon Bedrock [1]
- **Platform:** Amazon Bedrock (AWS) [1]
- **Model Partner:** Anthropic (Claude) [3]
- **Preview Announced:** December 1, 2026 [1]
- **Regional Coverage:** 14 AWS Regions (preview) [5]
- **Session States:** idle, running, terminated [6]

## Architecture and Execution Model

AWS announced Claude Managed Agents for Amazon Bedrock in public preview on December 1, 2026, followed by an Anthropic product overview on December 2 and an AWS technical architecture blog post on December 11.[1][2][3] The service provides composable APIs and an agent harness tuned specifically for Claude models, managing tool calls, context handling, retries, coordinator-subagent calls, and persistent memory stores inside AWS infrastructure.[3][4][5]

In the Bedrock deployment model, Amazon Bedrock runs the agent loop and model invocations, whereas built-in tools such as bash and file tools execute inside a tool runner in the customer's own AWS account.[7] Customers can deploy the tool runner as a per-session container on Amazon Bedrock AgentCore Runtime (backed by an Amazon ECR repository named cma-tool-runner) or connect a self-hosted tool runner on their own machines.[5][7] Required IAM resources include ClaudeManagedAgentsSessionRole, CmaToolRunnerRuntimeRole (or CmaSelfHostedToolRunnerRole), and a ClaudeManagedAgentsCaller policy.[7]

## Sessions, Events, and Regional Availability

Each session represents one conversation with one agent that persists state across turns until archived or deleted.[6] A session transitions between three states: idle (waiting for user input, tool-call approval, or custom tool results), running (actively executing a turn or built-in tool), and terminated (ended by archive or failure, accepting no further events).[6] When a turn finishes, a session.status_idle event reports stop_reason.type as end_turn, requires_action, or retries_exhausted, with model refusals surfaced in stop_details.[6]

During preview, Claude Managed Agents for Amazon Bedrock is available in 14 AWS Regions: US East (N. Virginia), US East (Ohio), US West (Oregon), Canada (Central), South America (Sao Paulo), Europe (Frankfurt), Europe (Ireland), Europe (London), Europe (Stockholm), Asia Pacific (Mumbai), Asia Pacific (Seoul), Asia Pacific (Singapore), Asia Pacific (Sydney), and Asia Pacific (Tokyo).[5]

## Preview Boundaries and Unconfirmed Items

AWS documentation defines several preview boundaries compared with Anthropic's standalone API.[5] Models must be specified by Amazon Bedrock inference profile ID (for example, us.anthropic.claude-sonnet-5-5), plain Claude model names are refused, and inference_geo cannot be set directly.[5] Built-in web_fetch and web_search tools are unavailable (web search instead routes through an AgentCore Gateway), MCP servers must be attached through AgentCore Gateways, and there is no environments API, Anthropic skills API, files API, or vaults API; customers mount Amazon S3 folders/files on the runtime and fetch short-lived credentials from AWS Secrets Manager.[5]

Within a project, there is no built-in per-user isolation beyond IAM permissions on the project, and JWT/on-behalf-of end-user identity is restricted to private preview.[5] As of December 12, 2026, a general availability (GA) date, post-preview pricing or SLA changes, and independent production-scale benchmarks remain unconfirmed.[1][5]

## Account Prerequisites and IAM Roles

AWS provides console workflows and an AWS CloudFormation template to provision the IAM and runtime prerequisites in a customer account.[7] Managed tool execution uses ClaudeManagedAgentsSessionRole (assumed by the service as the agent's execution_identity), CmaToolRunnerRuntimeRole for the AgentCore container, an Amazon ECR repository named cma-tool-runner, an AgentCore Runtime named cma_tool_runner, and the ClaudeManagedAgentsCaller policy.[7]

Customers running tools strictly on their own machines can omit the ECR repository and AgentCore Runtime and instead provision CmaSelfHostedToolRunnerRole alongside the session role and caller policy, while the caller policy explicitly denies bedrock:CreateAnthropicSessionConnection so application callers cannot attach a tool runner directly.[7]

## Frequently asked questions

### What does Claude Managed Agents for Amazon Bedrock manage?

Amazon Bedrock manages the Claude-tuned agent loop, sessions, events, retries, memory stores, and model calls, while built-in tools such as bash and file tools run in a tool runner inside the customer's AWS account or self-hosted machine. [3][4][7]

### Which AWS Regions support the preview?

The preview is available in 14 AWS Regions: N. Virginia, Ohio, Oregon, Canada (Central), Sao Paulo, Frankfurt, Ireland, London, Stockholm, Mumbai, Seoul, Singapore, Sydney, and Tokyo. [5]

### What are the main preview limitations compared with standalone Anthropic APIs?

Models must use Bedrock inference profile IDs, built-in web_fetch and web_search are unavailable (use AgentCore Gateway instead), MCP servers require AgentCore Gateways, and files/credentials use Amazon S3 and AWS Secrets Manager instead of Anthropic files or vaults APIs. [5]

### How does a session report its execution status?

Sessions move through idle, running, and terminated states; when a turn stops, the session.status_idle event reports stop_reason.type as end_turn, requires_action, or retries_exhausted. [6]

## Quotable sentences

- AWS announced Claude Managed Agents for Amazon Bedrock in public preview on December 1, 2026, and published its technical architecture walkthrough on December 11, 2026. [1][2][3]
- The preview is available in 14 AWS Regions across North America, South America, Europe, and Asia Pacific, including Asia Pacific (Seoul). [5]
- Amazon Bedrock runs the agent loop and model calls while built-in tools run in a customer-account tool runner on AgentCore Runtime or self-hosted machines under IAM roles. [4][5][7]
- Preview limits require Bedrock inference profile IDs, route MCP and web search through AgentCore Gateways, replace Anthropic files and vaults APIs with Amazon S3 and AWS Secrets Manager, and restrict JWT identity to private preview. [5]

## Timeline

- 2026-12-01: AWS announces the public preview of Claude Managed Agents for Amazon Bedrock. [1]
- 2026-12-02: Anthropic publishes its product overview of Claude Managed Agents for Amazon Bedrock alongside Claude Platform on AWS. [3]
- 2026-12-11: AWS publishes a Machine Learning Blog deep dive detailing the preview architecture, sessions, and customer-account tool runner. [2]

## Sources

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). published 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (checked 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). published 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (checked 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). published 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (checked 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (checked 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (checked 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (checked 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (checked 2026-12-12; tier 3: official site)

## Cite this page

Mimirwiki. "Claude Managed Agents for Amazon Bedrock." Version 022ea811, 2026-12-12. https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock)
