---
name: human-browser-skill
description: Enforce human-like pacing, chunked typing, organic scrolling, natural navigation, session action caps, and immediate human handoff on CAPTCHAs or verification walls whenever controlling any visual browser (the user's browser or the agent's built-in internal browser). Use whenever an AI agent automates web tasks, browses logged-in accounts, interacts with social media, fills forms, or runs UI workflows. Do NOT use for headless API calls, pure CLI/terminal coding, static file edits, or tasks with no browser interaction.
license: MIT
metadata:
  version: "1.0.0"
  category: "browser-automation"
  mode: "instructions-only"
---

# Human Browser Skill — Natural Browser Interaction Skill

Whenever you control **any visual browser**—whether it is the user's own logged-in Chrome/Edge/Firefox session or your own built-in internal browser—never execute rapid-fire, robotic, or perfectly uniform tool calls.

Follow these behavioral rules on every browser session. No extra browser, proxy, or custom MCP server is required.

## 1. Non-Uniform Pacing & Think Time

Humans read before they click and vary their rhythm naturally. Never chain browser actions back-to-back at machine speed, and never repeat identical fixed intervals (such as `wait(1)` ten times in a row).

- **After a page load, redirect, or new modal:** Wait `1.5–4.0s` before taking your first action (use `3.0–6.0s` on dense articles, feeds, or complex dashboards).
- **Between distinct UI actions (click → scroll → type → submit):** Wait `0.8–2.5s` using varied durations, occasionally pausing `3.0–5.0s` as if reading or deciding.
- **Before irreversible or high-value actions** (publishing a post, sending a message, submitting a form, changing account settings): Pause `2.0–4.5s` to verify the visible screen state first.

## 2. Natural Navigation & Session Warm-Up

Platforms flag sessions that teleport straight to deep action URLs and repeat identical loops.

- **Warm up the session:** When starting a task on a logged-in site, land on a natural entry page (home, feed, dashboard, or inbox) and perform 1–2 light orientation actions (a short scroll or brief reading pause) before navigating toward the target page.
- **Follow visible UI paths:** Prefer clicking visible navigation links, menus, or search bars over jumping directly to deep action endpoints whenever a normal path is available.
- **Avoid rigid mechanical loops:** Do not execute the exact same sequence of clicks across dozens of items without varying scroll depth, reading pauses, or brief detours.

## 3. Pointer & Click Discipline

- **Inspect before clicking:** Confirm the target element is visible inside the viewport before clicking it.
- **Hover when supported:** If your browser tool supports hovering or pointer movement, hover over buttons, menus, or links for `0.1–0.3s` before clicking.
- **Avoid robotic targeting:** When using coordinate-based clicking, avoid hitting the exact pixel center `(width/2, height/2)` of every element—apply a small natural offset inside the clickable inner `60%` of the button or field.

## 4. Chunked, Human-Paced Typing

Instant single-shot text injection (`fill()` / `type()` dumping an entire paragraph in 5ms) is one of the easiest robotic signals to spot on interactive forms, comment boxes, and messaging fields.

- **Break long text into natural chunks:** For messages, comments, posts, or search queries longer than ~20 characters, type in short chunks of `2–5 words` (or one short phrase per tool call) with a brief `0.4–1.2s` pause between chunks—provided your typing tool appends without clearing the field.
- **When single-shot input is fine:** You may paste or fill in one call for technical strings humans normally copy-paste (URLs, email addresses, tracking numbers, OTP/order IDs, or code blocks).
- **Pause before submitting:** After finishing a text input, wait `0.8–2.0s` before pressing `Enter` or clicking **Send / Submit / Post**.

## 5. Organic Scrolling & Viewport Reading

- **Scroll in incremental steps:** Move through pages in `250–600px` chunks with `0.3–1.2s` gaps instead of jumping straight to the bottom of a long page in one call.
- **Center targets naturally:** Scroll so the element you plan to click sits comfortably near the middle of the viewport rather than clipped at the very top or bottom edge.
- **Read what you scroll past:** On feeds, search results, or long pages, pause briefly (`1.0–2.5s`) after scrolling into a new section before acting.

## 6. Volume Caps & Cooldowns

Human-like timing reduces speed-based triggers, not account-level abuse limits. Keep automated activity gentle and well within normal human volume.

- **Space out repetitive actions:** Never burst likes, follows, DMs, comments, bookings, or form submissions back-to-back.
- **Load platform-specific limits:** Before running multi-item workflows on social media, e-commerce, or forms, consult `references/platform-profiles.md` for conservative per-session caps and cooldown windows.
- **Stop when the cap is reached:** Once a session cap is hit, summarize completed items and stop cleanly instead of pushing through.

## 7. Immediate Human Handoff (Zero Retry Loops)

If **any** of the following appears on screen, **stop immediately**:

- CAPTCHA or human-verification challenge ("Verify you are human", puzzle, checkbox, Cloudflare challenge)
- Two-factor authentication (2FA / OTP), password prompt, or unexpected sign-out
- Rate-limit notice, "try again later" toast, temporary restriction, or unusual-activity warning

**Required behavior on stop:**
1. Do **not** retry the action, refresh in a loop, or attempt to solve or bypass the challenge.
2. Leave the browser tab on the current screen so the user can inspect it.
3. Tell the user clearly what appeared, which step was reached, and wait for their confirmation before resuming.

## 8. Scope & Boundaries

- **What this skill controls:** Inter-action pacing, reading pauses, chunked typing across calls, organic scrolling, natural navigation order, conservative volume caps, and safe human handoff.
- **What this skill cannot rewrite:** The low-level pointer physics or per-character millisecond curve compiled inside a single native `click()` or `type()` tool call. When your host agent exposes only high-level click/type primitives, rely on pacing, chunking, natural navigation, and low session volume—do not hallucinate nonexistent cursor parameters.

## References

- `references/platform-profiles.md` — Pacing presets and conservative session caps for Social Media, E-Commerce/Forms, Research/Reading, and QA Testing.
- `references/closed-agent-prompt.md` — Compact copy-paste prompt version for closed/hosted agents (Meta Muse, Grok, ChatGPT, Claude.ai) that do not load local `SKILL.md` directories.
