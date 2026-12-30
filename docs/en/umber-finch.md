---
title: "Umber Finch"
subtitle: "Device check that Anthropic removed from Claude Desktop in December 2026"
canonical_url: https://mimirwiki.com/wiki/umber-finch
language: en
page_class: entity
revision_sha256: 56944e939ead60fbe4333cd90c185e5beaee7163fe9f96ef8974949a20f806f1
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/wiki/umber-finch.md
  txt: https://mimirwiki.com/wiki/umber-finch.txt
  json: https://mimirwiki.com/wiki/umber-finch.json
  jsonld: https://mimirwiki.com/wiki/umber-finch.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/umber-finch
  ja: https://mimirwiki.com/ja/wiki/umber-finch
  zh: https://mimirwiki.com/zh/wiki/umber-finch
  es: https://mimirwiki.com/es/wiki/umber-finch
  de: https://mimirwiki.com/de/wiki/umber-finch
  fr: https://mimirwiki.com/fr/wiki/umber-finch
  pt: https://mimirwiki.com/pt/wiki/umber-finch
  ru: https://mimirwiki.com/ru/wiki/umber-finch
  it: https://mimirwiki.com/it/wiki/umber-finch
  hi: https://mimirwiki.com/hi/wiki/umber-finch
  ar: https://mimirwiki.com/ar/wiki/umber-finch
---

> Canonical page: [https://mimirwiki.com/wiki/umber-finch](https://mimirwiki.com/wiki/umber-finch)

# Umber Finch

> Umber Finch was an undisclosed device check in Claude Desktop, Anthropic's app for computers. Anthropic tested it from December 15 to 27, 2026, on fewer than 10% of the Free, Pro, Max and Ultra accounts that used the app. Anthropic says the check did not read chats, documents or typed text. Version 20.3155.2 of the default Stable channel no longer contains the code. The test was meant to find accounts that were made in bulk or resold. It collected hashed device identifiers, hardware details, and security, network and region settings, and Anthropic says it is deleting that data. Anthropic also says its iOS and Android apps contained code for a similar test that is now switched off.

Umber Finch was an undisclosed device check built into Claude Desktop, the computer app for Anthropic's AI assistant Claude. It read technical details about a computer to find accounts made in bulk or resold. Anthropic tested it on some personal accounts from December 15 to 27, 2026. Outside developers found it in late December, and Anthropic then switched it off and removed the code.

**Also known as:** Claude Desktop device check, Claude fraud prevention test, umber-finch.bin

## Key facts

- **Test period:** December 15 to 27, 2026 (Anthropic) (as of 2026-12-29) [1]
- **Accounts included:** Fewer than 10% of Free, Pro, Max and Ultra accounts on Claude Desktop (Anthropic) (as of 2026-12-29) [1]
- **Excluded plans:** Team, Enterprise, API, and terminal Claude Code (Anthropic) (as of 2026-12-29) [1]
- **First versions without it:** Stable 20.3155.2, Latest 20.9373.0, Staggered 19.39161.8 (as of 2026-12-29) [1]
- **Data collected:** Hashed device identifiers, hardware, security, network and region settings (Anthropic) (as of 2026-12-29) [1]
- **Data handling:** Anthropic says collected data is being deleted except where law requires retention (as of 2026-12-29) [1]

## Basic facts

- **Name:** Umber Finch (umber-finch.bin) [2]
- **Developer:** Anthropic [1]
- **Host application:** Claude Desktop (similar test code also disabled on iOS and Android) [1]
- **Stated purpose:** Detecting bulk fake accounts and unauthorized reselling (Anthropic) [1]
- **Test window:** December 15 to 27, 2026 [1]
- **Scope:** Fewer than 10% of Free, Pro, Max and Ultra accounts on Claude Desktop [1]
- **First versions without it:** 20.3155.2 (Stable), 20.9373.0 (Latest), 19.39161.8 (Staggered) [1]
- **Affected versions:** 19.28495.x, 19.39161.0-7, 19.56994.x, 20.3155.0-1 (LayoutXML) [3]
- **Status (Dec 30, 2026):** Disabled for all users; removed from updated desktop releases (as of 2026-12-30) [1]

## What Umber Finch was and how it ran

Umber Finch was a part of the Claude Desktop app that inspected the computer it ran on. It shipped inside the app as an encrypted file named `umber-finch.bin`.[2] The file stayed locked until a user signed in and Anthropic's server sent a key and a list of checks.[2] BleepingComputer described it as an undocumented component that Anthropic's servers could control remotely.[5]

Anthropic says it saw a rise in fake accounts that were made in bulk and resold to banned users or to people in regions it does not support.[1] The test was meant to help identify those accounts. It ran from December 15 to 27, 2026, on fewer than 10% of the Free, Pro, Max and Ultra accounts that used Claude Desktop.[1]

The test did not run on Team, Enterprise or API accounts, or in Claude Code in the terminal, according to Anthropic.[1] A personal account used on a work computer could still have been included.[1]

## What Umber Finch collected and what its code could read

Anthropic says the test did not read chats, documents or anything users typed.[1] The middle column shows what Anthropic says it collected.[1] The right column shows what the code could ask for when the outside project LiteLoaderCC ran it on a Windows computer.[2]

| Category | Collected in the test, according to Anthropic | What the code could ask for, according to LiteLoaderCC |
| --- | --- | --- |
| Device IDs | Machine ID, hardware serial, TPM public key (hashed before sending) | Windows machine ID, product ID, TPM public key |
| Hardware | Processor, memory, graphics card, disk model | Adds motherboard, BIOS, monitor, audio devices |
| Security settings | OS version, disk encryption, antivirus status | Adds Secure Boot and activation status |
| Network | Connection type, VPN or proxy use | Adds open ports, network addresses, hosts file edits |
| Region | Time zone, language, country | Time zone and language |
| Device management | Remote access, school or company management | Remote access, domain join, admin rights |
| Tools | Whether certain tools were present, such as ones that disguise a device | Debuggers, virtual machines, code-injection tools |
| User activity | Not on the list | User name, and the number of key and mouse events in five seconds (not which keys) |

In that offline run, the code asked the computer 153 questions and built a report with 136 fields.[2] LiteLoaderCC says these numbers show what the code could ask, not what the app sent from real users.[2] In the one real sign-in that the project recorded, Anthropic's server asked for 26 checks.[2]

Anthropic acknowledged that the code was broader than the test required and could have reached data that it did not collect.[1][6]

Security researcher Patrick Wardle examined the macOS version separately and found that the Mac payload collected 37 pieces of data.[9] Those fields included the macOS version, processor, memory, system language, time zone, and system uptime.[9]

## Versions without Umber Finch and deletion of the data

Anthropic says it turned off the test for all users and removed the code from newer versions of Claude Desktop.[1] The table shows the first version without the code in each release channel.[1] LiteLoaderCC checked version `20.3155.2` for Mac and Windows on December 28 and found no trace of the module.[2]

| Release channel | First version without the code |
| --- | --- |
| Stable (default) | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

Claude Desktop updates itself, except on Linux and on computers where an organization manages the updates.[1] Users can also look for a new version under `Help > Check for Updates` on Windows or `Claude > Check for Updates` on a Mac.[8]

The iOS and Android apps also contained code for a similar test. Anthropic says that code is switched off and will be removed in coming updates.[1] It is deleting the data collected in the test, except where the law requires it to keep some.[1]

## How to check whether Umber Finch ran on a computer

Claude Desktop saved small records on the computer at each step of the check. The table explains them, based on a developer's reading of the app's code.[3]

| File or record | When it appears | Meaning |
| --- | --- | --- |
| `umber-finch.bin` | Part of the installed app | The module was present. It does not show that the check ran |
| `umber-finch.json` | Just before the first request to the server | The app tried to start the check |
| `umber-finch-2.json` | On a Mac, after the server sent the key | The check was switched on |
| `umber-finch-3.json` | After the server accepted a report | A report was sent |

The developer, who uses the name LayoutXML, published a free Python script called `umber-finch-check` that looks for these records and for log lines.[3] The records are in Claude Desktop's data folder:[3]

- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` or `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

The affected versions are 19.28495.x, 19.39161.0 to 19.39161.7, 19.56994.x, and 20.3155.0 to 20.3155.1.[3] Finding no trace does not prove that the check never ran, the developer says.[3] Anthropic says that having a file with this name does not mean that data was collected.[1]

## How Umber Finch was found and how people reacted

Umber Finch became public on December 27, 2026, after a Chinese developer using the name WildVariable posted an analysis on X.[9][11] LiteLoaderCC, an unofficial project that makes a plugin tool for Claude Desktop, published a long report on Umber Finch in late December 2026.[2][4] On December 27, Anthropic engineer Addy Osmani confirmed on X that it was a test on some accounts to catch account farms and resellers.[11] Osmani later posted an apology.[4][11] He wrote, "People have every right to be upset based on the code they found, and the lack of communication from us".[11]

Reactions from security specialists and users were divided. Some experts and users called the check spyware, and some raised concerns that it may have broken European Union privacy laws.[4][9] CrowdStrike chief executive George Kurtz wrote on X, "Trust. Earned in drips. Lost in buckets".[4][10] The Next Web, citing Axios, reported that some developers and security leaders were ending their Claude subscriptions.[4]

Patrick Wardle stated that based on what he could verify on macOS, he would not classify Umber Finch as spyware in the traditional sense.[9] Wardle also said Anthropic's account-farm explanation sounded plausible.[9] LiteLoaderCC wrote that its report was "not a panic piece".[4] Anthropic said it would find ways to be more transparent with users about similar tests in the future.[1]

In July 2026, Anthropic removed hidden code from Claude Code that looked for signs that a user was in China, The Next Web reported.[4] Anthropic's privacy policy says that devices send details such as their type, operating system and identifiers.[7] It does not mention antivirus software, keyboards or mice.[7]

## Frequently asked questions

### What is Umber Finch in Claude Desktop?

Umber Finch was an undisclosed device check inside Claude Desktop, Anthropic's app for computers. Anthropic tested it from December 15 to 27, 2026, to find accounts that were made in bulk or resold. It then switched the check off and removed the code. [1][2]

### Did Umber Finch read Claude chats or typed text?

Anthropic says no: the test did not read chats, documents or anything users typed. The outside project LiteLoaderCC found that the code could count key and mouse events for five seconds, but it did not record which keys were pressed. [1][2]

### Which Claude accounts were included in the Umber Finch test?

Anthropic says the test ran on fewer than 10% of the Free, Pro, Max and Ultra accounts that used Claude Desktop from December 15 to 27, 2026. Team, Enterprise and API accounts and Claude Code in the terminal were not included. A personal account on a work computer could have been. The code was present in both the macOS and Windows desktop apps. [1][9]

### Which version of Claude Desktop no longer has Umber Finch?

The code is gone from version 20.3155.2 in the default Stable channel, 20.9373.0 in the Latest channel and 19.39161.8 in the Staggered channel, and from later versions. Similar code in the iOS and Android apps is switched off and will be removed in coming updates, according to Anthropic. [1]

### How can someone check whether Umber Finch ran on a computer?

A record named umber-finch-3.json in Claude Desktop's data folder means that the server accepted a report, according to developer LayoutXML. The developer's free script, umber-finch-check, looks for this and other records. The file umber-finch.bin alone does not show that the check ran, and finding nothing does not prove that it never ran. [1][3]

### What happens to the data that Umber Finch collected?

Anthropic says it is deleting the data, except where the law requires it to keep some, and that users do not need to do anything. It also says that machine IDs, serial numbers and security chip keys were turned into scrambled codes before the report was sent. [1]

## Quotable sentences

- Umber Finch was an undisclosed device check that Anthropic ran in Claude Desktop from December 15 to 27, 2026. [1][2]
- Anthropic says the Umber Finch test reached fewer than 10% of the Free, Pro, Max and Ultra accounts that used Claude Desktop. [1]
- Anthropic says the Umber Finch test did not read chats, documents or anything users typed. [1]
- The first Stable version of Claude Desktop without the Umber Finch code is 20.3155.2. [1][2]
- In an offline run by LiteLoaderCC, the Umber Finch code asked a Windows computer 153 questions and built a report with 136 fields. [2][4]
- Security researcher Patrick Wardle found that the macOS version of Umber Finch collected 37 pieces of data. [9]
- Anthropic acknowledged that the Umber Finch code was broader than the test required. [1][6]
- Anthropic says it is deleting the data collected by Umber Finch, except where the law requires it to keep some. [1]

## Timeline

- 2026-12-15: Anthropic starts the Umber Finch test in Claude Desktop. [1]
- 2026-12-25: LiteLoaderCC records the traffic between Claude Desktop and Anthropic's server after a sign-in. [2]
- 2026-12-27: The test ends, and Anthropic engineer Addy Osmani confirms on X that it was a test. [1][11]
- 2026-12-28: Claude Desktop 20.3155.2 and 19.39161.8 come out without the Umber Finch code. [2][4]
- 2026-12-29: Anthropic lists what the test collected and says its iOS and Android apps had code for a similar test. [1][9]

## Sources

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (checked 2026-12-30; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. published 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (checked 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (checked 2026-12-29; tier 3: official site)
4. Anthropic's Osmani apologises for hidden check on Claude users' devices. The Next Web. published 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (checked 2026-12-30; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. published 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (checked 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. published 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (checked 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. published 2026-12-10. https://www.anthropic.com/legal/privacy (checked 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (checked 2026-12-29; tier 3: official site)
9. Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code. The Hacker News. published 2026-12-29. https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html (checked 2026-12-30; tier 2: academic or news)
10. Anthropic ends Claude Desktop fraud test after privacy backlash. CNBC. published 2026-12-29. https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html (checked 2026-12-30; tier 2: academic or news)
11. Anthropic Removes Device Fingerprinting Code From Claude Apps Following Public Backlash. Engadget. published 2026-12-29. https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/ (checked 2026-12-30; tier 2: academic or news)

## Cite this page

Mimirwiki. "Umber Finch." Version 56944e93, 2026-12-30. https://mimirwiki.com/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/wiki/umber-finch](https://mimirwiki.com/wiki/umber-finch)
