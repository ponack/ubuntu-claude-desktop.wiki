# Ubuntu Claude Desktop

A native Linux desktop client for Claude AI, built with Tauri v2 and Svelte 5. Multi-provider support (Anthropic, OpenAI, Ollama), deep desktop integration, and a plugin system.

## Quick Links

- [[Installation]] — Install from .deb, build from source, or update
- [[Features Guide]] — Overview of all features
- [[Keyboard Shortcuts]] — All hotkeys and shortcuts
- [[Configuration]] — Settings, themes, custom commands, MCP servers
- [[DBus API]] — Scripting and automation interface
- [[URI Protocol]] — `claude://` deep linking
- [[Architecture]] — Technical overview, file structure, how it works
- [[CI CD]] — Build pipeline and release process
- [[Contributing]] — Development setup and workflow

## At a Glance

| Feature | Details |
|---------|---------|
| Providers | Anthropic Claude, OpenAI, any OpenAI-compatible API, Ollama (local) |
| Desktop Integration | Global hotkeys, system tray, notifications, screenshots, DBus |
| Plugin System | Custom slash commands that run shell scripts |
| MCP Support | Model Context Protocol for tool use |
| Quick Ask | Floating overlay window for fast questions (Super+Shift+Q) |
| Auto Updates | Checks GitHub releases, downloads and installs .deb with polkit elevation |

## Requirements

- Ubuntu 22.04+ or other Debian-based Linux distribution
- An API key from at least one provider (Anthropic, OpenAI) — or Ollama for local models
