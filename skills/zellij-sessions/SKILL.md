---
name: zellij-sessions
description: >-
  Open Claude Code sessions in new Zellij tabs, each in its own git worktree,
  from the Claude Code CLI running inside Zellij; then check on them, message
  them, and close them.
when_to_use: >-
  Use in the Claude Code CLI inside Zellij ($ZELLIJ is set) when separate Claude
  sessions are asked for, by the owner or by the project's own instructions:
  opening one or more in new tabs or worktrees, or checking on, messaging, or
  closing sessions opened this way. Inside Zellij, prefer it to background
  sessions (--bg) and agent teams, which Zellij can't show as tabs, unless the
  owner asks for those by name. It carries out the request; it does not decide
  whether work should be split. Do not use in the Claude desktop app or outside
  Zellij.
allowed-tools:
  - Bash(zellij action list-panes *)
  - Bash(zellij action dump-screen *)
---

# Claude sessions in Zellij tabs

Zellij shows each Claude Code session's state on its tab and in its inbox (`Ctrl o`, then `i`). Your part is to open sessions as interactive `claude` processes in their own tabs, keep track of the ones you open, and leave everything else alone. If `$ZELLIJ` is not set, tell the owner this needs the Claude Code CLI inside Zellij, and stop.

Commands other than `list-panes` and `dump-screen` ask the owner for permission unless their settings allow them. Use absolute paths: your shell's working directory may have moved. Below, `<root>` is the repository's top level (`git rev-parse --show-toplevel` from where you started).

## Open a session

1. Pick a short name of letters, digits, and `-`, such as `api-42`: it names the session, its worktree, its branch (`worktree-<name>`), and its inbox entry. Make sure it's free: no `<root>/.claude/worktrees/<name>` and no `worktree-<name>` branch (`claude -w` would reopen an existing worktree), and no pane with that title. Pick a tab title too, such as `42 rate limits`, or reuse the name.
2. Make a session id with `uuidgen` (or `cat /proc/sys/kernel/random/uuid`).
3. Open the tab. Pass the prompt through a quoted heredoc, so the shell runs nothing in it:

   ```bash
   zellij action new-tab --no-focus --name "<tab title>" --cwd "<root>" -- \
     claude -w <name> -n <name> --session-id <uuid> -- "$(cat <<'PROMPT'
   <the prompt, exactly as the owner or project gave it>
   PROMPT
   )"
   ```

   - `-w <name>` gives it its own worktree on a new branch from origin's default branch (local `HEAD` without an origin). Leave `-w` out only when the owner wants the session in the current checkout.
   - Leave out `-- "$(…)"` to open a session that waits for the owner to type.
   - Add `--model`, `--effort`, or `--permission-mode` only when asked; otherwise the session follows the owner's settings. Sessions in different permission modes hold each other's messages for approval.
   - It prints the new tab's id.
4. Find the new pane in `zellij action list-panes --json -a`: not a plugin, with that `tab_id`. Make a Zellij restart resume the conversation instead of rerunning the prompt:

   ```bash
   zellij action set-resurrect-command -p terminal_<pane id> --cwd "<root>/.claude/worktrees/<name>" -- claude --resume <uuid> -n <name>
   ```

   (Without `-w`, `--cwd "<root>"`.) The first time you open a session, also make your own tab resume this conversation: `zellij action set-resurrect-command -p "terminal_$ZELLIJ_PANE_ID" --cwd "<the directory you started in>" -- claude --resume "$CLAUDE_CODE_SESSION_ID"`, and tell the owner you did.
5. Check its screen once (`dump-screen`). If it shows "Workspace trust not yet accepted", the repository was never trusted: close that pane, and ask the owner to run `claude` in `<root>` once and accept the trust dialog.
6. Tell the owner the tab title. Remember each session's name, uuid, and worktree.

## Check on sessions

`zellij action list-panes --json -a` lists each session's pane with its name as `title`, Claude Code's state in `attention.status` (`Working`, `NeedsYou`, `Done`, or `Idle`), and the step or the reason it needs the owner in `attention.text`. `exited` means its command ended. After a Zellij restart, pane ids change and restored panes are `is_held` until started; while held, a pane's title is its resume command, which contains the name.

`zellij action dump-screen --pane-id terminal_<id>` prints a session's screen without switching tabs (`--full` adds the scrollback). Never answer a session's prompts or type into its pane for the owner; tell them which tab needs them.

## Talk to sessions

Sessions reach each other with `ListAgents` and `SendMessage`; a session opened here is listed under its name. To hear back from one, say so in its prompt, with your own name from `ListAgents`, for example: "When you finish, send <your name> a one-line summary with SendMessage." To give a running session more work, `SendMessage` it. Never ask a session to do something the owner denied or blocked here.

## Close a session

Only when the owner asks, and only a session you opened:

1. Its `attention.status` is `Done` or `Idle`. If it's `Working` or `NeedsYou`, ask the owner first.
2. `git -C <worktree> status --short --untracked-files=all` is empty. Otherwise tell the owner what's uncommitted and stop. Ignored files (build output, `.env`) are deleted with the worktree; mention them if they matter.
3. Close it and remove the worktree:

   ```bash
   zellij action close-pane -p terminal_<pane id>      # its tab closes with it if nothing else is there
   git -C "<root>" worktree unlock "<root>/.claude/worktrees/<name>"   # Claude Code locks it while the session runs; "not locked" is fine
   git -C "<root>" worktree remove "<root>/.claude/worktrees/<name>"
   ```

Never pass `--force` to `git worktree remove`, and never delete the branch. Commits stay on `worktree-<name>`; tell the owner the branch name, and whether it's pushed. For a session without `-w`, only close its pane.

## After a Zellij restart

Zellij restores each tab but waits for Enter before rerunning its command, so sessions show `is_held`. Enter in a session's tab runs `claude --resume <uuid> -n <name>`, and the conversation continues under its name. Ask the owner before restarting their sessions; then `zellij action send-keys -p terminal_<id> Enter` for each one you opened.
