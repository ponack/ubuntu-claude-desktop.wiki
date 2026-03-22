# Features Guide

## Chat

The main chat interface supports streaming responses with full markdown rendering, syntax highlighting, and LaTeX/math support.

- **Streaming responses** — text appears in real-time as Claude generates it
- **Stop generation** — click Stop or let it finish
- **Edit messages** — click the edit button on any user message to modify and resend
- **Regenerate** — regenerate any assistant response
- **Retry on error** — failed messages include a retry button
- **Active model indicator** — shows current model and provider in the toolbar

## Image Attachments

Multiple ways to attach images:

| Method | How |
|--------|-----|
| File picker | Click the paperclip button, select PNG/JPG/GIF/WebP |
| Drag and drop | Drop image files onto the chat input area |
| Clipboard paste | Copy an image, then Ctrl+V in the chat input |
| Screenshot | Click the camera button to capture a screen region |

All images are sent via the vision API as base64-encoded attachments.

## Multi-Provider Support

### Anthropic (Default)
- Models: Claude Opus 4.6, Claude Sonnet 4.6, Claude Haiku 4.5
- Requires API key (sk-ant-...)

### OpenAI
- Models: GPT-4o, GPT-4o Mini, o1, o3-mini
- Supports custom base URL for OpenAI-compatible APIs (e.g., Azure, local proxies)

### Ollama (Local)
- Automatically fetches available models from your Ollama instance
- Configurable base URL (default: http://localhost:11434)
- No API key required

## Conversations

- **Auto-generated titles** — Claude generates a title after the first exchange
- **Search** — Ctrl+K to search conversations by title
- **Rename** — right-click or use the rename option
- **Delete** — remove conversations you no longer need
- **Export** — export as Markdown or JSON from the sidebar

## Projects

Organize conversations into projects with persistent context:

1. Create a project in Settings with a name and context (e.g., project description, coding conventions)
2. Assign conversations to a project from the chat toolbar
3. The project context is automatically included in every message

## Prompt Library

Save frequently used prompts for quick insertion:

1. Add prompts in Settings under "Prompt Library"
2. Click the bookmark icon in the chat input to browse saved prompts
3. Click a prompt to insert it into the input

## Custom Commands (Plugin System)

Create slash commands that execute shell scripts:

1. Add commands in Settings under "Custom Commands"
2. Type `/` in the chat to see available commands
3. Select a command — it runs the shell script and sends the output as context

Example: A `gitlog` command with `git log --oneline -10` shows recent commits.

## Artifacts

HTML and SVG content in assistant responses is detected and can be previewed in a sandboxed iframe. Click the preview button on code blocks containing HTML/SVG.

## MCP (Model Context Protocol)

Configure MCP servers in Settings to give Claude access to external tools:

```json
{
  "name": "filesystem",
  "command": "npx",
  "args": ["-y", "@anthropic-ai/mcp-filesystem", "/home/user/projects"]
}
```

## System Tray

The app minimizes to the system tray instead of quitting:
- Click the tray icon to show/hide the window
- Right-click for Show Window / Quit options
- The app continues running in the background

## Desktop Notifications

When Claude finishes responding and the app window is not focused, a native desktop notification appears so you know the response is ready.

## Quick-Ask Overlay

Press **Super+Shift+Q** to open a small, always-on-top floating window:
- Type a question and press Enter
- Get a streamed markdown response
- Press Escape to dismiss
- Click "New Question" to start over

## Auto-Updates

The app periodically checks GitHub releases for new versions. See [[Installation#Updating]] for details.

## About

Version, OS distribution, architecture, and a link to the GitHub repository are shown at the bottom of Settings.
