
NEXUS is an Electron app with three kinds of processes:

| Process | File | Role |
|---|---|---|
| Main (Node.js) | `src/main.js` | Window, shell via `node-pty`, metrics via `systeminformation`, capture modes |
| Interface (sandboxed) | `src/renderer/*` | Panels, terminal (xterm.js), keyboard, sounds, animations |
| Mini browser view | `src/web.js` | Isolated `WebContentsView` for web pages |
| Music view | `src/music.js` | YouTube Music in an isolated `WebContentsView` with its own saved session |

The interface runs with `sandbox` and `contextIsolation`, without `nodeIntegration`, under a strict CSP. It only
talks to the main process through the bridge in `src/preload.js` (`window.nexus`).

## IPC channels

| Channel | Direction | Purpose |
|---|---|---|
| `pty:spawn`, `pty:write`, `pty:resize` | interface → main | Start the shell, send keystrokes, resize |
| `pty:data` | main → interface | Shell output |
| `sys:static` | interface → main (invoke) | CPU model, cores, distro, kernel, host, GPUs, app version |
| `sys:tick` | main → interface, every 1 s | CPU per core, load, frequency, memory, swap, network rates, battery |
| `sys:slow` | main → interface, every 3 s | Processes, network details, disks, GPU usage |
| `fs:list` | main → interface | Files of the shell's current folder |
| `web:open`, `web:bounds`, `web:nav`, `web:close` | interface → main | Mini browser control |
| `web:state` | main → interface | URL, title, loading, back/forward |
| `music:open`, `music:bounds`, `music:front`, `music:control`, `music:nav`, `music:quit` | interface → main | Music window and player buttons |
| `music:forget` | interface → main (invoke) | Sign out: clears the music session |
| `music:state` | main → interface, every 1 s | Track, artist, album, cover, playing, position |

Every channel validates what it receives in the main process.

## Collection cadence

| Data | Every |
|---|---|
| CPU, memory, network rates, frequency | 1 s |
| Processes | 3 s |
| Temperature, battery, GPU usage | 5 s |
| Ping and packet loss (gateway only) | 10 s |
| Interfaces, gateway, DNS, Wi-Fi | 30 s |
| Disks | 30 s |
| Shell's current folder | 0.8 s |

Nothing is collected while the window is minimized. The globe draws in batches at 20 fps (10 fps without focus) and
stops when the window is hidden.

## Capture modes

Used by `npm run screenshots` and `npm run demo`. They render off-screen at a fixed size, with fake data and a
temporary profile, so nothing personal ends up in an image.

| Variable | Meaning |
|---|---|
| `NEXUS_DEMO=1` | Fake user, host, network, processes, memory and temperature |
| `NEXUS_DEMO_HOME` | Folder used as the fake home |
| `NEXUS_THEME` | `tron`, `cyberpunk` or `ambar` |
| `NEXUS_SNAPSHOT=file.png` | Take one screenshot and quit |
| `NEXUS_SNAPSHOT_DELAY`, `NEXUS_SNAPSHOT_JS` | Wait before capturing; script to run first |
| `NEXUS_SNAPSHOT_SCALE`, `NEXUS_SNAPSHOT_SIZE` | Pixel scale (default 2) and layout size (default `1600x900`) |
| `NEXUS_RECORD=dir` | Record JPEG frames instead (`NEXUS_RECORD_FPS`, `NEXUS_RECORD_SECONDS`) |

## Project layout

```
src/
├── main.js          window, shell, metrics, capture modes
├── web.js           mini browser view
├── music.js         YouTube Music view
├── preload.js       IPC bridge (window.nexus)
└── renderer/
    ├── index.html   layout
    ├── style.css    design tokens, themes, HUD grid
    ├── app.js       terminal, panels, alerts, toasts, opening
    ├── graphs.js    canvas charts
    ├── globe.js     wireframe globe
    ├── keyboard.js  on-screen ABNT2 keyboard
    ├── sound.js     synthesized UI sounds
    ├── floatwin.js  floating window frame
    ├── web.js       mini browser window
    └── music.js     music window and mini player
scripts/
├── screenshots.sh   README screenshots (+ details.py for close-ups)
├── demo.sh          animated demo and opening
├── demo-home.sh     fake home folder for both
└── apparmor-dev.sh  sandbox profile for source builds on Ubuntu 24.04+
```
