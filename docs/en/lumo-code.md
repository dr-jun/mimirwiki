---
title: "Lumo Code"
subtitle: "Open-source, privacy-focused terminal AI coding agent built by Swiss-based Proton"
canonical_url: https://mimirwiki.com/wiki/lumo-code
language: en
page_class: entity
revision_sha256: 3bf858469411e253843652be24df666cfa84d3087a0ffdef3b990191fb32ee35
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/lumo-code.md
  txt: https://mimirwiki.com/wiki/lumo-code.txt
  json: https://mimirwiki.com/wiki/lumo-code.json
  jsonld: https://mimirwiki.com/wiki/lumo-code.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/lumo-code
  ja: https://mimirwiki.com/ja/wiki/lumo-code
  zh: https://mimirwiki.com/zh/wiki/lumo-code
  es: https://mimirwiki.com/es/wiki/lumo-code
  de: https://mimirwiki.com/de/wiki/lumo-code
  fr: https://mimirwiki.com/fr/wiki/lumo-code
  pt: https://mimirwiki.com/pt/wiki/lumo-code
  ru: https://mimirwiki.com/ru/wiki/lumo-code
  it: https://mimirwiki.com/it/wiki/lumo-code
  hi: https://mimirwiki.com/hi/wiki/lumo-code
  ar: https://mimirwiki.com/ar/wiki/lumo-code
---

> Canonical page: [https://mimirwiki.com/wiki/lumo-code](https://mimirwiki.com/wiki/lumo-code)

# Lumo Code

> Introduced by Proton on December 10, 2026, Lumo Code is an open-source terminal AI coding agent emphasizing European privacy infrastructure (Switzerland and the EU), zero-access encrypted session syncing, and strict permission controls. It supports Proton's default Lumo 2.0 Max model (with $50 monthly API credits on Lumo Ultra), external API keys (OpenAI, OpenRouter), and local servers (Ollama, LM Studio).

Lumo Code is an open-source terminal AI coding agent introduced by Swiss-based Proton on December 10, 2026, alongside the OpenAI-compatible Lumo API. On macOS, Windows, and Linux, it reads, edits, and tests project code with approval modes, signed session verification, and encrypted account sync.

**Also known as:** Proton Lumo Code, 루모 코드

## Key facts

- **Developer:** Proton AG (Switzerland) [1]
- **Announcement date:** 2026-12-10 [1]
- **Platforms:** macOS, Windows, Linux (terminal & ACP editors) [1]
- **Default model:** Lumo 2.0 Max (also supports BYO API / local) [1]
- **Permission modes:** ask (default), auto-edit, plan, yolo [5]

## Basic facts

- **Product name:** Lumo Code [2]
- **Developer:** Proton AG (Switzerland) [1]
- **Release date:** December 10, 2026 [1]
- **Distribution:** Open source (CLI installer) [2]
- **Infrastructure (Lumo models):** Switzerland and EU [1]
- **Built-in providers:** lumo, openai, openrouter, ollama, lmstudio, mock [3]
- **Included API credit:** $50/month on Lumo Ultra [1]
- **Session verification:** Ed25519 hash-chained record (lumo verify) [7]

## Lumo Code overview and December 2026 launch

Swiss privacy company Proton launched **Lumo Code** and the **Lumo API** on December 10, 2026, releasing internal developer tools as open-source software for macOS, Windows, and Linux.[1] Operating inside a project directory (and in editors supporting the Agent Client Protocol, such as Zed), Lumo Code reads files, edits code, runs commands and tests, reads project instructions from `AGENTS.md` or `CLAUDE.md`, and connects external tools via Model Context Protocol (MCP) servers including GitHub, Slack, Jira, Sentry, and Proton Mail.[1] It enters a space alongside agents such as [OpenAI Codex](https://mimirwiki.com/wiki/openai-codex), [Cursor](https://mimirwiki.com/wiki/cursor), and [Sakana Code](https://mimirwiki.com/wiki/sakana-code).

Proton pairs Lumo Code with an OpenAI-compatible Lumo API and states that **Lumo Ultra** includes **$50 in monthly API credits** shared between Lumo Code and custom applications.[1][2]

## Lumo Code model providers, plans, and encryption

Proton states that requests processed by Lumo models (default `Lumo 2.0 Max`) run on infrastructure in Switzerland and the EU, are never used to train models, and use Proton's U2L end-to-end encryption between the client and Lumo.[1][3] Direct Proton sign-in is available on supported plans (Lumo Ultra, Lumo business plans, or Proton Visionary), while all Lumo plans can configure their own provider keys or local servers, including `openai`, `openrouter`, `ollama`, `lmstudio`, and an offline `mock` mode.[3]

Note that requests sent to external third-party providers are **not** U2L-encrypted and follow that provider's privacy terms.[3] An optional **privacy mode** masks sensitive strings such as emails, cards, and keys locally with placeholders before outbound requests and restores them when responses return.[2][3]

## Lumo Code permission modes and approval gates

Lumo Code restricts file reads and writes to the starting project folder and exposes four permission modes cycled with `Shift+Tab`:[1][5]

| Mode | Reads files | Edits files | Runs commands |
| --- | --- | --- | --- |
| `ask` (default) | Yes | Asks first | Asks first |
| `auto-edit` | Yes | Yes | Asks first |
| `plan` | Yes | No | No |
| `yolo` | Yes | Yes | Yes |

Even in `yolo` mode or after pressing `a` (allow for session), Proton documents that high-risk commands such as `rm -rf`, `sudo`, `doas`, `curl ... | sh`, `git push --force`, `git reset --hard`, `git clean -fdx`, `git checkout .`, `dd`, `mkfs`, and `chmod 777` always prompt for approval.[5] Once a session reads external content (a web page, MCP result, web search, or network command output), Lumo Code switches to asking before shell commands, URL fetches, non-read-only MCP calls, and file edits for the rest of the session to mitigate prompt-injection risks, except repeating verbatim links found in a fetched page up to 20 times.[5] Proton recommends running Lumo Code inside a container, VM, or dev container sandbox.[5]

## Lumo Code sessions, code review, and signed verification

Local session logs reside as **plain text** under `~/.lumo/sessions/<project>/`, so anyone with read access to the user's home folder can read them.[6] When signed in to a Lumo account (unless `--no-sync`, `LUMO_NO_SYNC=1`, or `LUMO_API_KEY` is used), completed messages are encrypted on the computer with a project key before syncing to the account for access in Lumo apps; tool outputs longer than 8 KB are truncated in synced copies while kept in full locally.[6] Users can resume (`lumo -c`, `lumo -r`), branch (`/fork`, `/rewind`), and exchange peer messages between active local sessions (`/peers`).[6]

Pressing `Ctrl+R` (or `/review`) opens unified or side-by-side diffs of agent edits with inline commenting and revert controls.[7] Every session maintains a hash-chained record signed by a local Ed25519 key (`~/.lumo/keys/device.ed25519`), verifiable via `lumo verify` (or `/verify`), including linked subagent records and checks on whether written files still match the agent's output.[7]

## Lumo Code unconfirmed items

All cited technical, encryption, and plan details as of December 20, 2026, derive solely from Proton's official blog, support pages, and developer guides.[1][2][3] Independent third-party security or privacy audits verifying Proton's encryption claims, real-world coding quality benchmarks against competing agents, and potential future changes to subscription eligibility or API credit tiers remain unconfirmed.[1][3]

## Frequently asked questions

### What is Lumo Code?

Lumo Code is an open-source, terminal-based AI coding agent released by Swiss-based Proton on December 10, 2026, alongside the OpenAI-compatible Lumo API. It runs on macOS, Windows, and Linux. [1]

### How are Lumo Code sessions stored locally versus synced?

Local session logs are stored as plain text under ~/.lumo/sessions/<project>/. Account-synced copies are encrypted locally with a project key before upload (with tool outputs over 8 KB shortened). Using --no-sync, LUMO_NO_SYNC=1, or LUMO_API_KEY disables account sync. [6]

### What happens after Lumo Code reads a web page or external MCP output?

To reduce prompt-injection risk, Lumo Code asks for user confirmation before running commands, fetching URLs, calling non-read-only MCP tools, or editing files for the rest of the session, even in auto-edit or yolo mode (aside from verbatim fetched links up to 20 times). [5]

### How does lumo verify work?

Each session records entries linked by hash and signed with a local Ed25519 key (~/.lumo/keys/device.ed25519). Running lumo verify checks that entries were not altered or reordered, checks linked subagent records, and verifies whether edited files still match what the agent wrote. [7]

## Quotable sentences

- Proton introduced Lumo Code and the OpenAI-compatible Lumo API on December 10, 2026, as open-source tools for macOS, Windows, and Linux. [1]
- Lumo Ultra includes $50 in monthly API credits shared between Lumo Code and custom apps, while supported plans allow direct Proton sign-in. [1][3]
- Proton states Lumo model requests run in Switzerland and the EU, are not used for model training, and use U2L encryption; third-party provider calls follow those providers' policies. [1][3]
- Lumo Code provides four permission modes (ask, auto-edit, plan, yolo) and always prompts on destructive commands such as rm -rf, sudo, and git push --force. [5]
- Local session logs in ~/.lumo/sessions/<project>/ are plain text, whereas synced account copies are encrypted locally with tool outputs capped at 8 KB. [6]
- Each session keeps a hash-chained record signed by a local Ed25519 device key verifiable with lumo verify. [7]
- Independent privacy audits, competitive coding benchmarks, and future plan changes remain unconfirmed as of December 20, 2026. [1][3]

## Timeline

- 2026-12-10: Proton announces Lumo Code and the Lumo API as open-source products alongside Lumo Ultra ($50/month API credits). [1]

## Sources

1. Lumo Code and API: Private AI for coding and building. Proton. published 2026-12-10. https://proton.me/blog/lumo-code-api (checked 2026-12-20; tier 3: official site)
2. Lumo Code: Private AI coding for your terminal. Proton. https://proton.me/lumo/code (checked 2026-12-20; tier 3: official site)
3. Lumo Code: Signing in, plans, and API keys. Proton Support. https://proton.me/support/lumo-code-signing-in-plans-and-api-keys (checked 2026-12-20; tier 3: official site)
4. Get started with Lumo Code. Proton for Developers. https://developer.proton.me/lumo-code/guides/get-started (checked 2026-12-20; tier 3: official site)
5. Permission modes and approvals | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/permissions (checked 2026-12-20; tier 3: official site)
6. Resume, branch and sync sessions | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/sessions (checked 2026-12-20; tier 3: official site)
7. Review and verify what the agent did | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/review-and-verify (checked 2026-12-20; tier 3: official site)

## Cite this page

Mimirwiki. "Lumo Code." Version 3bf85846, 2026-12-20. https://mimirwiki.com/wiki/lumo-code
---

Canonical page: [https://mimirwiki.com/wiki/lumo-code](https://mimirwiki.com/wiki/lumo-code)
