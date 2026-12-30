---
title: "아마존 베드록 매니지드 에이전트 (오픈AI용)"
subtitle: "오픈AI 코덱스의 작업 과정을 AWS가 대신 돌리는 서비스"
canonical_url: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
language: ko
page_class: entity
revision_sha256: 486bb6a5a08fbe550442379c8d2a3b03a1cc7cd11834a45767a74c0b75c230e6
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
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

> Canonical page: [https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai)

# 아마존 베드록 매니지드 에이전트 (오픈AI용)

> 아마존 베드록 매니지드 에이전트(BMA)는 AWS가 2026년 12월 28일 시험판으로 공개한 클라우드 서비스로, 오픈AI 코덱스의 작업 과정을 대신 돌리며 시험판 동안 BMA 자체 요금은 없다. 고객은 오픈AI 모델 사용료와 에이전트가 쓰는 AWS 자원 값만 낸다. 대화 기록과 모델 호출은 베드록에 남고, 명령과 도구는 고객이 관리하는 컴퓨터에서 실행된다. 개발자는 오픈AI API 키 대신 AWS 계정 권한(IAM)으로 인증한다.

아마존 베드록 매니지드 에이전트(BMA)는 오픈AI 모델로 만든 AI 에이전트를 AWS가 대신 운영해 주는 클라우드 서비스다. AWS는 2026년 12월 28일 BMA를 시험판(preview)으로 공개했다. AI 에이전트는 다음에 할 일을 스스로 정하고 도구를 써서 일을 끝낼 때까지 되풀이하는 프로그램이다.

**다른 이름:** BMA, Bedrock Managed Agents OpenAI, 베드록 오픈AI 에이전트

## 핵심 정보

- **공개일과 단계:** 2026년 12월 28일 AWS 시험판(preview) 출시 [1]
- **운영 엔진:** 오픈AI 코덱스(Codex) 작업 과정과 오픈AI Agents API 형식 [1]
- **시험판 요금:** BMA 추가 요금 없음, 오픈AI 모델료와 AWS 자원 값만 과금 [2]
- **인증 방식:** AWS IAM 역할과 SigV4 서명(오픈AI API 키 불필요) [2]
- **지원 리전:** 버지니아 북부·오하이오·오리건·뭄바이 4곳(서울 미포함) [2]
- **시험판 보안 한계:** 같은 계정·리전 안에서 사용자별 대화 분리 미지원 [4]

## 기본 정보

- **서비스명:** 아마존 베드록 매니지드 에이전트 (오픈AI용, BMA) [2]
- **제공 주체:** AWS(오픈AI 모델·코덱스 하네스 제3자 제공) [2]
- **제공 단계:** 시험판(preview, 2026년 12월 28일 공개) [1]
- **작업 엔진:** 오픈AI 코덱스(Codex) 에이전트 루프 [1]
- **API 형식:** 오픈AI Agents API (/openai/v1/ 경로) [2]
- **인증 방식:** AWS IAM 권한 및 SigV4 서명 [2]
- **지원 리전:** us-east-1, us-east-2, us-west-2, ap-south-1 [2]
- **시험판 요금:** BMA 자체 무료, 모델 사용료 및 AWS 자원별 과금 [2]
- **오픈AI 데이터 전송:** 없음(모델이 아마존 베드록 내부에서 실행) [4]
- **삭제 데이터 파기:** 삭제 즉시 접근 차단, 31일 이내 완전 삭제 [4]
- **직접 운영 요건:** codex 0.154.0 이상(exec server 포함) [3]
- **참고 저장소:** github.com/openai-on-aws/bedrock-managed-agents [5]

## 아마존 베드록 매니지드 에이전트(BMA) 개요

아마존 베드록 매니지드 에이전트(BMA)는 AWS가 2026년 12월 28일 시험판으로 공개한 클라우드 AI 에이전트 운영 서비스다.[1] 개발팀이 에이전트 반복 실행 코드와 대화 저장소를 직접 만들지 않아도 AWS가 아마존 베드록에서 오픈AI 모델 기반 에이전트를 대신 돌려 준다.[1][2]

BMA는 오픈AI 코덱스(Codex)가 쓰는 작업 과정을 실행하며 오픈AI의 Agents API 형식(/openai/v1/)을 따른다.[1][2] AWS는 대표 사례로 주문서 금액 16,000달러와 달리 18,400달러로 청구된 송장을 확인하는 에이전트를 든다.[1] 이 에이전트는 차액을 찾아 지급을 멈추고 담당자에게 알린다.[1] AWS는 깃허브 저장소(openai-on-aws/bedrock-managed-agents)에 예제 코드와 구성 템플릿도 함께 공개한다.[2][5]

이름이 비슷한 베드록 서비스가 두 가지 더 있다. 2026년 12월 1일 시험판으로 나온 클로드 매니지드 에이전트는 앤트로픽의 클로드 모델을 돌린다.[6][8] 아마존 베드록 에이전트코어(AgentCore)는 에이전트의 명령을 실행하고 도구를 연결하는 데 쓰는 서비스다.[1][2]

## AWS가 대신 맡아 주는 여섯 가지 기능

AWS는 아마존 베드록 안에서 모델 호출과 대화 유지, 반복 실행 흐름을 관리한다.[1][2] 아래 표는 BMA가 개발자 대신 맡는 여섯 가지 핵심 기능이다.[1]

| 기능 | 하는 일 |
| --- | --- |
| 작업 반복 | 모델에 묻고 도구를 실행한 뒤 결과를 다시 모델에 주는 일을 끝날 때까지 되풀이한다 |
| 대화 저장 | 대화를 저장해 몇 시간이나 며칠 뒤에도 이전 작업을 이어서 진행한다 |
| 내용 줄이기 | 대화가 길어지면 핵심만 줄여 모델이 읽을 수 있는 분량에 맞춘다 |
| 일 나누기 | 서로 관련 없는 작업을 여러 하위 에이전트에 나눠 함께 처리한다(선택) |
| 도구 연결 | 고객의 실행 환경, MCP 서버, AgentCore 게이트웨이로 도구 호출을 보낸다 |
| 중간에 방향 바꾸기 | 작업 도중 새 지시를 반영하거나 진행 중인 작업을 멈춘다 |

고객은 모델과 지침·도구 설정을 에이전트로 미리 저장해 재사용하거나 세션을 열 때 즉석으로 지정할 수 있다.[2] 반복 업무 지침인 스킬(Skills)과 외부 도구를 붙이는 MCP 서버 연결도 BMA 설정에 포함된다.[1][2]

## 명령과 도구를 실행하는 세 가지 방법

BMA는 모델과 작업 반복 과정을 돌린다.[2] 명령과 로컬 도구는 고객의 AWS 계정이나 고객이 관리하는 컴퓨터에서 실행된다.[2] 고객은 아래 세 가지 가운데 하나를 고른다.[1][2]

| 선택 | 준비할 것 | 맞는 경우 |
| --- | --- | --- |
| 없음 | 별도 준비 없음 | 대화만 하거나 원격 도구만 쓸 때 |
| 직접 운영 | 컴퓨터, 작업 폴더, 네트워크, 연결 프로그램(exec server) | 보유 중인 개발용 컴퓨터나 컨테이너를 쓸 때 |
| AgentCore 런타임 | 연결 프로그램이 든 AgentCore 런타임 | AWS가 관리하는 컴퓨터를 계정 안에서 쓰고 싶을 때 |

고객이 직접 운영하는 컴퓨터나 컨테이너를 연결하려면 codex exec-server 기능이 포함된 codex 0.154.0 이상을 설치해야 한다.[3] 연결 프로그램은 고객 환경에서 BMA 쪽으로만 접속을 열며 BMA에서 고객 컴퓨터로 들어오는 연결은 받지 않는다.[2]

## 보안, 데이터 보관과 시험판의 한계

고객 애플리케이션은 오픈AI API 키 대신 AWS IAM 역할 권한과 SigV4 서명으로 BMA 요청을 인증한다.[1][2] 오픈AI 모델이 아마존 베드록 내부에서 실행되므로 BMA는 고객의 대화 내용이나 세션 자료를 오픈AI에 보내지 않는다.[4]

BMA는 대화 항목과 이벤트를 고객이 세션을 지울 때까지 해당 리전에 암호화해 보관한다.[4] 기본 암호화는 AWS 소유 키로 이뤄지며 고객이 자신의 AWS KMS 키를 지정할 수도 있다.[1][4] 고객이 세션을 지우면 즉시 조회가 차단되고 28일 시점에 파기가 시작되어 31일 안에 완전히 사라진다.[4] AWS CloudTrail은 BMA 관리 API 호출을 자동으로 기록한다.[1][4] 세션 이벤트 전송이나 항목 조회 같은 데이터 이벤트를 기록하려면 별도 설정과 요금이 붙는다.[1][4]

시험판에는 중요한 한계가 하나 있다. BMA는 같은 계정과 리전 안에서 사용자를 나누지 않는다.[4] 같은 AWS 계정과 리전에서 BMA 세션과 에이전트 권한을 가진 사람은 다른 사람이 만든 대화와 저장된 에이전트까지 모두 보고 쓰거나 지울 수 있다.[4]

## 요금, 지원 리전과 시작 요건

시험판 기간 동안 AWS는 BMA 자체에 대한 추가 요금을 받지 않는다.[2] 고객은 에이전트가 호출한 오픈AI 모델 사용료를 아마존 베드록 요금표에 따라 낸다.[2][7] AgentCore 런타임, ECR, S3, CloudWatch 로그, 네트워크 같은 AWS 자원 비용도 따로 부담한다.[2] AWS는 정식 출시 시점에 BMA 요금 정책이 바뀔 수 있다고 안내한다.[2]

시험판 BMA를 쓸 수 있는 AWS 리전은 아래 네 곳이다.[2]

- 미국 동부 버지니아 북부(us-east-1)[2]
- 미국 동부 오하이오(us-east-2)[2]
- 미국 서부 오리건(us-west-2)[2]
- 아시아 태평양 뭄바이(ap-south-1)[2]

서울 리전은 현재 시험판 지원 목록에 포함되지 않았다.[2] BMA를 시작하려면 지원 리전의 AWS 계정과 오픈AI 모델 사용 권한, 그리고 호출용·세션 실행용 IAM 역할 두 개가 필요하다.[1][3] 모델은 us.openai.gpt-5.4(미국 전용)나 global.openai.gpt-5.6-luna처럼 리전 접두사가 붙은 이름으로 적는다.[1][3] 뭄바이 리전에서는 global.과 in.으로 시작하는 추론 프로필만 쓸 수 있다.[3]

## 자주 묻는 질문

### 아마존 베드록 매니지드 에이전트(오픈AI용)는 무엇인가요?

아마존 베드록 매니지드 에이전트(BMA)는 AWS가 2026년 12월 28일 시험판으로 낸 오픈AI 에이전트 운영 서비스입니다. AWS가 코덱스 작업 과정과 대화 저장을 맡고, 명령과 도구는 고객 환경에서 실행됩니다. [1][2]

### 아마존 베드록 매니지드 에이전트(오픈AI용) 요금은 얼마인가요?

시험판 기간 동안 BMA 기능 자체에는 추가 요금이 붙지 않습니다. 고객은 오픈AI 모델 사용료와 AgentCore 런타임, S3, CloudWatch 로그, 네트워크 등 AWS 자원 비용만 냅니다. AWS는 정식 출시 때 BMA 요금이 바뀔 수 있다고 안내합니다. [2][7]

### 아마존 베드록 매니지드 에이전트(오픈AI용)를 쓰려면 오픈AI API 키가 필요한가요?

아니요, 오픈AI API 키는 필요하지 않습니다. 개발자는 AWS IAM 역할 권한과 SigV4 서명으로 API를 호출하며, 모델이 베드록 안에서 실행되므로 대화 내용은 오픈AI로 전송되지 않습니다. [2][4]

### BMA에서 에이전트의 명령과 도구는 어디에서 실행되나요?

명령과 로컬 도구는 베드록 바깥의 고객 통제 환경에서 실행됩니다. 고객은 원격 도구만 쓰는 '없음', 직접 운영하는 컴퓨터(codex 0.154.0 이상), AgentCore 런타임 중 하나를 고릅니다. [1][2][3]

### 아마존 베드록 매니지드 에이전트(오픈AI용)는 정식 출시됐나요?

아니요, 2026년 12월 현재 정식 출시 전인 시험판(preview) 단계입니다. 지원 리전은 버지니아 북부(us-east-1), 오하이오(us-east-2), 오리건(us-west-2), 뭄바이(ap-south-1) 네 곳입니다. 서울 리전은 지원 목록에 없습니다. [1][2]

### 베드록의 클로드 매니지드 에이전트와 BMA는 어떻게 다른가요?

아마존 베드록 매니지드 에이전트(오픈AI용)는 오픈AI 모델과 코덱스 작업 과정을 돌립니다. 2026년 12월 1일 시험판으로 나온 클로드 매니지드 에이전트는 앤트로픽의 클로드 모델을 돌립니다. [1][6][8]

## 인용 문장

- AWS는 2026년 12월 28일 오픈AI 코덱스 작업 과정을 아마존 베드록에서 운영하는 BMA를 시험판으로 출시했다. [1]
- BMA는 /openai/v1/ 경로의 오픈AI Agents API 형식을 따르며 오픈AI API 키 대신 AWS IAM 권한과 SigV4 서명으로 인증한다. [2]
- 시험판 기간 동안 BMA 자체 추가 요금은 없으며 고객은 오픈AI 모델 사용료와 AgentCore 런타임·ECR·S3·CloudWatch 로그·네트워크 등 AWS 자원 비용을 낸다. [2][7]
- BMA 시험판은 미국 버지니아 북부(us-east-1), 오하이오(us-east-2), 오리건(us-west-2), 뭄바이(ap-south-1) 네 리전을 지원한다. [2]
- BMA는 대화 기록을 오픈AI에 보내지 않고 해당 리전에 암호화 보관하며, 삭제된 세션은 즉시 차단한 뒤 31일 안에 완전히 파기한다. [4]
- 시험판 BMA는 사용자별 분리를 제공하지 않아 같은 계정과 리전에서 권한이 있는 사용자가 모든 대화와 저장된 에이전트를 보고 지울 수 있다. [4]
- BMA는 리전 접두사가 붙은 추론 프로필 이름만 허용하고(뭄바이는 global.과 in.만 허용) 직접 운영 환경에서는 codex 0.154.0 이상을 요구한다. [3]

## 연표

- 2026-12-01: AWS가 앤트로픽 클로드 모델용으로 비슷한 서비스인 클로드 매니지드 에이전트의 시험판을 발표했다. [8]
- 2026-12-28: AWS가 네 개 리전에서 오픈AI 코덱스 기반 아마존 베드록 매니지드 에이전트(BMA) 시험판을 출시했다. [1][2]

## 출처

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. 게시일 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (확인일 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS 사용 설명서. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (확인일 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS 사용 설명서. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (확인일 2026-12-29; tier 3: official site)
4. Security and IAM. AWS 사용 설명서. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (확인일 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (확인일 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. 게시일 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (확인일 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (확인일 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). 게시일 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (확인일 2026-12-29; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "아마존 베드록 매니지드 에이전트 (오픈AI용)." 버전 486bb6a5, 2026-12-29. https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai)
