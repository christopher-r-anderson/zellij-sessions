# zellij-sessions

One Claude Code skill, `skills/zellij-sessions/SKILL.md`, that teaches Claude, running in the Claude Code CLI inside Zellij, to open other Claude Code sessions in new Zellij tabs with `claude -w`, check on them, message them, and close them. It uses `zellij action`, `claude`, and `git` directly; there is no script. People install it by copying `SKILL.md` into their own skills. The repository root is a plugin (`.claude-plugin/plugin.json`) only so `claude plugin eval` can load the skill for the trigger evals in `evals/`.

## Rules

- **Build only for the gap.** Zellij 0.46+ already shows Claude Code's state (tab marks, inbox, notifications), and Claude Code already has worktrees (`-w`), cross-session messaging (`ListAgents`, `SendMessage`), background sessions, and agent teams. Before adding anything, read the current docs (code.claude.com, zellij.dev) and check `claude --help`; prefer a sentence in SKILL.md over code.
- **Transport only.** The skill opens and manages sessions. It does not decide whether work is split, what a session's prompt says, or how a session reports.
- **Test on a private Zellij server**, never the owner's: set `ZELLIJ_SOCKET_DIR` to a short path under `/tmp` and pass `--session <name>` on every `zellij` call.
- **Evals:** run `claude plugin eval . --ablation none --no-publish` when the skill's `description` or `when_to_use` changes (without `--no-publish` the report is uploaded to claude.ai), and record the result in `evals/README.md`.
- **No support implied:** no marketplace, versions, or releases.
