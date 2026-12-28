<p align="center">
  <img src="assets/banner.jpg" alt="Human Browser Skill — Give any visual browser agent a human rhythm" width="100%" />
</p>

# Human Browser Skill (`human-browser-skill`)

> **Give any visual browser agent human-like pacing—zero-dependency `SKILL.md` for natural timing, chunked typing, organic scrolling, and safe human handoff.**

[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-SKILL.md%20Spec-blue)](https://agentskills.io/specification)
[![Version](https://img.shields.io/badge/Version-1.1.0-informational)](#whats-new-in-v11)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Dependencies: Zero](https://img.shields.io/badge/Dependencies-Zero-brightgreen)](#why-a-pure-skill)

AI browser agents move at machine speed: instant clicks, instant text dumps, zero reading pauses, and back-to-back loops. Whether an agent is controlling **your own logged-in browser** or its **built-in internal browser**, that robotic cadence triggers CAPTCHAs, rate-limit warnings, and account restrictions—especially on social platforms.

**Human Browser Skill** is a lightweight, zero-dependency Agent Skill (`SKILL.md`) that enforces a disciplined 5-step human interaction loop, irregular decimal timing, capability-adaptive typing/scrolling, tiered session caps, and immediate human handoff whenever a CAPTCHA or silent friction signal appears.

---

## What's New in `v1.1`

<p align="center">
  <img src="assets/workflow-diagram.jpg" alt="The 5-Step Human Action Loop" width="100%" />
</p>

- **Mandatory 5-Step Action Loop:** `OBSERVE → APPROACH → ACT → SETTLE → CHECK HEALTH` prevents LLM momentum from skipping passive timing advice.
- **Anti-Quantization Timing:** Replaces repetitive round waits (`1s`, `2s`) with irregular decimal delays and periodic `3.5s – 7.8s` reading spikes every 4–6 actions.
- **Three Risk Tiers (`STRICT` / `MODERATE` / `RELAXED`):** Auto-escalates to `STRICT` on social media, checkouts, ad managers, email/messaging, banking, and Cloudflare/Turnstile sites.
- **Silent Shadow-Friction Detection:** Stops immediately not only on CAPTCHAs and `429` banners, but also on infinite spinners, unresponsive buttons, and silent redirects to `/login`.
- **Optional Zero-Dependency Math Helpers:** Bundled `pace_helper.py` (Python 3 stdlib) and `pace_helper.mjs` (Node 18+ stdlib) for shell-capable agents that want real log-normal delays and cubic Bézier cursor waypoints—completely optional if you prefer pure Markdown.

---

## Why a Pure Skill?

Most "anti-bot" workarounds ask you to install patched browsers, manage CDP ports, or run custom MCP servers. **Human Browser Skill** stays deliberately lean:

- **Works on any browser:** Applies equally to your personal Chrome/Edge/Firefox session and an agent's built-in internal browser.
- **Zero setup overhead:** No Docker containers, no browser swaps, no MCP daemons—just drop in `SKILL.md` (or paste the compact prompt for closed agents).
- **Safe by design:** Built around respectful pacing, volume discipline, and **immediate human handoff** on CAPTCHAs, 2FA, or rate limits—never retry loops or bypass hacks.

### What a Pure `SKILL.md` Controls (and What It Doesn't)

| Signal | Handled by `human-browser-skill`? | How |
| --- | :---: | --- |
| Inter-action speed & reading pauses | Yes | 5-step loop with irregular decimal waits + reading spikes every 4–6 actions |
| Instant wall-of-text typing dumps | Yes | Native slow typing (`55–140ms`) or chunked `1–4 word` bursts |
| Teleporting straight to deep action URLs | Yes | Mandatory `10–25s` session warm-up and visible UI navigation |
| Instant `scrollTo` jumps | Yes | `2–4` uneven wheel chunks (`140–420px`) with occasional settle-back |
| High-volume bursts (likes, DMs, submits) | Yes | Tiered session caps via `references/platform-profiles.md` |
| CAPTCHA / 2FA / silent-friction loops | Yes | Hard circuit breaker + immediate handoff to the human |
| Low-level pointer curve inside a single native `click()` | Partial | Coordinate agents can use `scripts/pace_helper.*`; selector-only clicks depend on host driver |

---

## Repository Structure

Compliant with the open [Agent Skills Specification](https://agentskills.io/specification):

```text
human-browser-skill/
├── .gitignore
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── assets/
│   ├── banner.jpg                             # Repository hero banner
│   └── workflow-diagram.jpg                   # 5-Step Human Action Loop visual
└── skills/
    └── human-browser-skill/
        ├── SKILL.md                           # Core skill instructions (v1.1.0)
        ├── references/
        │   ├── platform-profiles.md           # STRICT/MODERATE/RELAXED tiers, friction table & anti-patterns
        │   └── closed-agent-prompt.md         # Copy-paste version for hosted/closed agents
        └── scripts/                           # Optional zero-dependency math helpers (shell agents)
            ├── pace_helper.py                 # Python 3 standard library only
            └── pace_helper.mjs                # Node.js 18+ standard library only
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
| **Antigravity IDE** | `.agents/skills/human-browser-skill/` *(project)*<br>`~/.gemini/config/skills/human-browser-skill/` *(global)* | Auto-loads `SKILL.md`; works in Manager View for browser-focused agent roles |
| **Hermes Agent** | `~/.hermes/skills/human-browser-skill/` | Standard `SKILL.md` + `references/` + optional `scripts/` layout |
| **OpenClaw** | Copy `skills/human-browser-skill/` into your OpenClaw skills directory | Auto-discovers YAML frontmatter trigger |
| **OpenBot** | Add `skills/human-browser-skill/` to your OpenBot skills directory and approve it in your skills list | Applies to both attached and built-in browser sessions |
| **Rakazo** | Drop `skills/human-browser-skill/` into your Rakazo skills folder (or include `SKILL.md` in agent instructions) | Pure markdown works with zero runtime dependencies |
| **OpenManus** | Append `SKILL.md` rules to your browser agent prompt (`app/prompt/`) or load alongside Browser Use | Works with both local Chrome and Browser Use cloud sessions |
| **Browser Use** | Pass `skills/human-browser-skill/references/closed-agent-prompt.md` into `extend_system_message` | Works out of the box with `Agent(..., extend_system_message=...)` |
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

## Optional Helper Scripts (`scripts/`)

Agents with shell access can optionally call `pace_helper.py` (Python 3) or `pace_helper.mjs` (Node 18+) for real log-normal timing, typing burst plans, cubic Bézier cursor waypoints, and uneven scroll steps—with **zero `pip` or `npm` installs**:

```bash
# Sample a log-normal wait (seconds)
python3 skills/human-browser-skill/scripts/pace_helper.py delay --min 1.4 --max 3.8

# Split prose into 1–4 word typing bursts with sentence pauses
python3 skills/human-browser-skill/scripts/pace_helper.py type-plan "Great post! Curious how you tested this on mobile?"

# Generate cubic Bezier mouse waypoints from (120, 200) to (640, 480)
node skills/human-browser-skill/scripts/pace_helper.mjs mouse-path 120 200 640 480 --steps 10

# Split a 900px scroll into uneven wheel chunks (with optional settle-back)
node skills/human-browser-skill/scripts/pace_helper.mjs scroll-plan 900
```

*(If your agent doesn't have shell access, skip `scripts/` completely—`SKILL.md` works standalone.)*

---

## Example Prompts to Trigger It

Once installed, the skill activates automatically on browser tasks, or you can invoke it explicitly:

- *"Use human-browser-skill to browse my LinkedIn feed, read 3 posts on AI agents, and draft replies—pause for my approval before posting."*
- *"With human-browser-skill enabled, check my open orders on the store dashboard and stop if any login or verification screen appears."*
- *"Run this QA walkthrough on our staging app using the RELAXED tier from human-browser-skill."*

---

## Responsible Use

This skill is designed to make legitimate personal workflows, accessibility automation, and QA testing smoother and less disruptive to websites. It does **not** bypass CAPTCHAs, defeat security controls, or override platform Terms of Service. Always respect platform rate limits and account rules.

---

## Contributing

Have a verified install path for another visual browser agent, or tested a better pacing profile? See [CONTRIBUTING.md](CONTRIBUTING.md) and open a PR!

## License

Released under the [MIT License](LICENSE).
