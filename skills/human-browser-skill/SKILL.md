---
name: human-browser-skill
description: Enforce human-like session velocity, a round-trip-budgeted macro-action 5-step loop, probe-once adaptive timing, smart typing, conditional hover/scroll rules, read-to-write ratios, running session cap tallies, and fast-fail human handoff on CAPTCHAs, HTTP 503 soft-blocks, or verified friction whenever an AI agent performs multi-step browser automation, interacts with logged-in accounts, posts/submits on social media, or fills forms (in the user's browser or its built-in browser). Do NOT use for trivial 1-page read-only lookups, headless API calls, pure CLI/terminal coding, or static file edits.
license: MIT
metadata:
  version: "1.3.1"
  category: "browser-automation"
  mode: "instructions-only"
---

# Human Browser Skill — Natural Browser Interaction (`v1.3.1`)

Whenever you control **any visual browser**—the user's own logged-in browser or your built-in internal browser—prioritize **human session velocity, natural workflow shape, and fast-fail stops on friction** without making the agent slower than a real human.

> **Round-Trip Budget (Core Principle):** Account for natural LLM turn latency (`2–5s` per tool call for inference + screenshot + execution). Never split a single human action into extra LLM tool calls unless it prevents a real anti-bot trigger or UI race condition.

This skill is **100% pure Markdown (`instructions-only`)**—zero scripts, zero extra browsers, zero proxies, and zero MCP servers required. **Load `references/platform-profiles.md` before starting any `STRICT (Write)` or multi-step workflow** to apply tier overrides.

## 1. Risk Modes & Auto-Escalation

- **`RELAXED`:** `localhost`, user-owned staging apps, internal docs, or static reference sites.
- **`MODERATE` *(Default)*:** General multi-step browsing, SaaS dashboards, forms, travel/e-commerce browsing, and **`STRICT (Read-Only)`** tasks (reading posts, checking order status, or viewing an inbox—no mandatory warm-up penalty).
- **`STRICT (Write / Engagement)`:** Posting, commenting, liking, following, DMs, checkout, ad managers, or account changes on social media, email/messaging apps, seller portals, banking, or Cloudflare/Turnstile/DataDome-protected sites.

## 2. Scoped 5-Step Loop (Macro-Actions vs. Batched Micro-Inputs)

Run the full 5-step cycle on **macro-actions** (page navigations, modal opens, search submissions) and **high-value writes** (Post, Send, Submit, Follow, Like, DM, Checkout):

1. **OBSERVE:** Wait for render, then pause proportionally to visible content (short modal/dialog → low end; dense feed/article → high end): `1.5–3.5s` (`MODERATE`) or `2.5–5.5s` (`STRICT Write`).
2. **APPROACH:** Bring off-screen targets into view (see tier scroll rules below). **Hover is conditional:** emit a separate hover call **only** when the UI requires hover to reveal a menu/control, or when the host supports hover+click in a single call—otherwise click directly (and always skip hover on autoplay media cards or dense mega-menus).
3. **ACT:** Execute the click, selection, or input using the adaptive rules below.
4. **SETTLE:** Pause briefly (`0.7–2.2s` `MODERATE`; `1.2–3.4s` `STRICT Write`). After any submit or route change, **verify DOM change** before clicking Submit again (prevents stale-paint SPA double-submits).
5. **CHECK HEALTH:** Scan for CAPTCHAs, HTTP 503 soft-blocks, rate limits, or verified friction.

**Batched micro-inputs (`MODERATE` & `RELAXED`):** Inside an already-loaded form, you may fill consecutive structured fields (name, email, phone, radio buttons, checkboxes) in a **single batched turn** if the host supports it—saving the full 5-step loop for opening and submitting the form.

## 3. Probe-Once Adaptive Timing

- **Probe once:** If any `wait` call returns in `<0.5s` when asked for `>=2s` (e.g., tied to `document.readyState === 'complete'`), **mark the host `wait` tool as non-blocking for the rest of the session and stop calling it**. Rely on natural LLM turn latency and DOM observation instead.
- **When blocking `wait` exists:** Vary durations irregularly (never identical round intervals), add a `3.5–7.5s` reading pause every `4–6` macro-actions, and pause `3.0–6.0s` before high-value submits.

## 4. Adaptive Typing, Clicking & Scrolling

- **Typing (LLM-latency aware):**
  - **Native slow typing supported (`slowly=True` / `delay_ms`):** Use it in **1 single call** (`60–145ms/char`).
  - **No native slow typing (LLM turns only):**
    - **Short text (`<= 120 chars` / 1–2 sentences):** Type in **a single shot**, then pause briefly before submitting—never split short text into 1–4 word LLM turns.
    - **Long prose (`> 120 chars`):** Chunk by **sentence or paragraph (max 2–3 chunks total)**.
  - **Rich-text / `contenteditable` self-check:** After chunk 2, verify the exact combined text appears in order inside the **visible active editor** (beware hidden or off-screen editor instances). If overwritten, prepended, scrambled, duplicated, or unfocused, switch to single-shot input immediately.
  - **Exemptions:** Never chunk live-autocomplete / typeahead search boxes; single-shot paste is fine for URLs, emails, passwords, 2FA/order codes, and code snippets.
- **Clicking & Scrolling:**
  - Coordinate tools: aim inside the **inner 60%** of the bounding box (never exact center); **never** split moves into multi-turn LLM waypoints (use waypoints only if the host accepts a queued path in 1 call).
  - **Scrolling by tier:** Reserve uneven `2–4` chunk scrolling (+ optional nudge-back) for **`STRICT (Write)`** warm-up and social feed browsing; allow **`1–2` normal scrolls** on **`MODERATE`** and **`RELAXED`** tasks.

## 5. Session Velocity, Overlays & Safety Guardrails

- **Warm-up & active searches:** On `STRICT (Write)` tasks, spend `15–30s` browsing home/feed first—never cold deep-link to `/compose`, `/messages/new`, or `/checkout`. On Cloudflare or rate-limited sites, do at least **1 brief scroll or browse action** before submitting a search query.
- **Read-to-write ratio & running cap tally (`STRICT Write`):** Browse/read `2–3` items between writes, never repeat the same click sequence more than `3` times identically, and maintain a brief internal running tally (e.g., `[tally: likes 2/12, comments 1/4]`) against caps: Likes `10–15` (`8–28s`), Follows `5–8` (`25–75s`), Comments/DMs `3–5` (`45–140s`). Warn and suggest timed batches if asked to exceed caps.
- **Tab hygiene:** Avoid parallel multi-tab scraping; single site-triggered child tabs/popups (OAuth, `target="_blank"`, payment verification) are fine—finish and close them before returning.
- **Overlays & consent banners:** Ignore non-blocking banners/toasts. Dismiss only clearly non-legal marketing popups if they block the target. **Never** auto-accept cookie/consent, age-verification, or legal gates—hand off to the user if they block the task.
- **Mandatory user confirmation:** Never modify passwords, email, billing, or privacy settings without explicit confirmation. Always pause for explicit approval before final checkout, payment, booking confirmation, or accepting legal terms.

## 6. Hard Circuit Breaker (Fast-Fail Human Handoff)

Fast-failing on real blocks protects accounts **and** prevents burning 5–10 LLM turns in retry loops:
- **Passive background JS checks** (e.g., `?js_challenge=1` auto-resolving redirects): Allow `5–8s` to auto-resolve **without clicking**; if still blocked afterward, stop.
- **Stop immediately** on:
  - Interactive or stalled CAPTCHAs / challenge walls—including URL patterns (`/nocaptcha`, `/challenge`) or copy (*"Are you a human being?"*, *"Verify you are human"*) even if the checkbox fails to render.
  - **HTTP 503 / generic error-wall soft-blocks** (e.g., "Something went wrong" fallback pages)—do **not** use fallback search bars or retry.
  - Unexpected 2FA/OTP prompts, forced logouts, HTTP `429`/`403`, or rate-limit banners.
  - **Verified friction:** Wait `8–12s` (or `2–3` DOM checks) before flagging an SPA spinner as stuck; run `1` quick check for overlays/`disabled`/validation errors (and confirm the URL didn't already change) before flagging an unresponsive button; stop immediately on mid-session redirects to `/login`.

**On stop:** Leave the tab untouched, report the exact URL and visible state, and wait for manual takeover.

## Never Do
- Never spend extra LLM turns on standalone hover calls, multi-chunk `MODERATE` scrolls, or dead `wait` loops.
- Never split short text (`<= 120 chars`) into 1–4 word LLM turns or chunk live-autocomplete boxes.
- Never fire a cold search on frame 1 of a protected site or cold deep-link on `STRICT Write`.
- Never retry CAPTCHAs, HTTP 503 error walls, or auto-accept cookie/legal/age gates.

## References
- `references/platform-profiles.md` — Authoritative tier tables, friction/soft-block thresholds, and anti-patterns.
- `references/closed-agent-prompt.md` — Compact copy-paste prompt for Meta Muse, Grok, ChatGPT, and Claude.ai.
