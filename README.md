[English](README.md) · [简体中文](README.zh-CN.md)

# opencode-computer-use-kde

KDE Plasma 6 / Wayland computer-use skill for AI agents (OpenCode, Claude Code, Codex).

An agent skill that lets an LLM agent drive the KDE desktop directly:

- **watch** — take screenshots (`spectacle`), auto-downscale, overlay a logical-coordinate grid, and emit a scale factor to map image pixels back to compositor coordinates
- **find** — enumerate windows (id / class / title / geometry) in one KWin-script DBus call
- **act** — move / click / drag / scroll / type / key via `ydotool` (uinput), with a closed-loop pointer move that compensates KWin's pointer acceleration
- **guard** — refuses to inject input while the screen is locked (checks `org.freedesktop.ScreenSaver`)

Everything speaks **logical pixels** (the kdotool/KWin coordinate space), so screenshots map 1:1 onto input coordinates regardless of scale.

## Layout

```
opencode-computer-use-kde/
├── SKILL.md            # the agent-facing operating manual (drop into a skill dir, name it computer-use)
├── README.md           # this file
├── LICENSE             # MIT
└── scripts/
    ├── cu              # the `cu` CLI (python3, stdlib + Pillow)
    ├── session-env.sh  # session environment discovery for agent shells (no DISPLAY/WAYLAND_DISPLAY)
    └── calib.html      # objective click-coordinate calibration page (for own regression testing)
```

## Install

Requirements (Arch package names; adapt to your distro):

```
kdotool-git   # AUR: yay -S kdotool-git   → /usr/bin/kdotool
ydotool       # ydotool 1.0.4; enable the ydotoold user service
spectacle     # KDE screenshot tool (KWin ScreenShot2 backend)
python-pillow wl-clipboard qdbus6
```

1. Enable the ydotool daemon and make sure your user can use `/dev/uinput` (ACL or `input` group).
2. Copy this repo into your agent's skill directory:

```bash
cp -r opencode-computer-use-kde ~/.config/opencode/skills/computer-use
# or, for Claude Code / Codex:
# cp -r opencode-computer-use-kde ~/.claude/skills/computer-use
```

The skill is loaded from `SKILL.md`; the `cu` script is invoked by the agent from `scripts/cu`.

## Usage

```bash
CU=~/.config/opencode/skills/computer-use/scripts/cu

$CU env                          # self-check: session vars / tools
$CU windows [regex] [--json]     # window table: id / class / geometry / title (* = active)
$CU active                       # active window JSON
$CU focus <regex>                # activate a window (with retry)
$CU pos                          # cursor logical coordinates

$CU shot                         # full-screen screenshot (1600px JPEG) + coord mapping
$CU shot --grid 100              # overlay logical-coordinate grid (recommended)
$CU shot --crop X,Y,W,H --grid 50 # local 1:1 zoom crop
$CU shot --kind window           # active window only (read-only; coordinates unusable)
$CU at <meta.json> <ix> <iy>     # image pixel → logical coordinate
$CU imgclick <meta.json> <ix> <iy> # click at image pixel (auto-mapped)

$CU move X Y                     # closed-loop move (auto-compensates pointer accelerator)
$CU click [X Y] [--button r|m|l] [--repeat 2]
$CU drag X1 Y1 X2 Y2
$CU scroll [N] [--direction up|down] [--horizontal]
$CU type "text"                  # ASCII types keycodes; CJK goes via clipboard + Ctrl+V
$CU key ctrl+shift+t             # combo keys (names in the KEYMAP inside cu)
$CU clip / $CU clip --set "text" # read / write clipboard
$CU kwin '<js>'                  # escape hatch: run a KWin script
```

### Typical agent loop

1. `$CU shot --grid 100` (or `--crop` 1:1 on a known window) — never guess coordinates from a downscaled screenshot.
2. Prefer `$CU windows <regex>` for window geometry as the baseline, then fine-tune with the grid.
3. `$CU focus <regex>` to activate.
4. Verify focus with `$CU active` before typing/clicking.
5. `$CU click / type / key / drag`.
6. Re-screenshot to verify. Prefer objective verification (files, clipboard) when possible.

## Why this design (Wayland reality)

- Wayland has no global input-injection API. KWin exposes window control over D-Bus (`kdotool` / KWin scripts) but **cannot** inject input (`workspace.cursorPos` is read-only; `fakeInput` was removed from the scripting API), so: windows via `kdotool`, input via `ydotool`.
- `ydotool mousemove --absolute` is unusable under multi-monitor + scaling + acceleration (it tends to land at 0,0). `cu move` therefore does a closed loop: move a step, measure the actual displacement, correct the gain factor.
- KWin accelerates relative uinput motion non-linearly, so naive 1:1 relative moves overshoot. The closed loop above fixes that.
- The agent shell usually has no `DISPLAY`/`WAYLAND_DISPLAY`; `session-env.sh` recovers the real session environment from the `plasmashell` process.

## Known issues

1. **Pointer acceleration** is the reason for the closed-loop move; `--absolute` is deliberately avoided.
2. **Eyeball error** is the biggest source of coordinate mistakes (a 100 logical px step looks like ~50 image px in a downscaled screenshot). Always use `--grid` or 1:1 `--crop`.
3. Windows that capture the pointer (games, Looking Glass, remote desktops) warp it internally — moving them or using the keyboard path is more reliable.
4. `spectacle -r` (interactive region) blocks waiting for a manual selection. Unattended runs must use `--crop`.
5. `--kind window` screenshots include a shadow margin that is not proportional to the window's logical size, so their coordinates are not usable for clicks.

## Calibration / regression

`scripts/calib.html` is a page that writes every click's `clientX/clientY` into its own window title. Open it (e.g. `chrome --app=file://...`) and use `cu windows calib` to read back what the compositor reports, as an objective check after tool changes:

```bash
eval "$( ~/.config/opencode/skills/computer-use/scripts/session-env.sh )"   # vendored session-env.sh
setsid google-chrome --user-data-dir=/tmp/cu-prof --app=file://.../calib.html &
$CU windows calib   # shows geometry + the actual click coords from the title
```

## License

MIT. `calib.html` and the scripts are original unless noted. The `wlr-virtual-pointer` protocol file is not used in this KDE version — this edition targets KDE/KWin; a wlroots/Umbriel edition lives separately (absolute virtual-pointer injection via `zwlr_virtual_pointer`).