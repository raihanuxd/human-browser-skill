<p align="center">
  <img src="assets/banner.jpg" alt="Human Browser Skill — Give any visual browser agent a human rhythm" width="100%" />
</p>

# Human Browser Skill (`human-browser-skill`)

> **Give any visual browser agent human-like pacing—zero-dependency `SKILL.md` for natural timing, chunked typing, organic scrolling, and safe human handoff.**

[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-SKILL.md%20Spec-blue)](https://agentskills.io/specification)
[![Version](https://img.shields.io/badge/Version-1.2.0-informational)](#whats-new-in-v12)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Dependencies: Zero](https://img.shields.io/badge/Dependencies-Zero-brightgreen)](#why-a-pure-skill)

AI browser agents move at machine speed: instant clicks, instant text dumps, zero reading pauses, and back-to-back loops. Whether an agent is controlling **your own logged-in browser** or its **built-in internal browser**, that robotic cadence triggers CAPTCHAs, rate-limit warnings, and account restrictions—especially on social platforms.

**Human Browser Skill** is a lightweight, zero-dependency Agent Skill (`SKILL.md`) that enforces a disciplined macro-action 5-step human loop, capability-adaptive timing, self-checked chunked typing, tiered session caps, and immediate human handoff whenever a CAPTCHA or verified friction signal appears.

---

## What's New in `v1.2`

<p align="center">
  <img src="assets/workflow-diagram.jpg" alt="The 5-Step Human Action Loop" width="100%" />
</p>

Refined from live multi-site browser testing:
- **Capability-Adaptive Timing:** Handles hosts that lack wall-clock `sleep(ms)` or exit `wait` immediately when `document.readyState === 'complete'`—no dead wait loops.
- **Scoped 5-Step Loop:** Applies the full `OBSERVE → APPROACH → ACT → SETTLE → CHECK HEALTH` cycle to macro-actions and writes, while using lightweight pacing for consecutive fields inside an already-loaded form (eliminating step bloat).
- **`STRICT (Read-Only)` vs. `STRICT (Write)`:** Read-only browsing on social/email/shopping sites uses `MODERATE` pacing without forcing a 15–30s warm-up.
- **Smarter Friction Thresholds:** Waits `8–12s` (or `2–3` DOM checks) before flagging an SPA spinner as stuck, and checks once for overlays/disabled states before flagging an unresponsive button.
- **Chunked Typing Self-Check & Exemptions:** Verifies text appended after chunk 2 (falling back cleanly on `clear=True` / React controlled inputs), exempts live-autocomplete search boxes, and drops counterproductive multi-turn LLM coordinate waypoints.
- **Unified Numbers & Restored Closed-Agent Guardrails:** Zero range contradictions across files, plus `RELAXED` mode and mandatory payment/account-change confirmation rules restored in `closed-agent-prompt.md`.
- **100% Pure Markdown (`instructions-only`):** Zero executable code to audit, zero dependencies, and ready for security-reviewed skill directories.

---

## Why a Pure Skill?

Most "anti-bot" workarounds ask you to install patched browsers, manage CDP ports, or run custom MCP servers. **Human Browser Skill** stays deliberately lean:

- **Works on any browser:** Applies equally to your personal Chrome/Edge/Firefox session and an agent's built-in internal browser.
- **Zero setup overhead:** No Docker containers, no browser swaps, no MCP daemons—just drop in `SKILL.md` (or paste the compact prompt for closed agents).
- **Safe by design:** Built around respectful pacing, volume discipline, mandatory confirmation before payments or account changes, and **immediate human handoff** on CAPTCHAs, 2FA, or rate limits—never retry loops or bypass hacks.

### What a Pure `SKILL.md` Controls (and What It Doesn't)

| Signal | Handled by `human-browser-skill`? | Notes |
| --- | :---: | --- |
| Inter-action speed & reading pauses | Depends on host wait primitive | Uses irregular decimals when `sleep(ms)` exists; falls back to varied integers or DOM-paced single steps when `wait` exits early on loaded pages |
| Instant wall-of-text typing dumps | Yes | Native slow typing (`60–145ms/char`) or `1–4 word` bursts with chunk-2 append self-check (live-autocomplete boxes exempted) |
| Teleporting straight to deep action URLs | Yes | Mandatory `15–30s` warm-up on `STRICT (Write)` tasks and visible UI navigation |
| Instant `scrollTo` jumps | Yes | `2–4` uneven wheel chunks (`140–420px` or smallest available host scroll steps) |
| High-volume bursts (likes, DMs, submits) | Yes | Tiered session caps via `references/platform-profiles.md` |
| CAPTCHA / 2FA / verified friction loops | Yes | Hard circuit breaker + immediate handoff to the human (with SPA spinner thresholds to prevent false aborts) |
| Low-level pointer curve inside a single native `click()` | Partial | Aims inside inner 60% of bounding boxes; single-call curved paths depend on host driver |
| Browser fingerprint, datacenter IP, WebDriver flags & Bot User-Agent / Web Bot Auth headers | No | Controlled by your host browser/network—human pacing cannot override explicit bot headers or datacenter IP blocks |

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
        ├── SKILL.md                           # Core skill instructions (v1.2.0)
        └── references/
            ├── platform-profiles.md           # STRICT/MODERATE/RELAXED tiers, friction thresholds & anti-patterns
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

Once installed, the skill activates automatically on browser tasks, or you can invoke it explicitly:

- *"Use human-browser-skill to browse my LinkedIn feed, read 3 posts on AI agents, and draft replies—pause for my approval before posting."*
- *"With human-browser-skill enabled, check my open orders on the store dashboard and stop if any login or verification screen appears."*
- *"Run this QA walkthrough on our staging app using the RELAXED tier from human-browser-skill."*

---

## Responsible Use

This skill is designed to make legitimate personal workflows, accessibility automation, and QA testing smoother and less disruptive to websites. It does **not** bypass CAPTCHAs, spoof fingerprints, defeat security controls, or override platform Terms of Service. Always respect platform rate limits and account rules.

---

## Contributing

Have a verified install path for another visual browser agent, or tested a better pacing profile? See [CONTRIBUTING.md](CONTRIBUTING.md) and open a PR!

## License

Released under the [MIT License](LICENSE).
