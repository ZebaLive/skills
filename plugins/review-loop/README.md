# review-loop

PR workflow skills for Claude Code and Codex.

| Skill | Say | What it does |
|---|---|---|
| `review-loop` | "review loop", "claude loop" | Reviews a change with a Claude reviewer (latest Opus by default) in a loop until both agents agree. |
| `file-pr` | "file a PR" | Files a short PR that leads with the problem, not an inventory of changes. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or agent thread, and keeps their credit. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots, and fixes the real findings. |
| `modernize` | "modernize" | Rebases an old PR and decides if it should still exist. |
| `leaving-pr-comments` | (automatic) | Formats comments that an agent posts on your behalf. |
| `catch-up` | "catch up" | Checks if an old thread's work is still needed, then closes it or rebases it and sums up what's left. |
| `full-send` | "full send" | Takes a change through to merge unattended, using `review-loop` for feedback. |
| `full-stop` | "full stop" | Does the `full-send` work but stops with the PR ready for you to merge. |

`babysit-pr` needs an authenticated `gh` and `python3` for its `pr-wait` script.

## Credit

These skills come from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) by
Theo Browne, under the [MIT License](LICENSE). `review-loop` is adapted from
tstack's `sol-loop` to use Claude models; the other skills are copied with
minimal changes.

Synced with tstack at commit
[`1a1d7b0`](https://github.com/t3dotgg/tstack/commit/1a1d7b076a633d31a33b2f3b984b7f9a9351246d).
To pull later upstream changes, diff from that commit:
`git diff 1a1d7b0 HEAD -- skills/` in a tstack clone.
