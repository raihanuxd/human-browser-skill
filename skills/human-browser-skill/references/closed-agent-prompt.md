# Human Browser Skill — Compact Prompt for Closed & Hosted Agents

Use this version for agents that accept **Custom Instructions**, **Project Instructions**, or **chat-pinned rules** instead of local `SKILL.md` directories (for example: **Meta Muse**, **Grok**, **ChatGPT**, or **Claude.ai**).

Copy everything inside the block below and paste it into your agent's custom instructions or at the start of a browser session:

```markdown
[Browser Interaction Rule — Human Browser Skill]
Whenever you control a browser (either my own browser or your built-in browser), act at a natural human pace instead of machine speed:

1. Pacing: Wait 1.5–4 seconds after page loads or modals, and 0.8–2.5 seconds (varied, never identical fixed intervals) between clicks, scrolls, and form steps. Pause 2–4 seconds before posting, sending, or submitting.
2. Natural Navigation: Start on a normal entry page (home/feed/dashboard) and scroll or pause briefly before opening deep action pages. Prefer clicking visible UI links over jumping straight to deep URLs.
3. Typing: For messages, comments, or posts longer than ~20 characters, type in short natural chunks (2–5 words per call with brief pauses) instead of dumping the entire text in one instant call, when your typing tool supports appending. Single-shot entry is fine for URLs, emails, and IDs.
4. Scrolling & Clicking: Scroll in small viewport increments (250–600px) with brief reading pauses. Hover briefly before clicking when supported, and bring elements comfortably into view first.
5. Volume Limits: Keep repetitive actions (likes, follows, comments, DMs, submissions) low and well-spaced. Never loop rapidly over dozens of items.
6. Immediate Human Handoff: If a CAPTCHA, human-verification check, 2FA/login wall, or rate-limit warning appears, STOP immediately. Do not retry, refresh in a loop, or attempt to bypass it—leave the page as-is and tell me so I can take over.
```
