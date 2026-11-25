# Using NEXUS

<p align="center"><img src="https://raw.githubusercontent.com/gabterm/nexus/main/docs/screenshots/nexus-tron.png" width="100%" alt="NEXUS with the Tron theme"></p>

## Opening

When NEXUS starts, the screen switches on like a CRT, the icon draws itself, the name decodes and the boot log
fills the bar (about 3 seconds). **Any key or click skips it**, and that key is not sent to the shell. Your shell
starts behind the opening, so it is ready when the panels appear. With *reduce motion* enabled in your system, the
logo shows still for half a second instead.

Running `nexus` while it is already open brings the existing window to the front.

## Panels

**System (left)**

| Block | Shows | Colors |
|---|---|---|
| Clock | Time, date, uptime, power (battery % or "Tomada" on AC) | |
| CPU | Current load, frequency, temperature, 60 s chart, one bar per core, averages for 1, 5 and 15 min | Load: yellow ≥ 70%, red ≥ 90%. Temp: yellow ≥ 70 °C, red ≥ 85 °C. Core bar red ≥ 90% |
| Memory | Usage %, dot grid, used, available, total, swap | Yellow ≥ 75%, red ≥ 90% |
| Storage | Each real disk (used/total), GPU model and VRAM | Disk: yellow ≥ 80%, red ≥ 95% |

The 1/5/15 min averages show `~` until that much time has passed. Hover them to see the Linux load average.

**Network (right)**

| Block | Shows |
|---|---|
| Network status | Connection (Ethernet speed or Wi-Fi name), interface, full IPv4 and IPv6, gateway, DNS, latency and packet loss to the gateway (loss: yellow ≥ 1%, red ≥ 10%) |
| Top processes | The 6 processes using the most CPU and the task count |
| Global view | Decorative globe (hidden on screens shorter than ~940 px) |
| Network traffic | Download/upload now and peaks, 90 s chart, totals since boot |

**Alerts:** when CPU reaches 90%, temperature 85 °C or memory 90%, the panel turns red, a warning sound plays and a
toast appears (at most once a minute per type). A toast also appears when the network drops or comes back.

## Files

The files panel follows the shell's current folder (it notices every `cd`). Click a folder to enter it; click a
file to paste its quoted name into the prompt. Hidden files are not listed, and very large folders show the first
80 items.

## Bottom buttons

| Button | Action |
|---|---|
| **Som** | Turns UI sounds on or off (remembered) |
| **Web** | Shows or hides the mini browser |
| **Tema** | Cycles Tron → Cyberpunk → Âmbar (remembered) |

## Mini browser

Opens as a floating window you can drag by its bar and resize from the corner. Type an address or a search (DuckDuckGo).
It only opens http/https pages, runs sandboxed without access to the app, keeps cookies only in memory, and denies
permissions (camera, microphone, location, notifications) and downloads. **Web** hides it and keeps the page; **✕**
closes the page.

## Keyboard

The on-screen keyboard (Brazilian ABNT2) lights up as you type on your physical keyboard and also types when clicked.

## Shortcuts

| Key | Action |
|---|---|
| `F11` | Fullscreen |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copy / paste |
| `Ctrl+Shift+F12` | DevTools |
| `exit` or `Alt+F4` | Quit |
