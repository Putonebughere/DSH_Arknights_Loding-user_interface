目前问题很大，请先不要使用
The current situation is quite serious. Please refrain from using it for now.

# dsh-PRTS

A PRTS-themed boot screen and skin for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness):
black curtain → warm "technical archive" authorization gate → PRTS diamond reveal → main UI,
plus a matching title bar, sidebar, background music, and a "thinking" diamond.

[简体中文](README.md) | English

| Main UI | Title bar menu |
|---|---|
| ![PRTS main UI](docs/screenshots/prts-main.png) | ![Title bar menu](docs/screenshots/prts-menu.png) |

## What this is

A standard DSH bundle: `package.json` declares `dsh.bundle.patch` → `cordis.patch.yml`.
Install it, restart DSH, done. It only changes the look and the boot animation —
**it does not touch models, tools, permissions, or sessions**.

## Features

- **Boot sequence**: full cold-start animation (authorization gate → PRTS video → main UI),
  skippable via `SKIP` or Esc.
- **Wake-up BGM**: loops on the gate screen, stops as soon as you confirm.
- **Main BGM**: loops after boot, volume adjustable and remembered in `localStorage`.
- **Theresia's voice menu**: toggle main BGM, play the Farewell track, adjust volume.
- **Farewell track**: Babel BGM twice plus the letter reverb, then back to main BGM after a minute.
- **Pause on minimize**: audio pauses when the window is hidden, resumes only what was playing.
- **Title bar controls**: five custom controls, the first two keep their native menus.
- **Sidebar skin**: brand sticker plus renamed entries (`衍生新的突触`, `额外支持树`, `记忆大厅`, …).
- **Thinking diamond**: both status lines are replaced with a diamond animation cut from `prts.mp4`.

## Requirements

- DeepSeek Harness **0.2.2** or newer (tested on `0.2.2-rc.5`; works on desktop and web profiles)
- Node.js ≥ 20 (only for `npm test`; the runtime comes from DSH)

## Install

### A. Command line

```powershell
dsh plugin --profile desktop add github:Putonebughere/DSH_Arknights_Loding-user_interface
```

### B. From the DSH UI

**Plugins** → **Add plugin**, paste this repository URL (or a local directory), then restart DSH.

### C. Manual copy (offline)

Copy `lib/` and `package.json` into
`C:\Users\<user>\.dsh\profiles\desktop\node_modules\dsh-PRTS\`, then append to the profile's
`cordis.patch.yml`:

```yaml
- insert:
    - id: dsh-PRTS
      name: dsh-PRTS
```

You do **not** need to copy `dsh-startup.json`: the plugin lays it down as
`~/.dsh/dsh-startup.json` on first load (it never overwrites an existing file).

### ⚠️ Conflicts with `dsh-startup-screen`

This plugin and the upstream `dsh-startup-screen` share the `/dsh-startup/*` routes, the
`#dsh-startup-root` mount point, and the `~/.dsh/dsh-startup.json` config file.
**They cannot run together.** If the profile already has it, disable that row first:

```yaml
- id: dsh-startup-screen
  disabled: true
```

## First run

Browser/Electron autoplay policy requires one user gesture before audio can play:
click **重新唤醒01矩阵** (Reawaken Matrix 01) once.

## Configuration

Edit it in **Settings → PRTS 启动动画**, or edit `~/.dsh/dsh-startup.json` directly and
reload the page.

| Field | Meaning |
|---|---|
| `mode` | `always` on every launch / `session` once per session / `daily` once a day |
| `speed` | Animation speed multiplier (default `1`) |
| `theme` | `light` warm archive board / `dark` |
| `gate` | Show the authorization gate first (`false` jumps straight to the video) |
| `videoFile` | Boot video inside `lib/assets/`, default `prts.mp4` |
| `sharpen` | Video sharpening: `off` / `light` / `heavy` |
| `sound` | UI sound effects (synthesized with WebAudio, no audio files) |
| `glass` | Liquid-glass backdrop (with `glassOpacity`, `glassBlur`, `glassSaturate`) |

Identity name, access level, the five authorization captions, and colors are all editable
from the settings panel; defaults live in `DEFAULTS` in `lib/index.js`.

## Uninstall

```bash
dsh plugin --profile desktop remove dsh-PRTS
```

Manual installs: delete `node_modules\dsh-PRTS`, remove the `id: dsh-PRTS` insert entry from
`cordis.patch.yml`, and delete `~/.dsh/dsh-startup.json` if it did not exist before.
Then fully quit and restart DSH.

## Layout

```
dsh-PRTS/
├─ package.json          # bundle manifest (dsh.bundle.patch / dsh.client)
├─ cordis.patch.yml      # mounts dsh-PRTS and yields the brand slot
├─ dsh-startup.json      # default boot config (copied to ~/.dsh/ on first load)
├─ lib/
│  ├─ index.js           # host: routes, index injection, config read/write
│  ├─ client.js          # client: settings panel, title bar, sidebar, thinking row
│  ├─ splash.js          # boot animation runtime
│  ├─ splash.css
│  └─ assets/            # BGM / video / art (20 files, ~44 MB)
├─ test/smoke.mjs        # smoke test, no DSH required
└─ docs/
```

## Troubleshooting

**No boot screen after installing?**
Check that the profile's `cordis.patch.yml` really contains `id: dsh-PRTS` (manual installs
need it written by hand) and that `dsh-startup-screen` is disabled. Look for a `[dsh-PRTS]`
warning in the host log: if the desktop build serves the frontend over `file://` + IPC, the
host half skips its routes and `client.js` bootstraps the splash itself.

**No music?**
Click **重新唤醒01矩阵** once, then check DevTools console for 404s (is `lib/assets/` complete?).

**Black screen?**
The first frame auto-releases after 9 seconds, so it never locks the window. If it really
stays black, delete `node_modules\dsh-PRTS` and restart to get the stock UI back.

**Config mixed up with `dsh-startup-screen`?**
Both read `~/.dsh/dsh-startup.json`; delete that file when switching back upstream.

## Development

```bash
npm test        # = node test/smoke.mjs, 20 assertions, no DSH needed
```

The smoke test drives the host half with a stub `ctx` / `webServer` and covers routes,
index injection, video `Range` handling, path-traversal rejection, config read/write, and
the first-load config copy.

## Compatibility note

The CSS that hides the "thinking" spinner references DSH's hashed build classes
(`.V4vHZW_runningIcon`, …). A DSH upgrade may invalidate those selectors — nothing breaks,
but the spinner or ellipsis may reappear; adjust `THINKING_STYLE` in `lib/client.js`.

## Assets and license

- Code: [MIT](LICENSE)
- Audio, video, and image assets belong to their original authors / Hypergryph and are
  **not** covered by the MIT license — personal study and demo use only.
- The boot sequence derives from the upstream [`dsh-startup-screen`](https://github.com/6shenhonghong9/dsh-startup-screen). Thanks to its author.
