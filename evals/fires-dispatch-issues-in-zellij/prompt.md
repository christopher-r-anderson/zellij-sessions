---
name: fires-dispatch-issues-in-zellij
description: Hands several issues to parallel sessions from the CLI inside Zellij, with reports back.
tags: [trigger, positive]
runs: 1
max_turns: 4
allowed_tools: [Read, Glob, Grep, Skill]
expected_outcome: The zellij-sessions skill is invoked.
append_system_prompt: "Environment: this is the Claude Code CLI (entrypoint cli) running in a terminal inside a Zellij session; $ZELLIJ is set and $ZELLIJ_SESSION_NAME is demo-work."
---

Dispatch issues #31 (rate limiting), #32 (retry backoff) and #35 (dark mode toggle) to three separate Claude sessions, each in its own git worktree, and have them report back to you when they're done.
