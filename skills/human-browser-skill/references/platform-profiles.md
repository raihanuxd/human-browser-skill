# Platform Pacing Profiles, Friction Signals & Anti-Patterns

Load this reference when running multi-step browser workflows so pacing, warm-up, and session caps match the sensitivity of the target site.

## 1. Risk Tiers

### Tier A — `STRICT`
*Applies to X/Twitter, LinkedIn, Instagram, Facebook, TikTok, Reddit, Threads, YouTube, Gmail/Outlook web, Amazon/eBay seller portals, Meta/Google Ads, and banking/fintech.*

- **Initial page load pause:** `2.5s – 5.5s`
- **Micro-actions (clicks, hovers, menu opens):** `1.2s – 3.4s` (plus a `4.0s – 8.0s` reading spike every 4–6 actions)
- **High-value writes (posts, comments, DMs, follows):** `30s – 140s` spacing
- **Warm-up:** `15s – 30s` of passive feed/home browsing before write actions
- **Typing cadence:** `65ms – 150ms` per character (or `1–4 word` chunked bursts with `0.35s – 0.95s` pauses)
- **Tab limit:** `1` active workflow tab max
- **Session caps:**
  - Likes / reactions: `10–15` per session (`8s – 28s` apart)
  - Follows / connection requests: `5–8` per session (`25s – 75s` apart)
  - Comments / replies / DMs: `3–5` per session (`45s – 140s` apart)
  - Posts / form submissions: pause `3.0s – 6.5s` to review before clicking Submit/Post

### Tier B — `MODERATE` *(Default)*
*Applies to SaaS dashboards (Notion, WordPress/Elementor, HubSpot, Shopify admin), job boards, travel/booking sites, e-commerce browsing, forums, and Cloudflare-protected blogs.*

- **Initial page load pause:** `1.5s – 3.5s`
- **Micro-actions:** `0.7s – 2.2s`
- **Form submissions:** `5s – 15s` between multi-step submissions
- **Warm-up:** Brief 1–2 scroll/read actions on the landing page before deep navigation
- **Typing:** Chunk free-text fields (notes, messages, bios); single-shot entry is fine for emails, phone numbers, postal codes, and order/tracking IDs
- **Hard stop rule:** Always pause for user confirmation before checkout, payment, booking confirmation, or legal terms

### Tier C — `RELAXED`
*Applies to `localhost`, user-owned staging servers, internal docs, and static reference sites.*

- **Initial page load pause:** `0.4s – 1.2s`
- **Between actions:** `0.4s – 1.0s`
- **Typing:** Normal input unless specifically testing debounced search fields or form validation
- **Goal:** Avoid race conditions with async UI animations, hydration, and debounced handlers while keeping QA runs fast and predictable

## 2. Anti-Bot & Friction Signals Table

When running Step 5 (**CHECK HEALTH**) of the action loop, treat any of these as a hard stop:

| Signal Category | What It Looks Like | Required Action |
| --- | --- | --- |
| **Challenge Walls** | reCAPTCHA, hCaptcha, Arkose puzzle, Cloudflare Turnstile, "Verify you are human" | Stop immediately; hand tab to user |
| **Account Friction** | Unexpected 2FA/OTP prompt, forced sign-out, "suspicious activity" modal | Stop immediately; do not re-enter credentials in a loop |
| **Rate Limits** | HTTP `429` / `403`, "Try again later", "Action blocked", "Slow down" toast | Stop immediately; report exact message and wait |
| **Silent Shadow-Friction** | Infinite loading spinner, buttons silently ignoring clicks, silent redirect to `/login` | Stop after 1 observation; do not keep clicking—alert user |

## 3. Four High-Risk Anti-Patterns to Avoid

1. **The Deep-Link Sniper:** Opening a fresh session and jumping straight to `/compose`, `/messages/new`, or `/checkout` with zero prior navigation or reading time.
2. **The Metronome Loop:** Repeating identical round waits (`sleep(2)`, `sleep(2)`, `sleep(2)`) and executing the exact same 3-click sequence dozens of times in a row.
3. **The Instant Essay:** Injecting a 300-character comment or DM into a social input box in a single `5ms` call and hitting Submit `50ms` later.
4. **The Stubborn Retrier:** Hitting a rate-limit banner, CAPTCHA, or stuck spinner and retrying the same click or refreshing the page in a tight loop.
