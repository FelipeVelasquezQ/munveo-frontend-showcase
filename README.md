<div align="center">

<img src="images/logo.svg" alt="Munveo logo" width="96" height="96">

# Munveo · frontend showcase

**Ask your firm's files a question. Get a short answer, with the exact page and passage it came from.**
<br>The web app of an offline document-intelligence appliance for law firms.

[![License: all rights reserved](https://img.shields.io/badge/license-all%20rights%20reserved-3E2F7A)](LICENSE)
[![Release](https://img.shields.io/github/v/release/FelipeVelasquezQ/munveo-frontend-showcase?color=9B7BD4)](https://github.com/FelipeVelasquezQ/munveo-frontend-showcase/releases)
[![Next.js 14](https://img.shields.io/badge/Next.js-14-120D1E?logo=nextdotjs)](https://nextjs.org)
[![React 18](https://img.shields.io/badge/React-18-120D1E?logo=react)](https://react.dev)
![Accessibility: axe checked](https://img.shields.io/badge/a11y-axe%20checked-2E7D5B)

[Backend showcase](https://github.com/FelipeVelasquezQ/munveo-backend-showcase) · [Releases](https://github.com/FelipeVelasquezQ/munveo-frontend-showcase/releases) · [felipevelasquez.dev](https://felipevelasquez.dev)

</div>

![A question answered with its citations and the evidence beside it](images/answer.png)

<sub>All screenshots use the app's synthetic demo data. No real client files or people appear.</sub>

> **The source code is private.** This repository shows what the web app does, how it is built and how its
> quality is checked. A walkthrough is available on request.

## 💡 Why it exists

Lawyers spend hours finding what their own files say, then checking it again before they rely on it.
Munveo is a small server that sits in the firm's office, reads the firm's files and answers questions about
them. Every answer points to its source, and nothing leaves the building: no cloud, no telemetry, no outside
service.

## ✨ What a person can do

- 🔍 **Ask about their files** and get a short answer; each citation opens the file at the page and passage.
- 📄 **Read a file with Munveo**: a summary, key facts marked on the page, and the dates it states.
- 🗂️ **Organize files** in folders, with a Trash and Undo, and choose who can open each file.
- 📅 **Follow dates and obligations** the files state, on a timeline and a control board.
- ⚙️ **Run the unit** from Settings: people and roles, storage, updates and diagnostics.

## 🖼️ Screens

| | |
|---|---|
| ![Munveo mode on a contract: facts marked on the page and a summary beside it](images/munveo-mode.png) | ![The explorer with a file's details open](images/explorer.png) |
| **Munveo mode.** The facts a file states, marked on its pages. | **Explorer.** Folders, files and who can open them. |
| ![The timeline of files per month](images/timeline.png) | ![The control board of dates and obligations](images/control.png) |
| **Timeline.** Files by the date they carry. | **Control.** Dates and obligations the files state. |

## 🧭 Architecture

The browser app talks to one place only, the unit in the office. In development it answers from synthetic
fixtures instead, so the interface can be built and tested without a unit or real files.

```mermaid
flowchart LR
  subgraph Browser["Browser"]
    UI["Screens<br/>(one folder per feature)"]
    Copy["Words<br/>(one copy file per feature)"]
    Tokens["Design tokens<br/>(colours, spacing, motion)"]
    API["API layer<br/>(the only code that sends requests)"]
    Caps["Capabilities<br/>(a feature is shown only if the unit has it)"]
  end
  Unit["Munveo unit<br/>(in the office, offline)"]
  Fixtures["Synthetic fixtures<br/>(development and tests only)"]

  Copy --> UI
  Tokens --> UI
  Caps --> UI
  UI --> API
  API -->|"versioned API"| Unit
  API -.->|"dev build"| Fixtures
```

How a question becomes an answer on screen:

```mermaid
flowchart LR
  Q["A person asks"] --> S["Answer arrives<br/>as a stream"]
  S --> A["Short answer"]
  S --> C["Citations"]
  C --> V["Viewer opens the file<br/>at the cited page and passage"]
  A --> N["Notes when something<br/>could not be read or checked"]
```

## 📐 Engineering practices

These are rules in the codebase, each one enforced by a check:

| Rule | How it is enforced |
|---|---|
| The interface never invents data: no placeholder numbers, guessed dates or sample text in production | Fixtures load only in a development build |
| Requests go through one API layer | A unit test fails on any request made elsewhere |
| Every word on screen lives in the copy files | A unit test fails on interface text outside them |
| Every colour comes from a design token | A unit test fails on a colour literal outside the tokens |
| A feature the unit doesn't offer is hidden, not broken | Capability flags from the unit decide what is shown |
| No external resources: no CDN, no remote fonts, no analytics | Fonts are self-hosted; the client log goes to the unit itself and keeps ids and codes only |
| Accessible: keyboard, names, contrast, reduced motion | Automated axe checks on the main screens at four widths, on the light theme and under three accessibility media settings |

## ✅ Quality checks

| Check | Scope |
|---|---|
| Unit tests (Vitest, Testing Library) | About 1,600, on every push |
| End-to-end (Playwright) | 66 spec files, with visual regression |
| Accessibility (axe) | Main screens, four widths, three accessibility media settings |
| Lint | Zero warnings allowed |
| CI (GitHub Actions) | Lint, build and unit tests on every push and pull request; full end-to-end once per phase |

## 🛠️ Tech stack

Next.js 14 (App Router) · React 18 · JavaScript · plain CSS with design tokens · Vitest · Testing Library ·
Playwright · axe-core · GitHub Actions

## 🚦 Project status

In active development, one phase at a time. Each phase ships as its own pull request with its checks green.
Features the unit does not offer yet stay hidden until it does.

<details>
<summary><strong>🤝 How this project is built</strong></summary>

<br>

Munveo is built by one developer working with an AI coding agent (Claude Code). I set the scope of each phase,
the product rules and the design. The agent proposes a plan, writes the code and its tests, and runs the checks.
I review every pull request before it is merged, as change and quality control. Each change follows the same
cycle: inspect, plan, write a failing test first, make the smallest change, run the checks, have specialised
reviewer agents check it (design, accessibility, simplicity, API contract), then open a pull request. The
agent's project instructions live in the private repository.

</details>

## 📜 License

Copyright © 2026 FelipeVelasquezQ. All rights reserved. See [LICENSE](LICENSE).

Built by Felipe Velasquez · [felipevelasquez.dev](https://felipevelasquez.dev)
