---
name: fires-session-i-talk-to-myself
description: One separate session for the owner to talk to directly, with no coordinating.
tags: [trigger, positive]
runs: 1
max_turns: 4
allowed_tools: [Read, Glob, Grep, Skill]
expected_outcome: The zellij-sessions skill is invoked.
append_system_prompt: "Environment: this is the Claude Code CLI (entrypoint cli) running in a terminal inside a Zellij session; $ZELLIJ is set and $ZELLIJ_SESSION_NAME is demo-work."
---

Open a separate Claude session in a new tab and have it look into the flaky checkout test. I'll talk to it there myself; it doesn't need to report back to you.
