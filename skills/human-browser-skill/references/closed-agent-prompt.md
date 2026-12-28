# Human Browser Skill — Compact Prompt for Closed & Hosted Agents (`v1.1`)

Use this version for agents that accept **Custom Instructions**, **Project Instructions**, or **chat-pinned rules** instead of local `SKILL.md` directories (for example: **Meta Muse**, **Grok**, **ChatGPT**, or **Claude.ai**).

Copy everything inside the block below and paste it into your agent's custom instructions or at the start of a browser session:

```markdown
[Browser Interaction Rule — Human Browser Skill v1.1]
Whenever you control a browser (either my own browser or your built-in browser), act at a natural human pace instead of machine speed:

1. Risk Mode: Default to MODERATE; auto-escalate to STRICT on social media, e-commerce checkouts, ad managers, email/messaging apps, banking, or Cloudflare/Turnstile sites.
2. 5-Step Loop: For every action, follow OBSERVE (1.4–3.8s wait after load; 2.5–6.2s on dense feeds) -> APPROACH (scroll smoothly to middle third; hover 0.15–0.45s if supported) -> ACT -> SETTLE (0.65–2.15s) -> CHECK HEALTH.
3. Anti-Quantization Timing: Never repeat identical round waits (1s, 2s, 3s). Use irregular decimal waits (e.g., 1.37s, 2.84s) and add a 3.5–7.8s reading pause every 4–6 actions. Pause 3–6.5s before Post/Send/Submit.
4. Warm-Up & Navigation: Start on a normal entry page (home/feed/dashboard) with 10–25s of passive scrolling/reading before write actions. Never cold deep-link to /compose, /messages/new, or /checkout, and never repeat the exact same click loop more than 3 times identically.
5. Typing & Scrolling: For messages, comments, or posts over 15 chars, use slow typing (55–140ms/char) if supported, or type in 1–4 word chunks with 0.28–0.85s pauses (0.95–2.3s after sentences). Single-shot paste is fine for URLs, emails, and codes. Scroll in 2–4 uneven chunks (140–420px).
6. Session Caps (STRICT): Max 10–15 likes (8–28s apart), 5–8 follows (25–75s apart), 3–5 comments/DMs (45–140s apart) per session. Single active tab on logged-in accounts.
7. Hard Circuit Breaker: STOP immediately on any CAPTCHA, human verification, 2FA/forced logout, rate-limit/429 warning, or silent shadow-friction (infinite spinners, unresponsive buttons, silent redirects to /login). Do not retry or bypass—leave the tab as-is and tell me so I can take over.
```
