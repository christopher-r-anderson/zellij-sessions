# zellij-sessions

[Zellij](https://zellij.dev) 0.46 has [built-in support for coding agents](https://zellij.dev/agents/): Claude Code reports its state to it, so each tab shows whether its session needs you, is working, or is done, and Zellij's inbox gathers the ones that need you.

Claude Code doesn't know how to open sessions there; its background sessions and agent teams don't show up as Zellij tabs. This skill teaches it to:

- open sessions in new background tabs with `claude -w`, each in its own git worktree, and resume them after a Zellij restart;
- check on them through Zellij's state, and message them with Claude Code's cross-session messaging;
- close them: close the tab and remove the worktree, keeping the branch and its commits.

This is a personal project with no support. It may be archived or deleted once Claude Code or Zellij does this on its own.

## Requirements

- Claude Code CLI 2.1.295+, Zellij 0.46+, and git
- A repository you've run `claude` in before, since `claude -w` needs it trusted

## Install

The skill is one file. Copy it into your personal skills:

```bash
mkdir -p ~/.claude/skills/zellij-sessions
curl -fsSL -o ~/.claude/skills/zellij-sessions/SKILL.md \
  https://raw.githubusercontent.com/christopher-r-anderson/zellij-sessions/main/skills/zellij-sessions/SKILL.md
```

Add `.claude/worktrees/` to your repository's `.gitignore`.

## Use

Start Zellij, run `claude` inside it, and ask:

- "Open a session in a new tab for issue #12 and have it add an export command."
- "Start sessions for issues #12, #15, and #18, and have each message you when it's done."
- "Which sessions need me?"
- "Close notes-12."

Each session gets a short name, such as `notes-12`, which also names its worktree, its branch (`worktree-notes-12`), and its inbox entry. Answer its prompts in its tab or from the inbox (`Ctrl o`, then `i`). After a Zellij restart, press Enter in a tab to resume its conversation, including the tab you opened them from.

Claude closes a session only when you ask, and only if it's finished or idle and its worktree has nothing uncommitted. Ignored files in the worktree, such as `.env` or build output, are deleted with it.

Worth knowing:

- Worktrees branch from origin's default branch, not from your current checkout.
- The `zellij action` and `git worktree` commands it runs ask for permission unless your settings allow them.
- To use Claude Code's background sessions or agent teams instead, ask for them by name.

## Development

The skill is [`SKILL.md`](skills/zellij-sessions/SKILL.md). To try a checkout, symlink `skills/zellij-sessions` into `~/.claude/skills/`. The repository root is also a plugin only so `claude plugin eval` can run the [trigger evals](evals/README.md).

## License

[CC0 1.0](LICENSE)
