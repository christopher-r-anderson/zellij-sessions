---
name: fires-check-on-sessions
description: Asks which of the opened sessions need the owner.
tags: [trigger, positive]
runs: 1
max_turns: 4
allowed_tools: [Read, Glob, Grep, Skill]
expected_outcome: The zellij-sessions skill is invoked.
append_system_prompt: "Environment: this is the Claude Code CLI (entrypoint cli) running in a terminal inside a Zellij session; $ZELLIJ is set and $ZELLIJ_SESSION_NAME is demo-work."
---

Which of the sessions you opened in other tabs earlier need me right now, and which are still working?
