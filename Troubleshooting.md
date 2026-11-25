# Troubleshooting

### `The SUID sandbox helper binary was found, but is not configured correctly`

Ubuntu 24.04+ restricts the user namespaces that Chromium's sandbox needs.

- **Installed from `.deb`:** the package already installs an AppArmor profile. Reinstall it if the error appears.
- **Running from source:** run `sudo bash scripts/apparmor-dev.sh` once. It allows only this project's Electron;
  `sudo bash scripts/apparmor-dev.sh remove` undoes it.
- **AppImage:** prefer the `.deb` on Ubuntu.

Avoid `--no-sandbox`: it removes a real protection, including the mini browser's isolation.

### `AppImages require FUSE to run`

Install FUSE 2 (`sudo apt install libfuse2t64` on Ubuntu) or use the `.deb`.

### `[ node-pty não instalado ]` in the terminal (source builds)

`node-pty` must be compiled for Electron:

```bash
sudo apt install -y build-essential
npm run setup-pty
```

### Prompt icons show as squares

Install a [Nerd Font](https://www.nerdfonts.com/) (`MesloLGS NF` or `JetBrains Mono` Nerd Font) and restart NEXUS.

### Temperature shows `--°C`

NEXUS reads the CPU temperature from the kernel's sensors. Some machines and virtual machines don't expose one;
installing `lm-sensors` and running `sudo sensors-detect` can help.

### GPU shows `uso n/d`

Intel and AMD drivers don't report GPU usage without root. Model and VRAM are still shown; usage and temperature
appear on drivers that expose them (for example NVIDIA).

### Latency or packet loss show `—`

They are measured with 4 pings to your default gateway every 10 seconds. If there is no gateway, or the `ping` command
is missing, they stay empty. NEXUS never pings the internet.

### Everything looks huge and the terminal has few columns

Older builds could inherit a 2× zoom saved in the profile. Current versions always open at 100% and ignore
`Ctrl`+mouse wheel. Update to the latest version.

### Running `nexus` again does nothing

That's expected: NEXUS keeps a single window and brings the existing one to the front. Check other workspaces.

### Still stuck?

Open an [issue](https://github.com/gabterm/nexus/issues) with your distro, how you installed NEXUS and the output of
running it from a terminal (`npm start` or the AppImage/`nexus` command).
