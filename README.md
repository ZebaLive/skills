# skills

ZebaLive's skills for Claude Code and Codex. Install any plugin on its own.

| Plugin | What it does |
| --- | --- |
| [`review-prs`](plugins/review-prs/skills/review-prs/SKILL.md) | Reviews one or more GitHub PRs and writes one validated review file, sorted by severity, in depthfirst style. Re-reviews only what changed after fixes. |
| [`review-loop`](plugins/review-loop/README.md) | PR workflow skills based on [t3dotgg/tstack](https://github.com/t3dotgg/tstack): a Claude review-and-fix loop ("review loop"), plus `file-pr`, `takeover`, `babysit-pr`, `modernize`, `leaving-pr-comments`, `catch-up`, `full-send`, and `full-stop`. |
| [`jira-ticket-writing`](plugins/jira-ticket-writing/skills/jira-ticket-writing/SKILL.md) | Writes plain-language, outcome-based Jira tickets: problem first, observable acceptance criteria, parent epic, Definition of Ready, and explicit blockers. Works with any Jira tool. |

## Install in Claude Code

```bash
claude plugin marketplace add ZebaLive/skills
claude plugin install review-prs@zeba-skills
```

Inside a session, `/plugin marketplace add ZebaLive/skills` and `/plugin install review-prs@zeba-skills` do the same.

## Install in Codex

```bash
codex plugin marketplace add ZebaLive/skills
codex plugin add review-prs@zeba-skills
```

## Update

```bash
claude plugin marketplace update zeba-skills
codex plugin marketplace upgrade
```

## Add a skill

1. Create `plugins/<name>/skills/<name>/SKILL.md`.
2. Copy `plugins/review-prs/.claude-plugin/plugin.json` to `plugins/<name>/.claude-plugin/plugin.json`. Change the name and description.
3. Add an entry for the plugin to `.claude-plugin/marketplace.json`.
4. Run `claude plugin validate .` and fix every error.

Codex reads the same `.claude-plugin/` files, so one layout serves both tools.

## Layout

```
.claude-plugin/marketplace.json        marketplace "zeba-skills", one entry per plugin
plugins/<name>/.claude-plugin/plugin.json
plugins/<name>/skills/<skill>/SKILL.md one or more skills
```

## Credit

The `review-loop` plugin is based on [t3dotgg/tstack](https://github.com/t3dotgg/tstack) by Theo Browne (MIT). See [its README](plugins/review-loop/README.md).
