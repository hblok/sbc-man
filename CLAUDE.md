# Project Guidelines

## Python Style
- Prefer custom classes and data structures over dictionaries
- Use `pathlib` instead of `os.path`
- Import modules, not classes (`import module` then `module.Class`, not `from module import Class`)
- Keep methods minimal; factor out logical sections into sub-methods
- Avoid importing inside methods
- Keep classes small, preferably under 400 lines

## Testing
- Use `unittest`
- One `TestCase` class per module
- No docstrings on test methods
- No `main()` or `unittest.main()` in test modules
- Run tests after each significant change: `python -m unittest`
- Maintain >80% code coverage for math and core modules
- Use `setUp()` and `tearDown()` for test fixtures

## Documentation
- Docstrings for complex logic only
- Use single-line docstrings where appropriate
- Avoid verbose docstrings on simple methods
- Avoid docstrings on test methods

---

## Project Overview

**SBC-Man** (Single Board Computer Manager) is a Python-based game manager and launcher designed for handheld SBC (Single Board Computer) gaming consoles such as Anbernic, Miyoo, and Retroid devices. It renders its own UI via **pygame-ce** (pygame Community Edition), meaning it runs fullscreen without a desktop environment — making it suitable for embedded Linux gaming OSes.

The primary purpose is to give users a unified frontend to browse, download, install, and launch games from the **Max Bloks** collection of Pygame-based games. It piggybacks on **PortMaster**'s directory structure for game installation and launching, integrating naturally into the existing ecosystem on these devices.

### Key Features
- **Hardware Auto-Detection**: Identifies the device (Anbernic, Miyoo, Retroid, desktop) and OS (ArkOS, JELOS, Batocera, Android, standard Linux) at startup and automatically loads appropriate configurations.
- **Hierarchical Configuration**: 5-layer config merging (default → device → OS → probed hardware → user overrides), all driven by JSON files — no hardcoded device logic in application code.
- **Game Library Management**: Fetch available games from a remote JSON catalogue, track locally installed games in `local_games.json`, and show install/update status per game.
- **Download & Install System**: Threaded download with observer-based progress callbacks. Supports `.whl` (pip wheel) and `.zip` archive installation. Optionally integrates with PortMaster directory layout.
- **Self-Update**: Can check GitHub releases for newer versions and install updated wheel packages in-place.
- **Layered Input Mapping**: Action-based input abstraction (confirm, cancel, up, down, page_up, etc.) resolved from a 4-layer hierarchy: default → device-specific → user override → per-game override. Works for both keyboards and joysticks/gamepads.
- **State-Machine UI**: Navigation uses a classic game-style state machine pattern (Menu → GameList → Download → Playing, etc.) built on pygame-ce.
- **Cross-Platform**: Targets ARM Linux handhelds (ArkOS, JELOS, Batocera) as primary, with desktop Linux as a development target. A `DEVICE_TYPE` and `OS_TYPE` environment variable override is provided for testing on non-handheld hardware.
- **PortMaster Integration**: Detects PortMaster installation paths and installs/launches games in its expected directory layout.

---

## Architecture & Structure

### High-Level Layer Model

```
┌─────────────────────────────────────────┐
│  Application Layer (main.py, Application)│
├─────────────────────────────────────────┤
│  Core Layer (GameLoop, StateManager)    │
├─────────────────────────────────────────┤
│  State Layer (MenuState, DownloadState, │
│               PlayingState, …)          │
├─────────────────────────────────────────┤
│  Service Layer (Network, InputHandler,  │
│    DownloadManager, GameLibrary, …)     │
├─────────────────────────────────────────┤
│  Hardware Layer (Detector, Prober,      │
│                  ConfigLoader)          │
├─────────────────────────────────────────┤
│  View / Widget Layer (ScrollableList,   │
│    ProgressBar, ScrollableIconList, …)  │
└─────────────────────────────────────────┘
```

Each layer only depends on layers below it. States hold references to services and data through the `StateManager`, never instantiating them directly.

### Startup Sequence

```
main.py
  └─ Application(AppPaths).run()
        ├─ _detect_hardware()   → HardwareDetector → ConfigLoader → hw_config dict
        ├─ _initialize_pygame() → pygame.init(), set display mode
        ├─ _initialize_components()
        │     ├─ ConfigManager(hw_config, app_paths)
        │     ├─ GameLibrary(config, hw_config, app_paths)
        │     ├─ InputHandler(hw_config, app_paths)
        │     └─ StateManager(screen, hw_config, config, game_library, input_handler, app_paths)
        │           └─ change_state("menu")   ← initial state
        └─ GameLoop.run(state_manager, clock, fps)
              └─ while running:
                    events → state_manager.handle_events()
                    dt     → state_manager.update(dt)
                             state_manager.render(screen)
                             pygame.display.flip()
```

### Game Loop (Events → Update → Render)

`GameLoop` runs the canonical pygame loop. It computes `dt` (delta time in seconds) each tick and delegates everything to `StateManager`. `StateManager` forwards all three calls to `current_state`. It also maintains a **state stack** for overlay support (push/pop).

### State Machine

States are pre-instantiated on startup and reused. The full set of state keys is:

| Key                | Class                   | Purpose                                      |
|--------------------|-------------------------|----------------------------------------------|
| `menu`             | `MenuState`             | Main menu (Browse, Download, Update, etc.)   |
| `game_list`        | `GameListState`         | Browse and launch installed games            |
| `download`         | `DownloadState`         | Browse & download/install available games    |
| `settings`         | `SettingsState`         | Application settings                         |
| `playing`          | `PlayingState`          | Launches game as subprocess, waits           |
| `update`           | `UpdateState`           | Self-update check and install                |
| `install_settings` | `InstallSettingsState`  | Configure installation paths/options         |

State transitions use `state_manager.change_state("key")`. Overlays use `push_state` / `pop_state`. Every state implements `on_enter(previous_state)`, `on_exit()`, `update(dt)`, `handle_events(events)`, and `render(surface)`.

### Configuration Hierarchy

Configuration is loaded at startup through 5 merging layers (each overrides the previous):

1. `sbcman/config/devices/default.json` — baseline for all devices
2. `sbcman/config/devices/{device_type}.json` — device overrides (anbernic, miyoo, retroid, desktop)
3. `sbcman/config/os_types/{os_type}.json` — OS overrides (arkos, jelos, batocera, android, standard_linux)
4. Probed hardware (live display resolution if set to `"auto"`)
5. `data/user_config.json` — user runtime overrides (managed by `ConfigManager`)

`ConfigManager.get("display.resolution")` uses dot-notation to traverse the merged config dict. It checks `runtime_config` first, then falls back to `hw_config`.

### Input Mapping Hierarchy

`InputHandler` resolves actions through 4 layers:

1. `sbcman/config/input_mappings/default.json`
2. `sbcman/config/input_mappings/{device_type}.json`
3. `data/input_overrides/device.json` (user device override)
4. `data/input_overrides/games/{game_id}.json` (per-game override, only when game is active)

Actions: `confirm`, `cancel`, `menu`, `up`, `down`, `left`, `right`, `page_up`, `page_down`, `select`. Each maps to a list of key/button identifiers (e.g. `["BUTTON_A", "BUTTON_SOUTH", "RETURN"]`).

States call `input_handler.is_action_pressed("confirm", events)` — never check raw key codes.

### Data Models (Protobuf)

Game metadata is defined in `.proto` files under `sbcman/proto/` and compiled to Python bindings in `internal/proto/compiled/`. The active compiled bindings used at runtime live in the `google/protobuf` directory (vendored).

- `game.proto` → `Game` message: id, name, version, description, author, install_path, entry_point, installed, download_url, custom_input_mappings, custom_resolution, custom_fps, startScript, icon.
- `device_config.proto` → `DeviceConfig` — mirrors the JSON device config structure.
- `input_mappings.proto` → `InputMappings` — mirrors input_mappings JSON structure.
- `os_config.proto` → `OSConfig` — mirrors OS config JSON structure.

At runtime, `game_pb2.Game` objects are used. The `GameLibrary` serialises/deserialises them via custom `game_to_dict` / `game_from_dict` helpers (in `services/game_utils.py`) rather than the protobuf JSON format (see TODO in `game_library.py`).

### Download & Installation Flow

```
DownloadState._start_download(game)
  └─ DownloadManager.download_game(game, observer=self)
       ├─ [thread] NetworkService.download_file(url, dest, progress_callback)
       │    └─ streams to downloads_dir, calls observer.on_progress() per chunk
       └─ [thread] GameInstaller.install_game(archive_path, game, progress_callback)
             ├─ if .whl + install_as_pip → WheelInstaller.install_wheel()
             └─ else → ArchiveExtractor.extract(archive_path, install_dir)
                         └─ _copy_post_install_files() (script + icon to PortMaster dirs)
```

Progress is split 0–60% for download, 60–100% for install.

### PortMaster Integration

`PortMaster` class (in `services/portmaster.py`) scans mounted filesystems (`DevicePaths.get_mounted_filesystems()`) to locate the ports directory (e.g. `/roms/ports`) and image directory for game artwork. Installation places game files into this directory so PortMaster can discover and list them.

---

## Key Files & Their Purposes

### Entry Point & Core

| File | Purpose |
|------|---------|
| `sbcman/main.py` | Zero-logic entry point. Creates `AppPaths` and calls `Application.run()`. |
| `sbcman/core/application.py` | Startup lifecycle orchestrator: hardware detection → pygame init → component init → game loop → shutdown. |
| `sbcman/core/game_loop.py` | The main `while running` loop: tick clock, gather events, call `state_manager.handle_events/update/render`, flip display. |
| `sbcman/core/state_manager.py` | State machine: owns all state instances, handles `change_state/push_state/pop_state`, routes events/update/render to current state. Also renders the `VersionOverlay` on top of all states. |
| `sbcman/version.py` | Single source of truth for `VERSION = "0.0.0"`. Overridden at build time via Bazel `--define=SBCMAN_VERSION=x.y.z`. |

### Hardware Layer

| File | Purpose |
|------|---------|
| `sbcman/hardware/detector.py` | `HardwareDetector.get_config()`: detects device type (reads `/sys/firmware/devicetree/base/model`, `/mnt/SDCARD/.system`, `/system/build.prop`) and OS (reads `/etc/os-release`). Supports `DEVICE_TYPE` / `OS_TYPE` env var overrides. |
| `sbcman/hardware/prober.py` | `HardwareProber` (all static methods): probes live display resolution via pygame, counts joysticks, checks storage mount points, reads `/proc/cpuinfo`. |
| `sbcman/hardware/config_loader.py` | `ConfigLoader.load_config()`: 5-layer deep-merge of JSON config files. Lists are replaced (not merged) during deep merge. |
| `sbcman/hardware/compat_sdl.py` | SDL compatibility helpers (currently stubbed; `setup_sdl_environment` is commented out in main.py). |

### Path Management

| File | Purpose |
|------|---------|
| `sbcman/path/paths.py` | `AppPaths`: central registry of all file/directory paths used by the app. Always constructed with a `base_dir` (source root) and `home_dir`. All other components receive an `AppPaths` instance rather than constructing paths ad hoc. |
| `sbcman/path/device.py` | `DevicePaths.get_mounted_filesystems()`: reads `/proc/mounts` and returns real, writable mount points (excludes sysfs, proc, tmpfs, etc.). Used by `PortMaster`. |

### Services

| File | Purpose |
|------|---------|
| `sbcman/services/config_manager.py` | `ConfigManager`: wraps `hw_config` with a runtime overlay layer. `get(key)` checks `runtime_config` first (dot-notation). `save()` persists runtime changes to `data/config.json`. |
| `sbcman/services/game_library.py` | `GameLibrary`: loads/saves `local_games.json`, fetches the remote game catalogue URL, provides `get_enhanced_game_list()` which cross-references local status with remote availability. |
| `sbcman/services/game_list_entry.py` | `GameListEntry` + `GameStatus` enum: wraps a `Game` protobuf with display metadata (icon path, install status, version comparison). |
| `sbcman/services/download_manager.py` | `DownloadManager` + `DownloadObserver`: threaded download-and-install with observer callbacks (`on_progress`, `on_complete`, `on_error`). |
| `sbcman/services/install_game.py` | `GameInstaller`: orchestrates post-download installation; dispatches to `WheelInstaller` or `ArchiveExtractor`, then copies `startScript` and `icon` to PortMaster directories. |
| `sbcman/services/archive_extractor.py` | `ArchiveExtractor`: secure zip/tar extraction with path-traversal protection, max file size, and compression-ratio limits. |
| `sbcman/services/wheel_installer.py` | `WheelInstaller`: installs `.whl` files via pip subprocess. |
| `sbcman/services/network.py` | `NetworkService`: `requests.Session`-based HTTP client. `download_file()` streams with progress callback. `check_url()` uses HEAD. Hardcodes `User-Agent: SBC-Man Game Launcher/1.0`. |
| `sbcman/services/input_handler.py` | `InputHandler`: loads 4-layer input mappings from JSON. `is_action_pressed(action, events)` checks keyboard keys and joystick buttons/hats. `set_game_context(game_id)` reloads the hierarchy with per-game overrides. |
| `sbcman/services/process_launcher.py` | `ProcessLauncher`: launches games either as `multiprocessing.Process` (importing the game module directly) or as `subprocess.Popen` (running `python3 entry_point.py`). Builds env with `DEVICE_TYPE`, `OS_TYPE`, `GAME_RESOLUTION`, `GAME_FPS`. |
| `sbcman/services/portmaster.py` | `PortMaster`: finds the PortMaster `ports/` and `Imgs/` directories by scanning mounted filesystems. |
| `sbcman/services/updater.py` | `UpdaterService`: checks GitHub Releases API for newer versions, downloads the wheel, and installs it. Uses the same observer pattern as `DownloadManager`. |
| `sbcman/services/game_launcher.py` | Prototype/example code for the multiprocessing game launcher pattern — not yet fully integrated. |
| `sbcman/services/game_utils.py` | `game_to_dict` / `game_from_dict`: helpers for serialising `game_pb2.Game` to/from plain dicts for JSON persistence. |
| `sbcman/services/file_ops.py` | File system utility helpers used by services. |

### States

| File | Purpose |
|------|---------|
| `sbcman/states/base_state.py` | `BaseState` abstract class. Defines lifecycle interface, shared UI color constants, layout constants, and helper render methods (`_render_background`, `_render_title`, `_render_subtitle`, `_render_instructions`, `_render_centered_text`, `_calc_list_width`, etc.). |
| `sbcman/states/menu_state.py` | Main menu with adaptive `ScrollableList`. ESC/exit button posts `pygame.QUIT`. |
| `sbcman/states/game_list_state.py` | Lists installed games; selecting one sets `state_manager.selected_game` and transitions to `playing`. |
| `sbcman/states/download_state.py` | Shows available games with icons and install status via `ScrollableIconList`. Implements `DownloadObserver`. Transitions blocked during active download. |
| `sbcman/states/playing_state.py` | Reads `state_manager.selected_game`, calls `ProcessLauncher.launch_game()`, and blocks until the game process exits. Then transitions to `game_list`. |
| `sbcman/states/settings_state.py` | Displays editable settings options. Calls `config.save()` on exit. |
| `sbcman/states/update_state.py` | Checks for updates via `UpdaterService`. Implements `UpdateObserver`. Shows progress bar during download/install. |
| `sbcman/states/install_settings_state.py` | Configures game installation options (pip vs. archive, PortMaster paths). |

### Views & Widgets

| File | Purpose |
|------|---------|
| `sbcman/views/widgets/scrollable_list.py` | `ScrollableList`: adaptive list widget — hides scroll indicators when all items fit. Truncates text with binary-search ellipsis. |
| `sbcman/views/widgets/scrollable_icon_list.py` | `ScrollableIconList`: extends `ScrollableList` with icon and status-indicator columns. Used in `DownloadState`. |
| `sbcman/views/widgets/progress_bar.py` | `ProgressBar`: renders a labeled progress bar with percentage. Used in `DownloadState` and `UpdateState`. |
| `sbcman/views/widgets/version_overlay.py` | `VersionOverlay`: renders the app version string in a corner on every state. Drawn last by `StateManager.render()`. |
| `sbcman/views/__init__.py` | Re-exports widget classes for convenient access as `widgets.ScrollableList`, etc. |

### Configuration Files

| Path | Purpose |
|------|---------|
| `sbcman/config/devices/default.json` | Base config: display (`resolution: "auto"`, `fullscreen: false`, `fps_target: 60`), input, paths (`~/games`, `~/.local/share/sbc-man`), performance, update repo URL, game list URL. |
| `sbcman/config/devices/anbernic.json` | Anbernic overrides: fullscreen, hide cursor, keyboard disabled, paths under `/roms/ports`. |
| `sbcman/config/devices/miyoo.json` | Miyoo overrides. |
| `sbcman/config/devices/retroid.json` | Retroid overrides. |
| `sbcman/config/devices/desktop.json` | Desktop (development) overrides. |
| `sbcman/config/input_mappings/default.json` | Default mappings: confirm = `[BUTTON_A, BUTTON_SOUTH, RETURN]`, cancel = `[BUTTON_B, BUTTON_EAST, ESCAPE]`, navigation = DPAD + arrow keys, page = L1/R1 + PageUp/Down. |
| `sbcman/config/input_mappings/anbernic.json` | Anbernic-specific button remapping. |
| `sbcman/config/os_types/arkos.json` | ArkOS: package_manager=pacman, paths. |
| `sbcman/config/os_types/batocera.json` | Batocera overrides. |
| `sbcman/config/os_types/jelos.json` | JELOS overrides. |
| `sbcman/config/os_types/android.json` | Android (Retroid) overrides. |

### Build & CI

| File | Purpose |
|------|---------|
| `MODULE.bazel` | Bazel module definition. Python 3.11, `rules_python`, `rules_proto`, `protobuf`. Pip deps from `requirements.txt` and `requirements-dev.txt`. |
| `.bazelrc` | Defines `SBCMAN_VERSION=0.0.0` for both `build` and `test` targets. |
| `tools/version_gen.bzl` | Bazel extension to inject git tag as version at build time. |
| `tools/get_version.sh` | Shell script to extract version from git tags (used in release workflow). |
| `.github/workflows/cicd.yml` | CI: runs `bazel test ... --test_output=all` on every push/PR to `main`. |
| `.github/workflows/release.yml` | Release: triggered on `v*` tags; builds wheel with `bazel build //sbcman:sbcman_wheel` and creates a GitHub Release with the `.whl` as asset. |
| `.github/workflows/security-bandit.yml` | Runs `bandit` Python security linter. Config in `bandit.yaml`. |
| `bandit.yaml` | Bandit security scanner configuration. |

### Data Files (Runtime-generated)

| Path | Purpose |
|------|---------|
| `sbcman/data/games/local_games.json` | Tracks locally installed games (read/written by `GameLibrary`). |
| `data/config.json` (runtime) | User runtime config overrides, written by `ConfigManager.save()`. |
| `data/input_overrides/device.json` (runtime) | User device-level input overrides, written by `InputHandler.save_mapping()`. |
| `data/input_overrides/games/{game_id}.json` (runtime) | Per-game input overrides. |

### Tests

| Path | Purpose |
|------|---------|
| `tests/conftest.py` | Shared fixtures: `mock_hw_config()`, `mock_game_data()`, `TempConfigDir`, `TempDataDir`. Sets `SDL_VIDEODRIVER=dummy` and `SDL_AUDIODRIVER=dummy` for headless testing. Mocks protobuf modules. |
| `tests/unit/` | Unit tests for every module — one `TestCase` per module. |
| `tests/integration/` | Integration tests: `test_startup_flow`, `test_download_install_flow`, `test_game_launch_flow`, `test_state_transition_flow`. |
| `tests/testall.sh` | Shell script to run all tests. |
| `tests/missing.sh` / `tests/missing_tests.py` | Scripts to identify modules lacking test coverage. |

---

## Development Guidelines

### Coding Conventions (Project-Specific)

These extend the base Python Style section above:

- **No raw `dict` for domain objects** — always define a class (`GameListEntry`, `AppPaths`, etc.). `hw_config` is intentionally a plain dict because it is configuration data assembled at runtime, not a domain object.
- **`AppPaths` is the single path authority** — never construct file paths ad hoc in application code. Add a new `@property` to `AppPaths` if a new path is needed.
- **All states inherit `BaseState`** — use the provided `_render_*` and `_calc_*` helpers for consistent UI layout. Do not call `pygame.font.Font()` or `surface.fill()` directly in state code without good reason.
- **Observer pattern for async operations** — `DownloadManager` and `UpdaterService` use the `DownloadObserver`/`UpdateObserver` pattern. States that initiate async operations should implement the relevant observer interface.
- **Threaded services must be daemon threads** — all background threads use `daemon=True` so they exit cleanly when the main process ends.
- **`ConfigManager.get()` for all config reads** — states and services must not access `hw_config` dict directly. Use `self.config.get("display.resolution")`.
- **`InputHandler.is_action_pressed()` for all input** — never check raw `pygame.KEYDOWN` key codes in state code. Use action names only.
- **Adaptive layout in states** — call `_update_scrollable_list_dimensions()` at the start of every `render()` pass so the UI recalculates if the window is resized.
- **Error recovery over crashes** — wrap hardware probing, network calls, and file I/O in try/except. Log the error and return a safe default. Do not let individual failures crash the app.
- **Tests must be headless** — `tests/conftest.py` sets SDL to `dummy` mode. Any new test that touches pygame or file I/O should use the `TempConfigDir` / `TempDataDir` context managers and `mock_hw_config()` from conftest.
- **Protobuf in tests** — the `sbcman.proto.*_pb2` modules are mocked in conftest. If writing tests that need real `game_pb2.Game` objects, create them with `game_pb2.Game()` after removing the mock, or use `MagicMock()` with the required attributes set.

### Patterns Used

- **State Machine** — `StateManager` + `BaseState` subclasses
- **Observer** — `DownloadObserver`, `UpdateObserver`
- **Template Method** — `BaseState` provides the lifecycle template; subclasses fill in abstract methods
- **Strategy** — `GameInstaller` chooses between wheel and archive install strategies based on config
- **Factory / Registry** — `StateManager._initialize_states()` creates and registers all state instances
- **Hierarchical Configuration** — 5-layer deep-merge in `ConfigLoader`

---

## Common Tasks

### Running the Application from Source

```bash
cd sbc-man
export PYTHONPATH=.
python sbcman/main.py
```

To simulate a specific device on desktop:
```bash
DEVICE_TYPE=anbernic OS_TYPE=arkos python sbcman/main.py
```

### Running Tests

```bash
# All tests via Bazel (recommended)
bazel test ...

# Specific suites
bazel test //tests/unit:all
bazel test //tests/integration:all

# All tests via pytest (faster iteration during development)
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest tests/

# With coverage report
coverage run -m pytest tests/
coverage report
coverage html   # generates htmlcov/index.html
```

Tests are also run automatically on every push/PR to `main` via GitHub Actions.

### Building the Wheel Package

```bash
bazel build //sbcman:sbcman_wheel
# Output: bazel-bin/sbcman/sbcman-*.whl
pip install bazel-bin/sbcman/sbcman-*.whl
```

### Creating a Release

Releases are fully automated via the `release.yml` GitHub Actions workflow. Simply push a version tag:

```bash
git tag v1.2.3
git push origin v1.2.3
```

The workflow builds the wheel with the version injected via `--define=SBCMAN_VERSION=1.2.3` and creates a GitHub Release with the `.whl` attached.

### Adding a New Device

1. Create `sbcman/config/devices/{device_name}.json` following the structure of `anbernic.json`.
2. Create `sbcman/config/input_mappings/{device_name}.json` with button remappings.
3. Add detection logic to `HardwareDetector.detect_device()` in `sbcman/hardware/detector.py` (check device tree, build.prop, or mount points).
4. Add a unit test in `tests/unit/test_hardware_detector.py`.

### Adding a New Application State

1. Create `sbcman/states/{name}_state.py` with a class extending `BaseState`.
2. Implement all 5 abstract methods: `on_enter`, `on_exit`, `update`, `handle_events`, `render`.
3. Register the state in `StateManager._initialize_states()` in `sbcman/core/state_manager.py`.
4. Add appropriate `state_manager.change_state("{name}")` calls from other states.
5. Add unit tests in `tests/unit/test_{name}_state.py`.

### Adding a New Input Action

1. Add the action name and default key bindings to `sbcman/config/input_mappings/default.json`.
2. Add device-specific bindings to the relevant `input_mappings/{device}.json` files.
3. Optionally add to the `InputMappings` protobuf message in `sbcman/proto/input_mappings.proto`.
4. Call it as `self.input_handler.is_action_pressed("new_action", events)` in the relevant state.

### Adding a New Configuration Key

1. Add the key and default value to `sbcman/config/devices/default.json`.
2. Add device/OS-specific overrides to the relevant JSON config files as needed.
3. Access it in code via `self.config.get("section.key", default_value)`.
4. If it also needs protobuf representation, add it to the relevant `.proto` file in `sbcman/proto/`.

### Running the Security Scan

```bash
bandit -r sbcman/ -c bandit.yaml
```

---

## Dependencies & Requirements

### Runtime Dependencies (`requirements.txt`)

| Package | Version | Purpose |
|---------|---------|---------|
| `pygame-ce` | >=2.1.0 | Primary rendering engine. **pygame Community Edition** (not the original `pygame`) — actively maintained fork with bug fixes and new features. All display, event, and audio handling goes through this. |
| `requests` | >=2.28.0 | HTTP client for game catalogue fetch, game downloads, update checks. `NetworkService` wraps it with a persistent `Session`. |
| `protobuf` | >=6.33.2 | Google Protocol Buffers Python runtime. Used for typed `Game`, `DeviceConfig`, `InputMappings`, `OSConfig` data structures. |
| `Pillow` | >=9.0.0 | Image processing (loading/resizing game icons for `ScrollableIconList`). |
| `certifi` | 2022.9.24 | CA certificate bundle for HTTPS requests. |
| `charset-normalizer` | 3.0.1 | Character encoding detection (transitive `requests` dependency). |
| `urllib3` | 1.26.12 | HTTP library (transitive `requests` dependency). |

### Development Dependencies (`requirements-dev.txt`)

| Package | Purpose |
|---------|---------|
| `coverage` | Code coverage measurement for `coverage run -m pytest`. |
| `protoc-exe` | Protocol Buffer compiler — used to regenerate `*_pb2.py` files from `.proto` sources. |

### Build Dependencies

| Tool | Purpose |
|------|---------|
| **Bazel** (via `bazelisk`) | Hermetic build system. Manages Python toolchain (3.11), pip dependencies, protobuf compilation, wheel packaging, and test execution. |
| `rules_python` 0.40.0 | Bazel ruleset for Python builds and pip management. |
| `rules_proto` 7.0.2 | Bazel ruleset for protobuf compilation. |
| `protobuf` 29.0 (Bazel) | Protobuf toolchain for Bazel builds. |

### Why pygame-ce (not pygame)?

`pygame-ce` is the community-maintained fork of the original `pygame`. It receives regular bug fixes and performance improvements and is better supported on ARM Linux targets (Anbernic, Miyoo, Retroid). The package name in `requirements.txt` is `pygame-ce` but it is imported as `pygame` — so all code using `import pygame` will use the CE version when installed from the requirements file.

---

## Context for AI Assistants

### Technology Stack Summary

- **Language**: Python 3.11
- **UI**: `pygame-ce` (imported as `pygame`) — fullscreen, no web/TUI/desktop toolkit
- **Build**: Bazel with `rules_python`; use `bazel test ...` and `bazel build` rather than direct `python` or `pytest` commands for authoritative results
- **Data**: Protobuf for typed game/config models; JSON files for human-editable configuration and persistence
- **HTTP**: `requests` library via `NetworkService` wrapper
- **Async**: Python `threading` (not `asyncio`) for downloads and updates — callbacks via observer pattern
- **Testing**: `unittest` (not pytest) — but tests can also be run with `pytest` since they are compatible; `conftest.py` fixtures are plain functions (not pytest fixtures)
- **Target OS**: ARM Linux (ArkOS, JELOS, Batocera); desktop Linux for development

### Critical Design Decisions

1. **Pygame renders everything** — there is no OS-level window, no GTK/Qt, no web view. The UI is drawn pixel-by-pixel by pygame on a single `pygame.Surface`. This is intentional for embedded Linux devices that may have no desktop environment.

2. **Protobuf `Game` objects, not dicts** — `game_pb2.Game` is the canonical game data type. Serialisation to JSON (for `local_games.json`) is done through custom `game_to_dict`/`game_from_dict` helpers in `services/game_utils.py` because the protobuf JSON format is not yet used (there is a TODO comment in `game_library.py`).

3. **`AppPaths` is injected everywhere** — it is the single source of truth for all file paths. Do not use `Path.home()`, `os.getcwd()`, or `__file__`-relative paths in application code outside of `AppPaths` itself and `hardware/config_loader.py` (which uses `src_config_dir`).

4. **States own their UI widgets** — each state creates its own `ScrollableList` / `ScrollableIconList` in `on_enter()`. Widgets are not shared between states. Layout is recalculated in every `render()` pass via `_update_scrollable_list_dimensions()` to handle resolution changes.

5. **Hardware detection has env var overrides** — `DEVICE_TYPE` and `OS_TYPE` environment variables override the automatic detection in `HardwareDetector`. This is the correct way to test device-specific behaviour on a desktop. Do not mock `HardwareDetector` unless necessary.

6. **Configuration is a plain dict at runtime** — although protobuf `.proto` files define the config schema, the actual merged runtime configuration (`hw_config`) is a plain Python `dict`. `ConfigManager` wraps it with dot-notation access and a runtime overlay.

7. **Games are launched in-process or as subprocesses** — `ProcessLauncher` has two modes: `launch_game()` uses `multiprocessing.Process` (imports the game module directly), and `launch_game_subprocess()` uses `subprocess.Popen` (runs `python3 entry_point.py`). The `launch_game()` multiprocessing mode is the current primary path.

8. **PortMaster integration is optional** — if PortMaster directories are not found (`install.add_portmaster_entry = false`), games are installed under `~/games/{game_id}/` instead. The installer is configured via `ConfigManager` keys `install.install_as_pip`, `install.add_portmaster_entry`, `install.portmaster_base_dir`, `install.portmaster_image_dir`.

### Known Gotchas & TODOs in the Code

- `sbcman/services/game_library.py`: `save_games()` uses `game_to_dict` serialisation; there is a TODO to switch to protobuf JSON serialisation.
- `sbcman/services/process_launcher.py`: `_run_pre_commands` / `_run_post_commands` are stubs; the `game.custom_input_mappings` iteration is not yet implemented (marked with TODO comments).
- `sbcman/services/game_launcher.py`: This file is prototype/example code and is not connected to the main application flow yet.
- `sbcman/hardware/compat_sdl.py`: The `setup_sdl_environment()` call is commented out in `main.py`. May be needed for certain embedded targets.
- `sbcman/path/paths.py`: There is a TODO noting that default `base_dir` and `home_dir` should be avoided; callers should always provide explicit values.
- `tests/conftest.py`: Protobuf modules are mocked globally (`sys.modules` injection). Any test that needs real protobuf objects must remove the mock or import the real module before the mock is applied.
- `sbcman/data/games.json` and `sbcman/data/config.json`: These are source-tree data files that appear to be legacy/development fixtures; the runtime data files live under the `data/` subdirectory relative to `base_dir`.
- The `docs/fish-0.1.8-py3-none-any.whl` in the `docs/` directory is a pre-built game wheel used for development/testing of the installation flow.
- `docs/games.json` and `docs/index.html`: These appear to be the static GitHub Pages hosted game catalogue — served from `https://hblok.github.io/max_blok_games/games.json` (the `games.game_list_url` config value).

### Useful Environment Variables for Development

```bash
DEVICE_TYPE=anbernic   # Simulate Anbernic device detection
DEVICE_TYPE=miyoo      # Simulate Miyoo device detection
DEVICE_TYPE=desktop    # Force desktop mode (default on non-handheld)
OS_TYPE=arkos          # Simulate ArkOS detection
OS_TYPE=batocera       # Simulate Batocera detection
OS_TYPE=standard_linux # Force standard Linux (default on desktop)
SDL_VIDEODRIVER=dummy  # Headless pygame (used in tests automatically)
SDL_AUDIODRIVER=dummy  # Headless audio (used in tests automatically)
```

### How to Quickly Understand a Module

- **What state am I in?** → `sbcman/states/{name}_state.py`, look at `on_enter` and `handle_events`.
- **Where does this config key come from?** → `sbcman/config/devices/default.json`, then device/OS overrides.
- **Where is a file path defined?** → `sbcman/path/paths.py` (`AppPaths` properties).
- **What does a `Game` object look like?** → `sbcman/proto/game.proto`.
- **How does input work?** → `sbcman/services/input_handler.py` + `sbcman/config/input_mappings/default.json`.
- **How is a game downloaded and installed?** → `DownloadManager` → `GameInstaller` → `ArchiveExtractor` or `WheelInstaller`.