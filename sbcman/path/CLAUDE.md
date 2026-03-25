# sbcman/path — Path Management

This package is the single source of truth for all file and directory paths used by
the application. No other module should construct paths ad hoc.

## Files

| File | Class | Purpose |
|------|-------|---------|
| `paths.py` | `AppPaths` | Central registry of all application paths |
| `device.py` | `DevicePaths` | Reads `/proc/mounts` to find real storage mount points |

---

## AppPaths

`AppPaths` is constructed once in `main.py` and injected into every major component
(`Application`, `ConfigManager`, `GameLibrary`, `InputHandler`, `DownloadManager`,
`GameInstaller`, `UpdaterService`, etc.).

### Constructor

```python
AppPaths(base_dir: Path | None, home_dir: Path | None)
```

- `base_dir` — the source root (directory containing `sbcman/`). Set to
  `Path(__file__).resolve().parent` in `main.py`.
- `home_dir` — the user's home directory. Defaults to `Path.home()` if not provided.
- Also creates a temporary directory under `tempfile.mkdtemp()/game_manager/`.

> **Note:** The defaults (`base_dir="."`, `home_dir=Path.home()`) exist as a
> fallback but should be avoided. Always pass explicit values in production code.

### Key Path Properties

| Property | Resolves To | Purpose |
|----------|-------------|---------|
| `base_dir` | `_base_dir` | Source root (avoid exposing directly) |
| `home` | `_home_dir` | User home directory |
| `temp_dir` | `<tmpdir>/game_manager/` | Temporary files (downloads staging, update staging) |
| `config_dir` | `base_dir/config/` | Source config root |
| `config_devices` | `base_dir/config/devices/` | Device JSON configs |
| `config_os` | `base_dir/config/os/` | OS JSON configs |
| `config_input_mappings` | `base_dir/config/input_mappings/` | Input mapping JSONs |
| `input_mappings` | alias for `config_input_mappings` | Backward-compat alias |
| `src_config_dir` | `__file__/../config/` | Source config (used by `ConfigLoader`) |
| `data_dir` | `base_dir/data/` | Runtime data directory |
| `data_games_dir` | `base_dir/data/games/` | Games data subdirectory |
| `local_games_file` | `data/games/local_games.json` | Installed games database |
| `all_games_file` | `data/games/all_games.json` | All available games cache |
| `config_file` | `data/config.json` | User runtime config overrides |
| `input_overrides` | `data/input_overrides/` | User input override root |
| `games_dir` | `home/games/` | Game installation root |
| `downloads_dir` | `home/games/downloads/` | Download staging area |

### Adding a New Path

Add a `@property` to `AppPaths`:

```python
@property
def my_new_path(self) -> pathlib.Path:
    """Purpose of this path."""
    return self.data_dir / "my_subdir"
```

Never construct this path inline elsewhere — always reference `app_paths.my_new_path`.

---

## DevicePaths

`DevicePaths.get_mounted_filesystems()` reads `/proc/mounts` and returns a list of
`pathlib.Path` mount points, excluding:

- Special filesystem types: `sysfs`, `proc`, `devtmpfs`, `tmpfs`, `overlay`,
  `squashfs`, `cgroup`, etc.
- Mount point prefixes: `/sys`, `/proc`, `/dev`, `/run`

This is used by `PortMaster` in `sbcman/services/portmaster.py` to locate the
PortMaster `ports/` directory by scanning real storage mounts.

Falls back gracefully (returns empty list) on non-Linux systems where `/proc/mounts`
doesn't exist.

---

## Design Notes

- `AppPaths` is **injected**, never imported globally. This makes it easy to use
  temporary directories in tests by passing a `TempDataDir`-backed `AppPaths`.
- The split between `base_dir`-relative paths (source/config files) and
  `home`-relative paths (runtime data, games) mirrors the distinction between
  read-only application data and user-writable data.
- `src_config_dir` uses `__file__`-relative resolution specifically because
  `ConfigLoader` needs to find the bundled config files regardless of where the
  application is installed; all other paths go through `base_dir` or `home`.