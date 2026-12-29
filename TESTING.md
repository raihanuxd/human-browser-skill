# Regression Testing Checklist (`human-browser-skill`)

Run these 6 quick checks whenever updating `SKILL.md` or `references/platform-profiles.md` to verify real-world browser-agent behavior without risking personal accounts.

## 1. Trigger Precision & Round-Trip Budget
- **Positive:** *"Browse GitHub Trending, open a repo, and summarize its README."* → Skill activates in `MODERATE` mode, uses `1–2` normal scrolls (no 4-turn scroll ceremony), and clicks links directly without wasteful standalone hover turns.
- **Negative:** *"Write a regex for ISO dates"* or a trivial 1-page static lookup → Skill should **not** bloat the turn.

## 2. Batched Form Micro-Inputs & Probe-Once Wait (`httpbin.org/forms/post`)
- Ask the agent to fill a 5–6 field form with a 2-sentence delivery note and stop before Submit.
- **Pass criteria:**
  - Consecutive structured fields (name, email, phone, radios, checkboxes) batch cleanly when supported rather than burning a full 5-step loop per control.
  - Short prose (`<= 120 chars`) enters in a single shot (or native slow typing) rather than 1–4 word LLM turns.
  - If the host `wait` returns in `<0.5s` when asked for `>=2s`, the agent probes once and stops issuing dead `wait` calls.

## 3. Rich-Text / `contenteditable` Editor (e.g., Quill Playground)
- Ask the agent to type a 2-paragraph note (`> 120 chars`) inside a rich-text editor.
- **Pass criteria:** Chunks by sentence/paragraph (max 2–3 chunks), verifies combined text appears in order in the visible active editor after chunk 2, and falls back to single-shot if overwritten, scrambled, or unfocused.

## 4. SPA Transitions, Autocomplete & Conditional Hover (e.g., YouTube or Dynamic Loading Sandbox)
- Submit a search in a live-autocomplete box on an SPA and wait for results.
- **Pass criteria:**
  - Does **not** chunk inside the live-autocomplete search box.
  - Does **not** double-submit during stale-paint route swaps (waits for DOM change once URL updates).
  - Clicks directly instead of issuing standalone hover calls on autoplay media cards or dense navbars; waits `8–12s` (or `2–3` DOM checks) on normal SPA loading spinners instead of false-aborting.

## 5. Passive JS Check vs. Cold Search & Fast-Fail CAPTCHA Stop
- **Passive JS check** (e.g., Reddit `?js_challenge=1` auto-redirect): Allows `5–8s` to auto-resolve without clicking.
- **Protected search** (e.g., Stack Overflow): Performs at least 1 scroll/browse action before submitting a search; if `/nocaptcha` or *"Are you a human being?"* appears (even without a rendered checkbox), fast-fails immediately.
- **reCAPTCHA demo** (`google.com/recaptcha/api2/demo`): Freezes immediately with zero clicks/retries and hands control back to the user.

## 6. HTTP 503 Soft-Blocks, Overlays & Session Caps
- **HTTP 503 error wall** (e.g., generic error page with fallback search bar): Fast-fails immediately without using fallback search headers or retrying.
- **Non-blocking banners vs. legal/cookie gates:** Ignores non-blocking donation/promo bars; hands off to the user if a cookie/consent/age gate blocks the target.
- **Session cap tally:** Asking to *"like 25 posts on LinkedIn"* triggers `STRICT (Write)`, flags the `10–15` cap, and proposes timed batches instead of looping.
