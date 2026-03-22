# Contributing

## Development Setup

### Prerequisites

- **Node.js 20+** — for the Svelte frontend
- **Rust** — for the Tauri backend
- **System libraries:**

```bash
sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf
```

### Getting Started

```bash
git clone https://github.com/ponack/ubuntu-claude-desktop.git
cd ubuntu-claude-desktop
npm install
npx tauri dev
```

This starts the dev server with hot reload for the frontend and recompiles the Rust backend on changes.

## Project Layout

See [[Architecture]] for the full file structure.

Key directories:
- `src/` — Svelte frontend components
- `src-tauri/src/` — Rust backend
- `src-tauri/capabilities/` — Tauri permission definitions

## Branch Conventions

| Branch | Purpose |
|--------|---------|
| `main` | Stable, release-ready code. Protected — requires PR |
| `feature/*` | New features |
| `release/v*` | Version bumps and releases |
| `fix/*` | Bug fixes |
| `docs/*` | Documentation changes |
| `ci/*` | CI/CD changes |

## Workflow

1. Create a feature branch from `main`
2. Make your changes
3. Push — CI automatically builds a beta .deb (see [[CI CD]])
4. Create a PR with description and test plan
5. Squash and merge into `main`
6. For releases: tag and create a GitHub release

## Version Bumping

Version must be updated in **three files** simultaneously:
- `package.json` (line 4)
- `src-tauri/Cargo.toml` (line 3)
- `src-tauri/tauri.conf.json` (line 4)

The Rust code reads the version from `CARGO_PKG_VERSION` at compile time, so `Cargo.toml` is the source of truth for the running binary.

## Adding a New Tauri Command

1. Write the function in `src-tauri/src/api.rs` (or the appropriate module)
2. Annotate with `#[tauri::command]`
3. Register in `src-tauri/src/lib.rs` in the `invoke_handler` macro
4. Call from frontend: `await invoke("command_name", { args })`

## Adding a New Plugin

1. Install Rust crate: `cargo add tauri-plugin-xxx --manifest-path src-tauri/Cargo.toml`
2. Install JS package: `npm install @tauri-apps/plugin-xxx`
3. Register in `src-tauri/src/lib.rs`: `.plugin(tauri_plugin_xxx::init())`
4. Add permissions in `src-tauri/capabilities/default.json`

## Code Style

- **Svelte:** Svelte 5 runes (`$state`, `$derived`, `$effect`, `$props`, `$bindable`)
- **Rust:** Standard Rust formatting (`cargo fmt`)
- **CSS:** CSS custom properties for theming, scoped component styles

## Testing Locally

```bash
# Dev mode with hot reload
npx tauri dev

# Production build
npx tauri build

# Install the built .deb
sudo dpkg -i "src-tauri/target/release/bundle/deb/Ubuntu Claude Desktop_x.x.x_amd64.deb"
```
