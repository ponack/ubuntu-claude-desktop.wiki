# Architecture

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | [Tauri v2](https://tauri.app/) |
| Frontend | [Svelte 5](https://svelte.dev/) (runes mode) |
| Backend | Rust |
| Database | SQLite (via rusqlite) |
| HTTP | reqwest with streaming |
| Styling | CSS custom properties with theme support |

## Project Structure

```
ubuntu-claude-desktop/
├── src/                          # Frontend (Svelte)
│   ├── main.js                   # Entry point, routes to App or QuickAsk
│   ├── App.svelte                # Main app shell, routing, global shortcuts
│   └── lib/
│       ├── Chat.svelte           # Chat interface, message sending, streaming
│       ├── MessageBubble.svelte  # Individual message rendering (markdown, code, LaTeX)
│       ├── Sidebar.svelte        # Conversation list, search, update checker
│       ├── Settings.svelte       # Settings panel, all configuration
│       ├── ArtifactPreview.svelte # Sandboxed HTML/SVG preview
│       └── QuickAsk.svelte       # Quick-ask overlay window
├── src-tauri/                    # Backend (Rust)
│   ├── src/
│   │   ├── main.rs               # Binary entry point
│   │   ├── lib.rs                # Tauri builder, plugins, tray, window management
│   │   ├── api.rs                # Core API: streaming, updates, screenshots, restart
│   │   ├── db.rs                 # SQLite database, all settings and data access
│   │   ├── providers.rs          # Provider abstraction (Anthropic, OpenAI, Ollama)
│   │   ├── mcp.rs                # MCP (Model Context Protocol) client
│   │   └── dbus_service.rs       # DBus interface for external scripting
│   ├── Cargo.toml                # Rust dependencies
│   ├── tauri.conf.json           # Tauri configuration
│   └── capabilities/
│       └── default.json          # Permission capabilities
└── .github/workflows/
    ├── build.yml                 # CI: beta builds on branches
    └── release.yml               # CD: release builds on tags
```

## How Streaming Works

1. **Frontend** calls `invoke("send_message", { conversationId, content, attachments })`
2. **Rust** (`api.rs`) builds the API request with message history and system prompt
3. **Provider** (`providers.rs`) resolves the correct API endpoint and headers
4. **Streaming** — Rust reads the SSE stream chunk by chunk:
   - Each chunk is parsed for content deltas
   - `app.emit("stream-event", { event: "delta", content, message_id })` sends to frontend
   - Frontend's `listen("stream-event")` updates the message content in real-time
5. **Completion** — `"done"` event signals the stream is finished
6. **Error handling** — partial content is preserved if the stream fails mid-response

## Provider Architecture

The `providers.rs` module abstracts differences between providers:

```
ResolvedProvider {
    provider_type: ProviderType,  // Anthropic, OpenAI, Ollama
    api_key: String,
    model: String,
    base_url: String,
}
```

- **Anthropic**: Uses the Messages API with `x-api-key` header
- **OpenAI/Compatible**: Uses the Chat Completions API with `Bearer` auth
- **Ollama**: Uses the OpenAI-compatible endpoint (no auth)

Each provider has its own SSE parsing logic since response formats differ.

## Database Schema

SQLite database at `~/.local/share/com.ubuntu-claude-desktop.app/ucd.db`:

- **conversations** — id, title, created_at, updated_at
- **messages** — id, conversation_id, role, content, created_at
- **settings** — key-value store for all app configuration
- **projects** — id, name, context
- **conversation_projects** — conversation_id, project_id mapping
- **prompts** — id, name, content
- **mcp_servers** — JSON blob in settings

## Window Management

- **Main window** — hide-to-tray on close (via `on_window_event` intercepting `CloseRequested`)
- **Quick-ask window** — created dynamically via `WebviewWindowBuilder`, closes normally
- **System tray** — left-click shows window, right-click menu with Show/Quit

## Security Considerations

- API keys are stored in the local SQLite database (not encrypted — relies on OS file permissions)
- Custom commands execute arbitrary shell scripts (user-configured)
- CSP is currently null (permissive) for WebKit compatibility
- Temp files use random/PID-based names with restrictive permissions
- Environment variables are passed via process env, not shell-inlined
- Deep link input is capped at 10,000 characters
