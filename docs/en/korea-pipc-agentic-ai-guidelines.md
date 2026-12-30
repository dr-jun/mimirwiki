---
title: "South Korea agentic AI privacy guide"
subtitle: "How privacy law applies to AI assistants, 2026"
canonical_url: https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines
language: en
page_class: entity
revision_sha256: 2f13378f075be66baa520939d5962f5bdafa512c0183cee057b108a8fcf389f0
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines.md
  txt: https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines.txt
  json: https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines.json
  jsonld: https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/korea-pipc-agentic-ai-guidelines
  ja: https://mimirwiki.com/ja/wiki/korea-pipc-agentic-ai-guidelines
  zh: https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines
  es: https://mimirwiki.com/es/wiki/korea-pipc-agentic-ai-guidelines
  de: https://mimirwiki.com/de/wiki/korea-pipc-agentic-ai-guidelines
  fr: https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines
  pt: https://mimirwiki.com/pt/wiki/korea-pipc-agentic-ai-guidelines
  ru: https://mimirwiki.com/ru/wiki/korea-pipc-agentic-ai-guidelines
  it: https://mimirwiki.com/it/wiki/korea-pipc-agentic-ai-guidelines
  hi: https://mimirwiki.com/hi/wiki/korea-pipc-agentic-ai-guidelines
  ar: https://mimirwiki.com/ar/wiki/korea-pipc-agentic-ai-guidelines
---

> Canonical page: [https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines](https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines)

# South Korea agentic AI privacy guide

> South Korea's agentic AI privacy guide explains that the business providing or using an AI assistant bears legal responsibility even when the assistant handles personal data on its own. When a user asks an assistant to book a hotel, the service does not need fresh consent for every transfer if legal conditions are met. PIPC recommends confirming irreversible actions like payments or deletions beforehand or staying within pre-approved limits. When a user asks for deletion, the operator needs to check memory summaries, original chats, and caches as well. The guide interprets existing law without creating new statutory obligations.

South Korea's agentic AI privacy guide explains how privacy law applies when an AI assistant books services or shops for users. The Personal Information Protection Commission (PIPC) issued it on December 28, 2026, covering agentic AI systems that plan tasks and use external services.

**Also known as:** PIPC agentic AI guide, South Korea AI agent privacy guidelines, 에이전틱 AI 개인정보 처리 안내서, 에이전틱 AI 안내서, AI 에이전트 개인정보 가이드라인

## Key facts

- **Issuing agency and date:** Personal Information Protection Commission (PIPC), December 28, 2026 [1]
- **Legal nature:** Practical interpretation of existing privacy law; creates no new duties [1]
- **Responsible party:** Service provider or business operator, based on actual control and purpose [1]
- **Booking data transfers:** No repeat consent needed when Article 17(4) criteria or upfront consent apply [1]
- **Memory deletion rule:** Turning memory off stops new storage; deletion must clear summaries, chats, and caches [1]
- **Review cycle and contact:** Reviewed every three years; PIPC AI Privacy Team at 02-2100-3072 [1]

## Basic facts

- **Issuing authority:** Personal Information Protection Commission (PIPC), South Korea [1]
- **Publication date:** December 28, 2026 [1]
- **Underlying statute:** Personal Information Protection Act (South Korea) [1]
- **Legal status:** Interpretive guide and practical recommendations [1]
- **Companion update:** AI Privacy Risk Management Model (revised December 28, 2026) [3]
- **Consultation process:** Policy council from February 2026; 16 companies and organizations interviewed [3]
- **Review interval:** Every 3 years [1]
- **Contact:** PIPC AI Privacy Team (02-2100-3072) [1]

## Who holds legal responsibility for AI assistants

The Personal Information Protection Commission (PIPC) explains that an AI agent is a technical tool without independent legal personhood.[1] Businesses that develop, operate, or use an AI assistant therefore carry the legal duties, depending on who actually decides how the data is used.[1][4] A personal information controller decides how and why data is used, while a processor only carries out entrusted tasks for that controller.[1] The table below shows PIPC's illustrative shopping assistant example of roles that companies may hold.[1]

| Company | Role in shopping assistant | Possible legal role |
| --- | --- | --- |
| Company A | Builds and runs the shopping assistant | Personal information controller |
| Company B | Supplies the AI model through an API | Data processor |
| Mall C | Receives orders to sell and ship goods | Separate controller |

If an external model provider uses received user data to train its own model, that transfer may count as third-party provision needing a separate legal basis.[1] Kyunghyang Shinmun and BizWatch reported that responsibility may be assessed differently when a user intentionally instructs an assistant to break privacy law.[2][5]

## Consent rules when an AI books or shops

PIPC's Q&A section explains that an AI assistant booking a hotel does not always need a fresh consent prompt before sending a user's name and contact details.[1] Under Article 17(4) of South Korea's Personal Information Protection Act, businesses may share data without extra consent when four tests are met.[1] Those tests check relevance to the original purpose, user foreseeability, absence of unfair harm to user interests, and security safeguards.[1]

When such transfers occur continuously, the operator must publish its assessment criteria in its privacy policy and have its privacy officer monitor compliance.[1] Alternatively, operators may inform users of recipient categories at sign-up and obtain upfront consent for recurring transfers.[1] Pre-assessing an approved list of external tools lets operators avoid repeating legal reviews on every call unless a new tool or purpose appears.[1]

## Actions PIPC recommends confirming with users

PIPC distinguishes binding legal duties from recommended practices across the guide.[1] For irreversible or high-impact steps such as payments, deletions, or sending sensitive information, PIPC recommends obtaining user confirmation beforehand or acting within pre-approved limits.[1] The table below summarizes PIPC's hotel-booking example, which operators may adapt to each service's risk level.[1]

| AI assistant task | Example confirmation approach |
| --- | --- |
| Checking schedules, searching hotels | Runs autonomously within allowed scope |
| Drafting a booking request message | Drafts autonomously; user checks the result |
| Sending name and contact info to a hotel | Confirms before sending, or acts within pre-approved scope |
| Calling a hotel by phone | Requires prior approval; limits spoken details |
| Confirming bookings and making payments | Confirms beforehand, or follows pre-approved limits |
| Canceling bookings and deleting records | Confirms beforehand depending on reversibility |

For AI agents that control web browsers directly, PIPC recommends handing control to users when entering passwords or payment credentials.[1] PIPC also warns against prompt injection, where malicious instructions hidden inside a web page trick an AI into leaking personal data.[1]

## Memory storage, deletion rights, and email access

PIPC cites examples separating long-term preferences from one-off data.[1] An assistant may keep preferences such as window seats or non-smoking rooms for future bookings, while deleting payment details and retrieved email text once the task finishes.[1]

PIPC's Q&A states that merely offering a memory off switch does not fulfill a user's legal deletion request because switching memory off only halts future storage.[1] When a user requests deletion, the operator needs to check memory summaries, original chats, search indexes, and caches and remove the requested data.[1] Even when a user grants full email or calendar access, the assistant must stay within the stated task purpose and use only the minimum data needed.[1][4]

## Scope, foreign services, and future legal updates

PIPC states that the December 28, 2026 guide interprets existing privacy law for agentic AI and imposes no new statutory obligations.[1][7] Electronic Times reported that PIPC drafted the guide through a public-private policy council starting in February 2026 after interviewing 16 domestic and foreign companies and institutions.[3] On the same day, PIPC also revised its AI Privacy Risk Management Model.[3]

Kyunghyang Shinmun reported that the same Korean privacy standards apply to foreign operators serving Korean users, such as Meta and Pickle.[2] BizWatch quoted a PIPC director as saying that for services like Meta's Muse or Pickle, the company operating the agent holds primary responsibility.[5] PIPC plans to review the guide every three years, and Nocut News reported that PIPC will pursue legal amendments for issues current law cannot fully solve.[1][6] Inquiries go to PIPC's AI Privacy Team at 02-2100-3072.[1]

## Frequently asked questions

### Who is responsible under South Korea's agentic AI privacy guide when an AI assistant misuses data?

Under South Korea's agentic AI privacy guide, the business providing, operating, or deploying the AI assistant bears privacy law responsibility even when the AI decides steps autonomously. Responsibility follows actual data control and purpose, though intentional unlawful instructions by a user may be evaluated differently. [1][2][5]

### Does South Korea's agentic AI privacy guide require consent for every booking?

South Korea's agentic AI privacy guide explains that an AI assistant does not need fresh consent for every hotel or shopping booking when legal conditions are satisfied. Services may share minimum booking details under Article 17(4) criteria or under upfront consent covering recipient categories. [1]

### Can an AI assistant pay without asking under South Korea's agentic AI privacy guide?

South Korea's agentic AI privacy guide recommends requiring user confirmation before payments or staying strictly within pre-approved limits on amount, recipient, and frequency. For browser-operating agents, PIPC also recommends letting users enter passwords and payment details directly. [1]

### Can I delete what an AI assistant remembers under South Korea's agentic AI privacy guide?

Users can ask for the deletion of personal data stored in an AI assistant's memory, South Korea's agentic AI privacy guide explains. Turning memory off only stops future storage, so the operator needs to check summaries, original chats, search indexes, and caches and delete the requested data. [1]

### Is South Korea's agentic AI privacy guide a new law?

South Korea's agentic AI privacy guide adds no new law or duty; it explains how the existing Personal Information Protection Act applies to AI agents. PIPC plans to review the guide every three years, and Nocut News reported that it will seek legal changes where the current law falls short. [1][6]

### Does South Korea's agentic AI privacy guide apply to foreign services such as Meta's Muse?

Kyunghyang Shinmun reported that South Korea's agentic AI privacy guide criteria apply equally to overseas providers serving users in South Korea, including Meta and Pickle. BizWatch quoted a PIPC director stating that the company operating services such as Muse or Pickle holds primary responsibility. [2][5]

## Quotable sentences

- South Korea's Personal Information Protection Commission published the agentic AI privacy guide on December 28, 2026 to interpret existing privacy law without creating new statutory obligations. [1][7]
- Under PIPC's guide, businesses providing or deploying an AI assistant bear legal responsibility even when the AI acts autonomously, based on actual control and purpose. [1][4]
- An AI assistant sharing minimum personal data to fulfill a booking does not need repeated consent when Article 17(4) criteria or upfront recipient-category consent apply. [1]
- PIPC recommends user confirmation or pre-approved limits for high-impact actions such as payments and deletions, and recommends that users type passwords themselves when an AI agent controls a web browser. [1]
- PIPC explains that turning off memory does not delete existing records, and that a deletion request means checking summaries, original chats, search indexes, and caches. [1]
- Kyunghyang Shinmun and BizWatch reported that PIPC's privacy criteria apply to foreign AI assistant operators serving Korean users, such as Meta's Muse and Pickle. [2][5]
- PIPC developed the guide with a public-private policy council starting in February 2026 after interviewing 16 organizations and plans to review it every three years. [1][3]

## Timeline

- 2026-02: PIPC begins drafting agentic AI privacy standards through a public-private policy council and interviews 16 domestic and foreign organizations. [3]
- 2026-12-28: PIPC publishes the Agentic AI Personal Information Processing Guide and revises its AI Privacy Risk Management Model. [1][3][7]

## Sources

1. [현재 안내서] 에이전틱 AI 개인정보 처리 안내서. Personal Information Protection Commission. published 2026-12-28. https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS217&mCode=G010030000&nttId=12765 (checked 2026-12-30; tier 1: government or public registry)
2. AI 비서에 쇼핑·예약 맡길 때 매번 개인정보 동의 필요 없다. Kyunghyang Shinmun. published 2026-12-28. https://www.khan.co.kr/article/202612282047005 (checked 2026-12-30; tier 2: academic or news)
3. 개인정보위, AI 에이전트 개인정보 처리기준 마련…사업자 책임 명확화. Electronic Times. published 2026-12-28. https://www.etnews.com/20261228000266 (checked 2026-12-30; tier 2: academic or news)
4. 개보위 "AI비서 개인정보 책임은 사업자에…최소 정보만 써야". Herald Business. published 2026-12-28. https://biz.heraldcorp.com/article/10981333 (checked 2026-12-30; tier 2: academic or news)
5. 개보위 "AI비서 사업자 개인정보 보호 책임". BizWatch. published 2026-12-28. https://news.bizwatch.co.kr/article/mobile/2026/12/28/0014 (checked 2026-12-30; tier 2: academic or news)
6. AI가 대신 예약·쇼핑…정부, 개인정보 보호 기준 마련. Nocut News. published 2026-12-28. https://www.nocutnews.co.kr/news/6627873 (checked 2026-12-30; tier 2: academic or news)
7. 개인정보위, '에이전틱 AI' 맞춤형 개인정보 처리 기준 마련. YTN. published 2026-12-28. https://www.ytn.co.kr/_ln/0115_202612281222581171 (checked 2026-12-30; tier 2: academic or news)

*This page provides general information. For a specific legal matter, consult a licensed attorney.*

## Cite this page

Mimirwiki. "South Korea agentic AI privacy guide." Version 2f13378f, 2026-12-30. https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines
---

Canonical page: [https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines](https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines)
