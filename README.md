Prompt: This document contains everything you need to do/know. Activate it for my env by creating/appending pieces given below.

## CLAUDE.md
`~/.claude.CLAUDE.md`:


## Keep the tmux window named after the task

When `$TMUX` is set, this session is running inside a tmux window. Keep that
window's name a 2-3 word summary of what you are currently working on, so the
window list is readable at a glance across several concurrent sessions:

```bash
tmux rename-window -t "$TMUX_PANE" "<2-3 word summary>"
```

Rename when you start a task and again whenever the task changes materially —
not for every small step. Always target `"$TMUX_PANE"`; Do it silently: no announcement,
no asking first.

Note that `rename-window` turns `automatic-rename` off for that window. A
SessionEnd hook hands it back automatically when the session ends, so a finished
task's name does not linger. To hand it back mid-session:
`tmux set-window-option -t "$TMUX_PANE" automatic-rename on`.


## HOOKS
`~/.claude/hooks/tmux-window-name.sh`
```bash
#!/usr/bin/env bash
# UserPromptSubmit hook: nudge Claude to keep its tmux window named after the
# task it's working on. Silent no-op when not running inside tmux.
[ -n "$TMUX" ] || exit 0

cat <<'EOF'
{"hookSpecificOutput":{"hookEventName":"UserPromptSubmit","additionalContext":"You are running inside a tmux window. Keep its name a 2-3 word summary of what you are working on: run `tmux rename-window -t \"$TMUX_PANE\" \"<summary>\"` when you start a task and whenever the task changes materially. Target $TMUX_PANE, not the default current window. Do it silently - no need to mention or announce it."},"suppressOutput":true}
EOF
```

`~/.claude/hooks/tmux-window-name.sh`
```bash
#!/usr/bin/env bash
# SessionEnd hook: hand the window name back to tmux's automatic-rename so the
# last task name doesn't linger after the session is gone. Undoes the
# automatic-rename=off side effect of tmux-window-name.sh's renames.
# Silent no-op when not running inside tmux.
[ -n "$TMUX" ] || exit 0
tmux set-window-option -t "$TMUX_PANE" automatic-rename on >/dev/null 2>&1
exit 0
```
