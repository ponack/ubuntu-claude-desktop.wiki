# CI/CD

The project uses GitHub Actions for automated builds and releases.

## Workflows

### `build.yml` — Beta Builds

**Triggers:** Push to any non-main branch, or manual dispatch

Builds the application and uploads `.deb` and `.rpm` as workflow artifacts. These are accessible from the Actions tab for 14 days.

**Use case:** Test feature branches as fully built installers before merging.

**How to get a beta build:**
1. Push your branch to GitHub
2. Go to **Actions** tab
3. Find the build run for your branch
4. Scroll to **Artifacts** at the bottom
5. Download the `.deb` file
6. Install: `sudo dpkg -i *.deb`

### `release.yml` — Release Builds

**Triggers:** Push a version tag (`v*`)

Builds the application and creates a **draft GitHub release** with the `.deb` and `.rpm` attached. The draft can be reviewed, release notes edited, then published.

## Build Environment

Both workflows use:
- `ubuntu-latest` runner
- Node.js 20
- Stable Rust toolchain
- `tauri-apps/tauri-action@v0` for building
- Rust caching via `swatinem/rust-cache`

### System Dependencies

```bash
libwebkit2gtk-4.1-dev
libappindicator3-dev
librsvg2-dev
patchelf
```

## Release Process

The current release process:

1. Develop on a feature branch
2. Bump version in three files:
   - `package.json`
   - `src-tauri/Cargo.toml`
   - `src-tauri/tauri.conf.json`
3. Build locally: `npx tauri build`
4. Create PR, get it merged
5. Tag: `git tag v0.x.x && git push origin v0.x.x`
6. Create release: `gh release create v0.x.x path/to/deb --title "..." --notes "..."`

> **Note:** The `release.yml` workflow can automate steps 5-6 by creating draft releases on tag push. You can either use the workflow or continue creating releases manually.

## Known Issues

- **AppImage builds fail** with `failed to run linuxdeploy` — this is a known issue with the linuxdeploy tool on some systems. `.deb` and `.rpm` build successfully.
