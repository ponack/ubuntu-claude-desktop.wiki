# Installation

## Install from .deb (Recommended)

Download the latest `.deb` from the [Releases page](https://github.com/ponack/ubuntu-claude-desktop/releases).

```bash
sudo dpkg -i "Ubuntu Claude Desktop_x.x.x_amd64.deb"
```

The app will appear in your application menu as "Ubuntu Claude Desktop".

## Build from Source

### Prerequisites

```bash
# System dependencies
sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf

# Node.js 20+
# Install via nvm, fnm, or your preferred method

# Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Build

```bash
git clone https://github.com/ponack/ubuntu-claude-desktop.git
cd ubuntu-claude-desktop
npm install
npx tauri build
```

The `.deb` will be at `src-tauri/target/release/bundle/deb/`.

## Updating

The app checks for updates automatically (default: once per day). When an update is available:

1. A notification appears in the sidebar
2. Click to see release notes and version comparison
3. Click **Download & Install** — downloads the .deb with a progress bar
4. Elevated installation via `pkexec dpkg -i` (polkit authentication prompt)
5. Click **Restart Now** to relaunch with the new version

### Update Check Intervals

Configure in Settings under "Check for Updates":
- Never
- On startup only
- Every 30 minutes
- Every hour
- Once a day (default)

### Skip a Version

If you don't want a specific version, click **Skip this version** in the update dialog. You won't be prompted again until a newer version is released.

## Uninstall

```bash
sudo dpkg -r ubuntu-claude-desktop
```
