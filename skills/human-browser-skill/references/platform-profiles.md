# Platform Pacing Profiles, Friction Thresholds & Anti-Patterns (`v1.3`)

This reference is the authoritative tier table for `human-browser-skill`. Base `SKILL.md` uses **`MODERATE`** defaults; apply the matching tier below whenever running **`STRICT (Write)`** or **`RELAXED`** workflows.

## 1. Risk Tiers

### Tier A — `STRICT (Write / Engagement)`
*Applies to posting, commenting, liking, following, DMs, checkout, ad managers, or account changes on X/Twitter, LinkedIn, Instagram, Facebook, TikTok, Reddit, Threads, YouTube, Gmail/Outlook web, Amazon/eBay seller portals, Meta/Google Ads, banking/fintech, and Cloudflare/Turnstile/DataDome-protected sites.*

- **Initial page load pause:** `2.5–5.5s` (scaled to visible content density)
- **Macro-action settle:** `1.2–3.4s` (plus a `3.5–7.5s` reading spike every `4–6` macro-actions)
- **Warm-up:** `15–30s` of passive feed/home browsing before write actions; no cold deep-linking to `/compose`, `/messages/new`, or `/checkout`
- **Read-to-write ratio:** Browse or read `2–3` items naturally between write/engagement actions
- **Typing:** Native slow typing (`60–145ms/char`) in 1 call when supported; otherwise single-shot for `<= 120 chars` + pre-submit pause, or max `2–3` sentence/paragraph chunks for `> 120 chars` (with visible active editor check after chunk 2; never chunk live-autocomplete inputs)
- **Tab hygiene:** Single active workflow tab (single site-triggered OAuth / `target="_blank"` child tabs are allowed—finish and close before returning)
- **Session caps (track with a running tally, e.g. `[tally: likes 2/12]`):**
  - Likes / reactions / upvotes: `10–15` per session (`8–28s` apart)
  - Follows / connection requests: `5–8` per session (`25–75s` apart)
  - Comments / replies / DMs: `3–5` per session (`45–140s` apart)
  - Posts / form submissions: pause `3.0–6.0s` to review before clicking Submit/Post

> **Note — `STRICT (Read-Only)`:** If the user only asks to read posts, check an order status, or view an inbox on a Tier A site (zero writes/engagement), use **`MODERATE`** pacing with **no** mandatory `15–30s` warm-up penalty. Still do at least **1 brief scroll or browse action** before submitting a search query on Cloudflare or rate-limited sites.

### Tier B — `MODERATE` *(Default)*
*Applies to SaaS dashboards (Notion, WordPress/Elementor, HubSpot, Shopify admin), job boards, travel/booking sites, e-commerce browsing, forums, Cloudflare blogs, and `STRICT (Read-Only)` tasks.*

- **Initial page load pause:** `1.5–3.5s` (scaled to visible content density)
- **Macro-action settle:** `0.7–2.2s` (consecutive fields inside an already-loaded form move smoothly without repeating the full 5-step loop)
- **Reading spike:** `3.5–7.5s` every `4–6` macro-actions
- **Form submissions:** `3.0–6.0s` review pause before Submit; verify DOM change after submit/route swap before clicking again
- **Active searches on protected sites:** Perform at least `1` brief scroll or browse action on the landing page before submitting a search
- **Confirmation guardrail:** Always pause for explicit user confirmation before checkout, payment, booking confirmation, account/security changes, or accepting legal terms

### Tier C — `RELAXED`
*Applies to `localhost`, user-owned staging servers, internal docs, and static reference sites.*

- **Initial page load pause:** `0.4–1.2s`
- **Between actions:** `0.4–1.0s`
- **Typing:** Normal single-shot input unless specifically testing debounced search fields or form validation
- **Goal:** Prevent race conditions with async UI animations, hydration, and debounced handlers while keeping QA runs fast and predictable

## 2. Anti-Bot, Soft-Block & Friction Signals Table

When running Step 5 (**CHECK HEALTH**), distinguish passive background checks and normal SPA transitions from real blocks:

| Signal Category | What It Looks Like | Verification Before Stopping | Required Action |
| --- | --- | --- | --- |
| **Passive Background JS Check** | Silent redirect / interstitial (e.g., `?js_challenge=1&solution=...`) with no user prompt | Allow `5–8s` to auto-resolve without clicking | Continue if resolved; stop if still stuck after `8s` |
| **Interactive Challenge Walls** | reCAPTCHA, hCaptcha, Arkose, Turnstile, URL `/nocaptcha` or `/challenge`, copy like *"Are you a human being?"* or *"Verify you are human"* (even if widget fails to render) | Immediate | Stop immediately; leave tab open and hand to user |
| **HTTP 503 / Error-Wall Soft-Blocks** | Generic 503 / *"Something went wrong"* landing page (e.g., Amazon error wall with fallback search header) | Immediate when landing page is an error wall | Stop immediately; do **not** use fallback search bars or retry |
| **Account Friction & Rate Limits** | Unexpected 2FA/OTP, forced sign-out, HTTP `429`/`403`, *"Try again later"*, *"Action blocked"* | Immediate | Stop immediately; report exact URL and message |
| **SPA Stale-Paint / Route Swap** | URL updated after submit (e.g., `/results?q=...`) while old screen stays painted for a frame | Wait for DOM change / re-observe once | Do **not** double-submit; proceed once new view renders |
| **Loading Spinners** | In-page spinner, skeleton loader, or progress bar | Wait `8–12s` (or `2–3` DOM checks if `wait` is non-blocking) | Stop only if still stuck after threshold |
| **Unresponsive Button** | Click appears to do nothing | Confirm URL didn't change; run `1` check for overlays, `disabled` state, or validation errors | Resolve normal UI blocker if non-legal; stop if silently ignored |
| **Overlays & Consent Banners** | Cookie/consent bar, age gate, legal modal, or marketing popup | Check if blocking target and whether legal/consent | Ignore if non-blocking; dismiss only non-legal marketing popups if blocking; hand off to user for cookie/consent/age/legal gates |
| **Silent Redirect** | Unexpected redirect to `/login` mid-session | Confirm URL changed to login gate | Stop immediately; alert user |

## 3. Five High-Risk Anti-Patterns to Avoid

1. **The Cold Search / Deep-Link Sniper:** Firing a search query on frame 1 of a protected site or jumping straight to `/compose`, `/messages/new`, or `/checkout` with zero prior scroll or dwell.
2. **The Metronome Loop:** Repeating identical round waits or executing the exact same click sequence more than `3` times identically.
3. **The Frozen Word-Chunker:** Splitting a short sentence into 1–4 word LLM turns (creating robotic multi-second freezes) instead of using native slow typing or single-shot input + pre-submit pause.
4. **The Blind Hover / Double-Submitter:** Hovering over autoplay video cards or dense mega-menus, or clicking Submit twice during an SPA stale-paint transition.
5. **The Stubborn Retrier:** Retrying a CAPTCHA, HTTP 503 fallback search bar, overwriting `contenteditable` field, or stuck spinner in a tight loop.
