# Platform Pacing Profiles & Session Caps

Load this reference when running multi-step workflows so pacing and volume match the sensitivity of the site.

## 1. Social Media & Community Platforms
*Applies to X/Twitter, LinkedIn, Instagram, Facebook, Reddit, TikTok, Discord, and forums.*

- **Page load pause:** `2.5–5.0s`
- **Between actions:** `1.5–4.0s` (with an occasional `5.0–10.0s` reading pause)
- **Typing:** Always chunk replies, comments, and DMs into `2–4 word` bursts with `0.5–1.3s` gaps. Pause `1.5–3.0s` before clicking **Post / Send**.
- **Warm-up:** Spend `10–20s` scrolling the home feed or notifications naturally before navigating to a profile or composer.
- **Conservative session caps:**
  - Likes / reactions: max `10–15` per session, spaced `8–20s` apart
  - Comments / replies: max `3–5` per session, spaced `45–120s` apart
  - Direct messages / connection requests: max `3–5` per session, spaced `60–180s` apart
  - Follows / unfollows: max `5–8` per session, spaced `20–45s` apart
- **Hard stop rule:** Stop immediately on any verification modal, shadow-throttle notice, or "slow down" banner.

## 2. E-Commerce, Bookings & Interactive Forms
*Applies to retail checkouts, travel sites, ticketing, portals, and multi-step applications.*

- **Page load pause:** `1.5–3.5s`
- **Between form fields:** `0.8–2.0s`
- **Typing:** Chunk free-text fields (notes, messages, bios). Single-shot entry is fine for emails, phone numbers, postal codes, and coupon/order codes.
- **Navigation:** Browse from category/search results into item pages rather than opening 10 product URLs in rapid succession.
- **Hard stop rule:** Always pause and ask the user before final payment, booking confirmation, legal/terms acceptance, or CAPTCHA challenges.

## 3. Web Research & Content Reading
*Applies to news sites, documentation, blogs, directories, and knowledge bases.*

- **Page load pause:** `1.5–3.0s`
- **Scrolling:** Step through articles in `350–600px` scrolls with `0.6–1.8s` reading pauses.
- **Tab hygiene:** Open pages sequentially rather than spawning bursts of tabs simultaneously.
- **Hard stop rule:** If a site displays a Cloudflare/bot check or paywall prompt, stop and notify the user.

## 4. Automated QA & Staging Environments
*Applies to your own staging apps, localhost, or authorized test environments.*

- **Page load pause:** `0.8–1.5s`
- **Between actions:** `0.4–1.0s`
- **Typing:** Chunked typing optional unless specifically testing debounced search inputs or form validation states.
- **Goal:** Prevent race conditions with async UI animations, hydration, and debounced handlers while keeping test runs predictable.
