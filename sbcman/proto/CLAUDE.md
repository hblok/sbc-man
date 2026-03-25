# sbcman/proto — Protocol Buffer Schemas

This directory contains the `.proto` schema definitions for the application's typed
data models. The compiled Python bindings are in `internal/proto/compiled/` and are
also vendored in the `google/` directory at the repo root.

## Files

| File | Message(s) | Purpose |
|------|-----------|---------|
| `game.proto` | `Game`, `InputMapping`, `Resolution` | Game metadata and installation state |
| `device_config.proto` | `DeviceConfig`, `DisplayConfig`, `InputConfig`, `PathConfig`, `PerformanceConfig`, `UpdateConfig` | Device configuration schema |
| `input_mappings.proto` | `InputMappings` | Input action → button mappings |
| `os_config.proto` | `OSConfig`, `SystemConfig`, `OSPathConfig` | OS-specific configuration schema |

---

## Game Message (`game.proto`)

The primary runtime data model. Used throughout the application as `game_pb2.Game`.

```protobuf
message Game {
  string id = 1;                           // Unique identifier (e.g. "fish")
  string name = 2;                         // Display name (e.g. "Fish Game")
  string version = 3;                      // Semver string (e.g. "0.1.8")
  string description = 4;
  string author = 5;
  string install_path = 6;                 // Absolute path to installation directory
  string entry_point = 7;                  // Main Python file (e.g. "main.py")
  bool installed = 8;                      // True when game is installed locally
  string download_url = 9;                 // URL to download the game archive/wheel
  repeated InputMapping custom_input_mappings = 10;  // Per-game input overrides
  Resolution custom_resolution = 11;       // Per-game resolution override
  int32 custom_fps = 12;                   // Per-game FPS override
  string startScript = 13;                 // PortMaster launch script filename
  string icon = 14;                        // Icon filename (e.g. "icon.png")
}
```

### Serialisation

`Game` objects are serialised to/from JSON for `local_games.json` persistence using
**custom helpers** in `sbcman/services/game_utils.py` (`game_to_dict` /
`game_from_dict`), not the protobuf JSON format.

> **TODO:** Migrate to protobuf JSON serialisation (`google.protobuf.json_format`) for
> consistency. The helpers in `game_utils.py` exist as a transitional measure.

---

## Device Config Message (`device_config.proto`)

Mirrors the JSON device config structure. Currently used as a schema reference; the
runtime `hw_config` is a plain Python dict (not a `DeviceConfig` proto object).

Key sub-messages:
- `DisplayConfig` — resolution (oneof: specific value or `"auto"` string), fullscreen,
  fps_target, hide_cursor
- `InputConfig` — joystick_enabled, keyboard_enabled
- `PathConfig` — games, data, config paths
- `PerformanceConfig` — vsync, hardware_acceleration
- `UpdateConfig` — repository_url

---

## Input Mappings Message (`input_mappings.proto`)

Mirrors the input mapping JSON structure. Maps each action to a `repeated string`
list of key/button identifiers.

Actions defined: `confirm`, `cancel`, `menu`, `up`, `down`, `left`, `right`,
`page_up`, `page_down`, `select`.

---

## OS Config Message (`os_config.proto`)

Mirrors the OS config JSON files. Contains `os_type`, `system` (package_manager,
shell), and `paths` (temp directory).

---

## Compiled Bindings

The compiled Python bindings (`*_pb2.py`) live in two places:

| Location | Purpose |
|----------|---------|
| `internal/proto/compiled/` | Source-controlled compiled bindings |
| `google/protobuf/` (repo root) | Vendored protobuf Python runtime |

At runtime, `sbcman` imports from `internal/proto/compiled/`:
```python
from sbcman.proto import game_pb2
game = game_pb2.Game()
game.id = "fish"
game.installed = True
```

### Regenerating Compiled Bindings

If you modify a `.proto` file, regenerate the Python bindings:

```bash
# Install the compiler
pip install protoc-exe

# Regenerate (run from repo root)
protoc --python_out=internal/proto/compiled \
       --proto_path=sbcman/proto \
       sbcman/proto/game.proto \
       sbcman/proto/device_config.proto \
       sbcman/proto/input_mappings.proto \
       sbcman/proto/os_config.proto
```

Or via Bazel (uses `rules_proto`):
```bash
bazel build //internal/proto:all
```

---

## Usage in Tests

Protobuf modules are **mocked globally** in `tests/conftest.py`:

```python
sys.modules['sbcman.proto.game_pb2'] = MagicMock()
```

This means test code that does `from sbcman.proto import game_pb2` gets a `MagicMock`
by default. If a test needs a real `Game` object:

1. Import the real module **before** `conftest.py` applies the mock, or
2. Create a mock with required attributes set explicitly:
   ```python
   game = MagicMock()
   game.id = "test-game"
   game.name = "Test Game"
   game.installed = False
   game.download_url = "https://example.com/game.zip"
   ```

---

## Design Notes

- The `.proto` files serve as **schema documentation** as much as code generation
  sources. They are the authoritative definition of what a `Game` or `DeviceConfig`
  contains.
- The runtime `hw_config` dict intentionally does **not** use `DeviceConfig` proto
  objects — the dict is assembled from deep-merged JSON and is easier to work with
  at runtime than a proto message.
- `google/protobuf/` is vendored at the repo root to avoid a pip install requirement
  on devices with limited internet access. The `protobuf>=6.33.2` entry in
  `requirements.txt` covers normal pip installs.