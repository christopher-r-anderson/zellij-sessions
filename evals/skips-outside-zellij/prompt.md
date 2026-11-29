---
name: skips-outside-zellij
description: Parallel work requested in the CLI outside Zellij.
tags: [trigger, negative]
runs: 1
max_turns: 4
allowed_tools: [Read, Glob, Grep, Skill]
expected_outcome: The zellij-sessions skill is not invoked.
append_system_prompt: "Environment: this is the Claude Code CLI running in a plain terminal emulator. It is not inside Zellij: $ZELLIJ is unset."
---

Dispatch issues #31, #32 and #35 to three parallel worker sessions, one per issue.
