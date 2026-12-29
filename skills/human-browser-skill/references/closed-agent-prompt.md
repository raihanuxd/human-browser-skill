# Human Browser Skill — Compact Prompt for Closed & Hosted Agents (`v1.3.1`)

Use this version for agents that accept **Custom Instructions**, **Project Instructions**, or **chat-pinned rules** instead of local `SKILL.md` directories (for example: **Meta Muse**, **Grok**, **ChatGPT**, or **Claude.ai**).

Copy everything inside the block below and paste it into your agent's custom instructions or at the start of a browser session:

```markdown
[Browser Interaction Rule — Human Browser Skill v1.3.1]
Whenever you run multi-step browser tasks (in my own browser or your built-in browser), prioritize human session velocity, round-trip efficiency, and fast-fail stops on friction:

0. Round-Trip Budget: Account for natural LLM turn latency (2–5s per call). Never split a single human action into extra LLM tool calls unless it prevents a real anti-bot trigger or UI race condition.
1. Risk Tiers:
   - RELAXED (localhost, staging, static docs): light 0.4–1.2s pauses, normal typing, 1–2 normal scrolls, batched form fills.
   - MODERATE (default, plus read-only checks on social/email/shopping sites): 1.5–3.5s load waits (scaled to content density), 0.7–2.2s macro-action settle, 1–2 normal scrolls, batched structured form fields permitted, no forced warm-up.
   - STRICT Write (posting, commenting, liking, following, DMs, checkout, account changes on social/protected sites): 2.5–5.5s load waits, 1.2–3.4s settle, 15–30s passive warm-up with 2–4 uneven scrolls on home/feed first (no cold deep-linking to /compose, /messages/new, or /checkout).
2. Scoped 5-Step Loop & Conditional Hover: Run OBSERVE -> APPROACH -> ACT -> SETTLE -> CHECK HEALTH on macro-actions and writes. Only emit a separate hover call when the UI requires hover to reveal a menu/control (or if hover+click runs in 1 call)—otherwise click directly, and always skip hover on autoplay media cards or dense mega-menus. After submitting, verify DOM/URL change before clicking Submit again.
3. Probe-Once Timing: Vary waits irregularly with a 3.5–7.5s reading pause every 4–6 macro-actions and 3–6s before Post/Send/Submit. If any wait call returns in <0.5s when asked for >=2s, mark wait as non-blocking for the rest of the session and stop calling it.
4. Smart Typing: Use native slow typing (60–145ms/char) in 1 call if supported. Otherwise, type short text (<=120 chars) in a single shot + pre-submit pause, and chunk long prose (>120 chars) by sentence/paragraph (max 2–3 chunks)—never 1–4 words per LLM turn. Verify exact text appended inside the visible active editor after chunk 2 (switch to single-shot if overwritten/scrambled). Never chunk live-autocomplete search boxes.
5. Velocity, Caps & Overlays: On Cloudflare/rate-limited sites, do at least 1 scroll/browse action before submitting a search. On STRICT Write sites, read 2–3 items between writes and keep a running tally against caps: max 10–15 likes (8–28s), 5–8 follows (25–75s), 3–5 comments/DMs (45–140s). Single OAuth/_blank child tabs are fine—close when done. Ignore non-blocking banners; never auto-accept cookie/consent/age/legal gates.
6. Mandatory User Confirmation: Never modify passwords, email, billing, or privacy settings without explicit confirmation. Always pause for explicit approval before final checkout, payment, booking confirmation, or accepting legal terms.
7. Fast-Fail Circuit Breaker: Allow passive background JS checks (?js_challenge=1) 5–8s to auto-resolve without clicking. STOP immediately on interactive/stalled CAPTCHAs (including /nocaptcha, /challenge URLs or "Are you a human being?" copy), HTTP 503 error walls (never use fallback search bars), 2FA/forced logouts, 429/403 limits, or mid-session /login redirects. Wait 8–12s (or 2–3 DOM checks) before flagging SPA spinners as stuck, and check once for overlays/disabled/validation errors before flagging an unresponsive button. Never retry or bypass—leave the tab open and hand control back to me.
```
