# sbcman/config — Configuration Data Files

This directory contains the JSON data files that drive the 5-layer configuration
system. No Python source lives here — only declarative configuration consumed by
`HardwareDetector` / `ConfigLoader` in [`../hardware/`](../hardware/CLAUDE.md).

## Directory Layout

```
sbcman/config/
├── devices/            # Per-device hardware profiles
│   ├── default.json    # Baseline for every device
│   ├── anbernic.json   # Anbernic RG series (ArkOS / JELOS)
│   ├── miyoo.json      # Miyoo Mini / Mini+ (OnionOS)
│   ├── retroid.json    # Retroid Pocket series (Android)
│   └── desktop.json    # Dev/desktop override
├── os_types/           # Per-OS-distribution settings
│   ├── standard_linux.json
│   ├── arkos.json
│   ├── batocera.json
│   ├── jelos.json
│   └── android.json
└── input_mappings/     # Logical action → physical button lists
    ├── default.json    # Works with keyboard + any generic gamepad
    ├── anbernic.json
    ├── miyoo.json
    └── retroid.json
```

## How the Layers Are Applied

`ConfigLoader.load_config(device_type, os_type)` deep-merges in this order
(later layers win):

| Layer | Source file |
|-------|-------------|
| 1 — Base defaults | `devices/default.json` |
| 2 — Device profile | `devices/<device_type>.json` |
| 3 — OS profile | `os_types/<os_type>.json` |
| 4 — Probed hardware | Runtime data from `HardwareProber` |
| 5 — User overrides | `<data_dir>/config.json` (runtime, via `ConfigManager`) |

Deep merge rule: dictionaries are merged recursively; scalar values and lists
are replaced entirely by the later layer.

---

## Device Config Files (`devices/`)

### `default.json` — Baseline for all devices

```json
{
  "device_type": "default",
  "display":     { "resolution": "auto", "fullscreen": false,
                   "fps_target": 60, "hide_cursor": false },
  "input":       { "joystick_enabled": true, "keyboard_enabled": true },
  "paths":       { "games": "~/games",
                   "data":  "~/.local/share/sbc-man",
                   "config":"~/.config/sbc-man" },
  "performance": { "vsync": true, "hardware_acceleration": true },
  "update":      { "repository_url": "https://github.com/hblok/sbc-man" },
  "games":       { "game_list_url": "https://hblok.github.io/max_blok_games/games.json" }
}
```

### Device Profile Summary

| Key | default | anbernic | miyoo | retroid | desktop |
|-----|---------|----------|-------|---------|---------|
| `display.resolution` | `"auto"` | `"auto"` | `[640, 480]` | `"auto"` | `[1900, 1100]` |
| `display.fullscreen` | `false` | `true` | `true` | `true` | *(unset)* |
| `display.hide_cursor` | `false` | `true` | `true` | `true` | *(unset)* |
| `input.keyboard_enabled` | `true` | `false` | `false` | `true` | *(unset)* |
| `performance.hardware_acceleration` | `true` | `true` | `false` | `true` | *(unset)* |
| `paths.games` | `~/games` | `/roms/ports` | `/mnt/SDCARD/games` | `/storage/emulated/0/games` | *(unset)* |
| `paths.data` | `~/.local/share/sbc-man` | `/roms/ports/.sbc-man` | `/mnt/SDCARD/.sbc-man` | `/storage/emulated/0/.sbc-man` | *(unset)* |

**Notes:**
- `desktop.json` only overrides `display.resolution`; all other settings
  inherit from `default.json`.
- `"auto"` resolution means pygame picks the current display mode at runtime.
- Device configs do **not** include an `update.repository_url` or
  `games.game_list_url` override — those always come from `default.json`.

---

## OS Type Config Files (`os_types/`)

Each OS config provides three groups of keys:

| Key group | Purpose |
|-----------|---------|
| `os_type` | Identifier string, matches the detected OS |
| `system`  | `package_manager` (string) and `shell` (path string) |
| `paths`   | OS-specific well-known paths (e.g. `/roms`, `/userdata`) |
| `performance` | Optional `power_management` hint (`"performance"` \| `"balanced"`) |

### OS Profile Summary

| File | `system.package_manager` | `system.shell` | Extra paths | `performance.power_management` |
|------|--------------------------|----------------|-------------|-------------------------------|
| `standard_linux.json` | `apt` | `/bin/bash` | `temp: /tmp` | *(unset)* |
| `arkos.json` | `pacman` | `/bin/bash` | `temp`, `roms: /roms` | `performance` |
| `batocera.json` | `batocera-config` | `/bin/bash` | `temp`, `userdata: /userdata` | `performance` |
| `jelos.json` | `opkg` | `/bin/bash` | `temp`, `storage: /storage` | `performance` |
| `android.json` | `pm` | `/system/bin/sh` | `temp: /data/local/tmp` | `balanced` |

---

## Input Mapping Files (`input_mappings/`)

Each file maps a **logical action** (string key) to a **list of physical button
names** (any button in the list triggers the action). The `InputHandler` iterates
the list in order and fires on first match.

### Logical Actions

| Action | Default keys | Description |
|--------|-------------|-------------|
| `confirm` | `BUTTON_A`, `BUTTON_SOUTH`, `RETURN` | Select / OK |
| `cancel` | `BUTTON_B`, `BUTTON_EAST`, `ESCAPE` | Back / Cancel |
| `menu` | `BUTTON_START`, `ESCAPE` | Open main menu |
| `up` | `DPAD_UP`, `UP` | Navigate up |
| `down` | `DPAD_DOWN`, `DOWN` | Navigate down |
| `left` | `DPAD_LEFT`, `LEFT` | Navigate left |
| `right` | `DPAD_RIGHT`, `RIGHT` | Navigate right |
| `page_up` | `BUTTON_L1`, `BUTTON_LB`, `PAGEUP` | Scroll up one page |
| `page_down` | `BUTTON_R1`, `BUTTON_RB`, `PAGEDOWN` | Scroll down one page |
| `select` | `BUTTON_SELECT`, `BUTTON_BACK`, `SPACE` | Secondary action |

### Device-specific overrides

Device configs strip keyboard fallbacks (`RETURN`, `ESCAPE`, `UP`, `DOWN`, …)
that are present in `default.json`, keeping only physical gamepad buttons.
`miyoo.json` is the most minimal — only a single button per action, matching
the Miyoo Mini's limited button set.

### Per-game overrides

A game's `custom_input_mappings` field (stored in the `Game` proto) is the
5th and highest-priority layer, applied at launch time by `InputHandler`. It
follows the same format as these JSON files.

---

## Adding a New Device

1. Create `devices/<new_device>.json` with any keys that differ from
   `default.json`. You only need to include keys you want to override.
2. Add a corresponding `input_mappings/<new_device>.json` if the button layout
   differs.
3. If the device runs a new OS distribution, add
   `os_types/<new_os>.json` too.
4. Register the device name in `HardwareDetector.detect_device()` — add the
   detection heuristic (model string, env var, etc.) that returns the new
   device type string.
5. Run `bazel test //...` to verify nothing is broken.

### Minimal new device example

```json
// devices/my_device.json
{
  "device_type": "my_device",
  "display": {
    "resolution": [480, 320],
    "fullscreen": true,
    "hide_cursor": true
  },
  "input": {
    "keyboard_enabled": false
  },
  "paths": {
    "games": "/mnt/games",
    "data":  "/mnt/.sbc-man"
  }
}
```

```json
// input_mappings/my_device.json
{
  "confirm":    ["BUTTON_A"],
  "cancel":     ["BUTTON_B"],
  "menu":       ["BUTTON_START"],
  "up":         ["DPAD_UP"],
  "down":       ["DPAD_DOWN"],
  "left":       ["DPAD_LEFT"],
  "right":      ["DPAD_RIGHT"],
  "page_up":    ["BUTTON_L1"],
  "page_down":  ["BUTTON_R1"],
  "select":     ["BUTTON_SELECT"]
}
```

## Adding a New Config Key

1. Add the key with its default value to `devices/default.json`.
2. Override in specific device/OS files as needed.
3. Read it via `ConfigManager.get("section.key")` in the Python code — the
   dot-notation traversal is handled automatically.
4. If the key should be user-editable at runtime, it will be saved to
   `<data_dir>/config.json` by `ConfigManager.save()`.

## Cross-references

- How the files are loaded: [`../hardware/CLAUDE.md`](../hardware/CLAUDE.md)
- How the merged config is accessed at runtime: [`../services/CLAUDE.md`](../services/CLAUDE.md) — `ConfigManager`
- Path values from config: [`../path/CLAUDE.md`](../path/CLAUDE.md)