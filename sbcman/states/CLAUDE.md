# sbcman/states — Application States

This package implements the state-machine UI. Each state represents a distinct screen
of the application. All states inherit from `BaseState` and are pre-instantiated by
`StateManager` at startup.

See [`sbcman/core/CLAUDE.md`](../core/CLAUDE.md) for how `StateManager` manages
transitions, push/pop, and the event/update/render routing.

## Files

| File | Class | Purpose |
|------|-------|---------|
| `base_state.py` | `BaseState` | Abstract base: lifecycle interface, shared constants, render helpers |
| `menu_state.py` | `MenuState` | Main menu (Browse, Download, Update, Settings, Exit) |
| `game_list_state.py` | `GameListState` | Browse and launch installed games |
| `download_state.py` | `DownloadState` | Browse available games, download and install |
| `playing_state.py` | `PlayingState` | Launch game process and wait for exit |
| `settings_state.py` | `SettingsState` | Application settings |
| `update_state.py` | `UpdateState` | Self-update check and install |
| `install_settings_state.py` | `InstallSettingsState` | Configure installation paths and options |

---

## BaseState

The abstract base that all states inherit from. Provides:

### Lifecycle Interface (must implement)

```python
def on_enter(self, previous_state: BaseState | None) -> None: ...
def on_exit(self) -> None: ...
def update(self, dt: float) -> None: ...           # dt in seconds
def handle_events(self, events: list[Event]) -> None: ...
def render(self, surface: pygame.Surface) -> None: ...
```

### Injected Attributes (available to all states)

| Attribute | Type | Source |
|-----------|------|--------|
| `self.state_manager` | `StateManager` | Constructor arg |
| `self.screen` | `pygame.Surface` | `state_manager.screen` |
| `self.hw_config` | `dict` | `state_manager.hw_config` |
| `self.config` | `ConfigManager` | `state_manager.config` |
| `self.game_library` | `GameLibrary` | `state_manager.game_library` |
| `self.input_handler` | `InputHandler` | `state_manager.input_handler` |
| `self.app_paths` | `AppPaths` | `state_manager.app_paths` |

### UI Constants (use these, don't hardcode)

```python
# Colors
BACKGROUND_COLOR = (20, 20, 30)
TEXT_COLOR = (255, 255, 255)
SUBTITLE_COLOR = (180, 180, 180)
INSTRUCTION_COLOR = (150, 150, 150)

# Default screen dimensions (layout baseline)
DEFAULT_SCREEN_WIDTH = 640
DEFAULT_SCREEN_HEIGHT = 480

# Title area heights
TITLE_HEIGHT_SMALL = 80    # game_list, download
TITLE_HEIGHT_MEDIUM = 90   # settings, install_settings
TITLE_HEIGHT_LARGE = 120   # menu

# Bottom padding
BOTTOM_PADDING_SMALL = 60
BOTTOM_PADDING_MEDIUM = 70
BOTTOM_PADDING_LARGE = 80

# List geometry
LIST_MIN_WIDTH = 400
LIST_MAX_WIDTH_STANDARD = 560
LIST_MAX_WIDTH_LARGE = 600
LIST_MARGIN_STANDARD = 40
LIST_MARGIN_LARGE = 80
PROGRESS_AREA_HEIGHT = 120
```

### Render Helper Methods

```python
self._render_background(surface)
self._render_title(surface, "Title Text", y_position=50)
self._render_subtitle(surface, "Subtitle", y_position=85)
self._render_instructions(surface, "↑↓ Navigate | A Confirm", scrollable_list=lst)
self._render_centered_text(surface, "text", y_position=200, color=TEXT_COLOR, font_size=32)
```

### Layout Helper Methods

```python
w, h = self._get_surface_dimensions(surface)
font_size = self._calc_font_size(surface_width, divisor=11, min_size=40, max_size=56)
list_width = self._calc_list_width(surface_width, max_width=560, margin=40)
list_x = self._calc_list_x(surface_width, list_width)
avail_h = self._calc_available_height(surface_height, title_h, bottom_padding)
```

### Input Helper

```python
if self._handle_exit_input(events):   # ESC or joystick button 8/13
    ...
```

---

## State Descriptions

### MenuState (`menu`)
Main menu with a `ScrollableList` of options:
- Browse Games → `change_state("game_list")`
- Download Games → `change_state("download")`
- Self-Update → `change_state("update")`
- Settings → `change_state("settings")`
- Help & Support / About SBC-Man → logged, not yet implemented
- Exit → posts `pygame.QUIT`

ESC / exit button also posts `pygame.QUIT`.

### GameListState (`game_list`)
Lists locally installed games. Selecting a game sets
`self.state_manager.selected_game = game` and transitions to `"playing"`.

### DownloadState (`download`)
- Uses `ScrollableIconList` (with icons and status indicators).
- Implements `DownloadObserver` (multiple inheritance).
- During active download: navigation and selection are disabled; progress bar shown.
- After completion: refreshes game list from `game_library`.
- Cancel / ESC → returns to `"menu"` (only when not downloading).

### PlayingState (`playing`)
- Reads `state_manager.selected_game` on `on_enter`.
- Calls `ProcessLauncher.launch_game(game)` — blocks until game exits.
- After game exits (or on cancel/ESC) → `change_state("game_list")`.
- Clears `state_manager.selected_game` on `on_exit`.

### SettingsState (`settings`)
- Displays configurable settings in a `ScrollableList`.
- Calls `self.config.save()` on `on_exit`.

### UpdateState (`update`)
- Calls `UpdaterService.check_for_updates()` on enter.
- Implements `UpdateObserver`.
- Shows progress bar during download/install.

### InstallSettingsState (`install_settings`)
- Configures `install.install_as_pip`, `install.add_portmaster_entry`,
  `install.portmaster_base_dir`, `install.portmaster_image_dir`.

---

## Adaptive Layout Pattern

All states follow this pattern to handle different screen sizes:

```python
def on_enter(self, previous_state):
    self._setup_adaptive_scrollable_list()   # create widget at default 640×480
    self._update_items()

def render(self, surface):
    self._render_background(surface)
    w, h = self._get_surface_dimensions(surface)
    self._update_scrollable_list_dimensions(w, h)   # recalc if size changed
    self._render_title(surface, "My Title")
    self.my_list.render(surface)
    self._render_instructions(surface, "↑↓ Navigate | A Confirm")
```

`_update_scrollable_list_dimensions()` is a no-op if the surface size hasn't changed
(cached in `_last_screen_width` / `_last_screen_height`), so calling it every frame
is cheap.

---

## Adding a New State

1. Create `sbcman/states/{name}_state.py`:

```python
from . import base_state

class MyState(base_state.BaseState):

    def on_enter(self, previous_state):
        # initialise widgets and state-local data

    def on_exit(self):
        # cleanup

    def update(self, dt):
        pass   # or animate something

    def handle_events(self, events):
        if self.input_handler.is_action_pressed("cancel", events):
            self.state_manager.change_state("menu")
            return
        # handle other actions

    def render(self, surface):
        self._render_background(surface)
        # use helper methods for title, list, instructions
```

2. Register in `StateManager._initialize_states()`:
```python
from ..states.my_state import MyState
self.states["my_state"] = MyState(self)
```

3. Add unit tests in `tests/unit/test_my_state.py`.

---

## Design Notes

- States are **reused across activations** — `on_enter`/`on_exit` handle
  per-activation setup and teardown. Do not store activation-specific data as class
  attributes initialised in `__init__`.
- States access services through inherited attributes (`self.config`,
  `self.game_library`, etc.) — they never instantiate services themselves, with the
  exception of `DownloadManager` and `ProcessLauncher`, which are created fresh in
  `on_enter` because they carry per-activation state (download thread, process handle).
- **Multiple inheritance** is used for states that implement observer interfaces
  (e.g. `class DownloadState(base_state.BaseState, download_manager.DownloadObserver)`).
  This is intentional — keep observer callbacks minimal and delegate to state methods.
- The `render()` method must be **safe to call every frame** even if `on_enter` has
  not completed or if optional data is missing. Guard with `if hasattr(self, 'widget')`
  where necessary.