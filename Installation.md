# Installation

## Download (recommended)

Get the latest files from [Releases](https://github.com/gabterm/nexus/releases/latest).

| Package | Best for | Install |
|---|---|---|
| `nexus-*-amd64.deb` | Debian, Ubuntu and derivatives | `sudo apt install ./nexus-*-amd64.deb` |
| `nexus-*-x86_64.AppImage` | Any distro | `chmod +x nexus-*.AppImage && ./nexus-*.AppImage` |

- The `.deb` adds the `nexus` command, a menu entry and the AppArmor profile Chromium's sandbox needs on
  **Ubuntu 24.04+**. Prefer it on Ubuntu.
- The AppImage needs **FUSE 2** (`sudo apt install libfuse2t64` on Ubuntu) and may be blocked by the same AppArmor
  restriction; see [[Troubleshooting]].
- Verify downloads: `sha256sum -c SHA256SUMS`.

For prompt icons, install a [Nerd Font](https://www.nerdfonts.com/). NEXUS looks for `MesloLGS NF`, then
`JetBrains Mono`.

## From source

Requirements: Linux, Node.js 20+ and a C/C++ compiler (for `node-pty`).

```bash
sudo apt install -y build-essential          # Debian/Ubuntu
git clone https://github.com/gabterm/nexus.git && cd nexus
npm install
npm run setup-pty                            # builds node-pty for Electron
npm start
```

On **Ubuntu 24.04+**, allow the sandbox for this project's Electron once (instead of disabling it):

```bash
sudo bash scripts/apparmor-dev.sh            # undo: sudo bash scripts/apparmor-dev.sh remove
```

## Useful commands

| Command | What it does |
|---|---|
| `npm start` | Runs NEXUS |
| `npm run dist` | Builds the AppImage and `.deb` into `dist/` |
| `npm run screenshots` | Regenerates the README screenshots and close-ups (demo mode) |
| `npm run demo` | Records the animated demo and the opening |

## Uninstall

- `.deb`: `sudo apt remove nexus-term`
- AppImage: delete the file.
- Settings (theme, sound): `~/.config/nexus-term` for source builds, `~/.config/NEXUS` for packages.
