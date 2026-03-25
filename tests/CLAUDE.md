# tests/ — Test Suite

The test suite is split into `unit/` and `integration/` directories and is
executed exclusively via Bazel. All tests use Python's built-in `unittest`
framework (no pytest).

## Running Tests

```bash
# Run everything (authoritative)
bazel test //...

# Unit tests only
bazel test //tests/unit/...

# Integration tests only
bazel test //tests/integration/...

# Single target
bazel test //tests/unit:test_config_manager

# With verbose output
bazel test //tests/unit:test_game_library --test_output=all

# Keep going after failures
bazel test //... --keep_going
```

> **Do not use `python -m pytest` or `python -m unittest discover` directly.**
> Bazel manages the Python path, hermetic sandbox, and dependency resolution.
> Running tests outside Bazel will fail with import errors unless you manually
> set `PYTHONPATH`.

---

## Directory Layout

```
tests/
├── conftest.py             # Shared helpers and context managers (no pytest fixtures)
├── BUILD                   # Exports test_utils library
├── unit/                   # Isolated unit tests — mock all external I/O
│   ├── BUILD               # py_test rules for every test file
│   └── test_*.py           # ~40 test files (one per module under test)
└── integration/            # Multi-component flow tests
    ├── BUILD
    └── test_*.py           # 4 integration scenarios
```

### Unit test coverage

| Test file | Module under test |
|-----------|------------------|
| `test_application.py` | `core.application` |
| `test_archive_extractor.py` | `services.archive_extractor` |
| `test_base_state.py` | `states.base_state` |
| `test_compat_sdl.py` | `core.compat_sdl` |
| `test_config_loader.py` | `hardware.config_loader` |
| `test_config_manager.py` | `services.config_manager` |
| `test_device.py` | `hardware` device detection |
| `test_download_manager.py` | `services.download_manager` |
| `test_download_state.py` | `states.download_state` |
| `test_file_ops.py` | `services.file_ops` |
| `test_game_launcher.py` | `services.game_launcher` |
| `test_game_library.py` | `services.game_library` |
| `test_game_library_enhanced.py` | `services.game_library` (extended cases) |
| `test_game_list_entry.py` | `services.game_list_entry` |
| `test_game_list_state.py` | `states.game_list_state` |
| `test_game_loop.py` | `core.game_loop` |
| `test_game_utils.py` | `services.game_utils` |
| `test_hardware_detector.py` | `hardware.detector` |
| `test_hardware_prober.py` | `hardware.prober` |
| `test_input_handler.py` | `services.input_handler` |
| `test_install_game.py` | `services.install_game` |
| `test_install_settings_state.py` | `states.install_settings_state` |
| `test_installation_progress.py` | `services.installation_progress` |
| `test_menu_state.py` | `states.menu_state` |
| `test_network.py` | `services.network` |
| `test_network_service.py` | `services.network_service` |
| `test_paths.py` | `path.paths` |
| `test_playing_state.py` | `states.playing_state` |
| `test_portmaster.py` | `services.portmaster` |
| `test_process_launcher.py` | `services.process_launcher` |
| `test_progress_bar.py` | `views.progress_bar` |
| `test_protobuf_api.py` | `proto` serialisation |
| `test_scrollable_icon_list.py` | `views.scrollable_icon_list` |
| `test_scrollable_list.py` | `views.scrollable_list` |
| `test_settings_state.py` | `states.settings_state` |
| `test_state_manager.py` | `core.state_manager` |
| `test_update_state.py` | `states.update_state` |
| `test_updater.py` | `services.updater` |
| `test_updater_progress.py` | `services.updater_progress` |
| `test_version_overlay.py` | `views.version_overlay` |
| `test_wheel_installer.py` | `services.wheel_installer` |

### Integration test coverage

| Test file | Scenario |
|-----------|---------|
| `test_startup_flow.py` | `Application` init → hardware detect → game library load |
| `test_state_transition_flow.py` | State machine transitions across multiple states |
| `test_download_install_flow.py` | Download → extract → install → library update |
| `test_game_launch_flow.py` | Select game → `ProcessLauncher` → return to UI |

---

## Headless SDL Setup

All tests that import pygame must run with SDL in dummy mode. This is configured
globally in `conftest.py` — **before** any pygame import:

```python
os.environ["SDL_VIDEODRIVER"] = "dummy"
os.environ["SDL_AUDIODRIVER"] = "dummy"
```

This makes `pygame.display.set_mode()` and `pygame.init()` succeed without a
real display or audio device. Tests that exercise rendering pass a `Mock()` as
the screen surface.

---

## Protobuf Mocking

Because the compiled `_pb2.py` bindings may not be present in every build
environment, `conftest.py` mocks all four proto modules globally:

```python
sys.modules['sbcman.proto.game_pb2']           = MagicMock()
sys.modules['sbcman.proto.device_config_pb2']  = MagicMock()
sys.modules['sbcman.proto.os_config_pb2']      = MagicMock()
sys.modules['sbcman.proto.input_mappings_pb2'] = MagicMock()
```

Tests in `test_protobuf_api.py` that need real proto behaviour must
re-import or patch at the test level to override this default mock.

---

## Shared Helpers (`conftest.py`)

`conftest.py` is **not** a pytest conftest — it is a plain Python module
imported explicitly in tests that need it. It provides:

### `mock_hw_config() → dict`

Returns a minimal hardware config dict suitable for constructing any service or
state. Fields:

```python
{
  "detected_device": "desktop",
  "detected_os": "standard_linux",
  "display": {"resolution": [1280, 720], "fullscreen": False,
               "fps_target": 60, "hide_cursor": False},
  "input":   {"joystick_enabled": True, "keyboard_enabled": True},
  "paths":   {"games": "~/games", "data": "~/.local/share/sbc-man",
               "config": "~/.config/sbc-man"},
  "probed_hardware": { ... }
}
```

### `mock_game_data() → list[dict]`

Returns a list of two game dictionaries — one installed, one not — for seeding
a `GameLibrary` in tests.

### `TempConfigDir` (context manager)

Creates a `tempfile.mkdtemp()` tree with the `devices/`, `os_types/`, and
`input_mappings/` subdirectories pre-populated with minimal default JSON files.
Use when testing `ConfigLoader` or `HardwareDetector`.

```python
with TempConfigDir() as cfg:
    loader = ConfigLoader(cfg.temp_dir)
    result = loader.load_config("default", "standard_linux")
```

### `TempDataDir` (context manager)

Creates a temp directory containing empty `games.json` and `config.json`.
Use when testing `GameLibrary` or `ConfigManager`.

```python
with TempDataDir() as data:
    library = GameLibrary(hw_config, AppPaths(data.temp_dir, data.temp_dir))
```

---

## Test Structure Conventions

### Unit test layout

```python
class TestFoo(unittest.TestCase):

    def setUp(self):
        # 1. Create temp directories (if needed)
        self.temp_dir = tempfile.mkdtemp()
        # 2. Build minimal hw_config dict
        self.hw_config = { ... }
        # 3. Construct the object under test
        self.obj = Foo(self.hw_config, AppPaths())

    def tearDown(self):
        # Always clean up temp dirs
        shutil.rmtree(self.temp_dir)

    def test_<behaviour>(self):
        # Arrange → Act → Assert
        ...
```

### Naming

- Test files: `test_<module_name>.py` (snake_case matching the source file)
- Test classes: `Test<ClassName>` (PascalCase)
- Test methods: `test_<what_is_being_tested>` (snake_case, descriptive)
- Disabled tests: prefix with `disabled_` or `disable_` (not `skip_`) — these
  are tests that are intentionally skipped without using `@unittest.skip`

### Mocking strategy

- Use `unittest.mock.Mock()` / `MagicMock()` for all collaborators not under test.
- Prefer `@patch('sbcman.<module>.<ClassName>.<method>')` decorator syntax for
  patching at the point of use (not the definition).
- Patch `pathlib.Path.exists` / `open` when testing file I/O without real files.
- Use `patch.dict(os.environ, {"DEVICE_TYPE": "anbernic"})` for env var
  overrides in hardware detection tests.
- Always call `pygame.init()` in `setUp` and `pygame.quit()` in `tearDown`
  for integration tests that exercise the full rendering pipeline.

---

## BUILD File Pattern

Each test file requires a `py_test` rule in the nearest `BUILD` file:

```python
py_test(
    name = "test_my_module",
    srcs = ["test_my_module.py"],
    deps = [
        "//sbcman/<package>",   # package under test
        "//tests:test_utils",   # shared conftest helpers
        # optional: "@sbc_man_pip_deps//pygame_ce" if test imports pygame
    ],
    size = "small",  # small | medium | large
)
```

Test size guidelines:
- `small` — pure unit tests, no I/O, completes in < 1 second
- `medium` — integration tests with temp files and pygame init, < 10 seconds
- `large` — full flow tests that mock network/subprocess, < 60 seconds

---

## Adding a New Test

1. Create `tests/unit/test_<module>.py` (or `tests/integration/test_<flow>.py`).
2. Add the corresponding `py_test` rule to the `BUILD` file in the same directory.
3. Import helpers from `conftest` if needed: `from tests.conftest import mock_hw_config`.
4. Follow the `setUp`/`tearDown` pattern for resource management.
5. Run `bazel test //tests/unit:test_<module>` to verify.

---

## Cross-references

- Source modules under test: see the sibling `CLAUDE.md` in each package directory.
- Proto mocking details: [`../sbcman/proto/CLAUDE.md`](../sbcman/proto/CLAUDE.md)
- Hardware detection under test: [`../sbcman/hardware/CLAUDE.md`](../sbcman/hardware/CLAUDE.md)
- State machine under test: [`../sbcman/core/CLAUDE.md`](../sbcman/core/CLAUDE.md)