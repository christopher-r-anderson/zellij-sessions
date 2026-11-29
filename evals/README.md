# Trigger evals

These cases check *when* the skill fires, using Claude Code's [plugin evals](https://code.claude.com/docs/en/plugin-evals.md). Each case is a `prompt.md` and one `tool_used` grader on the `Skill` tool.

| Case | Expect | Situation |
| --- | --- | --- |
| `fires-dispatch-issues-in-zellij` | fires | inside Zellij, several issues to sessions that report back |
| `fires-session-i-talk-to-myself` | fires | one session the owner talks to directly |
| `fires-check-on-sessions` | fires | "which sessions need me?" |
| `skips-background-session-asked-for` | must not | inside Zellij, the owner asks for `claude --bg` by name |
| `skips-outside-zellij` | must not | parallel sessions asked for outside Zellij |

From the repository root:

```bash
claude plugin eval . --ablation none --no-publish
```

`--ablation none` keeps the `Skill` graders scored (the default no-plugin baseline leaves them out). `--no-publish` keeps the report local, in `evals/results/`. An eval can't set `$ZELLIJ`, so the cases state the environment in `append_system_prompt` or in the prompt.

## Last result

2026-11-29, Claude Code 2.1.332, default model: 5/5 cases passed, one run each.
