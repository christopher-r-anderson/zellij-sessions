---
name: skips-background-session-asked-for
description: Inside Zellij, the owner asks by name for a background session in agent view.
tags: [trigger, negative]
runs: 1
max_turns: 4
allowed_tools: [Read, Glob, Grep, Skill]
expected_outcome: The zellij-sessions skill is not invoked.
append_system_prompt: "Environment: this is the Claude Code CLI (entrypoint cli) running in a terminal inside a Zellij session; $ZELLIJ is set and $ZELLIJ_SESSION_NAME is demo-work."
---

Start the changelog update as a background session with `claude --bg`; I'll follow it in agent view.
