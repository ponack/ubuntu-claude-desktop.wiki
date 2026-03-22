# Configuration

All settings are managed through the in-app Settings panel (`Ctrl+,`).

## Provider Settings

### Anthropic
- **API Key** — your Anthropic API key (starts with `sk-ant-`)
- **Model** — Claude Opus 4.6, Sonnet 4.6, or Haiku 4.5

### OpenAI
- **API Key** — your OpenAI API key
- **Base URL** — defaults to `https://api.openai.com`, change for compatible APIs
- **Model** — GPT-4o, GPT-4o Mini, o1, o3-mini

### Ollama
- **Base URL** — defaults to `http://localhost:11434`
- Models are fetched automatically from the running Ollama instance

## System Prompt

A custom system prompt prepended to all conversations. Useful for setting personality, output format, or domain-specific instructions.

## Theme

Toggle between **Light** and **Dark** themes.

## Custom CSS

Apply custom CSS to the entire app. Several presets are available:

| Preset | Description |
|--------|-------------|
| Nord | Cool blue-gray palette |
| Solarized Dark | Warm, low-contrast dark theme |
| Monokai | High-contrast developer theme |
| Dracula | Purple-accented dark theme |

You can also write your own CSS. The app uses CSS custom properties:

```css
:root[data-theme="dark"] {
  --bg-primary: #1a1a2e;
  --bg-secondary: #16213e;
  --text-primary: #e0e0e0;
  --accent: #e94560;
}
```

## Update Interval

How often to check GitHub for new releases:
- Never
- On startup only
- Every 30 minutes
- Every hour
- Once a day (default)

This setting auto-saves when changed (no need to click Save).

## Projects

Projects let you group conversations with shared context.

1. **Create** — give it a name and context text
2. **Assign** — select a project from the chat toolbar dropdown
3. **Context** — automatically included in every message to that conversation

## MCP Servers

Configure [Model Context Protocol](https://modelcontextprotocol.io/) servers to give Claude access to external tools.

Each server needs:
- **Name** — display name
- **Command** — executable to run (e.g., `npx`, `python`)
- **Args** — command-line arguments (comma-separated)

Example:
```
Name: filesystem
Command: npx
Args: -y, @anthropic-ai/mcp-filesystem, /home/user/projects
```

## Prompt Library

Save reusable prompts:
- **Name** — short label shown in the picker
- **Content** — the full prompt text

Access saved prompts via the bookmark icon in the chat input.

## Custom Commands

Create slash commands that run shell scripts:
- **Name** — the command name (used as `/name` in chat)
- **Command** — shell command to execute
- **Description** — optional description shown in the picker

The command's stdout is sent as context to Claude. Example:

```
Name: sysinfo
Command: uname -a && free -h && df -h /
Description: System information
```

## Data Storage

All data is stored in a SQLite database at:
```
~/.local/share/com.ubuntu-claude-desktop.app/ucd.db
```

This includes conversations, messages, settings, projects, prompts, and custom commands.
