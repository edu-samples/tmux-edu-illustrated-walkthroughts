# Interacting with tmux Popups via xdotool

## Problem Statement

`tmux display-popup` creates an overlay pane inside the terminal window. The popup
is a separate input layer that **cannot be reached by `tmux send-keys`** — those
keys go to the underlying pane instead. To send keystrokes into a tmux popup
programmatically, we need to use X11-level input injection via `xdotool`.

However, `xdotool` has a critical gotcha: the `--window` flag on `key` / `type`
commands uses `XSendEvent`, which most modern toolkits (GTK, Qt — including
Konsole) silently reject. The correct approach is to **activate the window first**
with `windowactivate --sync`, then send keys without `--window` so `xdotool` uses
the XTEST extension instead.

## Prerequisites

* `tmux` (tested with 3.x)
* `xdotool`
* `wmctrl`
* `import` (from ImageMagick — for screenshots)
* A graphical terminal emulator (Konsole, xterm, etc.)
* An X11 display (Wayland may require XWayland)

## Experiment

### Step 1: Create a tmux session and open a terminal window

Create a detached tmux session and open a Konsole window attached to it:

```bash
# Create detached tmux session
tmux new-session -d -s popup-exp -c /tmp/claude/popup/experiment

# Open a Konsole window attached to it
konsole -e /usr/bin/tmux attach-session -t popup-exp &

# Wait for the window to appear
sleep 3
```

Now find the window ID using `wmctrl`. The window title will contain the session
name:

```bash
# List all windows and find ours
wmctrl -l | grep "popup-exp"
# example output:
# 0x09200010  3 myhost experiment : tmux: client — Konsole

# Extract the window ID
WIN_ID=$(wmctrl -l | grep "popup-exp" | awk '{print $1}' | tail -1)
echo "Window ID: $WIN_ID"
```

Take a screenshot of the window to verify:

```bash
import -window "$WIN_ID" 01-fresh-tmux.png
```

![Step 1 — Fresh tmux session in Konsole](01-fresh-tmux.png)

**What we see:** A clean tmux session with a bare `$` prompt and the status bar
showing `[popup-exp] 0:bash*` at the bottom.

---

### Step 2: Open a tmux popup

Send the `tmux display-popup` command to the session:

```bash
tmux send-keys -t popup-exp "tmux display-popup -w 80% -h 60% -E 'bash -i'" Enter
sleep 2

import -window "$WIN_ID" 02-popup-open.png
```

> **Note:** If the shell inside tmux doesn't have `tmux` in its `PATH`, use the
> full path `/usr/bin/tmux`. Also beware that if the tmux prefix key is `Ctrl+t`
> (or just `t`), `tmux send-keys` may intercept the leading `t` character — using
> the full path avoids this issue.

![Step 2 — Popup is now open](02-popup-open.png)

**What we see:** The popup appears as a bordered rectangle in the center of the
terminal. It has its own `$` prompt — a fresh bash shell running inside the popup
overlay. The parent pane is visible behind it showing the command that launched
the popup.

---

### Step 3: Attempt `tmux send-keys` — keys miss the popup

Now try the intuitive approach — sending keys via `tmux send-keys`:

```bash
tmux send-keys -t popup-exp "echo 'this went to the PARENT, not popup'" Enter
sleep 1

import -window "$WIN_ID" 03-tmux-sendkeys-miss.png
```

![Step 3 — tmux send-keys misses the popup](03-tmux-sendkeys-miss.png)

**What we see:** The text `echo 'this went to the PARENT, not popup'` appeared in
the **background pane** (visible behind the popup border), NOT inside the popup.
The popup's `$` prompt remains empty and untouched.

**This is the core problem:** `tmux send-keys` targets the active pane of the
session, but the popup is a separate overlay that tmux treats differently.

---

### Step 4: Use xdotool — keys reach the popup

The solution is to use `xdotool` to inject keystrokes at the X11 level. The
window's focused input goes to whatever tmux is currently showing — which is the
popup:

```bash
# IMPORTANT: activate the window first, then type WITHOUT --window flag
xdotool windowactivate --sync "$WIN_ID"
sleep 0.3
xdotool type "echo 'Hello from INSIDE the popup!'"
sleep 0.2
xdotool key Return
sleep 1

import -window "$WIN_ID" 04-xdotool-hits-popup.png
```

> **Why `windowactivate --sync` instead of `key --window`?**
>
> `xdotool key --window <id>` uses `XSendEvent` which sets a synthetic flag.
> Most modern toolkits (GTK, Qt, Konsole) **reject synthetic events** as a
> security measure. Using `windowactivate` first focuses the window, then
> subsequent `type`/`key` commands without `--window` use the **XTEST extension**
> which bypasses this rejection.
>
> ```
> xdotool key --window $WIN  →  XSendEvent  →  synthetic flag  →  REJECTED
> xdotool windowactivate + key  →  XTEST  →  no flag  →  ACCEPTED ✓
> ```

![Step 4 — xdotool successfully sends to popup](04-xdotool-hits-popup.png)

**What we see:** Inside the popup we can now see:

* The command: `$ echo 'Hello from INSIDE the popup!'`
* The output: `Hello from INSIDE the popup!`
* A fresh `$` prompt ready for more input

The background pane still shows the earlier failed `tmux send-keys` text.

---

### Step 5: Run more commands inside the popup

Continue sending commands via xdotool:

```bash
xdotool windowactivate --sync "$WIN_ID"
sleep 0.2
xdotool type "date +%Y-%m-%d"
xdotool key Return
sleep 0.5
xdotool type "pwd"
xdotool key Return
sleep 0.5
xdotool type "echo 'xdotool can reach the popup layer'"
xdotool key Return
sleep 1

import -window "$WIN_ID" 05-popup-commands.png
```

![Step 5 — Multiple commands executed in popup](05-popup-commands.png)

**What we see:** The popup now shows a full interactive session:

* `date +%Y-%m-%d` → `2026-02-18`
* `pwd` → `/tmp/claude/popup/experiment`
* `echo 'xdotool can reach the popup layer'` → `xdotool can reach the popup layer`

All commands executed inside the popup, not in the parent pane.

---

### Step 6: Close the popup and inspect the parent

Close the popup by typing `exit`:

```bash
xdotool windowactivate --sync "$WIN_ID"
sleep 0.2
xdotool type "exit"
xdotool key Return
sleep 2

import -window "$WIN_ID" 06-popup-closed-parent-visible.png
```

![Step 6 — Popup closed, parent pane visible](06-popup-closed-parent-visible.png)

**What we see:** The popup has disappeared and the parent pane is fully visible
again. We can now see:

1. The original `tmux display-popup` command
2. The `echo 'this went to the PARENT, not popup'` text that was queued by
   `tmux send-keys` in Step 3
3. That command has now **executed** — printing `this went to the PARENT, not popup`
4. A fresh `$` prompt

This confirms that `tmux send-keys` was buffering input into the parent pane all
along, while the popup was absorbing the xdotool input.

---

## Summary

| Method | Target | Works with popup? |
|---|---|---|
| `tmux send-keys -t session` | Parent pane | No — bypasses popup |
| `xdotool key --window $WIN` | XSendEvent | No — rejected by Qt/GTK |
| `xdotool windowactivate --sync $WIN` + `xdotool type/key` | XTEST to focused window | **Yes** |

### Key Takeaways

1. **tmux popups are invisible to `tmux send-keys`** — the popup is a separate
   overlay, and `send-keys` always targets the underlying pane.

2. **`xdotool key --window` doesn't work with modern terminals** — it uses
   `XSendEvent` which Konsole (Qt) rejects due to the synthetic event flag.

3. **The correct pattern** is:
   ```bash
   xdotool windowactivate --sync $WINDOW_ID
   xdotool type "your command here"
   xdotool key Return
   ```

4. **`import -window $WIN_ID`** from ImageMagick captures only the specific
   window (not full screen). Without a valid window ID it falls into interactive
   mode (crosshair cursor waiting for click).

5. **Always validate your window ID** before passing it to `import`:
   ```bash
   WIN_ID=$(wmctrl -l | grep "your-session" | awk '{print $1}' | tail -1)
   if [ -z "$WIN_ID" ]; then echo "Window not found!"; exit 1; fi
   ```

## Cleanup

```bash
# Kill the tmux session
tmux kill-session -t popup-exp

# Close the Konsole window
wmctrl -ic "$WIN_ID"
```
