# SBC-Man — Project Guidelines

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

**SBC-Man** is a Python-based game manager and launcher for handheld SBC (Single Board Computer) gaming consoles (Anbernic, Miyoo, Retroid, and others). It renders its own UI via **pygame-ce** fullscreen — no desktop environment required — making it suitable for embedded Linux gaming OSes such as ArkOS, JELOS, and Batocera.

Its primary purpose is to let users browse, download, install, and launch games from the **Max Bloks** collection of Pygame-based games, integrating with **PortMaster**'s directory structure for game installation.

### Technology Stack
- **Language**: Python 3.11
- **UI**: `pygame-ce` (imported as `pygame`) — fullscreen pixel rendering, no toolkit
- **Build**: Bazel with `rules_python`
- **Data models**: Protocol Buffers (`game_pb2.Game`, etc.) + JSON config files
- **HTTP**: `requests` via `NetworkService` wrapper
- **Async**: Python `threading` (not `asyncio`) with observer-pattern callbacks
- **Testing**: `unittest` (compatible with `pytest` runner)
- **Target OS**: ARM Linux handhelds; desktop Linux for development

### Repository Layout

```
sbc-man/
├── sbcman/               # Main Python package
│   ├── main.py           # Zero-logic entry point
│   ├── version.py        # Single VERSION constant
│   ├── core/             # GameLoop, StateManager, Application
│   ├── hardware/         # Device/OS detection and config loading
│   ├── path/             # AppPaths (all file path definitions)
│   ├── services/         # Network, download, input, game library, …
│   ├── states/           # State-machine UI states
│   ├── views/            # Widgets (ScrollableList, ProgressBar, …)
│   ├── proto/            # Protobuf schema (.proto files)
│   └── config/           # JSON config files (devices, OS types, input maps)
├── tests/
│   ├── unit/             # One TestCase per module
│   └── integration/      # Cross-component flow tests
├── internal/             # Internal design docs (not shipped)
├── google/               # Vendored protobuf Python runtime
├── tools/                # Build helpers (version_gen.bzl, tag.sh, …)
├── docs/                 # Static GitHub Pages game catalogue
├── MODULE.bazel          # Bazel module definition
├── requirements.txt      # Runtime pip dependencies
└── requirements-dev.txt  # Dev pip dependencies
```

See subdirectory `CLAUDE.md` files for module-specific details:

- [`sbcman/core/CLAUDE.md`](sbcman/core/CLAUDE.md) — Application startup, GameLoop, StateManager
- [`sbcman/hardware/CLAUDE.md`](sbcman/hardware/CLAUDE.md) — Device/OS detection, config loading, hardware probing
- [`sbcman/path/CLAUDE.md`](sbcman/path/CLAUDE.md) — AppPaths, DevicePaths
- [`sbcman/services/CLAUDE.md`](sbcman/services/CLAUDE.md) — All services: network, download, input, game library, …
- [`sbcman/states/CLAUDE.md`](sbcman/states/CLAUDE.md) — State machine pattern, all states, how to add a new state
- [`sbcman/views/CLAUDE.md`](sbcman/views/CLAUDE.md) — Widget system, adaptive layout, rendering conventions
- [`sbcman/proto/CLAUDE.md`](sbcman/proto/CLAUDE.md) — Protobuf schema and compiled bindings
- [`sbcman/config/CLAUDE.md`](sbcman/config/CLAUDE.md) — Config file structure, adding devices/OS types/input maps
- [`tests/CLAUDE.md`](tests/CLAUDE.md) — Test conventions, fixtures, headless SDL, coverage

---

## Common Tasks

### Run from Source
```bash
cd sbc-man
export PYTHONPATH=.
python sbcman/main.py

# Simulate a specific device on desktop
DEVICE_TYPE=anbernic OS_TYPE=arkos python sbcman/main.py
```

### Run Tests
```bash
# Authoritative (Bazel)
bazel test ...
bazel test //tests/unit:all
bazel test //tests/integration:all

# Fast iteration (pytest)
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest tests/
coverage run -m pytest tests/ && coverage report
```

### Build the Wheel
```bash
bazel build //sbcman:sbcman_wheel
# Output: bazel-bin/sbcman/sbcman-*.whl
```

### Create a Release
Push a version tag — the release GitHub Actions workflow does everything else:
```bash
git tag v1.2.3
git push origin v1.2.3
```

### Run the Security Scan
```bash
bandit -r sbcman/ -c bandit.yaml
```

---

## Useful Environment Variables

```bash
DEVICE_TYPE=anbernic      # Simulate Anbernic device
DEVICE_TYPE=miyoo         # Simulate Miyoo device
DEVICE_TYPE=desktop       # Force desktop mode (default on non-handheld)
OS_TYPE=arkos             # Simulate ArkOS
OS_TYPE=batocera          # Simulate Batocera
OS_TYPE=standard_linux    # Force standard Linux (default on desktop)
SDL_VIDEODRIVER=dummy     # Headless pygame (set automatically in tests)
SDL_AUDIODRIVER=dummy     # Headless audio (set automatically in tests)
```