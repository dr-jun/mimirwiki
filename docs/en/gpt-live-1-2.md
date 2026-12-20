---
title: "GPT-Live-1.2"
subtitle: "OpenAI real-time voice model with native full-duplex live video and screen sharing"
canonical_url: https://mimirwiki.com/wiki/gpt-live-1-2
language: en
page_class: entity
revision_sha256: 819f4031ddaae9528b52ddbe5bc8dd0005a84411b64ed74ddfdedaa80d87ad73
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/gpt-live-1-2.md
  txt: https://mimirwiki.com/wiki/gpt-live-1-2.txt
  json: https://mimirwiki.com/wiki/gpt-live-1-2.json
  jsonld: https://mimirwiki.com/wiki/gpt-live-1-2.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/gpt-live-1-2
  ja: https://mimirwiki.com/ja/wiki/gpt-live-1-2
  zh: https://mimirwiki.com/zh/wiki/gpt-live-1-2
  es: https://mimirwiki.com/es/wiki/gpt-live-1-2
  de: https://mimirwiki.com/de/wiki/gpt-live-1-2
  fr: https://mimirwiki.com/fr/wiki/gpt-live-1-2
  pt: https://mimirwiki.com/pt/wiki/gpt-live-1-2
  ru: https://mimirwiki.com/ru/wiki/gpt-live-1-2
  it: https://mimirwiki.com/it/wiki/gpt-live-1-2
  hi: https://mimirwiki.com/hi/wiki/gpt-live-1-2
  ar: https://mimirwiki.com/ar/wiki/gpt-live-1-2
---

> Canonical page: [https://mimirwiki.com/wiki/gpt-live-1-2](https://mimirwiki.com/wiki/gpt-live-1-2)

# GPT-Live-1.2

> GPT-Live-1.2 is OpenAI's real-time conversational model introduced on December 18, 2026, combining simultaneous listening, speaking, and live camera or screen-sharing video input. It powers paid ChatGPT Voice, Codex, Dots, and the v1/live/sessions API endpoint at $0.05 per minute for active audio and $0.07 per minute with video, while audio-only GPT-Live-1.2 Quip serves Free and Go users.

GPT-Live-1.2 is a real-time voice model released by OpenAI on December 18, 2026, with native full-duplex video so it can listen, speak, and see at once. It is the default voice model for paid ChatGPT plans, Codex, Dots, and the OpenAI API. Audio-only GPT-Live-1.2 Quip serves Free and Go tiers.

**Also known as:** gpt-live-1.2, GPT-Live-1.2 Quip

## Key facts

- **Release date:** 2026-12-18 [1]
- **API model ID:** gpt-live-1.2 [5]
- **API session pricing:** $0.05/min audio, $0.07/min video, $0.02/min standby (as of 2026-12-18) [5]
- **New voices:** 15 in ChatGPT (41 total), 10 in API (40 total) [1]
- **Preparedness rating:** High for biological and chemical capabilities [2]

## Basic facts

- **Developer:** OpenAI [1]
- **Release date:** December 18, 2026 [1]
- **Model ID:** gpt-live-1.2 [5]
- **Predecessor:** GPT-Live-1.1 [2]
- **Sibling variant:** GPT-Live-1.2 Quip (audio-only, no API) [2]
- **Input modalities:** Text, audio, video (WebRTC) [5]
- **Output modalities:** Text, audio [5]
- **API endpoint:** v1/live/sessions [5]
- **API pricing (per min):** $0.05 active, $0.07 video, $0.02 standby (as of 2026-12-18) [5]
- **ChatGPT voices:** 41 voices across 11 languages (+15 new) [1]
- **API voices:** 40 voices (+10 new) [1]
- **Bio/Chem assessment:** High (frontend standalone) [2]

## GPT-Live-1.2 architecture and full-duplex video

GPT-Live-1.2 extends the full-duplex audio architecture of GPT-Live-1 to live video, processing incoming speech and video frames continuously while generating spoken responses.[1] As documented in the system card, GPT-Live-1.2 operates as the frontend model in a two-part architecture: the frontend handles listening, speaking, and visual perception, and delegates tasks requiring deeper reasoning or tool execution to a separate backend model.[2] The frontend model cannot call tools directly; its only actions are delegating a request or ending the call.[2]

OpenAI states that GPT-Live-1.2 improves speaker separation and instruction following in noisy environments, handles more consistent accents across languages, and supports camera-based guidance such as furniture assembly, appliance troubleshooting, and translating street signs or menus.[1][4] Screen sharing lets mobile users talk through visible apps, forms, or phone settings during a voice call.[1] Live video and screen sharing replace Advanced Voice, which OpenAI retired earlier in December 2026.[1]

## GPT-Live-1.2 plans, platforms, and voices

As of December 18, 2026, GPT-Live-1.2 is rolling out as the default voice model for Plus, Pro, Business, and Enterprise users in ChatGPT, Codex, and Dots voice calls.[1][2][3] Live video and phone screen sharing are available only in the ChatGPT apps for iOS and Android, and OpenAI's release notes state that turning on video does not consume usage allowances faster for Plus, Pro, and Business users.[2][3]

Free and Go users receive GPT-Live-1.2 Quip, an audio-only variant that is not offered in the OpenAI API.[2][3] TechCrunch reported that organizations including the visual-assistant app Be My Eyes are testing GPT-Live-1.2.[4] OpenAI added 15 new ChatGPT voices across English (UK, India, Australia, Ireland), Egyptian Arabic, Mandarin Chinese, Spanish (Spain), and Turkish, bringing ChatGPT to 41 voices across 11 languages, and added 10 new API voices (including Korean) for 40 total API voices.[1]

## GPT-Live-1.2 API integration and pricing

Developers access GPT-Live-1.2 through the `v1/live/sessions` endpoint by setting the session model to `gpt-live-1.2`, keeping project API keys on the server while streaming microphone audio and optional video over WebRTC.[5][6] Migration guidance notes that audio-only applications upgrading from GPT-Live-1.1 can retain their existing media setup, while video-enabled clients add a send-only video transceiver before creating the WebRTC offer.[7] Developers can tune speech eagerness to control when the assistant starts replying during pauses.[5]

| Session state | Price per minute (as of 2026-12-18) | Notes |
| --- | --- | --- |
| Active (audio) | $0.05 | Full-duplex audio session [5] |
| Active with video | $0.07 | Live camera or video input [5] |
| Standby | $0.02 | Idle connected session [5] |

Backend model and tool usage are billed separately from live session duration.[5] Streaming and function calling (via delegation to the backend) are supported.[2][5]

## GPT-Live-1.2 evaluations, safety, and limitations

OpenAI states that GPT-Live-1.2 scored higher than or tied every other model it evaluated on 4 of 5 video benchmarks and scored higher than every other evaluated model on 4 of 5 voice benchmarks.[1] Those rankings reflect OpenAI's own evaluation suite and methodology.[1]

Under OpenAI's Preparedness Framework, GPT-Live-1.2 is assessed as **High** for biological and chemical capabilities, the first time a GPT-Live model has reached the High threshold in any category.[2] This rating applies strictly to the standalone GPT-Live-1.2 frontend model with delegation disabled (exceeding the indicative High threshold on Multi-Select Virology Troubleshooting by 14.7 percentage points while finishing 0.5 percentage points below on GPQA Diamond); GPT-Live-1.2 Quip is assessed as below High, and both frontend models are below High for cybersecurity and AI self-improvement.[2] Adding a biological safety system message increased safe response rates on text-input evaluations (without delegation) from 96.9% to 99.5% on severe bio requests and from 58.3% to 90.3% on severe jailbreak tests.[2] OpenAI notes that real-time voice makes pre-playback screening difficult without adding latency, and asynchronous safeguards cannot retract information already spoken.[2]

OpenAI also acknowledges video limitations, including missing quick movements, misreading small text, or falsely claiming a skipped step was completed.[1] Regional and plan-level rollout completion dates, as well as independent accuracy benchmarks in real-world video conditions, are unconfirmed as of December 19, 2026.[1][3][4]

## Frequently asked questions

### What is the difference between GPT-Live-1.2 and GPT-Live-1.2 Quip?

GPT-Live-1.2 supports full-duplex audio and live video, serves paid ChatGPT plans, Codex, and Dots, and is available via the OpenAI API. GPT-Live-1.2 Quip is audio-only, serves Free and Go users in ChatGPT, is not available in the API, and is assessed below the High threshold for biological and chemical capabilities. [1][2]

### How much does GPT-Live-1.2 cost in the OpenAI API?

As of December 18, 2026, OpenAI bills v1/live/sessions at $0.05 per minute for active audio, $0.07 per minute for active audio with video, and $0.02 per minute in standby. Backend model and tool usage are billed separately. [5]

### Where are live video and screen sharing supported in ChatGPT?

Live camera video and screen sharing are available in the ChatGPT apps for iOS and Android for Plus, Pro, Business, and Enterprise plans. OpenAI states that enabling video does not consume usage allowances faster for Plus, Pro, and Business users. [1][3]

### Why did OpenAI rate GPT-Live-1.2 as High for biological and chemical capabilities?

With backend delegation disabled, the standalone GPT-Live-1.2 frontend exceeded the indicative High threshold on Multi-Select Virology Troubleshooting by 14.7 percentage points while finishing 0.5 percentage points below on GPQA Diamond. OpenAI added refusal instructions that raised safe response rates in text evaluations, while noting ongoing challenges with low-latency voice safeguards. [2]

## Quotable sentences

- OpenAI released GPT-Live-1.2 with native full-duplex live video on December 18, 2026. [1][2]
- GPT-Live-1.2 replaces retired Advanced Voice for live video and screen sharing on ChatGPT iOS and Android apps for paid plans. [1][3]
- GPT-Live-1.2 Quip is an audio-only variant for Free and Go ChatGPT users and is not available in the OpenAI API. [2]
- OpenAI API pricing for gpt-live-1.2 as of December 18, 2026, is $0.05 per minute active, $0.07 per minute with video, and $0.02 per minute standby. [5]
- OpenAI added 15 new voices in ChatGPT (41 total across 11 languages) and 10 new voices in the API (40 total). [1]
- Under OpenAI's Preparedness Framework, the standalone GPT-Live-1.2 frontend is the first GPT-Live model rated High for biological and chemical capabilities. [2]

## Timeline

- 2026-12-18: OpenAI releases GPT-Live-1.2, GPT-Live-1.2 Quip, the system card, new ChatGPT/API voices, and v1/live/sessions API access. [1][2][3]

## Sources

1. Introducing GPT-Live-1.2 with full-duplex video. OpenAI. published 2026-12-18. https://openai.com/index/introducing-gpt-live-1-2/ (checked 2026-12-19; tier 3: official site)
2. GPT-Live-1.2 system card. OpenAI Deployment Safety Hub. published 2026-12-18. https://deploymentsafety.openai.com/gpt-live-1-2 (checked 2026-12-19; tier 3: official site)
3. ChatGPT release notes. OpenAI Help Center. published 2026-12-18. https://help.openai.com/en/articles/6825453-chatgpt-release-notes (checked 2026-12-19; tier 3: official site)
4. OpenAI adds live video chat to ChatGPT. TechCrunch. published 2026-12-18. https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/ (checked 2026-12-19; tier 2: academic or news)
5. GPT-Live-1.2 Model | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/models/gpt-live-1.2 (checked 2026-12-19; tier 3: official site)
6. Getting started with GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live?site_locale=en (checked 2026-12-19; tier 3: official site)
7. Migrate to GPT-Live | OpenAI API. OpenAI API Documentation. https://developers.openai.com/api/docs/guides/live-migration (checked 2026-12-19; tier 3: official site)

## Cite this page

Mimirwiki. "GPT-Live-1.2." Version 819f4031, 2026-12-19. https://mimirwiki.com/wiki/gpt-live-1-2
---

Canonical page: [https://mimirwiki.com/wiki/gpt-live-1-2](https://mimirwiki.com/wiki/gpt-live-1-2)
