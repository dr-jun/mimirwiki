---
title: "OpenAI Codex"
subtitle: "AI coding agent that previews iPhone apps without a Mac"
canonical_url: https://mimirwiki.com/wiki/openai-codex
language: en
page_class: entity
revision_sha256: b33025fab1619dac8981e306ebcaeee1e36aeb568388add4952a62ad0f40aad3
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/openai-codex.md
  txt: https://mimirwiki.com/wiki/openai-codex.txt
  json: https://mimirwiki.com/wiki/openai-codex.json
  jsonld: https://mimirwiki.com/wiki/openai-codex.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/openai-codex
  ja: https://mimirwiki.com/ja/wiki/openai-codex
  zh: https://mimirwiki.com/zh/wiki/openai-codex
  es: https://mimirwiki.com/es/wiki/openai-codex
  de: https://mimirwiki.com/de/wiki/openai-codex
  fr: https://mimirwiki.com/fr/wiki/openai-codex
  pt: https://mimirwiki.com/pt/wiki/openai-codex
  ru: https://mimirwiki.com/ru/wiki/openai-codex
  it: https://mimirwiki.com/it/wiki/openai-codex
  hi: https://mimirwiki.com/hi/wiki/openai-codex
  ar: https://mimirwiki.com/ar/wiki/openai-codex
---

> Canonical page: [https://mimirwiki.com/wiki/openai-codex](https://mimirwiki.com/wiki/openai-codex)

# OpenAI Codex

> OpenAI Codex is an AI agent that writes and fixes code, and since December 28, 2026, users can build and test iPhone and iPad app previews in a browser without a Mac. App previews work on ChatGPT Plus, Pro, and Business plans that have Codex Cloud access. Opening a preview link does not install the app on a phone. A Mac running Xcode, Apple's app-building software, is still needed to build, sign, and install the finished app. Codex Cloud cannot preview Android or Apple Watch apps.

OpenAI Codex is an AI coding tool that completes software tasks requested in plain language. Users access OpenAI Codex in ChatGPT, a code editor, and a terminal, which is a text window for typing commands.

**Also known as:** Codex, ChatGPT Codex, Codex Cloud, Codex CLI, 코덱스 클라우드

## Key facts

- **Developer:** OpenAI (introduced May 16, 2025; updated with iOS app previews December 28, 2026) (as of 2026-12-30) [6]
- **Where it runs:** ChatGPT app and web, code editor extension, terminal (Codex CLI), and Codex Cloud [2]
- **iPhone app previews:** Interactive browser previews for iPhone and iPad apps in Codex Cloud without Xcode (as of 2026-12-30) [1]
- **Native install limit:** Preview links do not install apps; a Mac with Xcode is required to build, sign, and install [1]
- **ChatGPT plan pricing:** Included in Plus ($20/mo), Pro ($100/mo), and Business ($20/user/mo billed annually, 2+ seats) (as of 2026-12-30) [2]
- **Unsupported previews:** Android and Apple Watch app previews are not supported [1]

## Basic facts

- **Product name:** OpenAI Codex [2]
- **Developer:** OpenAI [2]
- **Initial launch:** May 16, 2025 [6]
- **iOS preview launch:** December 28, 2026 [3]
- **Access surfaces:** ChatGPT web/app, code editor, terminal (Codex CLI), Codex Cloud [2]
- **Included plans:** ChatGPT Plus ($20/mo), Pro ($100/mo), Business ($20/user/mo annual) (as of 2026-12-30) [2]
- **iOS preview UI:** Browser-based subset of Apple SwiftUI [3]
- **Cloud VM recovery:** Default 7 days after last turn start or task resume [1]
- **Mac requirement:** Still required with Xcode to build, sign, and install native iOS apps [1]

## What OpenAI Codex is and where it runs

OpenAI introduced Codex on May 16, 2025, as a software engineering agent connected to a user's ChatGPT account.[2][6] Users describe a coding task in plain words, and Codex writes code, investigates bugs, runs tests, and reviews code changes.[1][2]

Users can run Codex in four places with one ChatGPT account.[2] A code editor is the program where people write software files, and a terminal is a text window where people type commands.[2] The cloud refers to remote computers managed by OpenAI away from a user's own device.[1]

The table below summarizes where OpenAI Codex runs and what each surface does.[1][2]

| Surface | What it does |
| --- | --- |
| ChatGPT app and web | Assigns coding tasks and reviews results |
| Code editor | Writes and edits code inside the editor |
| Terminal (Codex CLI) | Writes and runs code from a command window |
| Codex Cloud | Runs tasks on OpenAI-managed computers |

OpenAI states that Codex can run multiple agents in parallel and use computer and browser tools to check work against user instructions.[2]

## iPhone and iPad app previews without a Mac

On December 28, 2026, OpenAI added interactive iPhone and iPad app previews to Codex Cloud.[3][4] Users describe an app in ChatGPT on desktop, web, or iPhone and test buttons in a live browser preview next to the chat.[1][3] This preview removes the need for Xcode, Apple's Mac software for building iPhone apps, during early prototyping.[4][5]

The table below lists what Codex Cloud iPhone app previews can and cannot do based on OpenAI help docs, 9to5Mac, and TechRepublic.[1][3][4]

| Task | Supported |
| --- | --- |
| Build screens from a plain-language prompt | Yes |
| Click and revise the app in a browser | Yes |
| Install the app on an iPhone | No; requires a Mac with Xcode |
| Submit the app to the App Store | Not described in OpenAI's help page |
| Preview Android or Apple Watch apps | No |

According to OpenAI's support documentation and 9to5Mac, browser previews support only a subset of SwiftUI, Apple's interface framework.[3][5] Opening the private preview link on an iPhone requires signing in to the account that owns the cloud environment and does not install the app.[1][4] TechRepublic notes that teams still need real devices to test sensors, permissions, and notifications, plus a Mac with Xcode for native signing and installation.[4]

## How Codex Cloud runs background tasks

Codex Cloud runs coding tasks on remote computers managed by OpenAI.[1][5] Each project uses a prepared cloud environment that holds code repositories, tools, dependencies, and access settings.[1]

Users first create and publish a cloud environment on a desktop computer or the web.[1][5] Once that environment is published, users can pick it from a phone and follow or continue the same task across devices.[1]

Each task runs in its own isolated workspace so separate changes do not overwrite one another.[1] Cloud tasks keep running even when a user's computer goes to sleep or closes its lid.[1][2] By default, OpenAI keeps saved virtual machine state recoverable for up to seven days after the last turn start or task resume.[1] OpenAI advises users to review changes and commit important code to source control before starting a new task.[1]

## ChatGPT plans and availability

Codex is included in ChatGPT plans.[2] The table below shows the ChatGPT plans and prices published on OpenAI's Codex page.[2]

| ChatGPT plan | Published price |
| --- | --- |
| Plus | $20 per month |
| Pro | $100 per month |
| Business | $20 per user per month (2+ seats, billed annually) |

OpenAI states that iPhone and iPad app previews are available to ChatGPT Plus, Pro, and Business subscribers who have Codex Cloud access.[1][3][4] In managed business workspaces, workspace administrators control who can access Codex Cloud.[1][4] TechRepublic notes that OpenAI has not explicitly confirmed Enterprise eligibility for the iOS preview feature, while OpenAI's Codex page does not list an Enterprise price.[2][4]

## What OpenAI found in its own oversight study

On December 18, 2026, OpenAI published an internal study measuring how well 94 OpenAI researchers tracked Codex across 540 comprehension questions.[7] Excluding bulk workflows, research design decisions made by Codex grew 16 times from April to November, compared with an 8-times rise in overall traffic.[7] For decisions that researchers rated most important to get right, researchers correctly identified what Codex had done 51% of the time, compared with 33% from random guessing.[7] Researchers later objected to about 6% of Codex's decisions, and Codex disclosed just under half of its decisions in its final answers.[7]

## Frequently asked questions

### What is OpenAI Codex?

OpenAI Codex is an AI coding agent from OpenAI that writes code, fixes bugs, runs tests, and reviews code changes from plain-language requests. Users run OpenAI Codex through ChatGPT, a code editor extension, a terminal command tool (Codex CLI), and Codex Cloud. [1][2][6]

### Can I build an iPhone app with OpenAI Codex without a Mac?

OpenAI Codex lets users create and test an interactive iPhone or iPad app prototype in a browser without a Mac. However, opening the preview link does not install the app, and developers still need a Mac running Xcode to build, sign, and install a native app. [1][3][4]

### Which ChatGPT plans can use OpenAI Codex app previews?

ChatGPT Plus ($20/month), Pro ($100/month), and Business ($20/user/month billed annually for 2+ seats) plans with Codex Cloud access can use OpenAI Codex app previews. In managed workspaces, an administrator also controls Codex Cloud access. [1][2][4]

### Does OpenAI Codex work on a phone?

OpenAI Codex works on a phone through the ChatGPT app once a cloud environment is set up. Users first create and publish the cloud environment on desktop or web, and then they can select it on mobile to run tasks and open private preview links. [1][3][5]

### What is OpenAI Codex Cloud?

OpenAI Codex Cloud is the cloud service that runs Codex coding tasks on remote computers managed by OpenAI. Tasks keep running while a computer sleeps, and OpenAI keeps virtual machine state recoverable for up to seven days by default. [1][2]

### Can OpenAI Codex preview Android apps?

OpenAI Codex Cloud does not support Android or Apple Watch app previews. OpenAI's help documentation states that browser app previews support iPhone and iPad app development using a subset of Apple's SwiftUI framework. [1][3][4]

## Quotable sentences

- OpenAI introduced Codex on May 16, 2025, and provides it across ChatGPT, code editors, the Codex CLI terminal tool, and Codex Cloud. [2][6]
- On December 28, 2026, OpenAI added interactive browser previews for iPhone and iPad apps in Codex Cloud without requiring Xcode setup. [1][3][4]
- Codex Cloud app previews support a subset of Apple SwiftUI and exclude Android and Apple Watch apps. [1][3][5]
- Opening a Codex Cloud preview link does not install the app on an iPhone, and a Mac with Xcode is still required to build, sign, and install native apps. [1][4]
- Codex Cloud environments are created on desktop or web before mobile use, continue running while a computer sleeps, and keep VM state recoverable for 7 days by default. [1]
- OpenAI includes Codex in ChatGPT Plus ($20/month), Pro ($100/month), and Business ($20/user/month for 2+ seats billed annually), and those plans get iOS previews with Codex Cloud access. [1][2]
- OpenAI's December 18, 2026 study of 94 researchers reported a 16x rise in Codex research design decisions from April to November versus 8x traffic growth, with 51% researcher accuracy on key decisions (33% random baseline). [7]

## Timeline

- 2025-05-16: OpenAI introduces Codex as an AI software engineering agent inside ChatGPT. [6]
- 2026-12-18: OpenAI publishes its internal study measuring human oversight of Codex research decisions. [7]
- 2026-12-28: OpenAI adds interactive browser previews for iPhone and iPad apps to Codex Cloud. [3][4][5]

## Sources

1. Using Codex Cloud. OpenAI. https://help.openai.com/en/articles/20001545-using-codex-cloud (checked 2026-12-30; tier 3: official site)
2. Codex | AI Coding Partner from OpenAI. OpenAI. https://openai.com/codex/ (checked 2026-12-30; tier 3: official site)
3. Codex Cloud lets you preview iPhone apps without a Mac. 9to5Mac. published 2026-12-28. https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/ (checked 2026-12-30; tier 2: academic or news)
4. Codex Cloud iOS App Previews: Four Checks for IT Teams. TechRepublic. published 2026-12-29. https://www.techrepublic.com/article/news-codex-cloud-iphone-ipad-app-previews/ (checked 2026-12-30; tier 2: academic or news)
5. ChatGPT now lets you build and test iPhone app prototypes on your iPhone. Mediasat. published 2026-12-29. https://mediasat.info/en/2026/12/29/chatgpt-now-lets-you-build-and-test-iphone-app-prototypes-on-your-iphone/ (checked 2026-12-30; tier 2: academic or news)
6. Introducing Codex. OpenAI. published 2025-05-16. https://openai.com/index/introducing-codex/ (checked 2026-12-30; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. published 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (checked 2026-12-30; tier 3: official site)

## Cite this page

Mimirwiki. "OpenAI Codex." Version b33025fa, 2026-12-30. https://mimirwiki.com/wiki/openai-codex
---

Canonical page: [https://mimirwiki.com/wiki/openai-codex](https://mimirwiki.com/wiki/openai-codex)
