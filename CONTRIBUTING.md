# Contributing to Human Browser Skill

Contributions that make `human-browser-skill` clearer, leaner, and compatible with more visual browser agents are welcome!

## What Makes a Great Contribution

- **New agent install paths:** Verified installation instructions for additional open-source or closed browser agents in `README.md`.
- **Platform pacing profiles:** Refined, realistic timing windows or session caps in `skills/human-browser-skill/references/platform-profiles.md`.
- **Token efficiency:** Keeping `skills/human-browser-skill/SKILL.md` concise (under 500 lines / 5,000 tokens per the [Agent Skills specification](https://agentskills.io/specification)).

## Guidelines

1. **Keep it instructions-only:** Do not add required binaries, custom browsers, or heavy runtime dependencies to the core skill.
2. **Keep it safe and respectful:** Do not submit CAPTCHA solvers, anti-bot bypass exploits, credential stealers, or spam/abuse workflows.
3. **Preserve spec compliance:** Ensure `skills/human-browser-skill/SKILL.md` keeps valid YAML frontmatter (`name: human-browser-skill`, `description`, `license`) and keeps references one level deep inside `references/`.

## Submitting Changes

1. Fork the repository and create a short, descriptive branch.
2. Make your edits and verify that all markdown links and YAML frontmatter remain valid.
3. Open a pull request explaining what you changed and which agent(s) you tested it with.
