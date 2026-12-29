<p align="center">
  <img src="assets/banner.jpg" alt="Human Browser Skill — Give any visual browser agent a human rhythm" width="100%" />
</p>

# Human Browser Skill (`human-browser-skill`)

> **Give any visual browser agent human-like pacing—zero-dependency `SKILL.md` for natural session velocity, round-trip efficiency, smart typing, and fast-fail human handoff.**

[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-SKILL.md%20Spec-blue)](https://agentskills.io/specification)
[![Version](https://img.shields.io/badge/Version-1.3.1-informational)](#whats-new-in-v13-v131)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Dependencies: Zero](https://img.shields.io/badge/Dependencies-Zero-brightgreen)](#why-a-pure-skill)

AI browser agents either move at machine speed (cold frame-1 searches, rapid-fire loops, stubborn retries on error walls) **or** burn dozens of extra LLM round-trips on artificial micro-waits, standalone hovers, and word-by-word typing.

**Human Browser Skill** is a lightweight, zero-dependency Agent Skill (`SKILL.md`) engineered for **real LLM visual browser agents** (`2–5s` natural turn latency): it focuses on human session velocity, a round-trip-budgeted 5-step macro-action loop, probe-once adaptive timing, smart typing, running session cap tallies, and fast-fail human handoff on CAPTCHAs, HTTP 503 soft-blocks, or verified friction.

---

## What's New in `v1.3` (`v1.3.1`)

<p align="center">
  <img src="assets/workflow-diagram.jpg" alt="5-Step Human Action Loop" width="100%" />
</p>

Battle-tested across 7 real websites (Wikipedia, GitHub Trending, Reddit, YouTube, Amazon, Stack Overflow, Quill) plus form, SPA, and CAPTCHA sandboxes:
- **Round-Trip Budget (`v1.3.1`):** Accounts for natural `2–5s` LLM turn latency—never splits a single human action into extra tool calls unless it prevents a real anti-bot trigger or UI race condition.
- **Conditional Hover, Tier-Scoped Scrolling & Batched Forms (`v1.3.1`):** Emits standalone hover turns only when required to reveal a menu/control; reserves uneven `2–4` chunk scrolling (+ nudge-back) for `STRICT (Write)` warm-up/feeds (allowing `1–2` normal scrolls on `MODERATE`/`RELAXED`); and permits batching consecutive structured form fields in 1 turn on `MODERATE`/`RELAXED` forms (cutting form latency 60–70%).
- **LLM-Latency-Aware Typing:** Uses single-call native slow typing (`60–145ms/char`) when supported; otherwise types short text (`<= 120 chars`) in a single shot + pre-submit pause, and chunks long prose (`> 120 chars`) by sentence/paragraph (max 2–3 chunks)—with a visible-editor `contenteditable` check.
- **Probe-Once Adaptive Timing:** If any `wait` call returns in `<0.5s` when asked for `>=2s`, marks `wait` as non-blocking for the rest of the session and stops calling it.
- **Session Velocity & Running Cap Tallies:** Adds a `2–3` read-to-write ratio on `STRICT (Write)` sites, requires a lightweight running cap tally (`[tally: likes 2/12]`), scales `OBSERVE` pauses to content density, and requires at least 1 browse/scroll action before submitting a search on Cloudflare/rate-limited sites.
- **Fast-Fail Circuit Breaker & SPA Protection:** Gives passive background JS checks (`?js_challenge=1`) `5–8s` to auto-resolve, fast-fails immediately on interactive/stalled CAPTCHAs (`/nocaptcha`, `/challenge`, *"Are you a human being?"*) and **HTTP 503 error-wall soft-blocks** (saving 5–10 retry turns), prevents SPA stale-paint double-submits, and hands off blocking cookie/consent/age/legal gates.
- **New `TESTING.md`:** 6-part regression test checklist covering round-trip efficiency, batched forms, `contenteditable`, SPA transitions, autocomplete, passive JS checks, and CAPTCHA/503 stops.

---

## Why a Pure Skill?

Most "anti-bot" workarounds ask you to install patched browsers, manage CDP ports, or run custom MCP servers. **Human Browser Skill** stays deliberately lean:

- **Works on any browser:** Applies equally to your personal Chrome/Edge/Firefox session and an agent's built-in internal browser.
- **Zero setup overhead:** No Docker containers, no browser swaps, no MCP daemons—just drop in `SKILL.md` (or paste the compact prompt for closed agents).
- **Fast & safe by design:** Cuts wasted LLM micro-turns on the happy path while fast-failing immediately on CAPTCHAs, HTTP 503 soft-blocks, 2FA, or rate limits—never retry loops or bypass hacks.

### What a Pure `SKILL.md` Controls (and What It Doesn't)

| Signal | Handled by `human-browser-skill`? | Notes |
| --- | :---: | --- |
| Session velocity, warm-ups & read-to-write ratio | Yes | Warm-up browsing, 1+ browse before protected searches, `2–3` reads per write, and running session cap tallies |
| Inter-action pacing & reading pauses | Depends on host wait primitive | Uses blocking waits when supported; probes once and relies on natural LLM turn latency + DOM observation if `wait` exits early |
| Typing cadence & rich-text safety | Yes | Single-call native slow typing, single-shot for short text (`<= 120 chars`), or max 2–3 sentence chunks for long prose with visible-editor self-check (live-autocomplete exempted) |
| Tier-scoped scrolling & conditional hover | Yes | `2–4` uneven chunks for `STRICT (Write)`, `1–2` normal scrolls for `MODERATE`/`RELAXED`; standalone hover only when required to reveal a menu/control |
| CAPTCHA / 503 soft-block / SPA friction loops | Yes | Allows passive JS checks `5–8s` to auto-resolve; fast-fails immediately on interactive/stalled CAPTCHAs, `/nocaptcha` pages, HTTP 503 walls, 2FA, or verified stuck spinners |
| Low-level pointer curve inside a single native `click()` | Partial | Aims inside inner 60% of bounding boxes; single-call curved paths depend on host driver |
| Browser fingerprint, datacenter IP, WebDriver flags & Bot User-Agent / Web Bot Auth headers | No | Controlled by your host browser/network—human pacing cannot override explicit bot headers or datacenter IP blocks |

> **When you need a driver-level tool:** If you are running headless Playwright/Chromium from Python or Node and hitting immediate fingerprint or WebDriver blocks before any action runs, pair behavioral pacing with a real logged-in browser profile or a driver-level wrapper—a pure `SKILL.md` cannot patch browser headers or TLS fingerprints.

---

## Repository Structure

Compliant with the open [Agent Skills Specification](https://agentskills.io/specification):

```text
human-browser-skill/
├── .gitignore
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── TESTING.md                                 # 6-part real-site regression test checklist
├── assets/
│   ├── banner.jpg                             # Repository hero banner
│   └── workflow-diagram.jpg                   # 5-Step Human Action Loop visual
└── skills/
    └── human-browser-skill/
        ├── SKILL.md                           # Core skill instructions (v1.3.1)
        └── references/
            ├── platform-profiles.md           # STRICT/MODERATE/RELAXED tiers, friction/503 table & anti-patterns
            └── closed-agent-prompt.md         # Copy-paste version for hosted/closed agents
```

---

## Quick Install

### Option 1: One-Command Universal Install (`npx skills`)

Works across **Antigravity, Claude Code, Cursor, OpenAI Codex, VS Code / GitHub Copilot**, and other `agentskills.io`-compatible tools:

```bash
npx skills add raihanuxd/human-browser-skill --skill human-browser-skill
```

### Option 2: Manual Install (Open-Source & Local Agents)

Copy the `skills/human-browser-skill/` folder into your agent's skills directory:

| Agent / Ecosystem | Verified Skills Directory | Notes |
| --- | --- | --- |
| **Universal (`agentskills.io` / Codex / Antigravity / Cursor)** | `.agents/skills/human-browser-skill/` *(project)*<br>`~/.agents/skills/human-browser-skill/` *(global)* | Vendor-neutral path recognized across modern `SKILL.md` runners |
| **Claude Code** | `.claude/skills/human-browser-skill/` *(project)*<br>`~/.claude/skills/human-browser-skill/` *(global)* | Invocable via `/human-browser-skill` or auto-triggered |
| **Cursor** | `.cursor/skills/human-browser-skill/` *(project)*<br>`~/.cursor/skills/human-browser-skill/` *(global)* | Also recognizes `.agents/skills/` |
| **VS Code / GitHub Copilot** | `.github/skills/human-browser-skill/` *(project)*<br>`~/.copilot/skills/human-browser-skill/` *(global)* | Tracked with your repo in `.github/skills/` |
| **Hermes Agent** | `~/.hermes/skills/human-browser-skill/` | Standard `SKILL.md` + `references/` layout |
| **Other Open-Source Visual Agents (OpenBot, Rakazo, OpenClaw, OpenManus, Browser Use)** | Drop `skills/human-browser-skill/` into your agent's configured skills folder—or pass `references/closed-agent-prompt.md` into its system prompt (e.g., `extend_system_message` in Browser Use) | Check your runner's docs for its current skills path; zero runtime plugins required |

### Option 3: Closed & Hosted AI Agents

Hosted agents that do not load local `SKILL.md` folders yet can use the ready-to-paste prompt in [`skills/human-browser-skill/references/closed-agent-prompt.md`](skills/human-browser-skill/references/closed-agent-prompt.md):

- **Meta Muse (Muse AI):** Paste or attach `SKILL.md` (or `closed-agent-prompt.md`) into chat and tell Muse: *"Follow this skill for all browser tasks and remember it for future sessions."* (For **Muse Code**, use `npx skills add`.)
- **Grok:** Paste `closed-agent-prompt.md` into **Custom Instructions** or your **Grok Agent / Project Instructions**.
- **ChatGPT (Operator / Agent Mode):** Add `closed-agent-prompt.md` to **Custom Instructions** or a dedicated **Project**.
- **Claude.ai (Computer Use / Projects):** Upload `SKILL.md` to **Project Knowledge** or paste `closed-agent-prompt.md` into **Project Instructions**.

---

## Example Prompts to Trigger It

Once installed, the skill activates automatically on multi-step browser tasks, or you can invoke it explicitly:

- *"Use human-browser-skill to browse my LinkedIn feed, read 3 posts on AI agents, and draft replies—pause for my approval before posting."*
- *"With human-browser-skill enabled, check my open orders on the store dashboard and stop if any login, 503 error wall, or verification screen appears."*
- *"Run this QA walkthrough on our staging app using the RELAXED tier from human-browser-skill."*

---

## Responsible Use

This skill is designed to make legitimate personal workflows, accessibility automation, and QA testing smoother and less disruptive to websites. It does **not** bypass CAPTCHAs, spoof fingerprints, defeat security controls, or override platform Terms of Service. Always respect platform rate limits and account rules.

---

## Contributing & Testing

Have a verified install path for another visual browser agent, or tested a real-world edge case? See [CONTRIBUTING.md](CONTRIBUTING.md) and run the regression checks in [TESTING.md](TESTING.md) before opening a PR.

## License

Released under the [MIT License](LICENSE).
