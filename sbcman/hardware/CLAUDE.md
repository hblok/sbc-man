# sbcman/hardware — Hardware Detection & Configuration Loading

This package is responsible for identifying the device and OS at startup, probing
live hardware capabilities, and merging all configuration layers into a single
`hw_config` dict that the rest of the application uses.

## Files

| File | Class | Purpose |
|------|-------|---------|
| `detector.py` | `HardwareDetector` | Detects device type and OS; entry point is `get_config()` |
| `prober.py` | `HardwareProber` | Probes live hardware (display, input, storage, CPU) |
| `config_loader.py` | `ConfigLoader` | Loads and deep-merges the 5-layer JSON config hierarchy |
| `compat_sdl.py` | — | SDL compatibility helpers (currently stubbed) |

---

## Detection Flow

```
HardwareDetector.get_config()
  ├─ detect_device() → "anbernic" | "miyoo" | "retroid" | "desktop"
  ├─ detect_os()     → "arkos" | "jelos" | "batocera" | "android" | "standard_linux"
  ├─ HardwareProber.probe_all() → probed_hardware dict
  ├─ ConfigLoader(device, os, probed_hw, app_paths).load_config()
  ├─ config["detected_device"] = device_type
  ├─ config["detected_os"] = os_type
  └─ expand_paths(config)   ← expands ~ and $ENV_VAR in path strings
```

The resulting `hw_config` dict is passed to every major component at construction
time. It is **not** modified after startup.

---

## Device Detection (`detect_device`)

Checks in order, returns the first match:

1. `DEVICE_TYPE` environment variable (override for development/testing)
2. `/sys/firmware/devicetree/base/model` — ARM device tree (contains "anbernic",
   "miyoo", or "retroid")
3. `/mnt/SDCARD/.system` exists → `"miyoo"`
4. `/system/build.prop` contains "retroid" → `"retroid"`
5. Falls back to `"desktop"`

## OS Detection (`detect_os`)

Checks in order, returns the first match:

1. `OS_TYPE` environment variable (override for development/testing)
2. `/system/build.prop` exists → `"android"`
3. `/etc/os-release` contains "arkos" / "jelos" / "batocera"
4. Falls back to `"standard_linux"`

---

## Configuration Hierarchy (`ConfigLoader.load_config`)

Five layers are deep-merged in order (each overrides the previous):

| Layer | Source |
|-------|--------|
| 1. Default | `sbcman/config/devices/default.json` |
| 2. Device | `sbcman/config/devices/{device_type}.json` |
| 3. OS | `sbcman/config/os_types/{os_type}.json` |
| 4. Probed hardware | Resolution overridden when config says `"auto"` |
| 5. User overrides | `data/user_config.json` (managed by `ConfigManager`) |

**Deep merge rules:**
- Nested dicts are recursively merged.
- Lists are **replaced**, not merged (a device config list fully overrides the default list).
- Missing device or OS config files are silently skipped.
- A missing `default.json` raises `RuntimeError` — it is the mandatory baseline.

---

## Hardware Probing (`HardwareProber`)

All methods are `@staticmethod`. Called once at startup, result stored in
`hw_config["probed_hardware"]`.

| Method | Probes |
|--------|--------|
| `probe_display()` | Current resolution, available modes, HW acceleration, bit depth via `pygame.display.Info()` |
| `probe_input()` | Joystick count and per-joystick info via `pygame.joystick` |
| `probe_storage()` | Disk usage and write permission for common mount paths (`/roms`, `/storage/roms`, `/mnt/sdcard`, `~`, etc.) |
| `probe_cpu()` | Core count and architecture (arm/x86) from `/proc/cpuinfo` |

`probe_all()` initialises `pygame` and `pygame.joystick` before probing — this is the
first pygame initialisation in the startup sequence.

---

## Adding a New Device

1. Create `sbcman/config/devices/{device_name}.json` — override only the keys that
   differ from `default.json`. Typical overrides: `fullscreen`, `hide_cursor`,
   `keyboard_enabled`, `paths`.
2. Create `sbcman/config/input_mappings/{device_name}.json` with button remappings
   (see [`sbcman/config/CLAUDE.md`](../config/CLAUDE.md)).
3. Add detection logic to `HardwareDetector.detect_device()` — check device tree,
   build.prop, or a device-specific mount point.
4. Add a unit test in `tests/unit/test_hardware_detector.py`.

---

## Design Notes

- `HardwareDetector` is instantiated fresh each call (it has no state). Calling
  `get_config()` is the only public API used by `Application`.
- Detection is intentionally file-based (checking `/sys`, `/etc`, mount points) rather
  than using external libraries, keeping dependencies minimal for embedded targets.
- All detection methods have safe fallbacks — they never raise exceptions, always
  returning the `"desktop"` / `"standard_linux"` defaults when detection fails.
- `expand_paths()` processes only the `"paths"` key in the config, expanding `~` and
  `$VARIABLE` references so all downstream code receives absolute path strings.
- `compat_sdl.py` exists as a placeholder for SDL environment setup that may be needed
  on certain embedded targets; `setup_sdl_environment()` is currently commented out
  in `main.py`.