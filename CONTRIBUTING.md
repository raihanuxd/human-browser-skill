# Contributing to Human Browser Skill

Contributions that make `human-browser-skill` clearer, leaner, and more reliable across visual browser agents are welcome!

## What Makes a Great Contribution

- **New verified install paths:** Tested installation instructions for additional open-source or closed browser agents in `README.md`.
- **Real-world edge cases:** Field-tested fixes for SPA transitions, rich-text editors, soft-blocks, or platform pacing profiles in `skills/human-browser-skill/references/platform-profiles.md`.
- **Token efficiency:** Keeping `skills/human-browser-skill/SKILL.md` concise (under 500 lines / 5,000 tokens per the [Agent Skills specification](https://agentskills.io/specification)).

## Guidelines

1. **Keep it instructions-only:** Do not add required binaries, custom browsers, or heavy runtime dependencies to the core skill.
2. **Keep it safe and respectful:** Do not submit CAPTCHA solvers, anti-bot bypass exploits, credential stealers, or spam/abuse workflows.
3. **Preserve spec compliance:** Ensure `skills/human-browser-skill/SKILL.md` keeps valid YAML frontmatter (`name: human-browser-skill`, `description`, `license`) and keeps references one level deep inside `references/`.
4. **Run regression checks:** Test your edits against [TESTING.md](TESTING.md) before opening a PR.

## Submitting Changes

1. Fork the repository and create a short, descriptive branch.
2. Make your edits, verify all markdown links and YAML frontmatter, and run the checks in [TESTING.md](TESTING.md).
3. Open a pull request explaining what you changed and which agent(s) and sites you tested it on.
