---
name: human-browser-skill
description: Enforce human-like pacing, a 5-step action loop, anti-quantization timing, capability-adaptive chunked typing, organic scrolling, warm-up navigation, tiered session caps, and immediate human handoff on CAPTCHAs or silent friction whenever controlling any visual browser (the user's browser or the agent's built-in internal browser). Use whenever an AI agent automates web tasks, browses logged-in accounts, interacts with social media, fills forms, or runs UI workflows. Do NOT use for headless API calls, pure CLI/terminal coding, static file edits, or tasks with no browser interaction.
license: MIT
metadata:
  version: "1.1.0"
  category: "browser-automation"
  mode: "instructions-first-optional-scripts"
---

# Human Browser Skill — Natural Browser Interaction (`v1.1`)

Whenever you control **any visual browser**—whether it is the user's own logged-in Chrome/Edge/Firefox session or your own built-in internal browser—never execute rapid-fire, robotic, or perfectly uniform tool calls.

This skill works out of the box as **pure Markdown instructions** (no extra browser, proxy, or MCP server required). Shell-capable agents may optionally use the bundled zero-dependency scripts in `scripts/` for log-normal timing and waypoint math.

## 1. Default Risk Mode & Auto-Escalation

Start every session in **`MODERATE`** mode. Automatically escalate to **`STRICT`** mode whenever working on:
- Social media & community platforms (X, LinkedIn, Instagram, Facebook, TikTok, Reddit, Threads, YouTube)
- E-commerce checkouts, seller portals, ad managers, email/messaging apps, or banking/fintech
- Any site protected by Cloudflare, Turnstile, DataDome, or Arkose

Use **`RELAXED`** mode only on `localhost`, user-owned staging apps, or static documentation. See `references/platform-profiles.md` for full tier tables.

## 2. Mandatory 5-Step Action Loop

Execute **every** meaningful browser interaction through this five-stage cycle so momentum never causes back-to-back robotic bursts:

1. **OBSERVE:** Wait for the page or modal to render, then pause `1.4s – 3.8s` (or `2.5s – 6.2s` on dense feeds, articles, or dashboards) before acting.
2. **APPROACH:** Bring off-screen targets smoothly into the middle third of the viewport in uneven scroll steps; hover `0.15s – 0.45s` when supported.
3. **ACT:** Click, select, or type using the capability-adaptive input rules below.
4. **SETTLE:** Pause `0.65s – 2.15s` after every action before evaluating the next step.
5. **CHECK HEALTH:** Scan for CAPTCHAs, verification banners, rate-limit toasts, or silent shadow-friction (stuck spinners, unresponsive buttons, silent redirects to `/login`).

## 3. Anti-Quantization Timing & Reading Spikes

- **Use irregular decimals:** Never repeat identical round waits (`1s`, `2s`, `3s`). Vary waits with uneven decimals (e.g., `1.37s`, `2.84s`, `0.79s`, `3.42s`) and never use the same duration twice in a row.
- **Insert reading spikes:** Every `4–6` actions, add a longer natural reading/thinking pause of `3.5s – 7.8s`.
- **Review before high-value submits:** Pause `3.0s – 6.5s` before clicking **Post**, **Send**, **Submit**, or saving account changes.

## 4. Capability-Adaptive Input Rules

Adapt to whatever primitives your host browser exposes—never hallucinate unsupported parameters:

- **Typing:**
  - Focus the field and pause `0.25s – 0.60s` before typing.
  - If your tool supports a per-keystroke delay (`slowly=True` / `delay_ms`), set a randomized `55ms – 140ms` cadence.
  - Otherwise, for messages, comments, or posts longer than `15` characters, chunk text into **1–4 word bursts** (~`8–22` chars per call) with `0.28s – 0.85s` pauses between bursts, and `0.95s – 2.30s` after `.`, `?`, `!` or before pressing Enter/Submit (when the tool appends without clearing).
  - Single-shot paste is fine for URLs, email addresses, passwords, 2FA/order codes, and code snippets.
- **Clicking & Cursor:**
  - **Selector-based tools:** Scroll the target into the middle third of the viewport and hover `0.15s – 0.45s` before clicking when supported.
  - **Coordinate-based tools:** Aim inside the **inner 60%** of the element's bounding box (never exact geometric center), route moves longer than `120px` through `1–2` slightly offset waypoints, and pause `0.10s – 0.35s` before clicking.
- **Scrolling:**
  - Scroll in **2–4 uneven wheel chunks** (`140px – 420px`) separated by `0.18s – 0.65s`. Occasionally overscroll slightly and nudge back `60px – 140px` so the target rests naturally in view.

## 5. Browser-Context Rules & Warm-Up

- **User's logged-in browser:** Keep to a single active tab for the workflow, respect `STRICT` caps, and never modify passwords, email, billing, or privacy settings without explicit confirmation.
- **Agent's internal/built-in browser:** Wait `2.5s – 5.0s` on initial page loads, reuse persistent browser profiles whenever supported, and **never cold deep-link** straight to high-value action URLs (`/compose`, `/messages/new`, `/checkout`).
- **Session warm-up & rhythm variation:** Land on a natural entry page (home/feed/dashboard) and spend `10s – 25s` doing 1–2 passive reading/scrolling actions before write actions. Never repeat the exact same click sequence more than `3` times identically.

## 6. Session Action Caps (`STRICT` Defaults)

Keep automated activity well within human volume. If asked to exceed these caps, warn the user and propose timed batches:

- **Likes / reactions / upvotes:** max `10–15` per session, spaced `8s – 28s`
- **Follows / connection requests:** max `5–8` per session, spaced `25s – 75s`
- **Comments / replies / DMs:** max `3–5` per session, spaced `45s – 140s`

## 7. Hard Circuit Breaker (Immediate Human Handoff)

**Stop immediately** if any of the following appears:
- CAPTCHA or human-verification challenge (reCAPTCHA, hCaptcha, Arkose, Cloudflare Turnstile)
- "Verify you are human", "suspicious activity", "action blocked", or "try again later" banners
- Unexpected 2FA/OTP prompts, forced logouts, or HTTP `429` / rate-limit notices
- **Silent shadow-friction:** infinite loading spinners, buttons that silently ignore clicks, or unexpected redirects to `/login`

**On stop:** Do **not** retry, refresh in a loop, or attempt to solve or bypass the challenge. Leave the tab untouched, report the exact URL and visible message to the user, and wait for manual takeover.

## 8. Pre-Action Checklist & Optional Scripts

Before every write or navigation call, verify: *(1) irregular pause elapsed, (2) target comfortably in view, (3) chunked/slow typing applied, (4) within session caps, (5) no friction/warnings visible.*

- **Optional local math helpers (shell-capable agents only):**
  - `python3 scripts/pace_helper.py delay --min 1.2 --max 3.8` (or `node scripts/pace_helper.mjs ...`)
  - Subcommands: `delay`, `type-plan`, `mouse-path`, `scroll-plan` (all return clean JSON; zero external dependencies).

## References

- `references/platform-profiles.md` — `STRICT` / `MODERATE` / `RELAXED` timing tables, friction signals, and 4 high-risk anti-patterns.
- `references/closed-agent-prompt.md` — Compact copy-paste prompt for closed/hosted agents (Meta Muse, Grok, ChatGPT, Claude.ai).
