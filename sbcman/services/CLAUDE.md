# sbcman/services — Service Layer

This package contains all shared services used by states and other components.
Services are instantiated by `Application._initialize_components()` or by states
directly, and are accessed through `StateManager` attributes inherited by `BaseState`.

## Files

| File | Class | Purpose |
|------|-------|---------|
| `config_manager.py` | `ConfigManager` | Runtime config with dot-notation get/set and persistence |
| `game_library.py` | `GameLibrary` | Game catalogue: local DB + remote fetch, CRUD, status |
| `game_list_entry.py` | `GameListEntry`, `GameStatus` | Enhanced game display data (status, icon, version) |
| `game_utils.py` | — | `game_to_dict` / `game_from_dict` for JSON serialisation |
| `download_manager.py` | `DownloadManager`, `DownloadObserver` | Threaded download + install with observer callbacks |
| `install_game.py` | `GameInstaller` | Post-download installation (wheel or archive) |
| `archive_extractor.py` | `ArchiveExtractor` | Secure zip/tar extraction |
| `wheel_installer.py` | `WheelInstaller` | Installs `.whl` files via pip subprocess |
| `network.py` | `NetworkService` | HTTP client (download, check, GET, POST) |
| `input_handler.py` | `InputHandler` | Layered input mapping; action-based event checking |
| `process_launcher.py` | `ProcessLauncher` | Launches games as subprocess or multiprocessing.Process |
| `game_launcher.py` | `GameManager` | Prototype launcher (not yet integrated) |
| `portmaster.py` | `PortMaster` | Finds PortMaster install dirs on the device |
| `updater.py` | `UpdaterService`, `UpdateObserver` | Self-update: version check, download, install |
| `file_ops.py` | — | File system utility helpers |

---

## ConfigManager

Wraps `hw_config` (the hardware/startup config dict) with a **runtime overlay layer**.

```python
config.get("display.resolution")      # dot-notation; checks runtime_config first, then hw_config
config.get("games.game_list_url")
config.set("install.portmaster_base_dir", "/roms/ports")
config.save()                          # writes runtime_config to data/config.json
```

- `get(key, default)` — checks `runtime_config` first, falls back to `hw_config`.
  Returns `default` if not found in either.
- `set(key, value)` — sets in `runtime_config` only (never mutates `hw_config`).
- `save()` / `_load_runtime_config()` — persists/loads `data/config.json`.
- `get_all()` — returns a deep-merged snapshot of both layers.

**All code must use `config.get()` — never access `hw_config` dict directly.**

### Important Config Keys

| Key | Default | Purpose |
|-----|---------|---------|
| `display.resolution` | `"auto"` | Screen resolution (or `[w, h]`) |
| `display.fullscreen` | `false` | Fullscreen mode |
| `display.fps_target` | `60` | Target frame rate |
| `display.hide_cursor` | `false` | Hide mouse cursor |
| `games.game_list_url` | GitHub Pages URL | Remote game catalogue JSON |
| `update.repository_url` | GitHub repo URL | Used by `UpdaterService` |
| `install.install_as_pip` | `false` | Install games as pip wheel vs. zip extract |
| `install.add_portmaster_entry` | `false` | Install into PortMaster directory |
| `install.portmaster_base_dir` | — | Path to PortMaster ports directory |
| `install.portmaster_image_dir` | — | Path to PortMaster images directory |

---

## GameLibrary

Manages the local game database and the remote game catalogue.

```python
library.load_games(path)           # loads local_games.json → list[game_pb2.Game]
library.save_games()               # writes local_games.json
library.add_game(game)             # adds to local_games; deduplicates by ID
library.remove_game(game_id)       # removes by ID
library.get_game(game_id)          # lookup by ID
library.get_installed_games()      # filter: game.installed == True
library.get_available_games()      # fetches remote catalogue JSON; falls back to local
library.get_enhanced_game_list()   # cross-references remote + local → list[GameListEntry]
library.get_game_status(game)      # → GameStatus enum
library.get_game_icon_path(game)   # → local icon Path or None
library.get_game_icon_url(game)    # → icon download URL or None
```

`get_available_games()` fetches the remote JSON from `games.game_list_url` on every
call. It uses `NetworkService.check_url()` first and falls back to local non-installed
games if the network is unavailable.

> **TODO in codebase:** `save_games()` uses the custom `game_to_dict` helpers rather
> than protobuf JSON serialisation. This is a known inconsistency.

### GameListEntry / GameStatus

`get_enhanced_game_list()` returns `list[GameListEntry]` — each entry wraps a
`game_pb2.Game` with:
- `status: GameStatus` — `NOT_INSTALLED`, `INSTALLED`, or `UPDATE_AVAILABLE`
- `icon_path: Path | None` — local cached icon
- `icon_url: str | None` — remote icon URL
- `local_version: str | None` — installed version string
- Computed properties: `display_name`, `is_installed`, `has_update`

---

## Download & Install Flow

```
DownloadManager.download_game(game, observer)
  └─ [daemon thread] _download_thread(game, observer)
        ├─ _download_file()           progress: 0–60%
        │    └─ NetworkService.download_file(url, dest, callback)
        ├─ _install_game()            progress: 60–100%
        │    └─ GameInstaller.install_game(archive, game, callback)
        │         ├─ if .whl + install_as_pip → WheelInstaller.install_wheel()
        │         └─ else → ArchiveExtractor.extract(archive, install_dir)
        │                    └─ _copy_post_install_files() (script + icon)
        └─ game.installed = True; game_library.save_games()
```

### DownloadObserver Interface

States that initiate downloads should implement `DownloadObserver`:

```python
class DownloadObserver:
    def on_progress(self, downloaded: int, total: int) -> None: ...
    def on_complete(self, success: bool, message: str) -> None: ...
    def on_error(self, error_message: str) -> None: ...
```

`DownloadState` implements this interface directly (multiple inheritance with `BaseState`).

### ArchiveExtractor

Secure extraction with configurable limits:
- `max_file_size`: 100 MB per file (default)
- `max_total_size`: 1 GB total (default)
- `max_compression_ratio`: 100× (default, guards against zip bombs)

Supports `.zip` and `.tar.*` formats.

### Post-Install Files

After extraction, `GameInstaller._copy_post_install_files()` copies:
- `game.startScript` → PortMaster base directory (so PortMaster can launch it)
- `game.icon` → PortMaster image directory (for artwork display)

---

## NetworkService

Thin wrapper around a persistent `requests.Session`.

```python
net = NetworkService(timeout=30, max_retries=3)
net.download_file(url, dest_path, progress_callback)  # streams; returns bool
net.check_url(url)                                     # HEAD request; returns bool
net.get_file_size(url)                                 # HEAD; returns int | None
net.get(url, **kwargs)                                 # GET; returns Response | None
net.post(url, **kwargs)                                # POST; returns Response | None
```

User-Agent is set to `"SBC-Man Game Launcher/1.0"`.

---

## InputHandler

Action-based input abstraction. States never check raw key codes.

```python
handler.is_action_pressed("confirm", events)  # → bool
handler.is_action_pressed("up", events)
handler.set_game_context("game_id")           # loads per-game input overrides
handler.clear_game_context()                  # returns to launcher mappings
handler.save_mapping("confirm", ["BUTTON_A", "RETURN"], scope="device")
handler.get_current_mappings()                # → dict copy
```

### Mapping Hierarchy (loaded at init and on `set_game_context`)

1. `config/input_mappings/default.json`
2. `config/input_mappings/{device_type}.json`
3. `data/input_overrides/device.json`
4. `data/input_overrides/games/{game_id}.json` (only when game context is set)

### Available Actions

`confirm`, `cancel`, `menu`, `up`, `down`, `left`, `right`, `page_up`, `page_down`, `select`

### Button Name Mapping

Physical joystick button indices are mapped to semantic names:

| Index | Names |
|-------|-------|
| 0 | `BUTTON_A`, `BUTTON_SOUTH` |
| 1 | `BUTTON_B`, `BUTTON_EAST` |
| 2 | `BUTTON_X`, `BUTTON_WEST` |
| 3 | `BUTTON_Y`, `BUTTON_NORTH` |
| 4 | `BUTTON_L1`, `BUTTON_LB` |
| 5 | `BUTTON_R1`, `BUTTON_RB` |
| 6 | `BUTTON_SELECT`, `BUTTON_BACK` |
| 7 | `BUTTON_START` |
| 8, 13 | `BUTTON_MENU` (also used as exit) |

D-pad events (`JOYHATMOTION`) map to `DPAD_UP`, `DPAD_DOWN`, `DPAD_LEFT`, `DPAD_RIGHT`.

---

## ProcessLauncher

Launches installed games. Two modes:

**`launch_game(game)`** — uses `multiprocessing.Process`: imports the game module
(`maxbloks.fish`, etc.) directly into a child process and calls `game.start()`.
This is the current primary launch path.

**`launch_game_subprocess(game)`** — uses `subprocess.Popen`: runs
`python3 entry_point.py` in the game's install directory. Useful for games that
need process isolation.

Both modes block until the game exits. `ProcessLauncher` sets `DEVICE_TYPE`,
`OS_TYPE`, `GAME_RESOLUTION`, and `GAME_FPS` environment variables in the child
process.

> **TODO:** Pre/post launch commands (`_run_pre_commands`, `_run_post_commands`) are
> currently stubs — `game.custom_input_mappings` iteration is not yet implemented.

---

## PortMaster

`PortMaster(device_paths).find_ports_dir()` scans mounted filesystems for a directory
matching `{mount}/{roms}/{ports}` (case-insensitive variants). Skips empty directories
and the `/roms/ports` path specifically (reserved). Returns the best candidate or a
fallback.

`find_game_image_dir(port_base)` looks for `Imgs/` relative to the ports directory
(handles different device layouts, e.g. Trimui Smart Pro).

---

## UpdaterService

Self-update flow mirrors `DownloadManager`:

```
UpdaterService.check_for_updates()
  └─ GitHub API: /repos/{owner}/{repo}/releases/latest
       └─ returns (update_available: bool, latest_version: str, download_url: str)

UpdaterService.start_update(download_url, observer)
  └─ [daemon thread] _update_thread()
        ├─ _download_file()    progress: 0–60%
        └─ _install_wheel()    progress: 60–100%
             └─ WheelInstaller.install_wheel()
```

Implements `UpdateObserver` interface (same pattern as `DownloadObserver`).
Thread-safe progress tracking via `threading.Lock`.

---

## Design Notes

- All background operations use **daemon threads** so they exit cleanly when the main
  process ends.
- Services are **not singletons** — each component that needs a service receives it
  via constructor injection or instantiates it directly. `NetworkService` is
  lightweight enough to instantiate per-use.
- **Observer pattern** is used for all async operations (`DownloadObserver`,
  `UpdateObserver`). States implement the observer interface via multiple inheritance
  with `BaseState`.
- `GameLibrary` maintains two references to the same list: `local_games` (canonical)
  and `games` (kept in sync for test compatibility). Always modify through the
  `add_game`/`remove_game`/`update_game` methods.