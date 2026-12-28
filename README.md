# Human Browser Skill (`human-browser-skill`)

> **Give any visual browser agent a human rhythm—without installing a new browser or wiring up an MCP server.**

[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-SKILL.md%20Spec-blue)](https://agentskills.io/specification)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Dependencies: Zero](https://img.shields.io/badge/Dependencies-Zero-brightgreen)](#why-a-pure-skill)

AI browser agents move at machine speed: instant clicks, instant text dumps, zero reading pauses, and back-to-back loops. Whether an agent is controlling **your own logged-in browser** or its **built-in internal browser**, that robotic cadence triggers CAPTCHAs, rate-limit warnings, and account restrictions—especially on social platforms.

**Human Browser Skill** is a lightweight, zero-dependency Agent Skill (`SKILL.md`) that teaches any visual browser agent to slow down, navigate naturally, chunk long text, respect conservative session caps, and hand control back to you the instant a CAPTCHA or verification prompt appears.

---

## Why a Pure Skill?

Most "anti-bot" workarounds ask you to install patched browsers, manage CDP ports, or run custom MCP servers. **Human Browser Skill** stays deliberately lean:

- **Works on any browser:** Applies equally to your personal Chrome/Edge/Firefox session and an agent's built-in internal browser.
- **Zero setup overhead:** No Docker containers, no Node/Python daemons, no browser swaps—just drop in `SKILL.md` (or paste the compact prompt for closed agents).
- **Safe by design:** Built around respectful pacing, volume discipline, and **immediate human handoff** on CAPTCHAs, 2FA, or rate limits—never retry loops or bypass hacks.

### What a Pure `SKILL.md` Controls (and What It Doesn't)

| Signal | Handled by `human-browser-skill`? | How |
| --- | :---: | --- |
| Inter-action speed & reading pauses | Yes | Enforces varied `1.5–4s` page-load waits and `0.8–2.5s` action gaps |
| Instant wall-of-text typing dumps | Yes | Instructs chunked `2–5 word` input calls with brief pauses |
| Teleporting straight to deep action URLs | Yes | Requires session warm-up and visible UI navigation |
| Instant `scrollTo` jumps | Yes | Uses incremental `250–600px` reading scrolls |
| High-volume bursts (likes, DMs, submits) | Yes | Enforces conservative session caps via `references/platform-profiles.md` |
| CAPTCHA / 2FA / rate-limit loops | Yes | Hard stop + immediate handoff to the human |
| Low-level pointer curve inside a single native `click()` | No | Lives inside the host agent's compiled browser driver |

---

## Repository Structure

Compliant with the open [Agent Skills Specification](https://agentskills.io/specification):

```text
human-browser-skill/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── skills/
    └── human-browser-skill/
        ├── SKILL.md                           # Core skill instructions (< 120 lines)
        └── references/
            ├── platform-profiles.md           # Pacing & session-cap presets by site type
            └── closed-agent-prompt.md         # Copy-paste version for hosted/closed agents
```

---

## Quick Install

### Option 1: One-Command Universal Install (`npx skills`)

Works across **Antigravity, Claude Code, Cursor, OpenAI Codex, VS Code / GitHub Copilot**, and other `agentskills.io`-compatible tools:

```bash
npx skills add raihanuxd/human-browser-skill --skill human-browser-skill
```


### Option 2: Manual Install by Agent

#### Open-Source Visual Browser & Coding Agents

| Agent / Tool | Where to Put `skills/human-browser-skill/` | Notes |
| --- | --- | --- |
| **Antigravity IDE** | `.agents/skills/human-browser-skill/` *(project)*<br>`~/.gemini/config/skills/human-browser-skill/` *(global)* | Auto-loads `SKILL.md`; also works in Manager View for browser-focused agent roles |
| **Hermes Agent** | `~/.hermes/skills/human-browser-skill/` | Standard `SKILL.md` + `references/` layout |
| **OpenClaw** | Copy `skills/human-browser-skill/` into your OpenClaw skills directory | Auto-discovers YAML frontmatter trigger |
| **OpenBot** | Add `skills/human-browser-skill/` to your OpenBot skills directory and approve it in your skills list | Applies to both attached and built-in browser sessions |
| **Rakazo** | Drop `skills/human-browser-skill/` into your Rakazo skills folder (or include `SKILL.md` in agent instructions) | Pure markdown—no extra plugin runtime required |
| **OpenManus** | Append `SKILL.md` rules to your browser agent prompt (`app/prompt/`) or load alongside Browser Use | Works with both local Chrome and Browser Use cloud sessions |
| **Browser Use** | Pass the contents of `skills/human-browser-skill/references/closed-agent-prompt.md` into `extend_system_message` | Works out of the box with `Agent(..., extend_system_message=...)` |
| **Claude Code** | `.claude/skills/human-browser-skill/` *(project)*<br>`~/.claude/skills/human-browser-skill/` *(global)* | Invocable manually via `/human-browser-skill` or auto-triggered |
| **Cursor** | `.cursor/skills/human-browser-skill/` or `.agents/skills/human-browser-skill/` | Supported across project and global `~/.cursor/skills/` |
| **OpenAI Codex** | `.agents/skills/human-browser-skill/` *(project)*<br>`~/.agents/skills/human-browser-skill/` *(global)* | Vendor-neutral path shared with other agents |
| **VS Code / GitHub Copilot** | `.github/skills/human-browser-skill/` *(project)*<br>`~/.copilot/skills/human-browser-skill/` *(global)* | Automatically tracked with your repo in `.github/skills/` |

#### Closed & Hosted AI Agents

Hosted agents that do not load local `SKILL.md` folders yet can use the ready-to-paste version in [`skills/human-browser-skill/references/closed-agent-prompt.md`](skills/human-browser-skill/references/closed-agent-prompt.md):

- **Meta Muse (Muse AI):** Paste or attach `SKILL.md` (or `closed-agent-prompt.md`) directly into chat and tell Muse: *"Follow this skill for all browser tasks and remember it for future sessions."* (If using **Muse Code**, install via `npx skills add`.)
- **Grok:** Paste `closed-agent-prompt.md` into **Custom Instructions** or your **Grok Agent / Project Instructions**.
- **ChatGPT (Operator / Agent Mode):** Add `closed-agent-prompt.md` to **Custom Instructions** or a dedicated **Project**.
- **Claude.ai (Computer Use / Projects):** Upload `SKILL.md` to **Project Knowledge** or paste `closed-agent-prompt.md` into **Project Instructions**.

---

## Included Pacing Profiles

`references/platform-profiles.md` gives your agent tailored defaults depending on what it's doing:

1. **Social Media & Community** — Slower pacing (`2.5–5s` page loads, `1.5–4s` between actions), mandatory session warm-up, chunked replies/DMs, and strict per-session caps.
2. **E-Commerce, Bookings & Forms** — Moderate pacing, field-by-field pauses, and mandatory human confirmation before checkout, payment, or terms.
3. **Web Research & Reading** — Incremental viewport scrolling with natural reading pauses and sequential tab hygiene.
4. **QA & Staging Environments** — Faster, predictable pacing (`0.4–1.5s`) to avoid async UI/hydration race conditions.

---

## Example Prompts to Trigger It

Once installed, the skill activates automatically on browser tasks, or you can invoke it explicitly:

- *"Use human-browser-skill to browse my LinkedIn feed, read 3 posts on AI agents, and draft replies—pause for my approval before posting."*
- *"With human-browser-skill enabled, check my open orders on the store dashboard and stop if any login or verification screen appears."*
- *"Run this QA walkthrough on our staging app using the QA pacing profile from human-browser-skill."*

---

## Responsible Use

This skill is designed to make legitimate personal workflows, accessibility automation, and QA testing smoother and less disruptive to websites. It does **not** bypass CAPTCHAs, defeat security controls, or override platform Terms of Service. Always respect platform rate limits and account rules.

---

## Contributing

Have a verified install path for another visual browser agent, or tested a better pacing profile? See [CONTRIBUTING.md](CONTRIBUTING.md) and open a PR!

## License

Released under the [MIT License](LICENSE).
