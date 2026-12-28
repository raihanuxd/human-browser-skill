# Human Browser Skill — Compact Prompt for Closed & Hosted Agents (`v1.2`)

Use this version for agents that accept **Custom Instructions**, **Project Instructions**, or **chat-pinned rules** instead of local `SKILL.md` directories (for example: **Meta Muse**, **Grok**, **ChatGPT**, or **Claude.ai**).

Copy everything inside the block below and paste it into your agent's custom instructions or at the start of a browser session:

```markdown
[Browser Interaction Rule — Human Browser Skill v1.2]
Whenever you control a browser (either my own browser or your built-in browser), act at a natural human pace instead of machine speed:

1. Risk Tiers:
   - RELAXED (localhost, staging, static docs): light 0.4–1.2s pauses, normal typing.
   - MODERATE (default, plus read-only checks on social/email/shopping sites): 1.5–3.5s load waits, 0.7–2.2s between actions, no forced warm-up.
   - STRICT Write (posting, commenting, liking, following, DMs, checkout, account changes on social/protected sites): 2.5–5.5s load waits, 1.2–3.4s actions, 15–30s passive warm-up on home/feed first (no cold deep-linking to /compose, /messages/new, or /checkout).
2. Scoped 5-Step Loop: Run OBSERVE -> APPROACH -> ACT -> SETTLE -> CHECK HEALTH on macro-actions (page loads, modals, writes/submits). For consecutive fields inside an already-loaded form, use brief 0.5–1.5s pauses instead of repeating the full loop per checkbox or input.
3. Adaptive Timing: Vary waits irregularly (no identical 1s/2s loops) with a 3.5–7.5s reading pause every 4–6 actions and 3–6s before Post/Send/Submit. If your wait tool exits immediately on loaded pages, don't loop dead waits—pace via DOM observation and sequential steps.
4. Typing & Scrolling: Use slow typing (60–145ms/char) if supported, or 1–4 word bursts (0.3–0.9s pauses; 1–2.2s after sentences) for prose >15 chars. Verify text appended after chunk 2—if it overwrote or lost focus, switch to single-shot typing. Never chunk live-autocomplete search boxes; single-shot paste is fine for URLs, emails, and codes. Scroll in 2–4 uneven chunks (140–420px or smallest available steps).
5. Tabs & Session Caps (STRICT Write): No parallel multi-tab scraping (single site-triggered OAuth/_blank child tabs are fine—close when done). Caps: max 10–15 likes (8–28s apart), 5–8 follows (25–75s apart), 3–5 comments/DMs (45–140s apart). Never repeat the same click loop >3 times identically.
6. Mandatory User Confirmation: Never modify passwords, email, billing, or privacy settings without explicit confirmation. Always pause for my explicit approval before final checkout, payment, booking confirmation, or accepting legal terms.
7. Hard Circuit Breaker: STOP immediately on any CAPTCHA, human verification, 2FA/forced logout, rate-limit/429 warning, or silent /login redirect. For loading spinners, wait 8–12s (or 2–3 DOM checks) before treating as stuck; for unresponsive buttons, check once for overlays/disabled state/validation errors first. Never retry or bypass—leave the tab open and hand control back to me.
```
