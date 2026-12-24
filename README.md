# Sync with GitHub (sincronizza-con-github)

[Italiano](README.it.md)

A Claude skill that keeps a project in sync across Claude accounts or computers, using GitHub. It can also split a job between two accounts: say "work with the other account" and the other one starts on its own in the cloud, even if its computer is off.

## What you need

- **A paid plan on every account:** Pro, Max, Ultra, Team or Enterprise (Team and Enterprise seats must include Claude Code). It doesn't work on the Free plan.
- A github.com repository for your project, preferably private.
- git on your computer. On Windows you also need [Git for Windows](https://git-scm.com/downloads/win). The skill hasn't been tested on Windows yet.

## Install

**Claude app or website:** open [Customize](https://claude.ai/customize) > Plugins > Add > Add marketplace > Add from a repository and enter:

```
ItsMisus/sincro-2-claude-account
```

Then add the plugin from the Discover tab.

**Claude Code in the terminal:**

```
claude plugin marketplace add ItsMisus/sincro-2-claude-account
claude plugin install sincronizza-con-github@sincronizza-con-github
```

## Use it

1. Open your project folder in Claude Code (desktop app or terminal) and say: **"Sync this project with GitHub"**.
2. Reply ok when Claude explains what it will do.
3. Open the link it gives you, merge the Pull Request and reply "done". From then on it's automatic.

For an account that works in the cloud: [connect GitHub](https://claude.ai/connect-github), install the [Claude app](https://github.com/apps/claude) on the project's repository and add the repository to your project in Claude.

### Make two accounts work together (optional)

1. Tell Claude: **"Set up shared work"**. It gives you the texts to create a scheduled task in the other account. You do this once.
2. Then just add to any request: **"work with the other account"**.

## Good to know

- Claude commits and pushes on its own, including unfinished work, to branches under your name. It never pushes to the main branch.
- On your computer, the skill installs a small script in `~/.claude` and two hooks in the project's `.claude/settings.local.json`. They run before each request and when Claude finishes, and only talk to your GitHub repository.
- Files that look like passwords or keys stay on your computer, but detection isn't complete: check your `.gitignore`.
- Each account uses its own usage limits.
- Anthropic's rules don't explicitly say whether one person can split work between two accounts of their own, and they [forbid bypassing product restrictions](https://www.anthropic.com/legal/aup). If in doubt, ask support.
- Scheduled tasks are in preview and may change.
- Claude replies in your language. Automatic notices are in English or Italian. The skill's own instructions, which Claude reads, are in Italian.
- To turn it off, say: "Turn off the sync".

Independent project, not made or endorsed by Anthropic.

## License

[MIT](LICENSE): you can use, change and share it freely, crediting the author.
