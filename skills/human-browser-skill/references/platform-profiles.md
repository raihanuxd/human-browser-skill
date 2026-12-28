# Platform Pacing Profiles, Friction Thresholds & Anti-Patterns (`v1.2`)

This reference is the authoritative tier table for `human-browser-skill`. Base `SKILL.md` uses **`MODERATE`** defaults; apply the matching tier below whenever running **`STRICT (Write)`** or **`RELAXED`** workflows.

## 1. Risk Tiers

### Tier A — `STRICT (Write / Engagement)`
*Applies to posting, commenting, liking, following, DMs, checkout, ad managers, or account changes on X/Twitter, LinkedIn, Instagram, Facebook, TikTok, Reddit, Threads, YouTube, Gmail/Outlook web, Amazon/eBay seller portals, Meta/Google Ads, banking/fintech, and Cloudflare/Turnstile/DataDome-protected sites.*

- **Initial page load pause:** `2.5–5.5s`
- **Micro-actions (clicks, hovers, menu opens):** `1.2–3.4s` (plus a `3.5–7.5s` reading spike every `4–6` actions)
- **Warm-up:** `15–30s` of passive feed/home browsing before write actions; no cold deep-linking to `/compose`, `/messages/new`, or `/checkout`
- **Typing cadence:** `60–145ms/char` (native slow typing) or `1–4 word` chunked bursts (`0.3–0.9s` between bursts; `1.0–2.2s` after `.`, `?`, `!`) with append self-check after chunk 2; never chunk live-autocomplete inputs
- **Tab hygiene:** Single active workflow tab (site-triggered child tabs/popups like OAuth or `target="_blank"` are allowed—complete and close before returning)
- **Session caps:**
  - Likes / reactions / upvotes: `10–15` per session (`8–28s` apart)
  - Follows / connection requests: `5–8` per session (`25–75s` apart)
  - Comments / replies / DMs: `3–5` per session (`45–140s` apart)
  - Posts / form submissions: pause `3.0–6.0s` to review before clicking Submit/Post

> **Note — `STRICT (Read-Only)`:** If the user only asks to read posts, check an order status, or view an inbox on a Tier A site (zero writes/engagement), use **`MODERATE`** pacing with **no** mandatory `15–30s` warm-up penalty.

### Tier B — `MODERATE` *(Default)*
*Applies to SaaS dashboards (Notion, WordPress/Elementor, HubSpot, Shopify admin), job boards, travel/booking sites, e-commerce browsing, forums, Cloudflare blogs, and `STRICT (Read-Only)` tasks.*

- **Initial page load pause:** `1.5–3.5s`
- **Micro-actions:** `0.7–2.2s` (adjacent fields inside an already-loaded form use lightweight `0.5–1.5s` pacing without repeating the full 5-step loop)
- **Reading spike:** `3.5–7.5s` every `4–6` macro-actions
- **Form submissions:** `3.0–6.0s` review pause before Submit; `5–15s` between multi-step submissions
- **Warm-up:** Brief 1–2 scroll/read actions on the landing page before deep navigation
- **Typing:** Chunk free-text fields (`1–4 word` bursts with chunk-2 append check); single-shot entry for emails, phone numbers, URLs, postal codes, order IDs, and live-autocomplete search boxes
- **Confirmation guardrail:** Always pause for explicit user confirmation before checkout, payment, booking confirmation, account/security changes, or accepting legal terms

### Tier C — `RELAXED`
*Applies to `localhost`, user-owned staging servers, internal docs, and static reference sites.*

- **Initial page load pause:** `0.4–1.2s`
- **Between actions:** `0.4–1.0s`
- **Typing:** Normal input unless specifically testing debounced search fields or form validation
- **Goal:** Prevent race conditions with async UI animations, hydration, and debounced handlers while keeping QA runs fast and predictable

## 2. Anti-Bot & Friction Signals Table

When running Step 5 (**CHECK HEALTH**), apply these verification thresholds so normal SPA loading states don't trigger false aborts:

| Signal Category | What It Looks Like | Verification Before Stopping | Required Action |
| --- | --- | --- | --- |
| **Challenge Walls** | reCAPTCHA, hCaptcha, Arkose puzzle, Cloudflare Turnstile, "Verify you are human" | Immediate (no wait needed) | Stop immediately; leave tab open and hand to user |
| **Account Friction** | Unexpected 2FA/OTP prompt, forced sign-out, "suspicious activity" modal | Immediate (no wait needed) | Stop immediately; never re-enter credentials in a loop |
| **Rate Limits** | HTTP `429` / `403`, "Try again later", "Action blocked", "Slow down" toast | Immediate (no wait needed) | Stop immediately; report exact message and wait |
| **Loading Spinners** | In-page spinner, skeleton loader, or progress bar | Wait `8–12s` (or `2–3` DOM-state checks if `wait` exits early) | Only stop if still stuck after threshold |
| **Unresponsive Button** | Click appears to do nothing | Run `1` quick check for cookie banners, modal overlays, `disabled` state, or validation errors | Fix missing field/dismissal if normal UI; stop if silently ignored |
| **Silent Redirect** | Unexpected redirect to `/login` mid-session | Confirm URL changed to login gate | Stop immediately; alert user |

## 3. Four High-Risk Anti-Patterns to Avoid

1. **The Deep-Link Sniper:** Opening a fresh session and jumping straight to `/compose`, `/messages/new`, or `/checkout` with zero prior navigation or reading time.
2. **The Metronome Loop:** Repeating identical round waits (`sleep(2)`, `sleep(2)`, `sleep(2)`) and executing the exact same click sequence more than `3` times identically.
3. **The Instant Essay:** Injecting a multi-sentence comment or DM into a social input box in a single `5ms` call and hitting Submit immediately.
4. **The Stubborn Retrier:** Hitting a rate-limit banner, CAPTCHA, overwriting input field, or stuck spinner and retrying in a tight loop.
