# DBus API

Ubuntu Claude Desktop exposes a DBus interface on the session bus for scripting and automation.

## Connection Details

| Property | Value |
|----------|-------|
| Bus | Session |
| Service | `com.ubuntu_claude_desktop.App` |
| Object Path | `/com/ubuntu_claude_desktop/App` |
| Interface | `com.ubuntu_claude_desktop.App` |

## Methods

### Show

Show and focus the main application window.

```bash
dbus-send --session --type=method_call \
  --dest=com.ubuntu_claude_desktop.App \
  /com/ubuntu_claude_desktop/App \
  com.ubuntu_claude_desktop.App.Show
```

### Hide

Hide the main application window (minimizes to tray).

```bash
dbus-send --session --type=method_call \
  --dest=com.ubuntu_claude_desktop.App \
  /com/ubuntu_claude_desktop/App \
  com.ubuntu_claude_desktop.App.Hide
```

### QuickAsk

Toggle the quick-ask floating overlay window.

```bash
dbus-send --session --type=method_call \
  --dest=com.ubuntu_claude_desktop.App \
  /com/ubuntu_claude_desktop/App \
  com.ubuntu_claude_desktop.App.QuickAsk
```

### Ask

Open a new conversation and send a question. The main window is shown and focused.

```bash
dbus-send --session --type=method_call \
  --dest=com.ubuntu_claude_desktop.App \
  /com/ubuntu_claude_desktop/App \
  com.ubuntu_claude_desktop.App.Ask \
  string:"What is the meaning of life?"
```

## Examples

### Shell script: Ask from terminal

```bash
#!/bin/bash
# ask-claude.sh — send a question from the terminal
dbus-send --session --type=method_call \
  --dest=com.ubuntu_claude_desktop.App \
  /com/ubuntu_claude_desktop/App \
  com.ubuntu_claude_desktop.App.Ask \
  string:"$*"
```

Usage: `./ask-claude.sh Explain the Linux boot process`

### Python: Control the app

```python
import subprocess

def claude_ask(question):
    subprocess.run([
        "dbus-send", "--session", "--type=method_call",
        "--dest=com.ubuntu_claude_desktop.App",
        "/com/ubuntu_claude_desktop/App",
        "com.ubuntu_claude_desktop.App.Ask",
        f"string:{question}"
    ])

def claude_show():
    subprocess.run([
        "dbus-send", "--session", "--type=method_call",
        "--dest=com.ubuntu_claude_desktop.App",
        "/com/ubuntu_claude_desktop/App",
        "com.ubuntu_claude_desktop.App.Show"
    ])

claude_ask("What is Rust's ownership model?")
```

### Integration with other tools

```bash
# Pipe clipboard to Claude
xclip -selection clipboard -o | xargs -I {} \
  dbus-send --session --type=method_call \
  --dest=com.ubuntu_claude_desktop.App \
  /com/ubuntu_claude_desktop/App \
  com.ubuntu_claude_desktop.App.Ask \
  string:"Explain this: {}"
```

## Introspection

You can introspect the interface:

```bash
dbus-send --session --print-reply \
  --dest=com.ubuntu_claude_desktop.App \
  /com/ubuntu_claude_desktop/App \
  org.freedesktop.DBus.Introspectable.Introspect
```
