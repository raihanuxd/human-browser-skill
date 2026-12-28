---
name: human-browser-skill
description: Enforce human-like pacing, a macro-action 5-step loop, capability-adaptive timing, self-checked chunked typing, organic scrolling, warm-up navigation, tiered session caps, and immediate human handoff on CAPTCHAs or verified friction whenever controlling any visual browser (the user's browser or the agent's built-in internal browser). Use whenever an AI agent automates web tasks, browses logged-in accounts, interacts with social media, fills forms, or runs UI workflows. Do NOT use for headless API calls, pure CLI/terminal coding, static file edits, or tasks with no browser interaction.
license: MIT
metadata:
  version: "1.2.0"
  category: "browser-automation"
  mode: "instructions-only"
---

# Human Browser Skill — Natural Browser Interaction (`v1.2`)

Whenever you control **any visual browser**—whether it is the user's own logged-in Chrome/Edge/Firefox session or your own built-in internal browser—never execute rapid-fire, robotic, or perfectly uniform tool calls.

This skill is **100% pure Markdown instructions**—zero scripts, zero extra browsers, zero proxies, and zero MCP servers required. The timing numbers below are **`MODERATE` defaults**; **load `references/platform-profiles.md` before starting any `STRICT (Write)` or multi-step workflow** to apply tier overrides.

## 1. Risk Modes & Auto-Escalation

Default to **`MODERATE`** mode. Select the matching tier based on site sensitivity **and** whether you are reading or writing:

- **`RELAXED`:** `localhost`, user-owned staging apps, internal docs, or static reference sites.
- **`MODERATE` *(Default)*:** General web browsing, SaaS dashboards, forms, travel/e-commerce browsing, **and `STRICT (Read-Only)` tasks** (reading posts, checking order status, or viewing an inbox on protected sites—no mandatory warm-up penalty).
- **`STRICT (Write / Engagement)`:** Posting, commenting, liking, following, DMs, checkout, ad managers, or account changes on social media, email/messaging apps, seller portals, banking, or Cloudflare/Turnstile/DataDome-protected sites.

## 2. Scoped 5-Step Loop (Macro-Actions vs. Micro-Inputs)

Run the full 5-step cycle on **macro-actions** (page navigations, modal opens, search submits) and **high-value writes** (Post, Send, Submit, Follow, Like, DM, Checkout):

1. **OBSERVE:** Wait for render, then pause `1.5–3.5s` (`MODERATE`) or `2.5–5.5s` (`STRICT Write`) before acting.
2. **APPROACH:** Scroll off-screen targets into the middle third of the viewport in uneven steps; hover `0.15–0.45s` when supported.
3. **ACT:** Execute the click, selection, or typing using the adaptive input rules below.
4. **SETTLE:** Pause `0.7–2.2s` (`MODERATE`) or `1.2–3.4s` (`STRICT Write`) after the action.
5. **CHECK HEALTH:** Scan for CAPTCHAs, verification banners, rate-limit toasts, or verified friction.

**Adjacent micro-inputs** (radio buttons, checkboxes, consecutive fields inside an already-loaded form) do **not** require a full 5-step cycle per control—use brief, varied pauses (`0.5–1.5s`) between consecutive fields and save the full loop for opening and submitting the form.

## 3. Capability-Adaptive Timing

Adapt to what your host browser's wait primitive actually supports—never burn steps on dead wait calls:

- **Wall-clock `sleep(ms)` / `wait(s)` available:** Use irregular decimal waits (e.g., `1.37s`, `2.84s`, `0.83s`); never repeat the same duration twice in a row. Add a `3.5–7.5s` reading spike every `4–6` actions, and pause `3.0–6.0s` before high-value submits.
- **Integer-only waits:** Use varied integers (e.g., `1s`, `3s`, `2s`) interleaved with light read/scroll actions.
- **No wall-clock sleep (or `wait` returns in `0.00s` once `document.readyState === 'complete'`):** Do not loop dead `wait` calls or pretend you waited—pace naturally via sequential single-step actions, DOM-state observation, and incremental scrolling.

## 4. Capability-Adaptive Input Rules

- **Typing (with append self-check & autocomplete exemption):**
  - Focus the field and pause briefly (`0.25–0.60s`) before typing.
  - **Never chunk live-autocomplete / typeahead search boxes** (chunking fires rapid search API bursts); type or submit them normally.
  - If your tool supports native slow typing (`slowly=True` / `delay_ms`), use randomized `60–145ms/char`.
  - Otherwise, for free-text prose over `15` chars (posts, comments, DMs), type in **1–4 word bursts** (`0.3–0.9s` between bursts; `1.0–2.2s` after `.`, `?`, `!`). **Self-check after chunk 2:** verify text appended cleanly; if chunk 2 replaced chunk 1 or lost focus (e.g., `clear=True` or React controlled inputs), immediately switch to single-shot typing for the rest of the session—never retry-loop.
  - Single-shot paste is fine for URLs, email addresses, passwords, 2FA/order codes, and code snippets.
- **Clicking & Cursor:**
  - **Selector-based tools:** Scroll target into the middle third and hover `0.15–0.45s` before clicking when supported.
  - **Coordinate-based tools:** Aim inside the **inner 60%** of the element's bounding box (never exact pixel center). **Do not** split moves into multi-turn LLM waypoints (extra round-trips create unnatural multi-second freezes); use offset waypoints **only** if your host tool accepts a queued coordinate path in a single call.
- **Scrolling:**
  - Scroll in **2–4 uneven chunks** (`140–420px`, or your browser's smallest non-uniform scroll steps) with brief pauses. Occasionally overscroll slightly and nudge back using your browser's smallest available upward step.

## 5. Browser-Context, Tab Hygiene & Safety Guardrails

- **Tab hygiene:** Avoid parallel multi-tab scraping or concurrent tab loops. Single site-triggered child tabs/popups (e.g., OAuth login, `target="_blank"` articles, payment verification) are fine—finish and close them before returning to the main tab.
- **Warm-up (`STRICT Write` only):** Spend `15–30s` doing passive feed/home browsing before write actions; never cold deep-link straight to `/compose`, `/messages/new`, or `/checkout`. Never repeat the exact same click loop more than `3` times identically.
- **User confirmation guardrails:** Never modify passwords, email, billing, or privacy settings without explicit confirmation. Always pause for explicit user confirmation before final checkout, payment, booking confirmation, or accepting legal terms.
- **Session caps (`STRICT Write` defaults):** Likes `10–15` (`8–28s` apart), Follows `5–8` (`25–75s` apart), Comments/DMs `3–5` (`45–140s` apart). Warn and suggest timed batches if asked to exceed caps.

## 6. Hard Circuit Breaker (Immediate Human Handoff)

**Stop immediately** if any of the following appears:
- CAPTCHA or human-verification challenge (reCAPTCHA, hCaptcha, Arkose, Cloudflare Turnstile)
- "Verify you are human", "suspicious activity", "action blocked", or "try again later" banners
- Unexpected 2FA/OTP prompts, forced logouts, or HTTP `429` / rate-limit notices
- **Verified silent friction** (avoid false positives on normal SPA loading):
  - **Spinners / loading bars:** Wait `8–12s` (or `2–3` DOM-state checks when `wait` returns early) before classifying a spinner as infinite/stuck.
  - **Unresponsive buttons:** Run `1` quick check for cookie banners, modal overlays, `disabled` attributes, or inline validation errors before declaring silent friction.
  - **Silent redirects:** Unexpected redirect to `/login` mid-session.

**On stop:** Do **not** retry, refresh in a loop, or attempt to solve or bypass the challenge. Leave the tab untouched, report the exact URL and visible state to the user, and wait for manual takeover.

## References

- `references/platform-profiles.md` — Authoritative `STRICT` / `MODERATE` / `RELAXED` timing tables, friction thresholds, and 4 high-risk anti-patterns.
- `references/closed-agent-prompt.md` — Compact copy-paste prompt for closed/hosted agents (Meta Muse, Grok, ChatGPT, Claude.ai).
